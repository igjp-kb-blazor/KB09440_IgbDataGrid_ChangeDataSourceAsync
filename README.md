# IgbDataGridのデータソースを非同期で入れ替える

ボタンのクリックで、IgbDataGrid のデータソースを非同期に入れ替えるサンプルです。
IgbDataGrid の `DataSource` にバインドしているコレクションを、非同期メソッドの中で別のコレクションに置き換えます。

詳しい解説は、KB 記事「[IgbDataGridのデータソースを非同期で入れ替える](https://kb.jp.infragistics.com/?p=9440)」を参照してください。

## ポイント

- [Index.razor](BlazorApp/Pages/Index.razor): ボタンのクリックで `ChangeData` を呼びます。`GenerateData2` が、2 秒待ってから新しいデータを作り、`DataSource` に代入することで、`IgbDataGrid` のデータソースを非同期に入れ替えています。

## 実行方法

Visual Studio でソリューション `BlazorApp.sln` を開いて実行してください。
ターゲットフレームワークは net6.0 で、NuGet パッケージ `IgniteUI.Blazor` 22.1.73 を使います。`IgbDataGrid` は非推奨のコントロールのため、記事の作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
