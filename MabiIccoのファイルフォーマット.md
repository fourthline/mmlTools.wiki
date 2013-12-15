- 案1: インスタンスをそのままシリアライズする.
- 案2: MMLテキストがきれるテキスト形式のファイルフォーマットを定義する.

### バージョンアップによる互換性はどうしますか？
* できればとりたい.

### 他のソフトとの互換性はどうしますか？
* テキストになっていないものはできないです.
* テキストであっても、データ欠損の可能性が非常に高いです.
* MMLレベルでの互換性がとれない可能性が高いです.


### MML Score <MMLScore>
* score name <String>
* 拍子？
* track <Track[1..8]>


### Track <MMLTrack>
* track name <String>
* program number <Integer>
* panpot <Integer>
* melody <String>
* chord1 <String>
* chord2 <String>