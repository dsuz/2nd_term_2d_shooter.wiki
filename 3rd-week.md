# 本日のテーマ
- 前回の続き
- 弾の種類を増やしてみる
    1. チャージショット
    1. レーザー

# プレイヤーがいなくなった時の処理
- 以下の３つのスクリプトを修正し、プレイヤーがいなくなった時に NullReferenceException が出ないようにする
	- EnemyGenerationController [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/cd678ad71f4920346699c50651db449a8143deb8/Assets/EnemyGenerationController.cs)
	- EnemyController [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/cd678ad71f4920346699c50651db449a8143deb8/Assets/EnemyController.cs)
	- ObjectMovingController [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/cd678ad71f4920346699c50651db449a8143deb8/Assets/ObjectMovingController.cs)
- ここまでで実行してみる -> プレイヤーがいなくなった時にも NRE が記録されなければ OK です

# ゲームオーバーの演出を追加する
- 画面中央に UI オブジェクトの Text を追加し、MessageText に名前を変える
- PlayerController を修正する [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/2c3ae85b23b0f749e0d747c5dee9e59a4c122ae9/Assets/PlayerController.cs)
- Hierarchy ウインドウから Player オブジェクトを選び、Inspector から Player Controller コンポーネントの以下の項目にオブジェクトをアサインする
	- Message Text に MessageText をアサインする。オブジェクトピッカーを使うと楽です。
	- Explosion Prefab に BigExplosionEffect をアサインする
	- Explosion Audio Clip に Explosion2 をアサインする
- BigExplosionEffect プレハブの Particle System の Looping を外す。先週同様、子オブジェクトの Looping も外すこと。
- ここまでで実行してみる -> プレイヤーがやられた時に爆発して GAME OVER と表示されれば OK です

# 爆発の Particle が消えるようにする
- ParticleObjectSweeper を新規に作る [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/1c0114481fc53961502d9ad2dd1be03a746b02f9/Assets/ParticleObjectSweeper.cs)
- SmallExplosionEffect プレハブに ParticleObjectSweeper コンポーネントを追加する
- ここまでで実行してみる -> 敵を撃墜し、SmallExplosionEffect（のクローン）が消えたら OK です

# チャージショットを作る
- PlayerController を修正する [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/6739279c93cd13aeaa0e7b14b09b8f4e1a73d5e7/Assets/PlayerController.cs)
- ここまでで実行してみる -> ショットボタンを長押しして離したら弾が大きくなれば OK です

# チャージショットにメーターを付ける
- UI の Slider をシーンに追加し、名前を PowerGauge に変える
- PowerGaugeController を作る [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/435cce7df0b820eb176c48e5d8e1c55372aa9a55/Assets/PowerGaugeController.cs)
- PlayerController を編集する [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/435cce7df0b820eb176c48e5d8e1c55372aa9a55/Assets/PlayerController.cs)
- Hierarchy ウインドウから PowerGauge オブジェクトを選び、PowerGaugeController コンポーネントを追加する
- PlayerController に PowerGauge をアサインする。オブジェクトピッカーを使うと楽です。
- ここまでで実行してみる -> ショットボタンを長押ししたらゲージが右に移動し、離したら一番左に寄れば OK です

メーター/ゲージに Slider を使うのは標準的なやり方です。以下のようなページを参考にゲージをカスタマイズしてみましょう。

- [SliderでHPバーを作る](https://qiita.com/2dgames_jp/items/31435fcef08dcd04c499)
- [Unity で様々なゲージUIを実装する方法](http://www.izayoi.co.jp/blog/20170629-unity-gauge-ui.php)
- その他、slider unity ゲージ などのキーワードで検索するとたくさんページがヒットします

# レーザーを作る
- Create Empty を選んで空の GameObject を作り、名前を Laser に変える
- Laser オブジェクトに Line Renderer コンポーネントを追加し、以下の設定をする
    -  Material に Default-Line を設定する
    -  Positions の Size を 2 にして、Element 0 を （0, 0, 0)、Element 1 を (0, 10, 0) に設定する
    -  Use World Space のチェックを外す
    -  Width を 0.2 くらいにする。好きな太さでよい。
- Laser オブジェクトに Rigidbody 2D コンポーネントを追加し、Body Type を Kinematic に設定する
- Laser オブジェクトに Box Collider 2D コンポーネントを追加し、Is Trigger にチェックを入れる
- Laser オブジェクトに Audio Source コンポーネントを追加し、AudioClip に Explosion1 をアサインして Play On Awake のチェックをはずる
- LaserController を新規に作る [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/3b97f066543901060a1a6304b6aa9fea4039a723/Assets/LaserController.cs)
- EnemyController を編集する [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/3b97f066543901060a1a6304b6aa9fea4039a723/Assets/EnemyController.cs)
- PlayerController を修整する [（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/3b97f066543901060a1a6304b6aa9fea4039a723/Assets/PlayerController.cs)
- Laser をプレハブ化し、名前を LaserPrefab に変える。Hierachy ビューの LaserPrefab は削除する
- Hierarchy ウインドウから Player オブジェクトを選び、Inspector ウインドウから PlayerController コンポーネントの Laser Prefab に LaserPrefab をアサインする
- ここまでで実行してみる -> 右クリックでレーザーが出れば OK です