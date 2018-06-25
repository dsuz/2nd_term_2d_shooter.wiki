# 敵を作り、弾を飛ばす
* 敵を作る。/Assets/Sprites/RestoSpaceShip/Spaceship_4 を Hierarchy ウインドウにドラッグ＆ドロップする
* Spaceship_4 -> Enemy01 に名前を変える
* Enemy01 に Rigidbody2D を追加し、Inspector から Rigidbody 2D コンポーネントの Gravity Scale を 0 にする
* オブジェクトの位置を調整する。Inspector から Player の Transform.Position.Y を大きくする。Enemy01 の Transform.Position.Y を小さくする。これにより画面の上の方に Enemy01 が、下の方に Player が表示されるようにする。
* 弾を作る。/Assets/Sprites/RetroBullet/Bullet_1 を Hierarchy ウインドウにドラッグ＆ドロップするして、名前を Bullet_1 -> EnemyBullet に変える
* EnemyBullet に Rigidbody2D を追加し、Inspector から Rigidbody 2D コンポーネントの Gravity Scale を 0 にする
* 弾を制御するスクリプトを作る。新しいスクリプトを作り、EnemyBulletController と名前を付ける。
* [EnemyBulletController](https://github.com/dsuz/2nd_term_2d_shooter/blob/1f5acd9dd2c122b14211a5b4f1835ff714d2086d/Assets/EnemyBulletController.cs) に実装を追加する
* EnemyBullet に EnemyBulletController を Add Component する
* ここまでで実行してみる -> 画面上の EnemyBullet が Player に向かって飛んでいけば OK です。Player や EnemyBullet の位置を変えて実行してみたり、EnemyBullet オブジェクトの EnemyBulletController コンポーネントの Speed の値を変えて弾の飛ぶスピードが変わることを確認してみましょう。

# 敵が定期的に弾を出すようにする
* 弾をプレハブ化する。EnemyBullet を Project ウインドウにドラッグ＆ドロップして、名前を EnemyBullet -> EnemyBulletPrefab に変える。Hierarchy ウインドウの EnemyBulletPrefab は削除する
* 新しいスクリプトを作り、EnemyController と名前を付ける
* [EnemyController](https://github.com/dsuz/2nd_term_2d_shooter/blob/3533c7001f3795700b95bf97ea499db0cc140b3c/Assets/EnemyController.cs) に実装を追加する
* Enemy01 に EnemyController を Add Component する。Inspector から Enemy01 の EnemyController コンポーネントの Bullet Prefab に EnemyBulletPrefab を設定する
* ここまでで実行してみる -> Enemy01 から定期的に弾が発射されれば OK です。実行中に Player や Enemy01 を動かしたり、Shot Interval を変えたりしてどういう動きをするか確認してみましょう。

# 弾が当たったら敵が消えるようにする
* Hierarchy ウインドウ内の Player, Enemy01 また Project ウインドウ内の BulletPrefab, EnemyBulletPrefab にそれぞれ Circle Collider 2D コンポーネントを追加する。プレハブに対してこの作業をする時は一度 Hierarchy ウインドウにドラッグ＆ドロップするとやりやすい
* 各 Circle Collider 2D コンポーネントを Trigger モードに設定し、位置と大きさを調整する。Gizmo が邪魔な場合は大きさなどを調整すること
* BulletPrefab, EnemyBulletPrefab に関してはプレハブを更新すること。Hierarchy ウインドウ内のプレハブのインスタンスを編集して、Apply を押すことで変更を保存することができることを覚えておくこと
* EnemyController に OnTriggerEnter2D を追加して、弾に当たったら消える処理を追加する [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/2507e6c541e87e312a06c95e447470c3bdef2f87/Assets/EnemyController.cs)
* ここまでで実行してみる -> Player が Enemy01 に体当たりしても何も起きないが、弾を当てたら消えることを確認しましょう。

# 敵が動くようにする
* 新しいスクリプトを作り、ObjectMovingController と名前を付ける
* [ObjectMovingController](https://github.com/dsuz/2nd_term_2d_shooter/blob/c90b3fdd3b6f14c9083c79605562fc20e0a518d8/Assets/ObjectMovingController.cs) の実装を追加する
* Enemy01 に ObjectMovingController を Add Component する
* ここまでで実行してみる -> そのまま実行したら、敵がまっすぐ下に降りて行ってある程度経ったら消えることを確認できれば OK です。Enemy01 の Object Moving Controller の Move Type や Speed を変えて実行し、動きが変わることも確認してみましょう。

# 敵が沸く (spawn) ようにする
* Hierarchy ウインドウの Enemy01 を Project ウインドウにドラッグ＆ドロップし、Move Type が Straight Down になっていることを確認し、名前を EnemyStraightDownPrefab に変更する。Project ウインドウ内の EnemyStraightDownPrefab を選んで、メニューの [Edit] -> [Duplicate] を選んでプレハブを複製し、複製されたプレハブの名前を EnemyStraightDownPrefab 1 -> EnemyFollowPlayerPrefab に変える。EnemyFollowPlayerPrefab の Move Type を Follow Player に変える。Hierarchy ウインドウ内の EnemyStraightDownPrefab は削除する
* Hierarchy ウインドウから Create Empty して、作られた GameObject を「敵を spawn させたい場所」に移動する。GameObject の名前を SpawnPoint に変える。SpawnPoint を複数作る
* もう一度 Create Empty して、作られた GameObject の名前を EnemyGenerator に変える
* 新しいスクリプトを作り、EnemyGenerationController と名前を付ける
* [EnemyGenerationController](https://github.com/dsuz/2nd_term_2d_shooter/blob/cdcc1d2adf973458e877a75f0ea7c866c3012b7b/Assets/EnemyGenerationController.cs) に実装を追加する
* EnemyGenerator に EnemyGenerationController を Add Component する
* Hierarchy ウインドウ内の EnemyGenerator オブジェクトを選び、Inspector から Enemy Generation Controller コンポーネントの Spawn Points と Enemy Prefabs を設定する
* ここまでで実行してみる -> 敵が Enemy Generation Interval（秒）おきに次々と沸いてくれば OK です。

# 弾の調整
* 自分と敵の弾が同じなので、自分の発射する弾の絵を変える。BulletPrefab プレハブの設定を Inspector から次のように変える。Sprite Renderer の Sprite を Bullet_1 -> Bullet_0 に変える。Inspector 内の Sprite の設定値の側にある◎をクリックしてオブジェクト ピッカーを使うのが楽です。
* 敵の出す弾がいつまでも消えないので、EnemyBulletController に弾を消す処理を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/1fa7e7435f560f5b0f16018760fcb090f48220a6/Assets/EnemyBulletController.cs)
* ここまでで実行してみる -> 発射する弾の見た目が変わり、敵が出した弾が消えれば OK です。

# 敵や弾に当たったらプレイヤーが死ぬ（消える）ようにする
* メニューから [Edit] -> [Project Settings] -> [Tags and Layers] を選び、Tags に "Enemy", "EnemyBullet" というタグを追加する
* EnemyBulletPrefab の Tag を EnemyBullet に、EnemyFollowPlayerPrefab, EnemyStraightDownPrefab の Tag を Enemy に変える
* PlayerController に OnTriggerEnter2D を追加して、Player が Enemy, EnemyBullet タグを設定されたオブジェクトに当たったら消える処理を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/4050bab93b3195cf8d87a73f9ef72ed8c0827275/Assets/PlayerController.cs)
* ここまでで実行してみる -> 敵または敵の弾に当たったらプレイヤーが消えたら OK です。Player オブジェクトの PlayerController コンポーネントの God Mode をチェックして無敵になることも確認しましょう。プレイヤーが死んだら弾や敵に問題が起きますが、これらは後で対応します。今は God Mode にしておいてください

# 音の演出を加える
* BulletPrefab に Audio Source コンポーネントを追加し、AudioClip に /Assets/8BitSounds/Explosion1 を設定し、Play On Awake のチェックを外す
* BulletController に、敵に当たったら AudioClip を鳴らす処理を加える[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/b6136eba89aa58cd1153d82d33ad7a6083e3e8df/Assets/BulletController.cs)
* ここまでで実行してみる -> 敵に弾が当たったら爆発音が鳴れば OK です

# パーティクルの演出を加える
* [Unity Particle Pack](https://assetstore.unity.com/packages/essentials/asset-packs/unity-particle-pack-73777) をプロジェクトにインポートする
* EnemyController に爆発のエフェクトを出す処理を加える[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/c75aa31a255a56fcc3e1fe57a84fb82f97b6d65b/Assets/EnemyController.cs)
* EnemyFollowPlayerPrefab, EnemyStraightDownPrefab の Enemy Controller コンポーネントの Explosion Prefab に /Assets/EffectExamples/FireExplosionEffects/Prefabs/SmallExplosionEffect を追加する（オブジェクト ピッカーを使うと楽です）
* /Assets/EffectExamples/FireExplosionEffects/Prefabs/SmallExplosionEffect の Particle Systems の設定が Looping になっているので、これをはずす。SmallExplosionEffect プレハブの子オブジェクトの Looping も外す
* ここまでで実行してみる -> 敵に弾が当たったら、爆発エフェクトが「一度だけ」再生されれば OK です
* 爆発を小さくしたい場合は、SmallExplosionEffect の Transform.Scale を小さくしましょう