# UI 実装アンチパターン

確認日: **2026-10-27**。参照元: cv10 HEAD **53573086**。

`CvWpfclient` で業務画面を実装する際に陥りやすいパターンと、推奨される代替策をまとめます。

## 1. 色やマージンを直接指定する

### 避けるべき例

```xml
<TextBlock Foreground="Black" Margin="10,5,10,5" />
<Grid Background="#FAEBD7">
```

### 推奨例

```xml
<TextBlock Foreground="{DynamicResource MaterialDesignBody}"
    Margin="4,0" />
<Grid Background="{DynamicResource AppCommonBackgroundBrush}">
```

### 理由

- テーマ変更や画面サイズ変更に対応しにくくなります。
- `UIColors.xaml` や MaterialDesign のブラシを使うことで、全画面の統一感が保てます。

## 2. コードビハインドに業務ロジックを書く

### 避けるべき例

```csharp
public partial class MasterFooView : BaseWindow {
    private void SaveButton_Click(object sender, RoutedEventArgs e) {
        var vm = (MasterFooViewModel)DataContext;
        vm.SaveToDatabase();
    }
}
```

### 推奨例

```xml
<Button Command="{Binding DoUpdateCommand}" Content="保存" />
```

```csharp
public partial class MasterFooViewModel : BaseMenteViewModel<Foo> {
    [RelayCommand]
    private async Task DoUpdateAsync() {
        // ViewModel 側で実装
    }
}
```

### 理由

- WPF は MVVM が基本です。ボタンクリックなどは `Command` にバインドします。
- コードビハインドは、キーボードフォーカスやウィンドウイベントなど、View 固有の処理に限定してください。

## 3. `BaseWindow` を使わずに `Window` から直接継承する

### 避けるべき例

```xml
<Window x:Class="CvWpfclient.Views._01Master.MasterFooView">
```

### 推奨例

```xml
<helpers:BaseWindow x:Class="CvWpfclient.Views._01Master.MasterFooView">
```

### 理由

- `BaseWindow` を使わないと、ESC 終了、画面領域調整、`InitCommand` 自動実行などの共通処理が無効になります。

## 4. `List<T>` を `DataGrid` にバインドする

### 避けるべき例

```csharp
public List<Foo> Items { get; set; } = [];
```

### 推奨例

```csharp
[ObservableProperty]
public ObservableCollection<Foo> listData = [];
```

### 理由

- `List<T>` は要素の追加・削除時に View に通知されません。
- `ObservableCollection<T>` を使うと、行の追加・削除・ソートが自動的に反映されます。

## 5. 巨大な `Grid` で固定サイズを多用する

### 避けるべき例

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="100" />
        <RowDefinition Height="300" />
        <RowDefinition Height="500" />
    </Grid.RowDefinitions>
</Grid>
```

### 推奨例

```xml
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="Auto" />
        <RowDefinition Height="*" />
        <RowDefinition Height="Auto" />
    </Grid.RowDefinitions>
</Grid>
```

### 理由

- 固定サイズが多いと、解像度の小さい画面で下側や右側が見切れやすくなります。
- `Auto` と `*` を使って可変レイアウトにし、最低限のサイズは `MinWidth`/`MinHeight` で制御します。

## 6. 大量データを一度に全部読み込む

### 避けるべき例

```csharp
var all = await service.GetAllAsync();
ListData = new ObservableCollection<Foo>(all);
```

### 推奨例

```csharp
// BaseMenteViewModel の ListMaxCount などで制限
protected override int? ListMaxCount => 1000;

// DataGrid では EnableRowVirtualization を有効にする
<DataGrid EnableRowVirtualization="True"
    EnableColumnVirtualization="True" />
```

### 理由

- 基幹業務では数万行を扱うこともあります。ページングや検索条件で絞り込み、必要な分だけ読み込みます。
- `DataGrid` の仮想化を有効にすると、表示行のみが生成されるためメモリを節約できます。

## 7. UI スレッドで重い処理を実行する

### 避けるべき例

```csharp
[RelayCommand]
private void Load() {
    var list = service.GetList(); // 同期・長時間
    ListData = new ObservableCollection<Foo>(list);
}
```

### 推奨例

```csharp
[RelayCommand]
private async Task LoadAsync() {
    var list = await service.GetListAsync();
    ListData = new ObservableCollection<Foo>(list);
}
```

### 理由

- UI スレッドをブロックすると、画面がフリーズしたように見えます。
- `async`/`await` と `IAsyncRelayCommand` を使って非同期処理を行います。

## 8. `x:Name` を過剰に使用する

### 避けるべき例

```xml
<TextBox x:Name="FooTextBox" Text="{Binding Foo.Text}" />
```

### 推奨例

```xml
<TextBox Text="{Binding Foo.Text}" />
```

### 理由

- `x:Name` はコードビハインドからアクセスする場合に必要です。ViewModel バインディングだけで済む場合は不要です。
- 不要な `x:Name` は、リファクタリング時の手間や命名の重複を生みます。

## 9. 同一のスタイルを各画面でコピーする

### 避けるべき例

各 `.xaml` に同じ `FormTextBox` スタイルを個別に定義する。

### 推奨例

```xml
<!-- 共通化したスタイルを App.xaml または UICommon.xaml に定義 -->
<Style x:Key="FormTextBox"
    BasedOn="{StaticResource MaterialDesignOutlinedTextBox}"
    TargetType="TextBox">
    <Setter Property="Margin" Value="0,4" />
</Style>
```

```xml
<!-- 各画面では StaticResource で参照 -->
<TextBox Style="{StaticResource FormTextBox}" />
```

### 理由

- 同じスタイルが散在すると、デザイン変更時に修正箇所が増えます。
- 頻出するスタイルは `UICommon.xaml` などに集約してください。

## 10. 入力検証を ViewModel で行わない

### 避けるべき例

```csharp
private async Task SaveAsync() {
    // 何もチェックせずにサーバへ送信
    await service.SaveAsync(CurrentEdit);
}
```

### 推奨例

```csharp
private async Task SaveAsync() {
    if (string.IsNullOrWhiteSpace(CurrentEdit.Code)) {
        Message = "コードを入力してください。";
        return;
    }
    if (CurrentEdit.Code.Length > 10) {
        Message = "コードは10文字以内で入力してください。";
        return;
    }
    await service.SaveAsync(CurrentEdit);
}
```

### 理由

- サーバ通信前にクライアント側で検証することで、無駄な通信を減らし、ユーザーへのフィードバックを高速化できます。
- 業務制約はサーバでも検査し、単件・一括・削除・部分更新などの汎用保存経路から迂回できないようにします。
- 店舗・倉庫・検索種別などの条件変更時は旧結果を無効化し、再検索前に旧対象を更新できないようにします。

![Analytics](https://sekiya-sato.goatcounter.com/count?p=/creativevision10/wiki/UI%E5%AE%9F%E8%A3%85%E3%82%A2%E3%83%B3%E3%83%81%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3&t=creativevision10%20uipattern)
