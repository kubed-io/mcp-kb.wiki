# How it works

What [mcp-kb][repo] does with a config, from the sources it names to what a client reads. Read this once
before the task pages; each section links the page with the detail.

## From a config to a catalogue

A config has four lists. A source is a backend named once: a git host, a [WebDAV][] folder, or a
local path. A marketplace is a catalogue of plugins somebody publishes, at a path under a source. A
plugin is a folder of skills and prompts at a path under a source. A library is a name clients
see, and it holds a marketplace's plugins, a list of plugins, or a query over their categories and
tags.

```mermaid
flowchart LR
  git[git repository] --> cache
  dav[WebDAV folder] --> cache
  dir[local folder] --> served
  cache[(cache volume)] --> served[plugins and libraries]
  served --> res[MCP resources and prompts]
  served --> tools[two resource tools]
  served --> http["/health and /reindex"]
  res --> agent[an agent that reads resources]
  tools --> other[an agent that only calls tools]
  http --> you[you, with curl]
```

Everything becomes a directory on this machine before anything reads it. A `file://` path is
served where it is, a git repository is cloned bare and exported at a commit, and a WebDAV folder
is copied in. From then on the addresses, the scoping and the checks on paths see only a
directory, whichever backend it came from. [Sources](Sources) and [Plugins](Plugins) cover their
lists, and [Libraries](Libraries) covers marketplaces and libraries.

The image bakes in no skills. It fetches what the config names when it starts, keeps the result in
the cache volume, and serves from there. A credential is written in the config as the name of an
environment variable, and the server reads it when it connects.

## One address space

Every file the server serves has a `skill://` address, and reading one is the only operation.
`skill://<library>/_index.md` lists a library's folders and skills, each skill's instructions are
its `SKILL.md`, and its `_manifest` names the other files it ships. A library, a folder or a
skill's own directory serves nothing: reading one fails with a hint naming the file to read.

The listing names each skill's `SKILL.md`, and the indexes read without being listed. An agent
starts at an index and reads down, so it loads only the skills it needs. Clients that speak the
[MCP Skills extension][skills-extension] get the same skills from `skills/list` and `skills/get`. [Skills](Skills)
has the grammar.

## Resources first, tools as a mirror

[MCP][] has a primitive for material an agent reads: the resource. mcp-kb serves skills, prompt files
and agent files as resources, and a client that reads resources sees no tools at all.

Some clients only call tools, and to them a resource-only server looks empty. They say so on the
URL with `?resources=off` and get two tools, `list_resources` and `read_resource`, which take and
return what `resources/list` and `resources/read` do. [VS Code][] gets the two tools without asking:
kb takes a client that names itself Visual Studio Code to have resources off. [Tools](Tools) lists
the pair.

## A scope is a ceiling

A client can be given part of the catalogue: one library, some categories, some tags. The scope
comes from the URL or a header, never from a tool argument, so the model has no way to ask for
more. Outside the scope, a skill isn't listed and reads as not found. A header beats the URL, so a
scope pinned in a credential holds whatever URL the caller pastes. [Scoping](Scoping) explains
the rules.

## When what is served changes

The server serves one snapshot at a time and swaps in a new one whole. A source with `refresh:`
is checked on that interval, and `POST /reindex` rebuilds every fetch at once. A WebDAV source
with `cache: live` goes further: a read starts a background check of the folder's ETags, and the
next read gets any file that changed. [Operations](Operations) covers checking and forcing a
rebuild.

---

See also: [Home](Home) · [Quick start](Quick-Start) · [The config file](Config-File) · [Scoping](Scoping)

[MCP]: https://modelcontextprotocol.io/
[repo]: https://github.com/kubed-io/mcp-kb
[skills-extension]: https://modelcontextprotocol.io/extensions/skills/overview
[VS Code]: https://code.visualstudio.com/
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
