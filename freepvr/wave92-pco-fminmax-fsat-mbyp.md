# Wave 92 PCO Proof Packet (`wave92-pco-fminmax-fsat-mbyp`)

- **Target SHA:** `600033c47271904a81b8172d2049ad6b69e6c39a`
- **Base SHA:** `0a9a4264679089dd6924bb726b70ee1b7b002063`
- **Manifest:** `docs/freepvr/waves/wave92-pco-fminmax-fsat-mbyp.json`
- **Device Profile:** DXT-48-1536 (`0x71244812`, unrooted)
- **Driver SHAs:** base `ad7d14d17a0b5ed90acd07c5d439cd88ccfa924f45ef675f16a3f3a3bc8edd2a`, cand `b95a93aa1878e4cd8decf741276af6a6c9d713822f02771d158cd425def9da69`

## Corpus Audit & Deltas (778 Jobs)
- **H1 (`lower_fminmax_zeros` + `fminmax_swap_srcs` + `fsign`)**:
  - Surviving audit: 526 elided by wave91, 0 `cannot_be_zero`, 0 `fsign`, 4 one-sided tie-winner hits (2 GTA shaders).
  - Delta: `6/778` FS changed, `2,111,504 -> 2,111,420 B` (`-84 B`, worst `0 B`).
- **H2 (`pco_nir_opt_volcanic_minmax` surviving `fsat` NaN guards)**:
  - Surviving audit: `1,844` `bcsel(fneu(a, a), ...)` across 187 shaders (`1,198` `self_0`, `95` `fsat_1`, `16` `fmul_fsat_a`, `13` `fadd_fsat_a`, `12` `ffma_fsat_a`, `7` `fsat_sub`).
  - Delta: `17/778` FS changed, `2,111,504 -> 2,110,428 B` (`-1,076 B`, worst `-12 B`), temps `-1`, d0 `-1`, nop `-1`.
- **H3 (post-RA local value-equivalence redundant `mbyp` elimination)**:
  - Delta: `54/778` FS changed, `2,111,504 -> 2,110,936 B` (`-568 B`, worst `0 B`).
- **Combined clean build**:
  - FS: `74/778` changed, `2,111,504 -> 2,109,776 B` (`-1,728 B`), temps `18,576 -> 18,575` (`-1`), d0 `4,424 -> 4,423` (`-1`), nop `4,427 -> 4,426` (`-1`), `bkt_up=0`, `bkt_dn=0`, `spill_up=0`, `bad=0`, worst `0 B`.
  - VS: `778/778` clean, `254,732 B`, `3,289` temps, `spill=0`, `bad=0`.

## Host Tests
- `meson test`: `67/67` PASS (`pvr_volcanic_compiler OK 2.21s`).

## Silicon Verification (`0x71244812`)
- Gate-0 `FMax`/`FMin`/`FClamp` (`SignedZeroInfNanPreserve 32`): `0/160` mismatches.
- Gate-0 `NMax`/`NMin`/`NClamp` (`SignedZeroInfNanPreserve 32`): `0/160` mismatches.
- `fsat(qNaN/nqNaN/sNaN) = 0x00000000`, `max(min(qNaN/nqNaN/sNaN, 1), 0) = 0x3f800000`.
- `smoke` FBCDC=0 & FBCDC=1: PASS (`verify_pixels=1, failures=0, rc=0`).
- `fmt_bin`: `32,468,864 B`, `differing=0`, `DONE cases 1432 formats 43 guard-bytes-changed 0, rc=0`.
- `probe_w84`: `306/306` PASS, `98` vs `98`, `DIFF=0`.
- `fsgap 6/6`: ALL `OK`, `diff=0.000`, `max=0.000`.
- `comp 4/4`: ALL `OK`, `self=0.000`, `cross=0.000`, `max=0.000`.
- `gpu ok=True wedged=False degraded=False`.

## 8-Run ABBA Paired Results (4 rounds x fwd+rev, 15 reps/run, real p95 over medians)
- `gta_9d639883`: `0.4942 -> 0.4886 ms` (`-1.13%`, paired `-1.14%`, p95 `+2.55%`, `5/8` wins, `diff=0.000`)
- `gta_69766da9`: `0.2534 -> 0.2528 ms` (`-0.24%`, paired `+0.24%`, p95 `-0.94%`, `3/8` wins, `diff=0.000`)
- `w3_c6dad1f2`: `11.8669 -> 11.8911 ms` (`+0.20%`, paired `-0.53%`, p95 `+1.36%`, `5/8` wins, `diff=0.000`)
- `w3_36fb854d`: `0.4573 -> 0.4589 ms` (`+0.35%`, paired `-1.05%`, p95 `+11.67%`, `5/8` wins, `diff=0.000`)
- `gta_4c5f88f7`: `0.2504 -> 0.2506 ms` (`+0.08%`, paired `-0.64%`, p95 `+0.12%`, `5/8` wins, `diff=0.000`)
- `doom_18fc461d`: `4.0496 -> 4.0509 ms` (`+0.03%`, paired `+0.11%`, p95 `+0.79%`, `1/8` wins, `diff=0.000`)
- `gta_697e3785` (control): `0.4044 -> 0.4020 ms` (`-0.62%`, paired `+3.28%`, p95 `+1.41%`, `3/8` wins, `diff=0.000`)
- Note: `0x70244810` `FFRC` Gate-0 probe deferred (device locked by unrelated lease); `#634` gate remains `0x71244812`.
