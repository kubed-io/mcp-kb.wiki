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
skill://<library>/_index.md                   the folders and skills in a library
skill://<library>/<folder>/_index.md          the folders and skills in a folder
skill://<library>/_files.md                   files outside every skill
skill://<library>/<path>                      one of those
```

`<folder>` is the skill's **plugin**: empty for the library's main plugin, and
the plugin's name for every other. A library's main plugin is the first of its
plugins named like the library; failing that, the only entry of a marketplace
that publishes exactly one; otherwise the library has none. It never comes from
where the skill sits inside its plugin, so every skill of one plugin shares a
folder, which is what keeps a sibling reference inside a `SKILL.md` —
`../other/SKILL.md` — resolving to the sibling's real address.

`<library>` is the **library** name, which the config declares; the plugins one
library serves share its namespace. A skill is always addressed library-first,
so two libraries shipping a `testing/` skill are two different skills rather
than one silently winning, and a folder name is never enough on its own to pick
one out — see [Scoping](Scoping).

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

The server resolves `.` and `..` in a skill URI itself, so a relative reference
works whether or not the client normalises it:
`skill://grafana/grafana-lgtm/loki/../tempo/SKILL.md` is tempo's instructions.
A `..` that climbs out of a library resolves to another address, read under
your scope like any other; one with nothing left to pop, past `skill://`, reads
as nothing.

## Read down, not across

The listing is **a `SKILL.md` row per skill** — plus one `_files.md` row for a
library that ships material outside its skills. The indexes are not listed: they
read, and are how a client walks down the tree.

```
list                                          →  a SKILL.md row per skill
read skill://grafana/grafana-lgtm/_index.md   →  the skills in that folder, as URIs
read skill://grafana/grafana-lgtm/loki/SKILL.md → the instructions to follow
```

An index lists only what is **directly** under it. The library's is one line per
folder — its `_index.md` and how many skills are in it — then the main plugin's
skills, then `_files.md` when the library ships library files. A folder's index
lists its plugin's skills. Fifty skills in seven folders is seven lines, not
fifty descriptions:

```
# grafana — 50 skills

skill://grafana/grafana-app-sdk/_index.md: 4 skills
skill://grafana/grafana-cloud/_index.md: 19 skills
…
```

An index's lines are `<uri>: <description>` rather than `<name>: …`, so reading
one teaches the grammar for the next call. A name would have to be turned back
into an address anyway, and it is not even unique.

`?listed=` (`Kb-Listed`) chooses the rows instead: `prompts` lists the prompt
files, `agents` the agent files, `rules` the rule files, and `none` lists no
plugin rows at all. A
library's `_files.md` is listed under every choice.

A listing holds at most 100 skills; a client sets its own cap with `?max=<n>` (`Kb-Max`), or `all`
for every one, and the operator sets the default with `DELIVERY_MAX`. The cap keeps the first
skills in the order the server adds plugins: libraries in config order, each library's plugins in
its order, a plugin's skill folders as found, and each folder's skills by name. The rest are left
out of the listing and nothing else: they still read, `skills/get` still answers, and they stay in
their `_index.md`, the index of the library or folder each sits in. So order the config's libraries and each library's plugins to choose what is
left out. A scope cuts from what it admits, and a library's `_files.md` is never cut.

## What makes a skill

A folder holding a `SKILL.md`, found as Claude Code finds one: each folder
directly in the plugin's `skills/`, then each folder the plugin declares — its
`plugin.json`'s `skills`, its marketplace entry's, then a declared plugin's own
`skills:` — which is a skill itself when it holds a `SKILL.md`, and otherwise
holds skills one level down. The first to reach a folder claims it. A folder
named `.…`, or one that is a symlink, is never a skill, and nothing deeper is
found: `skills/g/b/SKILL.md` is a skill only when `skills/g` or `skills/g/b` is
declared. See [Plugins](Plugins). Its frontmatter names it:

```markdown
---
name: loki
description: Query and troubleshoot logs in Grafana Loki.
---

# Loki

…
```

`name` is what appears in the URI's final segment, falling back to the
directory name when the frontmatter has none. It has to keep the
[Agent Skills](https://agentskills.io/specification) naming rule — 1–64
lowercase letters, digits and hyphens, no hyphen first, last or doubled — and
equal the name of the directory it sits in. A skill that breaks either is not
served: it would mint an address that does not resolve, or a
`../<dir>/SKILL.md` reference to it would not. Neither is a skill whose address
one the plugin found earlier already has; the first found serves. Each
one left out is listed, with the reason, under that plugin's `skipped` in
[`/health`](Operations).

A served skill also passes the [Agent Skills](https://agentskills.io/specification)
checks FastMCP applies: frontmatter that is strict YAML (no aliases or
duplicate keys) with a `name` and a `description` of 1–1024 characters, no
symlink, at most 512 files and 16 MiB. A hidden file or folder — one whose name
starts with `.`, at any depth — counts for none of these: it is left out of the
skill, so a `.gitkeep` under `assets/` or a stray `.env` is simply not served,
and the rest of the skill is. One that fails is not served at all — no file of it reads, and no index,
listing or rewritten name points at it — and the server log says why, once. A
live skill edited upstream into one that fails goes the same way until it
builds again. A skill that fails only under one gateway prefix — one that takes
its description past 1024 characters — does not read under that prefix, though
kb's indexes under it still name it.

`description` is the index line and the listing row's description — it is the whole basis on which an agent
decides whether to read the skill, so it is worth the sentence.

**A folder is a plugin, not a directory.** The grafana library has no main
plugin, so its `grafana-lgtm` plugin's `loki` skill is addressed
`skill://grafana/grafana-lgtm/loki/SKILL.md`. In a library whose main plugin
ships a `loki` skill, that one is `skill://<library>/loki/SKILL.md`. A plugin
named like one of the main plugin's skills would put its skills inside that
skill, so it is a conflict, and the later of the two serves nothing in that
library — see [Libraries](Libraries#when-two-plugins-want-one-address).

**A `SKILL.md` below a skill's folder that nothing declares is one of that
skill's files**, read at its address under it and listed in its `_manifest`.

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
a directory the caller could not otherwise list. A folder inside a skill
(`…/loki/references`) names its own `_index.md`.

Each of these is also a real directory, for a client that lists one:
`resources/directory/read` returns its direct children — folders as
`inode/directory`, then skills and files — and an `_index.json` beside it holds
the same array, for a client that can only read. Inside a skill, an `_index.md`
beside each folder lists its children one line each. All of it is answered
under the caller's scope, so a listed child always reads.

`resources/templates/list` answers one template, `skill://{library}/{+path}`, so
a client connected to several servers can tell which one serves `skill://`
addresses. The template reads nothing itself: start at a library's `_index.md`.
Behind a gateway, the gateway prefixes the template and kb prefixes its
description.

## `_manifest` — what else a skill ships

```
read skill://grafana/grafana-lgtm/loki/_manifest
```

```json
{
  "skill": "loki",
  "files": [
    {"path": "SKILL.md", "size": 2310, "hash": "sha256:…"},
    {"path": "references/logql.md", "size": 8142, "hash": "sha256:…"}
  ]
}
```

Path, size and hash for every file a read of the skill serves, which is the
shape the ecosystem already reads — a client syncing a skill to disk needs all
three. `skill` is the skill's `name`. Size and hash describe the bytes a read
returns, placeholders, names and any gateway prefix already applied, so they match the skill's `skills/get` entry and a client can
verify every file. Then read one by its path under the same skill URI:

```
read skill://grafana/grafana-lgtm/loki/references/logql.md
```

**A skill citing a file is not a reason to fetch it.** Reading is per-URI and
nothing is prefetched; that is the whole point of the manifest being a separate
read. Fetch a reference when you are about to use it.

The manifest lists every file the skill serves. A hidden file or folder in it —
a `.env`, a swap file, a `.git/`, a `.gitkeep`, a `.github/` — is not one of
them: it is in no manifest, folder or entry, and reading it answers as for a
file that is not there. A skill holding a symlink is not served at all (see
[above](#what-makes-a-skill)).

## `_files.md` — what a library ships outside its skills

Some libraries factor shared material up out of the individual skills: a
`shared/` directory, a set of workflow documents, a schema several skills cite.
Those are not skills and do not belong inside one, so they are addressed at the
library level, keeping their path from the plugin root:

```
read skill://penpot/_files.md          →  the URIs
read skill://penpot/shared/api.md      →  one of them
```

What `_files.md` lists is opt-in: a plugin's `files:` globs name them, because
`files` has no conventions. A library whose plugins name none gets no
`_files.md` row — the listing offers one exactly when reading it would return
something.

## A citation that misses is tried against the plugin root

A skill usually cites shared material the way its repository is laid out —
`shared/api.md`, not `../shared/api.md` — and resolved against the skill's own
directory, as a relative reference is, that would name an address with nothing
at it.

So it is tried once more against the **plugin root**, which is the ceiling of
everything the plugin publishes and exactly what `${CLAUDE_PLUGIN_ROOT}` reaches
in Claude Code:

```
read skill://penpot/penpot-router/shared/api.md   →  the plugin's shared/api.md
read skill://penpot/shared/api.md                 →  the same file
```

Four rules keep that honest. **A file the skill has always wins** — the
fallback only runs when the skill's own directory has nothing at that path.
**Nothing is rewritten**: both addresses read the same bytes, and neither
becomes the other. The ceiling is the plugin root, so a hidden file, and
anything outside the root, is still not there. And **no skill directory of the
library is reachable this way** — not the plugin's own, and not another
plugin's on the same root: that path is the skill's address, answered under the
skill's own scope. A library is often fed by two plugins over one repository
(see [Libraries](Libraries#a-remote-plugin-is-never-edited-here)), and without that rule a client scoped to the one
shipping the shared files could read the other's skills at the library base.

What the fallback does not change is the *listing*. `_files.md` lists the
`files:` globs and nothing else, so a plugin that publishes no library files
still advertises none — the fallback is for a citation that would otherwise
dangle, not a way to publish a tree by accident.

The fallback reads through `resources/read` and the `read_resource` tool alone. Its file is in
no skill's entry, so a Skills-extension client that verifies a skill's files against its entry
refuses it.

## `${CLAUDE_PLUGIN_ROOT}` and `${CLAUDE_SKILL_DIR}` in a body

A `SKILL.md` that writes either is served with them resolved into this address
space: `${CLAUDE_PLUGIN_ROOT}` becomes `skill://<library>` and
`${CLAUDE_SKILL_DIR}` becomes that skill's own base,
`skill://<library>/<folder>/<name>`. They are the two placeholders this server
is the authority on; every other `${…}` is the client's and is served as
written. See [Prompts](Prompts), where the same rule applies to a prompt body.

A body that cites one of its own plugin's skills through the root gets that
skill's address instead: `${CLAUDE_PLUGIN_ROOT}/skills/drawio/references/xml.md`
renders as `skill://drawio/drawio/references/xml.md`. The deepest skill wins, so
a skill nested inside another is cited by its own address. It applies only to
skills of the same plugin in the same library, and a skipped skill has no
address, so a citation of one stays as it was.

## What is never a library-level file

A file inside a skill directory is never a library-level file. Nor is one whose
address would lie inside a skill's — `docs/**` served beside a skill named
`docs` — or one named `_index.md` or `_files.md`, in any folder: the skill or
the index answers that URI, so the file could be listed and never read. Such a
file is not served, and its plugin lists it under `skipped` in
[`/health`](Operations). When the skill belongs to another plugin of the
library, it is a conflict the later plugin loses instead — see
[Libraries](Libraries#when-two-plugins-want-one-address). Either way no URI means two things.

The "inside a skill directory" here is the **library's** skills, not the
plugin's. A plugin's `files:` globs are applied to its own root, and a helper
plugin declared over a repository it shares with a kit — `files: ["**/*"]`,
`skills: []` — therefore harvests the kit's skill files, since at that point
nothing has met both plugins yet. The library drops them from `_files.md` and
from the read alike, so the listing and the read agree and the skill's own
address stays the only one. These carry no `skipped` entry: they were never
that plugin's to skip.

## Media types

A skill's `_manifest` and every `_index.json` are `application/json`. A skill's
other files take the plugin layer's type for their extension (`.md` is
`text/markdown`), else the type guessed from it, else
`application/octet-stream`. One that is text and UTF-8 comes back as text, with
LF line endings; any other, a file with no extension included, comes back as a
blob of its bytes.

Everything else — an index, `_files.md`, a library file, a fallback — is
`text/markdown` unless its extension says otherwise, and comes back as text.
Defaulting to markdown there rather than `application/octet-stream` matters: a
client told "octets" may decline to show a file it could perfectly well read.

---

[Home](Home) · [Plugins](Plugins) · [Scoping](Scoping) · [Tools](Tools)
