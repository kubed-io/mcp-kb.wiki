# Plugins

A **plugin** is a folder of skills and prompts. A **library** is the first
segment of every URI served, and is a query over plugins. Between them they are
what the config is for; where the bytes come from is [Sources](Sources), and
every field is in [Configuration](Configuration).

```yaml
sources:
- name: github
  url: git+https://github.com

plugins:
- name: house-runbooks
  description: How we run things here.
  category: operations
  tags: [homelab, runbooks]
  source: github://acme/handbook//runbooks?ref=main
  skills: ["*"]
  prompts: []

libraries:
- name: grafana
  description: Observability skills — Grafana, Loki and friends.
  source: github://grafana/skills?ref=51d33e71e191b409bbd25fc7be2684c610d18166
- name: ops
  description: Everything anybody here publishes about running things.
  plugins: [house-runbooks]
  pluginSelector:
    categories: [operations]
    tags: ["oncall,runbooks", lgtm]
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
| absent | ask the plugin's `plugin.json`, then fall back to the conventions |
| a list | exactly this, instead of the conventions |
| `[]` | serve none of this kind |

The conventions, when nothing says otherwise:

| Kind | Conventions | Served as |
|---|---|---|
| `skills` | `skills/**/SKILL.md`, `.github/skills/*/SKILL.md`, `.claude/skills/*/SKILL.md`, `.agents/skills/*/SKILL.md` | [skills](Skills) |
| `prompts` | `prompts/**/*.md`, `.github/prompts/*.prompt.md`, `commands/*.md` | [prompts](Prompts) |
| `files` | none — library files are opt-in | `skill://<library>/<path>` |

A skills glob may name the `SKILL.md`, the skill's directory, or a directory of
directories; a matched directory contributes every skill beneath it. A pattern
whose last component is `**` is normalised to `**/*`, because before Python 3.13
a trailing `**` matches directories only and would silently serve nothing.

`prompts: []` is the one to remember. A repository of skills usually also keeps
`prompts/` for its own development, and those are not yours to serve.

## The manifest

A plugin that ships a `plugin.json` is telling you what it publishes, so it is
read before the conventions are:

It is looked for at `.claude-plugin/plugin.json` and then `plugin.json`, first
found, and four of its fields are read. **`skills`** and **`commands`** are the
components. **`keywords`** join the plugin's labels — the things a
[`pluginSelector`](Scoping) and a request's `?tags=` match — which is how a kit
that is tagged nowhere else becomes selectable by what its author called it.
**`description`** and **`version`** fill in only what the marketplace entry or
your config left empty: a declared value always wins, and a marketplace entry is
completed, never overridden. Everything else it carries is ignored here.

A plugin you declare against the same repository reads the same manifest, so it
inherits those labels and that version too — which is worth knowing before you
scope by tag, since the helper plugin will answer to the kit's keywords.

`commands` becomes this server's `prompts`: a file is itself, a directory is
every markdown file in it, which is what a command directory means to the client
that publishes it. A path that escapes the plugin root is dropped — a published
manifest is fetched content, and one bad entry must not cost the whole plugin —
while a manifest that is not readable JSON fails the plugin outright and says so
in [`/health`](Operations).

Your own `skills:` or `prompts:` wins over the manifest, per kind. Declaring
`skills:` and leaving `prompts` out is a plugin whose skills you chose and whose
commands its author did.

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

A body that writes `${CLAUDE_PLUGIN_ROOT}/shared/tokens.md` therefore renders as
an address a reader can actually read. Every other `${…}` belongs to the client
and is left exactly as written — see [Prompts](Prompts).

**A file under the plugin root is readable even when nothing listed it.** Any
non-hidden file under the root can be read at `skill://<library>/<path>`, and at
`skill://<library>/<folder>/<skill>/<path>` when the skill itself has no file at
that path. That is what makes a skill citing `shared/api.md` from its
repository's root resolve rather than dangle. The `files:` globs are still what
`_files.md` *lists*: the fallback is for a citation that would otherwise miss,
not a way to publish a tree by accident.

## Libraries

A library has a name, an optional description, and any of three ways to pick
plugins. Their union is the library.

| Written | Means |
|---|---|
| `source: <address>` | a **marketplace**: every entry of the `marketplace.json` published there |
| `plugins: [a, b@other]` | those plugins by name, yours or a marketplace's |
| `pluginSelector: {categories, tags}` | every plugin matching the query, marketplace entries included |

`source` and `pluginSelector` on one library is refused at load: a marketplace
library's shape is the catalogue's, and a query would have to run before the
catalogue had been read. `source` plus a named `plugins:` list is fine — that
adds beside the catalogue without reshaping it.

A library carries **no tags and no category of its own**. Tagging is what a
plugin does, so `?tags=observability` reaches a library only through what its
plugins say, and `?library=grafana` is how a client asks for Grafana. See
[Scoping](Scoping).

### The selector

```yaml
pluginSelector:
  categories: [design, engineering]   # any of these
  tags: ["ui,tokens", penpot]         # (ui and tokens) or penpot
```

Across the two fields it is AND, as in every faceted search: a category and a
set of tags narrow each other. Within `categories` it can only be OR — a plugin
has exactly one category, so "in design *and* engineering" would match nothing,
and a comma in one is refused. Within `tags` a comma means **all of** and
separate items mean **any of**. That is one comma rule for the YAML and for the
query string alike.

What a tag matches is a plugin's `tags` and its `keywords` together: which of
the two a publisher reached for is not a distinction worth making to whoever is
searching.

## Marketplaces

A library whose `source` is an address is read as somebody else's catalogue.

It is looked for at `.claude-plugin/marketplace.json`,
`.github/plugin/marketplace.json` and `.agents/plugins/marketplace.json`, first
found. A library whose `source` holds none of them carries an `error` in
[`/health`](Operations) naming what was looked for, and still serves whatever
its `plugins:` list adds beside it.

Every entry becomes a plugin with the entry's own name, description, category,
tags and version, and an id of **`<entry>@<library>`** — so two catalogues may
publish a `testing` and both are reachable. An entry's own `skills` list is what
that plugin serves, which is how Grafana's seven plugins arrive already split
and how its repository's `template` skill stays out without a glob written here.

Where an entry's `source` may point:

| Form | Read as |
|---|---|
| `"./"`, `"./plugins/x"` | a subdirectory of the marketplace's own tree — one clone for the catalogue and all of it |
| `{source: github, repo, ref\|sha}` | that repository, through your declared git source for github.com |
| `{source: url, url, ref\|sha}` | that repository, through the declared source it sits under |
| `{source: git-subdir, url, path, ref\|sha}` | the same, at `path` inside it |

A catalogue does not get to introduce a host: an entry naming a repository under
no declared source is skipped, because a host is where a credential and a
refresh interval are configured. `npm` and `archive` entries are skipped —
nothing here unpacks a package — and a `command` entry always is, because
**nothing fetched is ever executed**. `strict: false` entries, where the entry
would replace the plugin's own manifest, are skipped until something we pull
publishes one.

Every skip carries its reason under the library's `skipped` in
[`/health`](Operations), so a plugin an operator expected and cannot find says
why, and one bad entry never costs the rest of the catalogue.

## Resolution happens in two phases

1. **Every marketplace is read**, and its entries join the set of known plugins
   beside the ones the config declares.
2. **Every library is resolved** against that whole set: its marketplace's
   entries, then its `plugins:` names, then its `pluginSelector`, deduplicated,
   in that order.

The order is the point. A selector runs over marketplace plugins too, so a query
of your own can regroup somebody else's catalogue into a library of your own
without copying anything.

## A remote plugin is never edited here

No field of a marketplace entry can be overridden. To change anything about one
— its category, its tags, which of its files are served — **declare your own
plugin against the same repository** and pick what you want:

```yaml
plugins:
- name: penpot-shared
  category: design
  source: github://penpot/penpot-ai-kit?ref=efbefc935ee43804502976aa5ec9659a8bb7e207
  skills: []
  prompts: []
  files: ["shared/**/*", "workflows/**/*"]

libraries:
- name: penpot
  source: github://penpot/penpot-ai-kit?ref=efbefc935ee43804502976aa5ec9659a8bb7e207
  plugins: [penpot-shared]
```

The cost is nil in fetches: the address is the same URL at the same ref, so the
catalogue's plugin and yours share one clone. What you get is a plugin that is
yours — your category, your tags, your globs — beside one that stays exactly
what its publisher published.

## When two plugins want one address

Two plugins in one library can mint the same skill URI, the same library-level
file URI or the same prompt name. Only one of the two could ever be read, so the
later one in the library's order **fails in that library** and says what it
collided with, under the library's `conflicts` in `/health`. The earlier one
serves unaffected, and the failed plugin serves normally in every other library
it belongs to.

Inside a single plugin the same clash is not a conflict: the first of two skills
or prompts at one name serves, and each thing left out is listed under that
plugin's `skipped`.

---

[Home](Home) · [Sources](Sources) · [Skills](Skills) · [Scoping](Scoping) · [Configuration](Configuration)
