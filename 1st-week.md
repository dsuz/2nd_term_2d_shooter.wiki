# 準備
* プロジェクトを作る 名前：2nd_term_2d_shooter
* 以下のアセットをダウンロード・インポートする
    * [2D Sprites pack](https://www.assetstore.unity3d.com/en/#!/content/73728)
    * [8-bit Sounds Free Package](https://www.assetstore.unity3d.com/en/#!/content/3766)

# プレイヤー（自機）を置き、キー操作で動かせるようにする
* Project ビューから Sprites/RetroSpaceship/Spaceship_0 を Hierarchy ビューにドラッグアンドドロップする → Spaceship_0 オブジェクトが Hierarchy ビューにできるので、名前を Player に変えて、タグを Untagged -> Player に変える
* Player オブジェクトに Rigidbody 2D コンポーネントを追加し、Gravity Scale を 1 -> 0 に変える
* シーンを保存する 名前: GameScene
* 新しい C# スクリプトを作り、名前を PlayerController とする
* PlayerController を実装する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/51f06ebc8f742389ca9f0f6d95a2b917363602fe/Assets/PlayerController.cs)
* Player オブジェクトに PlayerController を追加する
* ここまでで実行してみる -> WASD またはカーソルで Player が移動すれば OK です

# 弾を作る
* Project ビューから Sprites/RetroBullet/Bullet_1 を Hierarchy ビューにドラッグアンドドロップする → Bullet_1 オブジェクトが Hierarchy ビューにできるので、名前を Bullet に変える
* Bullet が見えない場合は Transform の Position をずらす
* Bullet オブジェクトに Rigidbody 2D コンポーネントを追加し、Gravity Scale を 1 -> 0 に変える
* 新しい C# スクリプトを作り、名前を BulletController とする
* BulletController を実装する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/1d942f977a8a2d61032ca432a92624fb4c80ab85/Assets/BulletController.cs)
* Bullet オブジェクトに BulletController を追加する
* ここまでで実行してみる -> 弾が上に飛んでいけば OK です

# キーを押したら弾が飛んでいくようにする
* Hierarchy ビュー上の Bullet オブジェクトをプレハブ化して、プレハブの名前を BulletPrefab に変える。また、Hierarchy ビュー上の Bullet (BulletPrefab) オブジェクトを無効に設定する
* PlayerController に実装を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/4d394fbb7d12eb2944f4138ca286c50ad5ebdd93/Assets/PlayerController.cs)
* Hierarchy ビュー上の Player オブジェクトの Player Controller の設定で、Bullet Prefab にプレハブ BulletPrefab をアサインする
* ここまでで実行してみる -> 左クリックまたはスペースで弾が発射されれば OK です

# 弾を破棄する
* このままでは発射された弾が残り続けてしまうので、BulletController を修正して[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/d7a037f7d29bdd932f40f2cce7046ccdf78397a5/Assets/BulletController.cs)ある程度弾が飛んだら弾のオブジェクトを消すようにする
* ここまでで実行してみる -> 発射された弾がある程度経ったら消えてくれれば OK です

# 発射音をつける
* Hierarchy の Player オブジェクトに Audio Source コンポーネントを追加し、Play On Awake のチェックをはずして、Audio Clip に /8BitSounds/Shoot2 をアサインする
* 音を鳴らすように PlayerController に実装を追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/95072a93b355d043efd960f37398694ec3bc4b55/Assets/PlayerController.cs)
* ここまでで実行してみる -> 弾が発射される時に音が鳴れば OK です
