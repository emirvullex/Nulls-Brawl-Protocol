# Nulls Brawl Protocol

Reverse-engineering notes on the Nulls Brawl client
(`nb_70.877_release_27b91f81.apk`, package `daniillnull.nullsbrawl`).

> Educational and research purposes only. Not affiliated with Supercell or
> Nulls.gg. No binaries are redistributed here.

## Target artifact

| Property | Value |
| --- | --- |
| APK | `nb_70.877_release_27b91f81.apk` |
| Signing certificate | `CN=daniillnull, O=Null's, C=FI` |
| Cert SHA-256 | `71:07:A0:93:89:57:81:D7:74:71:0E:62:16:50:D7:83:12:C0:C5:8E:A3:09:75:26:F6:A5:C7:13:0F:C5:C7:8F` |
| `libg.so` (arm64) | MD5 `fcb06512506184bbad75fdac3135090d` |
| `libwildcat.so` | version node `libwildcat_v4.2.1_build_1_aarch64.so` |
| `libNBS.a.do` | 817,015 bytes; ELF at offset 110,855 |
| `libNBS` license UUID | `c65ace0e-6173-484c-ac04-9a093ff56270` |

## Scope and method

- IDA Pro 9.5 (Hex-Rays, gooMBA), ARM64 ELF; IDAPython automation.
- Two-pass verification: every load-bearing output is read twice
  (discovery pass + checklist delta pass).
- Function censuses classify entire binaries; upstream code (frida-core,
  GLib, OpenSSL, QuickJS, SQLite) is closed by reference; the custom surface
  is analyzed function by function.
- Claims are graded: **verified** (artifact-backed: address, string, hash),
  **inferred** (evidence-based interpretation), **open** (unresolved).
  See [07 — Methodology](docs/07-methodology.md).

## Coverage (measured)

| Binary | Functions | Census | Deep analysis |
| --- | --- | --- | --- |
| `libg.so` | 53,036 | done | partial (see [02](docs/02-libg.md)) |
| `libwildcat.so` | 35,759 | done | custom surface 160/160 identified ([09](docs/09-wildcat-deep-dive.md)) |
| `libscid_sdk.so` | ~150 | done | JNI surface mapped ([03](docs/03-libscid-sdk.md)) |
| `libNBS.a.do` | — | in progress | in progress ([10](docs/10-ado-protections.md)) |
| Java layer | — | not started | — |

"Census" means every function was enumerated and classified; it does not mean
every function was decompiled.

## Findings

Each finding lists its evidence and confidence.

1. **Stock engine, surgical patches** — `libg.so` retains Supercell's
   protections (signature/stamp verification `0xC59538`, root/emulator
   bitmask `dword_1458AFC`, MBA-obfuscated segment `0x1529000–0x1558904`,
   entropy 6.81) and is patched at specific points: fake billing
   (`sub_819CDC`), deeplink whitelist incl. `brawl.link.nulls.gg`
   (`sub_DF6A18`), stubbed debugger reporting. *Verified.*
2. **Supercell ID replaced in-place** — `libscid_sdk.so` keeps the
   `SupercellId`/`SupercellSocial` ABI as a hollow shell; the real account
   system is the `NTConnect` JNI surface (`xyz.daniillnull.connect`). No
   network imports: all server I/O is in the Java layer. *Verified.*
3. **Runtime modding via a frida-core fork** — `libwildcat.so` is a Vala
   build of frida-core (`lib/wildcat/server.vala`) with GumJS/QuickJS.
   Scripts are fetched from `https://wildcat-api.dnull.xyz` (primary),
   `http://wildcat-api.royalegame.win` (fallback), or the local SQLite cache
   `wildcat.db` (third tier; response fields `error-code-primary`,
   `error-code-fallback`, `error-code-cache`). Transport is an encrypted
   container (`SVF!` magic, static 4-byte XOR key `15 23 47 21`).
   **No cryptographic signature verification was found in the native layer**
   — the export name `wildcat_js_get_signed_script` is not backed by a
   verifier in this binary. *Verified (absence of verifier: see [09](docs/09-wildcat-deep-dive.md)).*
4. **Protection layer "Ado Protections"** — `lib/vmprot/libNBS.a.do` is a
   JPEG (Usseewa cover art) with an ELF appended at offset 110,855. Strings:
   `init_ado`, `verify_ado`, `report_wrong_hash`, `signature_strips`,
   `%s/libg.so.%s.ecc`, `Secured by Ado Protections © 2026`. Behavior:
   ECC integrity verification of `libg.so`, frida thread scanning
   (`gum-js-loop`), root detection (kernelsu, magisk, shizuku, apatch),
   ptrace/TracerPid checks. *Verified (behavior); inferred (the name is a
   homage to the singer Ado — embedded link to the Usseewa video).*
5. **Build provenance** — `META-INF/version-control-info.textproto` contains
   `generate_error_reason: NO_SUPPORTED_VCS_FOUND`; `27b91f81` is therefore
   not a git short hash. *Verified.*

## Errata (retracted claims)

Kept for transparency; each was corrected after further evidence.

| Claim | Status | Correction |
| --- | --- | --- |
| `27b91f81` = git short hash | retracted | VCS metadata reports no VCS |
| `assets/fingerprint.json` = Quago/device fingerprinting | retracted | Supercell asset manifest (SHA-1 list) |
| `laserbox/fallback_maintenance.html` contains Nulls domains | retracted | self-contained stock Supercell page |
| `sub_66A144` = signature verification core | retracted | buffer-duplication helper (malloc + memcpy) |
| Scripts are "signed" (cryptographic verification) | retracted | no verifier found in native layer |

## Documentation

- [01 — Architecture overview](docs/01-architecture.md)
- [02 — libg.so](docs/02-libg.md)
- [03 — libscid_sdk.so](docs/03-libscid-sdk.md)
- [04 — libwildcat.so](docs/04-libwildcat.md)
- [05 — Pipelines](docs/05-pipelines.md)
- [06 — Open questions](docs/06-open-questions.md)
- [07 — Methodology & tooling](docs/07-methodology.md)
- [08 — Native layer architecture](docs/08-native-layer.md)
- [09 — libwildcat.so deep dive](docs/09-wildcat-deep-dive.md)
- [10 — Ado Protections (libNBS)](docs/10-ado-protections.md)

## Limitations

- Java layer not analyzed yet (jadx pass pending) — NTConnect networking and
  any Java-side script verification remain open.
- `libg.so` deep logic coverage is partial; the function census is complete
  but most functions are only classified, not decompiled.
- IDAPython helper scripts are not published.
- Addresses are lib-relative and valid for the target artifact above only.

## Repository layout

```
docs/     analysis documents (01–10)
assets/   diagrams
```
