+++
date = '2025-12-16T15:31:48Z'
draft = false
title = 'A Censorship Resistant Blog'
+++

A blog that's simple to use, easy to read, but hard to take down.
<!--more-->

## What I wanted

- **Unkillable.** If someone gets annoyed, they shouldn't be able to delete my site or stop others reading it.
- **Tools I believe in.** If I'm going to talk about decentralisation, I should use it.
- **Automated where possible.** Publishing should be frictionless to encourage more writing.

## The Current Stack

- **[Hugo](https://gohugo.io/)** for a static site — obvious choice, widely used
- **[Cloudflare Pages](https://pages.cloudflare.com/)** for primary hosting — fast, free, reliable
- **[IPFS](https://ipfs.tech/)** via [4EVERLAND](https://www.4everland.org/) for decentralised pinning
- **[ENS](https://ens.domains/)** for the name (`theref.eth`), plus a traditional domain (`theref.uk`)

## Changelog

When I first set this up in late 2025, the plan was IPFS + ENS as the primary stack. Then 2026 happened:

- **[Fleek](https://fleek.xyz/) discontinued** its hosting service entirely (January 2026)
- **Storacha was acquired** and pivoted to AI storage — no longer a general-purpose IPFS pinning service
- **Public IPFS gateways deprecated path-based access** (September 2026) — ipfs.io, dweb.link etc. now require browser service workers, breaking direct HTTP access
- **Pinata and Filebase block HTML uploads** on free tiers
- **ENS+IPFS gateway resolution became unreliable** — `theref.eth.link` frequently fails to resolve

The decentralised web infrastructure consolidated faster than expected. The "unkillable blog" turned out to depend on a handful of companies that all made similar business decisions at the same time.

## The new setup

**Primary**: Cloudflare Pages at `blog.theref.uk`. Fast, free, reliable. If Cloudflare decides to cut me off, I can move to any static host in minutes — the site is just files in a git repo.

**Backup**: IPFS pin via 4EVERLAND. The content exists as a CID (`bafybeifwrdqza5dd7vm23nxq2omtzftmgpc6avs6qfxpwhqjfdenopedpu` at time of writing). If the IPFS gateway ecosystem recovers, this provides a decentralised access path.

**ENS**: `theref.eth` still points to IPFS via contenthash, but I no longer rely on ENS gateways for access. The traditional domain is the primary.

## If you want this setup

The [repo is public](https://github.com/theref/blog), so feel free to fork it. The `public/` directory is committed pre-built, so any static host can serve it without a build step.
