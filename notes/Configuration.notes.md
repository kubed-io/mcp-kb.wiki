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
them. Metrics are pushed over OTLP, or scraped from the exporter's own port
with `OTEL_METRICS_EXPORTER=prometheus`. The server adds no metrics route.

A `profiles` address with `user:token@` in it is refused, as a source URL is.
Signals start once, when the server starts. Editing the section costs no
refetch, since it changes nothing that is served.

The image has the packages. A pip install needs `kubed-mcp-kb[telemetry]`;
without it, each signal that is on logs one warning naming
`kubed-mcp[telemetry]`, and the server serves without that signal.
