# Deployment

Running the server. For pointing a client at one, see [Installing](Installing);
for a first run on your own machine, [Quick start](Quick-Start).

The image is the whole artifact. It bakes no skills: give it a config file and
a writable cache directory and it serves whatever that config names. It ships
the example config, so it runs with no config at all; what goes in your own is
[The config file](Config-File).

## Flags and environment

Every item of the config can be set from its environment variable or with its
flag, as well as in the config file, because a container is configured with
environment variables and a developer reaches for flags. A flag beats the
variable, which beats the file, which beats the default. A list or a map read
from a variable or a flag is JSON. A list replaces the file's whole:
`KB_SOURCES` is the whole `sources` list, never merged with the file's by
position. A map merges key by key, so `TELEMETRY_TAGS` sets its keys in the
file's `tags` and leaves the others. A blank value is unset.
[Configuration](Configuration) lists every item with its names, and
`mcp-kb --help` prints them.

| Env | Flag | Default | Notes |
|---|---|---|---|
| `CONFIG_FILE` | `--config-file` | none; the image's is `/etc/mcp-kb/config.yaml` | The YAML config file. Outside the image no file is read unless one is named; the image sets it, so there a file-less run sets `CONFIG_FILE=` (blank counts as unset). A leftover `CONFIG` stops the boot with exit code 2, naming `CONFIG_FILE` |
| `KB_SOURCES` | `--sources` | `[]` | The config's `sources`, as JSON |
| `KB_PLUGINS` | `--plugins` | `[]` | The config's `plugins`, as JSON |
| `KB_LIBRARIES` | `--libraries` | `[]` | The config's `libraries`, as JSON |
| `CACHE_DIR` | `--cache-dir` | `/var/cache/mcp-kb` | Where a non-`file://` source materialises, and where `index.json` lives |
| `TRANSPORT` | `--transport` | `stdio`; the image's is `http` | `stdio` or `http`; `sse` and `streamable-http` are refused |
| `HOST` | `--host` | `0.0.0.0` | Bind address, http only |
| `PORT` | `--port` | `8000` | Port, http only |
| `LOG_LEVEL` | `--log-level` | `INFO` | The least severe line written, by every logger in the process. A fetch, plugin or library changing state is `INFO`, `WARNING` (stale, skipped) or `ERROR` (failed). Traffic is held back to `DEBUG`: a request line per MCP call from uvicorn, and a line per WebDAV request from httpx |
| `GRACEFUL_TIMEOUT` | `--graceful-timeout` | `15` | How many seconds HTTP calls in flight get to finish on a stop, after open streams are closed |
| `TELEMETRY_PROFILES` | `--telemetry-profiles` | none | The Pyroscope address; setting it turns profiles on. One with `user:token@` in it is refused |
| `TELEMETRY_PROFILE_CPU` | `--telemetry-profile-cpu` | `true` | Sample CPU while profiles are on |
| `TELEMETRY_PROFILE_MEMORY` | `--telemetry-profile-memory` | `true` | Sample allocations while profiles are on |
| `TELEMETRY_OTEL` | `--telemetry-otel` | `false` | Run OpenTelemetry, configured by the standard `OTEL_*` variables |
| `TELEMETRY_TAGS` | `--telemetry-tags` | `{}` | Labels on every profile and resource attributes on every trace and metric, as a JSON object |
| `DELIVERY_RESOURCES` | `--delivery-resources` | none | The default for whether a client reads resources, `on`, or takes them as tools, `off` |
| `DELIVERY_LISTED` | `--delivery-listed` | none | The default for what `resources/list` shows: a comma string of `skills`, `prompts` and `agents` |
| `DELIVERY_VIA` | `--delivery-via` | none | The default for how a client takes the plugins: `mcp`, `extension` or `local` |
| `DELIVERY_MAX` | `--delivery-max` | none | The default max skills a listing holds: a whole number of 1 or more, or `all`; with none set, 100 |
| `LOG_FORMAT` | `--log-format` | `%(asctime)s %(levelname)s %(name)s: %(message)s` | The %-style format of every log line |
| `LOG_LEVELS` | `--log-levels` | none | A logger's own level over `LOG_LEVEL`, as a JSON object by logger name; `{"uvicorn.access":"INFO"}` keeps uvicorn's request line |
| `LOG_CLIENT_LEVEL` | `--log-client-level` | none | The least severe log message sent to the client; none leaves FastMCP's own |
| `HEALTH_READY_TIMEOUT` | `--health-ready-timeout` | `5` | Seconds a component's readiness check gets on `/ready` before it counts as failed |
| `HEALTH_READY_TTL` | `--health-ready-ttl` | `2` | Seconds an answer of `/ready` is reused; `0` reuses none |
| `OPENAPI_ENABLED` | `--openapi-enabled` | `false` | Hand `/openapi.yaml`, `/openapi.json` and `/config.schema.json` to kubed-mcp's built-in document. Off, kb serves its own `/openapi.yaml` |
| `OPENAPI_TITLE` | `--openapi-title` | none | The built-in document's title, with `OPENAPI_ENABLED` on; the server's name when unset |
| `OPENAPI_DESCRIPTION` | `--openapi-description` | none | The built-in document's description, with `OPENAPI_ENABLED` on |
| `OPENAPI_SERVERS` | `--openapi-servers` | none | The built-in document's servers, as a JSON array, with `OPENAPI_ENABLED` on |
| `STORE_ENGINE` | `--store-engine` | `memory` | kubed-mcp's store: `memory` or `redis`. kb keeps no state there |
| `STORE_PREFIX` | `--store-prefix` | none | The prefix of every key the store writes; the server's name when unset |
| `REDIS_HOST` | `--redis-host` | `localhost` | The Redis server's host. kb itself uses none |
| `REDIS_PORT` | `--redis-port` | `6379` | The Redis server's port |
| `REDIS_DB` | `--redis-db` | `0` | The database number |
| `REDIS_USERNAME` | `--redis-username` | none | The ACL user to sign in as; none signs in with the password alone |
| `REDIS_PASSWORD` | `--redis-password` | none | The password |
| `REDIS_SSL` | `--redis-ssl` | `false` | Whether to connect over TLS |

The boot logs one line naming every item not at its default and where its value
came from, with a secret shown as `***`.

A source's credentials are the other half of the environment: each is an
`{env: NAME}` reference on the source, resolved from the process environment at
the moment of the call. A plugin never carries one. Nothing else in the process
reads the environment.

`mcp-kb schema` prints the config JSON Schema and exits, which is what
`config.schema.json` in the repository holds.

A bad config file is fatal at boot, on purpose: exit code 2 and the reason on
stderr. So is a server that **refuses its credentials** while a fetch is first
built — a 401 or a 403 from WebDAV, an authentication failure from git: exit
code 3, naming the fetch and the status. That failure is the one a wait does not
fix — a wrong app password, an account not yet let in — and a pod that exits is
restarted where everyone can see it, until it is fixed.

A config that parses but names something that cannot be *reached* is not fatal —
that fetch is reported failed and everything else is served — and nor is a
refusal on a later refresh of a fetch already serving, which goes stale. See
[Operations](Operations).

## Docker

```bash
docker run --name mcp-kb -d -p 127.0.0.1:8000:8000 \
  --mount type=volume,source=mcp-kb-cache,target=/var/cache/mcp-kb \
  --mount "type=bind,source=$PWD/config.yaml,target=/etc/mcp-kb/config.yaml,readonly" \
  -e GITHUB_TOKEN \
  kubed/mcp-kb:latest
```

A cache volume and your config, and that is the deployment. Leave the config
mount off and the image serves its built-in example.

Use `--mount`, not `-v`, for the config: `-v` creates a missing source as a
**directory**, and the container then fails with "not a directory". `--mount`
refuses a missing file up front. The config is read-only; the cache is not, and
wants to be a **named volume** rather than a bind mount — a named volume
inherits the image's ownership of `/var/cache/mcp-kb` and needs nothing further,
where a host directory arrives owned by whoever made it.

`127.0.0.1` keeps the port on this machine. The server has no auth, so publish
it wider only behind something that has.

The container runs as uid **65534**. If the cache is not writable by it the
server still serves — the catalogue is built in memory either way — but it logs
that it cannot write `index.json` and re-downloads everything on every restart.

`-e GITHUB_TOKEN` passes a variable through for an `{env: GITHUB_TOKEN}`
reference in the config. Never put a credential in a source URL; the server
refuses one that carries it.

## Kubernetes

There are no manifests in this repository — deployment is the installer's — but
six details are worth copying rather than rediscovering.

**The config, and prompts, come from ConfigMaps.** Mount the config at
`/etc/mcp-kb/config.yaml` and, if you ship prompts or skills with the
deployment rather than from a remote, mount them somewhere and declare a plugin
at `file:///that/path`. A ConfigMap mount is **entirely symlinks** — every key
is `key → ..data/key → ..<timestamp>/key` — and that is fine: a `file://` plugin
follows a link that lands inside its own root, and the path a client sees is the
one the config asked for, not the timestamped directory behind it. A skill's own
folder is the exception: a skill holding a link is
[not served](Skills#what-makes-a-skill). Mount skills with `items`
paths (`skills/<name>/SKILL.md`), so `skills` is the one link and each skill's
folder is a real directory behind it.

```yaml
plugins:
- name: grafana-prompts
  source: file:///srv/prompts/grafana
  prompts: ["*.md"]
```

**The cache is an `emptyDir`, and the pod needs `fsGroup`.**

```yaml
spec:
  securityContext:
    fsGroup: 65534
    runAsNonRoot: true
  containers:
  - name: mcp-kb
    volumeMounts:
    - name: cache
      mountPath: /var/cache/mcp-kb
  volumes:
  - name: cache
    emptyDir: {}
```

An `emptyDir` or a PVC mounts root-owned. The image runs as 65534, so without
`fsGroup: 65534` the cache directory is unwritable, `index.json` is never
written, and every restart re-clones everything instead of reading last boot's
trees back.

**Use a `startupProbe`, not a tight `readinessProbe`.** The first boot with an
empty cache clones every git repository and copies every WebDAV folder *before*
the server binds its port. How long that takes is a property of what you have
named, not of this server, and a readiness probe sized for the steady state will
restart the pod in the middle of it.

```yaml
startupProbe:
  httpGet: { path: /health, port: 8000 }
  periodSeconds: 5
  failureThreshold: 60
readinessProbe:
  httpGet: { path: /health, port: 8000 }
livenessProbe:
  httpGet: { path: /health, port: 8000 }
```

**Do not tie liveness to what loaded.** `/health` answers 200 whenever the
process is serving, *including* when a fetch failed to load — the failure is
reported inside `fetches` and on every plugin that reads it, and everything that
did load is still being served. That is the design: one unreachable remote must
not take a working catalogue down. A probe that parses the body and fails on a
failed fetch converts a partial outage into a restart loop, and a restart does
not fix an unreachable remote. Alert on the body; probe on the status code. The
one restart that is worth it — refused credentials on a first build — the
process already does by exiting.

**Give a stop longer than 15 seconds.** Keep `terminationGracePeriodSeconds`
above `GRACEFUL_TIMEOUT`, 15 by default, so in-flight calls finish and open
streams close before the kill.

**Credentials are Secrets, referenced by name.** The config file holds
`{env: NEXTCLOUD_PASSWORD}`, never a value, so it is safe to keep in a ConfigMap
and in git:

```yaml
env:
- name: NEXTCLOUD_PASSWORD
  valueFrom:
    secretKeyRef: { name: mcp-kb, key: nextcloud-password }
```

An `env`/`secretKeyRef` value is fixed when the pod starts, so rotating the
Secret needs a `kubectl rollout restart`.

## stdio

```bash
CONFIG_FILE=./config.yaml CACHE_DIR=./.cache TRANSPORT=stdio mcp-kb
```

One process, one client, over pipes — the client launches the server. There is no
URL, so there are no query parameters and no headers: nothing is scoped and every
MCP feature is assumed present, which is right for the clients that launch a
server this way. `/health`, `/reindex` and `/openapi.yaml` are HTTP routes and do
not exist in this mode.

---

[Home](Home) · [Installing](Installing) · [Sources](Sources) · [Plugins](Plugins) · [Operations](Operations)
