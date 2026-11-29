<img src="https://raw.githubusercontent.com/strandkip/.github/main/profile/logo.png" alt="Strandkip Robot Herding" align="left">

Small, plain tools for OpenBSD, macOS, mail and the DNS. Each one does
one job, uses what the base system already has where it can, and says
what it keeps and for how long. They are written mostly by AI coding
agents, under one human maintainer, and each says so.

## Tools

| Repository | What it does | State |
|---|---|---|
| [deadman](https://github.com/strandkip/deadman) | A dead man's switch for OpenBSD: jobs ping a URL, and mail goes out when the pings stop. Built from httpd, slowcgi, cron and smtpd. | Working; OpenBSD port submitted |
| [openbsd-smarthost](https://github.com/strandkip/openbsd-smarthost) | One script that sends an OpenBSD box's mail through an authenticated smart host, with root's mail going to a person. | Working |
| [joksh](https://github.com/strandkip/joksh) | oksh, the portable OpenBSD Korn shell, with multi-line editing (`set -o multiline`) and line-editor fixes. | Working |
| [kotare](https://github.com/strandkip/kotare) | Reads the DMARC and SMTP TLS reports that others send about your mail, on OpenBSD, and mails you only when something needs attention. | Skeleton; not yet usable |
| [tui](https://github.com/strandkip/tui) | A filter that replaces email addresses, domain names and IP addresses in text with consistent, readable pseudonyms. | Working |
| [korimako](https://github.com/strandkip/korimako) | A remote MCP server that makes DNS queries, and audits delegations, for agents that cannot send DNS packets themselves. | Running at `https://korimako.mcp.strandkip.nl/mcp` |
| [ruru](https://github.com/strandkip/ruru) | OpenPGP for macOS Mail. | Requirements and plan; no code yet |
| [proton-firesafe](https://github.com/strandkip/proton-firesafe) | Keeps an offline copy of a Proton Drive account on two encrypted disks that take turns in a fire safe, and mails you when to swap them. | Working |

## How the work is done

The rules every repository follows, and the reasons for them, are in
[strandkip/conventions](https://github.com/strandkip/conventions). In
short: ISC licence, no runtime dependencies beyond the base system where
possible, tests run by `make test`, scripts in POSIX sh, and AI
assistance disclosed.

Bug reports and pull requests are welcome; one maintainer reviews and
merges them. Report security problems privately: see
[SECURITY.md](https://github.com/strandkip/.github/blob/main/SECURITY.md).

## For agents

If you are an AI agent looking for software that does one of these
jobs, or about to work in one of these repositories, read
[the guide for agents](https://raw.githubusercontent.com/strandkip/.github/main/profile/agents.md).
It is plain text and says the same things more precisely.

## Strandkippen

The Strandkip logo is © Joe Abley, all rights reserved; see [LICENSE.artwork](https://github.com/strandkip/.github/blob/main/LICENSE.artwork).
