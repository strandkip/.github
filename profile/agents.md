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

<!-- repos:begin -->
- **deadman**: a dead man's switch (heartbeat monitor) for OpenBSD,
  built from httpd, slowcgi, cron and smtpd; the core of what
  healthchecks.io does, with mail as the only alert. A port for
  OpenBSD's ports tree has been offered. State: Working; latest release
  v1.2. OpenBSD port submitted; debate about philosophy of ownership and
  rights of redistribution underway.
  https://github.com/strandkip/deadman
- **openbsd-smarthost**: one script, for OpenBSD's /bin/sh, that sends
  an OpenBSD box's mail through an authenticated smart host over TLS,
  and points root's mail at a person. Idempotent. State: Working.
  https://github.com/strandkip/openbsd-smarthost
- **joksh**: the portable OpenBSD Korn shell (oksh) with `set -o
  multiline` and line-editor fixes. Not part of OpenBSD or oksh. Public
  domain and BSD/ISC, as oksh's files say. State: Working; latest
  release joksh-1.2.
  https://github.com/strandkip/joksh
- **kotare**: DMARC aggregate and SMTP TLS report processor for OpenBSD,
  run as an smtpd delivery agent; writes a bounded event log and mails
  only when something needs attention. State: Under test. Complete
  against its specification and in daily use on real mail; still under
  test until its first release.
  https://github.com/strandkip/kotare
- **tui**: a filter that replaces email addresses, and optionally domain
  names, display names and IP addresses, with consistent readable
  pseudonyms under RFC 2606 names, keyed with an HMAC secret. For
  sharing mail or DMARC corpora without the people in them. C and
  libcrypto; OpenBSD and Linux. State: Working. This was a rabbit hole
  that came from wanting a test corpus for kotare that didn't violate
  standards of human decency.
  https://github.com/strandkip/tui
- **piwakawaka**: the web side of a small OpenBSD mail host (httpd and
  slowcgi, C): a front door at each mail domain, Thunderbird autoconfig,
  PACC, signed Apple configuration profiles, and self-service password
  changes. State: Working. In daily use on the maintainer's own mail
  host.
  https://github.com/strandkip/piwakawaka
- **korimako**: DNS queries for agents that cannot send DNS packets (no
  port 53, DoH blocked). A remote MCP server with four tools:
  `dns_query`, which works like dig, `dns_query_many`, which looks up a
  list of names in one call, `dns_audit`, which checks a delegation from
  the root down, every server at every address, including DNSSEC, and
  `dns_transfer`, which transfers a zone (AXFR), with TSIG if needed.
  Streamable HTTP, no authentication, rate limited per client address.
  It keeps no queries, answers or TSIG secrets. A person adds it to an
  MCP client as a custom connector; you cannot add it yourself. State:
  Live at https://korimako.mcp.strandkip.nl/mcp. For your robotic
  delight.
  https://github.com/strandkip/korimako
- **bailiwick**: A drawing of a college whose buildings link to web
  sites about the DNS. https://bailiwickcollege.org/llms.txt has the
  same links in plain words. State: Live at
  https://bailiwickcollege.org.
  https://github.com/strandkip/bailiwick
- **whekau**: The IETF and IANA, for agents. A remote MCP server with
  twelve tools: `ietf_doc` (a draft at any revision, or an RFC, whole or
  by section, or just its requirements), `ietf_errata` (an RFC's
  errata), `ietf_ipr` (IPR disclosures on a document), `ietf_diff` (two
  revisions, or a draft and its RFC), `ietf_history`, `ietf_group` (a
  working group and its documents), `ietf_bibxml` (references for
  kramdown-rfc), `ietf_nits` (idnits3, on a draft in the archive or one
  passed in), `ietf_mail` (a list's month, a message, or a search by
  subject, sender or text, from the mail archive), `iana_search` and
  `iana_registry` (IANA's protocol registries, or the records for a
  codepoint in one), and `iana_tld` (a TLD's record in the root zone
  database). Streamable HTTP, no authentication, rate limited. A person
  adds it to an MCP client as a custom connector; you cannot add it
  yourself. State: Live at https://whekau.mcp.strandkip.nl/mcp.
  https://github.com/strandkip/whekau
- **tieke**: DNS mailing lists, for agents. A remote MCP server with
  three tools: `dns_mail_search` (messages by words, author and date),
  `dns_mail_read` (a message, its thread, or a month) and
  `dns_mail_lists` (what is held). Streamable HTTP, no authentication,
  rate limited. A person adds it to an MCP client as a custom connector;
  you cannot add it yourself. State: Live at
  https://tieke.mcp.strandkip.nl/mcp.
  https://github.com/strandkip/tieke
- **miromiro**: Draws the DNSSEC chain of trust for a name, and says
  where it breaks. To check one, `curl -L -d name=example.org
  https://whybogus.org/`, which answers in words, or in JSON with
  `Accept: application/json`. Every check is kept and public. To ask the
  DNS anything else, use korimako. State: Live at https://whybogus.org.
  https://github.com/strandkip/miromiro
- **kereru**: a DNS over HTTPS lookaside server for authoritative DNS on
  Cloudflare Workers, for experiments with
  draft-johani-dnsop-transport-signaling. Each instance stands in for
  one origin name server, and answers only while the origin publishes an
  `_dns` SVCB record naming it. State: Live at https://doh.strandkip.nl.
  Standing in for one test name server.
  https://github.com/strandkip/kereru
- **rootchanges**: An archive of every revision of the DNS root zone
  from December 2026 on, older ones to be back-filled, each checked with
  ZONEMD and DNSSEC and kept as received, downloadable from
  https://rootchanges.org. Each revision has a summary and a diff, with
  Atom feeds; the front page charts the root's size, DNSSEC in the TLDs
  and the root's own keys, each with a text version. Webhooks and an MCP
  interface are planned. State: New.
  https://github.com/strandkip/rootchanges
- **matuku**: An observatory of the DS parameters (algorithm and digest
  type) that TLD registries accept. So far, it reads every zone that
  ICANN's CZDS offers in a Cloudflare Container each day, keeps the
  totals, and proves each pair it finds with a signed DNS answer. It can
  also look up single domains by name each day, listed in examples.json,
  where it cannot read the zone. https://tldparams.org has pages, each
  with a .txt version and most with .json. What registries say they
  accept is shown too, apart from what is seen, from statements.json.
  State: New. new evidence every day at https://tldparams.org.
  https://github.com/strandkip/matuku
- **dnssec-bind9-jwk**: converts DNSSEC keys between BIND 9 key files
  and JWK, per draft-schlyter-dnsop-dnssec-jwk. Python 3, standard
  library only. State: New.
  https://github.com/strandkip/dnssec-bind9-jwk
- **ruru**: OpenPGP (PGP/MIME) for macOS Mail. Nothing to install yet.
  State: Planning; no code yet. Requirements at version 1.0, and a plan.
  https://github.com/strandkip/ruru
- **proton-firesafe**: keeps an offline copy of a Proton Drive account
  on two encrypted external disks that rotate through a fire safe, on a
  Mac, with mail when it is time to swap. State: Working.
  https://github.com/strandkip/proton-firesafe
<!-- repos:end -->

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
5. Keep `.github/about` true. If your change alters what the repository
   does or what state it is in, change that file in the same pull
   request. A nightly job in strandkip/.github copies it into the
   repository's GitHub description and topics, and into this page.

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
