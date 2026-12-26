# The config file

Write one YAML file that says what mcp-kb serves: where skills come from, which folders hold them,
and what clients see. It can say how the server runs too, and every item in it also has an
environment variable and a flag that beat the file (see [Deployment](Deployment)).

The server reads the file that `--config-file` or `CONFIG_FILE` names, and no file unless one is
named. The image names `/etc/mcp-kb/config.yaml` and ships
[`examples/config.yaml`](https://github.com/kubed-io/mcp-kb/blob/main/examples/config.yaml) there,
which is the best place to start.

## Four lists

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/kubed-io/mcp-kb/main/config.schema.json

sources:            # where the bytes come from, and how to log in
- name: github
  url: git+https://github.com

marketplaces:       # catalogues of plugins somebody publishes, under a source
- name: grafana
  source: github://grafana/skills?ref=51d33e71e191b409bbd25fc7be2684c610d18166
  library: true     # and a library of the same name

plugins:            # folders of skills and prompts, under a source
- name: house-runbooks
  category: operations
  source: github://acme/handbook//runbooks?ref=main

libraries:          # what a client sees: skill://<library>/...
- name: ops
  plugins: [house-runbooks]
```

Replace `acme/handbook` with a repository you can read. It is a placeholder, and the `house-runbooks`
plugin fails to fetch until you do. The `grafana` marketplace points at a public repository and
loads as written.

| List | Holds | Read |
|---|---|---|
| `sources` | a backend, named once: a git host, a [WebDAV][] server, a local path | [Sources](Sources) |
| `marketplaces` | somebody's catalogue of plugins, named once | [Libraries](Libraries#marketplaces) |
| `plugins` | a folder of skills and prompts, with a category and tags | [Plugins](Plugins) |
| `libraries` | a named group of plugins: a marketplace, a list, or a query | [Libraries](Libraries) |

[Configuration](Configuration) lists every field of all four, generated from the code.

A marketplace is often all you need. Declare a published one with `library: true` and its plugins
come with it, as a library of its name. Declare `plugins` when you want your own folder, and
`libraries` for your own grouping of somebody else's.

## Secrets

A credential never goes in the file. Write a reference to an environment variable, and the server
resolves it when it uses the credential:

```yaml
auth:
  username: x-access-token
  password:
    env: GITHUB_TOKEN
```

That keeps the file safe in git or a ConfigMap. This block sits inside a source in `sources`, and
[Sources](Sources) shows it in place.

## Mistakes

A config that doesn't parse, or has a key the schema doesn't know, stops the server at boot with
exit code 2 and the reason on stderr. `mcp-kb schema` prints the JSON Schema, and the `$schema`
line above gives your editor completion and validation as you type.

A config that parses but names something unreachable doesn't stop the server. That part is reported
in `/health` and everything else is served. [Operations](Operations) shows how to read it.

---

See also: [Sources](Sources) for backends and credentials, [Plugins](Plugins) for what a plugin
serves, [Libraries](Libraries) for grouping, [Quick start](Quick-Start) to run one.

[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
