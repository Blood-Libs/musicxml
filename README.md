# `musicxml`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/musicxml/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/musicxml/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/musicxml@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/musicxml/](https://blood-libs.github.io/musicxml/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Media, Audio & Layout

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.345 ms | 1.802 ms | **Blood 5.23× faster** |
| WASM32 `Oz` gz | 24.2 KiB | 322.6 KiB | -92% |
| Native ELF / RSS | 222.0 KiB / 1860 KiB | 1998.4 KiB / 11596 KiB | -89% ELF |
| LLVM Tests | 59/59 passed (1.32s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood (`v0.0.26`) codec, streaming analyzer, and writer for **W3C MusicXML 4.0**
(`score-partwise` and `score-timewise`) digital sheet music interchange.

- **Zero capabilities (`caps: []`)** — zero I/O, zero `unsafe`, zero `extern service`, zero external dependencies (uses only Blood `std`).
- **Portable everywhere** — runs identically on native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- **Zero-allocation SIMD streaming scanner (`@budget(max_heap_allocs: 0)`)** — `MusicXmlStream`, cache-line-compact `@derive(Copy)` views (`NoteView`, `ScorePartView`, `MusicXmlEvent`), `scan_score_summary`, and `fold_score_stream` scan complete orchestral scores directly over `[u8]` via `std.bytes.find_byte`, `find_byte2`, and `find_byte3` with **0 heap allocations**.
- **Complete W3C MusicXML 4.0 core model** — multi-part & multi-staff scores, `<work-title>`, `<movement-title>`, `<identification>`, `<part-list>` (`<score-part>` with MIDI channel/program), `<attributes>` (`divisions`, `key` fifths -7..+7 & all 10 modes, `time` incl. compound meters, `staves`, `clef` `G`/`F`/`C`/`percussion`/`TAB`/`jianpu`/`none` + octave change), `<note>` (`pitch` with tenths-of-semitone microtonal `alter` & `to_midi_note()`, `rest`, `chord`, `grace`, `unpitched`, `duration`, `voice`, all 14 `NoteType`s, `dot`, `accidental`, tuplets `time-modification`, `staff`, `stem`, `tie`, `lyric`), `<backup>`, `<forward>`, `<direction>` (`metronome`, all 27 `DynamicMark`s, `words`), `<barline>` (all 11 styles & repeats), and `<harmony>`.
- **Canonical Writer & Musical Transforms** — `MusicXmlWriter`, `to_xml`, `to_xml_pretty`, `timewise_to_xml`, lossless `partwise_to_timewise` / `timewise_to_partwise`, and chromatic `transpose_semitones`.
- **Security-first XML parsing** — safely skips external MusicXML `<!DOCTYPE ... PUBLIC ...>` headers while unconditionally rejecting `<!ENTITY` and internal DTD subsets (`[...]`) against XXE/billion-laughs, plus `MusicXmlLimits` (`max_input_bytes`, `max_depth`, `max_parts`, `max_measures`, `max_notes`, `max_attrs_per_tag`).

## Feature & Parity Matrix vs `musicxml 1.1.2`

| Feature | `musicxml` (Blood `v0.1.0`) | `musicxml` (Rust `1.1.2`) | Notes |
|---|---|---|---|
| `<score-partwise>` & `<score-timewise>` | Full parse, write, & bidirectional conversion | Full parse, write, & bidirectional conversion | Both accept either root and auto-convert |
| Score header & metadata | `version`, `work-title`, `movement-title`, `identification` (`creator`, `rights`, `software`, `encoding-date`), `part-list` (`score-part`, `midi-channel`, `midi-program`) | Complete XSD header elements | ISO `YYYY-MM-DD` validated without regex |
| `<attributes>` | `divisions`, `key` (`fifths` -7..+7, all 10 modes), `time` (`beats`/`beat-type`), `staves`, `clef` (`G`/`F`/`C`/`percussion`/`TAB`/`jianpu`/`none`, `line`, `clef-octave-change`) | Complete XSD `<attributes>` | Arbitrary count per measure in DOM & stream |
| `<note>` & pitch primitives | `Pitch` (`step`, tenths-of-semitone `alter`, `octave`, `to_midi_note()`, `from_midi_note()`), `rest`, `chord`, `grace`, `unpitched`, `duration`, `voice`, all 14 `NoteType`s, `dots`, `accidental`, `time-modification`, `staff`, `stem`, `tie`, `lyric` | Complete XSD `<note>` (`Semitones(i16)`) | Blood also supports microtonal decimal `<alter>` (e.g. `0.5`) |
| Timeline, directions, barlines, harmony | `<backup>`, `<forward>`, `<direction>` (`metronome`, all 27 dynamics, `words`), `<barline>` (11 styles + repeats), `<harmony>` (`root`, `kind`, `bass`) | Complete XSD `<measure>` elements | Exact timeline order preserved via `MeasureItem` |
| Zero-alloc streaming scanner | `MusicXmlStream`, `NoteView`, `ScorePartView`, `scan_score_summary`, `fold_score_stream` (`@budget(max_heap_allocs: 0)`) | DOM-only (`read_score_data_partwise` builds full `XmlElement` + typed AST) | SIMD `find_byte`/`find_byte2`/`find_byte3` |
| Score transforms | `partwise_to_timewise`, `timewise_to_partwise`, `transpose_semitones`, `transpose_pitch` | Partwise ↔ Timewise XML conversion | Preserves MIDI clamping (`C0..G9`) |
| Security & limits | Unconditional `<!ENTITY`/internal-DTD rejection + `MusicXmlLimits` | No depth/note limits | Zero `unsafe`, `caps: []` |
| `.mxl` ZIP container | Plain UTF-8 `.musicxml` (caller decompresses `.mxl` externally) | Built-in `miniz_oxide` `.mxl` unpacker | Keeps `musicxml` zero-dependency |

## Quick Start

```blood
namespace example

pub fn compose_and_transpose() -> musicxml.ScorePartwise fails { musicxml.MusicXmlError } {
    let w: musicxml.MusicXmlWriter = musicxml.MusicXmlWriter.new()
    w.set_work_title("Etude in C Major")
    w.set_composer("A. Composer")

    let p: musicxml.Part = musicxml.Part.new("P1")
    let m: musicxml.Measure = musicxml.Measure.new("1")
    let a: musicxml.MeasureAttributes = musicxml.MeasureAttributes.new()
    a.divisions = .Some(4u32)
    a.keys.push(musicxml.KeySignature { fifths: 0i8, mode: .Some(.Major) })
    a.times.push(musicxml.TimeSignature.new("4", "4"))
    a.clefs.push(musicxml.Clef.new(.G, 2i16))
    m.push_attributes(move a)
    m.push_note(musicxml.Note.pitched(musicxml.Pitch.new(.C, 4u8), 4u32, .Quarter))
    m.push_note(musicxml.Note.pitched(musicxml.Pitch.new(.E, 4u8), 4u32, .Quarter))
    m.push_note(musicxml.Note.pitched(musicxml.Pitch.new(.G, 4u8), 8u32, .Half))
    p.push_measure(move m)
    w.add_part(musicxml.ScorePart.new("P1", "Piano"), move p)

    let xml: str = w.finish_pretty()
    let parsed: musicxml.ScorePartwise = musicxml.parse_score_partwise_str(xml)?
    musicxml.transpose_semitones(mut parsed, 2i32)
    parsed
}

pub fn summarize_zero_alloc(raw_xml: [u8]) -> musicxml.ScoreSummary fails { musicxml.MusicXmlError } {
    musicxml.scan_score_summary(raw_xml, musicxml.MusicXmlLimits.default())?
}
```

## Public API Overview

- **Errors & Limits (`error.blood`):** `MusicXmlError`, `MusicXmlLimits` (`default`), `STREAM_MAX_DEPTH`.
- **Musical Primitives & Model (`types.blood`):** `Step`, `Pitch` (`new`, `with_semitones`, `with_tenths`, `semitones`, `to_midi_note`, `from_midi_note`), `NoteType`, `Accidental`, `ClefSign`, `KeyMode`, `StemDirection`, `BarStyle`, `BarlineLocation`, `RepeatDirection`, `DynamicMark`, `HarmonyKind`, `Creator`, `Identification`, `ScorePart`, `KeySignature`, `TimeSignature`, `Clef`, `MeasureAttributes`, `TimeModification`, `Lyric`, `Note`, `Backup`, `Forward`, `Metronome`, `Direction`, `Barline`, `Harmony`, `MeasureItem`, `Measure`, `Part`, `ScorePartwise`, `TimewisePart`, `TimewiseMeasure`, `ScoreTimewise`, `ScoreSummary`.
- **DOM Parser & SIMD XML Primitives (`parser.blood`):** `parse_score_partwise`, `parse_score_partwise_str`, `parse_score_partwise_with_limits`, `parse_score_timewise`, `parse_score_timewise_str`, `parse_score_timewise_with_limits`, `XmlTagHeader`, `XmlAttrSlice`, `DecodedSegment`, `xml_strip_bom`, `trim_xml_bytes`, `skip_xml_bang`, `next_xml_tag_pos`, `scan_open_tag`, `scan_close_tag`, `next_xml_attr`, `find_xml_attr`, `scan_leaf_element_span`, `skip_xml_element`, `next_decoded_segment`, `decoded_xml_bytes_len`, `decode_xml_to_str`, `parse_u32_bytes`, `parse_positive_u32_bytes`, `parse_i32_bytes`, `parse_alter_tenths_bytes`, `parse_fifths_bytes`, `parse_octave_bytes`, `parse_midi16_bytes`, `parse_midi128_bytes`, `parse_yyyy_mm_dd_bytes`.
- **Zero-Allocation Streaming (`stream.blood`):** `ScorePartView`, `NoteView`, `MusicXmlEvent`, `MusicXmlStream` (`new`, `next`, `total_notes`), `fold_score_stream`, `scan_score_summary`.
- **Writer & Transforms (`writer.blood`):** `WriteOptions`, `MusicXmlWriter`, `write_partwise_into`, `write_timewise_into`, `to_xml`, `to_xml_pretty`, `to_xml_with_options`, `timewise_to_xml`, `timewise_to_xml_pretty`, `partwise_to_timewise`, `timewise_to_partwise`, `transpose_pitch`, `transpose_semitones`, `escape_xml_text_into`, `escape_xml_attr_into`.

## Known Limitations

- Input must be valid UTF-8 (UTF-16 encoded `.musicxml` files and compressed `.mxl` ZIP archives require transcoding or ZIP extraction by the caller prior to parsing, keeping `musicxml` zero-dependency and `caps: []`).
- Engraving-only layout elements (`<defaults>`, `<credit>`, `<print>`, `<beam>`, `<notations>`) are safely validated as well-formed XML and skipped during parsing.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `musicxml` 1.1.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`16639025536525997929`), ABBA interleaving, and `5×` liveness gates. Full harness and all 270 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 264-musicxml Benchmark Workload (W3C MusicXML 4.0 String Quartet Parser)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.345 ms/call | 1.802 ms/call | **Blood 5.23× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1860 KiB | 11596 KiB | -84% |
| **Native ELF binary** (stripped release) | 222.0 KiB | 1998.4 KiB | -89% |
| **Release build time** (cold) | 3.1s | 27.9s | 9.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.492 ms/call | 2.297 ms/call | **Blood 4.67× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 93.4 KiB / **27.9 KiB** | 1336.7 KiB / 398.5 KiB | -93% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 60.2 KiB / **24.2 KiB** | 913.6 KiB / 322.6 KiB | -92% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=59 executed=59 passed=59 failed=0 skipped=0 refused=0` (1.32s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 5.23× faster natively** (`0.345 ms` vs `1.802 ms`) and **Blood is 4.67× faster in WASM32** (-92% `Oz` gz), with `0 unsafe`, `caps: []`, -89% native ELF, and -84% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
