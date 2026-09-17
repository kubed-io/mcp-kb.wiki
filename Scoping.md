# Scoping

One server can serve several clients, each a different slice of the catalogue.
The slice is set **once, in the client's connection config**, and it is a ceiling
the model cannot widen past.

| On the MCP URL | Header | Sees |
|---|---|---|
| `?library=grafana` | `X-Skill-Library` | that whole library |
| `?library=grafana/grafana-lgtm` | `X-Skill-Library` | one folder of it |
| `?tags=ops,ui` | `X-Skill-Tags` | anything carrying **any** of those tags, across libraries |
| `?library=grafana&tags=ops` | both | the tagged part of that one library |

Neither is set by default, and a request that sets neither sees everything the
server has.

## Library: a library, or a library and a folder

`library` is a path: `<library>` on its own is the whole library,
`<library>/<folder>` is the skills below that folder path, matching the
folder's own prefix and anything nested under it.

```
?library=grafana                    the whole library
?library=grafana/grafana-lgtm       one folder of it
```

**A bare folder name is not a library.** `?library=grafana-lgtm` does not fall
back to searching every library for a folder called that — folder names repeat
across libraries and are not addresses on their own, so a selector meaning "the
folder, wherever it is" would have to guess which library it meant. It is
refused as a library that does not exist (see below). Name the library first:
`grafana/grafana-lgtm`. See [Skills](Skills) for how
the same path names the folder's own `_index.md`.

A folder selector narrows **skills** by that path directly. Prompts and
library-level files have no folder of their own, so under a folder selector
they come only from the **sources** that contribute a skill under it — a
prompts-only source in the same library but no skill in that folder is left
out. Under a bare library selector every source of the library counts, prompts
and files included.

## Tags: any-of, across libraries

Tags cut sideways. `?tags=ops,ui` admits anything carrying `ops` **or** `ui`,
whichever library it is in. Comma-separated, whitespace ignored.

Every skill carries its library, its source name, the literal `skill`, and the
tags declared on both the library and the source. Every prompt carries the same
with `prompt` in place of `skill`. So tags are already useful before you declare
any:

```yaml
libraries:
- name: grafana
  tags: [observability]
- name: loki-notes
  tags: [observability]

sources:
- name: grafana
  url: github://grafana/skills
  tags: [vendor]
```

`?tags=observability` now reaches both libraries; `?tags=vendor` reaches only
what came from that source.

## Both: narrowed within the library

Given both, the tags narrow **inside** the library rather than adding to it.
`?library=grafana&tags=ops` is the `ops`-tagged part of `grafana`, never
`grafana` plus everything else tagged `ops`.

## A scope that names nothing is refused

A scope is checked against what it names before anything is served. A library
no source joins, a folder no skill of that library sits under, a skill's path
given as a folder, a tag nothing carries, or a library and tags that share
nothing: every request fails with invalid params (-32602), and the message says
what there is instead:

```
?library=grafna    The scope names library 'grafna', and there is no such
                   library. The libraries are: grafana, kubed, n8n, penpot,
                   superpowers.
```

A client configured with a typo then fails to connect and says why, rather than
connecting to what looks like a server with no skills. The names in that message
are the operator's own config, and only a scope that selects nothing gets them;
a working scope still learns nothing about what is outside it.

A library whose sources are all down right now, or up with nothing in them yet,
is not refused. It exists, it is only empty, and `/health` says why; a client pinned to it connects and sees
nothing until it comes back.

## A header beats the URL

Where both are present for the same setting, the header wins. That is the
mechanism that makes a scope a ceiling rather than a suggestion:

- **The URL is where a caller names itself.** Good when one credential is shared
  and each consumer wants a different slice.
- **The header is where an administrator pins a setting.** Good when one
  credential should mean one slice no matter who holds it — in n8n, a Header
  Auth credential on the MCP Client Tool node.

Either way it is a **plumbed constant**, not something the model fills in. There
is no tool argument that takes a library or a tag, and no way for a model to ask
for material it was not given: a URI outside the scope resolves to nothing, and
so does a name that never existed. A scoped client cannot confirm another
library's contents from the shape of an error.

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
is not a scope — it is **a config that lists fewer sources**. A scope is about
attention; the config is about reach.

---

[Home](Home) · [Installing](Installing) · [Skills](Skills) · [Prompts](Prompts)
