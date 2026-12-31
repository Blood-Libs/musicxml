# `musicxml`

<!-- blood-libs:install:start -->
> **Install (Blood `v0.0.26`):** `blood pkg add github:Blood-Libs/musicxml@v0.1.0 --name musicxml` · Pure Blood (`caps: []`, `0 unsafe`, native + freestanding `wasm32-unknown-unknown`).
<!-- blood-libs:install:end -->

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

## License

MIT — see [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
