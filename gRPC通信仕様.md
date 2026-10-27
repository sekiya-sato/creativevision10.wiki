# gRPC 通信仕様

確認日: **2026-10-27**。参照元: cv10 HEAD **53573086**。

`Creative Vision 10` では、サーバ (`CvServer`) とクライアント (`CvWpfclient`) 間の通信に gRPC over HTTP/2 を使用しています。protobuf-net.Grpc を使い、**コードファースト**でコントラクトを定義しています。

## コントラクトの場所

`CodeShare` プロジェクトに gRPC サービスとメッセージを定義しています。

| ファイル | 内容 |
|---|---|
| CodeShare/ICoreService.cs | CvMsg、StreamMsg、CvFlag、CvMsgErrorCode、ICoreService |
| CodeShare/ILogin.cs | ログイン・トークン関連契約 |
| CodeShare/ISchedulerService.cs | 自動実行の管理契約 |
| CodeShare/IWeather.cs / IPostalAddress.cs | 天気・住所検索の契約 |
| CodeShare/PrintOperation.cs | PDF印刷要求・結果 |

## なぜコードファーストか

サーバ・クライアント双方が .NET であるため、`.proto` ファイルを手動で管理する必要がありません。C# のクラスと属性から自動的に gRPC コントラクトが生成されます。

メリット：

- `.proto` ファイルと C# コードの二重管理が不要
- リファクタリング時に型安全を保ちやすい
- Visual Studio のインテリセンスが効く

## 共通メッセージ `CvMsg`

`CodeShare.ICoreService.cs` で定義されている `CvMsg` が、gRPC 通信の中心的なメッセージクラスです。

```csharp
[DataContract]
public sealed class CvMsg {
    [DataMember(Order = 1)]
    public required CvFlag Flag { get; set; }

    [DataMember(Order = 2)]
    public int Code { get; set; }

    [DataMember(Order = 3)]
    public Type DataType { get; set; } = typeof(string);

    [DataMember(Order = 4)]
    public string DataMsg { get; set; } = string.Empty;

    [DataMember(Order = 5)]
    public string Option { get; set; } = string.Empty;
}
```

| プロパティ | 用途 |
|---|---|
| `Flag` | メッセージの種別（`CvFlag` 列挙体） |
| `Code` | リターンコード、エラーコードなど |
| `DataType` | `DataMsg` に含まれるデータの型情報 |
| `DataMsg` | JSON 化されたメッセージ本体 |
| `Option` | 補助的な文字列情報 |

## メッセージのラッピング

gRPC では型を厳密に定義する必要がありますが、業務画面が増えると型の種類も増大します。`Creative Vision 10` では、実際のデータを JSON 化して `CvMsg.DataMsg` に格納し、`DataType` で型を示すことで、少数のメッセージ型で多様なデータをやり取りしています。

```csharp
// 送信例
var msg = new CvMsg {
    Flag = CvFlag.Msg201_Op_Execute,
    DataType = typeof(FooDto),
    DataMsg = Common.SerializeObject(dto)
};

// 受信例
var receivedDto = Common.DeserializeObject(msg.DataMsg, msg.DataType);
```

## ストリーミングメッセージ `StreamMsg`

大量データや長時間処理を行う場合は、`StreamMsg` を使ったストリーミング通信を使用します。

```csharp
[DataContract]
public sealed record class StreamMsg {
    [DataMember(Order = 1)] public required CvFlag Flag { get; init; }
    [DataMember(Order = 2)] public int Code { get; init; }
    [DataMember(Order = 3)] public Type DataType { get; set; } = typeof(string);
    [DataMember(Order = 4)] public string DataMsg { get; set; } = string.Empty;
    [DataMember(Order = 5)] public int Progress { get; init; }
    [DataMember(Order = 6)] public bool IsCompleted { get; init; }
    [DataMember(Order = 7)] public bool IsError { get; init; }
}
```

`Progress` で進捗（0〜100）、`IsCompleted` / `IsError` で完了・エラーを通知できます。

## メッセージ種別 `CvFlag`

`CvFlag` は、`CvMsg` / `StreamMsg` の動作を決定する列挙体です。一部を抜粋します。

| 値 | 用途 |
|---|---|
| `Msg001_CopyReply` | サーバが受信メッセージをそのまま返す |
| `Msg002_GetVersion` | サーバのバージョン情報を取得 |
| `Msg003_GetEnv` | サーバの環境情報を取得 |
| `Msg101_Op_Query` | DB データの取得 |
| `Msg201_Op_Execute` | DB データの更新・削除・挿入 |
| `Msg091_AiQueryChat` | AI照会の会話・SQL生成 |
| `Msg092_AiQueryValidate` | AI照会SQLの検査 |
| `Msg093_OperationLog` | メニュー利用等の操作履歴 |
| `Msg300_Op_OutData` | データ出力（DataType により処理分岐） |

名前の数字とenum値は一致するとは限りません（Msg201_Op_Execute=111、Msg300_Op_OutData=121）。既存の値とDataMemberのOrderを変更・再利用せず、実際の定義を参照してください。

## クライアントからの呼び出し

`CvWpfclient` では、`App.xaml.cs` や各 ViewModel で gRPC クライアントを取得して呼び出します。

```csharp
var client = AppGlobal.GetGrpcService<ICoreService>();
var response = await client.QueryMsgAsync(new CvMsg {
    Flag = CvFlag.Msg101_Op_Query,
    DataType = typeof(MyQueryParam),
    DataMsg = Common.SerializeObject(param)
});
```

## 公開メソッドと認証

ICoreServiceは次の3経路を持ちます。PrintPdfAsyncの送受信型はPrintOperationです。

- `Task<CvMsg> QueryMsgAsync(CvMsg request, CallContext context = default)`
- `IAsyncEnumerable<StreamMsg> QueryMsgStreamAsync(CvMsg request, CallContext context = default)`
- `IAsyncEnumerable<PrintOperation> PrintPdfAsync(PrintOperation request, CallContext context = default)`

通常の業務通信はAuthorizeで保護され、LoginServiceのログイン入口はAllowAnonymousです。UAT用の認証切替・復元手順は [開発運用フロー](開発運用フロー) を参照してください。0.9.1では権限プロファイルによるメニューの表示・起動制御をクライアントで行います。これはサーバ側の認可境界とは別で、Edit・Role・Scopeの全面適用を意味しません。

## 注意点

- DataMsgはJSON文字列です。`CvAsset.Common.SerializeObject / DeserializeObject` はNullValueHandling.Ignore / DefaultValueHandling.Ignoreを使用するため、0・falseとプロパティ初期値が異なるDTOでは往復結果を確認してください。
- gRPC は HTTP/2 を使用するため、リバースプロキシ（nginx など）では `http2` と `grpc_pass` の設定が必要です。
- 大容量データを送受信する場合は、ストリーミングを検討してください。

![Analytics](https://sekiya-sato.goatcounter.com/count?p=/creativevision10/wiki/gRPC%E9%80%9A%E4%BF%A1%E4%BB%95%E6%A7%98&t=creativevision10%20grpccommunication)
