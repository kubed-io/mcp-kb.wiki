# Scoping

Give each client its own slice of the catalogue by setting a scope on its connection. One server can
then serve many clients, and a client can't widen its scope: the scope is set once, in the client's
connection config, and the model never touches it. The [MCP][] URL carries the scope as a parameter,
and a header can carry it too ([Parameters and headers](Parameters-and-Headers) lists every name).

| On the MCP URL | Header | Sees |
|---|---|---|
| `?library=grafana` | `Kb-Library` | that whole library |
| `?category=observability` | `Kb-Category` | every library listing that category, and every plugin declaring it |
| `?tag=oncall,runbooks` | `Kb-Tag` | everything carrying both of those tags |
| `?library=grafana&tag=oncall` | all three | the tagged part of that one library |

Nothing is set by default, and a request that sets nothing sees everything the server has.

## Two ways in, and a tag to narrow

You say what a client is for in one of two ways: one library, or one category. A tag then narrows
whichever you chose.

A library is the first segment of every URI, so a scope names one and only one. Naming several would be
a different request. A library is matched exactly, by name.

A category reaches a thing when either is true:

- the library it is served from lists the category in its [`categories`](Libraries#categories), or
- the plugin's own `category` is that one.

So `Kb-Category: dev` selects every library listing `dev`, and still selects a plugin that declares
`dev` itself. The check is per library: a plugin served by two libraries is in scope through the one
that lists the category and out of scope through the one that doesn't. Several categories, repeated,
mean any of them.

A tag is the plugin's. A plugin's `tags` and its `keywords` together are its tags, as its declaration
or its marketplace entry gives them (a `plugin.json`'s `keywords` don't count), and a library has
none of its own.

A category or tag reaches whatever the plugin serves: its skills, its prompts, its [agents](#agents)
and its library-level files alike. Given more than one selector, they AND. `?library=grafana&category=observability`
is the observability part of `grafana`, and never `grafana` plus everything else observability.

## A scope names a library, not a folder

`?library=grafana/grafana-lgtm` is refused:

```text
A scope names a library, not a folder: use ?category= or ?tag= to narrow
inside it.
```

Folders still appear in URIs and in indexes, but they aren't a selector. A folder name repeats across
libraries and isn't an address on its own, so "the folder, wherever it is" would have to guess which
library it meant. What a client wants inside a library is a subject, and a subject is a category or a
tag.

## One comma rule

A comma inside one value means all of. A repeated parameter means any of. The same rule holds in the
URL and in a library's `pluginSelector`:

```text
?tag=oncall,runbooks&tag=lgtm        (oncall AND runbooks) OR lgtm
?category=design&category=ops        design OR ops
```

Categories are the exception. A plugin has exactly one, and a library's are a list of single names, so
a list can only mean any of them. A comma in one can never match anything, so it is refused instead of
quietly returning an empty catalogue:

```text
A plugin has one category, so 'a,b' matches nothing; repeat ?category= to
mean any of them.
```

## A scope that names nothing is refused

The server checks a scope against what it names before serving anything. A library the config doesn't
declare, a category no library lists and no plugin declares, a tag nothing carries, or a combination
nothing satisfies: every request fails with invalid params (`-32602`), and the message says what there
is instead.

```text
?library=grafna       The scope names library 'grafna', and there is no such
                      library. The libraries are: grafana, kubed, n8n, penpot,
                      superpowers.

?category=obs         The scope names category 'obs', which no library lists
                      and no plugin declares. The categories are:
                      automation, design, observability.

?library=penpot&tag=oncall
                      The scope names things that exist, but nothing in library
                      'penpot' carries the combination: tags oncall.
```

A client configured with a typo fails to connect and says why, instead of connecting to what looks like
a server with no skills. The names in that message are the operator's own config, and only a scope that
selects nothing gets them. A working scope learns nothing about what is outside it.

A scope is refused for what it names, never for what happens to be served this minute. A library whose
plugins are all down, or up with nothing in them yet, is not refused: it exists and is only empty, and
`/health` says why ([Operations](Operations)).

## Addresses follow where kb is served

One setting shapes the addresses kb writes. It is a header or a URL parameter like the scope, and the
header wins.

| On the MCP URL | Header | Effect |
|---|---|---|
| `?prefix=kb+` | `Kb-Resource-Prefix` | writes a gateway's prefix into every resource address in text |

A prefix is a letter, then letters, digits, `+`, `-` or `.`, ending in `+` (`kb+`). Anything else is
ignored, as if it were unset. Behind a gateway it has to equal `<target>+`; [Behind agentgateway](Agentgateway) sets it up with
[agentgateway][].

The form follows the gateway's. A skill address is written `skill://kb/penpot/…`, and the other kinds
keep the prefix in front: `kb+prompt://…`, `kb+agent://…`, `kb+rule://…`. Before agentgateway 1.8 a
skill was `kb+skill://penpot/…`, and kb still reads that form.

Addresses always keep the library segment, `skill://<library>/…`. A scope, a `Kb-Library` pin included,
narrows what is listed and never changes an address.

An address comes in three kinds:

- Structured: the `uri` of a listing row or a `skills/list` entry. It is unchanged, and the prefix
  never appears, because a gateway adds its own.
- Text: anything a client reads, such as instructions, index bodies, hints, tool results, rendered
  prompts and skill bodies. The prefix leads it.
- Incoming: an address a client sends. `skill://…` and the request's own prefixed form are both
  accepted.

## What a client sees when it connects

The `instructions` a client receives on connecting are built for that connection from the libraries
its scope selects. A library is selected when at least one of its skills is in scope, however the scope
got there. A library with nothing in scope is left out.

Each library's section is its [description and notes](Libraries#what-a-library-tells-a-client), then a
pointer to its index:

```text
Penpot design tooling.
Start at penpot-router. Call high_level_overview before any Penpot write.
Skills: skill://penpot/_index.md
```

One library selected. The section has no heading. When the library has `listSkills` true (the default)
and the client's Via is `mcp`, the pointer also lists every skill in scope by path, sorted:

```text
Skills (skill://penpot/_index.md): penpot-anti-slop, penpot-router, …
```

A scope narrowed by tag lists only the skills it admits. Under `extension` no names are listed, because
`skills/list` lists them.

Several libraries selected. Each section sits under a `[library]` heading, in config order, and no names
are listed:

```text
[grafana]
Grafana, Loki and the rest of the LGTM stack.
Skills: skill://grafana/_index.md

[penpot]
Penpot design tooling.
Skills: skill://penpot/_index.md
```

Prompts, agents and rules. After the pointer, a section gets a `Prompts:` line when a prompt of the
library is in scope, then an `Agents:` line when an agent is, then a `Rules:` line when a rule is. Each
names `prompt://<library>/_index.md` (or `agent://…`, `rule://…`) when the library's main plugin serves
one in scope. Otherwise it names the `_index.md` of each plugin folder that does, in the library's
plugin order. The lines are there in both modes and carry the prefix like every other address:

```text
[grafana]
Grafana, Loki and the rest of the LGTM stack.
Skills: skill://grafana/_index.md
Prompts: prompt://grafana/_index.md
Agents: agent://grafana/k6/_index.md
Rules: rule://grafana/grafana-rules/_index.md
```

None selected. The footer alone.

### Where your client gets its skills

A client says so with `Kb-Via` or `?via=`. An unknown value means `mcp`.

- `mcp` (the default): everything above, unchanged.
- `extension`: for a client that takes skills through the Skills extension. Each section keeps its
  description, its notes and its `Skills:`, `Prompts:` and `Agents:` lines, and never lists skill names.
  The footer is the extension's.
- `local`: for a client that already has its skills. Each section is its description and notes and
  nothing else: no pointers and no footer. A library with neither has no section, and with nothing to
  say at all the instructions are empty.

```text
Penpot design tooling.
Start at penpot-router. Call high_level_overview before any Penpot write.
Skills: skill://penpot/_index.md

Skills arrive through the Skills extension; each reads at skill://<library>/<path>/SKILL.md, and its entry lists the files it ships.
```

Under `local`, `prompts/list` doesn't list the plugins' prompts and `agents/list` is empty.
`skills/list` lists skills only under `extension`, where `resources/list` lists none (unless the client
sends `listed` the same way it sends `via`). They all still work by name or address.

The footer comes last and follows the client's mode. It isn't configurable: put anything a library needs
to add in its `notes`.

| Mode | Footer |
|---|---|
| Resources (default) | `Read a listed skill at skill://<library>/<path>/SKILL.md; read its _manifest in place of SKILL.md for the other files it ships.` (with a prefix, `skill://kb/<library>/<path>/SKILL.md`) |
| Tools (`?resources=off`, `Kb-Resources: off`, or a [VS Code][] client with no setting) | `Read these with read_resource.` |
| Extension (`?via=extension`) | `Skills arrive through the Skills extension; each reads at skill://<library>/<path>/SKILL.md, and its entry lists the files it ships.` |

When the cap (`max`) cut the listing, the text under `mcp` and `extension` says how many of how many
skills are listed, in one line before the footer: `3 of 4 skills are listed; every skill reads through
its library's _index.md.`

A session keeps the text it was given, and a reconnect picks up a new one. [Claude Code][] cuts server
instructions at 4,096 characters (`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` changes it), so a long
library is better with `listSkills: false`.

## A header beats the URL

Where both are present for the same setting, the header wins. That is what makes a scope a ceiling
instead of a suggestion:

- The URL is where a caller names itself. It suits one shared credential where each consumer wants a
  different slice.
- The header is where an administrator pins a setting. It suits one credential that should mean one
  slice no matter who holds it, such as a Header Auth credential on the MCP Client Tool node in
  [n8n][].

Either way the scope is a constant plumbed in by whoever configures the client, and the model doesn't
fill it in. No tool argument takes a library, a category or a tag, so a model can't ask for material it
wasn't given. A URI outside the scope resolves to nothing, and so does a name that never existed, so a
scoped client can't confirm another library's contents from the shape of an error.

[Parameters and headers](Parameters-and-Headers) has every name, the older ones, and the order they win in.

## What it reaches

Everything. Resources, prompts, `skills/*`, `agents/*` and the resource tools go through the same scope
on every listing and every read. No method in the catalogue can be called without deciding about scope,
so a second code path can't quietly forget it.

`/health` is the deliberate exception. It reports the catalogue as loaded and ignores any scope headers,
because an operator asking what a pod serves wants the real answer and not one client's view of it.

## Agents

[`agents/list` and `agents/get`](Plugins#agents-experimental) (experimental, following a draft MCP
extension) take no library, category or tag either: the connection's scope is the only filter. An agent
is in scope when its plugin is, in its library, so a client meant for drawing is configured exactly as
one meant for drawing skills would be. Here `diagrams` selects the `drawio` library's drawio plugin,
whose category is `diagrams` and whose marketplace entry carries the tag `diagrams`:

| On the MCP URL | Header | `agents/list` returns |
|---|---|---|
| `?category=diagrams` | `Kb-Category: diagrams` | `drawio_diagrammer` |
| `?tag=diagrams` | `Kb-Tag: diagrams` | `drawio_diagrammer` |

```text
https://kb.example.com/mcp?category=diagrams
```

An agent outside the scope is `Agent not found`, exactly as a name that never existed. Its frontmatter
`capabilities` are not tags and narrow nothing.

A scope that reaches a plugin of nothing but agents is served, not refused. A refused scope fails both
methods with the same message as every other request.

A scope never changes a name. A client that sees only the later of two plugins shipping a `diagrammer`
sees `drawio_diagrammer@extra`, and can tell that a `drawio_diagrammer` exists somewhere in the library
([Names](Plugins#names)).

## Serving less than you have

A scope narrows what one client sees of a catalogue the server still holds and still refreshes. When a
deployment shouldn't hold something at all, use a config that lists fewer plugins. A scope is about
attention and the config is about reach.

A third option sits between them: a library of your own, assembled with a `pluginSelector`, is a saved
query that a client can then be pinned to by name ([Libraries](Libraries)).

---

See also: [Parameters and headers](Parameters-and-Headers) for every name and value, [Libraries](Libraries)
for `categories` and `pluginSelector`, [Behind agentgateway](Agentgateway) for the prefix, [Installing](Installing)
for connecting a client.

[agentgateway]: https://agentgateway.dev/
[Claude Code]: https://code.claude.com/docs/en/overview
[MCP]: https://modelcontextprotocol.io/
[n8n]: https://n8n.io/
[VS Code]: https://code.visualstudio.com/
