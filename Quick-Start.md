# Quick start

Run mcp-kb on your own machine and point a client at `http://localhost:8000/mcp`. Docker is the
quickest way, and a Python install without Docker is below it. For the production shape
([Kubernetes][], probes, credentials) read [Deployment](Deployment). To connect a client, read
[Installing](Installing).

## Docker

Docker has to be installed and running. This one line works in PowerShell, Command Prompt and
POSIX shells, from any directory:

```text
docker run --name mcp-kb -d -p 127.0.0.1:8000:8000 --mount type=volume,source=mcp-kb-cache,target=/var/cache/mcp-kb kubed/mcp-kb:latest
```

You need no clone and no config. The image carries an example config with four pinned public
GitHub marketplaces, each served as a library, and it fetches them before it binds the port. That takes about 15 seconds once
the image is pulled, and `/ready` refuses connections for the first few seconds. Watch it with
`docker logs -f mcp-kb`. When `http://localhost:8000/ready` answers, the [MCP][] URL is
`http://localhost:8000/mcp`.

To see what loaded:

```bash
curl -s http://localhost:8000/health | jq .components.catalogue
```

The counts of libraries, plugins, skills and prompts are under `components.catalogue`.
[Operations](Operations) explains each field.

Stop the container with `docker stop mcp-kb` and start it again with `docker start mcp-kb`. To
change its startup options, remove it with `docker rm mcp-kb` and run a new command. The cache
volume stays.

### Use your own config

To choose your own libraries, clone the repository and run the commands below from its root, where
`examples/config.yaml` lives. Edit that file, or point the command at a YAML file of your own. If
you started the container above, stop and remove it first, because both use the name `mcp-kb`.

**PowerShell:**

```powershell
if (-not (Test-Path -LiteralPath ./examples/config.yaml -PathType Leaf)) { throw 'Create a config YAML file first, or run from the repository root.' }
$configPath = (Resolve-Path -LiteralPath ./examples/config.yaml).Path
docker run --name mcp-kb -d -p 127.0.0.1:8000:8000 --mount type=volume,source=mcp-kb-cache,target=/var/cache/mcp-kb --mount "type=bind,source=$configPath,target=/etc/mcp-kb/config.yaml,readonly" kubed/mcp-kb:latest
```

**Bash or another POSIX shell:**

```bash
if [ -f ./examples/config.yaml ]; then
  docker run --name mcp-kb -d -p 127.0.0.1:8000:8000 \
    --mount type=volume,source=mcp-kb-cache,target=/var/cache/mcp-kb \
    --mount "type=bind,source=$PWD/examples/config.yaml,target=/etc/mcp-kb/config.yaml,readonly" \
    kubed/mcp-kb:latest
else
  printf '%s\n' 'Create a config YAML file first, or run from the repository root.' >&2
fi
```

The host config has to be a file. If the source is missing, Docker's `-v` creates a directory
there, even when the name ends in `.yaml`, and mounting it over the image's config fails with "not
a directory". `--mount` refuses a missing source at once. If an earlier attempt left a directory
called `config.yaml`, delete it and use a real YAML file.

Keep the cache as a named volume, as above. A named volume inherits the image's ownership of
`/var/cache/mcp-kb`. A host directory arrives owned by whoever made it, and the container runs as
uid 65534, so it needs write access to that directory.

For a private source, add `-e GITHUB_TOKEN` before the image name. The config reads it through an
`{env: GITHUB_TOKEN}` reference, and the public example needs no token. The server refuses a
source URL that carries a credential.

To write the config, read [The config file](Config-File).

## Python without Docker

You need Python 3.11 or newer and a `git clone` (a downloaded ZIP has no `.git` folder, and the
install fails with "unable to detect version"). Skip the first two commands if you already have
the checkout:

```text
git clone https://github.com/kubed-io/mcp-kb.git
cd mcp-kb
python -m venv .venv
```

In PowerShell, which needs no activated environment:

```powershell
./.venv/Scripts/python.exe -m pip install .
./.venv/Scripts/mcp-kb.exe --config-file ./examples/config.yaml --cache-dir ./.cache/mcp-kb --host 127.0.0.1 --transport http
```

In a POSIX shell:

```bash
./.venv/bin/python -m pip install .
./.venv/bin/mcp-kb --config-file ./examples/config.yaml --cache-dir ./.cache/mcp-kb --host 127.0.0.1 --transport http
```

This serves the same HTTP endpoint as Docker. Stop the Docker container first, or add
`--port 8001` to run both. The server does not look for a config in the current directory: it
reads one only when you name it with `--config-file` or `CONFIG_FILE`, and the cache defaults to
`/var/cache/mcp-kb` even on Windows, which is why both flags are explicit above. If you installed
the release from [PyPI][] instead, run `mcp-kb` with the same four arguments.

For a client that launches the server over pipes, leave out `--transport http`. Outside the image,
`mcp-kb` serves stdio. [Installing](Installing) shows that setup.

---

See also: [Installing](Installing) for connecting a client, [Deployment](Deployment) for a lasting
install, [How it works](How-It-Works) for the pieces, [Configuration](Configuration) for every setting.

[Kubernetes]: https://kubernetes.io/
[MCP]: https://modelcontextprotocol.io/
[PyPI]: https://pypi.org/
