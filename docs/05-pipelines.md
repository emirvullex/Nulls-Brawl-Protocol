# Pipelines

## WildCat RPC (blocking)

    Java meow(s1,s2,s3,s4)
      → sub_570A1C (lazy init: FindClass WildCat + ModificationLoader)
      → sub_56E304 (state machine: A3C370 lock, arg1 → A3C398 data path)
          → sub_56FFC4 router (Vala) → command dispatch (strcmp/closure)
          → event loop steps (0x56E160 → 0x668408 core)
      → serialize response (0x56F314)
      ← native → Java WildCat.releaseBlocking(result) opens latch
      ← NewStringUTF → Java

## Script fetch

    router → URL builder (0x56FC04 or 0x56FD54)
      → http://wildcat-api.royalegame.win/v2/script/{a}/{b}/{c}
         https://wildcat-api.dnull.xyz/v2/script/{a}/{b}/{c}
      → Gio/libsoup3 HTTPS fetch → payload → shared cache (A3C388)
      → get_signed_script / get_signed_script_size (JS callbacks)

## libg.so anti-tamper verdict

    detections (root bitmask / emulator / cmdline hash / signature+stamp
    / seg9 xxHash64 self-check / dl_iterate_phdr+getauxval)
      → Quago channels (0x1513E14–20) + flags
      → setjmp/longjmp → _Exit  /  pause() sentinel

## libg.so signature verification

    find base.apk (raw syscalls) → mmap → EOCD → Signing Block
      → X.509 → SHA-256 → compare embedded hash#0 (NEON permuted)
      and hash#1 (byte-XOR; 15 bytes visible) → signer_ok | stamp_ok<<1

## Billing (fake)

    MessageManager → sub_D1CD5C/D1D12C → sub_819CDC
      → rand() fake-txid/purchase-data/signature/token → instant success
