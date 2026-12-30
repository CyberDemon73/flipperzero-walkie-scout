# Walkie Scout: developer notes

A Flipper Zero app that listens to UHF FM walkie-talkies, scans, records, and sends recordings, call beeps or
Morse code on 434 MHz.

- `README.md`: GitHub front page.
- `docs/GUIDE.md`: full reference for users and developers.
- `docs/changelog.md`: changes per version, in the format the Flipper app catalog asks for.
- This file: project state, rules and test plan. Keep all four in step.
- Repo: `flipperzero-walkie-scout`. The app was called Walkie Radio before 2026-12-30.

## Rules

- **Sending stays inside 434.04-434.79 MHz.** Do not rely on the firmware for regional limits:
  `channel_can_send()` is the only guard, and `send_start()` in `radio.c` is the only place that transmits.
  The app is designed for low-power, licence-free use: up to 10 mW, 25 kHz wide, less than 1 minute at a time,
  after checking that the channel is free. It does this with a busy check and a 50 s limit.
  Do not widen the band, raise the power or remove the checks.
- The factory channels CH1-CH15 (450-463 MHz) are listen-only.
- Test only with your own radios, and check the radio rules of your country.
- Ask before updating the Flipper's firmware, closing programs, or installing software or drivers.
- Public files name no walkie-talkie brand or model. Write "test radio" or "16-channel UHF walkie-talkie".

## Environment

| Item | Value |
|---|---|
| Firmware | Momentum `mntm-012` |
| SDK | uFBT 0.2.4.3 with the `mntm-012` SDK, API 87.1 |
| Test radio | 16-channel UHF walkie-talkie, 1-5 W, factory channels |

## Build and install

    ufbt update --index-url=https://up.momentum-fw.dev/firmware/directory.json --channel=release
    ufbt            # builds dist/walkie_scout.fap
    ufbt launch     # installs and starts the app, does not refresh dist/

- The SDK must match the firmware on the Flipper. A plain `ufbt update` goes back to the official SDK.
- If the Flipper reports an API mismatch, the SDK and firmware versions differ.
- qFlipper locks the serial port. Close it before `ufbt launch` or `ufbt cli`.
- `ufbt cli` opens the device console, and `log` there shows messages (tag `WalkieScout`).

## Project layout

| Path | Purpose |
|---|---|
| `walkie_scout.c` | Menus, screens, settings, 50 ms tick that drives squelch, scan and time limits |
| `radio.c` | CC1101 receive, tuning, record and send |
| `channels.c` | Built-in channels, `channels.txt` parser, send band check |
| `audio.c` | Reads the radio pin and drives the buzzer from its timer, 64 kHz interrupt |
| `voice.c` | Speech filter, CTCSS tone search and removal, gate, automatic volume, on/off signal for recordings |
| `tones.c` | Beep and Morse generator, called from an interrupt |
| `tests/test_logic.c` | PC tests, build command at the top of the file |
| `docs/images/` | Banner, icons, screens, demo and social card for `README.md` |
| `recordings/` | Voice recordings from testing. Private, ignored by git |

The pictures in `docs/images/screens/` and `demo.gif` were drawn on a PC with a Python copy of `radio_draw()` and of the
`mntm-012` menu code, using the fonts from the firmware image. Redraw or capture them again when a screen
changes.

On the SD card:

| Path | Content |
|---|---|
| `subghz/walkie_scout.sub` | Latest recording, used by Replay |
| `subghz/walkie_scout/recording*.sub` | Earlier recordings |
| `apps_data/walkie_scout/channels.txt` | Custom channels |
| `apps_data/walkie_scout/settings.bin` | Settings |

## Status (2026-12-30)

Next step: get another radio to hear what the Flipper sends (test plan, steps 6 and 7). This needs a
programming cable for the test radio, a walkie-talkie with a keypad, or a second Flipper.

### Verified

Build:
- Builds for `mntm-012` with no errors or warnings. An earlier version also built with `-Wall -Wextra -Werror`
  against Unleashed `unlshd-098` (API 88.39, GCC 13), and every firmware function it used is exported by
  official 1.5.1.
- `tests/test_logic.c` passed on a PC: channel parsing, send limits, Morse timing.

On the Flipper with the test radio:
- The app installs and starts. Free memory is the same after five open and close rounds.
- Listen on CH1: counting was understandable. Narrow was clearer than Voice, so it is the default.
- Auto-scan stops on CH1, CH2, CH3, CH4 and CH7, at -24 to -37 dBm and 18 dB or more above any other channel.
  A nearby radio opens the squelch on many channels, so `scan_settle()` compares them all.
- Record: files from CH1 and CH3 are valid, and words stand clear of the noise when measured.
- Tuning: locks at -4400 Hz with 49-51% balance on CH1. After the rewrite (halving, then lock) it held for
  10 s of speech on CH3 without a hop, and recordings of 9 s (CH3) and 8 s (CH1) had no hops or overruns.
- CTCSS: 69.3 Hz found on CH1 in 31 ms. CH3 has no tone. In a Python copy of the filter, the CH1 pauses fell
  from 0.36 to 0.01 and speech stayed the same.
- A new recording moves the last one to `subghz/walkie_scout/`, same size.

What the first recording showed (CH6, Wide), and why the sound path was rewritten: 80% balance instead of
50%, a 126 Hz hum, a 6.3 kHz whistle, and 12 `Overrun buffer` messages at 2970 pulses/s. It is now about 1250.

Other firmware: all 139 functions and variables the app uses exist with the same signatures in official 1.5.1,
Unleashed `unlshd-098` and RogueMaster `RM1230-0208`. Checked against their `api_symbols.csv`, not run.

### Not verified

- The app under its new name on the Flipper. It builds, but was not installed since the rename. Old recordings
  and settings stay under the old names (`subghz/walkie_radio*`, `apps_data/walkie_radio/`), and the old app
  stays installed until it is deleted by hand.
- **Whether any radio hears what is sent.** Replay transmitted several times, but the test radio was on a
  factory channel (462 MHz). Sending now also uses the tuning offset (`send_hz`, checked against the send
  band). Nothing has been sent since that change.
- How the tone removal and the gate sound on the Flipper, and a full recording made with them. The gate could
  cut off quiet speech.
- The tuning search starting from zero or with a different radio: only simulated in Python.
- The tuning on channels other than CH1 and CH3.
- Auto-scan on CH8 and CH14: reported as matching, but the log has no stop on either.
- Custom channels on the device, deletion of an empty recording, squelch levels and scan speed.
- `voice.c` and `audio.c` have no PC tests. `tests/test_logic.c` was not rerun on the latest version, because
  the PC has no `gcc`.

## Test plan

1. The app opens, menus work, Back exits cleanly. Repeat five times and check free memory with `free`.
2. Listen: hold the talk button on the test radio about 2 m away, on the same channel, and talk loudly. The
   signal bar rises, the LED turns green, and the buzzer plays rough speech.
3. Compare Settings > Filter. Narrow (default) and Voice are 58 kHz with automatic tuning. Wide is the
   firmware's FM238 preset. In Settings > Sound, Clear is the app's filter and Raw the chip's plain output.
4. Auto-scan stops on the channel being used, not on a neighbour.
5. Record 5 s, then check that `subghz/walkie_scout.sub` exists and contains `RAW_Data`.
6. With CHIRP, save a backup of the test radio, then set CH15 to 434.100 MHz, no tone, narrow FM, Duplex
   "off". The app sends no tone, and Duplex "off" stops the 1-5 W radio from sending in a 10 mW band. The
   guide describes an untried way to use the Flipper as the cable. Measure the voltage first.
7. Send > Call beep on S1, then Text as Morse, then Replay recording. The other radio plays each one.

## Troubleshooting

- Speech suddenly bad: check that Settings > Sound is Clear. Raw turns off the filter and the tuning. While
  listening, the log shows filter, sound, offset and signal strength every 3 s.
- "Channel busy" all the time: 434 MHz is crowded in cities. Try S2-S4 before changing `BUSY_RSSI_DBM` in
  `radio.c`.
- Replay stutters: the SD card may be slow. Look for `Storage is slow` in the log.
- Harsh speech is a hardware limit: the radio chip gives 1-bit audio.
- Channel 16 (469.950 MHz) is left out because it is above the CC1101's rated 464 MHz.
