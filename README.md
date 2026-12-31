# Nulls Brawl Internals

Reverse-engineering documentation of the **Nulls Brawl** (private server Brawl Stars) client
native stack: `libg.so` (game + Titan engine), `libscid_sdk.so` (account bridge), and
`libwildcat.so` (embedded modding runtime).

> **Disclaimer:** This project is for educational/research purposes only. Not affiliated with
> Supercell or Nulls.gg. All analysis was performed on publicly distributed binaries.

## Status

Work in progress — architecture-level documentation complete, deep logic coverage ~25%.

## TL;DR

| Library | Identity | Role |
|---|---|---|
| `libg.so` | Stock Supercell Titan engine (~20.6 MB, ARM64) | Game core + protection glue; mostly untouched, re-signed |
| `libscid_sdk.so` | Dual-identity SDK (~93 KB) | Hollow Supercell ABI shell + Nulls' **NTConnect** account system |
| `libwildcat.so` | daniillnull's **frida-core fork** ("wildcat" v4.2.1) | Embedded QuickJS/GumJS runtime — dynamically mods the game via signed JS scripts |

## Key findings

- The game binary keeps Supercell's protections intact (signature/stamp verification,
  root/emulator detection, MBA-obfuscated self-check segment) but is re-signed and patched
  at a few strategic points (fake billing, deeplink whitelist, stubbed debugger reporting).
- Supercell ID was replaced in-place: `libscid_sdk.so` keeps the `SupercellId`/`SupercellSocial`
  C++ ABI alive (35 stubbed delegate callbacks) while a parallel JNI surface (`NTConnect`,
  `xyz.daniillnull.connect`) implements the real account system.
- `libwildcat.so` is a modified **frida-core** build (Vala, `lib/wildcat/server.vala`) with
  GumJS/QuickJS embedded. The game is modded **at runtime** through signed JavaScript scripts
  fetched from `https://wildcat-api.dnull.xyz` / `http://wildcat-api.royalegame.win`
  (`/v2/script/{a}/{b}/{c}`), talking to Java via a blocking JSON RPC (`WildCat.meow`).

## Docs

- [Architecture overview](docs/01-architecture.md)
- [libg.so](docs/02-libg.md)
- [libscid_sdk.so](docs/03-libscid-sdk.md)
- [libwildcat.so](docs/04-libwildcat.md)
- [Pipelines](docs/05-pipelines.md)
- [Open questions / leads](docs/06-open-questions.md)
- [Methodology & tooling](docs/07-methodology.md)
