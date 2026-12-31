# NOTICE

`musicxml` (`Blood-Libs/musicxml`) is an independent, clean-room pure-Blood
implementation of the **W3C MusicXML 4.0** (`score-partwise` and `score-timewise`)
digital sheet music interchange format.

## Upstream Reference Studied

- **Project:** `hedgetechllc/musicxml` (crates.io package `musicxml` `1.1.2`)
  - **Repository:** <https://github.com/hedgetechllc/musicxml>
  - **Crates.io `1.1.2` VCS commit SHA studied (`.cargo_vcs_info.json`):** `79271853ae3eb7b6392ef117826484981b3abb71` (`path_in_vcs: "musicxml"`)
  - **Original Author:** Will Hedgecock (`will.hedgecock@gmail.com`) and HedgeTech LLC contributors
  - **Original License:** MIT License (`Copyright (c) 2024 HedgeTech LLC`)

## Specifications Implemented

- **W3C MusicXML 4.0 Final Community Group Report** (W3C Music Notation Community Group —
  <https://www.w3.org/2021/06/musicxml40/>):
  - `<score-partwise>` and `<score-timewise>` roots (`version`), `<work>/<work-title>`,
    `<movement-title>`, `<identification>` (`<creator>`, `<rights>`, `<encoding>` with
    `<software>` and `<encoding-date>`), `<part-list>` (`<score-part>`, `<part-name>`,
    `<part-abbreviation>`, `<midi-instrument>` with `<midi-channel>` and `<midi-program>`).
  - `<part>` and `<measure>` (`number`, `width`) containing `<attributes>` (`<divisions>`,
    `<key>` with `<fifths>` -7..+7 and `<mode>`, `<time>` with `<beats>`/`<beat-type>`,
    `<staves>`, `<clef>` with `<sign>`/`<line>`/`<clef-octave-change>`), `<note>`
    (`<pitch>`, `<rest/>`, `<unpitched>`, `<chord/>`, `<grace/>`, `<duration>`, `<voice>`,
    `<type>`, `<dot/>`, `<accidental>`, `<time-modification>`, `<staff>`, `<stem>`,
    `<tie type="start|stop"/>`, `<lyric>`), `<backup>`, `<forward>`, `<direction>`
    (`<metronome>`, `<dynamics>`, `<words>`), `<barline>` (`location`, `<bar-style>`,
    `<repeat>`), and `<harmony>` (`<root>`, `<kind>`, `<bass>`).
- **XML 1.0 (Fifth Edition)** subset: UTF-8 BOM stripping, XML declarations / processing
  instructions, comments, CDATA sections, external MusicXML DTD header skipping with
  unconditional rejection of `<!ENTITY` and internal DTD subsets (XXE defense), and named /
  numeric (`&#...;` / `&#x...;`) character references.

This repository contains no code copied verbatim from upstream Rust sources; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT
License (see [LICENSE](LICENSE)).
