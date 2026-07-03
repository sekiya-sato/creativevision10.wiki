Ubuntu 24.04 LTS + nginx で構成する場合の例

- `/etc/nginx/sites-enabled/default` を編集し、`http2` を有効化します。
- `location /` から `CvServer` の gRPC ポートへ転送するよう設定します。
- 簡易的に起動する場合は `tmux` を使い、`dotnet exec CvServer.dll` で実行します。
- 本格運用する場合は service 化して登録し、自動起動に対応させます。
