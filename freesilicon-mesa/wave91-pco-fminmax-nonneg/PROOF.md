# FreePVR Wave 91 PCO Proof Packet — `wave91-pco-fminmax-nonneg`

- **PR:** https://github.com/freesilicon/mesa/pull/638
- **Base:** `f2f3acca50d0f238ccda68c94d57dabb6693bfda` (W156)
- **Target SHA (driver + tests):** `32cb90d8fdbd4e4a43c8bf2972e904bf2d6626a6`
- **Head SHA (with manifest):** `18c1d4aa` (full SHA in PR #638)
- **Manifest:** `docs/freepvr/waves/wave91-pco-fminmax-nonneg.json`
- **Target Silicon:** DXT-48-1536 (`0x71244812`, unrooted)

## Summary
Skip signed-zero tie-breaking in `lower_fminmax_zeros()` (`src/imagination/pco/pco_nir_alu.c`) when neither operand can be `-0.0` (`fabs`, `fexp2`, `x*x`, non-negative constants, and `fadd`/`fmin`/`fmax`/`bcsel` closures, depth <= 4). Leaves `nan_preserve` intact.

## Corpus Results (778 FS / 778 VS)
- **FS:** 72/778 changed, `2,130,488 -> 2,111,504` (**-18,984 B**), temps `18,598 -> 18,576` (-22), `bkt_up=0`, `bkt_dn=2` (`gta_972227cc`, `gta_a1e31eeb`: `40->38`), `spill_up=0`, `bad=0`, worst delta `-32 B`.
- **Top reductions:** `gta_8c09fab9` (-2,208 B), `gta_3e20b900` (-448 B), `gta_a1e31eeb` (-448 B), `gta_972227cc` (-420 B), `gta_9d639883` (-340 B), `gta_d16be1d9` (-332 B), `gta_91361f9b` (-248 B).
- **VS:** 0/778 changed.
- **`short_branches = false`** unchanged.

## Dropped Hypotheses
1. `vcompact_binary()` default-word elision (`INT`/`BIT_LUT16`/`MOV`/`ITR`): 0 hits; port-safe `INT` `IMUL`/`IMAD` `src0<->src2` commutation: 0/778 changed.
2. `VOLCANIC_LOOP_MAX_BODY` `32U -> 64U`: 8/778 changed (+72 B, 0 core suite hits).
3. Same-pipe dependent `INT -> INT` `wf_tail` coalescing on `0x71244812`: **failed Gate-0** (non-deterministic RAW/WAR/WAW mismatches across all 8 compute reps; real FS pixel corruption `diff=78.837..100.000` and `+2041.63%` stall on `doom_54604302`). Kept disabled.

## Final Build ABBA (`0x71244812`, 4 rounds x fwd+rev = 8 runs, 15 reps/run, real p95 over run medians)
- `gta_9d639883` (-340 B): `0.5203 -> 0.4827 ms` (**-7.23%**, min -7.77%, p95 `0.5785 -> 0.5158 ms` / **-10.85%**, paired -7.93%, **8/8** wins, `diff=0.000`)
- `gta_91361f9b` (-248 B): `0.6985 -> 0.6708 ms` (**-3.97%**, min -4.36%, p95 `0.7606 -> 0.7193 ms` / **-5.43%**, paired -4.14%, **8/8** wins, `diff=0.000`)
- `gta_d16be1d9` (-332 B): `7.8767 -> 7.9032 ms` (+0.34%, p95 -9.85%, paired -1.70%, 4/8 wins, `diff=0.000`)
- `gta_8b81578c` (-40 B): `0.4511 -> 0.4607 ms` (+2.12%, p95 -4.98%, paired -0.83%, 6/8 wins, `diff=0.000`)
- `gta_697e3785` (control, 0 B): `0.3978 -> 0.3981 ms` (+0.06%, p95 -3.04%, paired -2.24%, 5/8 wins, `diff=0.000`)

## Parity & Gates
- Host `meson test`: 67/67 passed (`pvr_volcanic_compiler` 2.21s after `NEG_ABS` test update).
- Android ARM64 LL-NDK build: `AND_RC=0`.
- `smoke` (`FBCDC=0` and `FBCDC=1`, `--verify-pixels`): `PASS (failures=0, rc=0)`.
- `fmt`: `1,432` cases, `43` formats, `guard-bytes-changed 0`, host-side diff `32,468,864 B, differing=0`.
- `probe_w84`: base `306/306 PASS, 0 FAIL`, cand `306/306 PASS, 0 FAIL`, `HASH 98/98 DIFF=0`.
- `fsgap`: `6/6 OK`, `diff=0.000 max=0.000`.
- `comp`: `4/4 OK` (`taa`, `ao3_half`, `light_16`, `doom_velocity`), `self=0.000 cross=0.000 max=0.000`.
- `freepvr-wave-gate.py validate-manifest`: `valid: wave91-pco-fminmax-nonneg`.
- `freepvr-wave-gate.py admit-pr`: `admitted: wave_manifest_admitted`.
- `freepvr-provenance-firewall.py`: `OK: 0 provenance firewall findings (442 files scanned)`.
- GPU health: `ok=True wedged=False degraded=False`, 0 faults.
- Generated-by: LLM
