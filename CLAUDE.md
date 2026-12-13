# CLAUDE.md — Network

Read `AGENTS.md` first: it is the primary instruction file for this repo.
This file adds only Claude Code notes specific to Network.

## What this repo is

Qompass AI Network Tooling — network security and encryption
configuration, framed by the NIST frameworks cited in the README
(Cybersecurity Framework, SP 800-53, SP 800-115, NICE, RMF). Unlike the
mirror repos, this one carries working configuration trees and tests.

## Claude Code notes

- Layout is by subsystem, each a top-level directory: `NetworkManager/`,
  `nmcli/`, `wireguard/`, `nftables/`, `doh/`, `distcc/`, and `etc/`,
  plus `scripts/`, `docs/` (currently `docs/IP.md`), `logs/`, and
  `tests/`. Work inside the subsystem you are changing; do not flatten
  or reorganise across them.
- `flake.nix` / `flake.lock` define the Nix environment (nixpkgs
  nixos-25.05 plus unstable, flake-utils, nix-rage; the flake provides
  utilities such as `hash-utils`). The README warns to read
  `scripts/nix.sh` FIRST before using the quickstart — honour that order.
- These are live host network configurations (firewall, VPN, DNS-over-
  HTTPS, NetworkManager). Treat edits as changes to real network
  posture: show the exact diff and get the Owner's direction before
  applying anything to a running system, and check `tests/` for the
  subsystem's checks before calling a change done.
- `.ai/memory/current.md` still carries the generic mirror-repo text;
  the tree itself is actively structured config — trust the tree over
  that boilerplate, and flag the mismatch rather than "fixing" memory.
- This repo also carries a `.jj` directory alongside `.git`.
- License is Apache-2.0: keep `LICENSE` byte-identical to the canonical
  text except the filled copyright line.
