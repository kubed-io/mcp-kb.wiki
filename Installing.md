# Installing

Install mcp-kb from [PyPI][], with [uvx][] or from [Docker Hub][], and connect [Claude Code][],
[n8n][], [VS Code][] or any other [MCP][] client. It is listed in the [MCP Registry][] as
[io.kubed/mcp-kb](https://registry.modelcontextprotocol.io/v0.1/servers/io.kubed%2Fmcp-kb/versions/latest).

## Install it

Pick one. Each runs a stdio server that your client starts.

```sh
pip install kubed-mcp-kb
mcp-kb
```

```sh
uvx kubed-mcp-kb
```

```sh
docker run -i --rm kubed/mcp-kb --transport stdio
```

The image serves its bundled example. With pip or uvx and nothing set, the server starts and serves
an empty catalogue, so give it a config. [On your machine, over stdio](#on-your-machine-over-stdio)
shows how. To run it as an HTTP service instead, read [Quick start](Quick-Start) and
[Deployment](Deployment).

## Connect a client

You need the server's [MCP][] URL. There is no token: every skill it serves is public markdown,
and the config file that names them is not reachable through it. The examples use
`http://localhost:8000/mcp`, which is the address the [Quick start](Quick-Start) gives you. Use
wherever yours runs; in [Kubernetes][] that is the Service's name.

### The URL, and what you can put on it

The bare URL serves everything to a client that reads MCP resources. Query parameters change what a
client is shown: `?resources=off` for a client that only calls tools, and `?library=`, `?category=`
and `?tag=` to give it part of the catalogue. Each has a `Kb-` header that wins over it, so a
setting pinned in a credential can't be overridden by whoever pastes the URL.
[Parameters and headers](Parameters-and-Headers) lists every one, and [Scoping](Scoping) explains
the scope.

### Claude Code

Add this to `.mcp.json` in the project, or use `claude mcp add`:

```json
{
  "mcpServers": {
    "mcp-kb": {
      "type": "http",
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

[Claude Code][] reads MCP resources and uses MCP prompts, so it wants the bare URL. Each skill's
`SKILL.md` arrives as a resource, the [prompts](Prompts) arrive as slash commands, and the resource
tools stay hidden.

### n8n

Attach an MCP Client Tool node to an AI Agent. [n8n][] has no notion of MCP resources or prompts. It
calls tools and nothing else, so the bare URL makes this server look empty.

- Put `?resources=off` on the URL. `list_resources` and `read_resource` appear once the server
  serves a plugin with a skill, an agent, a prompt file or a rule file.
- Add `?listed=prompts` to list the prompt files too, and read one at its `prompt://` address with
  `read_resource`.
- To scope the agent, attach a Header Auth credential to the node and set `Kb-Library` (or
  `Kb-Category`, `Kb-Tag`) in it. A header beats the URL, so a credential is the one place a scope
  can't be edited away by whoever copies the node.

```text
http://localhost:8000/mcp?resources=off
```

Put the scope in the credential when the credential is shared. Put it in the URL when one
credential serves several agents that each need a different slice.

### VS Code with Copilot Chat

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "mcp-kb": {
      "type": "http",
      "url": "http://localhost:8000/mcp"
    }
  }
}
```

[VS Code][] reads resources and prompts, so the bare URL works. With no header, though, kb treats a
client that names itself Visual Studio Code as one with resources off and lists
`list_resources` and `read_resource` for it. A client that names itself otherwise (`?client=foo`) is
not treated that way. Send `Kb-Resources: on` to list neither. [Copilot][] Chat is the chat view
inside VS Code.

### Any other client

Any client that speaks MCP Streamable HTTP works. Add `?resources=off` if it can't read resources,
and nothing if it can. If you're not sure, ask it for a tool list. A client that has both features
sees no tools at all, VS Code aside; one that can't read resources sees the two resource tools once
the server serves a skill, an agent, a prompt file or a rule file.

To check on the server without an MCP client, use [Operations](Operations).

## On your machine, over stdio

Over stdio nothing is narrowed, because there is no URL or header to carry a scope. Outside the
image, two variables decide what the server serves:

| Variable | What it does |
|---|---|
| `CONFIG_FILE` | The config naming the sources, marketplaces, plugins and libraries ([The config file](Config-File)). Without it the server starts and serves nothing. |
| `CACHE_DIR` | A folder you can write. A git or [WebDAV][] source is fetched into it, and the default, `/var/cache/mcp-kb`, belongs to the image. A `file://` source needs neither. |

Set `CACHE_DIR` whenever you set `CONFIG_FILE`. With only `CONFIG_FILE` set and a git or WebDAV
source, the default folder may not be yours to write, and the server refuses to start: it exits with
code 2 and names the folder and `CACHE_DIR` on stderr.

Create a small config to start from. It serves one pinned library from GitHub:

```sh
cat > config.yaml <<'EOF'
sources:
- name: github
  url: git+https://github.com
marketplaces:
- name: superpowers
  source: github://obra/superpowers?ref=b36e0829c6d0140e93cfef2ca599b1b07d4a7797
  library: true
EOF
```

### pip

```bash
pip install kubed-mcp-kb
CONFIG_FILE=./config.yaml CACHE_DIR=~/.cache/mcp-kb mcp-kb
```

The package installs one command under two names, `mcp-kb` and `kubed-mcp-kb`. Outside the image it
serves stdio unless you say otherwise.

### uvx

```bash
CONFIG_FILE=./config.yaml CACHE_DIR=~/.cache/mcp-kb uvx kubed-mcp-kb
```

Nothing is installed first. `uvx kubed-mcp-kb@<version>` pins a release.

### Docker

```bash
docker run -i --rm \
  --mount type=volume,source=mcp-kb-cache,target=/var/cache/mcp-kb \
  --mount "type=bind,source=$PWD/config.yaml,target=/etc/mcp-kb/config.yaml,readonly" \
  kubed/mcp-kb --transport stdio
```

The image is set up to serve HTTP, so `--transport stdio` switches it and `-i` keeps stdin open for
the client. It sets its own `CONFIG_FILE` and `CACHE_DIR`. Leave the config mount off and it serves
its built-in example. The named volume keeps what it fetched between runs.

### A client entry

For Claude Code's `.mcp.json` with uvx, change the two paths to your own. After a pip install,
`command` is `mcp-kb` and there are no `args`:

```json
{
  "mcpServers": {
    "mcp-kb": {
      "command": "uvx",
      "args": ["kubed-mcp-kb"],
      "env": {
        "CONFIG_FILE": "/path/to/config.yaml",
        "CACHE_DIR": "/path/to/cache"
      }
    }
  }
}
```

---

See also: [Quick start](Quick-Start) for the HTTP service, [Deployment](Deployment) for Docker and
Kubernetes, [Scoping](Scoping) for narrowing a client, [Operations](Operations) for checking on it.

[Claude Code]: https://code.claude.com/docs/en/overview
[Copilot]: https://github.com/features/copilot
[Docker Hub]: https://hub.docker.com/
[Kubernetes]: https://kubernetes.io/
[MCP]: https://modelcontextprotocol.io/
[MCP Registry]: https://registry.modelcontextprotocol.io/
[n8n]: https://n8n.io/
[PyPI]: https://pypi.org/
[uvx]: https://docs.astral.sh/uv/guides/tools/
[VS Code]: https://code.visualstudio.com/
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
