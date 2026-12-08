---
layout: home
title: Home
nav_order: 1
---

# rayvn

**Software for the long run.** 

Your encrypted files and password vault backups should still open in twenty years,
even if you are not the one opening them. valt and wardn are built for that: post-quantum encryption, a paper key that
explains itself to your heirs, and recovery with one command. They are written in bash, the most durable language
around, using rayvn, an SDK that makes writing serious programs in bash feel like any other language.

## [rayvn](/rayvn)

An SDK for bash 5.3+, for writing bash programs the way you would in other languages:

- **Shared libraries**, loaded with one line: rayvn's own, yours, or other projects'. Built-in libraries cover styled
  output with color themes, prompts and spinners, configuration, keychain secrets and OAuth, RAM-backed temporary
  files, error handling and debug tracing, and argument parsing with usage and shell completions.
- **One command for the project's life:** create projects, scripts, libraries and tests from templates; run tests and
  lint; try functions in an interactive shell; generate API docs and sites like this one; and release to GitHub,
  Homebrew and Nix.

[Docs](/rayvn) · [First look](/rayvn/#first-look) · [CLI reference](/rayvn/cli/) · [GitHub](https://github.com/phoggy/rayvn)

## [valt](/valt)

Public key encryption and signing for files and archives, using [age](https://age-encryption.org/) and
[minisign](https://jedisct1.github.io/minisign/), designed so that what you encrypt today can still be opened decades
from now, by you or by the people who come after you.

- **Post-quantum keys:** age's hybrid of ML-KEM-768 and X25519 for encryption, and SLH-DSA for signatures.
- **A printable paper key** that backs up your key and explains, step by step, how to use it
  ([sample](/valt/assets/sample-paper-key.pdf)).
- **Secure archives:** any number of files and directories, encrypted and signed, with tampering detected.
- **Recovery without installing anything** but [Nix](https://nixos.org/download/), or with `age` and `tar` alone.

[Docs](/valt) · [Guide to keys and passphrases](/valt/guide/) · [GitHub](https://github.com/phoggy/valt)

## [wardn](/wardn)

Encrypted [Bitwarden](https://bitwarden.com/) vault backup and restore, built on valt.

- Backs up your vault, attachments included, as a signed, post-quantum encrypted valt archive.
- Can include other recovery essentials, such as your authenticator app's 2FA tokens, for one complete recovery set.
- Keeps unencrypted vault data in memory-backed storage only, never on disk, and never stores your credentials.
- Restores to a vault, attachments and all, with only Nix installed if need be.

[Docs](/wardn) · [GitHub](https://github.com/phoggy/wardn)

## Install

With [Homebrew](https://brew.sh):

```bash
brew tap rayvn-central/tap
brew trust --tap rayvn-central/tap
brew install rayvn valt wardn    # or just the ones you want
```

With [Nix](https://nixos.org/download/):

```bash
nix profile add github:phoggy/rayvn
nix profile add github:phoggy/valt
nix profile add github:phoggy/wardn
```

Each project's README has the details, such as installing a specific version, and what Nix can't build on macOS (wardn
needs the Bitwarden CLI from elsewhere there).

## Why bash?

bash is everywhere, stable and small, and has been maintained for decades: programs written in it can be counted on to
work far into the future, which matters for archives and backups meant to be opened years from now. As scripts, they
are also readable: anyone can check what they do.
