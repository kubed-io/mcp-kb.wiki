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

`prompts` and `files` are glob lists relative to the plugin root. `skills` is a
list of **folders**, found as Claude Code finds them: each is a skill itself when
it holds a `SKILL.md`, and otherwise holds skills one level down. It is never a
glob — an item holding `*`, `?` or `[` is refused when the config loads, with
`skills item '<item>' is a folder, not a glob`. Each key has three states:

| The key | `prompts`, `files` | `skills` |
|---|---|---|
| absent | the conventions and the plugin's `plugin.json`, merged as [below](#how-they-merge) | each folder in `skills/`, then the manifest's and the entry's folders |
| a list | exactly these patterns, instead of the conventions | these folders as well, after the manifest's and the entry's |
| `[]` | serve none of this kind | serve no skill, and no agent either |

The conventions, when nothing says otherwise:

| Kind | Conventions | Served as |
|---|---|---|
| `skills` | each folder directly in `skills/` holding a `SKILL.md` | [skills](Skills) |
| `prompts` | `prompts/**/*.md`, `.github/prompts/*.prompt.md`, `commands/**/*.md` | [prompts](Prompts) |
| `files` | none — library files are opt-in | `skill://<library>/<path>` |

Nothing deeper is a skill: `skills/g/b/SKILL.md` is one only when `skills/g` or
`skills/g/b` is declared. A `prompts` or `files` pattern whose last component is
`**` is normalised to `**/*`, because before Python 3.13 a trailing `**` matches
directories only and would silently serve nothing.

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
**`description`** fills in only what the marketplace entry or your config left
empty. **`version`** beats a marketplace entry's, as it does in Claude Code, but
a `version:` you declare on your own plugin beats it. **`skills`**,
**`commands`** and **`agents`** are the components it serves — agents [through their own extension](#agents-experimental)
— and **`mcpServers`** is read for the names of the servers it declares and
nothing more: none is ever started or connected to. Everything else it carries is ignored here.

A plugin you declare against the same repository reads the same manifest, so it
inherits those labels and that version too — which is worth knowing before you
scope by tag, since the helper plugin will answer to the kit's keywords.

`commands` becomes this server's `prompts`: a file is itself, and a directory is
every markdown file in it, subfolders included, which is what a command
directory means to the client that publishes it. Each is a path, never a glob,
as Claude Code reads it: `./cmds/[draft].md` is that one file, and
`./stars/*.md` names nothing. A listed file in a dot folder is served, but a
listed folder skips every hidden folder on its path, its own included, where
Claude Code reads them. An object map is not served: it replaces the
conventions and the plugin notes `commands object map is not served` — see
[Prompts](Prompts#a-commands-object-map). `.` names the plugin root.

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

**Skills.** Every source of folders *adds*: `skills/` first, then the
manifest's `skills`, then the entry's, then your own `skills:`, and the first to
reach a folder claims it. So a kit that keeps one skill outside `skills/` lists
that one and still serves the rest. Only `skills: []` takes them away. An entry
whose `source` is the marketplace's own root and that lists `skills`, as each of
Grafana's seven does, is read the same way: `skills/` holds no skill of its own
there, so its folders are what it serves.

**Commands.** Your own `prompts:` is exactly what it serves. Otherwise a
`commands` in the manifest or the entry *replaces* the conventions: the
manifest's, then the entry's, and nothing from `prompts/` or `commands/` that
they do not name. A `commands/` folder left unread that way is noted.

**Agents** follow the commands rule: an `agents` in the manifest or the entry
replaces the `agents/` folder, the manifest's then the entry's, and an `agents/`
folder left unread that way is noted. A plugin you declare bare, with no
`plugin.json`, has no agents at all. See [Agents](#agents-experimental).

Your own `prompts:` wins over the manifest; your own `skills:` adds to it.
Declaring `skills:` and leaving `prompts` out is a plugin whose extra skills you
chose and whose commands its author did.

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
- a `commands` object map, which is not served, a listed `commands` file that is
  not in the plugin — `commands entry 'cmds/gone.md' is not in the plugin` —
  an `agents` item that is not a `.md` file, or one that is not in the
  plugin — `agents entry 'agents/gone.md' is not in the plugin`;
- a default `commands/` or `agents/` folder that a `commands` or `agents` key
  leaves unread — `Default commands/ folder is ignored because the manifest sets
  "commands"`. A key that names a path in the folder, such as
  `"agents": ["./agents/reviewer.md"]`, reads it and earns no note;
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

So it is what that placeholder becomes here, when the plugin layer's build is
made:

| Placeholder | Becomes | Where |
|---|---|---|
| `${CLAUDE_PLUGIN_ROOT}` | `skill://<library>` | a `SKILL.md` body, a prompt body, an agent body |
| `${CLAUDE_SKILL_DIR}` | `skill://<library>/<folder>/<name>` | a `SKILL.md` body — a command is not a skill |
| `${CLAUDE_PLUGIN_ROOT}/<skill dir>/…` | `skill://<library>/<folder>/<name>/…` | a `SKILL.md` body, a prompt body, an agent body — a skill of the same plugin only |

A body that writes `${CLAUDE_PLUGIN_ROOT}/shared/tokens.md` therefore renders
as an address a reader can actually read, and one that writes
`${CLAUDE_PLUGIN_ROOT}/skills/drawio/references/xml.md` for a skill of its own
plugin renders as `skill://drawio/drawio/references/xml.md`. Every other `${…}`
belongs to the client and is left exactly as written — see [Prompts](Prompts).

A plugin-qualified skill name, `<plugin>:<skill>` or `/<plugin>:<skill>`, in a
`SKILL.md` body, a prompt body or an agent body becomes that skill's address:
`drawio:drawio` reads as `skill://drawio/drawio/SKILL.md`. It is looked up in
the same library, the body's own plugin first, and among skills in scope only. A
name that matches nothing, or matches two skills, stays as written, and so do a
command such as `/kit:deploy` and a bare skill name. A skill and a command of one
name read as the skill, as they do in Claude Code.

**A file under the plugin root is readable even when nothing listed it.** Any
non-hidden file under the root, except an [agent's](#agents-experimental) file,
can be read at `skill://<library>/<path>`, and at
`skill://<library>/<folder>/<skill>/<path>` when the skill itself has no file at
that path. That is what makes a skill citing `shared/api.md` from its
repository's root resolve rather than dangle. The `files:` globs are still what
`_files.md` *lists*: the fallback is for a citation that would otherwise miss,
not a way to publish a tree by accident.

## Agents (experimental)

A Claude Code plugin can ship subagents: markdown files whose frontmatter names
one and says when to use it, with the agent's system prompt as the body. kb
serves them through the draft MCP Agent Discovery extension
(`io.modelcontextprotocol/agents`, agents-wg proposal 0000 at `137d88b`), as
`agents/list` and `agents/get`, through kubed-mcp's plugin layer, the same one
that serves its skills. **The extension is experimental**, and kb follows that
draft as written. It serves definitions only: the host builds and runs the
agent.

A client that never calls either method sees exactly the server it saw before.
Agents add no resource row, no tool, no prompt and no line of the server
instructions.

### Which files are agents

Only a Claude-format plugin has agents: one with a `plugin.json`, or one out of
a marketplace. Its agents are every `*.md` under `agents/`, subfolders included,
unless its manifest or its entry lists `agents` — then the list is all of them,
as [above](#how-they-merge). A plugin you declare yourself, with no
`plugin.json`, has none, whatever its tree holds.

```markdown
---
name: diagrammer
description: Draws and edits draw.io diagrams.
model: sonnet
---
Read ${CLAUDE_PLUGIN_ROOT}/skills/drawio/SKILL.md before the first drawio call.
```

The frontmatter needs a `description` that is not blank, and it has to be
something JSON can carry. A file with no `name` is served under its file's stem.
The plugin layer is the one reader that decides: a file it refuses — no
frontmatter, frontmatter that is not a mapping or has no JSON form, a `name`
that is not a string, a blank `description`, a name with whitespace, a control
or other invisible character, `/`, `@` or `:` in it, a name an earlier file of
the same plugin already took, or bytes that are not UTF-8 — is a `skipped` row under its plugin in
[`/health`](Operations), with the layer's reason; it never costs the plugin
anything else. So is one kb cannot read itself, such as a link out of the
plugin. An agent file the layer finds that kb's harvest did not is not served,
and the log says so once.

### Names

An agent is named by its library, as a prompt is:

| In library `kit` | Served as |
|---|---|
| `agents/diagrammer.md`, `name: diagrammer` | `kit_diagrammer` |
| `agents/db/migrate.md`, `name: migrator` | `kit_db_migrator` — one segment per folder below `agents/` |
| the same file, listed in `agents: ["./agents/db/migrate.md"]` | `kit_migrator` — a listed file adds no folders |
| a later plugin `extra`'s `agents/diagrammer.md` | `kit_diagrammer@extra` |
| `agents/x.md` in a plugin declared bare | nothing |

A clash keeps both. The first plugin in the library's order keeps the short
name, a later one's agent is served as `<name>@<plugin name>`, and the
library's `renamed` in `/health` says who holds the short one. If that name is
taken too, only that agent is left out, and the library's `unserved` says why.
Two files of one plugin with one name are a `skipped` row for every one after
the first, in path order.

kb stores no owner, so the one promise is about order: **a plugin appended to a
library never renames an agent.** One put ahead of the others, a reordered
library, or the first claimant's agent going away can.

A name is the library's, not the caller's. A client scoped to `extra` alone
still sees `kit_diagrammer@extra`.

### What `agents/list` and `agents/get` return

`agents/list` is one card per agent in the caller's [scope](Scoping#agents), in
name order: its `name`, its `description` with the whitespace collapsed, and its
`capabilities` when the frontmatter's are a list of strings, else `[]`. It is
one page, and a `cursor` is refused.

`agents/get {name}` is the definition:

| Field | Is |
|---|---|
| `agent` | the name |
| `instructions` | the body, with `<plugin>:<skill>` names and `${CLAUDE_PLUGIN_ROOT}` rendered as a [prompt's](#the-plugin-root) is and every other `${…}` left as written, trimmed; left out when the body is blank |
| `modelRoutingHint` | from `model`, by family, alias or full id: `opus` is `{"role": "large", "vision": false}`, `sonnet` `medium`, `haiku` `small`, the first of them among `model`'s words of letters and digits (so `opus4` names none); left out for `inherit`, no `model`, or anything else |
| `tools` | `[]`, always |
| `_meta["io.kubed.mcp-kb/agent"]` | kb's: its `plugin` id, `library`, `path` below the plugin root, `frontmatter` verbatim as the plugin layer parses it, `servers`, and `skills`: the frontmatter's `skills` resolved to addresses among the agent's own plugin's skills |
| `_meta["io.kubed/agent"]` | the plugin layer's: `frontmatter`, and `skills` as the `SKILL.md` URIs of the agent's own plugin's skills it names |

Both answers carry `resultType: "complete"`, `ttlMs: 0` and
`cacheScope: "private"`. A name that does not exist and one outside the
caller's scope fail alike: `-32602`, `Agent not found`,
`data: {"reason": "agent_not_found"}`.

On a `cache: live` source, every request that reads skills or agents under a
scope admitting the plugin starts a background revalidation of its agent files.
An edit is served by `agents/list` and `agents/get` alike **from the first
request after the background revalidation that finds it**. An edit of the
frontmatter `name` serves the agent under its new name without a refresh, and a
later plugin's agent it now clashes with is renamed.

An edit that leaves the file no longer an agent — unreadable, not UTF-8,
frontmatter missing, not a mapping or with no JSON form, or a `name` or
`description` it would be refused for — is refused. The plugin keeps its last
good build, the agent under its name and the plugin's skills and prompts
included, and the log carries one warning. It tries again when a file of the
plugin changes. An edit that gives an agent the name another file of its plugin
serves still reads, so nothing is kept: from the first request after the
background revalidation that finds it the first of the two in path order is
served and the other is skipped. One whose new name is taken in the library, its
`<name>@<plugin>` too, still reads as well: from the first request after the
background revalidation that finds it that agent is the library's `unserved`, as
a refresh would leave it. A refresh reads the plugin from its source, and has no
earlier build to keep.

### kb never runs a plugin's MCP servers

An agent's tools mostly belong to the MCP servers its plugin declares, in a
`.mcp.json` or under `mcpServers`. kb reads their names and nothing else, into
`servers`, so a host or a gateway can find them. It never starts, connects to
or forwards one. That is why `tools` is empty: the extension allows only tools
from kb's own `tools/list`, and these belong to other servers.

### Agent files are not `skill://` files

An agent's file reads at `agent://<namespace>/<path>`, its plugin's namespace
in the library and its path below `agents/`, as the plugin layer builds it. A
file from a listed folder sits below that folder, a listed file outside both
below the plugin root, and a renamed agent at
`agent://<namespace>/<name>@<plugin>.md`. It
is unlisted, and held to the caller's scope as `agents/get` is. The plugin-root
fallback [above](#the-plugin-root) never reads a Claude-format plugin's
`agents/` folder or a file its `agents` lists, so
`skill://kit/agents/diagrammer.md` is not found. A `files:` glob you write that
names one still serves it, as a library file: the config is your word.

`/health` counts `agents` at the top, under each plugin and under each library,
as what the plugin layer serves. A plugin no library serves counts the agent
files found.

## Rules

Rules are `rules/**/*.md` in any plugin kb serves, and a plugin that ships only
rules is served. A rule is always on, or scoped by paths, as Claude Code's are.
Give it `paths:` (or `globs:`), a list of globs or one comma-separated string,
and it applies to the files they match; give it `alwaysApply: true`, or no
frontmatter at all, and it always applies. A `trigger:` of `always_on` or `glob`
is still read as written. A rule meant to apply on its description or by hand
(`trigger: model_decision` or `manual`, or `alwaysApply: false` with no globs)
is not served, and the log says to write it as a skill or a command instead.
Quote a glob that starts with `*` (`paths: ["**/*.yaml"]`), because YAML reads
an unquoted `*` as an alias and the file is skipped:

```markdown
---
paths: ["**/*.yaml"]
description: How we write Kubernetes manifests
---
```

A rule reads at `rule://<namespace>/<path below rules/>`. List the rule files
with `Kb-Listed: rules`, fetch them with the `rules/list` and `rules/get`
requests, or follow the `Rules:` line of the server's instructions. A rule is
held to the caller's scope as its plugin is. kb renders nothing in a rule: a
`<plugin>:<skill>` name and `${CLAUDE_PLUGIN_ROOT}` come out as written.

Claude Code loads no rules from a plugin, so these are for the clients that
read them through MCP. The rest of what a rule is, and how a client applies
one, is on quick-mcp's [`rules`](https://github.com/kubed-io/quick-mcp/wiki/rules)
page.

---

[Home](Home) · [Config file](Config-File) · [Sources](Sources) · [Libraries](Libraries) · [Skills](Skills) · [Configuration](Configuration)
