# CvWpfclient ビルド・配布

確認日 **2026-12-17**。このページの作成・公開手順は cv10 のコミット **`6c087b79`** に対応します。公開タグ `v0.9.3` の後に製品版数を `versions` へ統一しました。公開Portableの入手・導入は [0.9.3 リリース情報](リリース情報-0.9.3) と [導入・運用情報](導入・運用情報) を参照してください。

## 製品版数

- リポジトリ直下の `versions` に `X.Y.Z` を1行で記載します。HEADの値は `0.9.3` です。版数変更はビルド・タグ作成より先に行います。
- `CvVersion.props` が Debug／Release の `CvServer` と `CreativeVision10` の `FileVersion` と `InformationalVersion` を設定します。`Version` と `AssemblyVersion` は既定のままです。
- サーバZIPは `versions` を同梱し、サーバは起動時に読み込みます。WPFクライアントの更新処理はアセンブリの `InformationalVersion` を参照します。旧設定の `ServerVersion` と `Application.Version` は廃止されました。

## ローカルで配布物を作成する

Windowsに .NET 10 SDK、ソリューションのビルド環境、Windows PowerShell 5.1以上、Git、Velopack CLI 1.2.161を用意します。

```bat
dotnet tool install -g vpk --version 1.2.161
publish-release.bat
```

リポジトリルートから実行すると、`versions` の値でサーバ2種、Windows x64 Portableクライアント、`SHA256SUMS.txt` を `Releases/<版>/` に作成します。版数を明示する場合も `versions` と一致が必要です。クライアントだけを生成する場合は同版のサーバZIPを先に作成し、`publish-velopack.bat <版> --local` を使います。

公開用は.NET 10ランタイム同梱の単一実行ファイル構成です。Portable用のランチャーなどもZIPに同梱されます。PrintStreamなしのため、印刷データは確認用の一覧PDFになります。開発設定・運用DB・認証情報を含めず、公開版の更新はPortable ZIPの入れ替えで行います。

## GitHub Actions で公開する

現行の `.github/workflows/release.yml` は新規タグ `vX.Y.Z` の push で動き、タグとタグ対象コミットの `versions` の一致を検査します。Windowsランナーで3つのZIPを作成・検査し、ZIPとチェックサムを個別にアップロードします。公開ジョブがSHA-256を再検証し、`CreativeVision10 vX.Y.Z` のタイトルと自動生成ノートでGitHub Releaseを作成します。手動実行は版数を指定して配布物を作成・検査する経路です。

[Releaseワークフロー](https://github.com/sekiya-sato/creativevision10/blob/6c087b79/.github/workflows/release.yml) · [一括作成バッチ](https://github.com/sekiya-sato/creativevision10/blob/6c087b79/publish-release.bat) · [配布物の検査スクリプト](https://github.com/sekiya-sato/creativevision10/blob/6c087b79/prepare-release-assets.ps1)

## 独自配布の自動更新

独自配布の更新フィードは `Update:FeedUrl` で設定します。引数なしの `publish-velopack.bat` は `versions` のパッチ版を増やし、更新用パッケージを生成してリポジトリ外の転送スクリプトを呼び出します。公開Portableのローカル作成には上記の一括バッチを使います。

![Analytics](https://sekiya-sato.goatcounter.com/count?p=%2Fcreativevision10%2Fwiki%2FCvWpfclient-%E3%83%93%E3%83%AB%E3%83%89%E3%83%BB%E9%85%8D%E5%B8%83&t=creativevision10%20installclient)
