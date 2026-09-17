# Prompts

A skill is read by the model when it decides to. A **prompt** is picked by a
person, who fills in a few arguments before the model sees anything. Different
primitive, different audience — Claude Code lists them as slash commands — and
the same sources, libraries and scopes as everything else.

## The file

A prompt is a markdown file with YAML frontmatter:

```markdown
---
description: Debug a workload's recent logs in Loki with the Grafana MCP server.
arguments:
- name: app
  description: The workload to look at.
  required: true
- name: since
  default: 1h
---
Investigate the logs of **{{ app }}** over the last {{ since }}.
```

`description` is the one line the prompt picker shows. `arguments` declares what
somebody fills in, and each entry takes:

| Key | Means |
|---|---|
| `name` | **required** — the placeholder this fills |
| `description` | shown to whoever fills it in |
| `required` | `true` makes it mandatory; a required argument cannot also have a default |
| `default` | used when the field is left blank |

## Placeholders

`{{ name }}`, not `{name}`. Prompt bodies here are full of LogQL, PromQL and
JSON, all of which use single braces, so a single-brace template would fight
every useful body:

```markdown
{app="{{ service }}"} |= "error"
```

**An undeclared placeholder is an error**, not an empty substitution. Rendered
blank it produces a prompt that reads perfectly well and asks the model for the
wrong thing, which is far worse than a file that refuses to load.

A field left blank arrives as an empty string from most pickers, so it counts as
not given: a default applies, and a required argument fails with a message
naming it.

## Where they come from

Wherever a source's `include.prompts` globs point — by convention
`prompts/**/*.md`, `.github/prompts/*.prompt.md` and `commands/*.md`. See
[Sources](Sources).

Prompts usually live with the *installation* rather than with an upstream skill
repository, which is why every source in the shipped example sets
`prompts: []`: a repository of skills also holds `prompts/` for its own
development, and those are not yours to serve.

A broken prompt file is logged and skipped. One bad frontmatter block must not
take a catalogue's skills down with it.

## Naming

The exposed name is **`<library>_<file stem>`**: `prompts/debug.md` in a source
joined to the `grafana` library is `grafana_debug`.

Prompt names are one flat namespace per MCP server, so the qualification is not
decoration — two libraries shipping a `debug.md` would otherwise collide, and
one of them would simply not be there.

## In a client

**Claude Code** lists prompts as slash commands: `/grafana_debug`, which then
asks for `app` and offers `1h` for `since`. Nothing else is needed — a client
that uses MCP prompts natively wants the bare MCP URL.

**n8n and anything else without prompts** gets the tool mirror instead:
`list_prompts` returns each prompt's name, description and arguments, and
`get_prompt` returns the rendered, role-tagged messages. Add `?prompts=off` to
the URL to reveal them; [Tools](Tools) has both signatures.

The mirror is FastMCP's own, and it routes through the same `prompts/list` and
`prompts/get` this server implements — so a scope applies to the tools exactly
as it applies to the prompts.

## Scope

A prompt belongs to a **library**, not to a folder. A bare `?library=grafana`
selects every prompt of the library, whichever source it came from. A
`?library=grafana/grafana-lgtm` scope narrows further: a prompt is included
only when it comes from a source that also contributes a skill under that
folder, so a prompts-only source sharing the library but not that folder is
left out. Tags work as they do everywhere else. See [Scoping](Scoping).

A prompt outside a client's scope is not merely unlisted: `prompts/get` does not
know it either.

## A live prompt

A prompt from a `cache: live` source has its **body** re-read from disk each time
it is rendered, so an edit in Nextcloud lands on the next use. Its **arguments**
do not: those are what the harvest recorded, so declaring a new one still needs a
refresh. A file that has become unreadable falls back to the body last
harvested — the same rule the rest of live mode follows.

---

[Home](Home) · [Sources](Sources) · [Scoping](Scoping) · [Tools](Tools)
