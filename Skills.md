# Skills

Everything this server serves has one address, and reading one is the only
operation there is. A client with MCP resources reads them as resources; one
without reads them with `read_resource`. Same URIs, same answers — see
[Tools](Tools).

## The grammar

```
skill://<selector>                    an index: a library, or one of its groups
skill://<library>/<skill>             that skill's instructions (SKILL.md)
skill://<library>/<skill>/SKILL.md    the same thing, said in full
skill://<library>/<skill>/_manifest   what else that skill ships
skill://<library>/<skill>/<path>      one of those files
skill://<library>/_files              what the library ships outside its skills
skill://<library>/<path>              one of those
```

**One segment is an index, two or more is content.** That is the only rule
needed to tell them apart, and it is why a group's index lives in the library's
own namespace — `skill://grafana-lgtm`, not under `skill://grafana/`.

`<library>` is the **library** name: the `library:` a source joins, or the source's
own name when it declares none. Two sources feeding one library share its
namespace. A skill is always addressed library-first, so two libraries shipping
a `testing/` are two different skills rather than one silently winning.

Anything a scope excludes resolves to nothing, exactly as a name that does not
exist does. That conflation is deliberate: knowing a skill's exact name must not
be enough to confirm it is there. See [Scoping](Scoping).

## Read down, not across

The listing is **indexes, not skills** — one row per library, one per group
within a library, and one `_files` row for a library that ships material outside
its skills. A dozen rows, whether the catalogue holds nine skills or ninety.

```
list                            →  the indexes, ~1.9 KB
read skill://grafana-lgtm       →  the skills in that group, as URIs
read skill://grafana/loki       →  the instructions to follow
```

An index's lines are `<uri>: <description>` rather than `<name>: …`, so reading
one teaches the grammar for the next call. A name would have to be turned back
into an address anyway, and across libraries it is not even unique.

`?skills=full` puts every skill's `SKILL.md` in the listing as well. It exists
for clients that sync skills to disk by scanning a listing for `/SKILL.md`; for
anything else it is ~16k tokens per listing for rows the model was going to
narrow down anyway.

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

`name` is what appears in the URI, falling back to the directory name when the
frontmatter has none. `description` is the index row — it is the whole basis on
which an agent decides whether to read the skill, so it is worth the sentence.

**A group is the directory a skill sits in**, unless that directory is one of
the conventional skill roots (`skills/`, `.github/skills/`, `.claude/skills/`,
`.agents/skills/`, or the source root itself). So `skills/lgtm/loki/` is the
`loki` skill in the `lgtm` group; `skills/loki/` is the `loki` skill in no group
at all, which means its library's own. That is what makes `skill://grafana-lgtm`
addressable without anyone declaring it.

## `_manifest` — what else a skill ships

```
read skill://grafana/loki/_manifest
```

```json
{
  "skill": "grafana/loki",
  "files": [
    {"path": "references/logql.md", "size": 8142, "hash": "sha256:…"}
  ]
}
```

Path, size and hash for every regular file in the skill directory, which is the
shape the ecosystem already reads — a client syncing a skill to disk needs all
three. Then read one by its path under the same skill URI:

```
read skill://grafana/loki/references/logql.md
```

**A skill citing a file is not a reason to fetch it.** Reading is per-URI and
nothing is prefetched; that is the whole point of the manifest being a separate
read. Fetch a reference when you are about to use it.

The manifest applies the same rules the harvest does, so what it advertises is
what the skill actually ships — no dot files, no editor leftovers, nothing
reached through a symlink pointing out of the directory.

## `_files` — what a library ships outside its skills

Some libraries factor shared material up out of the individual skills: a
`shared/` directory, a set of workflow documents, a schema several skills cite.
Those are not skills and do not belong inside one, so they are addressed at the
library level.

```
read skill://penpot/_files          →  the URIs
read skill://penpot/shared/api.md   →  one of them
```

They are opt-in: a source serves them only where `include.files` names them,
because `files` has no conventions. A library with none gets no `_files` row —
the listing offers one exactly when reading it would return something.

A file inside a skill directory is never a library-level file. The two spaces
cannot overlap, so which one a URI means is never ambiguous.

## Media types

A read returns `text/markdown` unless the path says otherwise — `_manifest` is
`application/json`, and anything with a known extension gets its own type.
Defaulting to markdown rather than `application/octet-stream` matters: a client
told "octets" may decline to show a file it could perfectly well read.

---

[Home](Home) · [Sources](Sources) · [Scoping](Scoping) · [Tools](Tools)
