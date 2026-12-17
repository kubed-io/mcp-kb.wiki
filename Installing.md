# Installing

PyPI

```sh
pip install kubed-mcp-kb
mcp-kb
```

uvx

```sh
uvx kubed-mcp-kb
```

Docker Hub

```sh
docker run -i --rm kubed/mcp-kb --transport stdio
```

MCP Registry · [io.kubed/mcp-kb](https://registry.modelcontextprotocol.io/v0.1/servers/io.kubed%2Fmcp-kb/versions/latest)

pip and uvx need `CONFIG_FILE` and `CACHE_DIR`; the image serves its bundled example.
[Over stdio](#on-your-machine-over-stdio) has the detail.

Connecting a client. For running the server itself, see [Deployment](Deployment).

You need one thing: the server's MCP URL. There is no token — this server has no
auth at all, because every skill it serves is public markdown and the config file
that says which is not reachable through it.

```
http://localhost:8000/mcp
```

That is the [Quick start](Quick-Start)'s address, and the one used on this page;
use wherever yours runs — in Kubernetes, the Service's name.

To run it on your own machine instead, as a stdio server your client starts, see
[On your machine, over stdio](#on-your-machine-over-stdio).

## The URL, and what you can put on it

The bare URL serves everything to a client that reads MCP resources. Query parameters change what
a client is shown: `?resources=off` for a client that only calls tools, `?library=`, `?category=`
and `?tag=` to give it part of the catalogue. Each has a `Kb-` header that wins over it, so a
setting pinned in a credential can't be overridden by whoever pastes the URL.
[Parameters and headers](Parameters-and-Headers) lists every one, and [Scoping](Scoping) explains
the scope.

## Claude Code

`.mcp.json` in the project, or `claude mcp add`:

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

Claude Code reads MCP resources and uses MCP prompts, so it wants the bare URL:
each skill's `SKILL.md` arrives as a resource, the [prompts](Prompts) arrive as slash commands,
and the resource tools stay hidden. That is the shape this server is designed
around.

## n8n

An **MCP Client Tool** node attached to an AI Agent. Two things about n8n
specifically:

- **It has no notion of MCP resources or MCP prompts.** It calls tools and
  nothing else, so a bare URL makes this server look empty. Put `?resources=off`
  on it and `list_resources` and `read_resource` appear, once the server
  serves a plugin with a skill, an agent, a prompt file or a rule file. Add `?listed=prompts`
  to list the prompt files too, and read one at its `prompt://` address with
  `read_resource`.
- **The connection config is where a scope belongs.** Attach a **Header Auth**
  credential to the node and set `Kb-Library` (or `Kb-Category`,
  `Kb-Tag`) in it. A header beats the URL, so a credential is the one
  place a scope cannot be edited away by whoever copies the node.

```
http://localhost:8000/mcp?resources=off
```

Put a scope in the **credential, not the URL**, when that credential is shared —
and the other way round when one credential serves several agents that each need
a different slice.

## VS Code — Copilot Chat

`.vscode/mcp.json`:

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

VS Code reads resources and prompts, so the bare URL is right there too.
With no header, VS Code is also listed `list_resources` and `read_resource`: kubed-mcp takes a
client it names `vscode` (by its `clientInfo`, or by `?client=vscode` or `Kb-Client: vscode`) to
have resources off. A VS Code that names itself otherwise is not. Send `Kb-Resources: on` to list neither.

## Anything else

Any client speaking MCP Streamable HTTP works. The rule is only about which MCP
features it implements: add `?resources=off` if it cannot read resources, and
nothing if it can.

If you are not sure, ask it for a tool list. A client that has both features sees
no tools at all, VS Code apart (above); one that cannot read resources sees two, the
resource pair once the server serves a skill, an agent, a prompt file or a rule file.

## On your machine, over stdio

The server is `io.kubed/mcp-kb` in the
[MCP Registry](https://registry.modelcontextprotocol.io), and runs as a stdio server
three ways: from PyPI with pip or uvx, or from the Docker Hub image. Over stdio
nothing is narrowed: there is no URL or header to carry a scope.

Outside the image, two variables are needed:

| Variable | Why |
|---|---|
| `CONFIG_FILE` | The config naming the sources, plugins and libraries ([Config File](Config-File)). Without it the server starts and serves nothing. |
| `CACHE_DIR` | A folder you can write. A git or WebDAV source is fetched into it, and the default, `/var/cache/mcp-kb`, is the image's. |

### pip

```bash
pip install kubed-mcp-kb
CONFIG_FILE=./config.yaml CACHE_DIR=~/.cache/mcp-kb mcp-kb
```

The package installs one command under two names, `mcp-kb` and `kubed-mcp-kb`.
Outside the image it serves stdio unless told otherwise.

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

The image is set up to serve HTTP, so `--transport stdio` switches it, and `-i`
keeps stdin open for the client. It has its own `CONFIG_FILE` and `CACHE_DIR`:
leave the config mount off and it serves its built-in example, and the named
volume keeps what it fetched between runs.

### A client entry

Claude Code's `.mcp.json`, with uvx. After a pip install, `command` is `mcp-kb`
and there are no `args`:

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

To check on the server without an MCP client, see [Operations](Operations).

---

[Home](Home) · [Deployment](Deployment) · [Scoping](Scoping) · [Tools](Tools)
