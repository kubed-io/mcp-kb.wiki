# Plugins

Declare a plugin to serve a folder of skills and prompts: point at a path under a [source](Sources),
add a description, a category and tags, and a [library](Libraries) can pick it up. Every field is in
[Configuration](Configuration#pluginconfig).

```yaml
plugins:
- name: house-runbooks
  description: How we run things here.
  category: operations
  tags: [homelab, runbooks]
  source: github://acme/handbook//runbooks?ref=main
  prompts: []
```

Replace `acme/handbook` with your own repository. The snippet goes in a config that declares the
`github` source (`name: github`, `url: git+https://github.com`; [Sources](Sources) has it), and a
library has to list the plugin before anything is served. [The config file](Config-File) shows the
four lists together.

With no `skills:` key the plugin serves each folder in its `skills/` directory that holds a
`SKILL.md`. To serve a folder somewhere else as well, add it to `skills:` (see
[What a plugin serves](#what-a-plugin-serves)). `prompts: []` turns the prompts off: a repository of
skills often keeps a `prompts/` folder for its own development, and you don't want to serve that.

The metadata fields (`description`, `category`, `tags`, `keywords`, `version`) are the ones
[Claude Code][]'s marketplace entries use. A plugin you declare and one read out of somebody's
`marketplace.json` are the same kind of thing, and a query can't tell them apart.

## The address

A plugin's `source` is an address, not a URL:

```text
<source>://<path>[//<subdir>][?ref=<ref>]
```

The scheme is the name of a declared source, so `github://grafana/skills` means the path
`grafana/skills` under the source called `github`. The one built-in is `file://`, which needs no
source entry and takes an absolute path: `file:///srv/prompts/grafana`. The folder has to exist,
or the plugin fails with "is not a directory".

`//` opens a subdirectory and `?ref=` pins a revision. That is the grammar of HashiCorp's
go-getter, which [Kustomize][] and Terraform also read, so `github://acme/handbook//runbooks?ref=main`
means here what it means there. `?ref=` needs a git source. Anything else in the query is refused,
so a mistyped `?rev=` can't quietly serve the default branch.

The subdirectory is not part of the fetch. The server fetches the path and the ref, and the
subdirectory only says where to look inside the result. Two plugins on one repository at one ref
are one clone and one export, however many libraries they end up in, which keeps a seven-entry
catalogue cheap. [Sources](Sources#a-fetch-is-one-url-at-one-ref) has the detail.

## What a plugin serves

`prompts` and `files` are lists of glob patterns, relative to the plugin root. `skills` is a list
of folders, found the way Claude Code finds them: each folder is a skill when it holds a
`SKILL.md`, and otherwise it holds skills one level down. `skills` never takes a glob. An item
holding `*`, `?` or `[` is refused when the config loads, with `skills item '<item>' is a folder,
not a glob`.

Each key has three states:

| The key | `prompts`, `files` | `skills` |
|---|---|---|
| absent | the conventions and the plugin's `plugin.json`, merged as [below](#how-they-merge) | each folder in `skills/`, then the manifest's and the entry's folders |
| a list | exactly these patterns, instead of the conventions | these folders as well, after the manifest's and the entry's |
| `[]` | serve none of this kind | serve no skill, and no agent either |

Write a `skills:` item as `./extra`, starting with `./`. One without it is served and logged as a
warning.

When nothing says otherwise, the conventions are:

| Kind | Conventions | Served as |
|---|---|---|
| `skills` | each folder directly in `skills/` holding a `SKILL.md` | [skills](Skills) |
| `prompts` | `prompts/**/*.md`, `.github/prompts/*.prompt.md`, `commands/**/*.md` | [prompts](Prompts) |
| `files` | none: library files are opt-in | `skill://<library>/<path>` |

Nothing deeper is a skill. `skills/g/b/SKILL.md` is one only when `skills/g` or `skills/g/b` is
declared. A `prompts` or `files` pattern that ends in `**` is read as `**/*`, because before
Python 3.13 a trailing `**` matches directories only and would serve nothing.

## The manifest

A plugin that ships a `plugin.json` says what it publishes, and the server reads it the way Claude
Code does, so one manifest means the same plugin in both places.

The server looks for `.claude-plugin/plugin.json`, then `plugin.json`, and takes the first it
finds. It reads these fields:

- `keywords` are checked for their type and otherwise ignored: they do not tag the plugin for a
  [`pluginSelector`](Scoping) or a request's `?tag=`, so tag the plugin where it is listed.
- `description` fills in only what the marketplace entry or your config left empty.
- `version` beats a marketplace entry's, as it does in Claude Code. A `version:` you declare on your
  own plugin beats both.
- `skills`, `commands` and `agents` are the components it serves. Agents go through
  [their own extension](#agents-experimental).
- `mcpServers` is read for the names of the servers it declares, and nothing else. The server never
  starts or connects to one.
- `dependencies` names the plugins this one needs. A library serves them too; see
  [Libraries](Libraries#dependencies).

Everything else in the manifest is ignored here.

A plugin you declare against the same repository reads the same manifest, so it takes that version
too.

`commands` becomes this server's `prompts`. A file is itself, and a directory is every markdown
file in it, subfolders included, which is what a command directory means to the client that
publishes it. Each is a path, never a glob, as in Claude Code: `./cmds/[draft].md` is that one file,
and `./stars/*.md` names nothing. A listed file in a dot folder is served. A listed folder skips
every hidden folder on its path, its own included, where Claude Code reads them. `.` names the
plugin root. An object map is not served: it replaces the conventions, and the plugin notes
`commands object map is not served` (see [Prompts](Prompts#a-commands-object-map)).

Every path should start with `./`. One that doesn't is served anyway and noted, where `claude plugin
validate` would refuse it, because this server serves and does not validate. A path that escapes the
plugin root is dropped and noted, since a published manifest is fetched content and one bad entry
shouldn't cost the whole plugin. A manifest that isn't readable JSON, or whose `keywords`, `skills`,
`commands`, `agents` or `dependencies` has the wrong type, fails the plugin and says so in [`/health`](Operations).

### How they merge

Two things say what a plugin serves: its `plugin.json`, and either your config (for a plugin you
declare) or its entry in `marketplace.json` (for a plugin out of a marketplace). Per kind, the first
rule that applies decides.

**Skills.** Every source of folders adds: `skills/` first, then the manifest's `skills`, then the
entry's, then your own `skills:`, and the first to reach a folder claims it. A kit that keeps one
skill outside `skills/` lists that one and still serves the rest. Only `skills: []` takes them away.
An entry whose `source` is the marketplace's own root and that lists `skills`, as each of
[Grafana][]'s seven does, is read the same way: `skills/` holds no skill of its own there, so its
folders are what it serves.

**Commands.** Your own `prompts:` is exactly what the plugin serves. Otherwise a `commands` in the
manifest or the entry replaces the conventions: the manifest's, then the entry's, and nothing from
`prompts/` or `commands/` that they don't name. A `commands/` folder left unread that way is noted.

**Agents** follow the commands rule. An `agents` in the manifest or the entry replaces the
`agents/` folder, the manifest's then the entry's, and an `agents/` folder left unread that way is
noted. A plugin you declare bare, with no `plugin.json`, has no agents at all. See
[Agents](#agents-experimental).

Your own `prompts:` wins over the manifest, and your own `skills:` adds to it. Declaring `skills:`
and leaving `prompts` out gives a plugin whose extra skills you chose and whose commands its author
did.

### `strict`

A marketplace entry with `strict: false` says the entry is the plugin's manifest. With no
`plugin.json` beside it, that is what every entry already is, so it loads like any other. Beside a
`plugin.json`, an entry that also lists `skills`, `commands`, `agents`, `hooks`, `outputStyles` or
`themes` is two manifests disagreeing about one plugin. The plugin fails with
`conflicting manifests` in [`/health`](Operations) and the server doesn't guess which one is right.
A `strict: false` entry that lists none of those is ordinary.

### Notes

What a publisher got wrong without costing the plugin is listed under the plugin's `notes` in
[`/health`](Operations), and logged once when it first appears:

- a component path without `./`, or one that leaves the plugin root;
- a `commands` object map, which is not served; a listed `commands` file that isn't in the plugin
  (`commands entry 'cmds/gone.md' is not in the plugin`); an `agents` item that isn't a `.md` file,
  or isn't in the plugin (`agents entry 'agents/gone.md' is not in the plugin`);
- a default `commands/` or `agents/` folder that a `commands` or `agents` key leaves unread
  (`Default commands/ folder is ignored because the manifest sets "commands"`). A key that names a
  path in the folder, such as `"agents": ["./agents/reviewer.md"]`, reads it and earns no note;
- an `mcpServers` that is neither an object nor a path, a server file it names that isn't in the
  plugin, or a `.mcp.json` that isn't a JSON object.

`notes` appears only when there is one, and a note never fails the plugin. A file left out is a
`skipped` row with its path. A note is about the manifest, the entry or the `.mcp.json` itself.

## The plugin root

The plugin root is the fetched tree joined with the address's subdirectory. It is the ceiling for
everything the plugin serves, and it is what `${CLAUDE_PLUGIN_ROOT}` means in Claude Code:
"resources shared between the plugin's skills". When the server builds a plugin, it turns that
placeholder into an address:

| Placeholder | Becomes | Where |
|---|---|---|
| `${CLAUDE_PLUGIN_ROOT}` | `skill://<library>` | any Markdown file of a skill, a prompt body, an agent body, a rule |
| `${CLAUDE_SKILL_DIR}` | `skill://<library>/<folder>/<name>` | any Markdown file of a skill (a command is not a skill) |
| `${CLAUDE_PLUGIN_ROOT}/<skill dir>/…` | `skill://<library>/<folder>/<name>/…` | any Markdown file of a skill, a prompt body, an agent body, a rule, for a skill of the same plugin only |

A body that writes `${CLAUDE_PLUGIN_ROOT}/shared/tokens.md` renders as an address a reader can
read. One that writes `${CLAUDE_PLUGIN_ROOT}/skills/drawio/references/xml.md` for a skill of its own
plugin renders as `skill://drawio/drawio/references/xml.md`. Every other `${…}` belongs to the
client and stays as written (see [Prompts](Prompts)). In a `SKILL.md` or a prompt body, a line that is
only `@${CLAUDE_PLUGIN_ROOT}/<path>` is served as that file's text
([Skills](Skills#claude_plugin_root-and-claude_skill_dir-in-a-body)).

A plugin-qualified skill name, `<plugin>:<skill>` or `/<plugin>:<skill>`, in any Markdown file of a
skill, a prompt body, an agent body or a rule becomes that skill's address: `drawio:drawio` reads as
`skill://drawio/drawio/SKILL.md`. The lookup runs in the same library, the body's own plugin first,
and among skills in scope only. A name that matches nothing, or matches two skills, stays as
written, and so do a command such as `/kit:deploy` and a bare skill name. A skill and a command of
one name read as the skill, as they do in Claude Code.

A name can go on to one of that skill's files, `<plugin>:<skill>/<path>`. It becomes that file's
address: `modeling:uml/references/class.md` reads as `skill://drawio/modeling/uml/references/class.md`.
It does so only when the path is a file of that skill that the caller sees. A folder, an index, the
`_manifest` or a file that isn't there stays as written.

Only a skill's Markdown files (`.md` in any case) are rendered. Its scripts, `.json` and `.yaml` files
are served as written, line endings aside. Each Markdown file's frontmatter is served as written too.

Any non-hidden file under the plugin root can be read at `skill://<library>/<path>`, even when
nothing listed it, except an [agent's](#agents-experimental) file. It also reads at
`skill://<library>/<folder>/<skill>/<path>` when the skill has no file at that path. That is what
lets a skill cite `shared/api.md` from its repository's root and have it resolve. The `files:` globs
still decide what `_files.md` lists: the fallback rescues a citation that would otherwise miss, and
doesn't publish a tree by accident. [Skills](Skills#a-citation-that-misses-is-tried-against-the-plugin-root)
has the rules.

## Agents (experimental)

A Claude Code plugin can ship subagents: markdown files whose frontmatter names one and says when
to use it, with the agent's system prompt as the body. The server serves them through the draft
[MCP][] Agent Discovery extension (`io.modelcontextprotocol/agents`, agents-wg proposal 0000 at
`137d88b`), as `agents/list` and `agents/get`, through [kubed-mcp][]'s plugin layer, the same one that
serves skills. The extension is experimental, and kb follows that draft as written. It serves
definitions only: the host builds and runs the agent.

A client that never calls either method sees the same server it saw before. Agents add no resource
row, no tool, no prompt and no line of the server instructions.

### Which files are agents

Only a Claude-format plugin has agents: one with a `plugin.json`, or one out of a marketplace. Its
agents are every `*.md` under `agents/`, subfolders included, unless its manifest or its entry lists
`agents`, in which case the list is all of them, as [above](#how-they-merge). A plugin you declare
yourself with no `plugin.json` has none, whatever its tree holds.

```markdown
---
name: diagrammer
description: Draws and edits draw.io diagrams.
model: sonnet
---
Read ${CLAUDE_PLUGIN_ROOT}/skills/drawio/SKILL.md before the first drawio call.
```

The frontmatter needs a `description` that isn't blank, and everything in it has to have a JSON
form. A file with no `name` is served under its file's stem.

The plugin layer decides what counts as an agent. A file it refuses is a `skipped` row under its
plugin in [`/health`](Operations), with the layer's reason, and it never costs the plugin anything
else. It refuses a file with:

- no frontmatter, or frontmatter that isn't a mapping or has no JSON form;
- a `name` that isn't a string, or has whitespace, a control or other invisible character, `/`, `@`
  or `:` in it;
- a blank `description`;
- a name an earlier file of the same plugin already took;
- bytes that aren't UTF-8.

A file kb can't read itself, such as a link out of the plugin, is skipped the same way. An agent file
the layer finds that kb's harvest did not is not served, and the log says so once.

### Names

An agent is named by its library, as a prompt is:

| In library `kit` | Served as |
|---|---|
| `agents/diagrammer.md`, `name: diagrammer` | `kit_diagrammer` |
| `agents/db/migrate.md`, `name: migrator` | `kit_db_migrator` (one segment per folder below `agents/`) |
| the same file, listed in `agents: ["./agents/db/migrate.md"]` | `kit_migrator` (a listed file adds no folders) |
| a later plugin `extra`'s `agents/diagrammer.md` | `kit_diagrammer@extra` |
| `agents/x.md` in a plugin declared bare | nothing |

A clash keeps both. The first plugin in the library's order keeps the short name, and a later one's
agent is served as `<name>@<plugin name>`. The library's `renamed` in `/health` says who holds the
short one. If that name is taken too, only that agent is left out, and the library's `unserved` says
why. Two files of one plugin with one name are a `skipped` row for every one after the first, in
path order.

kb stores no owner, so the one promise is about order: a plugin appended to a library never renames
an agent. One put ahead of the others, a reordered library, or the first claimant's agent going
away can.

A name belongs to the library, not the caller. A client scoped to `extra` alone still sees
`kit_diagrammer@extra`.

### What `agents/list` and `agents/get` return

`agents/list` returns one card per agent in the caller's [scope](Scoping#agents), in name order: its
`name`, its `description` with the whitespace collapsed, and its `capabilities` when the
frontmatter's are a list of strings, else `[]`. It is one page, and a `cursor` is refused.

`agents/get {name}` returns the definition:

| Field | Is |
|---|---|
| `agent` | the name |
| `instructions` | the body, trimmed, with `<plugin>:<skill>` names and `${CLAUDE_PLUGIN_ROOT}` rendered as a [prompt's](#the-plugin-root) are and every other `${…}` left as written; left out when the body is blank |
| `modelRoutingHint` | from `model`, by family, alias or full id: `opus` is `{"role": "large", "vision": false}`, `sonnet` is `medium`, `haiku` is `small`, taking the first of them among `model`'s words of letters and digits (so `opus4` names none); left out for `inherit`, no `model`, or anything else |
| `tools` | `[]`, always |
| `_meta["io.kubed.mcp-kb/agent"]` | kb's: its `plugin` id, `library`, `path` below the plugin root, `frontmatter` verbatim as the plugin layer parses it, `servers`, and `skills`: the frontmatter's `skills` resolved to addresses among the agent's own plugin's skills; a deep name, `<plugin>:<skill>/<path>`, resolves to nothing |
| `_meta["io.kubed/agent"]` | the plugin layer's: `frontmatter`, and `skills` as the `SKILL.md` URIs of the skills it names: a bare name is a skill of the agent's own plugin, and `<plugin>:<skill>` is a skill of that plugin in any library the caller sees; a deep name, `<plugin>:<skill>/<path>`, names nothing |

Both answers carry `resultType: "complete"`, `ttlMs: 0` and `cacheScope: "private"`. A name that
doesn't exist and one outside the caller's scope fail alike: `-32602`, `Agent not found`,
`data: {"reason": "agent_not_found"}`.

On a `cache: live` source, every request that reads skills or agents under a scope admitting the
plugin starts a background revalidation of its agent files. `agents/list` and `agents/get` serve an
edit from the first request after the revalidation that finds it. Editing the frontmatter `name`
serves the agent under its new name without a refresh, and a later plugin's agent it now clashes
with is renamed.

An edit that leaves the file no longer an agent is refused. That covers a file that is unreadable,
not UTF-8, missing frontmatter, or has a `name` or `description` it would be refused for. The plugin
keeps its last good build, with the agent under its name and the plugin's skills and prompts, and
the log carries one warning. The server tries again when a file of the plugin changes. A refresh
reads the plugin from its source and has no earlier build to keep.

Two edits still read as an agent, so nothing is kept. From the first request after the
revalidation that finds them:

- an edit that gives an agent the name another file of its plugin serves: the first of the two in
  path order is served and the other is skipped;
- an edit whose new name is taken in the library, its `<name>@<plugin>` too: that agent becomes the
  library's `unserved`, as a refresh would leave it.

### kb never runs a plugin's MCP servers

An agent's tools mostly belong to the MCP servers its plugin declares, in a `.mcp.json` or under
`mcpServers`. kb reads their names into `servers`, so a host or a gateway can find them, and does
nothing else with them. It never starts, connects to or forwards one. That is why `tools` is empty:
the extension allows only tools from kb's own `tools/list`, and these belong to other servers.

### Agent files are not `skill://` files

An agent's file reads at `agent://<namespace>/<path>`: its plugin's namespace in the library, and
its path below `agents/`, as the plugin layer builds it. A file from a listed folder sits below that
folder, a listed file outside both sits below the plugin root, and a renamed agent reads at
`agent://<namespace>/<name>@<plugin>.md`. The file is unlisted, and held to the caller's scope as
`agents/get` is.

The plugin-root fallback [above](#the-plugin-root) never reads a Claude-format plugin's `agents/`
folder or a file its `agents` lists, so `skill://kit/agents/diagrammer.md` is not found. A `files:`
glob you write that names one still serves it, as a library file: the config is your word.

`/health` counts `agents` at the top, under each plugin and under each library, as what the plugin
layer serves. A plugin a library picks that the plugin layer adds in no library counts `0`, and a
plugin no library picks is `listed`, with no counts.

## Rules

A plugin's `rules/**/*.md` are served, and a plugin that ships only rules is served. A rule is
always on, or scoped by paths, as Claude Code's rules are.

- Give it `paths:` (or `globs:`), a list of globs or one comma-separated string, and it applies to
  the files they match.
- Give it `alwaysApply: true`, or no frontmatter at all, and it always applies.
- A `trigger:` of `always_on` or `glob` is read as written.
- A rule meant to apply on its description or by hand (`trigger: model_decision` or `manual`, or
  `alwaysApply: false` with no globs) is not served, and the log says to write it as a skill or a
  command instead.

Quote a glob that starts with `*`, because YAML reads an unquoted `*` as an alias and the file is
skipped:

```markdown
---
paths: ["**/*.yaml"]
description: How we write Kubernetes manifests
---
```

A rule reads at `rule://<namespace>/<path below rules/>`. List the rule files with `Kb-Listed:
rules` (see [Parameters and headers](Parameters-and-Headers)), fetch them with the `rules/list` and
`rules/get` requests, or follow the `Rules:` line of the server's instructions. A rule is held to
the caller's scope as its plugin is. kb renders a rule's body as an agent's: a `<plugin>:<skill>` name, a deep one too, and
`${CLAUDE_PLUGIN_ROOT}` become addresses, and every other `${…}`, `${CLAUDE_SKILL_DIR}` included,
stays as written. The frontmatter is served as written, so the rule's `trigger` never changes. A rule
with no frontmatter is rendered whole.

`/health` counts `rules` as it counts `agents`: at the top, under each plugin and under each
library, as what the plugin layer serves. A rule it does not serve is counted nowhere.

Claude Code loads no rules from a plugin, so these are for the clients that read them through
[MCP][]. The rest of what a rule is, and how a client applies one, is on quick-mcp's
[`rules`][rules] page.

---

See also: [Sources](Sources) for the addresses a plugin reads through, [Libraries](Libraries) for
grouping plugins, [Skills](Skills) for what a plugin's skills look like to a client,
[Prompts](Prompts) for its prompt files.

[Claude Code]: https://code.claude.com/docs/en/overview
[Grafana]: https://grafana.com/
[Kustomize]: https://kustomize.io/
[kubed-mcp]: https://github.com/kubed-io/quick-mcp
[MCP]: https://modelcontextprotocol.io/
[rules]: https://github.com/kubed-io/quick-mcp/wiki/rules
