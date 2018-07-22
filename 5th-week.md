# 今回やること
- 縦スクロールシューティングの縦スクロールを作る
- マップ上に「敵の出現トリガー」を設置し、プレイヤーがそれを踏むと敵が出現するようにする
- 最後にボスを出現させる。ボス出現時にはスクロールが止まるようにする

# 実装手順
## Boss を消す
- Boss をプレハブ化して BossPrefab と名前を変更したら、Hierarchy 上の BossPrefab を削除する

## スクロールを作る
- Create Empty して作った GameObject の Position を (0, 0, 0) にリセットし、名前を ScrollRoot に変える
- ScrollRoot の子として新しい Sprite を作り、名前を Background に変える
- Background を次のように編集する
  - Sprite に SkyTileSprite をアサインする
  - Position の Z を 1 にする（Player が見えなくなるため）
  - Draw Mode を Tiled にする
  - Size の Height を現在の値の 10 倍 (102.4) にする
  - Transform - Position - Y を大きくして (45 くらい) スプライトの一番下をカメラが撮影しているようにする
- ScrollController スクリプトを新しく作ってコードを追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/c2ffe307325ceb7dfeae723e08d12b02e2c79cdb/Assets/ScrollController.cs)
- ScrollRoot に ScrollController を Add Component する
- ここまでで実行してみる -> 背景が下にスクロールすれば OK です。Scroll Controller の値を変えて、スクロール速度を変えてみたり、逆方向にスクロールさせたりしてみてください。

## 敵を生成するスイッチを作る
- ScrollRoot の子として Create Empty して GameObject を作り、名前を EnemyGenerationSwitch に変える
- EnemyGenerationSwitch を次のように編集する
  - Box Collider 2D を Add Component する
  - Box Collider 2D の Is Trigger をチェックする
  - Box Collider 2D の Size の X を画面の横幅より大きくする（15くらい）
- EnemyGenerationTrigger スクリプトを新しく作ってコードを追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/c75db4a927e727c850cc08af989b4dc24d6f8ff1/Assets/EnemyGenerationTrigger.cs)
- ここで各 SpawnPoint の名前を unique に変えておいた方がいいでしょう
- EnemyGenerationSwitch オブジェクトに EnemyGenerationTrigger スクリプトを Add Component する
- EnemyGenerationTrigger の Spawn Points に各 SpawnPoint をアサインする。Enemy Prefab に敵のプレハブ（EnemyStraightDownPrefab でよい）をアサインする
- ここまでで実行してみる -> EnemyGenerationSwitch の Trigger に侵入して敵が生成されれば OK です。敵の生成は一回だけで、生成された後に再び侵入しても敵が生成されないことを確認しましょう。

## スイッチを並べる
- BossController のコードを修整して、BossAnchor をスクリプトで取得するようにする[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/7cf026b69bf379405afd76a4d170b1f6644e2b0a/Assets/BossController.cs)
- EnemyGenerationSwitch を適当に複製 (duplicate) して並べる。EnemyPrefab を他の敵 (EnemyFollowPlayerPrefab) にしてみたりする。
- 最後の EnemyGenerationSwitch を BossGenerationSwitch という名前にして、次のように編集する
  - Spawn Points の Size を 1 にする
  - Spawn Points の Element 0 に「真ん中の」SpawnPoint をアサインする
  - Enemy Prefab に BossPrefab をアサインする
  - Stop Scroll にチェックを入れ、Scroll Controller に ScrollRoot をアサインする
- ここまでで実行してみる -> スクロールが進んで敵が次々に出てきて、最後にボスが出てくれば OK です。ボス出現時にはスクロールが止まることも確認しましょう。