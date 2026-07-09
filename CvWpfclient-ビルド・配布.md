## クライアントを配布形式にして自動更新に対応する

WPF クライアントを Velopack でパッケージングし、Web サーバ上に配置することで自動更新に対応します。

### 必要なもの

- `vpk` コマンド（バージョン 1.2.0 が必要）
  ```bat
  dotnet tool install -g vpk --version 1.2.0
  ```
- 配布先 URL（例: `https://cvupdate.example.com/client/`）
- Visual Studio / VS の開発者コマンドプロンプト

### 手順

1. 配布用の `FeedUrl` を環境別設定ファイルに記述します。本番環境の場合は `CvWpfclient/appsettings.Production.json` を使用します。

```json
{
  "Update": {
    "FeedUrl": "https://cvupdate.example.com/client/",
    "Channel": "stable"
  },
  "Application": {
    "Version": "0.7.5"
  }
}
```

2. リポジトリのルートディレクトリで `publish-velopack.bat` を実行します。

```bat
publish-velopack.bat
```

3. 以下の処理が自動で行われます。

   - `vpk` のバージョン確認
   - `CvWpfclient/appsettings.json` の `Application.Version` のパッチ番号を `+1`
   - `dotnet publish`（Release / win-x64 / self-contained）
   - Velopack パッケージの作成
   - `bash ~/bin/publish.sh` による配布先へのアップロード

4. `CvWpfclient/Releases/` に以下が生成されます。

   - `Setup.exe`
   - バージョンごとの `.nupkg`
   - `RELEASES`
   - `index.html`

5. 初回インストールは `Setup.exe` を実行します。次回起動時から、自動的に最新版を確認・更新します。

### バージョン番号の運用

- `publish-velopack.bat` は、`CvWpfclient/appsettings.json` の `Application.Version` のパッチ番号を自動的に `+1` します。
- `major.minor` を変更したい場合は、事前に `appsettings.json` を手動で編集してください。
- リリース履歴は `CvWpfclient/Releases/RELEASES` で管理されます。

### 注意点

- `vpk` のバージョンが 1.2.0 でない場合、bat はエラーで停止します。
- 配布先 URL は、クライアントから HTTPS でアクセス可能である必要があります。
- `appsettings.Production.json` など環境別設定ファイルで `FeedUrl` を上書きできます。
- 転送用スクリプト `~/bin/publish.sh` は、各自の配布環境に合わせて用意してください。


## 生成物（補足）

  - `publish-velopack.bat` 実行時の中間生成物:
    - `dotnet publish` 出力: `CvWpfclient/bin/publish-velopack`
    - `vpk pack` の release 出力: `CvWpfclient/Releases/`
  - `packId` は `CreativeVision10` で固定
  - アプリ版数は `CvWpfclient/appsettings.json` の `Application.Version` を正とする

## 運用メモ

  - `publish-velopack.bat` の先頭で `CvWpfclient/publish-velopack.version.ps1` により `Application.Version` のリビジョンを自動的に `+1` する
  - `publish-velopack.bat` の末尾で `bash ~/bin/publish.sh` による配布先へのアップロード（scp コピー）を実行する
  - アプリ起動時の版数と配布版数を揃えるため、版数は必ず `appsettings.json` の `Application.Version` を正として更新してから配布する
  - 配布URLを変更した場合は、クライアント側 `appsettings.Production.json` も同時に更新する
  - 転送用スクリプト `~/bin/publish.sh` は、各自の配布環境に合わせて用意してください

## 動作確認

  1. 現行版をインストールする
  2. `Application.Version` を上げて再度 `publish-velopack.bat` を実行する
  3. 配布先へ release 一式を配置する
  4. クライアントの「システムアップデート」画面から更新確認を実行する
  5. 更新適用後にアプリが再起動することを確認する

![Analytics](https://sekiya-sato.goatcounter.com/count?p=%2Fcreativevision10%2Fwiki%2FCvWpfclient-%E3%83%93%E3%83%AB%E3%83%89%E3%83%BB%E9%85%8D%E5%B8%83&t=creativevision10%20installclient)
