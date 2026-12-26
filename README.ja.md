# BRIV-JP Site

[English](README.md) | **日本語**

![BRIV-JPライブラリのプレビュー](assets/briv-library-preview.svg)

[公開サイトを見る](https://briv-jp.github.io/Site/)

**小さなアイデアを、使えるかたちに。**

BRIV-JPは、ブラウザで動く小さなツール、学習コンテンツ、創作実験を公開する個人プロジェクトです。

思いついたアイデアを試し、ブラウザ上で動く形にして、誰かの役に立つかもしれないものとして共有しています。

## プロジェクト

| プロジェクト | 説明 |
|---|---|
| **BRIV Library** | GitHub Contents APIを利用して、リポジトリ内の対応ファイルを一覧表示・起動できるブラウザベースのライブラリです。 |
| **お絵描きサウンド** | マス目に絵を描くか画像を読み込み、Web Audio APIで音として再生します。MIDIファイルの書き出しには対応していません。 |
| **ひとり楽団 Studio** | 自動作曲、コード伴奏、ピアノロール編集、MIDIの読み込み・書き出し、MP3書き出しに対応したブラウザ音楽スタジオです。初心者向けガイドも内蔵しています。 |
| **化学 期末 完全攻略ブック** | 高校化学の内容を視覚的に整理した学習用コンテンツです。 |
| **横幅を縮めると絵になるMIDI** | 標準MIDIファイルを読み込み、音符を画像の形に配置する実験ツールです。Type 0/1・PPQN方式に対応していますが、曲中のテンポ変更には未対応です。 |

## ひとり楽団 Studio

メロディを試したり、楽器を組み合わせたり、オリジナル曲を作ったりできるブラウザベースの音楽スタジオです。初心者向けの自動作曲機能と、細かく編集できるピアノロールを備えています。

[ひとり楽団 Studioを開く](https://briv-jp.github.io/Site/tools/solo-orchestra-studio.html)

### メイン画面

![ひとり楽団 Studioのメイン画面](assets/screenshots/hitorigakudan-main.jpg)

### ピアノロールと仮想鍵盤

![ピアノロール編集画面と仮想鍵盤](assets/screenshots/hitorigakudan-piano-roll.jpg)

### 自動作曲と楽器コントロール

![自動作曲と楽器の設定画面](assets/screenshots/hitorigakudan-composition.jpg)

## プロジェクトファイル

- [BRIV Library](index.html)
- [お絵描きサウンド](tools/drawing-sound.html)
- [ひとり楽団 Studio](tools/solo-orchestra-studio.html)
- [化学 期末 完全攻略ブック](tools/chemistry-study-guide.html)
- [横幅を縮めると絵になるMIDI](tools/midi-visual-experiment.html)

## 実行方法

各ツールは基本的に単体のHTMLファイルとして動作します。

1. 対象のHTMLファイルを最新のデスクトップブラウザで開くか、公開済みの場合はGitHub Pagesからアクセスしてください。
2. 一部の機能ではWeb Audio、ファイル読み込み、ネットワーク接続などのブラウザ機能を使用します。
3. BRIV LibraryはGitHub Contents APIを使ってファイル一覧を取得します。APIの利用制限が適用される場合があります。ライブラリ内のプレビューでは一部の機能が正常に動作しないことがあるため、すべての機能を使う場合は「別タブで開く」を選択してください。

## 使用技術

- HTML
- CSS
- JavaScript
- ブラウザAPI
- GitHub Contents API

## 開発について

BRIV-JPは個人プロジェクトとして管理しています。開発では、制作者による企画・判断・確認・テストと、AIによる実装支援を組み合わせる場合があります。

公開するアイデアの選定、計画、変更内容の確認、継続的なメンテナンスは制作者が担当します。

## 既知の制限事項

- お絵描きサウンドはブラウザ内で音を合成して再生するツールです。MIDI（.mid）ファイルの作成・書き出しには対応していません。
- 横幅を縮めると絵になるMIDIは、PPQN方式のStandard MIDI Type 0/1に対応しています。最初のテンポ情報を初期BPMとして使用し、曲の途中のテンポ変更は反映しません。SMPTE方式とType 2には対応していません。

## フィードバック・コントリビューション

バグの報告やアイデアの提案は、[バグを報告する](https://github.com/BRIV-JP/Site/issues/new?template=bug_report.md) または [アイデアを提案する](https://github.com/BRIV-JP/Site/issues/new?template=feature_request.md) から送れます。コードを提出する必要はありません。

詳しくは[コントリビューションガイド](CONTRIBUTING.ja.md)を確認してください。貢献は歓迎しますが、返信や開発スケジュールを保証するものではありません。

## テスト

変更を公開する前に、対象ページを最新のデスクトップブラウザで手動確認し、可能であればモバイルブラウザでも確認してください。MIDI関連ツールでは再生・停止・ファイル読み込み時のエラー処理を、ライブラリでは移動・検索・HTML/PDF/画像ファイルの表示を確認してください。

## ライセンス

個別の記載がない限り、このリポジトリ内のオリジナルコードはMIT Licenseでの公開を意図しています。詳細は[LICENSE](LICENSE)を確認してください。

サードパーティ製ライブラリ、メディア、イラスト、サンプルファイルなど外部由来の素材には、それぞれのライセンスや利用条件が適用されます。再利用する前に個別の記載を確認してください。
