# 今日のテーマ

- IK

# まず試してみる

1. 適当なプロジェクトに [Unity-chan!](https://assetstore.unity.com/packages/3d/characters/unity-chan-model-18705) をインポートする（AutoBlink.cs のエラーが出る行はコメントアウトして対応する）
2. 追加で [IK.unitypakage](https://github.com/dsuz/unity-game-dev3-2019-2nd-term/raw/master/UnityPackages/IK.unitypackage) をインポートする
3. シーン Scenes/IK/IK を開く
4. 画面内のキャラクターに設定されている Animator Controller に対して以下の設定をして、IK を渡すようにする
   - ![](https://user-images.githubusercontent.com/4126881/70729365-6f460f00-1d46-11ea-9678-8e1bfa0832de.png)
5. シーンを実行して箱を押すと手が前に出ることを確認する

# IK の仕組み

- スクリプトで右手と左手を PushPoint に持ってくるようにしている
- IK には Position/Rotation をセットすることができる
- IK のウェイト (0~1) を設定すると、どの程度 IK に引っ張られるかを設定できる
- IK を有効にするには Animator Controller で IK Pass を設定しなければならない
- どこに IK が設定されているかは Avatar で設定されている
  - つまり Rig の Animation Type が Humanoid でなければならない
- 「どこを見ているか」を設定することもできる
  - Animator.SetLookAtPosition(Vector3 lookAtPosition) で指定できる

# 課題１

サンプルのシーンでは両手の IK ターゲットが同じ Transform であるため、IK がアクティブになった時に両手が同じ場所にセットされてしまう。これを両手が離れた位置に（自然に物を押すような位置に）なるように設定し、調整せよ。

## ヒント

Transform を追加して右手用と左手用の IK ターゲットを別々に設定すればよい。

# 課題２

サンプルのシーンでは IK のウェイトが固定値であるため、アクティブになると瞬間的に腕の位置が切り替わってしまう。これを滑らかに腕を上げるように修正せよ。

## ヒント

スクリプトを修正する必要がある。IK がアクティブの時は 0 から 1 へ徐々に値が変化し、非アクティブの時は 1 から 0 へ徐々に値が変化するようにすればよい。

# 参考

IK については以下が参考になる。

- [IKを使ってモーションの一部をオブジェクトに追従させる](http://light11.hatenadiary.com/entry/2019/04/24/010715#Humanoid%E3%81%AE%E3%81%BF%E3%81%AE%E6%A9%9F%E8%83%BD)
- [UnityのIKを使って物を運ぶアニメーション](https://gametukurikata.com/animationanimator/bringik)
- [UnityのIKで地面の形に合わせて足がつくようにした](https://qiita.com/JGS_Developer/items/9798ab28a5e1d82c6ff4)

Humanoid 以外のモデルに IK を使いたい場合は、以下の記事で紹介されている Animation Rigging を使えば同じようなことができる。

- [Animation Rigging、人型以外のキャラクターにもIKを！](http://tsubakit1.hateblo.jp/entry/2019/05/07/231419)