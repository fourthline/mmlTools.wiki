### 開発環境
* Java 17  (v1.1.x)
* ant: 環境変数 "JAVA_HOME" を設定して実行してください.

### 入力可能なファイル
* MabiIcco形式
* まきまびしーく形式
* 3MLE形式（ファイル＞コンパクト書き出しのみ）
* MIDI形式

### 出力可能なファイル
* MabiIcco形式
* MIDI形式
* WAVE形式

### メモ
* 入れ替えにマージのオプションがあってもいいかな
* テキストエディタによる編集（手間なことがおおいかもしれない、需要あるのかな？）
* 未登録楽器を表示するオプション（新楽器対応時に毎回Updateするのもなんなので）
* トラックに対する開始位置設定（楽器部と歌部で別々に設定できるように）
* 指定位置の全部の音符長を変更する的な（テンポ変化の代替に使うため）
* 音量設定のカスタムファイル的な？
* 全体の音量調整支援


### 考えること
* Sequencerもわけたほうがいい？（より近い再現をするなら）（微妙かな？）
* シーケンサーを使わずに、直接シンセサイザーで再生する？


### MIDIチャネル (v1.0.x)
* 0～15: 再生（メロディ、和音１、和音２）
* 13, 14: 再生（コーラス）　※トラック数が13以下のときのみ
* 15: キーボード単音


### MIDIチャネル (v1.1.x)
* 0～23: 再生（メロディ、和音１、和音２）
* 24〜47: 再生（コーラス）
* 48: 単音用


### 入れたい機能さんたち
* フルートノイズ除去（トラックに対するオプション機能かな？）


### MML最適化

縦軸は文字数。少ないほうが最適化性能は良いということになります。
alpha21のあとに最適化部分を作り直しました（LxOx, BpCm, Nx）。
各ツールでMML最適化したときの比較です。
mabiicco生成は補正ありなので、ものによっては文字数は増えます。
また一部Lx系省いているところがあるので弱いですが、Nxがあるので総合的は良い感じだと思ってます！
MML生成時に再パースしてデータ的に問題がないかチェックしてます。

![mml_optimize_total](https://raw.github.com/fourthline/mmlTools/master/doc/mml_optimize_total.png)
![mml_optimize_part](https://raw.github.com/fourthline/mmlTools/master/doc/mml_optimize_part.png)


### MML最適化改善ネタ → v1.1.62 で完了

* BpCmNx統合版: `c1<a+b+a+>c1 -> c1n22cn22c1`
* Lxのときに複数パターン生成版
* LxOx で最小判定時にもBpCmNxを実行する。

![mml_optimize_gen2_1](https://raw.github.com/fourthline/mmlTools/master/doc/mml_optimize_gen2_1.png)
![mml_optimize_gen2_1](https://raw.github.com/fourthline/mmlTools/master/doc/mml_optimize_gen2_2.png)


### トラックの開始位置
* スコア全体での基本開始位置、ピアノロール上も変更 : 0以上
* トラックごとの個別開始位置（楽器部、歌部）、ピアノロール上も変更 : 0以上
* トラックごとのアタック補正（楽器部、歌部）、指定分出力するMML先頭を短くする、ピアノロール上は変更しないで再生のみ反映 : 0以上

