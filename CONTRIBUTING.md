# Contributing to BRIV-JP

[日本語版](CONTRIBUTING.ja.md) | **English**

Thanks for your interest!

## Ways to contribute

- Report a bug or unexpected behavior.
- Suggest a feature or a new experiment.
- Improve explanations and documentation.
- Submit a code improvement through a pull request.

## Before submitting

- Keep changes focused and explain what they improve.
- Test the affected page in a modern browser, including a narrow/mobile viewport where practical.
- For file viewers, check that HTML/SVG content is isolated and that PDF/image files still open correctly.
- For audio or MIDI features, test import, playback, stopping, and invalid-file handling.
- For educational content, verify formulas, units, assumptions, and reaction conditions.
- Avoid committing passwords, API keys, personal data, or other secrets.
- Check the licenses and sources of any third-party code, images, audio, fonts, or other assets you add. Redrawing or tracing an image does not automatically grant permission to reuse the original.
- Respect any project-specific license or notice.

## BRIV Library language tags

The BRIV Library uses an explicit file manifest in `index.html`.

When adding a file that should appear in the library, add an entry to `FILE_META` using its exact repository-relative path:

```js
"tools/example.html": {
  languages: ["ja", "en"],
  title: { ja: "サンプル", en: "Example" }
}
```

Use `["ja"]` for Japanese-only files, `["en"]` for English-only files, and `["ja", "en"]` when the same file supports both languages. Add localized titles when the displayed name should change with the selected language. Files without a manifest entry are intentionally hidden; language support is never guessed from a filename or extension. Shared folders remain available for navigation.

## Issues and pull requests

You can use the links below to start with a simple template:

- [Report a bug](https://github.com/BRIV-JP/Site/issues/new?template=bug_report.md)
- [Suggest an idea](https://github.com/BRIV-JP/Site/issues/new?template=feature_request.md)

A short description is enough to get started. Screenshots, browser/device details, and steps to reproduce are helpful when relevant. Do not include passwords, private information, or other secrets.

Pull requests are welcome, but they are not required. This is an independently maintained project, so responses and updates may take time and are not guaranteed.
