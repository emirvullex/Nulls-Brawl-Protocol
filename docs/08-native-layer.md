# 08 — Native Layer Architecture

> Analysis basis: `nb_70.877_release_27b91f81.apk`, arm64-v8a.
> Tooling: IDA Pro 9.5 + Hex-Rays. All addresses are lib-relative.

The APK ships eight native libraries per ABI (`libc++_shared`, `libfmod`,
`libfmodstudio`, `libg`, `libscid_sdk`, `libsentry-android`, `libsentry`,
`libwildcat`). Three of them are where the interesting engineering lives:
the game core, the reworked SDK shell, and a forked Frida runtime.

**Provenance note:** the signing certificate is
`CN=daniillnull, O=Null's, C=FI`
(SHA-256 `71:07:A0:93:89:57:81:D7:74:71:0E:62:16:50:D7:83:12:C0:C5:8E:A3:09:75:26:F6:A5:C7:13:0F:C5:C7:8F`).

---

## 1. libg.so — the game core, and its three-layer paranoia

MD5 `fcb06512506184bbad75fdac3135090d`. The main code segment
(`0x0–0x13B0C00`, entropy 1.512) is ordinary compiled C++; the anomaly is a
second executable segment at `0x1529000–0x1558904` (194.8 KB, entropy **6.81**,
869 functions) — classic VM-protected content (see §4).

### 1.1 APK signature verification — `sub_C59538`

A hand-rolled signature verifier (4,872 bytes, 123 basic blocks):
`verify_apk` → EOCD scan → `mmap` the APK → X.509 header probe
(`30 82`) → SHA-256 over Signer #1 (SHA-256 IV constants at `0x2357E0`,
implementation `sub_7FA174`) → comparison against embedded hash material.

Two hash slots are checked ("hash index %d"): slot 0 via NEON SIMD
comparison, slot 1 via a scalar XOR chain (probe bytes
`0xA9 0x17 0x9B 0x4A 0x3F 0x81 0x27 0x0D 0x79 0x01 0x80 0x9F 0x2E 0xCB 0x85 …`).
At `0xC59740`, an immediate `W19 = 0x7109871A` is prepared as compare
material. Full byte-level extraction of the 32-byte expected hashes is
pending; a first-byte coincidence with the distribution certificate
(`0x71`) is noted but **not** claimed.

### 1.2 Message dispatch — `sub_B9EE84`

The network-protocol heart: 25 KB, 1,027 blocks, 1,653 edges. A message-type
switch (22614, 22687, 22879, …) handling `OwnHomeData`, `OutOfSyncMessage`
(clientChecksum vs serverChecksum), login failure
(`Login failed (error code = %i, reason = '%s')`), GCID/LastGCID binding, and
`SCIDLogoutAllDevicesResultMessage`.

### 1.3 Fake billing — `sub_819CDC`

Purchases never touch Google Play. The flow is
`"Billing not yet initialized"` → `cantbuywaitingforproducts` →
`transactionstarted` → `rand()`-generated
`fake-txid-%d` / `fake-purchase-data-%d` / `fake-signature-%d` /
`fake-token-%d`. Callers: `sub_D1CD5C`, `sub_D1D12C`.

### 1.4 Deeplink whitelist — `sub_DF6A18`

Accepted hosts: `link-staging.brawlstars.com`, **`brawl.link.nulls.gg`**,
`link.brawlstars.cn`, `link-dev.brawlstars.com`.
The `nulls.gg` entry is the clearest fingerprint of this being a modified
build: the distribution patched its own domain into the stock Titan whitelist.

### 1.5 Stock Titan protection inventory

Retained (unused or repurposed) Supercell/Promon machinery:
`com/supercell/titan/PromonTitan` JNI class (`sub_7B803C`, Promon SHIELD),
root detection (`ro.build.tag` = `test-key`, `Superuser.apk`, `which su`,
SuperSU, `/sbin/magisk`, `/sbin/.magisk`; flags at `dword_1458AFC`),
emulator checks (`sub_7B07DC`), Play Integrity/SafeNet branch
(`sub_6B9A08`), and an obfuscated success string
(`r6VRV=>.A2=^(6ZW:hv'N$;Qr(/}avPVbF6@;}k[`).

### 1.6 Package-name gate — `sub_1533060`

Inside the protected segment: XXH64 constants
(`0x165667B19E3779F9`, `0x27D4EB2F165667C5`) used to hash
`/proc/self/cmdline` content. The largest function of the segment
(`sub_15543A0`, 17.6 KB) is pure mixed boolean arithmetic — gooMBA bait.

---

## 2. libscid_sdk.so — a 59 KB shell wearing Supercell's uniform

19 exports. `SupercellId` / `SupercellSocial` are pass-through wrappers
(`SupercellSocial`'s constructor is 16 bytes). The real surface is the
`Java_xyz_daniillnull_connect_sdk_NTConnect_*` family:

| JNI method | addr | size |
|---|---|---|
| `getConfig` | 0x7AAC | 0x1A8 |
| `bindAccount` | 0x7C54 | 0x464 |
| `loadAccount` | 0x80B8 | 0x354 |
| `getSessionTokenResult` | 0x840C | 0x294 |
| `forgetAccount` | 0x86A0 | — |
| `logOut` | 0x88EC | **16 bytes (stub)** |
| `avatarImageData` | 0x88FC | 0x294 |
| `setProfile` | 0x8B90 | 0x360 |
| `setProfileFailed` | — | **stub** |
| `publicProfileData` | 0x8F88 | 0x598 |
| `windowDidDismiss` | 0x7A9C | **16 bytes (stub)** |
| `generateQrCodeResult` | 0x95CC | 0x304 |

Three dead stubs and — decisively — **zero network imports**
(33 imports total: libc/C++ runtime, `dl_iterate_phdr` + `syscall` + `getpid`
anti-debug triad, pthread rwlocks). NTConnect logic lives here; NTConnect
networking does not. Conclusion: all NTConnect traffic is handled at the Java
layer (to be confirmed in the jadx pass).

---

## 3. libwildcat.so — a Frida-core fork as a mod loader

Version stamp (via symbol versioning):
**`libwildcat_v4.2.1_build_1_aarch64.so`**. Built for arm64 and, unusually,
**arm32** (frida-core ported to `armeabi-v7a` as well).

Embedded stack: frida-gum (Stalker/Interceptor/GumArm64Writer), QuickJS,
TinyCC (CModule), SQLite, OpenSSL 3 (GOST profiles included),
**libsoup 3.3.0** as the HTTP client, GLib/GIO/GDBus — i.e. the complete
frida-core tree, statically linked. Build path leak:
`../subprojects/frida-core/lib/wildcat/server.vala`.

### 3.1 Script supply chain — two URL builders

| role | addr | endpoint | protocol |
|---|---|---|---|
| primary | `sub_56FD54` | `https://wildcat-api.dnull.xyz/v2/script/{a}/{b}/{c}` | HTTPS |
| fallback | `sub_56FC04` | `http://wildcat-api.royalegame.win/v2/script/{a}/{b}/{c}` | **plain HTTP** |

The fallback endpoint is cleartext — a MITM-positioned observer can see (and
tamper with) the script stream unless signature verification (§3.2) rejects
it. This is the most interesting security observation in the binary.

### 3.2 Signed-script verification chain

```
wildcat_js_get_signed_script (0x570C50)
  → sub_56E508  (0x84)
      → sub_56F1D4, sub_56F3E4, sub_64802C
      → sub_66A144  (0x48)  ← verification core [analysis pending]
```

### 3.3 RPC and runtime wiring

`Java_..._WildCat_meow` / `meow_legacy` → `sub_570A1C` (JNI class lookup:
`xyz/daniillnull/WildCat`, `daniillnull/nulls/mods/loader/ModificationLoader`)
→ `sub_56E304` (rpc_state; early-out `{"ok": false}`) → router `sub_56FFC4`
→ `sub_56FC04` (URL) + `sub_66A144` (verify).
Event loop: `sub_56E160` → `sub_668408` (0x40C).
Unvisited JNI callbacks, same log tag: `sub_571220`, `sub_571238`.

Global state: `qword_A3C428` JavaVM*, `qword_A3C430` ModificationLoader
static ref, `qword_A3C438` WildCat class ref, `qword_A3C378` loop state,
`qword_A3C398` data path, `qword_A3C388` shared signed-script cache.
Java bridge surface is exactly three methods on `ModificationLoader`:
`getFilePath`, `request`, `releaseBlocking` — mods live **server-side**;
nothing is shipped in the APK.

Lazy-init error strings confirm lineage requirements
("Class xyz.daniillnull.WildCat not found (it is not a NTTitan bas~").

---

## 4. lib/vmprot/ — a licensed VM protector, camouflaged

Discovered at APK level: `lib/vmprot/libNBS.a.do` (817 KB; `.a.do` extension
to dodge scanner heuristics) plus `license.txt`:

> This file (libNBS.a.do) is NOT permitted for any use if extracted from the
> APK file.

`license.uuid` = `c65ace0e-6173-484c-ac04-9a093ff56270` (per-build license
instance). Vendor identification pending (IDA pass on `libNBS.a.do`).
The high-entropy segment in libg.so (§1) is consistent with this protector's
output. Protection stack, bottom line: Frida fork + shell SDK + VM protector
— on top of stock Promon SHIELD.

---

## 5. APK-level findings

- **Build provenance**: `META-INF/version-control-info.textproto` contains
  `generate_error_reason: NO_SUPPORTED_VCS_FOUND` — the build was made
  outside VCS detection. The `27b91f81` in the filename is therefore **not**
  a git short hash; most likely an internal Nulls release/content tag.
- **`assets/fingerprint.json`** is not device fingerprinting (Quago etc.) —
  it is the standard Supercell asset pipeline manifest (`file` + `size` +
  SHA-1 + `"download":"BACKGROUND"`/`"defer":true`), used by the patcher for
  server-driven downloads. Notable entry: `laserbox/fallback_maintenance.html`
  (47 KB) — the client's maintenance fallback page.
- `res/` is obfuscated (resource-shrinker short names); the Java layer is a
  thin bootstrap (single `classes.dex`, Kotlin, Firebase push, Play Services).
  36,654 entries total; 36,439 under `assets/`.
