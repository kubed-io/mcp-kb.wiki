# Skills

Everything this server serves has one address, and reading one is the only
operation there is. A client with MCP resources reads them as resources; one
without reads them with `read_resource`. Same URIs, same answers — see
[Tools](Tools).

The grammar follows the [MCP Skills extension](https://modelcontextprotocol.io/extensions/skills/overview)
(SEP-2640): `skill://<skill-path>/<file-path>`, where the final segment of
`<skill-path>` is the skill's `name` and everything before it is a
server-chosen prefix. This server's prefix is `<library>/<folder>`.

## The grammar

```
skill://<library>/<folder>/<name>/SKILL.md    a skill's instructions
skill://<library>/<folder>/<name>/_manifest   what else that skill ships
skill://<library>/<folder>/<name>/<file>      one of those files
skill://<library>/_index.md                   every skill in the library
skill://<library>/<folder>/_index.md          the skills directly in a folder
skill://<library>/_files.md                   files outside every skill
skill://<library>/<path>                      one of those
```

`<folder>` is the skill's directory below its source's conventional skill root
(`skills/`, `.github/skills/`, `.claude/skills/`, `.agents/skills/`, or the
source root itself) — empty when the skill sits directly in that root, several
segments when it does not. It mirrors the disk layout exactly, which is what
keeps a sibling reference inside a `SKILL.md` — `../other/SKILL.md` — resolving
to the sibling's real address rather than to something this server invented.

`<library>` is the **library** name: the `library:` a source joins, or the
source's own name when it declares none. Two sources feeding one library share
its namespace. A skill is always addressed library-first, so two libraries
shipping a `testing/` skill are two different skills rather than one silently
winning, and a folder name is never enough on its own to pick one out — see
[Scoping](Scoping).

Anything a scope excludes resolves to nothing, exactly as an address that does
not exist does. That conflation is deliberate: knowing a skill's exact URI must
not be enough to confirm it is there.

## Identity is the URI, not the name

A skill's `name` — the one in its frontmatter — is a label, not an identifier.
Two skills named `refunds` at different addresses are both legitimate, and
nothing here treats a bare name as reachable: `skill://grafana/loki` is not an
address, because a name alone does not say which folder or which library.

Reach a skill only by its full URI, whether that URI came from a listing, from
an index, or from a sibling reference inside another skill's file. A URI this
server names — in an index, in an error, in another skill's own text — resolves
exactly as written; it is never a shorthand for something shorter.

## Read down, not across

The listing is **indexes, not skills** — one row per library, one per folder of
skills within a library, and one `_files.md` row for a library that ships
material outside its skills. A dozen rows, whether the catalogue holds nine
skills or ninety.

```
list                                          →  the indexes, ~1.9 KB
read skill://grafana/grafana-lgtm/_index.md   →  the skills in that folder, as URIs
read skill://grafana/grafana-lgtm/loki/SKILL.md → the instructions to follow
```

An index's lines are `<uri>: <description>` rather than `<name>: …`, so reading
one teaches the grammar for the next call. A name would have to be turned back
into an address anyway, and it is not even unique.

`?skills=full` puts every skill's `SKILL.md` in the listing as well, at its
real URI. It exists for clients that sync skills to disk by scanning a listing
for `/SKILL.md`; for anything else it is ~16k tokens per listing for rows the
model was going to narrow down anyway.

## What makes a skill

A directory holding a `SKILL.md` that an `include.skills` glob selects — see
[Sources](Sources). Its frontmatter names it:

```markdown
---
name: loki
description: Query and troubleshoot logs in Grafana Loki.
---

# Loki

…
```

`name` is what appears in the URI's final segment, falling back to the
directory name when the frontmatter has none — which is also why an upstream
whose frontmatter `name` disagrees with its directory name will find that a
`../<dir>/SKILL.md` reference in one of its files does not resolve; the extension
requires the URI's last segment to equal the name for exactly this reason.
`description` is the index row — it is the whole basis on which an agent
decides whether to read the skill, so it is worth the sentence.

**A folder is the directory a skill sits in, below its source's skill root.**
`skills/grafana-lgtm/loki/SKILL.md` is the `loki` skill in the `grafana-lgtm`
folder, addressed `skill://grafana/grafana-lgtm/loki/SKILL.md`; `skills/loki/`
is the `loki` skill in no folder at all, addressed
`skill://grafana/loki/SKILL.md`. A skill is found by the **longest** prefix of
a URI's path that names one, so a skill nested inside another skill's directory
wins over the skill that contains it.

## Directories serve nothing

A library, a folder, or a skill's own root directory is not a file, and reading
one is not found — exactly as on any other skill server built to the
extension. The error names the file to read instead:

```
read skill://grafana                          →  not found: it is a library,
                                                  read skill://grafana/_index.md
read skill://grafana/grafana-lgtm             →  not found: it is a folder,
                                                  read its _index.md
read skill://grafana/grafana-lgtm/loki        →  not found: it is a skill's
                                                  directory, read its SKILL.md
                                                  or its _manifest
```

The hint is answered from what the caller's scope can see, so it never confirms
a directory the caller could not otherwise list. When a client's host
implements `resources/directory/read` these become real directory listings;
until then they are addresses with nothing behind them, and the hint is the
only way a caller learns what to read next.

## `_manifest` — what else a skill ships

```
read skill://grafana/grafana-lgtm/loki/_manifest
```

```json
{
  "skill": "grafana/grafana-lgtm/loki",
  "files": [
    {"path": "references/logql.md", "size": 8142, "hash": "sha256:…"}
  ]
}
```

Path, size and hash for every regular file in the skill directory, which is the
shape the ecosystem already reads — a client syncing a skill to disk needs all
three. Then read one by its path under the same skill URI:

```
read skill://grafana/grafana-lgtm/loki/references/logql.md
```

**A skill citing a file is not a reason to fetch it.** Reading is per-URI and
nothing is prefetched; that is the whole point of the manifest being a separate
read. Fetch a reference when you are about to use it.

The manifest applies the same rules the harvest does, so what it advertises is
what the skill actually ships — no dot files, no editor leftovers, nothing
reached through a symlink pointing out of the directory.

## `_files.md` — what a library ships outside its skills

Some libraries factor shared material up out of the individual skills: a
`shared/` directory, a set of workflow documents, a schema several skills cite.
Those are not skills and do not belong inside one, so they are addressed at the
library level, keeping their path from the source root:

```
read skill://penpot/_files.md          →  the URIs
read skill://penpot/shared/api.md      →  one of them
```

They are opt-in: a source serves them only where `include.files` names them,
because `files` has no conventions. A library with none gets no `_files.md`
row — the listing offers one exactly when reading it would return something.

A file inside a skill directory is never a library-level file, and a
library-level file can never sit inside another source's skill directory —
that is a conflict a later source loses, see [Sources](Sources). The two
spaces cannot overlap, so which one a URI means is never ambiguous.

## Media types

A read returns `text/markdown` unless the path says otherwise — `_manifest` is
`application/json`, and anything with a known extension gets its own type.
Defaulting to markdown rather than `application/octet-stream` matters: a client
told "octets" may decline to show a file it could perfectly well read.

---

[Home](Home) · [Sources](Sources) · [Scoping](Scoping) · [Tools](Tools)
