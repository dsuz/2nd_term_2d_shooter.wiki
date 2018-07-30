# 今回やること
- タイトル画面を作る
- ゲームオーバー時にタイトルに戻る
- 現状ではプレイヤーが画面外に移動できてしまうが、それをできないようにする
- 新しい「敵の動き」を作る

# 実装手順
## タイトル画面を作る
### 基本機能を作る
- 新しいシーンを作り、Title という名前で保存する
- メニューの [File] -> [Build Settings...] から [Scenes In Build] に Title シーンを追加する（これをしておかないと、遷移ができない）
- シーン上の適当な位置に Button を配置する（オブジェクトを作って Reset Position すれば中央に配置されます）
- TitleManager スクリプトを新しく作ってコードを追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/c30fe34f89edfbaad61b3683f192da00dce68f83/Assets/TitleManager.cs)
- Create Empty して名前を TitleManagementObject に変えて、TitleManager コンポーネントを Add Component する
- Button の On Click() に TitleManagementObject, TitleManager.LoadScene をアサインし、パラメーターとして GameScene を設定する
- ここまでで実行してみる -> ボタンを押したらゲームが始まれば OK です

### 飾り付ける - 背景画像を付ける
- タイトル画面の背景となりそうな画像をインポートして（今回は http://gahag.net/010063-space-moon/ の画像を使います）、TitleBackground という名前に変える
- TitleBackground の Texture Type が Sprite になっていることを確認する。なっていない場合は Sprite に変える。
- TitleBackground を Project ウインドウから Hierarchy ウインドウにドラッグ＆ドロップして配置し、大きさや位置などを適当に調整する

### 飾り付ける - タイトル文字を付ける
- Asset Store から TextMesh Pro をインポートする[（リンク）](https://assetstore.unity.com/packages/essentials/beta-projects/textmesh-pro-84126)
- メニューの [GameObject] -> [UI] -> [TextMesh Pro -Text] を選んでオブジェクトを作り、作られたオブジェクトの名前を "TextMeshPro Text" から TitleText に変える
- TitleText の位置を適当に調整する - Reset Position してから Rect Transform - Pos Y を大きくするとちょうどよいでしょう
- TitleText の Text Mesh Pro UGUI コンポーネント - TEXT INPUT BOX に New Text という文字列が入っているので、これを適当に変える。ここでは 2D Shooter! に変えます。
- その他の Text Mesh Pro UGUI コンポーネントの設定を変えてみる。以下の設定を変えるとわかりやすいでしょう。
  - Font Asset
  - Material Preset
  - Font Style
  - Color Gradient にチェックを入れ、Gradient (Preset) を変更してみる
  - Font Size は大きくした方がよいでしょう。その時に２行にまたがってほしくない場合などは Alignment を中央に設定し Rect Transform - Width を大きくするとよいでしょう
- TextMesh Pro の詳しい使い方は [TextMeshProの使い方](https://qiita.com/hinagawa/items/b606c6a2fd56d559a375) を参照したり、アセットに付属しているサンプルシーンやプレハブを参考にしてください

### 飾り付ける - ボタンの画像を指し変える
- Button の Image コンポーネント - Source Image を StartIdleSprite に変え、子オブジェクトの Text から "Button" の文字列を削除し、Button の位置や大きさを適当に調整する
- Button の Button コンポーネント - Transition を Sprite Swap に変えて、以下のように項目に対して Sprite をアサインする
  - Highlighted Sprite : StartHoverSprite
  - Pressed Sprite : StartPressSprite
- ここまでで実行してみる -> ボタンの上にマウスポインタを移動した時、ボタンをクリックした時にボタンが変化すれば OK です

## プレイヤーが画面外に移動できないようにする
- Game ウインドウの「ゲームビューコントロールバー」の Aspect ボタン（説明は[マニュアルのゲームビューのページ](https://docs.unity3d.com/ja/current/Manual/GameView.html)にあります）をクリックしてドロップダウンメニューを出し、＋(Add New Item) を選び、以下の設定を追加する
  - Label : 9:16
  - Type : Aspect Ratio
  - Width & Height : 9, 16
- 上記で設定したアスペクト比に切り替えると、Game ウインドウに表示されているゲーム画面が縦長になることを確認する
- Scene ウインドウに切り替えて、Main Camera が撮影している範囲を確認する
- Player に Box Collider 2D を追加し、追加したコライダーの Offset, Size を調整して、自機の当たり判定となっているトリガーより小さくなるくらいにする
- Create Empty して作った GameObject に Box Collider 2D を追加したものを４つ用意して、カメラで映っている範囲を囲むように配置する。新たに Borders という Empty オブジェクトを追加し、４つの透明なコライダーをそれぞれ Left, Right, Top, Bottom という名前で Borders の子にする
- ここまでで実行してみる -> Player を操作して、Borders との当たり判定があるためにカメラで映っている範囲の外側に出られなくなっていれば OK です

## ゲームオーバー時にタイトルに戻る
- PlayerController にコードを追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/7aada9e85473a2ec76fe84bb1b885547f33a9570/Assets/PlayerController.cs)
- ここまでで実行してみる -> Player がやられた時にタイトルに戻ったら OK です

## 新しい敵の動きを作る
- ObjectMovingController にコードを追加する[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/e8dbe4e71f2c846632f17267646d9e96f103c042/Assets/ObjectMovingController.cs)
- EnemyStraightDownPrefab を duplicate して、名前を EnemyLShapeChasePlayerPrefab に変えて、ObjectMovingController コンポーネントの Move Type を L Shape Chase Player に変える
- シーン内に配置した EnemyGenerationSwitch に設定した Enemy Prefab を EnemyLShapeChasePlayerPrefab に変える
- ここまでで実行してみる -> 敵が直角に曲がって自分を追いかけてくる動きをしてくれれば OK です

# その他
- フォルダを整理する
- ビルドする
- モデルの差し替え

# 次回（8/27（月））の準備と連絡
モバイル開発（実行、デバッグ、ビルド）をやってみるために以下の準備をしておいてください。

- モバイル端末 (iOS or Android) を持ってくる
- 端末に Unity Remote 5 というアプリをインストールしておく
- Unity に所有端末用のビルドツールをインストールしておく
- プロジェクトを switch platform しておく

Unity Remote を使うことで、PC/Mac に接続したモバイル端末に実行画面を転送し、またモバイル端末からの入力を受け付けることができます。自分でやってみたい場合は[このページ](https://vracademy.jp/blog/?p=750)に詳しくやり方が説明されているので、やってみてください。