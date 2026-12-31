# libwildcat.so

daniillnull fork of **frida-core** (+ frida-gum subproject), branded "wildcat",
version tag `libwildcat_v4.2.1_build_1_aarch64.so` (own version node, re-exports
`__android_log_write`).

## Evidence chain

- Build path literal: `../subprojects/frida-core/lib/wildcat/server.vala`
- GumJS/QuickJS symbol soup (gumquick*, gumstalker, guminterceptor, gumarm64writer)
- frida-core ScriptEngine region 0x5C44C0–0x5C7760
  (`FridaAgentScriptId`, `create_script`, `ScriptInstance.post_rpc_message`, `FridaPromise`)
- Dependency stack: glib, libsoup3/nghttp2, DTLS, json-glib, gee, sqlite, libelf, libdwarf

## Exports (8)

| Symbol | Address | Purpose |
|---|---|---|
| `Java_xyz_daniillnull_WildCat_meow` | 0x570FE4 | Blocking JSON RPC (4 strings → String) |
| `Java_xyz_daniillnull_WildCat_meow_legacy` | 0x571140 | Shorter variant, reads response cache |
| `wildcat_js_request` | 0x570E30 | JS→Java: `WildCat.request(String)->String` |
| `wildcat_js_usermods_get_file_path` | 0x570C7C | JS→Java: `ModificationLoader.getFilePath(String)->String` |
| `wildcat_release_blocking` | 0x570AC4 | native→Java `WildCat.releaseBlocking(String):V` |
| `wildcat_js_get_signed_script` | 0x570C50 | thunk → 0x56E508 |
| `wildcat_js_get_signed_script_size` | 0x570C74 | thunk → 0x56E58C |
| `wildcat_js_get_data_path` | 0x570C78 | thunk → 0x56E5D4 |

## RPC state machine (sub_56E304, 0x194)

Globals: `A3C370` (busy/lock), `A3C388` (shared payload/response cache),
`A3C390` (singleton set 0x647F98 / cleared by router 0x647FD4),
`A3C398` (meow arg1 copy = **data path**), `A3C378` (16-byte loop context),
`A3C3A0`. First call initializes (`A3C370=1`), stores arg1, dispatches via
`sub_56FFC4` (0x3DC), validates response, runs event-loop steps, returns
serialized JSON. Subsequent calls return cached response or literal
`{"ok": false}`. Release flow: native → Java `WildCat.releaseBlocking(result)`.

## Script supply chain

    router (0x56FFC4, Vala code — error domain "Frida")
      ├─ router_core (0x56FC04): "http://wildcat-api.royalegame.win/v2/script/%s/%s/%s"
      └─ proto_a     (0x56FD54): "https://wildcat-api.dnull.xyz/v2/script/%s/%s/%s"
    Both identical templates (0x144), URL via glib formatter (0x66A204).
    No switch statements anywhere — dispatch is strcmp/table/closure based
    (Vala closures at 0x5707xx–0x5708xx).

## Java contract (resolved)

    xyz.daniillnull.WildCat:
      meow(s1,s2,s3,s4) → String        (Java→native, blocking)
      request(String) → String          (native→Java; boilerplate error msg
                                         says "modificationLoaderClass" but
                                         code targets wildcatClass — verified L46)
      releaseBlocking(String) : V       (native→Java, opens the latch)
    daniillnull.nulls.mods.loader.ModificationLoader:
      getFilePath(String) → String      (native→Java)

Init (`sub_570A1C`): FindClass both classes; failure message asserts the host is
"not a NTTitan based build" — WildCat is hard-locked to the modified libg.so.

## JNI helper cluster (0x571330–0x571400)

330 log / 338 Attach / 3C0 Detach / 3CC GetStaticMethodID / 3B4 CallStaticObject /
3F4 FindClass / 368 GetUTFChars / 360 Release / 400 NewStringUTF / 370 ExceptionCheck /
38C strncpy-copy / 37C dup / 3E0 GetJavaVM. Two unvisited: 0x571220, 0x571238.

## Stealth layer

`TracerPid` polling, "Unable to ptrace", inotify watchers, mount-table parsing
(getmntent_r), UID/GID checks, pattern matching (fnmatch), memory signature scan
(memmem), `pause()` sentinels, `pthread_setname_np` thread masking.
(These are Nulls additions protecting the loader itself, not Promon code.)
