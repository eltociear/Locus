# Locus for Unity - オープンソースの Unity 開発 Agent

> ゲーム開発の効率をスケーラブルに高め、クリエイターを煩雑で反復的な作業から解放します。

[![Docs](https://img.shields.io/badge/DOCS-unity.farlocus.com-f2c230?style=for-the-badge&labelColor=4a4a4a)](https://unity.farlocus.com/en)
[![Release](https://img.shields.io/badge/RELEASE-GitHub-5d7285?style=for-the-badge&labelColor=4a4a4a)](https://github.com/r1n7aro/Locus/releases)
[![License](https://img.shields.io/badge/LICENSE-GPL--3.0--or--later-88b000?style=for-the-badge&labelColor=4a4a4a)](LICENSE)
[![Roadmap](https://img.shields.io/badge/ROADMAP-View-2d6cdf?style=for-the-badge&labelColor=4a4a4a)](https://unity.farlocus.com/en/overview/roadmap)
[![YouTube](https://img.shields.io/badge/YOUTUBE-Watch-ff0000?style=for-the-badge&labelColor=4a4a4a)](https://www.youtube.com/watch?v=xoApXZMon9M)
[![X](https://img.shields.io/badge/X-@farlocus-000000?style=for-the-badge&labelColor=4a4a4a)](https://x.com/farlocus)
![QQ Group](https://img.shields.io/badge/QQ_Group-1104932978-12b7f5?style=for-the-badge&labelColor=4a4a4a)

[English](README.md) | [简体中文](README.zh-CN.md) | 日本語

[![YouTube でデモを見る](https://img.youtube.com/vi/xoApXZMon9M/maxresdefault.jpg)](https://www.youtube.com/watch?v=xoApXZMon9M)

## 概要

`Locus for Unity` は、Unity プロジェクト向けのオープンソース AI Agent です。

- **エディタ内操作**: C# コードの記述、Unity オブジェクトおよびアセットの読み取り・編集を行い、機能開発のワークフロー全体を完結
- **ランタイム解析とデバッグ**: ランタイム状態を自律的に操作・キャプチャし、バグ修正やパフォーマンス最適化を支援
- **自動ナレッジシステム**: 会話による要求事項を設計ドキュメントへ自動で要約し、プロジェクト理解を長期メモリへ保持
- **ビジュアル版数管理**: セマンティック差分解析と Unity YAML アセット向けのコンフリクト解決機能を備えた、ビジュアルなバージョン管理 UI を提供
- **複数モデル対応**: サブスクリプションアカウントによるサインインおよび、複数の LLM API との互換性をサポート

Locus は現在、早期テスト段階 (`v0.2.8`) にあります。ぜひお試しいただき、Issue を通じてフィードバックをお寄せください。皆さまのご意見は私たちにとって非常に貴重です。

## Locus の技術的な特徴

Locus は Rust + Tauri + Vue.js による独立した単体アプリケーションで、独立したプロセスとして動作します。

- 独自設計の中間表現により、Agent が大規模なシーンやアセットを段階的に読み込めるようにし、対象オブジェクトを素早く特定するための検索ツールも提供します
- Roslyn を活用することで、Locus は Unity Editor 内で C# コードを JIT コンパイル・実行し、アセットへセマンティックな編集を加えられます。さらに Agent 側でのバージョン管理機能を備えており、会話中に Agent が加えたアセットやコードの変更をユーザーがレビュー・取り消しできます
- Rust の並列エコシステムをベースに、Locus は高度に並列化したアセットデータベーススキャンを行い、大規模シーンの高速なセマンティック解析や、任意のアセットに対する参照クエリを実現します。Unity Editor API は依存関係クエリしか提供していません
- Locus には自動ナレッジシステムが組み込まれています。Agent が断片的な会話リクエストを設計ドキュメントへ要約し、作業中の理解をメモリへ保存することで、プロジェクト探索の重複を減らします
- ナレッジシステム内のドキュメントは、AI による設定可能なメンテナンスモードとメンテナンスルール、コンテキスト内での L0 / L1 / L2 注入制御に対応しています。段階的な展開挙動のカスタマイズ、大規模ドキュメント群に対するネイティブな字句・構文検索、埋め込みランタイムの選択・ダウンロードが可能です
- C# のステートマシンツールを構築しており、ランタイム中の特定フレームやイベントで、リフレクションを通じて内部状態をサンプリングし、フレームごとの表として出力したり、複数フレームにまたがる挙動を動的にデバッグしたりできます
- グラフィカルなバージョン管理 UI を提供し、Unity YAML ファイルに対するセマンティック差分レビューおよびコンフリクト解決にも対応しています
- Locus は Vue.js を使うことで、Unity Editor API の限定的なコントロールでは実現しづらいモダンなフロントエンド体験を提供し、それを Windows API 経由で Unity ウィンドウに埋め込んでいます

これらの機能の多くは、もし Locus を Unity Editor 内に実装したり、MCP サーバーとして設計したりした場合、提供することが難しく、一部は技術的にほぼ不可能となります。

## インストール

現在サポートされているプラットフォームは Windows のみです。macOS 対応は近日中に追加する予定です。

Releases ビルドからのインストールを推奨します。インストール後のセットアップ手順については [Quick Start](https://unity.farlocus.com/en/overview/install-and-setup) を参照してください。

## 互換性

Locus は現在、Windows 上の Unity 2021 以降をサポートしています。

古い Unity バージョンで互換性の問題が発生した場合は、Issue でご報告ください。実用的な範囲で修正を試みます。大幅な変更が必要となる互換性修正については、ブランチ固有の対応として扱う場合があります。

## ソースからのビルド

このリポジトリは `bun` + `Tauri 2` を使用しており、主要な開発・ビルドプラットフォームは Windows です。

### 開発モードで実行

```powershell
bun tauri dev
```

このコマンドにより Vite 開発サーバーが起動し、Tauri のデスクトップアプリが開きます。

### ビルド

```powershell
bun tauri build
```

このコマンドは、マージされた Roslyn DLL の再ビルド、管理対象の Python および Git ランタイムの準備、フロントエンドのビルド、サードパーティライセンスバンドルの生成、デスクトップアプリのパッケージングを行います。デフォルトの出力は、`src-tauri/target/release/bundle/nsis/` 配下に生成される Windows 用 `NSIS` インストーラーです。

## リリース

公開済みのインストーラーとリリースノートについては [GitHub Releases](https://github.com/r1n7aro/Locus/releases) を参照してください。

Windows 向けリリースインストーラーを 2 種類ともローカルでビルドするには、以下を実行します。

```powershell
bun run release:installers
```

デフォルトのインストーラーは標準的な命名を維持しています（例: `locus_0.2.5_x64-setup.exe`）。組み込みなし版のインストーラーは `locus_0.2.5_x64-without_embed_python_git-setup.exe` という名称になります。

## ライセンス

メインリポジトリのソースコードは `GPL-3.0-or-later` の下でリリースされています。全文については [LICENSE](LICENSE) を参照してください。

## ドキュメントビルドツールチェーン

`docs/` にはドキュメントのソースファイルと、ローカルでのドキュメントビルドツールチェーンに関するメモが含まれています。[docs/BUILD_TOOLCHAIN.md](docs/BUILD_TOOLCHAIN.md) を参照してください。

デスクトップアプリのインストーラーには `docs/node_modules` や Mint ドキュメントビルドツールチェーンは同梱されません。

## サードパーティライセンス

ルートレベルのサードパーティ告知については [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES) を参照してください。

`locus_unity/Editor/Roslyn` 配下にある Roslyn および関連 .NET 依存関係のライセンスと配布に関する注記については、[locus_unity/Editor/Roslyn/THIRD_PARTY.md](locus_unity/Editor/Roslyn/THIRD_PARTY.md) を参照してください。

公開済みのインストーラーには、ルートのライセンスファイル、ルートのサードパーティ告知、生成された `licenses/third_party/` バンドル、そして `locus_unity/` 配下の Roslyn 告知が同梱されています。

## 免責事項

本プロジェクトは Unity Editor 向けの無償かつオープンソースなツールであり、Unity Technologies とは一切提携していません。

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=r1n7aro/Locus&type=Date)](https://www.star-history.com/#r1n7aro/Locus&Date)
