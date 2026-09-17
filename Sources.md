# Sources

A source is a dependency, declared like one. It says where material comes from,
which library it joins, and which of its files count. Every field is in
[Configuration](Configuration); this page is what the fields *do*.

```yaml
sources:
- name: superpowers
  url: github://obra/superpowers
  ref: b36e0829c6d0140e93cfef2ca599b1b07d4a7797
  include:
    skills: ["skills/*/SKILL.md"]
    prompts: []
```

Two names, and they are not the same thing. A **source** is provenance — where
bytes come from. A **library** is subject — what they are about. A source joins
the library named by `library:`, or one of its own name when that is omitted, so
several sources can present as one grouping. The library's name is what appears
in a `skill://` URI and in every scope; the source's name appears only in
`/health`. Nothing about a backend — a cache path, a clone directory, a WebDAV
address — reaches a URI, a listing row, a prompt name or a served body.

Whatever the backend, a source becomes **a directory on this machine** before
anything reads it. That is why everything downstream is identical across the
three.

## `file://` — a directory here

```yaml
- name: house
  url: file:///etc/mcp-kb/skills
```

Served in place; nothing is copied. The URL must be **absolute**:
`file:///path`, three slashes. `file://relative/path` fills the host slot
instead and is refused.

A symlink is followed when it lands inside the source root and ignored when it
escapes — which is what makes a Kubernetes ConfigMap mount, all symlinks,
servable. The path a client sees is the one the config asked for, not the
`..<timestamp>/` directory a mount resolves to.

## `github://` and `git+…` — a repository at a ref

```yaml
- name: grafana
  url: github://grafana/skills
  ref: 51d33e71e191b409bbd25fc7be2684c610d18166
```

| URL | Means |
|---|---|
| `github://org/repo` | shorthand for `git+https://github.com/org/repo.git` |
| `git+https://host/path.git` | any git remote over HTTPS |
| `git+http://host/path.git` | the same, unencrypted |
| `git+file:///path/to/repo.git` | a repository on this machine |

The repository is cloned **bare and shallow** into the cache — no working copy,
nothing writable, and `git+file://` clones whole because libgit2's local
transport refuses a shallow fetch. The ref is resolved to a commit and that
commit's tree is exported to its own directory. A refresh therefore *adds* a
tree rather than overwriting the one being served.

### Pinned versus floating

`ref` is a branch, a tag or a 40-character commit sha. Left unset, the source
tracks the remote's default branch.

- **A pinned sha never touches the network to answer "has it moved?"** A commit
  cannot move, so there is nothing to ask. The example config pins all four of
  its sources and sets no `refresh:` on any of them for exactly that reason: the
  answer is already known.
- **A branch or a tag costs one ref listing per check.** That is the cheapest
  question git has — no fetch, no objects — and only if the commit turns out to
  have moved is anything downloaded.

Pin a sha when you want an image that serves the same bytes in a year. Track a
branch when you want the tip, and give it a `refresh:` so something goes and
looks.

`subdirectory:` narrows the harvest to a path within the clone. Include globs
usually reach the same effect without it; reach for `subdirectory` when the
material sits under a path you would otherwise repeat in every glob.

### A private remote

```yaml
- name: house-skills
  url: github://acme/internal-skills
  auth:
    username: x-access-token
    password: {env: GITHUB_TOKEN}
```

GitHub wants the literal `x-access-token` as the username and a token as the
password. The username also takes an `{env:}` reference, for the common case
where a service account's name is issued in the same secret as its password and
writing it out twice is how the two drift apart.

The credential is resolved at the moment of the call and nowhere else. It is
**the only way in**: a URL carrying its own `user:token@` is refused outright,
because git writes a remote URL into the clone's config verbatim and that URL is
quoted back in what `/health` reports.

One backend difference worth knowing: a symlink in a git repository is exported
as a regular file holding the link's target as its text, because the export has
no way to recreate links. The same tree behind `file://` resolves the link
instead. Neither escapes the root.

## `webdav+…` — a folder somebody edits

```yaml
- name: notes
  url: webdav+https://cloud.example.com/remote.php/dav/files/drk/Skills
  auth:
    username: {env: NEXTCLOUD_USER}
    password: {env: NEXTCLOUD_PASSWORD}
  cache: live
  refresh: 5m
  include:
    skills: ["*/SKILL.md"]
```

The URL **is the folder** — for Nextcloud, the path you see in the web UI under
`remote.php/dav/files/<user>/`. `auth` is required: WebDAV has no useful
anonymous mode, so an omitted credential is a typo rather than a choice. Use a
Nextcloud **app password**, never the account's own.

A failure says which: `the folder /remote.php/dav/files/mcp-kb/ai does not
exist`, `HTTP 401: the credentials were refused`, or `HTTP 403: the account may
not read this folder`. A refusal while the source is first built stops the
server — see [Deployment](Deployment).

The folder is priced with one recursive PROPFIND and the digest of its ETags
names the copy, so a folder that has not changed resolves to the export already
on disk and is not downloaded again.

### `cache: snapshot` versus `cache: live`

`snapshot` is the default and is how every other mirrored source behaves: the
folder is copied at index time and read from disk thereafter, so a request
touches no network at all.

`cache: live` keeps that copy and revalidates a file **as it is read** — one
PROPFIND for its ETag, and a download only if the ETag moved. A file edited in
Nextcloud is served on the next read, with no refresh and no restart.

What live mode does not do:

- **It cannot see a new file.** One that did not exist when the folder was
  indexed has no URI, so nothing ever asks to read it — and the same goes for a
  renamed or deleted one.
- **It does not refresh a description.** Listing rows come from the harvest, so
  an edited `description:` appears when the source is rebuilt.

Both of those are what `refresh:` is for, and `POST /reindex` forces one now.
Live mode is for the *bodies* of the files that are already there.

Revalidation is only as sharp as the server's ETag. Nextcloud derives one from
the content; a server that derives it from mtime and size can miss an edit that
changed neither, and one that sends no ETag at all falls back to exactly that
pair. `cache: snapshot` plus a `refresh:` interval is the honest setting there.

## `include` — what counts

`include` is a set of globs per kind, relative to the source root. Setting a kind
**replaces** its conventions rather than adding to them, which is the only way to
stop serving one; an empty list turns the kind off entirely.

Three kinds are served today:

| Kind | Conventions when unset |
|---|---|
| `skills` | `skills/**/SKILL.md`, `.github/skills/*/SKILL.md`, `.claude/skills/*/SKILL.md`, `.agents/skills/*/SKILL.md` |
| `prompts` | `prompts/**/*.md`, `.github/prompts/*.prompt.md`, `commands/*.md` |
| `files` | none — library-level files are opt-in |

`instructions` and `agents` are accepted keys with conventions of their own, but
nothing is harvested from them yet.

`prompts: []` is the one to remember. A repository of skills usually also holds
`prompts/` for its own development, and those are not yours to serve — every
source in the shipped example silences the kind that way. Prompts live with the
installation.

### Naming a directory instead of a file

A skills glob may name either the `SKILL.md` or the **directory**, because both
spellings mean the same thing to whoever writes the config:

```yaml
skills: ["skills/*/SKILL.md"]   # the file that makes it a skill
skills: ["skills/*"]            # each of those folders IS a skill
skills: ["skills"]              # everything under here is
```

A matched directory contributes every skill beneath it, so pointing at a leaf
registers one and pointing at a folder of folders registers the set.

### `dir/**` and `dir/**/*` are the same thing

A pattern whose last component is `**` is normalised to `**/*`. Before Python
3.13 a trailing `**` matches *directories only*, so `shared/**` would find the
folders under `shared` and none of the files in them — silently, on one
interpreter and not another. Whoever writes it means "everything underneath", so
that is what it becomes, identically everywhere.

Only a whole component counts: `logs**` is not a globstar and is left alone.

### What is skipped regardless

A path with a dot-prefixed component is ignored, except under `.github`,
`.claude` and `.agents` — the three directories agent tooling conventionally
lives in. An editor's swap file is never served, and never appears in a
`_manifest`.

A glob that escapes the root finds nothing: `..` is refused in the config before
it reaches a glob, and again on every hit.

## `refresh` — going back to look

```yaml
refresh: 30s    # or 5m, or 1h
```

The interval on which a source is *examined*. A source with no `refresh:` is
read once at boot and never revisited on its own; `POST /reindex` is the manual
lever.

Examining is cheap and rebuilding is not, so they are separate: the check takes
a fingerprint — the exported commit for git, the ETag digest for WebDAV, a file
count, byte total and newest mtime for `file://` — and only a fingerprint that
moved triggers a harvest. A source checked every 30s that has not changed in a
month does no work at all beyond the check.

The shortest `refresh:` among all sources is also what the server advertises as
its listing cache TTL. See [Operations](Operations).

## Two sources, one address

Two sources feeding one library can mint the same skill URI, the same
library-level file URI, or the same prompt name — a `skills/x/SKILL.md` two
sources both happen to ship, one source's library file sitting at a path
another source's skill already claims, or one source's skill nested inside
another's. Only one of the two could ever be read,
so the later source in config order — the one that would shadow, not the one
being shadowed — fails outright rather than serving half of itself:

```json
"second": {
  "status": "failed",
  "error": "conflict: skill://lib/folder/x/SKILL.md is already served by source 'first'"
}
```

The earlier source keeps serving unaffected, including anything that would
otherwise have collided with the failed one. Within a single source the same
clash is not a conflict: the first of two skills or prompts at one name serves,
a library file a skill of its own shadows is left out, and each one left out is
listed under the source's `skipped` in [Operations](Operations)'s `/health`.

## When a source goes wrong

A source that fails does not fail the server. It is reported in `/health` under
its own name, in one of two states, and the difference matters:

- **`stale`** — it harvested successfully at some point and a later refresh
  failed. The last good tree is still being served, `built` and `fingerprint`
  still describe it, and `error` says what went wrong. A momentarily unreachable
  git remote must not empty a catalogue that was complete a minute ago.
- **`failed`** — nothing was ever harvested from it. There is no library, no
  count and no tree; only the error.

A stale source clears itself the next time a rebuild succeeds. Neither state
changes the HTTP status code, which is 200 either way — see
[Operations](Operations) for why a liveness probe must not read the body.

---

[Home](Home) · [Configuration](Configuration) · [Skills](Skills) · [Operations](Operations)
