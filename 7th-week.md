# モバイル対応

## プロジェクトをモバイルに対応させる

### ゲームシーンをモバイルに対応させる

1. GameScene を開く
1. メニューの [File] > [Build Settings...] から Platform に Android を選び、Switch Platform ボタンを押す
1. メニューの [Assets] > [Import Package] > CrossPlatformInput をインポートする
1．/Assets/Standard Assets/CrossPlatformInput/Prefabs/MobileSingleStickControl を Hierarchy にドラッグ＆ドロップする
1. 画面にバーチャルスティックとボタンが表示されない場合は、メニューから [Mobile Input] > [Enabled] を選ぶ
1. MobileSingleStickControl を調整する
    - 子オブジェクトの JumpButton を次のように変更する
        - インスペクタから Button Handler の Name を Fire1 に変える
        - 名前を JumpButton > Fire1Button に変える
        - 子オブジェクトの Text に対して、Text コンポーネントの Text を Jump > Fire1 に変えるか、削除する
        - Fire1Button を duplicate して名前を Fire2Button にし、Button Handler の Name を Fire2 に変えて、Fire1Button と Fire2Button が重ならないように位置を調整する
1. PlayerController を編集し、Input クラスで入力を取得しているところを CrossPlatformInput に変える[（コード）](https://github.com/dsuz/2nd_term_2d_shooter/blob/a2e8c8808dcd8959f73b33b3b17c778fe53db1c2/Assets/PlayerController.cs)[（差分）](https://github.com/dsuz/2nd_term_2d_shooter/commit/a2e8c8808dcd8959f73b33b3b17c778fe53db1c2#diff-f35d02ea5f96e605002d9d73bd86b9c1)

### タイトルシーンをモバイルに対応させる

1. Title シーンを開く
1. Hierarchy から Canvas オブジェクトを選び、インスペクタから Canvas Scaler の設定を変える
    - UI Scale Mode を Scale With Screen Size に変更する
    - Reference Resolution をボタン・文字が適切な大きさになるように調整する
        -  私のプロジェクトでは 360 : 640 でちょうどよかったです

## Android SDK, JDK をインストールし、Unity を設定する

## Unity Remote を使ってスマホに画面を出す

1. スマホにアプリ (Unity Remote 5) をインストールする
1. メニューの [File] > [Build Settings...] から Platform に自分のスマホの OS を選んで Switch Platform する
1. メニューの [Edit] > [Project Settings] > [Editor] を選び、Unity Remote の項目を選ぶ
1. シーンを実行する

参照: [「Unity Remote 5」の使い方](https://vracademy.jp/blog/?p=750)

## デバイスにビルドする

1. [Edit] > [Project Settings] > [Player] から以下の項目を変更する
    - Company Name
    - Product Name
    - Package Name
1. メニューの [File] > [Build Settings...] からビルドする

参考: [UnityインストールからAndroidビルドする手順（2018/6/20現在）](https://qiita.com/taroyan/items/2ff7f6aadd640221bde5)