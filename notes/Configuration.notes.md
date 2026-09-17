## `include.instructions` and `include.agents` are accepted and inert

Both are real fields with conventions of their own — `AGENTS.md`, `CLAUDE.md`
and `.github/copilot-instructions.md` for one, `agents/*.md` and
`.github/agents/*.agent.md` for the other — and setting either is accepted
without complaint. Nothing is harvested from them. A harvest asks for `skills`,
`prompts` and `files`, and for no other kind, so `instructions: ["docs/*.md"]`
is a line that validates, loads, and serves nothing.

It is the one key on this page that is neither an error nor a value, which is
worth knowing before spending an afternoon on why a file never appeared. If you
were reaching for it to put a repository's `AGENTS.md` in front of a model, name
it under `files` instead: library-level files are served at
`skill://<library>/<path>`, which is an address a client can actually read.
