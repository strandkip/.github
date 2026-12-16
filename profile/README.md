<img src="https://raw.githubusercontent.com/strandkip/.github/main/profile/logo.png" alt="Strandkip Robot Herding" align="left">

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
| [whekau](https://github.com/strandkip/whekau) | A remote MCP server for work on IETF documents: drafts at any revision, diffs, history, working groups, bibxml and idnits. | New |
| [deadman](https://github.com/strandkip/deadman) | A dead man's switch for OpenBSD | latest release v1.2 |
| [dnssec-bind9-jwk](https://github.com/strandkip/dnssec-bind9-jwk) | minimal tool to demonstrate conversion between BIND9 keyfiles and JWK |  |
| [joksh](https://github.com/strandkip/joksh) | Portable ksh with multi-line editing, derived from OpenBSD/oksh | latest release joksh-1.0 |
| [kereru](https://github.com/strandkip/kereru) | Volcanoes and pirates and OOTS! Oh my.  |  |
| [korimako](https://github.com/strandkip/korimako) | DNS MCP for agentic enthusiasts of the DNS |  |
| [kotare](https://github.com/strandkip/kotare) | kotare – DMARC and TLS-RPT processor for OpenBSD |  |
| [openbsd-smarthost](https://github.com/strandkip/openbsd-smarthost) |  |  |
| [piwakawaka](https://github.com/strandkip/piwakawaka) | E-mail account auto-configuration intended for normal humans |  |
| [proton-firesafe](https://github.com/strandkip/proton-firesafe) |  |  |
| [ruru](https://github.com/strandkip/ruru) | Ruru – modern PGP support for macOS Mail |  |
| [tui](https://github.com/strandkip/tui) | Filter to anonymise e-mail addresses in text |  |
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
