---
layout: article
title: "Pirate Face Adds a Torrent Route to Hugging Face Model Downloads"
short_title: "Pirate Face model torrents"
date: 2026-12-19
type: "Article Bite"
read_time: "3 min read"
source_name: "Pirate Face CLI v0.3.6 release"
source_url: "https://github.com/pirateface/pirateface_cli/releases/tag/v0.3.6"
source_published: 2026-12-18
last_reviewed: 2026-12-19
tags:
  - Developer Tools
  - AI Infrastructure
  - Open Source
summary: "Pirate Face routes eligible Hugging Face model downloads through BitTorrent, but its automatic hook and peer-to-peer traffic change the trust and network boundaries of a familiar workflow."
additional_sources:
  - name: "Pirate Face CLI repository at v0.3.6"
    url: "https://github.com/pirateface/pirateface_cli/tree/d4980a4763055fb79f530416c53fe79fa1e5b620"
---

## A second route for model weights

Downloading a model from Hugging Face normally means fetching its files from a hosted service. [Pirate Face](https://github.com/pirateface/pirateface_cli/tree/d4980a4763055fb79f530416c53fe79fa1e5b620) adds another route: fetch those files from BitTorrent peers when a suitable swarm is available, then fall back to Hugging Face. Its [December 18, 2026 v0.3.6 release](https://github.com/pirateface/pirateface_cli/releases/tag/v0.3.6) says `pf download` now tries a per-file swarm first for eligible v2 files and warns when a repository torrent trails the listed revision. Those are release claims and code paths, not a measured speedup.

The CLI package is called `pirateface` and exposes the `pf` command. For explicit downloads, it calls Hugging Face's download functions with its torrent integration available. For automatic integration, the project asks users to install the package **inside the application's Python environment**. Its [startup `.pth` file](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/src/pirateface.pth) loads a hook that patches Hugging Face download internals. The advertised no-code-change convenience therefore does not mean the process is unchanged. `PF_DISABLE=1` turns off the hook, and the current package metadata requires Python 3.12 or 3.13.

## A fallback is not the same as an integrity guarantee

The [download code](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/src/pirateface/huggingface/hook.py) tries the swarm path and can return to the original Hugging Face download when it cannot use it. The new per-file attempt does not replace the model-level torrent: eligible files are tried per-file first, then through the model torrent. `PF_HF_FIRST=1` reverses the usual preference; the code avoids treating an authenticated Hugging Face 401 as a reason to query the swarm.

There are two distinct integrity cases. When Hugging Face supplies a file fingerprint, the hook checks the downloaded bytes against it before placing the file: a SHA-256 digest for a 64-character LFS ETag or a Git-blob SHA-1 for a 40-character ETag. In its [cached-index fallback](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/src/pirateface/huggingface/responses.py), where that fingerprint is unavailable, torrent piece checks establish consistency with the index's torrent rather than independent Hugging Face provenance. The README's shorthand about Hugging Face SHA-256 should not be read as a universal guarantee.

The README also describes downloads during a Pirate Face service outage using a cached magnet index. That still depends on a usable local index, the right files, and reachable peers. It does not mean model weights become available without a network connection.

## What changes when your downloader joins a swarm

Peer-to-peer transfer shifts some cost away from the original host, but it also changes who can observe and participate in a download. [Torrent session settings](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/src/pirateface/client/torrent/session.py) enable DHT by default and listen for peers; trackers and peers can see participation in a torrent. The hook can keep seeding while its Python process runs. `PF_NO_UPLOAD` limits upload rather than promising zero upload. A repository lookup also contacts the Pirate Face API; for an unlisted repository, the [rescue path](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/src/pirateface/client/rescue.py) can send the repository ID unless `PF_NO_RESCUE=1` is set.

Before adding this to a shared machine or production environment, test one permitted, public model in a disposable Python environment. Compare the resulting bytes and download behavior with the ordinary Hugging Face path; check outbound connections, listening ports, upload limits, and how your firewall and organization treat BitTorrent. Keep model license and access terms separate from the CLI's MIT license. The repository documents an interesting distribution path, but its release notes do not establish that it is faster, more available, or suitable for every network.

## Sources

- [Pirate Face CLI v0.3.6 release notes](https://github.com/pirateface/pirateface_cli/releases/tag/v0.3.6)
- [Pinned Pirate Face CLI source and README](https://github.com/pirateface/pirateface_cli/tree/d4980a4763055fb79f530416c53fe79fa1e5b620)
- [Package metadata](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/pyproject.toml)
- [Hugging Face integration and fallback code](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/src/pirateface/huggingface/hook.py)
- [Torrent session defaults](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/src/pirateface/client/torrent/session.py)
- [CLI MIT license](https://github.com/pirateface/pirateface_cli/blob/d4980a4763055fb79f530416c53fe79fa1e5b620/LICENSE)
