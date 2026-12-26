# Skills

Every skill, index and library file the server holds has one address, and reading one is the only
operation there is. A client with [MCP][] resources reads the addresses as resources. A client
without them uses the `read_resource` tool, with the same URIs and the same answers ([Tools](Tools)).
This page covers the address grammar, how a skill is found and named, and the files that ship with
one.

The grammar follows the [MCP Skills extension][skills-ext] (SEP-2640): `skill://<skill-path>/<file-path>`,
where the last segment of `<skill-path>` is the skill's `name` and everything before it is a prefix
the server chooses. This server's prefix is `<library>/<folder>`. The examples on this page come from the example config's
[Grafana][] and Penpot libraries.

## The grammar

```text
skill://<library>/<folder>/<name>/SKILL.md    a skill's instructions
skill://<library>/<folder>/<name>/_manifest   what else that skill ships
skill://<library>/<folder>/<name>/<file>      one of those files
skill://<library>/_index.md                   the folders and skills in a library
skill://<library>/<folder>/_index.md          the folders and skills in a folder
skill://<library>/_files.md                   files outside every skill
skill://<library>/<path>                      one of those
```

`<library>` is the library name from your config. The plugins a library serves share its namespace.
A skill is always addressed library-first, so two libraries that ship a `testing/` skill give you two
skills, and a folder name never picks one out alone. [Scoping](Scoping) covers how a client is
limited to some libraries.

`<folder>` is the skill's plugin: empty for the library's main plugin, and the plugin's name for
every other. A library's main plugin is the first of its plugins named like the library. Failing
that, it is the only entry of the marketplace its `marketplace` names, when that marketplace
publishes exactly one. Otherwise the library has none. The folder never comes from where the skill sits inside its plugin, so every skill of one
plugin shares a folder. That keeps a sibling reference such as `../other/SKILL.md` pointing at the
sibling's real address.

Anything a scope excludes resolves to nothing, exactly as an address that doesn't exist does. Knowing
a skill's exact URI is not enough to confirm it is there.

## Identity is the URI

A skill's `name`, the one in its frontmatter, is a label. Two skills named `refunds` at different
addresses are both valid, and a bare name reaches nothing: `skill://grafana/loki` is not an address,
because a name alone doesn't say which folder or library.

Reach a skill by its full URI, whether it came from a listing, an index or a sibling reference in
another skill's file. A URI the server names, in an index, an error or a skill's own text, resolves
exactly as written.

The server resolves `.` and `..` in a skill URI itself, so a relative reference works whether or not
the client normalises it: `skill://grafana/grafana-lgtm/loki/../tempo/SKILL.md` is tempo's
instructions. A `..` that climbs out of a library resolves to another address, read under your scope
like any other. One with nothing left to pop, past `skill://`, reads as nothing.

## Read down, not across

The listing has a `SKILL.md` row per skill, plus one `_files.md` row for a library that ships
material outside its skills. Indexes aren't listed. They read, and a client walks down the tree
with them:

```text
list                                            →  a SKILL.md row per skill
read skill://grafana/grafana-lgtm/_index.md     →  the skills in that folder, as URIs
read skill://grafana/grafana-lgtm/loki/SKILL.md →  the instructions to follow
```

An index lists only what is directly under it. A library's index has one line per folder (its
`_index.md` and how many skills it holds), then the main plugin's skills, then `_files.md` when the
library ships library files. A folder's index lists its plugin's skills. Fifty skills in seven
folders come out as seven lines instead of fifty descriptions:

```text
# grafana — 50 skills

skill://grafana/grafana-app-sdk/_index.md: 4 skills
skill://grafana/grafana-cloud/_index.md: 19 skills
…
```

An index line is `<uri>: <description>`, so reading one shows the address for the next call. A
name would have to be turned back into an address anyway, and names aren't unique.

`?listed=` (`Kb-Listed`) chooses the rows instead: `prompts` lists the prompt files, `agents` the
agent files, `rules` the rule files, and `none` no plugin rows at all. A library's `_files.md` is
listed under every choice. [Parameters and headers](Parameters-and-Headers) has the full list.

A listing holds at most 100 skills. A client sets its own cap with `?max=<n>` (`Kb-Max`), or `all`
for every one, and the operator sets the default with `DELIVERY_MAX`. The cap keeps the first skills
in the order the server adds plugins: libraries in config order (a `library: true` marketplace's
after every library written out), each library's plugins in its order, a plugin's skill folders as
found, and each folder's skills by name. The rest leave the listing and nothing else. They still read, `skills/get` still answers, and they stay in their `_index.md`. To
choose what is left out, order the config's libraries and each library's plugins. A scope cuts from
what it admits, and a library's `_files.md` is never cut.

## What makes a skill

A skill is a folder holding a `SKILL.md`, found the way [Claude Code][] finds one:

1. Each folder directly in the plugin's `skills/`.
2. Each folder the plugin declares: its `plugin.json`'s `skills`, its marketplace entry's, then a
   declared plugin's own `skills:`. A declared folder is a skill when it holds a `SKILL.md`, and
   otherwise holds skills one level down.

The first to reach a folder claims it. A folder named `.…`, or one that is a symlink, is never a
skill. Nothing deeper is found: `skills/g/b/SKILL.md` is a skill only when `skills/g` or `skills/g/b`
is declared. [Plugins](Plugins#what-a-plugin-serves) has the rules for declaring them.

The frontmatter names the skill:

```markdown
---
name: loki
description: Query and troubleshoot logs in Grafana Loki.
---

# Loki

…
```

`name` is the last segment of the URI. It falls back to the directory name when the frontmatter has
none. It has to follow the [Agent Skills][] naming rule (1 to 64 lowercase letters, digits and
hyphens, no hyphen first, last or doubled) and equal the name of the directory it sits in. From a
git or WebDAV source, a `name` that breaks the rule or differs from its folder, or a folder that
breaks the rule, is [corrected](#what-kb-corrects) first. A skill that breaks either isn't served:
it would mint an address that doesn't resolve, or a `../<dir>/SKILL.md` reference to it wouldn't.
Neither is a skill whose address one the plugin found earlier already has, because the first found
serves. Each skill left out is listed, with the reason, under that plugin's `skipped` in
[`/health`](Operations).

A served skill also passes the [Agent Skills][] checks [FastMCP][] applies:

- strict YAML frontmatter, with no aliases or duplicate keys;
- a `name` and a `description` of 1 to 1024 characters;
- no symlink, and at most 512 files and 16 MiB.

A hidden file or folder, one whose name starts with `.` at any depth, counts for none of these. It
is left out of the skill, so a `.gitkeep` under `assets/` or a stray `.env` isn't served and the rest
of the skill is. A skill that fails a check isn't served at all: no file of it reads, no index,
listing or rewritten name points at it, and the log says why, once. A live skill edited upstream into
one that fails goes the same way until it builds again. A skill that fails only under one gateway
prefix (its description grows past 1024 characters with the prefix) doesn't read under that prefix,
though kb's indexes under it still name it.

`description` is the index line and the listing row's description. It is the whole basis on which
an agent decides to read the skill, so write it carefully.

A folder in an address is a plugin, not a directory. The grafana library has no main plugin, so its
`grafana-lgtm` plugin's `loki` skill is `skill://grafana/grafana-lgtm/loki/SKILL.md`. In a library
whose main plugin ships a `loki` skill, that one is `skill://<library>/loki/SKILL.md`. A plugin named
like one of the main plugin's skills would put its skills inside that skill. That is a conflict, and
the later of the two serves nothing in that library ([Libraries](Libraries#when-two-plugins-want-one-address)).

A `SKILL.md` below a skill's folder that nothing declares is one of that skill's files. It reads at
its address under the skill and is listed in its `_manifest`.

### What kb corrects

Skills in somebody else's repository are often written for a client less strict than this one. So
before it serves a skill from a git or WebDAV source, the server corrects three things in its copy
of the skill:

- A `name` that differs from the name of the folder holding the `SKILL.md` becomes the folder's
  name, when that folder's name keeps the rule. [Detection-Skills][] names its skills in Title Case,
  so its `cloud-stolen-credential-first-use` skill, named `Cloud Stolen Credential First Use`, is
  served as `cloud-stolen-credential-first-use`.
- A folder whose name breaks the rule is served renamed, and its `name` becomes the new name. The
  new name is derived from the `name`, or from the folder's name when the frontmatter has no `name`:
  lower-cased, each run of other characters made one hyphen. A `name` that is a date gives a folder
  such as `2026-01-01`. A folder whose `name:` is empty, or neither a string nor a date, isn't
  renamed, and its skill is skipped. Detection-Skills' `MFA Deepdive` folder is
  served as `mfa-deepdive`. Its files move with it, so a relative link inside the skill still
  resolves.
- A date becomes a string. [secskills][] writes `verified: 2026-07-26` unquoted, which YAML reads as
  a date, and a date can't be sent as JSON. It is served as `verified: '2026-07-26'`. A date-time
  becomes `2026-07-26T10:00:00` the same way, in a list or a nested mapping too.

A `SKILL.md` with nothing to correct, in a folder that keeps the rule, is served byte for byte. A
corrected one has its frontmatter written again as plain YAML, its keys in their order, and its body
exactly as upstream has it. Only the server's copy changes, never the repository.

A skill with one of these is still skipped:

- a folder whose name breaks the rule, when nothing usable is left to derive a name from, such as a
  `name` written in CJK characters alone;
- a folder whose new name a skill, a folder or a file beside it already has, or another renamed
  folder derives first. What is already there keeps the name, and among renamed folders the first in
  path order does. The other is skipped, with the reason, under its plugin's `skipped` in
  [`/health`](Operations);
- a value of NaN or infinity, a `!!binary` or `!!set` value, or a key that isn't a string;
- a `SKILL.md` the server can't correct, because its frontmatter's `---` lines end in `\r\n` or it
  starts with a byte-order mark. Its folder isn't renamed either.

Keep writing the paths as the repository has them. A `//subdir` in a plugin's source, a `skills:`
list and a `plugin.json` can still name `MFA Deepdive`, and the server finds it renamed. A `files:`
or `prompts:` glob, and a path cited in a skill, match the name it is served under.

A `SKILL.md` inside another skill's folder, such as a template, is one of that skill's files and is
never touched. Nor is one at the root of the repository or folder fetched, which has no folder name
to fall back on, so a repository that is itself one skill keeps its own `name`; nor one under a
hidden folder (`.claude/`, `.github/` and `.agents/` are not hidden). Nor is anything from a
`file://` source: the server serves an operator's folder in place and never writes into it, so a
skill there is fixed by editing it.

Each skill served corrected is listed, with what changed, under its plugin's `corrected` in
[`/health`](Operations#something-is-missing). A renamed one shows its `folder` there.

## Directories serve nothing

A library, a folder or a skill's own root directory is not a file, and reading one is not found, as
on any other skill server built to the extension. The error names the file to read instead:

```text
read skill://grafana                   →  not found: it is a library,
                                          read skill://grafana/_index.md
read skill://grafana/grafana-lgtm      →  not found: it is a folder,
                                          read its _index.md
read skill://grafana/grafana-lgtm/loki →  not found: it is a skill's
                                          directory, read its SKILL.md
                                          or its _manifest
```

The hint comes from what the caller's scope can see, so it never confirms a directory the caller
couldn't otherwise list. A folder inside a skill (`…/loki/references`) names its own `_index.md`.

Each of these is also a real directory for a client that lists one. `resources/directory/read`
returns its direct children (folders as `inode/directory`, then skills and files), and an
`_index.json` beside it holds the same array for a client that can only read. Inside a skill, an
`_index.md` beside each folder lists its children one line each. All of it is answered under the
caller's scope, so a listed child always reads.

`resources/templates/list` answers one template, `skill://{library}/{+path}`, so a client connected
to several servers can tell which one serves `skill://` addresses. The template reads nothing: start
at a library's `_index.md`. Behind a gateway, the gateway prefixes the template and kb prefixes its
description ([Agentgateway](Agentgateway)).

## `_manifest`: what else a skill ships

```text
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

The manifest gives the path, size and hash of every file a read of the skill serves, the shape the
ecosystem already reads. A client syncing a skill to disk needs all three. `skill` is the skill's
`name`. Size and hash describe the bytes a read returns, with placeholders, names and any gateway
prefix already applied, so they match the skill's `skills/get` entry and a client can verify every
file. Read one by its path under the same skill URI:

```text
read skill://grafana/grafana-lgtm/loki/references/logql.md
```

A skill that cites a file doesn't make you fetch it. Reading is per URI and nothing is prefetched,
which is why the manifest is a separate read. Fetch a reference when you're about to use it.

A hidden file or folder is not in the manifest: a `.env`, a swap file, a `.git/`, a `.gitkeep`, a
`.github/`. It is in no folder or entry either, and reading it answers as for a file that isn't there.
A skill holding a symlink isn't served at all ([above](#what-makes-a-skill)).

## `_files.md`: what a library ships outside its skills

Some libraries factor shared material out of the individual skills: a `shared/` directory, a set of
workflow documents, a schema several skills cite. Those aren't skills and don't belong inside one, so
they are addressed at the library level and keep their path from the plugin root:

```text
read skill://penpot/_files.md       →  the URIs
read skill://penpot/shared/api.md   →  one of them
```

What `_files.md` lists is opt-in. A plugin's `files:` globs name the files, because `files` has no
conventions ([Plugins](Plugins#what-a-plugin-serves)). A library whose plugins name none gets no
`_files.md` row: the listing offers one exactly when reading it would return something.

## A citation that misses is tried against the plugin root

A skill usually cites shared material the way its repository is laid out, `shared/api.md` rather than
`../shared/api.md`. Resolved against the skill's own directory, as a relative reference is, that names
an address with nothing at it. So the server tries it once more against the plugin root, the ceiling
of everything the plugin publishes and what `${CLAUDE_PLUGIN_ROOT}` reaches in Claude Code:

```text
read skill://penpot/penpot-router/shared/api.md   →  the plugin's shared/api.md
read skill://penpot/shared/api.md                 →  the same file
```

Four rules keep the fallback honest:

- A file the skill has always wins. The fallback runs only when the skill's own directory has nothing
  at that path.
- Nothing is rewritten. Both addresses read the same bytes, and neither becomes the other.
- The ceiling is the plugin root, so a hidden file, and anything outside the root, is still not there.
- No skill directory of the library is reachable this way, neither the plugin's own nor another
  plugin's on the same root. That path is the skill's address, answered under the skill's own scope.
  A library is often fed by two plugins over one repository
  ([Libraries](Libraries#a-remote-plugin-is-never-edited-here)), and without this rule a client scoped
  to the one shipping the shared files could read the other's skills at the library base.

The fallback doesn't change the listing. `_files.md` lists the `files:` globs and nothing else, so a
plugin that publishes no library files still advertises none.

The fallback works through `resources/read` and the `read_resource` tool alone. Its file is in no
skill's entry, so a Skills-extension client that verifies a skill's files against its entry refuses
it.

## `${CLAUDE_PLUGIN_ROOT}` and `${CLAUDE_SKILL_DIR}` in a body

A `SKILL.md`, or any other Markdown file of a skill (`.md` in any case, such as `references/uml.md`),
that writes either placeholder is served with it resolved into this address space. Its frontmatter is
served as written. Scripts and data files (`.json`, `.yaml`) stay as written.
`${CLAUDE_PLUGIN_ROOT}` becomes `skill://<library>`, and `${CLAUDE_SKILL_DIR}` becomes that skill's
own base, `skill://<library>/<folder>/<name>`. These are the two placeholders this server is the
authority on. Every other `${…}` belongs to the client and is served as written. A prompt body follows
the same rule ([Prompts](Prompts)).

A body that cites one of its own plugin's skills through the root gets that skill's address:
`${CLAUDE_PLUGIN_ROOT}/skills/drawio/references/xml.md` renders as
`skill://drawio/drawio/references/xml.md`. The deepest skill wins, so a skill nested inside another is
cited by its own address. This applies only to skills of the same plugin in the same library, and a
skipped skill has no address, so a citation of one stays as written.

A line that is only `@${CLAUDE_SKILL_DIR}/tone.md` or `@${CLAUDE_PLUGIN_ROOT}/shared/tone.md` is served
as that file's text, so several skills can share a section. The text's own placeholders and skill names
are resolved too, but an `@` line inside it is not replaced. The `@` line itself is kept when there is
anything else on it, when it is in a code block, and when the file is missing or outside the plugin; the
placeholder in it then becomes an address. On a `cache: live` source, an edit to a shared file outside
the plugin's skills shows in the including body at the next refresh.

## What is never a library-level file

A file inside a skill directory is never a library-level file. Nor is one whose address would lie
inside a skill's, such as `docs/**` served beside a skill named `docs`, or one named `_index.md` or
`_files.md` in any folder. The skill or the index answers that URI, so the file could be listed and
never read. Such a file isn't served, and its plugin lists it under `skipped` in
[`/health`](Operations). When the skill belongs to another plugin of the library, it is a conflict the
later plugin loses instead ([Libraries](Libraries#when-two-plugins-want-one-address)). Either way, no
URI means two things.

"Inside a skill directory" means the library's skills, not the plugin's. A plugin's `files:` globs
apply to its own root. A helper plugin declared over a repository it shares with a kit, with
`files: ["**/*"]` and `skills: []`, therefore harvests the kit's skill files, since nothing has met
both plugins yet. The library drops them from `_files.md` and from the read alike, so the listing and
the read agree and the skill's own address stays the only one. These carry no `skipped` entry, because
they were never that plugin's to skip.

## Media types

A skill's `_manifest` and every `_index.json` are `application/json`. A skill's other files take the
plugin layer's type for their extension (`.md` is `text/markdown`), else the type guessed from it, else
`application/octet-stream`. A file that is text and UTF-8 comes back as text with LF line endings. Any
other, including a file with no extension, comes back as a blob of its bytes.

Everything else (an index, `_files.md`, a library file, a fallback) is `text/markdown` unless its
extension says otherwise, and comes back as text. Defaulting to markdown there instead of
`application/octet-stream` matters: a client told "octets" may decline to show a file it could read.

---

See also: [Plugins](Plugins) for declaring what a library serves, [Scoping](Scoping) for limiting what
a client reaches, [Libraries](Libraries) for conflicts between plugins, [Tools](Tools) for the two
resource tools.

[Agent Skills]: https://agentskills.io/
[Claude Code]: https://code.claude.com/docs/en/overview
[Detection-Skills]: https://github.com/CDESpace/Detection-Skills
[FastMCP]: https://gofastmcp.com/
[Grafana]: https://grafana.com/
[MCP]: https://modelcontextprotocol.io/
[secskills]: https://github.com/trilwu/secskills
[skills-ext]: https://modelcontextprotocol.io/extensions/skills/overview
