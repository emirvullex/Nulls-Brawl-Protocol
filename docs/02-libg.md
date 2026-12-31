# libg.so (~20.6 MB, ARM64, MD5 fcb06512...)

Stock Supercell "Titan" engine binary with surgical Nulls modifications.

## Notable functions

| Address | Role |
|---|---|
| 0x755FBC | `createGameMain` — bootstrap: cmdline rolling-hash whitelist
  (0xA8C282E / 0x1C3EC5 / 0x1C37E4, mask 0xF0000000), root bitmask into
  `dword_1458AFC` (bit3 test-key, bit4 Superuser.apk, bit5 `which su`,
  bit6 SuperSU, bit7 magisk), emulator bit 27 → `dword_1458B00`,
  HPE_EXPERIENCE check, returns obfuscated string via NewStringUTF |
| 0xC59538 | APK signature + debug-stamp verifier (mmaps base.apk via raw
  syscalls, parses APK Signing Block, SHA-256 of signer cert, NEON-compares
  two embedded hashes; returns signer_ok \| stamp_ok<<1). Hash index 1 bytes
  partially recoverable: A9 17 9B 4A 3F 81 27 0D 79 01 80 9F 2E CB 85 |
| 0xC58EFC | libc-bypass fd finder: openat(0x56)/readlinkat(0x4E)/fstat(0x50)/
  mmap(0xDE) over /proc/self/fd |
| 0xB9EE84 | MessageManager dispatcher (25 KB): message IDs 22614/15, 22687
  (GCID bind), 22879; OutOfSync + "Debugger" telemetry tags |
| 0x819CDC | Fake billing: rand()-generated `fake-txid/purchase-data/signature/token`,
  instant success — never touches Google |
| 0xB803C | `PromonTitan` JNI lookup (stock protector residue) |
| 0xDF6A18 | Deeplink whitelist incl. `https://brawl.link.nulls.gg` |

## Protection inventory

- Root/emulator detection bitmask (`dword_1458AFC`, `dword_1458B00`)
- Raw-syscall I/O (libc hook evasion)
- seg9 protected module (0x1529000–0x1558904, entropy 6.81): 869 functions,
  MBA obfuscation (complement-pair constants), xxHash64 self-integrity check
  with stored expected hash, own connect()
- Quago telemetry callbacks (globals 0x1513E14–0x1513E20, 4 channels x 2 states)
- `handleObservation` codes 0–7 → even=2 / odd=1 mapping
- Verdict pipeline: detections → flags → setjmp/longjmp → `_Exit` (0x6B4BEC)
  + pause() sentinel thread

## Import profile (704 GOT slots, 0x1565260–0x1566858)

Raw-socket networking (no send/recv — sendto/recvfrom only), no SSL/TLS
(crypto statically linked), no fork/exec/ptrace/mprotect/inotify, `pause()`
sentinel, `setjmp/longjmp`, `SupercellId`/`SupercellSocial` imported from
libscid_sdk, FMOD + Sentry + ZSTD as separate libraries.
