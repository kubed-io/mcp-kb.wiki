# Deployment

Run mcp-kb as a service: in Docker, on [Kubernetes][] or over stdio, with the settings each one
needs. To connect a client to a running server, read [Installing](Installing). For a first run on
your own machine, read [Quick start](Quick-Start).

The image is the whole artifact. It bakes in no skills. Give it a config file and a writable cache
directory and it serves what the config names. It ships an example config, so it also runs with
none. To write your own, read [The config file](Config-File).

## Flags and environment

You can set every config item three ways: in the config file, with an environment variable, or with
a flag. A container is usually configured with variables, and a developer reaches for flags. A flag
beats the variable, which beats the file, which beats the default.

- A list or a map read from a variable or a flag is JSON.
- A list replaces the file's list whole. `KB_SOURCES` is the entire `sources` list and is never
  merged with the file's by position.
- A map merges key by key, so `TELEMETRY_TAGS` sets its keys in the file's `tags` and leaves the
  others.
- A blank value counts as unset.

[Configuration](Configuration) lists every item with its names, and `mcp-kb --help` prints them.

| Env | Flag | Default | Notes |
|---|---|---|---|
| `CONFIG_FILE` | `--config-file` | none; the image's is `/etc/mcp-kb/config.yaml` | The YAML config file. Outside the image no file is read unless one is named; the image sets it, so there a file-less run sets `CONFIG_FILE=` (blank counts as unset). A leftover `CONFIG` stops the boot with exit code 2, naming `CONFIG_FILE` |
| `KB_SOURCES` | `--sources` | `[]` | The config's `sources`, as JSON |
| `KB_MARKETPLACES` | `--marketplaces` | `[]` | The config's `marketplaces`, as JSON |
| `KB_PLUGINS` | `--plugins` | `[]` | The config's `plugins`, as JSON |
| `KB_LIBRARIES` | `--libraries` | `[]` | The config's `libraries`, as JSON |
| `CACHE_DIR` | `--cache-dir` | `/var/cache/mcp-kb` | Where a non-`file://` source materialises, and where `index.json` lives |
| `TRANSPORT` | `--transport` | `stdio`; the image's is `http` | `stdio` or `http`; `sse` and `streamable-http` are refused |
| `HOST` | `--host` | `0.0.0.0` | Bind address, http only |
| `PORT` | `--port` | `8000` | Port, http only |
| `LOG_LEVEL` | `--log-level` | `INFO` | The least severe line written, by every logger in the process. A fetch, marketplace, plugin or library changing state is `INFO`, `WARNING` (stale, skipped) or `ERROR` (failed). Traffic is held back to `DEBUG`: a request line per [MCP][] call from uvicorn, and a line per [WebDAV][] request from httpx |
| `GRACEFUL_TIMEOUT` | `--graceful-timeout` | `15` | How many seconds HTTP calls in flight get to finish on a stop, after open streams are closed |
| `OPENAPI` | `--openapi` | `false` | Hand `/openapi.yaml`, `/openapi.json` and `/config.schema.json` to kubed-mcp's built-in document and config schema, which leave out `/reindex`. Off, kb serves its own `/openapi.yaml` |
| `TELEMETRY_PROFILES` | `--telemetry-profiles` | none | The [Pyroscope][] address; setting it turns profiles on. One with `user:token@` in it is refused |
| `TELEMETRY_PROFILE_CPU` | `--telemetry-profile-cpu` | `true` | Sample CPU while profiles are on |
| `TELEMETRY_PROFILE_MEMORY` | `--telemetry-profile-memory` | `true` | Sample allocations while profiles are on |
| `TELEMETRY_OTEL` | `--telemetry-otel` | `false` | Run [OpenTelemetry][], configured by the standard `OTEL_*` variables |
| `TELEMETRY_TAGS` | `--telemetry-tags` | `{}` | Labels on every profile and resource attributes on every trace and metric, as a JSON object |
| `DELIVERY_RESOURCES` | `--delivery-resources` | none | The default for whether a client reads resources, `on`, or takes them as tools, `off` |
| `DELIVERY_LISTED` | `--delivery-listed` | none | The default for what `resources/list` shows: a comma string of `skills`, `prompts`, `agents` and `rules` |
| `DELIVERY_VIA` | `--delivery-via` | none | The default for how a client takes the plugins: `mcp`, `extension` or `local` |
| `DELIVERY_MAX` | `--delivery-max` | none | The default max skills a listing holds: a whole number of 1 or more, or `all`; with none set, 100 |
| `DELIVERY_SHOW` | `--delivery-show` | none | The default tools listed whatever the client can take: a comma string of tool names, or `none` |
| `AUTH_TOKEN` | `--auth-token` | none | A bearer that gets a caller in; with it set, `/mcp` and `/reindex` refuse a caller that sends neither it nor, with OIDC on, a valid JWT. Never logged |
| `OIDC_ISSUER` | `--oidc-issuer` | none | The issuer a JWT must name; with `OIDC_AUDIENCE` and `OIDC_JWKS_URI`, which are set together with it or not at all, turns OIDC on |
| `OIDC_AUDIENCE` | `--oidc-audience` | none | The audience a JWT must include |
| `OIDC_JWKS_URI` | `--oidc-jwks-uri` | none | Where the issuer publishes its signing keys |
| `OIDC_ROLES` | `--oidc-roles` | none | A comma string; a JWT must hold one of these roles, none checks none |
| `OIDC_ROLES_CLAIM` | `--oidc-roles-claim` | `roles` | The claim holding the roles; dots walk into objects |
| `LOG_FORMAT` | `--log-format` | `%(asctime)s %(levelname)s %(name)s: %(message)s` | The %-style format of every log line |
| `LOG_LEVELS` | `--log-levels` | none | A logger's own level over `LOG_LEVEL`, as a JSON object by logger name; `{"uvicorn.access":"INFO"}` keeps uvicorn's request line |
| `LOG_CLIENT_LEVEL` | `--log-client-level` | none | The least severe log message sent to the client; none leaves [FastMCP][]'s own |
| `STORE_ENGINE` | `--store-engine` | `memory` | kubed-mcp's store: `memory` or `redis`. kb keeps no state there |
| `STORE_PREFIX` | `--store-prefix` | none | The prefix of every key the store writes; the server's name when unset |
| `REDIS_HOST` | `--redis-host` | `localhost` | The [Redis][] server's host. kb itself uses none |
| `REDIS_PORT` | `--redis-port` | `6379` | The Redis server's port |
| `REDIS_DB` | `--redis-db` | `0` | The database number |
| `REDIS_USERNAME` | `--redis-username` | none | The ACL user to sign in as; none signs in with the password alone |
| `REDIS_PASSWORD` | `--redis-password` | none | The password |
| `REDIS_SSL` | `--redis-ssl` | `false` | Whether to connect over TLS |

`AUTH_TOKEN` and the `OIDC_*` items turn sign-in on. [Sign-in](#sign-in) says who each lets in and
what stays open.

The boot logs one line naming every item not at its default and where its value came from, with a
secret shown as `***`.

A source's credentials are the other half of the environment. Each is an `{env: NAME}` reference on
the source, resolved from the process environment when the call is made. A plugin never carries
one, and nothing else in the process reads the environment.

`mcp-kb schema` prints the config JSON Schema and exits. It is what `config.schema.json` in the
repository holds.

### What stops the server

A bad config file is fatal at boot: exit code 2, and the reason on stderr. So is a server that
refuses your credentials while a fetch is first built (a 401 or 403 from [WebDAV][], an
authentication failure from git): exit code 3, naming the fetch and the status. Waiting does not
fix a wrong app password or an account not yet let in, and a pod that exits is restarted where
everyone can see it, until you fix it.

A git or WebDAV source whose cache folder can't be written is fatal too: exit code 2, naming the
folder and `CACHE_DIR`. Set `CACHE_DIR` to a folder the server can write, or fix its ownership.

A config that parses but names something unreachable is not fatal. That fetch is reported as failed
and everything else is served. A refusal on a later refresh of a fetch already serving doesn't stop
the server either: that fetch goes stale. [Operations](Operations) shows how to see both.

## Docker

```bash
docker run --name mcp-kb -d -p 127.0.0.1:8000:8000 \
  --mount type=volume,source=mcp-kb-cache,target=/var/cache/mcp-kb \
  --mount "type=bind,source=$PWD/config.yaml,target=/etc/mcp-kb/config.yaml,readonly" \
  -e GITHUB_TOKEN \
  kubed/mcp-kb:latest
```

Run it from a folder that holds your `config.yaml`. A cache volume and your config are the whole
deployment. Leave the config mount off and the image serves its built-in example. Set `GITHUB_TOKEN`
in your shell first, or drop the `-e` line if your sources are public.

Mount the config with `--mount`, not `-v`. `-v` creates a missing source as a directory, and the
container then fails with "not a directory". `--mount` refuses a missing file up front. The config
is read-only. The cache is not, and works best as a named volume: it inherits the image's ownership
of `/var/cache/mcp-kb`, where a host directory arrives owned by whoever made it.

`127.0.0.1` keeps the port on this machine. With nothing set the server has no sign-in, so publish
it wider behind something that has, such as [agentgateway](Agentgateway), or set `AUTH_TOKEN` or the
three `OIDC_*` items that name an issuer. [Sign-in](#sign-in) says who each lets in.

The container runs as uid 65534. If that user can't write the cache and a source is git or
[WebDAV][], the server refuses to start: exit code 2, naming the folder and `CACHE_DIR`. A config
with only `file://` sources still serves, and logs that it can't write `index.json`.

`-e GITHUB_TOKEN` passes a variable through for an `{env: GITHUB_TOKEN}` reference in the config.
The server refuses a source URL that carries a credential.

## Sign-in

With nothing set, everybody gets in. Set a token, an issuer or both, and `/mcp` and `/reindex`
answer `401` to a caller whose bearer does not get in:

| Set | Who gets in |
|---|---|
| Nothing (the default) | Everybody |
| `AUTH_TOKEN` | Whoever sends `Authorization: Bearer` with that token |
| `OIDC_ISSUER`, `OIDC_AUDIENCE` and `OIDC_JWKS_URI` | Whoever sends a valid JWT from that issuer for that audience, holding one of `OIDC_ROLES` when it is set |
| Both | Either |

Everybody who gets in is served the same: a scope still comes from the request's own headers and
query. `/health`, `/started`, `/ready` and `/openapi.yaml` answer without a bearer whatever is set,
so a probe needs no token, and `/health` shows its whole report to anybody: library, plugin and
fetch names, and the paths of files a plugin left out, never a file's contents. Over stdio nothing
is checked. The token and the issuer are read at start, so a new token or issuer takes a restart. Keep the token in a Secret, like a source's
[credentials](#credentials-are-secrets-referenced-by-name).

The server logs one line at start to confirm it: with nothing set it logs `auth: none, every caller is
admin` (kb has no admin notion; every caller is served the same), and with sign-in on it logs
`auth: token`, `auth: oidc` or `auth: token, oidc`.

A gateway that checks the bearer itself has to pass it on, or the server sees none and refuses the
call. [Behind agentgateway](Agentgateway#gateway-facts-that-bite) says how.

## Kubernetes

This repository has no manifests, because the installer owns the deployment. These six details are
worth copying.

### Config and prompts come from ConfigMaps

Mount the config at `/etc/mcp-kb/config.yaml`. To ship prompts or skills with the deployment instead
of fetching them from a remote, mount them in a folder and declare a plugin at `file:///that/path`.
The folder has to exist: a `file://` source whose path is missing fails with "is not a directory".

```yaml
plugins:
- name: grafana-prompts
  source: file:///srv/prompts/grafana
  prompts: ["*.md"]
```

A ConfigMap mount is all symlinks: each key is `key → ..data/key → ..<timestamp>/key`. A `file://`
plugin follows a link that lands inside its own root, and a client sees the path the config asked
for, not the timestamped directory behind it. A skill's own folder is the exception: a skill
holding a link is [not served](Skills#what-makes-a-skill). Mount skills with `items` paths
(`skills/<name>/SKILL.md`), so `skills` is the one link and each skill's folder is a real directory
behind it.

### The cache is an emptyDir, and the pod needs fsGroup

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

An `emptyDir` or a PVC mounts root-owned, and the image runs as 65534. Without `fsGroup: 65534` the
cache directory is unwritable, and with a git or WebDAV source the server exits 2 at boot.

### Use a startupProbe

The first boot with an empty cache clones and copies what the marketplaces, the picked plugins and
the ones they depend on need before the server binds its port. How long that takes depends on what
you named, not on this server, and a readiness probe sized for steady state restarts the pod in the
middle of it.

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8000
  periodSeconds: 5
  failureThreshold: 60
readinessProbe:
  httpGet:
    path: /health
    port: 8000
livenessProbe:
  httpGet:
    path: /health
    port: 8000
```

### Don't tie liveness to what loaded

`/health` answers 200 whenever the process is serving, including when a fetch failed to load. The
failure shows inside `components.catalogue.fetches` and on every plugin that reads that fetch, and
everything that did load keeps being served. One unreachable remote doesn't take a working catalogue
down. A probe that parses the body and fails on a failed fetch turns a partial outage into a restart
loop, and a restart doesn't fix an unreachable remote. Alert on the body and probe on the status
code. The one restart that helps, refused credentials on a first build, the process already does by
exiting.

### Give a stop longer than 15 seconds

Keep `terminationGracePeriodSeconds` above `GRACEFUL_TIMEOUT` (15 by default), so in-flight calls
finish and open streams close before the kill.

### Credentials are Secrets, referenced by name

The config file holds `{env: NEXTCLOUD_PASSWORD}` and never a value, so it is safe to keep in a
ConfigMap and in git:

```yaml
env:
- name: NEXTCLOUD_PASSWORD
  valueFrom:
    secretKeyRef:
      name: mcp-kb
      key: nextcloud-password
```

A value from `env` and `secretKeyRef` is fixed when the pod starts, so rotating the Secret takes a
`kubectl rollout restart`.

## stdio

```bash
mkdir -p .cache
CONFIG_FILE=./config.yaml CACHE_DIR=./.cache TRANSPORT=stdio mcp-kb
```

This runs one process for one client over pipes, and the client launches the server. With no URL
there are no query parameters and no headers, so nothing is scoped and every MCP feature is assumed
present. That suits the clients that launch a server this way. `/health`, `/reindex` and
`/openapi.yaml` are HTTP routes and don't exist in this mode. [Installing](Installing) has the pip,
[uvx][] and Docker forms and a first `config.yaml`.

---

See also: [Installing](Installing) for client setup, [Operations](Operations) for health and
rebuilds, [Sources](Sources) for credentials and refresh, [Configuration](Configuration) for every
item.

[FastMCP]: https://gofastmcp.com/
[Kubernetes]: https://kubernetes.io/
[MCP]: https://modelcontextprotocol.io/
[OpenTelemetry]: https://opentelemetry.io/
[Pyroscope]: https://grafana.com/oss/pyroscope/
[Redis]: https://redis.io/
[uvx]: https://docs.astral.sh/uv/guides/tools/
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
