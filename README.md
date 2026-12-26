# BRIV-JP Site

[日本語版 README](README.ja.md) | **English**

![BRIV-JP library preview](assets/briv-library-preview.svg)

[Visit the live site](https://briv-jp.github.io/Site/)

**Small ideas, made usable.**

BRIV-JP is an independent collection of small browser-based tools, learning resources, and creative experiments.

The projects are driven by curiosity: trying an idea, making it work in a browser, and sharing it in case someone else finds it useful.

## Projects

| Project | Description |
|---|---|
| **BRIV Library** | A browser-based library that lists and opens supported files from this repository using the GitHub Contents API. |
| **Drawing Sound** | Draw on a grid or import an image, then hear it as synthesized sound using the Web Audio API. It does not export MIDI files. |
| **Chemistry Study Guide** | A visual study resource covering high-school chemistry topics. |
| **MIDI Visual Experiment** | Load a Standard MIDI file and map notes onto an image-shaped piano roll. The current parser supports Type 0/1 files using PPQN timing; later tempo changes are not applied. |
| **Solo Orchestra Studio (ひとり楽団 Studio)** | A browser-based music studio for creating and arranging music with automatic composition, chord accompaniment, piano-roll editing, MIDI import/export, and MP3 export. Includes a built-in guide for beginners. |

## Solo Orchestra Studio

A browser-based music studio for experimenting with melodies, arranging instruments, and creating original music. It combines beginner-friendly automatic composition tools with hands-on piano-roll editing.

[Open Solo Orchestra Studio](https://briv-jp.github.io/Site/tools/solo-orchestra-studio.html)

### Main interface

![Solo Orchestra Studio main interface](assets/screenshots/hitorigakudan-main.jpg)

### Piano-roll editor and virtual keyboard

![Piano-roll editor and virtual keyboard](assets/screenshots/hitorigakudan-piano-roll.jpg)

### Automatic composition and instrument controls

![Automatic composition and instrument controls](assets/screenshots/hitorigakudan-composition.jpg)

## Project files

- [BRIV Library](index.html)
- [Drawing Sound](tools/drawing-sound.html)
- [Chemistry Study Guide](tools/chemistry-study-guide.html)
- [MIDI Visual Experiment](tools/midi-visual-experiment.html)
- [Solo Orchestra Studio](tools/solo-orchestra-studio.html)

## Running the projects

Most projects are standalone HTML files.

1. Open the relevant HTML file in a modern web browser, or visit the published GitHub Pages site if available.
2. Some features require browser APIs such as Web Audio, file access, or network access.
3. BRIV Library uses the GitHub Contents API to list repository files. GitHub API rate limits may apply. Its embedded preview may not support every feature; open a file in a new tab for the full experience.

## Technologies

- HTML
- CSS
- JavaScript
- Browser APIs
- GitHub Contents API

## Development

BRIV-JP is maintained as an independent personal project. Development may involve AI-assisted implementation alongside human direction, review, and testing.

The maintainer is responsible for project ideas, planning, deciding what to publish, reviewing changes, and ongoing maintenance.

## Known limitations

- Drawing Sound synthesizes audio in the browser; it does not create or export MIDI files.
- MIDI Visual Experiment reads Standard MIDI Type 0/1 files with PPQN timing. It uses the first tempo event as the initial BPM; tempo changes later in a file are not currently followed. SMPTE-timed files and Type 2 files are not supported.

## Feedback and contributing

Found a bug or have an idea? You can [report a bug](https://github.com/BRIV-JP/Site/issues/new?template=bug_report.md) or [suggest an idea](https://github.com/BRIV-JP/Site/issues/new?template=feature_request.md). You do not need to submit code to help.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details. Contributions are welcome, but this project does not require or promise a community response or development schedule.

## Testing

Before publishing a change, manually check the affected page in a current desktop browser and, where practical, a mobile browser. For the MIDI tools, test playback, stop, and file-import error handling. For the library, test navigation, search, and opening HTML/PDF/image files.

## License

Unless a project or file contains a separate notice, original code in this repository is intended to be available under the MIT License. See [LICENSE](LICENSE).

Third-party libraries, media, artwork, sample files, and other externally sourced materials remain subject to their own licenses and terms. Check individual notices before reuse.
