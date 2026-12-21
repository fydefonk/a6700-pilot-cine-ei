# a6700-pilot-cine-ei

[中文](README.zh-CN.md) · English

**Pilot module: unlocks FX30 Cine EI / Cine EI Quick on Sony ILCE-6700 (firmware 2.00).**

A [Pilot](https://github.com/Himpq/Pilot) module that unlocks the FX30 **Cine EI**
and **Cine EI Quick** entries in `Log Shooting`, plus the Base ISO / Exposure
Index menu group behind them, on the a6700.

> ### ⚠️ Read this before enabling it
>
> **This feature persists to flash.** Sony's `set_log_shooting()` writes Log
> mode `2` (Cine EI Quick) / `3` (Cine EI) to non-volatile storage. Unlike most
> Pilot modules, **pulling the battery does NOT fully undo this** — the body can
> be left sitting in Cine EI with a locked EI panel.
>
> The module ships **disabled** and includes an auto-restore path that repairs
> this on the next boot, but you should read
> [Before you disable this](modules/cine_ei/README.md#before-you-disable-this)
> before turning it on.

## Status

| | |
| --- | --- |
| Body | Sony ILCE-6700 (a6700) |
| Firmware | 2.00 |
| Pilot module ABI | 2 |
| Requires | `pilot_menu_ui.so` (loaded **first**) |
| Patch type | Runtime RAM-only — **but the feature itself persists to flash** |
| Ships | **Disabled** |
| Host tests | 91 passed, 0 failed |
| Hardware verified | ✅ ILCE-6700 FW 2.00 |

## Why this is a standalone repository

Upstream [Pilot](https://github.com/Himpq/Pilot) has not published the full
Cine EI RAM patch yet — the publicly available research is incomplete, and
there are known unresolved issues around Auto ISO exposure and the menu entry
not appearing in the Main Menu. Upstream is building a framework for
investigating NVRAM settings to prevent invalid option states from crashing the
camera, and plans to integrate Cine EI into Pilot Utils once that lands.

Until then, this repository exists as a **temporary community module**, and is
listed in upstream's `community.json`. If upstream ships an official Cine EI,
prefer that one.

See [issue #64](https://github.com/Himpq/Pilot/pull/64) for the full discussion.

## Install

1. Download `pilot_cine_ei.so` from the [latest release](https://github.com/fydefonk/a6700-pilot-cine-ei/releases).
2. Copy it to the SD card next to your other Pilot modules.
3. Add it to `/pilot/modules.json` **after** `pilot_menu_ui.so`, with the toggle
   **off**:

```json
{
  "modules": {
    "pilot_menu_ui.so": true,
    "pilot_cine_ei.so": false
  }
}
```

4. Enable it from the Pilot menu, or set `enabled=1` in the module's
   `config.txt`.

## Repository layout

```
modules/cine_ei/
├── README.md / README.zh-CN.md   Full documentation (patch table, state machine, failure symptoms)
├── pilot_cine_ei_offsets.h       The offset tables, stock/patched bytes, guards
├── pilot_cine_ei_tool.c          Patch engine: resolve, guard, write, verify, roll back
├── pilot_cine_ei.c               Module entry, MenuUI registration, config, worker
├── pilot_cine_ei.h               Shared declarations
├── localization.h                EN/ZH strings
├── module.json                   Pilot module metadata
├── modules.example.json          Example modules.json fragment
├── build.sh                      Cross build (Linux toolchain)
└── tests/test_cine_ei.c          Host unit test, 91 checks
```

## Building

Requires an aarch64 cross compiler and a sysroot with the camera's libc 2.25:

```bash
bash modules/cine_ei/build.sh
```

On Windows, the same module was built with **zig cc** (which bundles clang):

```bash
zig cc -target aarch64-linux-gnu.2.25 -std=c11 -O2 -mcpu=generic \
  -fno-stack-protector -fPIC -fvisibility=hidden -Wall -Wextra -Werror \
  -DPILOT_MODEL_A6700 -I patch -I sdk -I modules/menu_ui -I modules/cine_ei \
  -c modules/cine_ei/pilot_cine_ei_tool.c -o pilot_cine_ei_tool.o
```

The build is **reproducible**: the released `.so` was rebuilt from the committed
sources and matched the published SHA-256 exactly.

### Host test (no camera needed)

```bash
cc -std=c11 -O1 -Wall -Wextra -UNDEBUG -DCINE_EI_HOST_TEST \
   -I patch -I sdk -I modules/cine_ei \
   modules/cine_ei/tests/test_cine_ei.c -o test_cine_ei && ./test_cine_ei
# 91 passed, 0 failed
```

⚠️ `-UNDEBUG` is mandatory: without it `assert()` is compiled away and the test
passes while checking nothing.

## Known upstream issue (not from this module)

`menu_ui`'s banner renders with Sony's native recording-time font
(RID `0x0207A018`), which carries digits and Latin only, so any CJK character
there draws as a tofu box on a Chinese-language body. This affects every module
that toasts in Chinese, not just this one.

This module keeps `toast_*` strings ASCII in **both** languages, while leaving
the menu labels and `desc_*` translated (SigmaUI pre-rasterises its own YaHei
glyphs for those). Filed upstream as
[#65](https://github.com/Himpq/Pilot/issues/65).

## License

**GPL-3.0-only.** The offsets are derived from three GPL-3.0 projects — see
[NOTICE.md](NOTICE.md) for the full credits.

## Disclaimer

Not made, supported, or tested by Sony. Modifying your camera may void the
warranty. Use at your own risk.
