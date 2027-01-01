# Wave 94 PCO Proof Packet

- Target SHA: `0b6f85142f89e191fa75edfc6a65bea7f3c79d26`
- Manifest: `docs/freepvr/waves/wave94-pco-pack-fneu-move-elim.json`
- Base SHA (merged): `07308e35c43a889ab5adf8bc04c08d06b46d7dc1` (PR `#643`, after `W161 = aa3d69bb7b57af4198ee61758b440bbf854ab727`)
- Hardware Profile: `DXT-48-1536` (`0x71244812`, unrooted) + `CXTP-48-1536` (`0x70244810` `FFRC` Gate-0 probe)
- Baseline `.so` SHA-256 (`aa3d69bb`): `cef3190524a4296774e54d5dfb1057c1e6a3d13ede963a95730a2520cdb256a8`
- Candidate `.so` SHA-256 (verified on `0x71244812`): `255c6da36f7b5ac9afc1330f5d3938791dc0bbcbc24911f02433f65e1cf0c7a7`

## 778-Shader FS Corpus vs `W161` (`aa3d69bb`)
- `h1pack` (`R8G8B8A8_UNORM` pack NaN guards on `0x71244812`): 30/778 changed, 2,100,876 -> 2,093,724 B (-7,152 B, worst -40 B; `w3_1e3b11e0` -548 B, `w3_b17f51a1` -508 B, `w3_3b9e1be2` -496 B, `w3_1f7d7ba0` -488 B, `w3_4348d995` -464 B, `w3_e52c636d` -460 B, `w3_3f4d5965` -448 B, `w3_ee82af7b` -444 B)
- `h2canon` (canonical `CONST`/`VOLCANIC_CONST` `imm32` keys): 3/778 changed, -20 B (worst -4 B; `gta_236277be` -8 B, `w3_a5bcebac` -8 B, `w3_c6dad1f2` -4 B)
- `h2cp` (local dead `TEMP->TEMP` copyprop + dead `mbyp` elim): 14/778 changed, -144 B (`temps +0`, `d0 +0`, `nop +0`, worst -4 B; `w3_fa6d833f` -24 B, `doom_c85e8af8` -20 B, `w3_df93e90d` -20 B)
- `h1alg` (`fsat` const NaN-guard folds with exact FP32 `0.6f`/`0.4f`): -16 B (incl. `w3_c6dad1f2`)
- Rejected (0 B delta): `volcanic_fold_post_ra_mbyps` `steps 32->256` and `PCO_OP_MOV` in `pco_opt_vreg_mbyps`
- Combined final variant: 43/778 changed, 2,100,876 -> 2,093,556 B (-7,320 B), `temps` 18,575 -> 18,625 (+50), `d0` 3,702 -> 3,711 (+9), `nop` 3,393 -> 3,397 (+4), `bkt_up=0`, `bkt_dn=0`, `spill_up=0`, `bad=0`, worst -4 B
- Combined all variants: 5,170,148 -> 5,154,760 B (-15,388 B), `bkt_up=0` (Volcanic buckets), `spill_up=0`, `bad=0`

## Host & Silicon Verification
- Host `meson test` (post-`W162` merge): `67/67 OK`, `Fail: 0`, `Timeout: 0`
- Android ARM64 build: `FINAL_AND_RC=0`
- `DXT-48-1536` (`0x71244812`) `probe_w94_g0`: `0/24` mismatches (`R == G == B`) on default and `SignedZeroInfNanPreserve 32`
- `DXT-48-1536` (`0x71244812`) `probe_w93_g0`: `3/128` (identical 3 pre-existing FTZ subnormal flushes vs base)
- `DXT-48-1536` (`0x71244812`) `probe_w92_g0`: `0/160` mismatches on F* and N* variants
- `vk_volcanic_dxvk_zink_smoke`: `FBCDC=0 PASS`, `FBCDC=1 PASS` (`verify_pixels=1, failures=0`)
- `fmt_bin`: `32,468,864 B`, `DIFF_BYTES=0` (`DONE cases 1432 formats 43 guard-bytes-changed 0`)
- `probe_w84`: `306/306 PASS`, `FAIL=0`, `DONE=4/4`, `HASH DIFF=0` (`98` vs `98`)
- `fsgap 6/6`: all `OK`, `diff=0.000`, `max=0.000`
- `comp 4/4`: all `OK`, `self=0.000`, `cross=0.000`, `max=0.000`, `written=100.0`
- `CXTP-48-1536` (`0x70244810`) `FFRC` Gate-0: `18/18` bit-exact (`ffrc:1 == ffract_ref`, `w=0x8482a6df`), `sentinel=OK`, `rc=0`, `HWR +0` (`16407 -> 16407`)

## ABBA Paired Benchmarks (8 runs = 4 rounds x fwd+rev, 15 reps/run, real p95 over run medians)
- `w3_73086c0d`: `0.6059 -> 0.5481 ms (-9.55%, p95 0.6932 -> 0.6385 ms, 8/8 wins, diff=0.000)`
- `w3_36fb854d`: `0.4570 -> 0.4511 ms (-1.29%, p95 0.4617 -> 0.4777 ms, 5/8 wins, diff=0.000)`
- `w3_367038d0`: `6.7422 -> 6.7106 ms (-0.47%, p95 7.0889 -> 7.1081 ms, 5/8 wins, diff=0.000)`
- `doom_18fc461d`: `4.0577 -> 4.0405 ms (-0.42%, p95 4.1013 -> 4.0675 ms, 6/8 wins, diff=0.000)`
- `w3_c6dad1f2`: `12.3015 -> 12.2579 ms (-0.35%, p95 13.2419 -> 13.3740 ms, 4/8 wins, diff=0.000)`
- `w3_af00d4e5`: `4.2772 -> 4.2629 ms (-0.33%, p95 4.3182 -> 4.3010 ms, 7/8 wins, diff=0.000)`
- `w3_cf8ff3c4`: `0.4884 -> 0.4914 ms (+0.60%, p95 0.5362 -> 0.5225 ms, 3/8 wins, diff=0.000)`
- `w3_da53153c`: `4.0197 -> 4.0832 ms (+1.58%, p95 4.0994 -> 4.1198 ms, 3/8 wins, diff=0.000)`
- `gta_697e3785`: `0.3952 -> 0.4063 ms (+2.81%, p95 0.4158 -> 0.4202 ms, 4/8 wins, diff=0.000)`

Generated-by: LLM
