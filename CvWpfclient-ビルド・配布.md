### Velopack による配布ファイル作成

1. `vpk` をインストールします。

```bash
dotnet tool install -g vpk
```

2. `VS2026` の開発者コマンドプロンプトから `publish-velopack.bat` を実行します。
3. `Version` は `publish-velopack.bat` 実行時にリビジョン（パッチ番号）が `+1` されます。
4. `major.minor` は手動で変更します。
5. リビジョンを `0` にしたい場合は、事前に `-1` を設定しておきます。
6. `CvWpfclient/appsettings.json` を修正します。
7. 必要に応じて `appsettings.Production.json` などの環境別設定ファイルも修正します。
8. `Update:FeedUrl` に、クライアント配布先の URL を設定します。
9. Velopack で作成されたファイルと `index.html` を、すべて配布先 URL へ配置します。
10. 必要に応じて、WSL2 上の `publish.sh` から `scp` や `ftp` を使って配布先へコピーします。

```bash
bash ~/bin/publish.sh
```
