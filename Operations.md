# Operations

Check on a running mcp-kb without an [MCP][] client: ask `/health` what loaded, find what is
missing, and force a rebuild. All you need is `curl` and [jq][]. Every field of every response is
in [Endpoints](Endpoints).

## Is it working?

```bash
curl -s localhost:8000/health | jq
```

The answer has four top-level keys: `status`, `name`, `version` and `components`. The catalogue is
under `components.catalogue`, so ask for that to see the summary:

```bash
curl -s localhost:8000/health | jq .components.catalogue
```

```json
{
  "status": "ok",
  "generation": 3,
  "built": "2026-09-17T11:02:41Z",
  "skills": 90,
  "prompts": 4,
  "agents": 0,
  "rules": 0,
  "marketplaces": { … },
  "libraries": { … },
  "plugins": { … },
  "fetches": { … }
}
```

`status` is always `ok` and the HTTP status is always 200. It means the process is serving, not that
everything loaded. To find out what didn't, look in the four maps below it:

| Map | One entry per | Look here for |
|---|---|---|
| `marketplaces` | marketplace in the config | what its catalogue lists, what it left out, and whether it could be read |
| `libraries` | library in the config | what a client sees, and what it could not resolve |
| `plugins` | plugin, declared or from a marketplace | why something is missing, which is usually where |
| `fetches` | repository, folder or path downloaded, for a marketplace, a picked plugin or one it depends on | whether a remote is reachable |

Each plugin and fetch has a `status`:

| Status | Means | Served |
|---|---|---|
| `ok` | the last build worked | that build |
| `stale` | a later refresh failed | the last good copy, unchanged |
| `failed` | it never built | nothing |
| `listed` | a plugin only: no library picks it or depends on it, so it was never downloaded | nothing |

`stale` fixes itself when the remote comes back. For `failed`, read the `error` next to it.

## Something is missing

Find it in `components.catalogue` and read what sits beside it.

- A plugin is `listed`. No library picks it or depends on it, so it was never downloaded. Pick it
  in a library to have it downloaded and served.
- A plugin is `failed`. Its `error` says why. Usually its fetch failed (wrong credentials, a remote
  that is down), or its folder isn't in the repository at that ref, or its `plugin.json` isn't valid
  JSON, or a `strict: false` entry conflicts with it.
- A marketplace has an `error`. Its catalogue couldn't be read: its fetch failed, or no
  `marketplace.json` is where the server looks. It lists no plugin. A library that takes it
  whole (`marketplace: <name>`) has the `error` `marketplace <name> could not be read`; one that
  picks an entry by id gets the missing-plugin `error` instead.
- A library has an `error`. It names a plugin its marketplace doesn't list, or its marketplace
  couldn't be read. The rest of the library still serves.
- A library has `unresolved` rows. A plugin depends on one that no marketplace or plugin you
  declared answers to: its `reason` says which. The plugin that needs it still serves. Declare that
  marketplace or plugin, or list the entry.
- A library serves a plugin you didn't list. Its `dependencies` says which plugin asked for it.
- A plugin has `skipped` entries. Each has a `path` and a `reason`: usually a skill whose `name`
  doesn't match its folder, two skills or prompts with one name, or a skill folder too big or
  malformed to serve.
- A plugin has `corrected` entries. Nothing is missing: each is a skill from a git or WebDAV source
  served with its `SKILL.md` corrected. Its `path` is the skill's folder, with `name: {from, to}`
  when its name was corrected, `folder: {from, to}` (the folder's upstream and served names) when
  its folder was renamed, and `values: [{key, from, to}]` for each date served as a string. A
  correction a `cache: live` download makes is served at once and listed from the next refresh. See
  [Skills](Skills#what-kb-corrects).
- A plugin has `notes`. Something in its `plugin.json` or its entry was wrong without costing it
  anything, such as a path that leaves the plugin. See [Plugins](Plugins#notes).
- A marketplace has `skipped` entries. These are entries this server doesn't install, each with
  its `plugin` and a `reason`: `npm`, `archive` and `command` entries, or a repository under no
  declared source.
- A library has `conflicts`. Two of its plugins serve the same address, and the later one is left
  out of that library. Only a config change clears it. See
  [Libraries](Libraries#when-two-plugins-want-one-address).

## Picking up changes

A source with a `refresh:` interval is checked on that interval and rebuilt only when something
moved. A source without one is read at boot and left alone. [Sources](Sources) covers `refresh`.

To rebuild everything now:

```bash
curl -sX POST localhost:8000/reindex | jq .rebuilt
```

With sign-in set, `/reindex` asks for the bearer `/mcp` asks for, and answers `401` without it:

```bash
curl -sX POST -H "Authorization: Bearer $AUTH_TOKEN" localhost:8000/reindex | jq .rebuilt
```

The answer is the catalogue report, the same fields as `components.catalogue`, plus `rebuilt`: the
fetches it rebuilt.

Clients may not notice straight away. A client with a session is told on its next request. A client
without one relies on the listing's cache lifetime, which is the shortest `refresh:` in the config.
If no source has a `refresh:`, those clients are never told, so give at least one source a
`refresh:` if that matters.

## Probes

Probe the HTTP status and alert on the body. A probe that fails when a fetch fails turns one
unreachable remote into a restart loop, and a restart doesn't bring a remote back.
[Deployment](Deployment#kubernetes) has the [Kubernetes][] probe settings.

## Restarts are slow

The server records the trees it has already downloaded in `index.json` in the cache directory. A
restart with that file downloads nothing and re-reads each picked plugin and the ones they depend
on from disk. It downloads everything again when:

- `index.json` can't be written (the log says so); with a git or WebDAV source an unwritable
  cache folder stops the server instead;
- the config changed since the file was written;
- the server moved to a version that can't read the file, such as a rollback to an older image.

The last two cost one slow boot, then it's fast again. The cache is always safe to delete. That
costs one download of the marketplaces, the picked plugins and the ones they depend on.

An upgrade to a version that [corrects](Skills#what-kb-corrects) more than the last boots fast too,
on the trees it has. The background pass that starts with the server then rebuilds each git and
WebDAV tree beside the old one, and the old one serves until it has.

## A WebDAV server stops answering

A `cache: live` source is revalidated in the background, started by a read. If the [WebDAV][]
server stops answering, that revalidation waits a short timeout, and no read waits for it. The
source is then served from its local copy for the next 30 seconds and shows `cooling: true` in
`components.catalogue.fetches`. It recovers on its own once the server answers.

---

See also: [Endpoints](Endpoints) for every response field, [Deployment](Deployment) for probes,
[Sources](Sources) for `refresh` and `cache: live`, [Plugins](Plugins) for why a plugin is skipped.

[jq]: https://jqlang.org/
[Kubernetes]: https://kubernetes.io/
[MCP]: https://modelcontextprotocol.io/
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
