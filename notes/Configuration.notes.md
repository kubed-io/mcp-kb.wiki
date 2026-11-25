## Omitting `skills`, `prompts` or `files` is not the same as emptying it

The three lists have three states, and the table can only show two of them. A
`prompts` or `files` list that is **there** is the whole answer for that kind; a
`skills` list, of folders and never globs, adds to `skills/` and to what the
manifest and the entry declare. A list that is **absent** falls through: to the
conventions and the plugin's own `plugin.json`, merged as
[Plugins](Plugins#how-they-merge) says. An **empty** list is an answer too —
serve none of that kind, and for `skills: []` no agent or prompt either: a
plugin with no skills is never added to the server's plugin layer, which serves
both.

So `prompts: []` is how a repository of skills stops offering the `prompts/`
directory it keeps for its own development, and leaving `prompts` out entirely
is how you say "whatever this plugin publishes". They read alike and mean
opposite things, which is worth knowing before spending an afternoon on why a
file appeared.

## A library selects one way, and `source` is not one of the two

`source` on a library makes it a **marketplace** library: the catalogue
published there is its shape, and `plugins:` may add beside it. A
`pluginSelector` is a query over every plugin the config knows. Asking for both
at once is refused at load, naming the library, because a marketplace library's
shape is the catalogue's and a query would have to run before the catalogue had
been read.

A library that selects nothing at all — no `source`, no `plugins`, no
`pluginSelector` — is refused for the same reason: it is a name with nothing
behind it, and a config that serves nothing should say so at boot rather than at
the first read.

## A library cannot be named `mcp-kb`

A library's `name` must be unique and match the pattern above, and it may not be
`mcp-kb`, which is the server's own name. A prompt's name is prefixed by its
library, and a prompt of a library named like the server would go without that
prefix, so the config is refused at load.
