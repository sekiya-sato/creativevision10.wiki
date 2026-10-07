# CvServer インストール

Ubuntu 24.04 LTS + nginxでCvServerを運用する配置例です。確認日: **2026-10-07**、参照元: cv10 HEAD **3f5cb55a**。今回Linuxへの配置・起動は再検証していません。

## 前提

- .NET 10 SDK または ASP.NET Core 10 ランタイムがインストール済み
- サーバのバイナリが `/var/cvserver` などに配置済み
- ドメイン `cvserver.example.com` を取得済み（任意）

## 1. ビルド・設定・バイナリの配置

リポジトリでdotnet publish CvServer/CvServer.csproj -c Release -o publish/serverを実行し、生成物を配置します。PrintStreamを使わない構成では [前提条件](前提条件) のPrintEnableとPrintServer:UsePrintを確認します。

- appsettings.Production.jsonなどでDatabase:Providerと対応するConnectionStringsを設定します。
- Kestrel:EndpointsはHTTP/2の http://127.0.0.1:5002 とし、以下のnginx設定と揃えます。
- WebAuthJwtの署名キー・発行者・対象を運用用に設定します。
- 帳票を使用する場合はprintformとPrintServerの各パス・ライセンスを確認し、DB・出力先をサービスユーザーが更新できるようにします。
- 初回起動でDB初期化・既存DBのmigrationが行われるため、既存DBは事前にバックアップします。

サービスユーザーを作成してから配置します。

```bash
sudo useradd -r -s /bin/false cvserver
sudo mkdir -p /var/cvserver
sudo cp -r /path/to/publish/* /var/cvserver/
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
ExecStart=/usr/bin/dotnet exec CvServer.dll
Restart=always
RestartSec=10
User=cvserver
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
dotnet exec CvServer.dll
```

## 注意点

- 本番では必ず HTTPS を使用してください。
- 証明書は Let's Encrypt などで取得することを推奨します。
- `CvServer` の Listen ポートは `appsettings.json` の `Kestrel:Endpoints` で変更できます。nginx の `grpc_pass` と一致させてください。
- サーバ起動時のAppGlobal.InitAsyncでDB定義・migrationを適用します。初期ログインは [前提条件](前提条件) を参照してください。

![Analytics](https://sekiya-sato.goatcounter.com/count?p=%2Fcreativevision10%2Fwiki%2FCvServer-%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB&t=creativevision10%20installserver)
