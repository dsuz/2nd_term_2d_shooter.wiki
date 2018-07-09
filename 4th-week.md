# ボスを作る
- ボスのスプライトは http://gramteril.blog.fc2.com/blog-entry-262.html の https://blog-imgs-70-origin.fc2.com/g/r/a/gramteril/gramteril051003b.gif を使う
- 上記の gif ファイルをローカルに保存して、Unity のプロジェクトにインポートする
- インポートしたファイルの名前を gramteril051003b -> Boss に変える
- Boss スプライトの Pixels Per Unit を 30 に変える
- Boss のスプライトをシーンにドラッグ＆ドロップする

# ボスの当たり判定を作る
- Hierarchy の Boss に Rigidbody 2D と Circle Collider 2D を追加し、Rigidbody 2D の Gravity Scale を 0 に変える
- Circle Collider 2D の Radius を小さくしてボスの中心の穴に当たり判定があるようにする。シーンビューでコライダーの gizmo を見ながら調整すること。
- Circle Collider 2D の Is Trigger をオンにする
- 新しい C# スクリプトを BossController という名前で作る
- BossController の実装を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/80418644139d8764f8a6e91dc2fd583958379892/Assets/BossController.cs)
- Boss に BossController コンポーネントを追加する

# 実行確認してみる
- Hierarchy ウインドウの EnemyGenerator を無効にして、他の敵が出てこないようにして実行する
- 弾を 10 発当てて、Console に "Boss is Dead." と表示されれば OK です

# 爆発の演出を加えてみる
- BossController に実装を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/5426f67d6165c0ad0f2abd54a5ec7a946e386e77/Assets/BossController.cs)
- Boss Controller の Small Explosion に Assets の SmallExplosionEffect をアサインする
- Boss Controller の Big Explosion に Assets の BigExplosionEffect をアサインする
- ここまでで実行してみる -> 一発当てる事に小さい爆発エフェクトが再生され、ボスがやられたら大きい爆発エフェクトが繰り返し再生されれば OK です

# シーンを遷移させる
- メニューの [File] -> [Build Settings...] から [Scenes In Build] に現在作っているシーンを追加する
- [Simple Fade Scene Transition System](https://assetstore.unity.com/packages/tools/particles-effects/simple-fade-scene-transition-system-81753) をインポートする
- BossController に実装を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/c8a80e52bdab21b944bf0de9e703562e115809f9/Assets/BossController.cs)
- ここまでで実行してみる -> ボスを倒したら画面がフェードアウトし、同じシーンがフェードインしてくれば OK です

# ボスを登場させる
- シーン内のボスを画面上部の見えない所に移動させる
- ボスの最終移動地点に空の GameObject を作り、名前を GameObject -> BossAnchor に変える
- [iTween](https://assetstore.unity.com/packages/tools/animation/itween-84) をインポートする
- BossController に実装を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/143d93be108a712e9275a1fd00c8ce2963e3cf19/Assets/BossController.cs)
- Boss の Boss Anchor に BossAnchor をアサインする
- ここまでで実行してみる -> 実行したらボスが画面外から出現し、BossAnchor で止まれば OK です

# ボスに弾を吐かせる
- 弾の発射ポイントとなる GameObject をいくつか Boss の子オブジェクトとして作り、名前を Muzzle*n* (*n* = 1, 2, ...) に変える
- BossController に実装を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/f78fc046d56e0e45a3610eaa1e788dc0d2dce736/Assets/BossController.cs)
- Boss の Boss Controller - Muzzles に Muzzle*n* をアサインする
- Boss の Boss Controller - Bullet Prefab に Assets の EnemyBulletPrefab をアサインする
- ここまでで実行してみる -> ボスが弾を吐きながら現れて、倒したら弾を出さなくなれば OK です

# プレハブ化する
- 最後に、Boss をプレハブ化してプレハブ名を Boss -> BossPrefab に変更しておく