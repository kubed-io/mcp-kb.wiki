# Operations

Knowing whether a pod is serving what it should, and what to do when it is not.
Every field of every response is in [Endpoints](Endpoints); this page is what the
answers mean.

## `GET /health`

The fastest way to tell what a pod is serving. No credentials, no MCP client:

```bash
curl -s http://mcp-kb.flow.svc.cluster.local:8000/health | jq
```

```json
{
  "status": "ok",
  "generation": 3,
  "built": "2026-09-17T11:02:41Z",
  "skills": 90,
  "prompts": 4,
  "libraries": {
    "grafana": {"description": "…", "plugins": ["grafana-lgtm@grafana", "grafana-prompts"],
                "skills": 42, "prompts": 1, "files": 0}
  },
  "plugins": {
    "grafana-lgtm@grafana": {"status": "ok", "fetch": "github://grafana/skills?ref=51d33e71…",
                             "root": "", "category": "observability", "tags": ["lgtm"],
                             "keywords": [], "libraries": ["grafana"],
                             "skills": 42, "prompts": 0, "files": 0,
                             "built": "2026-09-17T11:02:41Z"},
    "drive": {"status": "failed", "fetch": "nextcloud://mcp-kb/ai", "root": "",
              "category": null, "tags": [], "keywords": [], "libraries": ["kubed"],
              "error": "HTTP 401: the credentials were refused"}
  },
  "fetches": {
    "github://grafana/skills?ref=51d33e71…": {"status": "ok",
                                              "built": "2026-09-17T11:02:41Z",
                                              "fingerprint": {"commit": "51d33e71…"}},
    "nextcloud://mcp-kb/ai": {"status": "failed", "live": true, "error": "HTTP 401: …"}
  }
}
```

Read it in three passes, and they are the three maps:

- **`libraries`** is what a client sees: one entry per configured library, keyed
  by name, with the plugin ids it resolved to and the counts it serves. A
  library whose marketplace could not be read, or that names a plugin nobody
  declares, carries an `error` and serves the rest.
- **`plugins`** is where a failure usually is: one entry per plugin, declared or
  read out of a marketplace, keyed by id — its name, or `<entry>@<library>`. It
  says which fetch it reads, where in that tree it sits, its category and tags,
  which libraries serve it, and what it yielded.
- **`fetches`** is one entry per materialised tree, keyed by its address without
  the subdirectory. Several plugins on one repository share one entry, which is
  the point: that is one clone.

Everything else is the header:

- **`status` is always `"ok"`,** and the HTTP status is always 200. It says the
  process is serving, not that everything loaded. A failure is reported inside
  those three maps and nowhere else.
- **`generation` counts rebuilds served since the process started,** from 0. It
  moves only when a refresh actually changed something, so a pod whose fetches
  have not moved in a week still reports 0 — that is health, not staleness.

Nothing in any key is a URL, a cache path, a backend name or a credential. A
fetch key is the address the config wrote; a plugin's `root` is its
subdirectory.

### `stale` and `failed` are not the same thing

| | Means | Being served |
|---|---|---|
| `ok` | the last build succeeded | that build |
| `stale` | a later refresh failed over a good build | the last good tree, unchanged |
| `failed` | nothing was ever built | nothing from it |

A `stale` **fetch** is a working fetch with a temporarily unreachable remote —
`built` and `fingerprint` still describe what is on disk, and `error` says what
went wrong. It clears itself on the next successful rebuild. A `failed` fetch
contributes nothing, and every plugin that reads it fails with it.

A **plugin** is `ok` or `failed` and never stale: its rows are harvested out of
a tree that is already on disk, so there is no last-good state to keep. It fails
when its fetch failed, when its subdirectory is not in the tree, or when its
`plugin.json` does not parse.

### The three ways something can be left out

**`skipped` on a plugin** is what it ships but does not serve, each with a
`path` and a `reason`: a skill whose frontmatter `name` breaks the naming rule
or differs from its directory, a second skill or prompt at a name the plugin
already serves, a library file inside one of its own skills or named
`_index.md`/`_files.md`, a prompt file that does not parse. The rest of the
plugin serves.

**`skipped` on a library** is what its marketplace lists and this server will
not install: `npm` and `archive` entries, a `command` entry, a `strict: false`
entry, a malformed one. Each carries the entry's name and the reason, so a
plugin an operator expected and cannot find says why.

**`conflicts` on a library** is a plugin that would serve an address or a prompt
name an earlier plugin of that library already serves. It is keyed by plugin id
with the address it collided on; that plugin serves normally in every other
library, and nothing is rebuilt to clear it — only editing the config does. See
[Plugins](Plugins).

**Do not tie a liveness probe to any of this.** Probe the status code; alert on
the body. A probe that fails on a failed fetch turns one unreachable remote into
a restart loop, and restarting does not make a remote reachable. There is more
on probe shapes in [Deployment](Deployment).

## `POST /reindex`

```bash
curl -sX POST http://mcp-kb.flow.svc.cluster.local:8000/reindex | jq .rebuilt
```

Rebuilds **every** fetch now, fingerprint check skipped, and answers with
`/health`'s body plus `rebuilt`: the fetch keys actually rebuilt this pass. Since
the check is skipped, that is every fetch that did not fail in exactly the way it
already had — changed or not. A marketplace is re-read with them, so a catalogue
that gained an entry gains a plugin here.

It is unauthenticated and takes no input, deliberately: it re-reads exactly the
fetches the config's plugins and marketplaces name, which is what the background
loop would do on its own. There is nothing here to authorise that the config has
not decided.

Reach for it when a source has no `refresh:` and something upstream moved, when a
WebDAV folder gained or lost a file (live mode cannot see either), or when a
`stale` fetch's remote is back and you would rather not wait.

## The refresh loop

A background pass wakes every few seconds and asks which fetches are **due** —
those whose source's `refresh:` interval has elapsed since they were last
examined. A fetch under a source with no `refresh:` is never due and is read
once, at boot.

Examining is not rebuilding. The pass takes a fingerprint — the exported commit
for git, the ETag digest for WebDAV, a file count, byte total and newest mtime
for `file://` — and harvests only if it moved. A fetch examined every 30s that
has not changed in a month does nothing but ask. A fetch that did move takes
every plugin reading it with it, and the libraries are reassembled around them.

A rebuild builds a whole new catalogue beside the live one and replaces it with a
single assignment, so there is no window in which the server holds a partial
catalogue and a request in flight finishes against the one it started with.

## Telling clients

A rebuilt catalogue means a client's listing is out of date, and MCP has no
"the server changed" broadcast a stateless deployment can rely on. Two
mechanisms cover it:

- **A session is told once, on its next request anyway.** If its generation is
  behind, the list-changed notifications go out before the answer.
- **A sessionless connection relies on the TTL.** MCP 2026-07-28 dropped
  sessions, and a connection with no session id has no listing to invalidate and
  nothing to remember being told. So the server advertises a listing cache TTL
  equal to **the shortest `refresh:` among its sources** — the soonest a listing
  could possibly be wrong. Sources with no `refresh:` at all mean no TTL, which
  is correct: nothing changes on its own.

The practical consequence: if you want sessionless clients to notice changes,
give at least one source a `refresh:`.

## The cache directory

`CACHE_DIR`, `/var/cache/mcp-kb` by default:

```
/var/cache/mcp-kb/
  index.json              what each fetch and plugin yielded last time
  git/<fetch>/            the bare clone, one per git fetch
  src/<fetch>/<version>/  one export per version — a commit, or an ETag digest
  src/<fetch>/.work/      staging for a live read's download
```

`<fetch>` is a readable squash of the fetch key plus a short digest of it, so a
directory can be recognised at a glance and two long keys still cannot collide.
Two plugins on one repository at one ref share one of these.

It must be writable by uid **65534**. It is derived data and always safe to
delete; deleting it costs one full re-harvest.

**A tree is never rewritten in place.** Each version of a fetch gets its own
directory, built under a temporary sibling and renamed on in one step, so a
refresh *adds* a tree rather than replacing the one a live snapshot is reading
from. Superseded exports are collected after a grace period, except the newest
one — that is the tree the current snapshot was built against, and a fetch that
has not moved in a month is still being served from the copy it made a month ago.

### `index.json` and the cold start

`index.json` records what each fetch and each plugin yielded: rows enough to
rebuild every skill and prompt without re-reading a single file. On boot the
server reads it and, **if it was written from this same config**, reuses every
record whose tree is still on disk — a plugin's rows only when its own fetch was
reused, since rows read out of a tree that is being rebuilt mean nothing. Every
`marketplace.json` is re-read off the disk it is already on. A pod restart is then milliseconds and touches no network; the
verification pass runs a moment later and rebuilds only what actually moved.

Change the config and the file is ignored wholesale — that is one of its two
guard questions, the other being whether the file's shape is one this version
still knows how to read: `index.json` carries an `INDEX_VERSION`, bumped
whenever a server upgrade changes what a row records, and a file written by an
older version is ignored the same as a config mismatch. Either mismatch means a
rebuild from scratch, which is why the *first* boot after a config change, or
after upgrading across an `INDEX_VERSION` bump, is slow and the ones after it
are not.

A cache directory that cannot be written is not fatal. The catalogue is already
built and serving; it only means the next cold start re-harvests everything,
which is the cost the file exists to save. Look for it in the log if restarts are
slower than they should be.

## A WebDAV server that goes quiet

A `cache: live` source revalidates on the read path, which is synchronous — so a
server that accepts connections and never answers could otherwise cost *every*
request a timeout, this fetch's or not. Two bounds stop that:

- **One read pays**, and it pays a short bounded timeout rather than the client
  library's default.
- **Then the fetch cools off.** After a failed revalidation its reads are served
  straight from the copy on disk for the next half minute. `/health` marks it
  `cooling`, and it comes back by itself as soon as the server answers again.

A failure is always logged and swallowed. Nothing about a server being down, a
rotated password or a confused proxy may turn a read that a complete local copy
could have answered into a read that fails.

Between checks, a file's ETag is taken on trust for a couple of seconds — reading
a skill is usually reading several of its files, and without a floor every one of
those is a round trip. That interval is also the whole staleness bound of a live
fetch: nothing is ever further behind than that.

---

[Home](Home) · [Endpoints](Endpoints) · [Deployment](Deployment) · [Sources](Sources) · [Plugins](Plugins)
