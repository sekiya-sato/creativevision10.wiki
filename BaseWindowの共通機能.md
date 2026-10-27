# BaseWindow の共通機能

確認日: **2026-10-27**。参照元: cv10 HEAD **53573086** のCvWpfclient/Helpers/Windows/BaseWindow.csとHelpers/ViewModels/BaseViewModel.cs。

`CvWpfclient` の業務ウィンドウは原則、`CvWpfclient.Helpers.BaseWindow` を継承して実装します。`BaseWindow` は `System.Windows.Window` を拡張し、業務画面で共通して必要となる処理を自動化します。

## 継承方法

XAML では `helpers:BaseWindow` をルート要素として使用します。

```xml
<helpers:BaseWindow x:Class="CvWpfclient.Views._01Master.MasterShohinMenteView"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:helpers="clr-namespace:CvWpfclient.Helpers"
    xmlns:vm="clr-namespace:CvWpfclient.ViewModels._01Master"
    Title="{Binding Title}"
    Width="1280" Height="920"
    WindowStartupLocation="CenterScreen">
    <helpers:BaseWindow.DataContext>
        <vm:MasterShohinMenteViewModel />
    </helpers:BaseWindow.DataContext>
    <!-- 画面コンテンツ -->
</helpers:BaseWindow>
```

コードビハインドでは `BaseWindow` から派生させます。

```csharp
namespace CvWpfclient.Views._01Master;

public partial class MasterShohinMenteView : BaseWindow {
    public MasterShohinMenteView() {
        InitializeComponent();
    }
}
```

## 自動で実行される機能

### 1. ウィンドウの基本設定

コンストラクタで以下が自動設定されます。

| プロパティ | 設定値 | 意味 |
|---|---|---|
| `WindowStartupLocation` | `CenterScreen` | 画面中央に表示 |
| `UseLayoutRounding` | `true` | レイアウトの丸めを有効化 |
| `SnapsToDevicePixels` | `true` | ピクセル境界にスナップ |

派生クラスで変更する場合は、コンストラクタ内で上書きしてください。

### 2. 初期化コマンドの自動実行

OnContentRenderedで、`DataContext` に `InitCommand` という名前の `ICommand` プロパティがあれば自動実行します。

```csharp
[RelayCommand]
private async Task InitAsync() {
    await LoadListAsync();
}
```

IViewModelLifecycleを実装している場合はそのメソッドを優先し、他のDataContextではコマンド名で取得します。Loaded / ContentRenderedでInitCommandを重ねて実行しないでください。

### 3. ESC キーによる終了

`Escape` キーが押されると、以下の処理が行われます。

1. ITranInputTabの詳細タブ（SelectedTabIndex=1）なら一覧タブへ戻り、終了処理を止めます。
2. 実行中の非同期コマンド（`IAsyncRelayCommand.IsRunning == true`）があれば確認ダイアログを表示。
3. `DataContext` に `ExitCommand` プロパティがあれば実行。
4. `ExitCommand` がない、または実行できない場合はウィンドウを閉じる。

派生クラスで `OnPreviewKeyDown` を override する場合は、必ず `base.OnPreviewKeyDown(e);` を呼び出してください。そうしないと ESC 処理が無効になります。

```csharp
protected override void OnPreviewKeyDown(KeyEventArgs e) {
    base.OnPreviewKeyDown(e); // 必須
    // 独自のショートカット処理
}
```

### 4. ウィンドウの表示領域調整

`OnContentRendered` で、ウィンドウがモニターの作業領域からはみ出さないように自動調整します。

- 既定の最小サイズは640×480（元の画面寸法が小さければその寸法）。Normal状態では最寄りモニターの作業領域とDPIを使って補正します。
- ウィンドウが画面外に出ていれば、画面内に移動。
- ウィンドウサイズが作業領域より大きければ、作業領域に収まるように縮小。

これにより、解像度の異なる環境で画面が見切れるのを防ぎます。

### 5. 非同期コマンドのキャンセル

OnClosingではIViewModelLifecycle.CancelRunningCommands()を優先します。それ以外の場合、`DataContext` に `*CancelCommand` という名前のコマンドがあれば自動実行します。

```csharp
[RelayCommand]
private void LoadCancel() {
    _cts?.Cancel();
}
```

長時間実行される処理では、キャンセルトークンを使って安全に中断できるようにしてください。

### 6. メッセンジャーの登録解除

`OnClosed` で `WeakReferenceMessenger.Default.UnregisterAll(this)` を呼び出し、メモリリークを防ぎます。

## 開発支援ショートカット

### Shift + Ctrl + C

デバッグモード (`AppGlobal.DebugMode == true`) のとき、ウィンドウの完全修飾型名をクリップボードにコピーします。ViewModel やログで調べたい画面名を簡単に取得できます。

## よくある実装パターン

### InputBindings でファンクションキーを割り当てる

```xml
<helpers:BaseWindow.InputBindings>
    <KeyBinding Command="{Binding DoUpdateCommand}" Gesture="F2" />
    <KeyBinding Command="{Binding DoDeleteCommand}" Gesture="F3" />
    <KeyBinding Command="{Binding DoInsertCommand}" Gesture="F4" />
    <KeyBinding Command="{Binding DoListCommand}" Gesture="F5" />
    <KeyBinding Command="{Binding DoOutputPdfCommand}" Gesture="F6" />
</helpers:BaseWindow.InputBindings>
```

### 派生ウィンドウ固有のスタイルを定義する

```xml
<helpers:BaseWindow.Resources>
    <Style x:Key="FormTextBox"
        BasedOn="{StaticResource MaterialDesignOutlinedTextBox}"
        TargetType="{x:Type TextBox}">
        <Setter Property="Margin" Value="0,4" />
    </Style>
</helpers:BaseWindow.Resources>
```

## 注意点

- `BaseWindow` は `CvWpfclient` 専用です。`CvServer` やテストプロジェクトでは使用しません。
- `DialogResult` の設定は、ShowDialog 以外の表示方法では例外になることがあるため、`BaseWindow` では明示的に制御していません。必要に応じて各ダイアログで実装してください。
- ウィンドウをモーダルとして表示する場合は、`ClientLib.ShowDialog` などのヘルパーを利用するか、標準の `ShowDialog()` を使用してください。

![Analytics](https://sekiya-sato.goatcounter.com/count?p=%2Fcreativevision10%2Fwiki%2FBaseWindow%E3%81%AE%E5%85%B1%E9%80%9A%E6%A9%9F%E8%83%BD&t=creativevision10%20basewindow)
