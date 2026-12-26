# BRIV-JP Site

[English](README.md) | **日本語**

![BRIV-JP library preview](assets/briv-library-preview.svg)

[Open the live site](https://briv-jp.github.io/Site/)

**Small ideas, made usable.**

BRIV-JP is an independent collection of small browser-based tools, learning resources, and creative experiments.

The projects are driven by curiosity: trying an idea, making it work in a browser, and sharing it in case someone else finds it useful.

## Projects

| Project | Description |
|---|---|
| **BRIV Library** | A browser-based library that lists and opens supported files from this repository using the GitHub Contents API. |
| **Drawing Sound** (tools/drawing-sound.html) | Draw on a grid or import an image, then hear it as synthesized sound using the Web Audio API. It does not export MIDI files. |
| **Chemistry Study Guide** (tools/chemistry-study-guide.html) | A visual study resource covering high-school chemistry topics. |
| **MIDI Visual Experiment** (tools/midi-visual-experiment.html) | Load a standard MIDI file and map notes onto an image-shaped piano roll. The current parser supports Type 0/1 files using PPQN timing; later tempo changes are not applied. |
| **ひとり楽団 Studio** | A browser-based music studio for creating and arranging music with automatic composition, chord accompaniment, piano-roll editing, MIDI import/export, and MP3 export. Includes a built-in guide for beginners. |

## ひとり楽団 Studio

A browser-based music studio for experimenting with melodies, arranging instruments, and creating original music. It combines beginner-friendly automatic composition tools with hands-on piano-roll editing.

[Open ひとり楽団 Studio](https://briv-jp.github.io/Site/tools/solo-orchestra-studio.html)

### Main interface

![ひとり楽団 Studio main interface](assets/screenshots/hitorigakudan-main.jpg)

### Piano-roll editor and virtual keyboard

![Piano-roll editor and virtual keyboard](assets/screenshots/hitorigakudan-piano-roll.jpg)

### Automatic composition and instrument controls

![Automatic composition and instrument controls](assets/screenshots/hitorigakudan-composition.jpg)

## Project files

- [BRIV Library](index.html)
- [Drawing Sound](%E3%81%8A%E7%B5%B5%E6%8F%8F%E3%81%8D%E3%82%B5%E3%82%A6%E3%83%B3%E3%83%89.html)
- [Chemistry Study Guide](%E5%8C%96%E5%AD%A6%20%E6%9C%9F%E6%9C%AB%20%E5%AE%8C%E5%85%A8%E6%94%BB%E7%95%A5%E3%83%96%E3%83%83%E3%82%AF.html)
- [MIDI Visual Experiment](%E6%A8%AA%E5%B9%85%E3%82%92%E7%B8%AE%E3%82%81%E3%82%8B%E3%81%A8%E7%B5%B5%E3%81%AB%E3%81%AA%E3%82%8BMIDI.html)
- [ひとり楽団 Studio](%E3%81%B2%E3%81%A8%E3%82%8A%E6%A5%BD%E5%9B%A3_Studio.html)

## Run

Most projects are standalone HTML files.

1. Open the relevant HTML file in a modern web browser, or visit the published GitHub Pages site if available.
2. Some features may require browser APIs such as Web Audio, file access, or network access.
3. The BRIV Library uses the GitHub Contents API to list repository files. GitHub API rate limits may apply.

## Technologies

- HTML
- CSS
- JavaScript
- Browser APIs
- GitHub Contents API

## Development

BRIV-JP is maintained as a personal project. Development may involve AI-assisted implementation alongside human direction, review, and testing.

The maintainer is responsible for project ideas, planning, deciding what to publish, reviewing changes, and ongoing maintenance.

## Known limitations

- The Drawing Sound tool synthesizes audio in the browser; it does not create or export `.mid` files.
- The MIDI Visual Experiment reads Standard MIDI Type 0/1 files with PPQN timing. It uses the first tempo event as the initial BPM; tempo changes later in a file are not currently followed. SMPTE-timed files and Type 2 files are not supported.

## Feedback and contributing

Found a bug or have an idea? You can [report a bug](https://github.com/BRIV-JP/Site/issues/new?template=bug_report.md) or [suggest an idea](https://github.com/BRIV-JP/Site/issues/new?template=feature_request.md). You do not need to submit code to help.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details. Contributions are welcome, but this project does not require or promise a community response or development schedule.

## Testing

Before publishing a change, manually check the affected page in a current desktop browser and, where practical, a mobile browser. For the MIDI tools, test playback, stop, and file-import error handling. For the library, test navigation, search, and opening HTML/PDF/image files.

## License

Unless a project or file contains a separate notice, original code in this repository is intended to be available under the MIT License. See [LICENSE](LICENSE).

Third-party libraries, media, artwork, sample files, and other externally sourced materials remain subject to their own licenses and terms. Check individual notices before reuse.
