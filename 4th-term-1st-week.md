# 今日のテーマ

- 2D スケルタル アニメーション

# アセットをダウンロードする

適当なプロジェクトに [2DAnimationAsset.unitypackage](https://github.com/dsuz/unity-game-dev3-2019-2nd-term/raw/master/UnityPackages/2DAnimationAsset.unitypackage) をインポートする。


# スケルタルアニメーションをする前に

1. 部品がバラバラの 2D キャラクターにアニメーションをつける
   - アセットは [2D Simple Character : Swordman](https://assetstore.unity.com/packages/2d/characters/2d-simple-character-swordman-133259) を使う
2. PlayerController2D コンポーネントでキャラクターを操作できる

## 参考

アニメーションを作る（録画モード・レコードモード）やり方については以下が参考になる。

- [Unity入門～アニメーションを行うまで～](https://qiita.com/tanakaharuki/items/d6cf27ff620110d97f5e)
- [簡単に作成できる！Unityでアニメーションを作る方法【初心者向け】](https://techacademy.jp/magazine/9284)
- [ゲームオブジェクトのアニメーション化](https://docs.unity3d.com/ja/2017.4/Manual/animeditor-AnimatingAGameObject.html)

# 2D Animation パッケージを使ってスケルタルアニメーションを作る

1. 2D Animation パッケージを追加する
   - Preview Package であることに注意すること
2. キャラクターのスプライトを[ここ](https://raw.githubusercontent.com/Unity-Technologies/2d-animation-v2-samples/master/Assets/Unity%20Technologies/2D%20Animation%20v2/Samples/3%20Multiple%20Skinned%20Sprites/Sprites/Rikr.png)からダウンロードし、プロジェクトに追加する
3. Sprite Editor から Skinned Editor で Bone, Geometry, Weights を設定する
   - 設定する Bone は pelvis, back, neck, head, LRshoulder, LRarm, LRhand, LRthigh, LRleg, LRfoot
   - Geometry, Weights はとりあえず Auto で設定する
4. Sprite のアセットをシーンに置いて、Sprite Skin コンポーネントを追加し、Create Bones ボタンをクリックする
5. パーツを集合させてキャラクターにして、アニメーションを設定する
6. 程よい頃合いに Geometry, Weight, Depth を設定する
7. PlayerController2D コンポーネントでキャラクターを操作できる

## 参考

2D Animation については以下が参考になる。

- [2D Animation パッケージスターティングガイド](https://blogs.unity3d.com/jp/2018/11/09/getting-started-with-unitys-2d-animation-package/)
- [Unity2018標準のボーンアニメーションでいらすとやを動かす](https://qiita.com/naninunenoy/items/54d0f3e9a4949a7cc696) - 2D IK パッケージについての解説もある
- [【Unity】2D Animation（v2）でボーンベースで動くキャラクターを作る](http://tsubakit1.hateblo.jp/entry/2018/12/26/232238)
- [「いらすとや」を本気でSpineアニメーションさせてみた](https://blog.nagisa-inc.jp/archives/2334)
- [2d-animation-v2-samples (サンプルプロジェクト)](https://github.com/Unity-Technologies/2d-animation-v2-samples)

  