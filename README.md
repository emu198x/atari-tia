# atari-tia

The Atari TIA (Television Interface Adaptor), the video and sound chip of the
Atari 2600, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-atari-tia`](https://github.com/emu198x/atari-tia/tree/main/crates/emu198x-atari-tia) | [crates.io](https://crates.io/crates/emu198x-atari-tia) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari 2600 uses it, and so does the Atari 7800.

## What it models

The TIA has no frame buffer. It draws one colour clock at a time and the CPU
races the beam to change its registers. The crate follows that: you tick it
once per colour clock and it renders as it goes.

- **Timing:** 228 colour clocks a line, 68 of them horizontal blank, and 262
  (NTSC) or 312 (PAL) lines a frame. Frame sync follows VSYNC.
- **Objects:** the playfield, two players, two missiles and the ball, with
  NUSIZ copies and widths, reflection, vertical delay and priority.
- **Positioning:** the RESP strobes with their pipeline delay, and HMOVE
  with its comb and the late-HMOVE behaviour.
- **Collisions:** the 15 collision latches.
- **Audio:** two channels, each a pair of polynomial counters divided by AUDF
  and scaled by AUDV, producing two samples a line.
- **Inputs:** the paddle inputs, digital levels on INPT0-3, and the fire
  buttons on INPT4 and INPT5.
- **Palettes:** a 128-entry NTSC and PAL palette.

The crate exposes its state and owns no bus. The machine ticks it, writes
and reads its registers, and takes the framebuffer and the audio samples.

It has an NTSC and a PAL region. The source also carries three HMOVE
behaviours that it says belong to particular TIA revisions (for example the
bug some Jr. models show with the Cool Aid Man). They are off by default,
which the source calls the canonical baseline, and `set_hmove_quirks` turns
them on. Choosing a revision is left to the machine. The source does not say
which revision the baseline matches, and I have not checked.

## Using it

```rust
use emu198x_atari_tia::{Tia, TiaRegion, CLOCKS_PER_LINE};

let mut tia = Tia::new(TiaRegion::Ntsc);
tia.write(0x01, 0x00); // VBLANK off
tia.write(0x09, 0x88); // COLUBK

for _ in 0..262 {
    for _ in 0..CLOCKS_PER_LINE {
        tia.tick();
    }
}

let audio = tia.take_audio_samples();
let pixels = tia.framebuffer();
println!("{} pixels, {} audio samples", pixels.len(), audio.len());
```

The [API documentation](https://docs.rs/emu198x-atari-tia) is on docs.rs.

## How it is checked

The tests are unit tests in
[`lib.rs`](https://github.com/emu198x/atari-tia/blob/main/crates/emu198x-atari-tia/src/lib.rs)
and
[`audio.rs`](https://github.com/emu198x/atari-tia/blob/main/crates/emu198x-atari-tia/src/audio.rs),
and a frame oracle in
[`tests/tia_oracle.rs`](https://github.com/emu198x/atari-tia/blob/main/crates/emu198x-atari-tia/tests/tia_oracle.rs).
Stella is an emulator, so a check against it is a check against another
implementation, not against hardware.

| Area | Checked against |
|---|---|
| Frame oracle: background, a player placed with RESP0, and the HMOVE comb | Golden PNGs that the crate itself rendered. The test file says to verify a new frame against Stella before blessing it; it does not record that the current goldens were checked that way |
| HM register direction (a positive nybble moves left) | "Stella / real hardware", as the test comment puts it |
| Audio channels | The code says it is ported from Stella's audio classes; no test names a source |
| Late HMOVE, the starfield effect and the HMOVE quirks | The tests pin the engine's own behaviour; they say the exact pixels still want a Stella 7.0 cross-check |
| Palettes | Derived from Stella's NTSC and PAL palettes |
| Everything else | No source is named |

No test here compares the crate with a recording from a real Atari.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aatari-tia),
where this chip's issues carry the `chip:atari-tia` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **The RESP pipeline delay.** The code uses 5 colour clocks, "commonly
  described" that way in a reference it names. It says the exact value in
  horizontal blank or under an active HMOVE is finer-grained and "left
  approximate".
- **HMOVE direction.** The prose reference table says a positive HM nybble
  moves an object right. The code follows Stella and "real hardware" and moves
  it left, and the test comment calls the table inverted.
- **Late HMOVE and the starfield effect.** The tests pin what the engine does.
  Their comments say the exact pixels still want a Stella 7.0 cross-check.
- **The HMOVE revision quirks.** Which revision of the chip each belongs to is
  not recorded.
- **Frame length.** Lines per frame (262 and 312) are marked "approximate",
  because software controls them on real hardware.
- **Audio mixing.** The module header lists it with the HMOVE quirks as work
  still to refine.

## Not modelled

Nothing is recorded as deliberately left out. The module header says the
first port kept the pixel-level model it came from, and that cycle-perfect
work on HMOVE quirks, RESP and starfield collision edge cases, and audio
mixing is "in the accuracy backlog". I found no open issue for that backlog.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Atari model and its TIA revision, include
the program or register sequence, and say what real hardware does and how
you know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/atari-tia/blob/main/crates/emu198x-atari-tia/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
