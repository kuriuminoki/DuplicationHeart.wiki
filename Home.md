# チェック項目
- [ ] 処理フェーズと描画フェーズを分けているか？
- [ ] 不要な変数や関数はないか？
- [ ] 読みやすいコードになっているか？
- [ ] マジックナンバーを使用していないか？
- [ ] 関数やクラスを用いて処理を共通化しているか？
- [ ] コメントは適切に書かれているか？

# 予定
## API側
* 攻撃機能実装(近距離、遠距離)
  * 貫通弾や直進弾、放物線を描く弾など様々。とりあえず１種類だけ作っておき、キャラのアイデアを考えた後に追加した方がよさそう。
  * BoxObjectの集合体で複雑な当たり判定の攻撃も実現
  * 意外と斬撃が大変そう。当たり判定(Object)の変化とキャラ(Character)の変化を同期させる必要アリ。具体的には、当たり判定の変化に伴ってキャラのアニメーションや状態も変化するため。いっそのこと、1フレームごとに当たり判定を削除し、キャラが当たり判定を作り直すのもあり？
* 会話機能実装
* しゃがみ機能実装
* AI実装(敵用、会話待機用、仲間用) ボスは個別に作るかも。でもActionやControllerだけ作ればよい。
* 主人公のスキル実装
* ストーリー進行機能実装(イベントの管理)
## UI側
* 絵を描く
* 効果音追加
* キャラクター描画
* オブジェクト描画
* 背景描画
* キャラクターの体力描画
* 会話イベント中のキャラとセリフ描画
* 主人公のスキル発動時の演出

# 設計（API側）
* Gameクラス：
  > イベントなどを発生させ、ゲームを進める。ゲーム本体。ストーリーに合わせてWorldクラスに戦闘や会話の命令を行う。
* Worldクラス：
  > ゲーム内のキャラが活動する世界そのもの。キャラや壁や床などを所持しており、Worldクラスはキャラを戦わせたり、会話させたりできる。
* CharacterControllerクラス：
  > キーボードの入力や敵キャラのAIを用いてキャラクターを操作する。キャラを動かすには必ずこれを使う必要がある。
* CharacterActionクラス：
  > キャラクターを動かす。CharacterControllerとCharacterの中間に位置する。重力などの物理演算を適用してキャラを動かす。キャラを動かすには必ずこれを使う必要がある。CharacterControllerのみがこのクラスのインスタンスを使用する。
* Characterクラス：
  > キャラクターのデータを所持するクラス。例えばHPや現在位置、現在話しているセリフなどを所持する。データの更新や取得をするゲッタとセッタを持つ。また、画像をセットすると自動的に画像のサイズを取得する。このデータは当たり判定などに使える。
* Talkクラス：
  > キャラクターに発言させるクラス。具体的にはセリフや表情（画像）をセットする。キャラクターに発言させるには必ずこれを使う必要がある。
* TalkControllerクラス：
  > キャラクターの発言を制御するクラス。具体的にはキーボードの入力や時間経過で発言を終わらせる。キャラクターに発言させるには必ずこれを使う必要がある。
* Objectクラス：
  > 壁や床、攻撃などのあらゆる当たり判定を制御する基底クラス。当たり判定は長方形で表され、このクラスは４点の座標を所持する。これを継承したクラスは当たり判定の形を三角形などに上書きできる。

# UML図(API側)
```mermaid
classDiagram
  class Game {
    +void ストーリーを進める()
  }

  class World {
    +void キャラに戦わせる()
    +void キャラに会話させる()
  }

  class Controller {
    +virtual void 歩かせる()
    +virtual void ジャンプさせる()
    +virtual Object* 攻撃させる()
  }

  class KeyboardController {
    -Keyboard キーボード
    +void 歩かせる()
    +void ジャンプさせる()
    +Object* 攻撃させる()
  }

  class Action {
    #int state
    +virtual void 歩く()
    +virtual void ジャンプする()
    +virtual Object* 攻撃する()
  }

  class ActionA {
    -const int 重力加速度
    +void 歩く()
    +void ジャンプ()
    +Object* 攻撃する()
  }

  class Character {
    -int X座標
    -int Y座標
    -int 表示する戦闘画像
    -String セリフ
    -int 今何文字目まで話したか
    -int 表示する発言画像
    +virtual void 表示画像変更()
  }

  class CharacterA {
    -int 画像1, 画像2, ・・・
    +virtual void 表示画像変更()
  }

  class Talk {
    +void 発言する()
    +void 表情を変える()
  }

  class TalkController {
    +void 発言させる()
    +void 表情を変えさせる()
  }

  class Object {
    int X1座標
    int X2座標
    int Y1座標
    int Y2座標
    + virtual void キャラとの当たり判定
  }

  class ObjectA {
    +void キャラとの当たり判定
  }

  Game o-- World
  Game o-- Character

  World o-- Controller
  World o-- TalkController
  World o-- Object

  Controller <|-- KeyboardController
  Action <|-- ActionA
  Character <|-- CharacterA
  Object <|-- ObjectA

  Controller o-- Action
  Action o-- Character
  TalkController o-- Talk
  Talk o-- Character
```

# UML図(UI側)
```mermaid
classDiagram
  class Game {
    +void ストーリーを進める()
  }

  class GameDrawer {
    +void ゲームを描画()
  }

  class WorldDrawer {
    +void 世界を描画
  }

  class World {
    +void キャラに戦わせる()
    +void キャラに会話させる()
  }

  class CharacterDrawer {
    +void キャラを描画
  }

  class Character {
    -int X座標
    -int Y座標
    -int 表示する戦闘画像
    -String セリフ
    -int 今何文字目まで話したか
    -int 表示する発言画像
    +virtual void 表示画像変更()
  }

  class ObjectDrawer {
    +void オブジェクトを描画
  }

  class Object {
    int X1座標
    int X2座標
    int Y1座標
    int Y2座標
    + virtual void キャラとの当たり判定
  }

  class ObjectA {
    +void キャラとの当たり判定
  }

  class CharacterA {
    -int 画像1, 画像2, ・・・
    +virtual void 表示画像変更()
  }

  Game o-- World
  CharacterDrawer o-- Character
  GameDrawer o-- WorldDrawer
  GameDrawer o-- Game
  WorldDrawer o-- CharacterDrawer
  WorldDrawer o-- ObjectDrawer
  WorldDrawer o-- World
  World o-- Character
  World o-- Object
  ObjectDrawer o-- Object

  Character <|-- CharacterA
  Object <|-- ObjectA
  
```

# メモ
## 当たり判定はどうするか？
> * Objectクラスを基底クラスとして、床や壁を表すクラスを作る。
> * 攻撃やギミックなど、キャラクターとのあたり判定を考えるものはすべてObjectクラスを継承する。
> * WorldクラスがすべてのObjectインスタンスを所持する。
> * WorldクラスはObjectインスタンスのメソッドに、所持するCharacterControllerを引数で渡す。
> * あとはObjectインスタンスがメソッド内で当たり判定を計算し、渡されたCharacterControllerを使ってCharacterに変化を与える。（地面への着地や攻撃のヒットなど）
> * 一方で、攻撃を与える側のCharacterについては、WorldクラスがCharacterControllerのメソッドを使ってCharacterに攻撃をさせ、攻撃の当たり判定を表すObjectインスタンスを戻り値として受け取る。

## UI側はAPI側が使うインスタンスに更新を行えないようにする。
> * 例えばUI側がControllerを使ってCharacterを操作できないようにする。
> * 具体的には、UI側は基本的にControllerなどは所持せず、Domainだけを使うようにする。
> * しかしどうしても必要な場合はconstで所持する。
> * 自分の記憶が間違っていなければ、constのインスタンスは、constが付与されたメソッドしか呼び出せないはず。C++の復習が必要。

## 毎フレームのキャラの動き
1. 前処理（いったん宙に浮かせる、など）Controller::init()
3. 当たり判定（地面についているか、など）Object::atari(Controller* controller)
2. 操作（キーボードの入力、など）Controller::control()
4. キャラを動かす（座標の移動、など）Controller::action()