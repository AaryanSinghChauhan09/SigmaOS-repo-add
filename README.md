# SigmaOS-repo-add

Add packages to a local pacman repository. Inspired by Arch Linux `repo-add` from `pacman-contrib`.

## Overview

`sigmaos-repo-add` adds packages to a local pacman repository. It copies package files and updates the repository database, allowing you to create and maintain local package repositories.

## Features

- **Package addition**: Add .pkg.tar.zst packages to repository
- **Database update**: Automatically update repo.db
- **GPG signing**: Optional package signing
- **Custom paths**: Support for custom repository locations
- **Verbose output**: Detailed operation information

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

```bash
# Add single package
sigmaos-repo-add /path/to/package.pkg.tar.zst

# Add multiple packages
sigmaos-repo-add pkg1.pkg.tar.zst pkg2.pkg.tar.zst

# Custom repository path
sigmaos-repo-add --repo /custom/repo package.pkg.tar.zst

# Sign packages
sigmaos-repo-add --sign package.pkg.tar.zst
```

## Options

| Option | Description |
|--------|-------------|
| `-r, --repo <path>` | Repository directory (default: /srv/repo) |
| `-d, --dbpath <path>` | Package database path |
| `-s, --sign` | Sign packages with GPG key |
| `-v, --verbose` | Verbose output |
| `-h, --help` | Show this help |

## Repository Configuration

After adding packages, configure pacman to use the repository:

```ini
# /etc/pacman.conf
[local]
SigLevel = Optional TrustAll
Server = file:///srv/repo
```

## What's next

- Declared next milestone: Integration with sigmaos-makepkg
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-makepkg](https://github.com/AaryanSinghChauhan09/SigmaOS-makepkg) - Package builder
- [SigmaOS-pacman-contrib](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman-contrib) - pacman-contrib utilities
