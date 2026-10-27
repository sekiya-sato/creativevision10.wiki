# CvServer インストール

0.9.1のLinux x64配布物をUbuntu 24.04 LTS + nginxで配置する例です。確認日: **2026-10-27**、参照元: cv10 HEAD **53573086**。製品は一通りのテスト完了済みです。以下のドメイン・配置先は導入環境に合わせて変更してください。

## 前提

- Linux x64（glibc系）。公開用ZIPには.NET 10ランタイムを同梱。OS側のネイティブ依存ライブラリは別途必要
- サーバのバイナリが `/var/cvserver` などに配置済み
- ドメイン `cvserver.example.com` を取得済み（任意）

## 1. ビルド・設定・バイナリの配置

`CvServer-0.9.1-linux-x64.zip` を専用フォルダへ展開し、`CvServer` に実行権限を付けて配置します。公開用ZIPは単一実行ファイル・印刷無効です。設定・初期ログインは [0.9.1リリース情報](リリース情報-0.9.1) を参照してください。

- appsettings.Production.jsonなどでDatabase:Providerと対応するConnectionStringsを設定します。
- Kestrel:EndpointsはHTTP/2の http://127.0.0.1:5002 とし、以下のnginx設定と揃えます。
- 同梱JWT鍵は空です。32バイト以上の独自の乱数鍵をWebAuthJwt__SecretKeyまたは非公開のappsettings.Production.jsonへ設定し、発行者・対象も確認します。
- 帳票を使用する場合はprintformとPrintServerの各パス・ライセンスを確認し、DB・出力先をサービスユーザーが更新できるようにします。
- 初回起動でDB初期化・既存DBのmigrationが行われるため、既存DBは事前にバックアップします。

サービスユーザーを作成してから配置します。

```bash
sudo useradd -r -s /bin/false cvserver
sudo mkdir -p /var/cvserver
sudo cp -r /path/to/publish/* /var/cvserver/
sudo chmod +x /var/cvserver/CvServer
sudo chown -R cvserver:cvserver /var/cvserver
```

## 2. ファイアウォールの設定

```bash
sudo ufw allow 'Nginx Full'
sudo ufw allow OpenSSH
sudo ufw enable
```

## 3. nginx の設定

`/etc/nginx/sites-available/cvserver` を作成します。

```nginx
server {
    listen 80;
    server_name cvserver.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name cvserver.example.com;

    ssl_certificate     /etc/ssl/certs/cvserver.crt;
    ssl_certificate_key /etc/ssl/private/cvserver.key;

    location / {
        grpc_pass grpc://127.0.0.1:5002;
        grpc_set_header Host $host;
        grpc_set_header X-Real-IP $remote_addr;
    }
}
```

シンボリックリンクを作成して有効化します。

```bash
sudo ln -s /etc/nginx/sites-available/cvserver /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## 4. systemd サービスの登録

`/etc/systemd/system/cvserver.service` を作成します。

```ini
[Unit]
Description=Creative Vision 10 Server
After=network.target

[Service]
WorkingDirectory=/var/cvserver
ExecStart=/var/cvserver/CvServer
Restart=always
RestartSec=10
User=cvserver
Environment=DOTNET_ENVIRONMENT=Production
Environment=ASPNETCORE_ENVIRONMENT=Production

[Install]
WantedBy=multi-user.target
```

サービス起動：

```bash
sudo systemctl daemon-reload
sudo systemctl enable cvserver
sudo systemctl start cvserver
sudo systemctl status cvserver
```

## 5. 起動確認

```bash
# サービス状態確認
sudo systemctl status cvserver

# ログ確認
sudo journalctl -u cvserver -f

# ローカル接続確認
curl --http2-prior-knowledge -v http://127.0.0.1:5002
```

ルートURLの応答確認と、ログイン・業務gRPCの確認は別です。クライアントのConnectionStrings:Urlを公開HTTPS URLに合わせ、ログインと代表操作を確認してください。上記のgrpc_passだけの例では画像・PDFのHTTP取得経路は別途設定が必要です。

## 6. 簡易起動（開発・検証用）

本番運用では推奨しませんが、簡易的に起動する場合は `tmux` が便利です。

```bash
tmux new -s cvserver
cd /var/cvserver
./CvServer
```

ソースからframework-dependentでpublishした構成では、ASP.NET Core 10ランタイムを別途用意し、ExecStartを `/usr/bin/dotnet /var/cvserver/CvServer.dll` に変更します。Windows ZIPは展開先で `CvServer.exe` を起動します。

## 注意点

- 本番では必ず HTTPS を使用してください。
- 証明書は Let's Encrypt などで取得することを推奨します。
- `CvServer` の Listen ポートは `appsettings.json` の `Kestrel:Endpoints` で変更できます。nginx の `grpc_pass` と一致させてください。
- サーバ起動時のAppGlobal.InitAsyncでDB定義・migrationを適用します。初期ログインは [前提条件](前提条件) を参照してください。

![Analytics](https://sekiya-sato.goatcounter.com/count?p=%2Fcreativevision10%2Fwiki%2FCvServer-%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB&t=creativevision10%20installserver)
