# Changelog

All notable changes to `musicxml` (`Blood-Libs/musicxml`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **W3C MusicXML 4.0 Data Model & Primitives (`types.blood`, `error.blood`):**
  - Musical enums and value types: `Step`, `Pitch` (tenths-of-semitone `alter`, `to_midi_note()`, `from_midi_note()`), `NoteType` (all 14 `maxima`..`1024th`), `Accidental`, `ClefSign`, `KeyMode`, `StemDirection`, `BarStyle`, `BarlineLocation`, `RepeatDirection`, `DynamicMark` (all 27 markings), and `HarmonyKind`.
  - Complete `ScorePartwise` and `ScoreTimewise` models: `Identification`, `ScorePart` (MIDI channel/program), `Part`, `Measure` with timeline-ordered `MeasureItem` (`MeasureAttributes`, `Note`, `Backup`, `Forward`, `Direction` with `Metronome`/`DynamicMark`/words, `Barline`, `Harmony`), `ScoreSummary`, `MusicXmlLimits`, and `MusicXmlError`.
- **SIMD DOM-less XML Scanner & DOM Parser (`parser.blood`):**
  - Direct `[u8]` XML scanner built on `std.bytes.find_byte`, `find_byte2`, and `find_byte3`, supporting UTF-8 BOM, XML declarations/PIs, comments, CDATA, entity/numeric char-ref decoding, and external MusicXML `<!DOCTYPE ... PUBLIC ...>` headers while unconditionally rejecting `<!ENTITY` and internal DTD subsets.
  - `parse_score_partwise`, `parse_score_partwise_str`, `parse_score_partwise_with_limits`, `parse_score_timewise`, `parse_score_timewise_str`, and `parse_score_timewise_with_limits` with transparent partwise ↔ timewise conversion.
- **Strictly Zero-Allocation Streaming Scanner (`stream.blood`):**
  - Pull-based `MusicXmlStream` emitting cache-line-compact `@derive(Copy)` events (`MusicXmlEvent`, 48-byte `NoteView`, 48-byte `ScorePartView`), plus `fold_score_stream` and `scan_score_summary` — all proven under `@budget(max_heap_allocs: 0)`.
- **Canonical Writer & Score Transforms (`writer.blood`):**
  - `MusicXmlWriter`, `WriteOptions`, `to_xml`, `to_xml_pretty`, `timewise_to_xml`, `timewise_to_xml_pretty`, `partwise_to_timewise`, `timewise_to_partwise`, `transpose_pitch`, and `transpose_semitones`.
- **Verification Suite (`musicxml_tests.blood`, `property_tests.blood`):**
  - 59 tests passing on the Blood BIR VM (`failed=0`, `refused=0`, `0 lint findings`), including piano 2-staff and string quartet scores, all keys/modes/clefs/note types/dynamics, XXE & defensive limits, `@budget(max_heap_allocs: 0)` proofs on >60 KiB scores, `std.Tape` property round-trip and transposition tests, and zero-trap fuzz tests.
