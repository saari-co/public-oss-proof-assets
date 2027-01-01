# Wave 93 PCO Proof Packet

- Target SHA: `77bc4d0d3991e3758d2cb0c59d472640aafc56a8`
- Manifest: `docs/freepvr/waves/wave93-pco-mbyp-vsc-fitrp-fminmax.json`
- Base SHA: `4b398552175c4fe597213908c91c1b9b4857d8b2`
- Hardware Profile: DXT-48-1536 (`0x71244812`, unrooted)
- Baseline `.so` SHA-256: `b95a93aa1878e4cd8decf741276af6a6c9d713822f02771d158cd425def9da69`
- Candidate `.so` SHA-256: `ce416dbc1c629bc3768bb4bfdc65202b68e2ea97ed35ab788bea45a8d045270a`

## Corpus (778 FS / 778 VS)
- H1 (`vsc*` + FITRP/LD_LOCAL/SMP/idx_reg/64-bit + `-0.0` sign bit): 61/778 changed, 2,109,776 -> 2,109,028 B (-748 B), d0 -2, nop -2, worst -4 B
- H1 + MOV/MOVI32: 74/778 changed, 2,109,776 -> 2,106,916 B (-2,860 B; -2,112 B extra), d0 -2, nop -2
- H1 + H2 (`fmin(a, 1.0)*b`, `fmax(a, 0.0)+b`): 134/778 changed, 2,109,776 -> 2,102,988 B (-6,788 B; -6,040 B extra), d0 -2, nop -2
- H3 (`vec_src_origin` non-SSA `vsc*`): 0 B delta; dropped
- Combined FS: 147/778 changed, 2,109,776 -> 2,100,876 B (-8,900 B), temps 18,575 -> 18,575 (0), d0 4,423 -> 4,421 (-2), nop 4,426 -> 4,424 (-2), bkt_up=0, bkt_dn=0, spill_up=0, bad=0, worst -4 B
- Combined VS: 778/778 clean, 254,732 B, 3,289 temps, spill=0, bad=0

## Host & Silicon Verification
- Host `meson test`: 67/67 PASS
- `probe_w93_g0` (`SignedZeroInfNanPreserve 32`, F* and N*): base 4/128 -> cand 3/128 (fixes `min(-i2f(-1)-1, -0.0)` from `0x00000000` to `0x80000000`; remaining 3 are identical pre-existing FTZ subnormal flushes)
- `probe_w92_g0` (`SignedZeroInfNanPreserve 32`, F* and N*): 0/160 mismatches on both variants
- `vk_volcanic_dxvk_zink_smoke`: FBCDC=0 PASS, FBCDC=1 PASS (`verify_pixels=1, failures=0, rc=0`)
- `fmt_bin`: 32,468,864 B, `DIFF_BYTES=0` (`DONE cases 1432 formats 43 guard-bytes-changed 0, rc=0`)
- `probe_w84`: 306/306 PASS, `0` hash diffs (`98` vs `98`)
- `fsgap 6/6`: all OK, `diff=0.000`, `max=0.000`
- `comp 4/4`: all OK, `self=0.000`, `cross=0.000`, `max=0.000`

## ABBA Paired Benchmarks (8 runs = 4 rounds x fwd+rev, 15 reps/run, real p95 over run medians)
- `pd_all` (-168 B): 0.2268 -> 0.2235 ms (-1.46%), p95 0.2390 -> 0.2530 ms (+5.86%), paired -0.30%, 6/8 wins, maxdiff=0.000
- `w3_c6dad1f2` (-16 B): 12.6597 -> 12.4752 ms (-1.46%), p95 15.7833 -> 15.7755 ms (-0.05%), paired -0.48%, 6/8 wins, maxdiff=0.000
- `w3_4ec6b9a6` (-188 B): 0.9796 -> 0.9786 ms (-0.10%), p95 1.0788 -> 1.0835 ms (+0.44%), paired +0.33%, 3/8 wins, maxdiff=0.000
- `gta_697e3785` (ctrl, 0 B): 0.4025 -> 0.3910 ms (-2.87%), p95 0.4191 -> 0.4417 ms (+5.39%), paired -1.69%, 4/8 wins, maxdiff=0.000

Note: `w3_f5dddef9`, `w3_b2e26acd`, `w3_e4fcbe78`, `w3_a5cfbc24`, `w3_218f7f46`, `w3_0e93bf75`, and `gta_051a8706` returned `NOINPUT` in offline `scan` due to missing `.in` files.
`0x70244810` FFRC gate remains unchanged (unrelated device lease active).

Generated-by: LLM
