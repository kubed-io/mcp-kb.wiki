# Plugins

A **plugin** is a folder of skills and prompts: a path under a [source](Sources),
plus a description, a category and tags. Plugins are what
[libraries](Libraries) pick from, and every field is in
[Configuration](Configuration#pluginconfig).

```yaml
plugins:
- name: house-runbooks
  description: How we run things here.
  category: operations
  tags: [homelab, runbooks]
  source: github://acme/handbook//runbooks?ref=main
  skills: ["*"]
  prompts: []
```

The metadata fields — `description`, `category`, `tags`, `keywords`, `version` —
are Claude's marketplace-entry fields, deliberately. A plugin you declare and a
plugin read out of somebody's `marketplace.json` are the same kind of thing, and
a query cannot tell them apart.

## The address

A plugin's `source` is an address, not a URL:

```
<source>://<path>[//<subdir>][?ref=<ref>]
```

The scheme is the **name of a declared source** — so `github://grafana/skills`
means "the path `grafana/skills` under the source called `github`". The one
built-in is `file://`, which needs no source entry and takes an absolute path:
`file:///srv/prompts/grafana`.

`//` opens a subdirectory and `?ref=` pins a revision, which is hashicorp
go-getter's grammar — the one kustomize and Terraform read — so
`github://acme/handbook//runbooks?ref=main` means there what it means here.
`?ref=` needs a git source; anything else in the query is refused rather than
ignored, because a typo'd `?rev=` that quietly served the default branch is how
nobody finds out.

**The subdirectory is not part of the fetch.** What is materialised is the
path and the ref; the subdirectory only says where to look inside it. Two
plugins on one repository at one ref are one clone and one export, however many
libraries they end up in — which is what makes a seven-entry catalogue cheap.

## What a plugin serves

`skills`, `prompts` and `files` are glob lists relative to the plugin root, and
each has three states:

| The key | Means |
|---|---|
| absent | the conventions and the plugin's `plugin.json`, merged as [below](#how-they-merge) |
| a list | exactly this, instead of the conventions |
| `[]` | serve none of this kind |

The conventions, when nothing says otherwise:

| Kind | Conventions | Served as |
|---|---|---|
| `skills` | `skills/**/SKILL.md`, `.github/skills/*/SKILL.md`, `.claude/skills/*/SKILL.md`, `.agents/skills/*/SKILL.md` | [skills](Skills) |
| `prompts` | `prompts/**/*.md`, `.github/prompts/*.prompt.md`, `commands/**/*.md` | [prompts](Prompts) |
| `files` | none — library files are opt-in | `skill://<library>/<path>` |

A skills glob may name the `SKILL.md`, the skill's directory, or a directory of
directories; a matched directory contributes every skill beneath it. A pattern
whose last component is `**` is normalised to `**/*`, because before Python 3.13
a trailing `**` matches directories only and would silently serve nothing.

`prompts: []` is the one to remember. A repository of skills usually also keeps
`prompts/` for its own development, and those are not yours to serve.

## The manifest

A plugin that ships a `plugin.json` is telling you what it publishes, and it is
read the way Claude Code reads it, so one manifest means the same plugin there
and here.

It is looked for at `.claude-plugin/plugin.json` and then `plugin.json`, first
found. **`keywords`** join the plugin's labels — the things a
[`pluginSelector`](Scoping) and a request's `?tag=` match — which is how a kit
that is tagged nowhere else becomes selectable by what its author called it.
**`description`** and **`version`** fill in only what the marketplace entry or
your config left empty: a declared value always wins, and a marketplace entry is
completed, never overridden. **`skills`** and **`commands`** are the components
it serves, **`agents`** is read but not yet served, and **`mcpServers`** is read
for the names of the servers it declares and nothing more: none is ever started
or connected to. Everything else it carries is ignored here.

A plugin you declare against the same repository reads the same manifest, so it
inherits those labels and that version too — which is worth knowing before you
scope by tag, since the helper plugin will answer to the kit's keywords.

`commands` becomes this server's `prompts`: a file is itself, and a directory is
every markdown file in it, subfolders included, which is what a command
directory means to the client that publishes it. It may also be an object map
that names each command and ships it as a file or inline — see
[Prompts](Prompts#the-commands-map). `.` names the plugin root.

Every path is meant to start with `./`. One that does not is served anyway and
noted, where `claude plugin validate` would refuse it: this server serves rather
than validates. A path that escapes the plugin root is dropped and noted — a
published manifest is fetched content, and one bad entry must not cost the whole
plugin — while a manifest that is not readable JSON, or whose `keywords`,
`skills`, `commands` or `agents` is the wrong type, fails the plugin outright and
says so in [`/health`](Operations).

### How they merge

Two things say what a plugin serves: its `plugin.json`, and either your config,
for a plugin you declare, or its entry in `marketplace.json`, for a plugin out
of a marketplace. Per kind, the first rule that applies decides.

**Skills.** Your own `skills:` is exactly what it serves. Otherwise a manifest's
`skills` *add* to the conventions rather than replacing them, and an entry's add
after those, so a kit that keeps one skill outside `skills/` lists that one and
still serves the rest. The exception is an entry whose `source` is the
marketplace's own root and that lists `skills`, as each of Grafana's seven does:
its `skills`, with the manifest's, are all it serves, since the conventions over the whole repository
would hand every entry every skill.

**Commands.** Your own `prompts:` is exactly what it serves. Otherwise a
`commands` in the manifest or the entry *replaces* the conventions: the
manifest's, then the entry's, and nothing from `prompts/` or `commands/` that
they do not name. A `commands/` folder left unread that way is noted.

**Agents** follow the commands rule. They are read, but not yet served.

Your own `skills:` or `prompts:` wins over the manifest, per kind. Declaring
`skills:` and leaving `prompts` out is a plugin whose skills you chose and whose
commands its author did.

### `strict`

A marketplace entry with `strict: false` says the entry *is* the plugin's
manifest. Without a `plugin.json` beside it, that is what every entry already
is, so it loads like any other. Beside one, an entry that also lists `skills`,
`commands`, `agents`, `hooks`, `outputStyles` or `themes` is two manifests
disagreeing about one plugin, and the plugin fails with
`conflicting manifests` in [`/health`](Operations) rather than have one of them
guessed at. A `strict: false` entry that lists none of those is ordinary.

### Notes

What a publisher got wrong that does not cost the plugin is listed under the
plugin's `notes` in [`/health`](Operations), and logged once, when it first
appears:

- a component path without `./`, or one that leaves the plugin root;
- a `commands` map item that cannot be used, or an `agents` item that is not a
  `.md` file;
- a default `commands/` or `agents/` folder that a `commands` or `agents` key
  leaves unread — `Default commands/ folder is ignored because the manifest sets
  "commands"`;
- an `mcpServers` that is neither an object nor a path, a server file it names
  that is not in the plugin, or a `.mcp.json` that is not a JSON object.

`notes` is there only when there is one, and a note never fails the plugin. A
file left out is a `skipped` row with its path; a note is about the manifest,
the entry or the `.mcp.json` itself.

## The plugin root

The plugin root is the tree the fetch materialised, joined with the address's
subdirectory. It is the ceiling for everything the plugin serves, and it is also
what `${CLAUDE_PLUGIN_ROOT}` means in Claude Code — "resources shared between
the plugin's skills".

So it is what that placeholder becomes here, on every render:

| Placeholder | Becomes | Where |
|---|---|---|
| `${CLAUDE_PLUGIN_ROOT}` | `skill://<library>` | a `SKILL.md` body, a prompt body |
| `${CLAUDE_SKILL_DIR}` | `skill://<library>/<folder>/<name>` | a `SKILL.md` body — a command is not a skill |
| `${CLAUDE_PLUGIN_ROOT}/<skill dir>/…` | `skill://<library>/<folder>/<name>/…` | a `SKILL.md` body, a prompt body — a skill of the same plugin only |

A body that writes `${CLAUDE_PLUGIN_ROOT}/shared/tokens.md` therefore renders
as an address a reader can actually read, and one that writes
`${CLAUDE_PLUGIN_ROOT}/skills/drawio/references/xml.md` for a skill of its own
plugin renders as `skill://drawio/drawio/references/xml.md`. Every other `${…}`
belongs to the client and is left exactly as written — see [Prompts](Prompts).

**A file under the plugin root is readable even when nothing listed it.** Any
non-hidden file under the root can be read at `skill://<library>/<path>`, and at
`skill://<library>/<folder>/<skill>/<path>` when the skill itself has no file at
that path. That is what makes a skill citing `shared/api.md` from its
repository's root resolve rather than dangle. The `files:` globs are still what
`_files.md` *lists*: the fallback is for a citation that would otherwise miss,
not a way to publish a tree by accident.

---

[Home](Home) · [Config file](Config-File) · [Sources](Sources) · [Libraries](Libraries) · [Skills](Skills) · [Configuration](Configuration)
