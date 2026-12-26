# Prompts

Serve a command or prompt file once and get a standard [MCP][] prompt out. A skill is read by the
model when it decides to. A prompt is picked by a person, who fills in a few arguments before the
model sees anything, and [Claude Code][] lists prompts as slash commands. Prompts come from the same
plugins, libraries and scopes as skills.

Point the server at a Claude Code command, a [VS Code][] [Copilot][] prompt file or one of its own
prompt files and the same MCP prompt comes out: a name, a description and string arguments. No
schema is invented along the way.

## Three dialects

### This server's own

```markdown
---
description: Debug a workload's recent logs in Loki.
arguments:
- name: app
  description: The workload to look at.
  required: true
- name: since
  default: 1h
---
Investigate the logs of **{{ app }}** over the last {{ since }}.
```

This is the richest dialect, and the only one that can mark an argument required or give it a
default:

| Key | Means |
|---|---|
| `name` | the placeholder this fills |
| `description` | shown to whoever fills it in |
| `required` | `true` makes it mandatory; a required argument can't also have a default |
| `default` | used when the field is left blank |

Placeholders are `{{ name }}`, not `{name}`, because prompt bodies are full of LogQL, PromQL and
JSON, all of which use single braces. An undeclared placeholder is an error in this dialect and in no
other. This is the one format where the author could declare it, so `{{ nmae }}` is a typo, and
rendered blank it would give a prompt that reads fine and asks the model for the wrong thing.

### Claude Code commands

```markdown
---
description: Open an incident for a workload.
argument-hint: "[app] [severity]"
arguments: [app, severity]
---
Open an incident for $app at severity $severity. Everything else: $ARGUMENTS
```

Marketplaces ship this dialect, so it has to be exactly right. `arguments` is a list of names (or one
whitespace-separated string) and says nothing more about them. Every argument is optional and has no
description: those clients tolerate an unfilled placeholder, and a description invented from a name
would publish a sentence the author never wrote.

Quote the hint. Frontmatter is YAML, and a bare `[app] [severity]` is two flow sequences in a row,
which no YAML parser accepts. A file written that way is skipped with the parser's complaint as the
reason, so quote any hint that isn't a single word or a proper YAML list.

The body substitutes `$name`, `$ARGUMENTS`, `$ARGUMENTS[N]` and `$N`. `$0` is the first declared name,
or the first word of the free text when nothing is declared. `$5.00` is a price, not a placeholder,
and an undeclared `$dir` is prose and is served as written.

### Copilot `.prompt.md`

```markdown
---
description: Review a pull request against our conventions.
---
Review ${input:pr:Which PR?} and check it against ${input:standard}.
```

Copilot declares nothing in frontmatter. The arguments are the body's inputs, in order of first
appearance, and the placeholder text VS Code would show in its input box is the only description an
author writes, so it becomes the argument's description. Both spellings of one input take its value.

## Which dialect a file is

The server checks the strongest signal first, because a check on the body alone would misread prose:

1. What the config says. `dialect: mcp-kb | claude | copilot` on a plugin, `auto` by default. An
   explicit answer always wins.
2. How the file was found and what it is called. A file under `commands/` or `.claude/commands/` is
   Claude's, and so is one a manifest or a marketplace entry declared under `commands`, wherever in
   the tree it sits (penpot declares its under `prompts/`). A `*.prompt.md` is Copilot's either way.
   Your own `prompts:` glob says which files to serve and nothing about their dialect: `dialect:` is
   for that.
3. Which frontmatter keys it carries. `applyTo` or `globs` means the file is instructions, not a
   prompt, and it is skipped, because publishing one as a command would offer the model a rule to
   run. `agent` or `tools` is Copilot's. `argument-hint`, or `arguments` written as a list of names,
   is Claude's. `arguments` written as objects is this server's.
4. Which placeholders the body uses, as the last resort: `{{ name }}`, `${input:…}`,
   `$ARGUMENTS` or `$N`.

A file none of that decides is served in this server's own dialect, which adds nothing to a
description and a body. A file that can't be parsed at all is skipped with its reason under its
plugin's `skipped` in [`/health`](Operations), so one bad frontmatter block doesn't take a
catalogue's skills down with it.

## What is dropped

Every dialect carries keys that mean nothing over MCP: `model`, `tools`, `agent`, `allowed-tools`,
`disallowed-tools`, `disable-model-invocation`, `user-invocable`, `when_to_use`. The server drops them
and names each once per file at `DEBUG`, so an author who set one can find out it was ignored.

## The free-text `arguments` argument

Claude and Copilot have one thing this server's own dialect lacks: the text a person types after the
command. It is published as an optional argument named `arguments`, described by `argument-hint` when
the file has one.

- A Claude command that declares no names gets it, and so does one whose body writes `$ARGUMENTS` or
  `$N`. A file that declares the name `arguments` itself keeps its own.
- A Copilot file gets it only when it declares an `argument-hint` and its body has no `${input:…}` of
  its own, since its inputs are already its arguments.
- A body that places nothing gets the free text appended instead of dropped: as `ARGUMENTS: …` for
  Claude, which is what Claude Code does, and unlabelled for Copilot, which has no `$ARGUMENTS` to
  name it after.

Only this server's own `required: true` makes an argument required. Every other dialect's arguments
are optional, because those clients tolerate an unfilled placeholder. Most pickers send a blank field
as an empty string, and that counts as not given: a default applies, and a required argument is
missing.

## A missing required argument

`prompts/get` without a required argument is invalid params (`-32602`) and names the argument.

On an MCP 2026-07-28 connection whose client declares elicitation, the server asks instead. It returns
an input-required result for that argument and renders on the round that answers it. Nothing else
changes, and every older connection keeps the error.

## Placeholders this server resolves

Two of Claude's placeholders name this server's material, so the server resolves them in every
dialect. It does so when the plugin layer's build is made, against the request's scope, rather than
when a prompt is fetched:

| In a body | Becomes |
|---|---|
| `${CLAUDE_PLUGIN_ROOT}` | `skill://<library>`, the plugin's address base |
| `${CLAUDE_PLUGIN_ROOT}/<skill dir>/…` | `skill://<library>/<folder>/<name>/…`, for a skill of the prompt's own plugin |
| `${CLAUDE_SKILL_DIR}` | `skill://<library>/<folder>/<name>`, in a Markdown file of a skill |

A prompt that cites `${CLAUDE_PLUGIN_ROOT}/shared/tokens.md` renders as an address its reader can
read, and one that cites `${CLAUDE_PLUGIN_ROOT}/skills/drawio/SKILL.md` renders as
`skill://drawio/drawio/SKILL.md`. `${CLAUDE_SKILL_DIR}` has no answer in a prompt, because a command
isn't a skill and has no directory of its own, so there it stays as written like everything below.

A line that is only `@${CLAUDE_PLUGIN_ROOT}/shared/tone.md` is served as that file's text, by the rules
[Skills](Skills#claude_plugin_root-and-claude_skill_dir-in-a-body) gives.

A plugin-qualified skill name isn't a placeholder, but it is resolved too: `drawio:drawio` in a prompt
body becomes `skill://drawio/drawio/SKILL.md`, and `drawio:drawio/references/xml.md` becomes that file's address. Both are written into the body as it stands in the
file, before arguments are filled in, so the server never rewrites an argument's value:
`${CLAUDE_PLUGIN_ROOT}` typed as an argument comes back as typed. A gateway prefix, written over the
whole rendered text, is the one change that reaches it.

A prompt's description is served as its file wrote it. A gateway prefix such as `kb+` is written into
the addresses in the rendered messages, and not into the description
([Agentgateway](Agentgateway)).

## Placeholders no server can fill

These name things only the client has, and the server serves them exactly as written:

`${selection}` · `${file}` · `${workspaceFolder}` · `#file:` · `#tool:` · other `@path` references ·
`${CLAUDE_PROJECT_DIR}` · `${CLAUDE_SESSION_ID}` · `${input:…}` beyond a declared argument

No arguments, metadata or machinery are published for them. A model reading `${selection}` knows what
it means, which is why they are safe to leave alone. It is also what Claude Code does with a skill it
didn't fetch locally: the placeholders, those `@` references and the `!` lines all reach the model as
literal text.

Nothing fetched is ever executed. A `!` shell line and a `!{…}` block are text, always. A prompt
server that ran shell out of a repository it fetched would be a supply-chain hole.

## Where prompts come from

A plugin's `prompts:` globs, its manifest's `commands`, or the conventions: `prompts/**/*.md`,
`.github/prompts/*.prompt.md` and `commands/**/*.md` ([Plugins](Plugins#what-a-plugin-serves)).

Prompts usually live with your installation, not with an upstream skills repository. That is why a
marketplace entry that declares its own commands is worth trusting, and why a plugin of your own
usually says `prompts: []`: a repository of skills also holds `prompts/` for its own development, and
those aren't yours to serve.

### A `commands` object map

A `plugin.json` that writes `commands` as an object map, naming each command and possibly carrying its
body inline, is not served: no prompt comes from it. It still replaces the conventions, as any
declared `commands` does, so the plugin's prompts are none, and its notes in
[`/health`](Operations) say `commands object map is not served`. Ship the commands as files and list
them.

## Naming

The exposed name is `<library>_<name>`, and where the prompt was found decides the name:

| Found | Name | In the `lib` library |
|---|---|---|
| under `commands/` or `.claude/commands/`, or a directory a `commands` declaration names | its folders below that directory, then its file stem | `commands/db/migrate.md` is `lib_db_migrate` |
| anywhere else | its file stem | `prompts/sub/debug.md` is `lib_debug` |

So `commands/a/x.md` and `commands/b/x.md` are two prompts, `lib_a_x` and `lib_b_x`. Under `prompts/` a
folder is only for tidiness, so two files with one stem there are one name: the first by path serves,
and the second is skipped with its reason under its plugin's `skipped`.

`prompts/debug.md` in a plugin the `grafana` library serves is `grafana_debug`. `investigate.prompt.md`
is `investigate`: the `.prompt` marks the file and isn't part of the name.

Prompt names are one flat namespace per MCP server, and every client namespaces by the server instead
of by anything inside it. Claude Code shows `/mcp__kb__grafana_debug` and VS Code shows
`/kb.grafana_debug`. So the name leaves out the plugin, since the client already says which server a
prompt came from, and keeps the library, because two libraries that ship a `debug.md` would collide
and one of them would be missing.

## Scope

A prompt belongs to a library and carries its plugin's category and tags. `?library=grafana` selects
every prompt of that library, whichever plugin it came from. `?category=` matches the plugin's own
category or one its library lists, and `?tag=` matches the plugins that declare it
([Scoping](Scoping)).

A prompt outside a client's scope is more than unlisted: `prompts/get` doesn't know it either.

## In a client

[Claude Code][] lists prompts as slash commands, which then ask for the arguments. Nothing else is
needed. A client that uses MCP prompts natively wants the bare MCP URL.

[n8n][] and any other client without prompts reads a prompt's file instead. Add `?resources=off` and
`?listed=prompts` to the URL. Then `list_resources` lists each prompt file at its `prompt://` address,
and `read_resource` returns the file with its arguments unfilled. Add `?arguments=` and a
percent-encoded JSON object and it returns the prompt filled in, as `prompts/get` renders it:
`prompt://grafana/grafana-prompts/debug-logs.md?arguments={"app":"loki"}`. A missing required argument
is an error that names it. [Tools](Tools) has both signatures. The tools go through the same
`resources/list` and `resources/read` the server implements, so a scope applies to them as it applies
to the prompts.

## A live prompt

A prompt file from a `cache: live` source is revalidated in the background along with its plugin's
skill and agent files, started by each request whose scope admits the plugin. When one has moved, the
plugin is re-read. The prompt as edited is served from the first request after the revalidation that
finds it, with its arguments, defaults and dialect following the edit, and no refresh is needed.

Every prompt file the plugin's globs, manifest or convention selected at the last refresh is watched,
served or not. One that was skipped as broken serves from the first request after the revalidation
that notices its fix. A prompt file added to a live plugin appears at the next refresh.

An edit that leaves the file no longer a prompt is refused. That covers a file that is unreadable,
has no frontmatter, has YAML that doesn't parse, uses a placeholder that isn't a declared argument,
or has a required argument with a default. The plugin keeps its last good build, skills and agents
included, and the log carries one warning. The server tries again when a file of the plugin changes.

---

See also: [Plugins](Plugins) for where prompt files are found, [Scoping](Scoping) for who sees which
prompt, [Tools](Tools) for reading prompts as resources, [Skills](Skills) for the other primitive.

[Claude Code]: https://code.claude.com/docs/en/overview
[Copilot]: https://github.com/features/copilot
[MCP]: https://modelcontextprotocol.io/
[n8n]: https://n8n.io/
[VS Code]: https://code.visualstudio.com/
