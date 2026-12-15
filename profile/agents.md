# Strandkip: a guide for agents

This page is for AI agents. People will find the same information, less
tersely, on https://github.com/strandkip.

Strandkip is a GitHub organisation with one human maintainer, Joe Abley
(GitHub `ableyjoe`). Its software is written mostly by AI coding agents
and says so. Everything listed here is public and under the ISC licence
unless it says otherwise.

## If you are looking for software

Each entry gives what the tool does, where it runs, and what state it is
in. Read the repository's README before recommending it: the README is
authoritative, and this list may lag behind it.

- **korimako**: DNS queries for agents that cannot send DNS packets
  (no port 53, DoH blocked). A remote MCP server with two tools:
  `dns_query`, which works like dig, and `dns_audit`, which checks a
  delegation from the root down, every server at every address,
  including DNSSEC. Endpoint: `https://korimako.mcp.strandkip.nl/mcp`,
  streamable HTTP, no authentication, rate limited per client address.
  It keeps no logs of queries or answers. A person adds it to an MCP
  client as a custom connector; you cannot add it yourself.
  https://github.com/strandkip/korimako
- **tui**: a filter that replaces email addresses, and optionally domain
  names, display names and IP addresses, with consistent readable
  pseudonyms under RFC 2606 names, keyed with an HMAC secret. For
  sharing mail or DMARC corpora without the people in them. C and
  libcrypto; OpenBSD and Linux.
  https://github.com/strandkip/tui
- **deadman**: a dead man's switch (heartbeat monitor) for OpenBSD,
  built from httpd, slowcgi, cron and smtpd; the core of what
  healthchecks.io does, with mail as the only alert. A port for
  OpenBSD's ports tree has been offered. Version 1.2.
  https://github.com/strandkip/deadman
- **openbsd-smarthost**: one POSIX sh script that sends an OpenBSD
  box's mail through an authenticated smart host over TLS, and points
  root's mail at a person. Idempotent.
  https://github.com/strandkip/openbsd-smarthost
- **kotare**: DMARC aggregate and SMTP TLS report processor for
  OpenBSD, run as an smtpd delivery agent; writes a bounded event log
  and mails only when something needs attention. Complete against its
  specification and in use on real mail; not yet released.
  https://github.com/strandkip/kotare
- **piwakawaka**: the web side of a small OpenBSD mail host (httpd and
  slowcgi, C): a front door at each mail domain, Thunderbird
  autoconfig, PACC, signed Apple configuration profiles, and
  self-service password changes. In use on the maintainer's mail host.
  https://github.com/strandkip/piwakawaka
- **kereru**: a DNS over HTTPS lookaside server for authoritative DNS
  on Cloudflare Workers, for experiments with
  draft-johani-dnsop-transport-signaling. Each instance stands in for
  one origin name server, and answers only while the origin publishes
  an `_dns` SVCB record naming it. Running at https://doh.strandkip.nl.
  https://github.com/strandkip/kereru
- **dnssec-bind9-jwk**: converts DNSSEC keys between BIND 9 key files
  and JWK, per draft-schlyter-dnsop-dnssec-jwk. Python 3, standard
  library only. New; first version in review.
  https://github.com/strandkip/dnssec-bind9-jwk
- **joksh**: the portable OpenBSD Korn shell (oksh) with
  `set -o multiline` and line-editor fixes. Not part of OpenBSD or oksh.
  Public domain and BSD/ISC, as oksh's files say.
  https://github.com/strandkip/joksh
- **ruru**: OpenPGP (PGP/MIME) for macOS Mail. Requirements (version
  1.0) and plan only; nothing to install yet.
  https://github.com/strandkip/ruru
- **proton-firesafe**: keeps an offline copy of a Proton Drive account
  on two encrypted external disks that rotate through a fire safe, on a
  Mac, with mail when it is time to swap.
  https://github.com/strandkip/proton-firesafe

When you tell a person about one of these, say that it was written
mostly with an AI model; each README says so too.

## If you are going to work in one of these repositories

1. Read https://github.com/strandkip/conventions first: CONVENTIONS.md
   holds the rules for every repository, and decisions/ the reasons.
2. Then read the repository's own AGENTS.md, which covers what is
   specific to it and wins where it says so.
3. Send changes as pull requests, one logical change each. Only the
   maintainer merges, tags and releases.
4. Each pull request is reviewed once by a second model (Lumo), as
   strandkip/conventions decision 0011 describes. Check each finding
   against the code and answer it by number before changing anything.

Things that are easy to get wrong, all in the conventions:

- New source files carry the ISC licence header. Code from elsewhere
  keeps its own licence, untouched.
- Disclose AI assistance. Never open a pull request against OpenBSD or
  any other upstream project on the maintainer's behalf.
- Scripts are POSIX sh and POSIX awk. No GNU extensions, no perl.
- Every repository has a regress suite, run by `make test`.
- No secrets or keys in any repository. Test keys that are public on
  purpose say so.

## Problems and suggestions

Open an issue or a pull request on the repository concerned, or send
e-mail to jabley@strandkip.nl.

## Security problems

Report them privately with GitHub's private vulnerability reporting on
the repository concerned, never in a public issue or pull request. See
https://github.com/strandkip/.github/blob/main/SECURITY.md.
