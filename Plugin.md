v2.4.0においてプラグイン機能を更新しました。

`Ched.Plugins`名前空間内のインタフェースを実装することでプラグインを作成できます。

## プラグイン種別

  * `IScorePlugin`
    + 譜面データに対する処理を提供します。
  * `IScoreBookImportPlugin`
    + 譜面データのインポート処理を提供します。

## プラグイン作成

Nugetから`Ched.Plugins`を参照に追加します。

インターフェースを実装したクラスを作成してビルドしたdllファイルをChedの実行フォルダ内に作った`Plugins`フォルダに放り込めば動作します。

## プラグインのサンプル

|プラグイン名|ソース|リンク|
|:-----------|:----:|:----:|
|コンボ計算プラグイン|[ソース](https://github.com/paralleltree/Ched/blob/develop/Ched/Plugins/ComboCalculator.cs)|組み込みプラグイン|
|Seaurchin仕様コンボ計算プラグイン|[ソース](https://github.com/paralleltree/Seaurchin/blob/develop/Cheddeaurchin/SeaurchinComboCounter.cs)|[リンク](https://github.com/paralleltree/Ched/releases/tag/v2.4.0.0)|
|Susファイルインポートプラグイン|[ソース](https://github.com/paralleltree/sus2img/blob/master/SusImportPlugin/SusImportPlugin.cs)|[リンク](https://github.com/paralleltree/Ched/releases/tag/v2.5.0.2)|
|割るぜぇ～超割るぜぇ～|[ソース](https://gist.github.com/paralleltree/b0302a2d7d745c586ebc9e1f872bcc81)|[リンク](https://github.com/paralleltree/Ched/releases/tag/v2.6.0.0)|
