# DrawTheLine  
## 概要  
* マウスや画面のタッチ判定を用いて画面上に線を引く機能の開発  
パッケージのダウンロード(最新版)は[こちら](https://github.com/Ryuki-Arai/DrawTheLine/blob/main/UnityPackage/DrawTheLine_ver.1.0.2.unitypackage?raw=true)  
過去バージョンは[こちら](https://github.com/Ryuki-Arai/DrawTheLine/blob/main/UnityPackage)
<img width="600" alt="GameScreenMovie1" src="https://github.com/Ryuki-Arai/DrawTheLine/blob/main/Picture_README/Screen_Recording_20220702-131347_DrawTheLine.gif">  

## 開発環境  
* Unity2021.3.4f1  
* Microsoft Visual Stdio 2022  

## 仕様

__線の描画__
* LineRendererを用いる
  * マウスや画面のタッチ判定で座標を取り、生成したオブジェクトに反映させる

__当たり判定__
* EdgeCollider2Dを用いる
  * 線の生成と同時にEdgeCollider2DコンポーネントのPoints項目にも座標を反映させる
* インスペクターから使用するかを選択できる。

__このプロジェクトでやりたいこと__
* インスペクターから描画した線が自動的に消えるか否かを選択できるようにする
* 生成時にLineRendererコンポーネントのpositions項目に対する生成時からの経過時間を記録する事で、一定時間後に視点から消えていく様にする
  * 上記のチェック項目が真の時のみこのパラメータを表示する
* 生成する線のオブジェクトに当たり判定を使用するか選択できるようにする

## 遭遇した問題点
* 描画した線を始点から消せない
  * LineRendererはVector3型配列、EdgeCollider2DはVector2型Listであるため、相互の同期した管理や、LineRendererのPosition配列を先頭から消す方法に苦戦した  
**解決方法 : 線のPoint座標をListとして保持し、精製や抹消をList上で管理、各種項目に反映させることで解決**

* EdgeCollider2Dコンポーネントを使用する際、使用ユーザーのレポートサイトが極端に少なく、些細な不具合の修正に時間を取った
  * 本当に[Unityマニュアル](https://docs.unity3d.com/ja/2019.4/Manual/class-EdgeCollider2D.html)くらいしか引っ掛からない
  * **以下に使用したEdgeCollider2Dの項目をまとめておく**

* 特定の条件下でのみインスペクターで値を変更できる属性はUnityの基本機能には無い
  * Unityにおける[属性](https://docs.unity3d.com/ja/2019.4/Manual/Attributes.html)とは、シリアル化やツールチップ等該当変数におけるの制限を視覚的に分かり易くしてくれるGUIの一つ。  
**解決方法：インスペクター拡張を用いて独自のインスペクターを作成した。**

### EdgeCollider2D まとめ

[EdgeCollider2D概要(本当はこういう使い方らしい)](https://miyagame.net/edgecollider2d/)  
**※EdgeCollider2D同士では衝突判定を取らないので注意**

__本プロジェクトで使用した項目__
1. `float EdgeCollider2D.edgeRadius{get; set;}` : 本コライダーは円形に取られる。そのコライダーの半径を指定する。
2. `bool EdgeCollider2D.SetPoints(List<Vector2> points)` : 当たり判定の頂点座標をまとめて指定する。

__ちょっと使いにくいと思ったところ__
1. 必ずSetPoints関数を呼ばないとColliderが新しく反映されない : 頂点座標(Point)の要素数を更新(減)しても最後にSetPointが呼ばれた状態でモノ言わない。LineRendererでは要素の後ろから消えたのに。
  * 曰く、EdgeCollider2Dはアクセスを受けるたびにその配列が更新される仕組みらしい。