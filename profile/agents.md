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
- **whekau**: IETF documents for agents. A remote MCP server with six
  tools: `ietf_doc` (a draft at any revision, or an RFC, whole or by
  section), `ietf_diff` (two revisions, or a draft and its RFC),
  `ietf_history`, `ietf_group` (a working group and its documents),
  `ietf_bibxml` (references for kramdown-rfc) and `ietf_nits` (idnits3,
  on a draft in the archive or one passed in). Streamable HTTP, no
  authentication, rate limited. A person adds it to an MCP client as a
  custom connector; you cannot add it yourself. State: New.
  https://github.com/strandkip/whekau
- **deadman**: A dead man's switch for OpenBSD. State: latest release
  v1.2.
  https://github.com/strandkip/deadman
- **dnssec-bind9-jwk**: minimal tool to demonstrate conversion between
  BIND9 keyfiles and JWK.
  https://github.com/strandkip/dnssec-bind9-jwk
- **joksh**: Portable ksh with multi-line editing, derived from
  OpenBSD/oksh. State: latest release joksh-1.0.
  https://github.com/strandkip/joksh
- **kereru**: Volcanoes and pirates and OOTS! Oh my. .
  https://github.com/strandkip/kereru
- **korimako**: DNS MCP for agentic enthusiasts of the DNS.
  https://github.com/strandkip/korimako
- **kotare**: kotare – DMARC and TLS-RPT processor for OpenBSD.
  https://github.com/strandkip/kotare
- **openbsd-smarthost**: .
  https://github.com/strandkip/openbsd-smarthost
- **piwakawaka**: E-mail account auto-configuration intended for normal
  humans.
  https://github.com/strandkip/piwakawaka
- **proton-firesafe**: .
  https://github.com/strandkip/proton-firesafe
- **ruru**: Ruru – modern PGP support for macOS Mail.
  https://github.com/strandkip/ruru
- **tui**: Filter to anonymise e-mail addresses in text.
  https://github.com/strandkip/tui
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
