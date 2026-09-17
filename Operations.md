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
  "built": "2026-09-16T11:02:41.118392+00:00",
  "libraries": ["grafana", "n8n", "penpot", "superpowers"],
  "skills": 90,
  "prompts": 4,
  "sources": {
    "grafana": {"status": "ok", "library": "grafana", "skills": 42, "built": "…",
                "skipped": [{"path": "skills/draft", "reason": "name 'Draft' breaks …"}]},
    "notes":   {"status": "stale", "error": "…", "built": "…"}
  }
}
```

Read it in three passes:

- **`status` is always `"ok"`,** and the HTTP status is always 200. It says the
  process is serving, not that everything loaded. A source that failed is
  reported inside `sources` and nowhere else.
- **`generation` counts rebuilds served since the process started,** from 0. It
  moves only when a refresh actually changed something, so a pod whose sources
  have not moved in a week still reports 0 — that is health, not staleness.
- **`sources` is the part that can be bad.** Each entry is `ok`, `stale` or
  `failed`, keyed by the *source* name — never a URL, a cache path or a
  credential.

`stale` and `failed` are not the same thing:

| | Means | Being served |
|---|---|---|
| `ok` | last harvest succeeded | that harvest |
| `stale` | a later refresh failed over a good harvest | the last good harvest, unchanged |
| `failed` | nothing was ever harvested | nothing from this source |

A `stale` source is a working source with a temporarily unreachable remote —
`built` and `fingerprint` still describe what is on disk, and `error` says what
went wrong. It clears itself on the next successful rebuild. A `failed` source
names no library and contributes no skills.

**A `failed` source may also be a conflict**, not an unreachable remote: two
sources in one library minting the same skill URI, the same library-level file
URI, or the same prompt name fail the later one in config order, with
`error` naming the address and the source that already holds it — see
[Sources](Sources)'s "Two sources, one address". Nothing is rebuilt to clear
it; only editing the config so the two no longer collide does.

**`skipped` lists what an `ok` source ships but does not serve,** each with a
`path` in the source and a `reason`: a skill whose frontmatter `name` breaks
the naming rule or differs from its directory, a second skill or prompt at a
name the source already serves, a library file inside one of the source's own
skills or named `_index.md`/`_files.md`, a prompt file that does not parse. The rest of the source serves; the
entry is absent when nothing was left out. It clears when the source is fixed
upstream, or when its `include` globs stop selecting the thing.

**Do not tie a liveness probe to any of this.** Probe the status code; alert on
the body. A probe that fails on a failed source turns one unreachable remote into
a restart loop, and restarting does not make a remote reachable. There is more on
probe shapes in [Deployment](Deployment).

## `POST /reindex`

```bash
curl -sX POST http://mcp-kb.flow.svc.cluster.local:8000/reindex | jq .rebuilt
```

Rebuilds **every** source now, fingerprint check skipped, and answers with
`/health`'s body plus `rebuilt`: the source names actually rebuilt this pass.
Since the check is skipped, that is every source that did not fail in exactly the
way it already had — changed or not.

It is unauthenticated and takes no input, deliberately: it re-reads exactly the
sources the config already names, which is what the background loop would do on
its own. There is nothing here to authorise that the config has not decided.

Reach for it when a source has no `refresh:` and something upstream moved, when a
WebDAV folder gained or lost a file (live mode cannot see either), or when a
`stale` source's remote is back and you would rather not wait.

## The refresh loop

A background pass wakes every few seconds and asks which sources are **due** —
those whose own `refresh:` interval has elapsed since they were last examined. A
source with no `refresh:` is never due and is read once, at boot.

Examining is not rebuilding. The pass takes a fingerprint — the exported commit
for git, the ETag digest for WebDAV, a file count, byte total and newest mtime
for `file://` — and harvests only if it moved. A source examined every 30s that
has not changed in a month does nothing but ask.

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
  index.json                what each source yielded last time
  git/<source>/             the bare clone, one per git source
  src/<source>/<version>/   one export per version — a commit, or an ETag digest
  src/<source>/.work/       staging for a live read's download
```

It must be writable by uid **65534**. It is derived data and always safe to
delete; deleting it costs one full re-harvest.

**A tree is never rewritten in place.** Each version of a source gets its own
directory, built under a temporary sibling and renamed on in one step, so a
refresh *adds* a tree rather than replacing the one a live snapshot is reading
from. Superseded exports are collected after a grace period, except the newest
one — that is the tree the current snapshot was built against, and a source that
has not moved in a month is still being served from the copy it made a month ago.

### `index.json` and the cold start

`index.json` records what each source yielded: rows enough to rebuild every skill
and prompt without re-reading a single file. On boot the server reads it and,
**if it was written from this same config**, reuses every record whose tree is
still on disk. A pod restart is then milliseconds and touches no network; the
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
request a timeout, this source's or not. Two bounds stop that:

- **One read pays**, and it pays a short bounded timeout rather than the client
  library's default.
- **Then the source cools off.** After a failed revalidation its reads are served
  straight from the copy on disk for the next half minute. `/health` marks it
  `cooling`, and it comes back by itself as soon as the server answers again.

A failure is always logged and swallowed. Nothing about a server being down, a
rotated password or a confused proxy may turn a read that a complete local copy
could have answered into a read that fails.

Between checks, a file's ETag is taken on trust for a couple of seconds — reading
a skill is usually reading several of its files, and without a floor every one of
those is a round trip. That interval is also the whole staleness bound of a live
source: nothing is ever further behind than that.

---

[Home](Home) · [Endpoints](Endpoints) · [Deployment](Deployment) · [Sources](Sources)
