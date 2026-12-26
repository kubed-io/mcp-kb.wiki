# mcp-kb

Every skill, one address. mcp-kb is a self-hosted [MCP][] server for [Agent Skills][] and prompts:
name your git repositories, [Nextcloud][] folders and plugin marketplaces once, and every agent
you run reads from them, each one limited to the shelf you give it.

The [README][readme] is the tour, and this wiki is the manual. mcp-kb is built on [kubed-mcp][],
the [FastMCP][] layer it shares with [selenium-flow][] and [Hotline][].

## Where to go

| You want to | Read |
|---|---|
| **Start** | |
| Run it on your machine, with Docker or Python | [Quick start](Quick-Start) |
| See how the pieces fit before you configure anything | [How it works](How-It-Works) |
| **Do a task** | |
| Install it and connect [Claude Code][], [n8n][], [VS Code][] or another client | [Installing](Installing) |
| Run it in Docker, on [Kubernetes][] or over stdio | [Deployment](Deployment) |
| Serve it through [agentgateway][] | [Behind agentgateway](Agentgateway) |
| Write a config file | [The config file](Config-File) |
| Read from git, [WebDAV][] or a local folder | [Sources](Sources) |
| Serve a folder of skills and prompts | [Plugins](Plugins) |
| Serve a published plugin marketplace | [Libraries](Libraries#marketplaces) |
| Group plugins into what clients see | [Libraries](Libraries) |
| Give each agent part of the catalogue | [Scoping](Scoping) |
| Check on a running server, or find what is missing | [Operations](Operations) |
| **Look something up** | |
| Every config item, with its env var and flag | [Configuration](Configuration) |
| Every URL parameter and header | [Parameters and headers](Parameters-and-Headers) |
| The two resource tools | [Tools](Tools) |
| `/health`, `/reindex` and the [OpenAPI][] document | [Endpoints](Endpoints) |
| **Understand why** | |
| What a skill is and how its addresses work | [Skills](Skills) |
| How prompt files become MCP prompts | [Prompts](Prompts) |

[agentgateway]: https://agentgateway.dev/
[Agent Skills]: https://agentskills.io/
[Claude Code]: https://code.claude.com/docs/en/overview
[FastMCP]: https://gofastmcp.com/
[Hotline]: https://github.com/kubed-io/hotline
[kubed-mcp]: https://github.com/kubed-io/quick-mcp
[Kubernetes]: https://kubernetes.io/
[MCP]: https://modelcontextprotocol.io/
[n8n]: https://n8n.io/
[Nextcloud]: https://nextcloud.com/
[OpenAPI]: https://www.openapis.org/
[readme]: https://github.com/kubed-io/mcp-kb#readme
[selenium-flow]: https://github.com/kubed-io/selenium-flow
[VS Code]: https://code.visualstudio.com/
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
