# Architecture Overview

## Component map

    ┌──────────────────────────────────────────────────────────────────────┐
    │                            APK (modified)                            │
    │                                                                      │
    │  libg.so ── libfmod*.so ── libsentry.so ── libscid_sdk.so ── libwildcat.so
    │  (game core)  (audio)      (crash)         (account SDK)   (mod runtime)
    └──────────────────────────────────────────────────────────────────────┘

Dependency direction: `libg.so` imports `SupercellId::SupercellId(...)` /
`SupercellSocial::SupercellSocial(...)` from `libscid_sdk.so` (GOT slots
0x1565FF8/0x1566000). One-way dependency, no cycle.

## Layered model

    Java layer
      ├─ xyz.daniillnull.WildCat          (meow / request / releaseBlocking)
      ├─ daniillnull.nulls.mods.loader.ModificationLoader (getFilePath / request)
      ├─ xyz.daniillnull.connect.NTConnect (account: bind/load/QR/profile)
      └─ com.supercell.titan.*             (stock Titan JNI, PromonTitan residue)
    Native layer
      ├─ libg.so      : game + Titan + protection glue (tarama/flag)
      ├─ libscid_sdk.so : ABI shell + NTConnect bridge (no native network I/O)
      └─ libwildcat.so : frida-core fork + QuickJS + signed-script client

## Modification strategy (how Nulls patches the game)

1. Static: libg.so re-signed; deeplink whitelist gains `brawl.link.nulls.gg`;
   billing faked natively (`sub_819CDC`); debugger-exception logging stubbed.
2. Dynamic: libwildcat loads signed JS scripts at runtime and hooks/modifies game
   logic via frida-gum (Interceptor/Stalker/Memory APIs) — libg.so itself stays
   largely stock.
3. Account: Supercell ID ABI preserved as a hollow shell; NTConnect does the work.
