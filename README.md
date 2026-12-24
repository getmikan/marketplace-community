# mikan community addons

> [!CAUTION]
> **These addons are not mikan's.** They are written and published by third-party authors.
> The mikan project **does not review their code, does not build their images, does not
> support them and is not responsible for anything they do**: leaked bot tokens, stolen
> subscriber data, lost money, a broken panel. An addon here may be a copy of someone
> else's work, may change hands, and may turn malicious with its next release.
>
> Being listed here means only that the author's repository has the `mikan-addon` topic and
> its release passed format checks. **Merging a listing is not a review of the code.**
> Install a community addon only if you trust its author as much as you trust yourself with
> root on your server. Official addons are only the ones in
> [getmikan/marketplace](https://github.com/getmikan/marketplace).

The panel reads this registry's signed `index.json` (Addons → Community) and shows every
addon from it with a warning; each install and **each update** asks the admin to confirm
the risk again. Nothing here is fetched from the authors' hosts by the panels: a mikan
workflow reads the authors' releases and keeps a snapshot of each addon (version, image
digest, permissions) in `addons/`.

There are two registries here, in one release: that of protocol 2, which panels read today, and
that of [protocol v3](#protocol-v3), for the panels that will come with it. An addon can be in
both.

## How an addon gets here

This is about protocol 2.

1. Publish your addon as a protocol 2 addon
   ([PROTOCOL-v2.md](https://github.com/getmikan/marketplace/blob/main/PROTOCOL-v2.md)) with
   its image on a public registry, pinned by digest.
2. Attach `mikan-addon.json` to a GitHub release of your repository: one entry, or
   `{"title", "key", "adapters": [...]}` for several. Sign it (`mikan-addon.json.sig`,
   base64 Ed25519 over the file's bytes) and name your public key in `key`: a signed addon
   cannot be taken over by whoever gets your repository later.
3. Add the topic **`mikan-addon`** to the repository.

Three times a day, at about 03:00, 11:00 and 19:00 UTC, the indexer searches for the topic
(GitHub can delay or skip a scheduled run, so it may take longer). A new repository gets a
pull request here; once a maintainer merges it, the addon shows in every panel. While the
pull request is open it follows your new releases. After the merge, new releases go in by
themselves, except when they need a person again:

| Change in your release | What happens |
|---|---|
| a new build (digest), same key, same permissions or narrower | goes in at the next run |
| another signing key, signed now when it was not, or no longer signed | pull request |
| the repository renamed or moved to another owner | pull request |
| a new permission `users:all` or `users:grant` | pull request |
| a new addon id | pull request |
| an addon no longer in the release | removed at the next run |
| the repository archived, made private, deleted, or given the topic `noindex` | all its addons removed at the next run |

An id belongs to the first repository merged with it, or asked for in an open pull request;
the ids of the official catalog and `telegram` are never a community addon's. Payment
adapters are not accepted here: money goes only through the official ones.

**Not listed?** Open the latest run of the
[`sync` workflow](https://github.com/getmikan/marketplace-community/actions/workflows/sync.yml):
its summary has a row for every repository with the topic and says why one was skipped (no
release with `mikan-addon.json`, an entry that fails the checks, an id taken, `noindex`, a
template, revoked, turned down).

A maintainer who turns a repository down closes its pull request with the label `rejected`:
no pull request is opened for it again until the label comes off or the pull request is
reopened. A pull request closed without the label is opened again by the next run.

## Revoked addons

`revoked.json` lists the addons mikan took out by hand (stolen code, malware, a broken
promise), by `id` or by `repo`, with a `reason` and a date. A panel that has one installed
shows the admin a red warning with the reason and refuses to install or update it.

Report an addon: [open an issue here](https://github.com/getmikan/marketplace-community/issues/new/choose)
with the repository and what is wrong.

## Protocol v3

An addon of protocol v3 is known by its `ref`, `<namespace>/<name>`. The namespace is the owner
of the repository on GitHub in lower case. Every manifest is signed by its author, and the
registry publishes its bytes as they are.

### Publishing

1. Give the repository the topic **`mikan-addon`**, as for protocol 2.
2. Attach `mikan.addon.json` and its signature, `mikan.addon.json.sig`, to the latest release.
   `mikan-addon publish` makes that release and says what of it will wait for a maintainer.

The same runs read it. Whatever is new to the registry goes through a pull request here, and
after that new versions go in by themselves, except for these:

| In the release | What happens |
|---|---|
| a new version of a known addon that asks for nothing new | goes in at the next run |
| a new key, with a [rotation](#the-key-and-its-rotation) the old key signed | goes in at the next run |
| a new namespace or a new addon | pull request |
| a new key without a rotation | pull request |
| a permission that needs a look, new hosts in `egress` or in the links of the bot | pull request |
| the repository renamed or moved, or another one named as the source | pull request |
| the same version with other bytes, or one not newer than the last | refused |
| a payment provider, or a permission no community addon may have | refused |
| a namespace of another account of GitHub | refused |

The summary of the [`sync` run](https://github.com/getmikan/marketplace-community/actions/workflows/sync.yml)
says what became of every repository. The registry keeps the last five versions of an addon.

### The key and its rotation

The first key a namespace is merged with is pinned to it, together with the number of the
account on GitHub, in `v3/publishers/<namespace>.json`. Whoever gets the name of the account or
the repository later has neither.

To change the key, sign the change with the old one: `mikan-addon rotate` writes
`mikan.publisher.rotate.json` with its `.sig`, and both go into the release next to the first
manifest the new key signs. Panels then take the new key without asking the admin. Without a
rotation the new key is a new publisher: a maintainer looks at it here, and every admin has to
agree to it again. A rotation from a revoked key does not count.

### Revoking

A maintainer revokes in `v3/revoked.json`, by a pull request:

| Field | What it takes back |
|---|---|
| `versions` | one version: `{"ref", "version", "reason", "at"}` |
| `min_safe` | every version below the one named: `{"<ref>": "<version>"}` |
| `refs` | a whole addon: `{"ref", "reason", "at"}` |
| `keys` | everything a key signed: `{"fp", "reason", "at"}`, with its fingerprint |

`at` is a time like `2027-01-10T00:00:00Z`, and admins read `reason`. A panel suspends what is
revoked by itself: the addon stops, and the admin is told why.

> [!WARNING]
> **An addon that is gone from the registry stops on every server that runs it**, with a reason
> or without. So the indexer never takes one out, not even when its repository is archived or
> deleted, and a release is refused when a published addon is missing and `refs` does not name it.

An author asks for it with the
[form](https://github.com/getmikan/marketplace-community/issues/new?template=revoke.yml).

### What is published

`index.v3.json` is the root: the list of addons with the sha256 of each one's document, signed
with the registry's key in `index.v3.json.sig`. The files it leads to lie next to it. The root
holds for seven days and is signed anew on every run, so a run that is red for days needs a
look: once the root has ended, panels install and update nothing from here.

## Layout

```
addons/<owner>/<id>.json   a snapshot, written by the indexer; edit only through a pull request
revoked.json               the revoked addons, edited by hand
v2-frozen                  if it is there, the registry of protocol 2 takes nothing new in

v3/publishers/<ns>.json        whose a namespace is, with his key and its rotations
v3/addons/<ns>/<name>.json     an addon: its repository and its last versions
v3/manifests/<sha256>.json     a manifest as its author signed it, with .sig next to it
v3/revoked.json                what is revoked, edited by hand
```

Everything under `v3/` but `revoked.json` is written by the indexer, and nothing else may lie
there. The bytes of the manifests are signed: do not reformat them.

The indexers are `cmd/community` (protocol 2) and `addons/cmd/registry` (v3) in
[getmikan/marketplace](https://github.com/getmikan/marketplace).
Check the published index by hand:

```sh
curl -fsSLO https://github.com/getmikan/marketplace-community/releases/latest/download/index.json
curl -fsSLO https://github.com/getmikan/marketplace-community/releases/latest/download/index.json.sig2
go run github.com/getmikan/marketplace/cmd/community@latest verify index.json
```

And the registry of v3, in a checkout of getmikan/marketplace:

```sh
gh release download --repo getmikan/marketplace-community --dir published
go -C addons run ./cmd/registry verify "$PWD/published"
```

## License and attribution

The original documentation, automation, and other original content in this repository are
licensed under the [GNU Affero General Public License v3.0 only](LICENSE)
(`AGPL-3.0-only`), to the extent the respective contributors hold the necessary rights.

Copyright (c) 2026 Miroshka and contributors.

Original repository: https://github.com/getmikan/marketplace-community

Redistributors of covered material must comply with the AGPLv3, including preserving
applicable copyright and license notices, identifying modifications, and making
corresponding source available when required. The license does **not** prohibit forks.

The registry references third-party addons, images, repositories and descriptions.
Their respective authors retain their rights. This repository's license does not
relicense any linked third-party software or content that its contributors do not own.
