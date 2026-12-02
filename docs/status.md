# Status

2026-12-02. **The ladder passes: all four rungs, every seeded fault.** gameboy-rust uses this
crate.

Reference: gb-apu-python `a98fb948197451c3abcfdb0e4bebf756c0081482` (`scripts/fetch_gbapupython.sh`):
`e5aeb5f` (the tree that was `b8cab61` before gb-apu-python's history rewrite of 2026-11-21: DMG,
CGB and AGB rows, odd-T hold in `run()`) plus the AGB row's clean-room rewrite (`agb.py`; merged
into gb-apu-python main as `98d785a`). `b8cab61` is no longer on any branch of gb-apu-python; it
is named below only as history. The ladder was run on 2026-12-02 at `bdf9acb`'s sources with the
fault script of `755c9f8`, on Linux x86_64, rustc 1.93.1, the reference on PyPy, CPUs 24-31
(`nice taskset -c 24-31`), logs in `external/gate-2026-12-02/` (not committed).

| Rung | What | Result (2026-12-02) | Command |
| --- | --- | --- | --- |
| 1 | Every test in gb-apu-python's `tests/test_apu.py`, transcribed (`tests/apu.rs`; parametrized cases folded into loops) | 21 of 21 test functions pass | `scripts/rung1.sh` |
| 2 | Register-stream lockstep: 192 seeded scripts (64 per row), random and scripted writes, reads, ticks, `run()` by odd amounts, sequencer edges from a modelled DIV, power cycles, CGB double speed; both cores' traces (every read, PCM read, the outputs a host reads, `capture_state()`, every sample) compared byte for byte | 192 of 192 identical: 401,476 reads, 10,840,728 sample values, 720,993 trace lines (the reference's traces regenerated from `a98fb94`; the old ones moved to `external/old/lockstep-2026-11-25`) | `scripts/rung2.sh [count] [seed] [steps]` |
| 3 | The 94 board streams (`tests/streams/`, the reference's at the pin, checked by the script) replayed: every read, PCM read and post-step output as the board saw them, and the samples' SHA-256 | 94 of 94 identical | `scripts/rung3.sh` |
| 4 | The 31 seeded faults of gb-apu-python's `scripts/mutation.py` (the AGB ten from `a98fb94`), the same rules broken in `src/lib.rs` and `src/agb.rs` (`scripts/seeded_faults.py`) | **31 of 31 caught**, no equivalent mutant. Rung 2 alone catches all 31; rung 3 catches 19 (not the ten AGB faults, the 7-bit taps or the odd-T hold, which the board streams never exercise); rung 1 catches 18 | `scripts/rung4.sh` (`JOBS=4`) |

`cargo test --release` is rungs 1 and 3 and needs nothing else; CI runs it with `cargo fmt
--check` and `cargo clippy -D warnings`. Rungs 2 and 4 need the reference:
`scripts/fetch_gbapupython.sh` clones it at the pin into `external/` (PyPy is used when found;
`PYTHON=` overrides, `JOBS=` sets the parallelism, default 8).

Also on 2026-12-02: `cargo test --release --features serde` 22 + 2 pass; `cargo fmt --check`
clean; clippy from the rustup stable toolchain (0.1.99, rustc 1.99.1; run it with that
toolchain's `bin/` first on `PATH` and `RUSTC` set, or the machine's rustc 1.93.1 builds the
dependencies) `--release --all-targets [--features serde] -- -D warnings` clean.

**Seeded faults get fresh file times once they hold a target** (`755c9f8`). Each fault's copy
shares one of `JOBS` cargo target directories; the copies were made with fresh times
(`cd8cb90`), but a copy then waited for a target, and another copy's build there could be newer
than its files, so cargo could reuse that build. The script now stamps every file of a copy after
it takes its target (sn76489-rust's and ym2612-rust's pattern). The rerun's counts equal the
2026-11-12 run's on the twenty faults the AGB rewrite did not touch, except "wave period at
1 MHz": now caught by rung 1 too and different on all 192 scripts (on 2026-11-12: rungs 2 and 3,
128 different). The 2026-11-25 eleven-fault run kept no per-fault log, so when this changed is not
recorded; the AGB row's rewrite (its scripts and tests now reach the wave period) is the likely
cause, not checked.

## The AGB row's clean-room rewrite (2026-11-25, branch `cleanroom-agb-wave`)

Reference repinned to gb-apu-python `a98fb94` (local branch `cleanroom-agb-wave`: b8cab61's tree
plus `agb.py`); `src/agb.rs` transcribes it (docs/provenance.md). Run on Linux x86_64, rustc
1.93.1, the reference on PyPy, `JOBS=2`: rung 1 21 of 21; rung 2 192 of 192 identical (401,476
reads, 10,840,728 sample values) and seed 2 96 of 96 (483,931 reads, 12,466,164 samples); rung 3
94 of 94; `cargo test --release --features serde` 22 + 2 pass; `cargo fmt --check` and `cargo
clippy --release --all-targets [--features serde] -- -D warnings` clean. Rung 4 was run for the
eleven faults the rewrite touches (`scripts/seeded_faults.py --jobs 1 AGB "wave period"`): 11 of
11 caught (the ten AGB ones by rungs 1 and 2, 128 of 192 scripts identical, i.e. every AGB script
differs); the other twenty were not rerun.

## gb-apu-python f0a7f48 and b8cab61 (history: checked 2026-11-12)

gameboy-python pins gb-apu-python `f0a7f48` (`d4393c6` since the history rewrite); this crate transcribed `b8cab61`, now `a98fb94`, whose DMG and CGB rows are `b8cab61`'s. The two differ
only by the AGB row and the odd-T hold, which a board ticking even T never reaches. Checked
against `git diff f0a7f48 b8cab61 -- src`: **true**. The other changes are
refactors with the same results on the DMG and CGB rows: `READ_MASKS` is chosen per row (the DMG
and CGB keep the same table), and `wave_output()` became `(buffer * quarters) >> 2` with quarters
(0, 4, 2, 1), which equals the old `0` / `buffer >> 0, 1, 2` for every digit. A board that calls
`tick()` with even T, or `run()` with even T, never holds a T.

## Suspected errors in gb-apu-python

None found: no case where the reference looked wrong. Observations only (not changed, not
errors in the contract's domain):

- Addresses outside $FF10-$FF3F: Python indexes from the end of its register array (below $FF10)
  or raises (above $FF3F). Here they read $FF and writes are ignored. No host passes them.
- `write()` values above $FF: Python's `bytearray` raises; the Rust API takes a `u8`.

## The API a board uses

Crate `gb_apu` (package `gb-apu-rust`; `gb-apu-rust = { path = "../gb-apu-rust" }`, then
`use gb_apu::...`). The library has no dependencies. The names are gb-apu-python's
(`docs/contract.md` of the reference is the contract):

```rust
use gb_apu::{APU, Model, DMG, CGB, AGB, MODELS, model, APUState};
use gb_apu::{NR10, NR11, /* ... */ NR52, WAVE_RAM};      // u16 Game Boy addresses

let mut apu = APU::new(44100, CGB);   // APU(sample_rate, model); APU::default() = 44,100 Hz DMG
apu.skip_boot();                      // the boot ROM's hand-off state

// the clock
apu.tick(4);                          // tick(t: u32): t T-cycles, even (4 per M-cycle, 2 in double speed)
apu.run(70224);                       // run(t: u64): any t, in 4-T steps; an odd T is held

// the frame sequencer (the host's: DIV bit 12 falling / rising, bit 13 in double speed)
apu.frame_clock_high = true;          // the clock's level, set before an NR52 write
apu.frame_tick();
apu.secondary_tick();

// registers
apu.write(NR52, 0x80);                // write(address: u16, value: u8), $FF10-$FF26 and $FF30-$FF3F
let v: u8 = apu.read(NR52);           // unused addresses read $FF
let pcm12: u8 = apu.pcm(0);           // pcm(pair: usize): PCM12 (0) / PCM34 (1), CGB $FF76/$FF77

// outputs
let d: [u8; 4] = apu.digital();       // each channel's DAC input, 0-15
let on: [bool; 4] = apu.dacs();
let (nr50, nr51) = (apu.nr50(), apu.nr51());
let ch: [bool; 4] = apu.channel_on(); // Python's channel_on property
let vols: [i64; 3] = apu.volumes();   // CH1, CH2, CH4 envelopes
let (digit, q) = (apu.wave_digit(), apu.wave_quarters());
let loud: bool = apu.audible();
apu.capture = true;                   // then, at sample_rate:
let samples: Vec<i16> = apu.take_samples();  // interleaved stereo since the last call

// state
let s: APUState = apu.capture_state(); // model, t, power, registers, wave_ram, divider,
                                       // enabled, lengths, volumes, digital; PartialEq + Clone
```

Python properties are methods here (`channel_on()`, `nr50()`, `nr51()`); `frame_clock_high`,
`capture`, `sample_rate`, `t` and the channels (`ch1`-`ch4`, with their Python field names) are
public fields, as they are public attributes in Python. Everything else on `APU` is internal, as
in the reference.

**Save states** (the `serde` feature; gb-apu-python has none): `APU` derives
`Serialize`/`Deserialize` over every field, internal ones included, with `Model` saved by its
name and the AGB's wave banks (`agb::WaveBanks`, since the 2026-11-25 clean-room rewrite) as
they are; `read_masks` became a method so nothing
`'static` is stored. `tests/board_streams.rs` replays all 94 streams a second time through a
bincode round trip half way (94 of 94 identical; leaving the noise LFSR out of the state fails
3 of them), and `tests/apu.rs` restores an AGB playing 64 digits. `capture_state()` remains a
comparison snapshot. Provisional (2026-11-13): the format is serde's, so a field change changes
it; a host should version its own states.

## Open

- Speed is not measured; correct, not fast (a `-fast` fork is the place).
- The wasm32 build is untried (the target is not installed locally); the library is plain
  `std` with no dependencies.
