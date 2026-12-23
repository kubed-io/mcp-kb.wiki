# Sources

Declare a source once to say where bytes come from and how to log in: a git host, a [WebDAV][]
folder such as [Nextcloud][], or a path on this machine. A source is the only place a credential is
written, however many plugins read through it. What a source serves is [Plugins](Plugins), grouped
into [Libraries](Libraries), and [Configuration](Configuration) lists every field.

```yaml
sources:
- name: github
  url: git+https://github.com
- name: nextcloud
  url: webdav+http://cloud.example.com/remote.php/dav/files
  auth:
    username:
      env: NEXTCLOUD_USER
    password:
      env: NEXTCLOUD_PASSWORD
  cache: live
  refresh: 5m
```

Replace `cloud.example.com` with your Nextcloud host, and set `NEXTCLOUD_USER` and
`NEXTCLOUD_PASSWORD` in the server's environment. The server starts either way, and it reads the
folder only when something names it.

## How an address joins a source

A plugin's `source`, and a marketplace library's, is an address whose scheme is a source's name:

```text
nextcloud://mcp-kb/ai          the ai folder of the mcp-kb account, over WebDAV
github://grafana/skills?ref=…  that repository at that commit
file:///srv/prompts/grafana    a directory on this machine
```

The source's `url` is the base and the address's path completes it. So `github://grafana/skills` is
`https://github.com/grafana/skills`, and `nextcloud://mcp-kb/ai` is that folder under
`…/remote.php/dav/files`. `file://` is built in and needs no source entry, because a local
directory has no credential and nothing to configure.

Nothing about a backend reaches what is served. A cache path, a clone directory, a WebDAV URL and a
source's name are config. A URI, a listing row, a prompt name and a served body are not.

## A fetch is one URL at one ref

Whatever the backend, what a source names becomes a directory on this machine before anything reads
it, and that tree is a fetch. Its identity is the address without its subdirectory: the path and
the `?ref=`. Two plugins in one repository at one commit are one clone, one export and one entry in
[`/health`](Operations). So declaring your own plugin beside somebody's marketplace is free: same
URL, same ref, same fetch.

## `git+…`: a repository at a ref

```yaml
- name: github
  url: git+https://github.com
```

| URL | Is |
|---|---|
| `git+https://host` | any git remote over HTTPS |
| `git+http://host` | the same, unencrypted |
| `git+file:///path` | repositories on this machine |

- A repository is cloned bare and shallow into the cache, with no working copy and nothing writable, except that `git+file://` clones whole because libgit2's local transport refuses a shallow fetch.
- The ref on the address resolves to a commit, and that commit's tree is exported to its own directory. A refresh adds a tree and never overwrites the one being served.
- A symlink in a git repository is exported as a regular file holding the link's target as its text, because an export can't recreate links. The same tree behind `file://` resolves the link instead. Neither escapes its root.
- A submodule is left out of the export: its content is another repository's, so its path is absent. A plugin or marketplace whose `//subdir` is in one fails with an error that says it belongs to a git submodule. The server knows submodules from the repository's `.gitmodules`, so one missing from that file fails with `is not a directory`.

### Pinned or floating

`?ref=` on the address is a branch, a tag or a 40-character commit sha. Left off, the address tracks
the remote's default branch.

- A pinned sha never touches the network to answer "has it moved?", because a commit can't move.
  The example config pins all four of its libraries and gives its source no `refresh:` for that
  reason.
- A branch or a tag costs one ref listing per check. That is the cheapest question git has, with no
  fetch and no objects, and only a commit that turned out to have moved downloads anything.

Pin a sha when you want an image that serves the same bytes in a year. Track a branch when you want
the tip, and give the source a `refresh:` so something goes and looks.

### A private remote

```yaml
- name: github
  url: git+https://github.com
  auth:
    username: x-access-token
    password:
      env: GITHUB_TOKEN
```

GitHub wants the literal `x-access-token` as the username and a token as the password. The username
also takes an `env` reference, for a service account whose name is issued in the same secret as its
password. Set `GITHUB_TOKEN` in the server's environment before you start it.

The server resolves the credential when it makes the call, and nowhere else. It is the only way in:
a URL carrying its own `user:token@` is refused, because git writes a remote URL into the clone's
config as it is, and `/health` quotes that URL back.

## `webdav+…`: a folder somebody edits

```yaml
- name: nextcloud
  url: webdav+http://cloud.example.com/remote.php/dav/files
  auth:
    username:
      env: NEXTCLOUD_USER
    password:
      env: NEXTCLOUD_PASSWORD
```

Change the host and set the two variables, as above. The URL plus a plugin's path is the folder. For
Nextcloud that is what you see in the web UI under `remote.php/dav/files/<user>/`. `auth` is
required. WebDAV has no useful anonymous mode, so an omitted credential is a typo, and the config
is refused at load. Use a Nextcloud app password, never the account's own.

A failure says which: `the folder /remote.php/dav/files/mcp-kb/ai does not exist`,
`HTTP 401: the credentials were refused`, or `HTTP 403: the account may not read this folder`. A
refusal while a fetch is first built stops the server (see [Deployment](Deployment)).

The folder is priced with one recursive PROPFIND, and the digest of its ETags names the copy. A
folder that hasn't changed resolves to the export already on disk and isn't downloaded again.

## `file://`: a directory here

```yaml
plugins:
- name: house-prompts
  source: file:///srv/prompts/grafana
  prompts: ["*.md"]
```

The directory is served in place and nothing is copied, so no source entry is needed. It has to
exist: a path that isn't a directory fails the fetch with "is not a directory". The path must be
absolute, `file:///path` with three slashes. `file://relative/path` fills the host slot and is
refused.

A skill's files and a prompt file are read once per generation. An edit to one shows after the next
refresh or `POST /reindex`. Only a library file is read off disk on every request.

A symlink is followed when it lands inside the root and ignored when it escapes. That is what makes
a [Kubernetes][] ConfigMap mount, which is all symlinks, servable. A skill's own folder can hold no
link: a skill holding one is [not served](Skills#what-makes-a-skill), so a mounted skill sits in a
real folder behind the link. A client sees the path the config asked for, not the `..<timestamp>/`
directory a mount resolves to.

A source over a local base path, `url: file:///srv/skills` under a name of its own, is allowed. It
gives several plugins under one directory a shared base and a `refresh:`. The name `file` itself is
refused, because that scheme is built in and nothing could address such a source.

## `cache: snapshot` or `cache: live`

`snapshot` is the default and is how every mirrored backend behaves. The tree is copied when it is
built and read from disk after that, so a request touches no network.

`cache: live` keeps that copy and revalidates it in the background, started by a read: one listing
of the folder, and a download of each file whose ETag moved. A read never waits for the server. A
file edited in Nextcloud is served with no refresh and no restart, from the first request after that
revalidation. That covers a library file, and a skill's, an agent's or a prompt's file, the skill's
`_manifest`, its `skills/get` entry, and the plugin's agents and prompts. An agent or prompt saved
mid-edit so that it no longer reads leaves its plugin serving the last good build until a later save
reads. Live mode needs a WebDAV source. On git or a local directory it would be a dial that does
nothing, so it is refused at load.

Live mode doesn't do two things:

- It can't see a new file. One that didn't exist when the tree was harvested has no URI, so nothing
  asks to read it. The same goes for a renamed or deleted one.
- It doesn't refresh a description. Listing rows come from the harvest, so an edited `description:`
  appears when the fetch is rebuilt.

Both are what `refresh:` is for, and `POST /reindex` forces one now. Live mode covers the bodies of
files that are already there.

Revalidation is only as sharp as the server's ETag. Nextcloud derives one from the content. A server
that derives it from mtime and size can miss an edit that changed neither. On such a server, use
`cache: snapshot` with a `refresh:` interval.

## `refresh`: going back to look

```yaml
refresh: 30s    # or 5m, or 1h
```

This is the interval on which the fetches under a source are examined. A source with no `refresh:`
is read once at boot and not revisited on its own, and `POST /reindex` is the manual lever.

Examining is cheap and rebuilding isn't, so they are separate. The check takes a fingerprint: the
exported commit for git, the ETag digest for WebDAV, and a file count, byte total and newest mtime
for `file://`. Only a fingerprint that moved triggers a harvest. A fetch checked every 30 seconds
that hasn't changed in a month does no work beyond the check.

A `file://` fingerprint counts the catalogue and manifest files too, `marketplace.json` and
`plugin.json` wherever the conventions put them. A marketplace mounted from a volume is re-read on
the same interval when you edit it, even though those files are never served.

The shortest `refresh:` among all sources is also the listing cache TTL the server advertises.
[Operations](Operations) explains what that means for clients.

## When a fetch goes wrong

A fetch that fails doesn't fail the server. `/health` reports it under its own key
(`components.catalogue.fetches`) in one of two states:

- `stale`: it built at some point and a later refresh failed. The last good tree is still served,
  `built` and `fingerprint` still describe it, and `error` says what went wrong. A momentarily
  unreachable git remote must not empty a catalogue that was complete a minute ago.
- `failed`: nothing was ever built. There is no tree, only the error, on the fetch and on every
  plugin that reads it.

A stale fetch clears itself the next time a rebuild succeeds. Neither state changes the HTTP status
code, which is 200 either way. [Operations](Operations) explains why a liveness probe must not read
the body.

---

See also: [The config file](Config-File) for the three lists, [Plugins](Plugins) for what a source
serves, [Operations](Operations) for health and rebuilds, [Deployment](Deployment) for credentials in
a pod.

[Kubernetes]: https://kubernetes.io/
[Nextcloud]: https://nextcloud.com/
[WebDAV]: https://datatracker.ietf.org/doc/html/rfc4918
