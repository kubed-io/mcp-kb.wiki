# Libraries

Group [plugins](Plugins) into the named sets clients see: a marketplace, a list of plugins, or a
query over categories and tags. A library is the first segment of every address served
(`skill://grafana/…`), and a client sees the catalogue one library at a time. A library holds no
material of its own, and [Configuration](Configuration#libraryconfig) lists every field.

```yaml
marketplaces:
- name: grafana
  source: github://grafana/skills?ref=51d33e71e191b409bbd25fc7be2684c610d18166

libraries:
- name: grafana
  description: Observability skills for Grafana, Loki and friends.
  marketplace: grafana
- name: ops
  description: Everything anybody here publishes about running things.
  plugins: [house-runbooks]
  pluginSelector:
    categories: [operations]
    tags: ["oncall,runbooks", lgtm]
```

The snippets on this page are fragments of a config. Each one goes in a config that declares the
`github` source:

```yaml
sources:
- name: github
  url: git+https://github.com
```

The example above also needs a plugin named `house-runbooks`, which [Plugins](Plugins) shows how
to declare. [The config file](Config-File) shows the four lists together.

A library's `name` can be anything the pattern allows except `mcp-kb`, the server's own name. A
prompt takes its library's name as a prefix, and the server's own name would go without one. A
config that names a library `mcp-kb` is refused at load.

## A library is a namespace with a main plugin on top

A library's main plugin is the first of its plugins named like the library. Failing that, it is the
only entry of the marketplace its `marketplace` names, when that marketplace publishes exactly one,
its skipped entries counted. Otherwise the library has none. The config decides it, never what a
client's scope admits, so a scope never moves an address.

The main plugin's skills sit at `skill://<library>/<name>/…`, and every other plugin's at
`skill://<library>/<plugin name>/<name>/…`: a plugin is a [folder](Skills#the-grammar) of the
library. A plugin in two libraries has a folder in each. The `grafana` library above has no main
plugin, so each of its seven entries is a folder, `skill://grafana/grafana-lgtm/…` among them.

## What a library tells a client

A client's instructions are built from the libraries its
[scope](Scoping#what-a-client-sees-when-it-connects) selects. Three keys shape a library's part:

```yaml
marketplaces:
- name: penpot
  source: github://penpot/penpot-ai-kit?ref=fe4f99e51c7149512d50cd75f0d55204c2458664
- name: grafana
  source: github://grafana/skills?ref=cc33318b60a7fbc2c69a25122164baf00e805f79

libraries:
- name: penpot
  description: Penpot design tooling.
  notes: |
    Start at penpot-router. Call high_level_overview before any Penpot write.
  marketplace: penpot
- name: grafana
  marketplace: grafana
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

A library's `_index.md` opens with the same description and notes, and [`/health`](Operations)
reports the resolved description, so an operator sees the text clients get.

## Three ways to pick plugins

A library has a name, an optional description, and any of three ways to pick plugins. Their union is
the library.

| Written | Means |
|---|---|
| `marketplace: <name>` | every entry of that [marketplace](#marketplaces), in its catalogue's order |
| `plugins: [a, b@other]` | those plugins by id: `a` is yours, `b@other` is entry `b` of marketplace `other` |
| `pluginSelector: {categories, tags}` | every plugin matching the query, marketplace entries included |

`marketplace` and `pluginSelector` on one library is refused at load. The library's shape is the
marketplace's catalogue, and a query would have to run before the catalogue had been read.
`marketplace` plus a `plugins:` list is fine: it adds beside the catalogue without reshaping it. A
`marketplace`, or the `@other` of a `plugins` item, that names no marketplace under `marketplaces:`
is refused at load too, and the error lists the ones declared.

A library has no tags of its own. Tagging is what a plugin does, so `?tag=observability` reaches a
library only through what its plugins say, and `?library=grafana` is how a client asks for Grafana.
[Scoping](Scoping) has the rest.

### Categories

A library can list the categories it answers to, so a client can ask for a kind of library instead of
naming one:

```yaml
marketplaces:
- name: n8n
  source: github://n8n-io/skills?ref=180b8415e3b73f78828cfa01e908e67f89f2a139

libraries:
- name: n8n
  marketplace: n8n
  categories: [dev, automation]
```

`?category=dev` (or `Kb-Category: dev`) then selects every library listing `dev`, and any plugin
whose own category is `dev`. The list labels the library for that scope and nothing else. It
doesn't change a plugin's category, and a `pluginSelector` never reads it. A category has no comma,
so list several instead. `/health` shows a library's `categories`.

### The selector

```yaml
pluginSelector:
  categories: [design, engineering]   # any of these
  tags: ["ui,tokens", penpot]         # (ui and tokens) or penpot
```

Across the two fields it is AND, as in a faceted search: a category and a set of tags narrow each
other. Within `categories` it can only be OR, because a plugin has exactly one category, so "in
design and engineering" would match nothing, and a comma in one is refused. Within `tags`, a comma
means all of and separate items mean any of. That is one comma rule for the YAML and for the query
string.

A tag matches a plugin's `tags` and its `keywords` together, the ones its declaration or its
marketplace entry gives. A `plugin.json`'s `keywords` don't count.

## Marketplaces

A marketplace is somebody else's catalogue of plugins. Declare it once under `marketplaces:`, by a
name of your own and an address, and a library picks from it by that name:

```yaml
marketplaces:
- name: superpowers
  source: github://obra/superpowers?ref=b36e0829c6d0140e93cfef2ca599b1b07d4a7797
  library: true
```

`library: true` serves the marketplace whole, as a library of its name. It is the short form of
`{name: superpowers, marketplace: superpowers}` under `libraries:`, and those libraries come after
the ones written out, in `marketplaces:` order. A library that needs a `description`, `notes`,
`categories` or `listSkills: false` is written out with `marketplace:` instead. A library named like
a `library: true` marketplace is refused at load, and so is `library: true` on a marketplace named
`mcp-kb`.

A marketplace that no library takes whole is still read, so a library can pick its entries by id
or match them with a selector.

The server looks for the catalogue at `.claude-plugin/marketplace.json`,
`.github/plugin/marketplace.json` and `.agents/plugins/marketplace.json`, and takes the first it
finds. A marketplace whose `source` holds none lists no plugin and carries an `error` under
`marketplaces` in [`/health`](Operations) naming what was looked for. A library that takes it whole
(`marketplace: <name>`) carries `marketplace <name> could not be read`, and one that picks an entry
by id gets the missing-plugin error. Either still serves whatever its `plugins:` list adds
beside it.

Every entry becomes a plugin with the entry's own name, description, category, tags and version, and
an id of `<entry>@<marketplace>`, by the name you gave the marketplace. So two catalogues can each
publish a `testing` and both are reachable. A `version` in the plugin's own `plugin.json` beats the
entry's, as in [Claude Code][]. An entry's `skills`, `commands` and `agents` append to what the
plugin's own `plugin.json` lists, if it has one. Skills are found as Claude Code finds them.
[Grafana][]'s seven entries sit at the marketplace's root and each lists its own folders, so they
arrive already split. The repository's `template` skill, which no entry lists and which isn't in
`skills/`, stays out without anything written here. See [Plugins](Plugins#how-they-merge).

Where an entry's `source` can point:

| Form | Read as |
|---|---|
| `"./"`, `"./plugins/x"` | a subdirectory of the marketplace's own tree: one clone for the catalogue and all of it |
| `{source: github, repo, ref\|sha}` | that repository, through your declared git source for github.com |
| `{source: url, url, ref\|sha}` | that repository, through the declared source it sits under |
| `{source: git-subdir, url, path, ref\|sha}` | the same, at `path` inside it |

For the last three, the marketplace's own source serves the entry when its URL fits, and otherwise
the first declared source that fits, in config order. So a private marketplace read through a source
with `auth` fetches its entries on that host with the same credential.

A catalogue can't introduce a host. An entry naming a repository under no declared source is
skipped, because a host is where a credential and a refresh interval are configured. `npm` and
`archive` entries are skipped because nothing here unpacks a package, and a `command` entry always
is, because nothing fetched is ever executed. A `strict: false` entry loads, unless it lists
components beside the plugin's own `plugin.json`. See [Plugins](Plugins#strict).

Every skip carries its reason under the marketplace's `skipped` in [`/health`](Operations), so a
plugin you expected and can't find says why, and one bad entry never costs the rest of the
catalogue.

### Moving a library's `source`

A library no longer takes `source`. A config whose library has one is refused at load with
`source is no longer a library key: declare the marketplace under marketplaces`. Move the address
to a marketplace named like the library:

```yaml
# Before
libraries:
- name: superpowers
  source: github://obra/superpowers?ref=b36e0829c6d0140e93cfef2ca599b1b07d4a7797

# After
marketplaces:
- name: superpowers
  source: github://obra/superpowers?ref=b36e0829c6d0140e93cfef2ca599b1b07d4a7797
  library: true
```

A library with its own `description`, `notes`, `categories` or `listSkills` stays under
`libraries:`, with `marketplace:` in place of `source`:

```yaml
marketplaces:
- name: grafana
  source: github://grafana/skills?ref=51d33e71e191b409bbd25fc7be2684c610d18166

libraries:
- name: grafana
  listSkills: false
  marketplace: grafana
```

With the marketplace named like the library, every id and address stays the same. A `library: true`
library moves after the libraries written out, which changes what a
[listing cap](Skills#read-down-not-across) cuts first; write it out to keep its place. The first
start on the new config downloads once the marketplaces, the plugins your libraries pick and the
ones those depend on, because the config changed.

## Resolution happens in three phases

1. Every marketplace is read, and its entries join the set of known plugins beside the ones the
   config declares.
2. Every library is resolved against that whole set: its marketplace's entries, then its `plugins:`
   names, then its `pluginSelector`, deduplicated, in that order.
3. Only the plugins some library picked, and the plugins those depend on (see
   [Dependencies](#dependencies)), are downloaded and read. The rest stay `listed` on
   [`/health`](Operations): known by name, category and tags, and never fetched.

The order matters. A selector runs over marketplace plugins too, so a query of your own can regroup
somebody else's catalogue into a library of your own without copying anything. And since a library
picks before anything is downloaded, a large marketplace costs only the plugins you take from it.

## Dependencies

A plugin can name the plugins it needs under `dependencies`, in its `plugin.json` or its
marketplace entry. A library that picks it serves those too, in the same library, after its own
picks and at `skill://<library>/<plugin>/…`, and the plugins they depend on in turn:

```yaml
marketplaces:
- name: ts
  source: github://example/talent-show

libraries:
- name: diagrams
  plugins: [drawio@ts]
```

When drawio's `plugin.json` says `"dependencies": ["modeling"]`, `diagrams` serves drawio at
`skill://diagrams/drawio/…` and modeling at `skill://diagrams/modeling/…`. A plugin pulled in is
never the library's main plugin, so even a library named `modeling` serves it in its own folder.

- A bare name, `modeling`, is an entry of the plugin's own marketplace (for a plugin declared under
  `plugins:`, another declared plugin). `modeling@ts` is an entry of a marketplace you declared, which may be named by its name in your
  config, or its catalogue's own.
- kb never adds a marketplace or a source for a dependency. One it cannot find is listed under the
  library's `unresolved`, and the plugin that needs it still serves; see
  [Operations](Operations#something-is-missing).
- `resolveDependencies: false` on a library turns this off for that library alone.
- A dependency may name any marketplace you declared, so a library pinned for a client can serve an
  entry it did not list; turn `resolveDependencies` off where that matters.

## A remote plugin is never edited here

No field of a marketplace entry can be overridden. To change anything about one, such as its
category, its tags or which of its files are served, declare your own plugin against the same
repository and pick what you want:

```yaml
marketplaces:
- name: penpot
  source: github://penpot/penpot-ai-kit?ref=efbefc935ee43804502976aa5ec9659a8bb7e207

plugins:
- name: penpot-shared
  category: design
  source: github://penpot/penpot-ai-kit?ref=efbefc935ee43804502976aa5ec9659a8bb7e207
  skills: []
  prompts: []
  files: ["shared/**/*", "workflows/**/*"]

libraries:
- name: penpot
  marketplace: penpot
  plugins: [penpot-shared]
```

This costs no extra fetch. The address is the same URL at the same ref, so the catalogue's plugin
and yours share one clone. You get a plugin that is yours, with your category, tags and globs,
beside one that stays exactly what its publisher published.

## When two plugins want one address

Two plugins in one library can mint the same skill URI, the same library-level file URI or the same
prompt name, or one can put a skill inside another's. A plugin named like one of the main plugin's
skills does that, since its folder is that skill's address. Only one of the two could ever be read,
so the later one in the library's order fails in that library and says what it collided with, under
the library's `conflicts` in `/health`.

A plugin that kubed-mcp's plugin layer refuses is reported the same way, as `conflict: <reason>`. So
is one whose prompt name an earlier plugin in the library already serves (`conflict: prompt <name> is
already served by plugin <owner>`). Its skills, agents and prompts read as absent in that library and
its counts leave them out, while its library files still serve. The earlier plugin serves unaffected,
and the failed plugin serves normally in every other library it belongs to.

Inside a single plugin the same clash is not a conflict. The first of two skills or prompts at one
name serves, and each thing left out is listed under that plugin's `skipped`.

---

See also: [Plugins](Plugins) for declaring a plugin, [Scoping](Scoping) for what a client reaches,
[Operations](Operations) for `skipped` and `conflicts`, [Sources](Sources) for the addresses.

[Claude Code]: https://code.claude.com/docs/en/overview
[Grafana]: https://grafana.com/
