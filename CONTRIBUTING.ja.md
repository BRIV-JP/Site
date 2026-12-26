# BRIV-JPへのコントリビューション

興味を持っていただきありがとうございます！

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
- Check the licenses and source of any third-party code, images, audio, fonts, or other assets you add. Do not assume that redrawing or tracing a photograph automatically clears the source photograph's rights.
- Respect any project-specific license or notice.

## BRIVライブラリの対応言語タグ

BRIVライブラリでは、`index.html` 内の明示的なファイル管理表 `FILE_META` で表示対象と言語を管理します。

ライブラリに表示するファイルを追加したら、リポジトリ内の正確な相対パスでエントリーを追加してください。

```js
"tools/example.html": {
  languages: ["ja", "en"],
  title: { ja: "サンプル", en: "Example" }
}
```

日本語のみなら `["ja"]`、英語のみなら `["en"]`、同じファイルが両言語に対応するなら `["ja", "en"]` を指定します。表示名も切り替える場合は `title` に各言語の名前を設定します。管理表に登録されていないファイルは意図的に非表示になります。ファイル名や拡張子から対応言語を推測することはありません。共通フォルダはどちらの言語でも移動できます。

## Issues and pull requests

You can use the links below to start with a simple template:

- [Report a bug](https://github.com/BRIV-JP/Site/issues/new?template=bug_report.md)
- [Suggest an idea](https://github.com/BRIV-JP/Site/issues/new?template=feature_request.md)

A short description is enough to start. Screenshots, browser/device details, and steps to reproduce are helpful when relevant, but do not include passwords, private information, or other secrets.

Pull requests are welcome, but they are not required. This is an independently maintained project, so responses and updates may take time and are not guaranteed.
