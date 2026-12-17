# XamTileManager 縦配置のタイルの縦幅を割合で設定したい

XamTileManager で、縦に並べたタイルの縦幅を割合で指定するサンプルです。
`TileLayoutOrder="Vertical"` にした `XamTileManager` で、各タイルに添付プロパティ `RowWeight` を指定し、3 つのタイルの縦幅を 2:1:1 にしています。

詳しい解説は、KB 記事「[XamTileManager 縦配置のタイルの縦幅を割合で設定したい](https://kb.jp.infragistics.com/?p=6314)」を参照してください。

## ポイント

- [MainWindow.xaml](KB6314-SampleApp1/MainWindow.xaml): `NormalModeSettings` の `TileLayoutOrder` を `Vertical` にし、各 `XamTile` に `XamTileManager.RowWeight` を設定しています。

## 実行方法

Visual Studio でソリューション `KB6314-SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework v4.8 で、Infragistics WPF 20.2 のアセンブリを参照します。これらのアセンブリは NuGet ではなく、Infragistics 製品のインストールによる参照です。作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
