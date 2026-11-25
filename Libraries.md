# Libraries

A **library** is the first segment of every URI served — `skill://grafana/…` —
and a client sees the catalogue one library at a time. A library holds no
material of its own: it picks [plugins](Plugins), and every field is in
[Configuration](Configuration#libraryconfig).

```yaml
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

A library's `name` may be anything the pattern allows except `mcp-kb`, the
server's own name: a prompt takes its library's name as a prefix, and the
server's own would go without one. A config that names a library `mcp-kb` is
refused at load.

## A library is a namespace, with its main plugin on top

A library's **main plugin** is the first of its plugins named like the library;
failing that, the only entry of a marketplace that publishes exactly one, its
skipped entries counted; otherwise the library has none. It is decided from the
config, never from what a client's scope admits, so a scope never moves an
address.

The main plugin's skills sit at `skill://<library>/<name>/…`, and every other
plugin's at `skill://<library>/<plugin name>/<name>/…`: a plugin is a
[folder](Skills#the-grammar) of the library. A plugin in two libraries has a
folder in each. The grafana library above has no main plugin, so each of its
seven entries is a folder, `skill://grafana/grafana-lgtm/…` among them.

## What a library tells a client

A client's instructions are built from the libraries its [scope](Scoping#what-a-client-sees-when-it-connects)
selects. Three keys shape a library's part:

```yaml
libraries:
- name: penpot
  description: Penpot design tooling.
  notes: |
    Start at penpot-router. Call high_level_overview before any Penpot write.
  source: github://penpot/penpot-ai-kit?ref=fe4f99e51c7149512d50cd75f0d55204c2458664
- name: grafana
  source: github://grafana/skills?ref=cc33318b60a7fbc2c69a25122164baf00e805f79
  listSkills: false
```

| Key | Default | Meaning |
|---|---|---|
| `description` | `""` | Replaces upstream's text |
| `notes` | `""` | Added after the description, configured or upstream |
| `listSkills` | `true` | Whether skill names may be listed in the instructions |

The text is the first non-empty of:

1. the configured `description`;
2. the marketplace's own description (top-level `description`, else `metadata.description`);
3. its plugins' descriptions, one per line in the library's plugin order;
4. nothing, and the section starts at its notes or its pointer.

A library's `_index.md` opens with the same description and notes, and
[`/health`](Operations) reports the resolved description, so an operator sees
the text clients get.

## Three ways to pick plugins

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

A library carries **no tags of its own**. Tagging is what a plugin does, so
`?tag=observability` reaches a library only through what its plugins say, and
`?library=grafana` is how a client asks for Grafana. See [Scoping](Scoping).

### Categories

A library may list the categories it answers to, so a client can ask for a kind
of library rather than naming one:

```yaml
libraries:
- name: n8n
  source: github://n8n-io/skills?ref=180b8415e3b73f78828cfa01e908e67f89f2a139
  categories: [dev, automation]
```

`?category=dev` (or `Kb-Category: dev`) then selects every library listing `dev`,
as well as any plugin whose own category is `dev`. The list labels the library
for that scope and nothing else: it does not change a plugin's category, and a
`pluginSelector` never reads it. A category has no comma — list several instead.
`/health` shows a library's `categories`.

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
publish a `testing` and both are reachable. A `version` in the plugin's own
`plugin.json` beats the entry's, as in Claude Code. An entry's `skills`, `commands`
and `agents` append to what the plugin's own `plugin.json` lists, if it has one.
Skills are found as Claude Code finds them, so Grafana's seven entries, all at
the marketplace's root and each listing its own folders, arrive already split,
and its repository's `template` skill, which no entry lists and which is not in
`skills/`, stays out without anything written here — see
[Plugins](Plugins#how-they-merge).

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
**nothing fetched is ever executed**. A `strict: false` entry loads, unless it
lists components beside the plugin's own `plugin.json` — see
[Plugins](Plugins#strict).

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
file URI or the same prompt name, or one can put a skill inside another's — as a
plugin named like one of the main plugin's skills does, since its folder is that
skill's address. Only one of the two could ever be read, so the later one in the
library's order **fails in that library** and says what it collided with, under
the library's `conflicts` in `/health`. A plugin kubed-mcp's plugin layer
refuses is reported the same way, as `conflict: <reason>`, and so is one whose
prompt name a plugin earlier in the library already serves (`conflict: prompt
<name> is already served by plugin <owner>`). Its skills, agents and prompts
read as absent in that library and its counts leave them out, while its library
files still serve. The earlier one serves unaffected, and the failed plugin serves normally in every other library
it belongs to.

Inside a single plugin the same clash is not a conflict: the first of two skills
or prompts at one name serves, and each thing left out is listed under that
plugin's `skipped`.

---

[Home](Home) · [Config file](Config-File) · [Plugins](Plugins) · [Scoping](Scoping) · [Configuration](Configuration)
