# CvWpfclient ビルド・配布

確認日: **2026-10-27**。製品基準: **0.9.1**。参照元: cv10 HEAD **`53573086`** の配布スクリプトと `CvWpfclient/Services/UpdateService.cs`。

## 0.9.1を利用する

公開用クライアントは `CreativeVision10-0.9.1-win-x64-Portable.zip` です。全体を展開して直下の `CreativeVision10.exe` を起動します。.NET 10ランタイム同梱・単一実行ファイル構成で、印刷は無効です。

通常起動では `%LOCALAPPDATA%/CreativeVision10/clientsettings.json` が優先されます。ログイン前に環境設定（F10）で接続先を指定し、保存して再起動してください。同じPCの公開用サーバなら `http://localhost:5002` です。同梱設定だけを変更しても、初回の実装上の初期値 `https://localhost:5012` や保存済み設定が優先される点に注意してください。

0.9.1の公開用ZIPは自動更新フィード未設定です。更新は新しいZIPを別フォルダへ展開して切り替えます。詳しくは [0.9.1リリース情報](リリース情報-0.9.1) を参照してください。

## 配布物を作成する

Windows上で.NET 10 SDKとビルド環境を用意します。Velopack CLIは **1.2.161** を使用します。

```bat
dotnet tool install -g vpk --version 1.2.161
```

リポジトリルートで版数を明示します。

```bat
publish-release.bat 0.9.1
```

サーバのWindows／Linux x64 ZIP、クライアントPortable ZIP、`SHA256SUMS.txt` を `Releases/0.9.1/` へ作成します。ソース設定の0.9.2は変更せず、出力設定とFileVersion／InformationalVersionを0.9.1に揃えます。AssemblyVersionは変更しません。

- サーバ生成後、公開用クライアント設定の版数・接続URLをサーバと整合させます。
- ランタイム・ネイティブDLLを単一実行ファイルへ統合し、トリミングと印刷を無効にします。
- 開発設定・運用DB・認証情報等を除外し、公開用JWT鍵は空にします。配布先で鍵を設定してください。
- 公開用クライアントはPortableのみで、インストーラ・更新フィードは公開対象に含めません。
- 同名の既存成果物がある場合は停止します。GitHubへのタグ作成・アップロード・公開は人間が行います。

`publish-release.bat` と `publish-server.bat` の引数省略時は0.9.0になるため、**0.9.1を明示**してください。個別のクライアント生成は `publish-velopack.bat 0.9.1 --local` ですが、同じ版のサーバ生成物を先に用意する必要があります。

詳細は [公開手順](https://github.com/sekiya-sato/creativevision10/blob/53573086/Doc/spec/公開手順.md) を参照してください。

## 独自の自動更新配布を構成する

独自配布では `Update:FeedUrl` に利用者がアクセスできる配布URLを設定し、Velopackの生成物一式を公開します。

```json
{
  "Update": {
    "FeedUrl": "https://cvupdate.example.com/client/"
  }
}
```

引数なしの `publish-velopack.bat` は、公開用ZIPの生成と動作が異なります。

1. `CvWpfclient/appsettings.json` の `Application.Version` をパッチ増分し、サーバの `ServerVersion` も同期します。
2. Release／win-x64／self-containedでpublishし、Velopackパッケージを作成します。
3. `CvWpfclient/Releases/` にインストーラ・Portable ZIP・nupkg・更新フィードを生成します。
4. `bash ~/bin/publish.sh` を実行します。この転送スクリプトはリポジトリ外のため、配布担当者が用意します。

`UpdateService` は `Update:FeedUrl` を参照します。`Update:Channel` は明示的に読み取りません。起動時または「システムアップデート」画面で更新を確認し、更新適用・再起動まで確認してください。実際の配布URL・運用手順は [導入・運用情報](導入・運用情報) に追記します。

![Analytics](https://sekiya-sato.goatcounter.com/count?p=%2Fcreativevision10%2Fwiki%2FCvWpfclient-%E3%83%93%E3%83%AB%E3%83%89%E3%83%BB%E9%85%8D%E5%B8%83&t=creativevision10%20installclient)
