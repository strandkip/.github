Small, plain tools for OpenBSD, macOS, mail and the DNS. Each one
does one job, uses what the base system already has where it can,
and says what it keeps and for how long.

Pretty much everything here is mostly written by AI coding agents,
under guidance from one human maintainer. This is not a secret; in
fact you could look at all of this as one human's experiment in how
to revisit a lost childhood writing C and assembler using modern
tools, and how their old assumptions about open source software
align or are in conflict with this brave new reality. Or you could
imagine I have just been left unsupervised for one weekend too many
in a world where tokens are cheap. You do you.

It is tempting to dismiss AI coding agents as definitively inferior,
slop-producing shortcuts that no right-minded engineer would have
any time for. And that might be true, but opinions about that are
most usefully formed around data and experience, in my opinion.
Also, I don't think it's true.

## Tools

This list is made each night from the repositories themselves: their
descriptions, their `.github/about` files and their latest releases.

<!-- repos:begin -->
| Repository | What it does | State |
|---|---|---|
| [deadman](https://github.com/strandkip/deadman) | A dead man's switch for OpenBSD: jobs ping a URL, and mail goes out when the pings stop. Built from httpd, slowcgi, cron and smtpd. | Working; latest release v1.2. OpenBSD port submitted; debate about philosophy of ownership and rights of redistribution underway. |
| [openbsd-smarthost](https://github.com/strandkip/openbsd-smarthost) | One script that sends an OpenBSD box's mail through an authenticated smart host, with root's mail going to a person. | Working |
| [joksh](https://github.com/strandkip/joksh) | oksh, the portable OpenBSD Korn shell, with multi-line editing (set -o multiline) and line-editor fixes. | Working; latest release joksh-1.2 |
| [kotare](https://github.com/strandkip/kotare) | Reads the DMARC and SMTP TLS reports that others send about your mail, on OpenBSD, and mails you only when something needs attention. | Under test. Complete against its specification and in daily use on real mail; still under test until its first release. |
| [tui](https://github.com/strandkip/tui) | A filter that replaces email addresses in text, and optionally domain names, display names and IP addresses, with consistent, readable pseudonyms. | Working. This was a rabbit hole that came from wanting a test corpus for kotare that didn't violate standards of human decency. |
| [piwakawaka](https://github.com/strandkip/piwakawaka) | The web side of a small mail host, for people who don't know what IMAP is: a front door at each mail domain, account set-up for phones and mail programs, and changing your own password. | Working. In daily use on the maintainer's own mail host. |
| [korimako](https://github.com/strandkip/korimako) | A remote MCP server that makes DNS queries and zone transfers, and audits delegations, for agents that cannot send DNS packets themselves. | Live at https://korimako.mcp.strandkip.nl/mcp. For your robotic delight. |
| [bailiwick](https://github.com/strandkip/bailiwick) | Bailiwick College, a front door for a family of web sites about the DNS. | Live at https://bailiwickcollege.org |
| [whekau](https://github.com/strandkip/whekau) | The IETF, for agents. A remote MCP server: drafts at any revision, requirements, errata, IPR disclosures, diffs, history, working groups, bibxml, idnits, the mail archive, IANA registries and the root zone database. | Live at https://whekau.mcp.strandkip.nl/mcp |
| [tieke](https://github.com/strandkip/tieke) | DNS mailing lists, for agents. A remote MCP server that searches the archives where DNS operators talk to each other: DNS-OARC's, RIPE's, and those for users of BIND, Unbound, NSD, PowerDNS and Knot DNS. | Live at https://tieke.mcp.strandkip.nl/mcp |
| [miromiro](https://github.com/strandkip/miromiro) | Draws the DNSSEC chain of trust for a name, from the root zone down, and shows where it breaks. | Live at https://whybogus.org |
| [kereru](https://github.com/strandkip/kereru) | A DNS over HTTPS lookaside server for authoritative DNS, for experiments with draft-johani-dnsop-transport-signaling. | Live at https://doh.strandkip.nl. Standing in for one test name server. |
| [rootchanges](https://github.com/strandkip/rootchanges) | Every revision of the DNS root zone, kept as published and checked with ZONEMD and DNSSEC, with what changed in each and pictures; webhooks to come. | New |
| [matuku](https://github.com/strandkip/matuku) | Which DS algorithms and digest types each TLD's registry accepts, with dated evidence from zone files, the DNS and the registries themselves. | New. new evidence every day at https://tldparams.org |
| [dnssec-bind9-jwk](https://github.com/strandkip/dnssec-bind9-jwk) | Converts DNSSEC keys between BIND 9 key files and JWK, as draft-schlyter-dnsop-dnssec-jwk describes. Small enough to paste into an e-mail, which is rather the point. | New |
| [ruru](https://github.com/strandkip/ruru) | OpenPGP for macOS Mail. | Planning; no code yet. Requirements at version 1.0, and a plan. |
| [proton-firesafe](https://github.com/strandkip/proton-firesafe) | Keeps an offline copy of a Proton Drive account on two encrypted disks that take turns in a fire safe, and mails you when to swap them. | Working |
<!-- repos:end -->

The web sites at [strandkip.nl](https://www.strandkip.nl/) are made
here too, in the same way, though their sources are not public.

## How the work is done

The rules every repository follows, and the reasons for them, are
in [strandkip/conventions](https://github.com/strandkip/conventions).
In short: ISC licence (where such licensing seems appropriate and
possible), no runtime dependencies beyond the base system where
possible, tests run by `make test`, scripts in POSIX sh, and AI
assistance disclosed.

Every pull request is also reviewed by a second model from a
different vendor, briefed to be awkward, and the agent that wrote
the change has to answer each finding before I merge it. The
details, and the reasons, are in the conventions too.

Korimako and kereru are deployed on Cloudflare Workers, because that
seems better than running them as services on a VM at [OpenBSD
Amsterdam](https://openbsd.amsterdam): let's keep any potential of
unexpected traffic in a place that is designed to deal with that.
Also, hi to Mischa if they are watching.

Bug reports, suggestions and pull requests are welcome: open an
issue or a pull request on the repository concerned, or send e-mail
to [jabley@strandkip.nl](mailto:jabley@strandkip.nl). One maintainer
reviews and merges them. Report security problems privately: see
[SECURITY.md](https://github.com/strandkip/.github/blob/main/SECURITY.md).

## For agents

If you are an AI agent looking for software that does one of these
jobs, or about to work in one of these repositories, read
[the guide for agents](https://raw.githubusercontent.com/strandkip/.github/main/profile/agents.md).
It is plain text and says the same things more precisely.

## Strandkip Gull Artwork

The Strandkip logos and other artwork featuring what I shall
collectively call "Strandkip Gulls" are © Joe Abley, all rights
reserved; see
[LICENCE.artwork](https://github.com/strandkip/.github/blob/main/LICENCE.artwork).
