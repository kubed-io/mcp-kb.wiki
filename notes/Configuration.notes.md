## Setting an item without the file

Every item is set by, from lowest to highest: its default, the config file, its
environment variable, its flag. A mapping merges key by key, so `PORT=9000`
moves the port and keeps the file's `server.host`; a list or a value replaces
what is below it whole. A blank value is unset, so `PORT=` leaves the port to
the file. No file is read unless `--config-file` or `CONFIG_FILE` names one;
the image sets `CONFIG_FILE=/etc/mcp-kb/config.yaml`, so in the image a run
without a file sets `CONFIG_FILE=` (blank, which counts as unset).

`KB_SOURCES`, `KB_PLUGINS` and `KB_LIBRARIES`, and their flags, take a JSON
array, and it is the whole list: never merged with the file's by position. A
config needs no file at all:

```bash
KB_SOURCES='[{"name": "local", "url": "file:///srv/kb"}]' \
KB_PLUGINS='[{"name": "runbooks", "source": "local://runbooks"}]' \
KB_LIBRARIES='[{"name": "ops", "plugins": ["runbooks"]}]' \
mcp-kb
```

A value that does not load stops the boot with exit code 2, one line per error
naming its item and where it came from: `sources[0].url (env KB_SOURCES): …`.

When serving starts, the server logs one line on `kubed.mcp.config` naming each
item not at its default, its value and where it came from, which is how to check
what a deployment actually set. A secret prints as `***`, and a source's
credential is an `{env:}` reference, so the line names the variable and never
its value:

```text
config: cache_dir="/data/kb" (env CACHE_DIR), server.port=9000 (arg --port), telemetry.profiles=*** (env TELEMETRY_PROFILES)
```

## `transport` is stdio or http

kb serves `stdio`, the default, or `http`; the image sets `http`. The schema lists kubed-mcp's four
transports, but `sse` and `streamable-http` stop the boot at load with
`transport (<source>): kb serves stdio or http`.

## Omitting `skills`, `prompts` or `files` is not the same as emptying it

The three lists have three states, and the table can only show two of them. A
`prompts` or `files` list that is **there** is the whole answer for that kind; a
`skills` list, of folders and never globs, adds to `skills/` and to what the
manifest and the entry declare. A list that is **absent** falls through: to the
conventions and the plugin's own `plugin.json`, merged as
[Plugins](Plugins#how-they-merge) says. An **empty** list is an answer too —
serve none of that kind, and for `skills: []` no agent or prompt either: a
plugin with no skills is never added to the server's plugin layer, which serves
both.

So `prompts: []` is how a repository of skills stops offering the `prompts/`
directory it keeps for its own development, and leaving `prompts` out entirely
is how you say "whatever this plugin publishes". They read alike and mean
opposite things, which is worth knowing before spending an afternoon on why a
file appeared.

## A library selects one way, and `source` is not one of the two

`source` on a library makes it a **marketplace** library: the catalogue
published there is its shape, and `plugins:` may add beside it. A
`pluginSelector` is a query over every plugin the config knows. Asking for both
at once is refused at load, naming the library, because a marketplace library's
shape is the catalogue's and a query would have to run before the catalogue had
been read.

A library that selects nothing at all — no `source`, no `plugins`, no
`pluginSelector` — is refused for the same reason: it is a name with nothing
behind it, and a config that serves nothing should say so at boot rather than at
the first read.

## A library cannot be named `mcp-kb`

A library's `name` must be unique and match the pattern above, and it may not be
`mcp-kb`, which is the server's own name. A prompt's name is prefixed by its
library, and a prompt of a library named like the server would go without that
prefix, so the config is refused at load.

## `telemetry` is what the process reports, not what it serves

Without the section, every signal is off. With it, the server can send
profiles to Pyroscope and OpenTelemetry traces and metrics:

```yaml
telemetry:
  profiles: http://pyroscope.example.com:4040
  otel: true
  tags: {team: platform}
```

Setting `profiles` turns profiles on, and `otel: true` turns on traces and
metrics. The service name is `OTEL_SERVICE_NAME`, else `mcp-kb`. The standard
`OTEL_*` variables configure OpenTelemetry, and `POD_NAME` and `POD_NAMESPACE`,
set from the downward API, label profiles by pod; the config's `tags` win over
them. The image sets `SERVICE_REPOSITORY` and `SERVICE_GIT_REF`, so its profiles carry
`service_repository` and `service_git_ref`, and Pyroscope opens each frame's source at the
image's commit through the repository's `.pyroscope.yaml`; a `tags` entry of either name wins
here too. Metrics are pushed over OTLP, or scraped from the exporter's own port
with `OTEL_METRICS_EXPORTER=prometheus`. The server adds no metrics route.

A `profiles` address with `user:token@` in it is refused, as a source URL is.
Signals start once, when the server starts. Editing the section costs no
refetch, since it changes nothing that is served.

The image has the packages. A pip install needs `kubed-mcp-kb[telemetry]`;
without it, each signal that is on logs one warning naming
`kubed-mcp[telemetry]`, and the server serves without that signal.
