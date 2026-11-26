# The config file

One YAML file says **what** the server serves, and can say how it runs too.
Every item in it can also be set from an env var or with a flag, which beat the
file; they are in [Deployment](Deployment).

The server reads the file `--config-file` / `CONFIG_FILE` names, and no file
unless one is named. The image names `/etc/mcp-kb/config.yaml` and ships
[`examples/config.yaml`](https://github.com/kubed-io/mcp-kb/blob/main/examples/config.yaml)
there, which is the best place to start.

## Three lists

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/kubed-io/mcp-kb/main/config.schema.json

sources:            # where the bytes come from, and how to log in
- name: github
  url: git+https://github.com

plugins:            # folders of skills and prompts, under a source
- name: house-runbooks
  category: operations
  source: github://acme/handbook//runbooks?ref=main

libraries:          # what a client sees: skill://<library>/...
- name: grafana
  source: github://grafana/skills?ref=51d33e71e191b409bbd25fc7be2684c610d18166
- name: ops
  plugins: [house-runbooks]
```

| Key | Is | Read |
|---|---|---|
| `sources` | a backend, named once: a git host, a WebDAV server, a local path | **[Sources](Sources)** |
| `plugins` | a folder of skills and prompts, with a category and tags | **[Plugins](Plugins)** |
| `libraries` | a named group of plugins — a marketplace, a list, or a query | **[Libraries](Libraries)** |

Every field of all three is in the **[field reference](Configuration)**,
generated from the code.

A library is often all you need: point one at a published marketplace and its
plugins come with it. Declare `plugins` when you want your own folder, or your
own grouping of somebody else's.

## Secrets

A credential is never written into the file. It is a reference to an environment
variable, resolved when it is used:

```yaml
auth:
  username: x-access-token
  password: {env: GITHUB_TOKEN}
```

So the file is safe to keep in git or a ConfigMap.

## Mistakes

A config that does not parse, or has a key the schema does not know, stops the
server at boot with exit code 2 and the reason on stderr. `mcp-kb schema` prints
the JSON Schema, and the `$schema` line above gives an editor completion and
validation as you type.

A config that parses but names something unreachable does not stop it: that
part is reported in `/health` and everything else is served. See
[Operations](Operations).

---

[Home](Home) · [Sources](Sources) · [Plugins](Plugins) · [Libraries](Libraries) · [Configuration](Configuration)
