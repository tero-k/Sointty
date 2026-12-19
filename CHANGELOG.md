# Changelog

These are retrospectively named development milestones based on dated commits.
They are not tagged or published releases, and the 0.1.x numbers were not the
manifest versions at those dates; they exist to summarize how the project
evolved toward the current build. `0.2.0` is the current manifest version;
later changes are listed under `Unreleased`.

## Unreleased

### 2026-12-19

- Raise direct dependency requirements: `alsa` 0.12.1 to 0.12.2, `windows`
  0.62.2 to 0.101.0, `serde` 1.0.229 to 1.0.230, `lofty` 0.25.5 to 0.26.0,
  `rusqlite` 0.43.0 to 0.44.0, and `rand` 0.10.4 to 0.10.5.
- Refresh compatible locked dependencies, replacing the yanked `serde`,
  `serde_core`, and `serde_derive` 1.0.229 and `pin-project-lite` 0.2.18
  releases.
- Adapt WASAPI device-friendly-name conversion to the explicit `BSTR` display
  adapter required by `windows` 0.101.

### 2026-11-28

- Raise direct dependency requirements: `rtrb` 0.4.0 to 0.4.1, `windows`
  0.62 to 0.62.2, `toml` 1.1.6 to 1.2.3, `lofty` 0.25.4 to 0.25.5,
  `block2` 0.6 to 0.6.2, `ffmpeg-next` 9.0.0 to 9.1.0, and `rand` 0.10 to
  0.10.4.
- Update 23 compatible locked packages:
  - `allocator-api2` 0.2.21 to 0.2.22, `anyhow` 1.0.104 to 1.0.105, `cc`
    1.11.2 to 1.12.0, `crc32fast` 1.5.5 to 1.5.6, and `find-msvc-tools`
    0.1.15 to 0.1.16.
  - `hashbrown` 0.17.1 to 0.17.2, `litrs` 1.0.1 to 1.1.0, `nix` 0.31.3 to
    0.31.4, `opusic-sys` 0.7.7 to 0.7.8, and `pin-project-lite` 0.2.17 to
    0.2.18.
  - `pest`, `pest_derive`, `pest_generator`, and `pest_meta` 2.9.6 to 2.9.7.
  - `regex` 1.13.1 to 1.13.2, `regex-automata` 0.4.18 to 0.4.19, and
    `regex-syntax` 0.8.11 to 0.8.12.
  - `smallvec` 1.16.5 to 1.16.6, `toml` 1.2.1 to 1.2.3, `toml_parser`
    1.1.5 to 1.1.7, `ucd-trie` 0.1.7 to 0.1.8, `uuid` 1.29.2 to 1.29.3,
    and `zlib-rs` 0.6.8 to 0.6.9.
- Remove the unused `atomic` 0.6.1 lockfile entry, the `objc2-foundation`
  workspace dependency, and the unused workspace `repository` field.

## 0.2.0 (2026-10-18, current build)

- Refresh 54 locked Rust packages to the latest releases compatible with the
  existing workspace requirements and Rust 1.98.1.
- Fix search freezing the whole app on broad queries: the search worker
  indexes whole drives, so short queries matched tens of thousands of
  entries and the UI spent all its time draining and re-sorting results.
  The UI now drains worker events in bounded ticks and re-sorts once per
  pass, results are capped to the best 2048 ranks, keystroke queries are
  coalesced so only the newest runs, and the index is kept across search
  opens instead of being rebuilt every time.

- Rebuilt the terminal UI as three screens switched with `1`/`2`/`3`: Library
  (file browser, queue, and Now playing panel), Playlists, and Settings.
- Context-sensitive key guide at the bottom of every screen, with `?` for the
  full key list.
- Search across library scopes with play, queue, playlist, and open-folder
  actions.
- Responsive layouts that adapt to terminal width, plus display titles and
  presentation metadata for tidier track rows.
- Pending-queue control commands in the player control plane.
- Fix pause: `space` pauses and resumes the current track in place instead
  of stopping it and advancing the queue to the next track.
- Fix shifted shortcuts: `Shift+A` (queue album), `Shift+Q` (queue playlist
  selection), `?` (full key list), and `Y`/`N` quit answers now register,
  where previously only Caps Lock produced them.
- Show the playback keys (`space`, `s`, `n`, `←`/`→`, `r`) on a dedicated
  footer row below the context key guide.

## 0.1.4 (2026-10-17)

- Redraw the TUI on terminal resize, following the October screenshot and
  documentation refresh.

## 0.1.3 (2026-10-03)

- macOS Core Audio Integer Mode negotiation: non-mixable integer stream
  formats are preferred for the hardware and IOProc sides under hog mode.
- Verified bit-perfect playback on an iFi ZEN DAC V2, including the float
  IOProc fallback path via the integer-to-F32 opt-in.

## 0.1.2 (2026-09-28)

- Recover the exact source encoding of FLAC streams widened into S32
  containers.
- Read Core Audio physical formats as ranged descriptions and re-verify the
  format after buffer-size changes; match S24 streams into 32-bit slots.
- Add the opt-in integer-to-F32 conversion for float-only endpoints.

## 0.1.1 (2026-09-27)

- Windows: fix F32 compatibility opt-in and WASAPI push-mode clicks on
  drivers that force whole-buffer periods.
- Add persistent named playlists, the locations view for drives and network
  shares, and queue controls.

## 0.1.0 (2026-09-26)

- Initial player: terminal UI, Symphonia-based decoding, and direct ALSA,
  WASAPI, and Core Audio backends.
- Bit-perfect fidelity contract: no resampling or mixing, failures typed
  instead of silent conversions.
