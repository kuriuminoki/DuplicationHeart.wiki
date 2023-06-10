# チェック項目
- [ ] 処理フェーズと描画フェーズを分けているか？
- [ ] 不要な変数や関数はないか？
- [ ] 読みやすいコードになっているか？
- [ ] マジックナンバーを使用していないか？
- [ ] 関数やクラスを用いて処理を共通化しているか？
- [ ] コメントは適切に書かれているか？

# UML図
```mermaid
classDiagram
  class Controller {
    +virtual void 歩かせる()
    +virtual void ジャンプする()
  }

  class KeyboardController {
    -Keyboard キーボード
    +void 歩かせる()
    +void ジャンプする()
  }

  class Action {
    #int state
    +virtual void 歩く()
    +virtual void ジャンプ()
  }

  class ActionA {
    -const int 重力加速度
    +void 歩く()
    +void ジャンプ()
  }

  class Character {
    -int X座標
    -int Y座標
    -int 表示する画像
    +virtual void 表示画像変更()
  }

  class CharacterA {
    -int 画像1, 画像2, ・・・
    +virtual void 表示画像変更()
  }

  Controller <|-- KeyboardController
  Action <|-- ActionA
  Character <|-- CharacterA

  Controller o-- Action
  Action o-- Character
```