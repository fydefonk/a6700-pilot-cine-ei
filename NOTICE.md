# NOTICE

`a6700-pilot-cine-ei` — Cine EI / Cine EI Quick unlock module for Sony ILCE-6700 (firmware 2.00), built for the [Pilot](https://github.com/Himpq/Pilot) module framework.

Licensed under **GNU General Public License v3.0 only** (GPL-3.0-only). See [LICENSE](LICENSE).

---

## Research credits

The Cine EI offsets, stock byte patterns and the unlock model in
`modules/cine_ei/pilot_cine_ei_offsets.h` are **derived from** the following
projects. All three are GPL-3.0, which is why this repository is GPL-3.0-only.

| Contributor | What was reused |
| --- | --- |
| [xyzhangxin](https://github.com/xyzhangxin) | [sony-a6700-powerful](https://github.com/xyzhangxin/sony-a6700-powerful) (GPL-3.0-only) — upstream `a6700-2.00.json`, the original offset source for this body and firmware |
| [Mehanna98](https://github.com/Mehanna98) | [Project-Wildcard-a6700](https://github.com/Mehanna98/Project-Wildcard-a6700) (GPL-3.0) — offset cross-checks and the on-device validation of the Log Shooting unlock path |
| [Mehanna98](https://github.com/Mehanna98) | [sony-a6700-open-gate](https://github.com/Mehanna98/sony-a6700-open-gate) (GPL-3.0) — offset cross-checks |

`pilot_cine_ei_offsets.h` is generated from the upstream specification by
`tools/gen_cine_ei_offsets.py` and every entry is round-trip verified against
that spec. The host unit test re-checks the byte patterns independently.

## Framework

This module targets the [Pilot](https://github.com/Himpq/Pilot) module ABI 2
(GPL-3.0, with a module ABI exception). It requires `pilot_menu_ui.so` to be
loaded first, and does not vendor any Pilot source.

## Original work

The following are original to this repository and are not derived from the
projects above:

- The **fallback / auto-restore state machine** (`CINE_FALLBACK`) that reads
  the body's persisted Log mode from `persist_unit + 0x00` (`0x08D36D5C`) and
  decides whether the patch must be re-applied — including the refusal to
  revoke a patch the body still needs (`skip=BODY_STILL_IN_CINE_EI`).
- The `config.txt` write ordering: the file is written **only after** the RAM
  side actually changed, so it can never claim a state the body is not in.
- The host test suite (`modules/cine_ei/tests/test_cine_ei.c`, 91 checks).
- Bilingual documentation.

## Missing a reference?

If a credit is missing or incomplete, please open an issue. A link or a
research note is enough.
