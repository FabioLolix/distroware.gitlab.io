# NixithOS

## Screenshot

[IWC and Caelestia on the 26.11 live image](https://nixithos.org/img/live.webp)

## Overview and history

NixithOS is an experimental x86_64 Linux distribution based on NixOS.
The project published its first installation image in October 2026.
It uses the NixOS module system and translates service definitions at build
time for the selected init system. Some services rely on features specific
to systemd and require adaptations.

The console image starts the installer on tty1. The graphical image starts
an IWC Wayland session with the Caelestia shell.

| username | password | notes |
|----------|----------|-------|
| nixith | none | Automatic login on the live console |

## License and type

Open source. The distribution source tree uses the MIT license.
Individual packages retain their own licenses.

## Development

The project maintains its modules, service translators, installer and
image definitions in Git. It uses pinned Nixpkgs revisions for the stable
and unstable channels. The installer lets users select the init system
independently of the desktop and package profile.

## Table

|                       |  |
|-----------------------|--|
| Homepage              | <https://nixithos.org/> |
| Based on              | NixOS |
| Status                | Active |
| First release         | 26.05-20261018 (2026-10-18) |
| Final release         |  |
| Architecture          | x86_64 |
| Category              | Desktop, live medium |
| Desktop (default)     | CLI (console image), IWC with Caelestia (graphical image) |
| Desktop (available)   | IWC, DWR |
| Source                | <https://github.com/YoungEscapist/nixithos> |
| Download              | <https://github.com/YoungEscapist/nixithos/releases/latest> |
| Release model         | Stable and unstable channels |
| Packaging             | Nix expressions (Nixpkgs) |
| Package management    | Nix |
| Installer             | nixith-installer |
| Init                  | s6, dinit, runit, OpenRC, Finit |
| Shell                 |  |
| C library             |  |
| Core utils            |  |
| Compiler              |  |
| Language              | English and Russian (installer) |
| Country               |  |
| IRC                   |  |
| Forum                 | <https://github.com/YoungEscapist/nixithos/discussions> |
| Blog / News           | <https://github.com/YoungEscapist/nixithos/releases> |
| Mailing list          |  |
| Docs                  | <https://github.com/YoungEscapist/nixithos/blob/main/docs/manual.md> |
| Bugtracker            | <https://github.com/YoungEscapist/nixithos/issues> |
| Donations             |  |
| Commercial            |  |
| Price                 | Free |
| Contact               |  |
| Social                |  |
| ArchiveOS             |  |
| Distrowatch           |  |
| Wikipedia             |  |
| [on LWN.net](https://lwn.net/Distributions/) |  |
| Repology              |  |
| Other links           |  |

## Build

From the source tree, run `nix-build -A iso` for the console image or
`nix-build -A graphical` for the live desktop. The ISO is written to
`result/iso/`.

## Releases

* [26.11-20261218.1](https://github.com/YoungEscapist/nixithos/releases/tag/26.11-20261218.1) (2026-12-18)
* [26.05-20261018](https://github.com/YoungEscapist/nixithos/releases/tag/26.05-20261018) (2026-10-18)
* [All releases](https://github.com/YoungEscapist/nixithos/releases)

## Selected links

* [Init system compatibility and test coverage](https://github.com/YoungEscapist/nixithos/blob/main/docs/compatibility.md)

## About this page

* <https://gitlab.com/Distroware/distroware.gitlab.io/-/blob/master/docs/os/Linux/n/nixithos.md>
* <https://github.com/FabioLolix/distroware.gitlab.io/blob/master/docs/os/Linux/n/nixithos.md>
