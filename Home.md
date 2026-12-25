# ✨ Creative Vision 10 とは (About Creative Vision 10)

このプロジェクト **Creative Vision 10** は、アパレル企業向け販売管理ドメインを対象とした、オープンソースパッケージの開発を目的としています。

アパレル業界では販売管理システムの導入が遅れているケースも多く、特に中小企業ではコスト面や技術面のハードルが高いことが課題です。

**Creative Vision 10** は、そうした企業でも安心して導入できる、本格的な基幹業務ソリューションを目指しています。

アーキテクチャには 3-tier 構成を採用し、データベース層は SQLite（既定）・PostgreSQL・MariaDB、サーバ層は gRPC over HTTP/2、クライアント層は WPF + MVVM で構成しています。HHT入力にはブラウザ版（Blazor WebAssembly）も利用できます。

---

## 📜 沿革 (History)

2000年代半ば、`CV.net` はクラサバ型の `dbMagic` から `Oracle + .NET 2.0 + Biz/Browser V4` へと開発プラットフォームを移し、3-tier 構成の最初のシステムとなりました。その後 `CV.net` は、アパレル企業を中心に延べ 200 社へ導入されるまでに成長しました。参考特許:  <a href="https://jglobal.jst.go.jp/detail?JGLOBAL_ID=201103030643532794" target="_blank" rel="noopener noreferrer">3階層基幹業務システム</a>

2020年代に入ってからは、よりオープンで使いやすいシステムへ生まれ変わるための試行錯誤が続けられました。**cvnetclient** は、クライアント部分を Biz/Browser から WPF へ置き換えたオープンソースパッケージですが、DB とアプリケーションサーバは従来と同じものを利用していました。

.NET 10 を基盤に、2026年には AI 開発環境も加速度的に進化し、**Creative Vision 10** の開発も急速に進みました。

2025年11月25日に約 30 ファイルの初期リポジトリを登録して以降、既存の `CV.net` 機能の基本部分を移行できる状態を目指して開発を進めてきました。**2026-12-25 に最初の正式版 1.0.0 を公開しました。** 旧版から更新する際は、既存伝票の補正や再集計の要否を [導入・運用情報](導入・運用情報) で確認してください。

- [Creative Vision 10 のメリット](Creative-Vision-10のメリット)

- [開発履歴](開発履歴)
- [機能実装状況](機能実装状況)
- [1.0.0 リリース情報](リリース情報-1.0.0) · [0.9.4](リリース情報-0.9.4) · [0.9.3](リリース情報-0.9.3) · [0.9.2](リリース情報-0.9.2) · [0.9.1](リリース情報-0.9.1)
- [導入・運用情報](導入・運用情報)

---

確認日 **2026-12-25**。参照元は cv10 のコミット済み HEAD **`fed37fd4`**（2026-12-25）です。

# 🛠️ 開発環境の構築 (Getting Started)

- [システム要件 (.NET 10 / C# 14)](前提条件)
- [サーバーのセットアップとビルド](CvServer-インストール)
- [WPFクライアントのビルドとVelopack配布手順](CvWpfclient-ビルド・配布)

---

# 🏗️ アーキテクチャと設計規約 (Architecture)

- [厳格なレイヤー構造と依存ルール (Layer 0 〜 2)](レイヤー設計)
- [データベースの抽象化 (ExDatabase と ORM NPoco)](データアクセス規約)
- [gRPC通信メッセージ仕様 (CvMsg/ DTO規約)](gRPC通信仕様)

---

# 🎨 UI/UX・XAML 実装ガイド (WPF Standards)

- [基底ウィンドウ (BaseWindow) の自動処理マニュアル](BaseWindowの共通機能)
- [カラーシステムとテーマ切り替え](テーマとリソース)
- [ DataGrid やフォームの業務最適化・仮想化ルール](UI実装アンチパターン)

---

# 🤝 コントリビューション・開発者ガイド・📝開発履歴 (Contribution & Developer Guide & Changelog)

- [コードスタイル (.editorconfig / XamlStyler)](コードフォーマット)
- [開発運用フロー (作業ログとコミットメッセージ)](開発運用フロー)
- [AI開発ツール使い分けガイド](OpenCode-使い分けガイド)
- [OpenCode 利用ガイド](OpenCode-利用ガイド)
- [OpenCode プロンプトライブラリ](OpenCode-プロンプトライブラリ)
- [開発者ガイド](開発者ガイド)
- [開発4コマ漫画](開発4コマ漫画)
- [AI使い分けガイド 2026年07月](AI使い分け2026年07月)

<img src="https://komarev.com/ghpvc/?username=sekiya-sato-cv10-wikitop&style=for-the-badge&color=green&label=Wiki+Views" alt="Wikiviews" />

![Analytics](https://sekiya-sato.goatcounter.com/count?p=%2Fcreativevision10%2Fwiki%2F&t=creativevision10%20Wiki)
