# libscid_sdk.so (~93 KB, ARM64)

Dual-identity SDK. Not obfuscated.

## Layer 1: Supercell ABI shell (kept for libg.so compatibility)

| Symbol | Address | Notes |
|---|---|---|
| `SupercellId::SupercellId(SupercellIdParams const&)` (C2) | 0x5F54 | Real ctor (0x14C) |
| `SupercellId::~SupercellId()` D1/D0 | 0x60A0 / 0x6190 | Real destructor |
| `SupercellSocial::SupercellSocial(...)` (C1) | 0x7958 | 0x10 thunk → 0x7910 |
| `SupercellSocial::~SupercellSocial()` D1 | 0x7968 | **4 bytes = RET (hollow)** |
| Delegate callbacks | 0x7990–0x7A30 | 35 nullsubs + 1 live (`sub_79B4`) |
| Interface methods 0x760C–0x7910 | ~24 tiny | return 0 / throw `std::logic_error` |

C1/C2 asymmetry (only C2 exported for SupercellId, only C1 for SupercellSocial)
proves a targeted rebuild matching libg.so's imports exactly.

## Layer 2: NTConnect (daniillnull)

12 JNI exports (`Java_xyz_daniillnull_connect_sdk_NTConnect_*`):
getConfig (0x7AAC), bindAccount (0x7C54), loadAccount (0x80B8),
getSessionTokenResult (0x840C), forgetAccount (0x86A0), logOut (stub),
avatarImageData (0x88FC), setProfile (0x8B90), setProfileFailed (stub),
publicProfileData (0x8F88), generateQrCodeResult (0x95CC), windowDidDismiss (stub).

`logOut` and `windowDidDismiss` are RET stubs — partial port.

## Import profile (35 entries)

- **No network, no file I/O** — all server communication lives in Java
- Exception-based control flow: `__cxa_throw/begin_catch`, `std::logic_error`,
  `std::length_error` typeinfo+vtable (catch-by-type), `__gxx_personality_v0`
- Runtime-built RTTI: `vtable for __cxxabiv1::__class_type_info`
- Single `pthread_rwlock` (no thread creation) — JNI-thread safety
- `dl_iterate_phdr` + `getpid` + `syscall` (contiguous slots 0x16A00–0x16A18)
- `syscall` likely = getrandom (no rand/getentropy import for crypto material)

## Engine block

Large-stack cluster: A5EC (0x6E0), A998 (0xB70), AE20 (0xC48), C300 (0x390),
CCBC (0x700) — JSON/serialization buffers. `getConfig` endpoint extraction pending.
