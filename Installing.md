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

These query parameters change what a client is shown. All are optional, and each
has a header form that **wins over it**, so a setting pinned inside a credential
cannot be overridden by whoever pastes the URL.

| Parameter | Header | Does |
|---|---|---|
| `?resources=off` | `Kb-Resources` (or `X-MCP-Resources`) | Declares that you cannot read MCP resources, so `list_resources` and `read_resource` appear |
| `?library=<name>` | `Kb-Library` | Restricts this client to one library, by name |
| `?category=<name>` | `Kb-Category` | Restricts it to the libraries listing that category and the plugins declaring it; repeat to mean any of them |
| `?tag=a,b` | `Kb-Tag` | Restricts it to what carries **all** of those tags; repeat the parameter to mean any of the groups |
| `?listed=<what>` | `Kb-Listed` (or `X-MCP-Listed`) | What `resources/list` holds: `skills` (the default), `prompts`, `agents`, `rules` or `none` |
| `?via=<mode>` | `Kb-Via` (or `X-MCP-Via`) | Where your client gets its skills: what the instructions point at and what the listings hold. `mcp` (the default), `extension` or `local` |
| `?max=<n>` | `Kb-Max` (or `X-MCP-Max`) | Lists at most n skills (100 by default); `all` lists every one |
| `?show=<tools>` | `Kb-Show` (or `X-MCP-Show`) | Lists the tools it names, `read_resource` say, whatever `resources` says |

`off` (or `false`, `0`, `no`, `none`) on `resources` makes the two tools appear;
`on`, `true`, `1` or `yes` hides them. Any other value is ignored, and with none
the client's known default answers (VS Code: off). `listed` takes `skills`, `prompts`, `agents`, `rules` or `none`. `via` takes `mcp`, `extension` or `local`; any other value means `mcp`. `max` takes a whole number of 1 or more, or `all`; any other value is ignored, and a skill left out still reads, gets and is in its `_index.md` (the index of the library or folder it sits in). `skills/list` lists skills only under `extension`, and there the resource listing holds none unless you send `listed` the same way you send `via` (`Kb-Listed` beside `Kb-Via`, say). Under `local` the listings hold none of the plugins' skills, prompts or agents, though `rules/list` still lists the rules in scope. Every skill, prompt and agent still reads by its address or name.

The older names (`X-Skill-Library`, `X-Skill-Categories`, `X-Skill-Tags`,
`?categories=`, `?tags=`) still work; the `Kb-`
header wins, then the old header, then the new parameter, then the old one.

One comma rule for the scope: a comma inside one value means **all of**, a
repeated parameter means **any of**. A comma in a category is refused, because a
plugin has exactly one.

Off HTTP there is neither a URL nor a header, which is what stdio is: nothing is
narrowed and every feature is assumed present.

Two of these deserve a word. `?listed=` chooses the listing's rows: each skill's
`SKILL.md` by default, the prompt files or the agent files instead, or none; a
library's `_files.md` is listed under every choice. And the scope parameters are a ceiling, not a filter the
model chooses; [Scoping](Scoping) is about what that means. A scope that names
nothing this server has fails every request, saying what there is instead — so a
typo in a URL shows up as a client that cannot connect.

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

## No MCP at all

```bash
curl -s http://localhost:8000/health | jq
```

`/health` needs no credentials and is the fastest way to tell whether the server
is up, which libraries, plugins and fetches loaded, and how many skills and
prompts are being served.
`GET /openapi.yaml` on the same origin is the machine-readable contract for `/reindex`, which answers with this same report.
See [Endpoints](Endpoints) for every field, and [Operations](Operations) for what
to do about the answers.

---

[Home](Home) · [Deployment](Deployment) · [Scoping](Scoping) · [Tools](Tools)
