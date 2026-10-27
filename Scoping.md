# Scoping

One server can serve several clients, each a different slice of the catalogue.
The slice is set **once, in the client's connection config**, and it is a ceiling
the model cannot widen past.

| On the MCP URL | Header | Sees |
|---|---|---|
| `?library=grafana` | `X-Skill-Library` | that whole library |
| `?categories=observability` | `X-Skill-Categories` | every plugin declaring that category, across libraries |
| `?tags=oncall,runbooks` | `X-Skill-Tags` | everything carrying **both** of those tags |
| `?library=grafana&tags=oncall` | all three | the tagged part of that one library |

Nothing is set by default, and a request that sets nothing sees everything the
server has.

## Three selectors, and they narrow together

A **library** is the first segment of every URI, so a scope names one and only
one — several would be a different request. It is matched exactly, by name.

A **category** and a **tag** are the plugin's, and they reach whatever that
plugin serves: its skills, its prompts and its library-level files alike. What
counts as a tag is a plugin's `tags` and its `keywords` together.

Given more than one, they AND: `?library=grafana&categories=observability` is
the observability part of `grafana`, never `grafana` plus everything else
observability.

## A scope names a library, not a folder

`?library=grafana/grafana-lgtm` is refused:

```
A scope names a library, not a folder: use ?categories= or ?tags= to narrow
inside it.
```

Folders keep existing in URIs and in indexes — they are simply not a selector.
A folder name repeats across libraries and is not an address on its own, so
"the folder, wherever it is" would have to guess which library it meant. What a
client wants inside a library is a subject, and a subject is a category or a
tag.

## One comma rule

**A comma inside one value means *all of*. A repeated parameter means *any of*.**
The same rule in the URL and in a library's `pluginSelector`:

```
?tags=oncall,runbooks&tags=lgtm      (oncall AND runbooks) OR lgtm
?categories=design&categories=ops    design OR ops
```

Categories are the exception that proves it. A plugin has exactly one, so a list
can only mean any of them — and a comma in one can never match anything, so it
is refused rather than quietly returning an empty catalogue:

```
A plugin has one category, so 'a,b' matches nothing; repeat ?categories= to
mean any of them.
```

## A scope that names nothing is refused

A scope is checked against what it names before anything is served. A library
the config does not declare, a category no plugin declares, a tag nothing
carries, or a combination nothing satisfies: every request fails with invalid
params (-32602), and the message says what there is instead.

```
?library=grafna       The scope names library 'grafna', and there is no such
                      library. The libraries are: grafana, kubed, n8n, penpot,
                      superpowers.

?categories=obs       The scope names category 'obs', which no plugin declares.
                      The categories are: automation, design, observability.

?library=penpot&tags=oncall
                      The scope names things that exist, but nothing in library
                      'penpot' carries the combination: tags oncall.
```

A client configured with a typo then fails to connect and says why, rather than
connecting to what looks like a server with no skills. The names in that message
are the operator's own config, and only a scope that selects nothing gets them;
a working scope still learns nothing about what is outside it.

A scope is refused for what it **names**, never for what happens to be served
this minute. A library whose plugins are all down right now, or up with nothing
in them yet, is not refused: it exists, it is only empty, and `/health` says
why.

## Addresses follow where kb is served

Two settings shape the addresses kb writes. Like the scope, each is a header or a
URL parameter, and the header wins.

| On the MCP URL | Header | Effect |
|---|---|---|
| `?prefix=kb+` | `X-MCP-Resource-Prefix` | written in front of every resource address in text: `kb+skill://…` |
| `?library=penpot` | `X-Skill-Library` | drops the `<library>/` segment: `skill://penpot-router/SKILL.md`, and the library index is `skill://_index.md` |

A prefix is a letter, then letters, digits, `+`, `-` or `.`, ending in `+`
(`kb+`). Anything else is ignored, as if it were not set. Behind a gateway it
must equal `<target>+`; see [Behind agentgateway](Agentgateway).

An address comes in three kinds:

- **Structured.** The `uri` of a listing row or a `skills/list` entry. A pin
  shortens it; the prefix never appears, because a gateway adds its own.
- **Text.** Anything a client reads: instructions, index bodies, hints, tool
  results, rendered prompts and skill bodies. A pin shortens it and the prefix
  leads it.
- **Incoming.** An address a client sends. `skill://…` and the request's own
  `<prefix>skill://…` are both accepted. With a pin the short form is tried
  first, then the long one, so an old link still reads.

Only an explicit pin shortens. A `categories` or `tags` scope that happens to
select one library does not, so addresses never change shape when a tag starts
matching a second library. A pinned client now sees short addresses; the long
forms still read.

Under a pin the first path segment of a short address sits where a URI host
goes, so a client that normalises URIs (the Python MCP SDK, for one) collapses
`../` links that climb out of a skill before kb sees them. The long form,
`skill://<library>/…`, always resolves them; clients that pass addresses
through unchanged (Claude Code, tools mode) are unaffected.

## What a client sees when it connects

The `instructions` a client receives on connecting are built for that
connection from the libraries its scope selects. A library is selected when at
least one of its skills is in scope, however the scope got there. A library
with nothing in scope is left out.

Each library's section is its [description and notes](Libraries#what-a-library-tells-a-client),
then a pointer to its index:

```
Penpot design tooling.
Start at penpot-router. Call high_level_overview before any Penpot write.
Skills: skill://penpot/_index.md
```

**One library selected.** The section has no heading. When the library has
`listSkills` true (the default) and the client has not declared the
`io.modelcontextprotocol/skills` extension, the pointer also lists every skill
in scope by path, sorted:

```
Skills (skill://penpot/_index.md): penpot-anti-slop, penpot-router, …
```

A scope narrowed by tag lists only the skills it admits. A client that declares
the extension builds its own list from `skills/list`, so it gets no names.

**Several libraries selected.** Each section sits under a `[library]` heading,
in config order, and no names are listed:

```
[grafana]
Grafana, Loki and the rest of the LGTM stack.
Skills: skill://grafana/_index.md

[penpot]
Penpot design tooling.
Skills: skill://penpot/_index.md
```

**None selected.** The footer alone.

The footer comes last and follows the client's mode. It is not configurable;
put anything a library needs to add in its `notes`.

| Mode | Footer |
|---|---|
| Resources (default) | `Read a listed skill at skill://<library>/<path>/SKILL.md; read its _manifest in place of SKILL.md for the other files it ships.` (pinned: `skill://<path>/SKILL.md`; with a prefix, `kb+skill://…`) |
| Tools (`?resources=off`, `X-MCP-Resources: off`) | `Read these with read_resource.` |

A session keeps the text it was given; a reconnect picks up a new one. Claude
Code cuts server instructions at 4,096 characters
(`CLAUDE_CODE_MAX_MCP_DESCRIPTION_LENGTH` changes it), which is why a long
library is better with `listSkills: false`.

## A header beats the URL

Where both are present for the same setting, the header wins. That is the
mechanism that makes a scope a ceiling rather than a suggestion:

- **The URL is where a caller names itself.** Good when one credential is shared
  and each consumer wants a different slice.
- **The header is where an administrator pins a setting.** Good when one
  credential should mean one slice no matter who holds it — in n8n, a Header
  Auth credential on the MCP Client Tool node.

Either way it is a **plumbed constant**, not something the model fills in. There
is no tool argument that takes a library, a category or a tag, and no way for a
model to ask for material it was not given: a URI outside the scope resolves to
nothing, and so does a name that never existed. A scoped client cannot confirm
another library's contents from the shape of an error.

## What it reaches

Everything. Resources, prompts, and all four mirror tools go through the same
scope on every listing and every read — there is no method in the catalogue that
can be called without deciding about it, which is what keeps a second code path
from quietly forgetting.

`/health` is the deliberate exception: it reports the catalogue as loaded,
ignoring any scope headers, because an operator asking what a pod serves wants
the real answer rather than one client's view of it.

## Serving less than you have

A scope narrows what one client sees of a catalogue the server still holds and
still refreshes. When a deployment should not hold something at all, the answer
is not a scope — it is **a config that lists fewer plugins**. A scope is about
attention; the config is about reach.

A third thing sits between them: a library of your own, assembled with a
`pluginSelector`, is a saved query somebody can then pin a client to by name.
See [Libraries](Libraries).

---

[Home](Home) · [Installing](Installing) · [Libraries](Libraries) · [Skills](Skills) · [Behind agentgateway](Agentgateway)
