# チェック項目
- [ ] 処理フェーズと描画フェーズを分けているか？
- [ ] 不要な変数や関数はないか？
- [ ] 読みやすいコードになっているか？
- [ ] マジックナンバーを使用していないか？
- [ ] 関数やクラスを用いて処理を共通化しているか？
- [ ] コメントは適切に書かれているか？

# UML図
graph TD
    A[Christmas] -->|Get money| B(Go shopping)
    B --> C{Let me think}
    C -->|One| D[Laptop]
    C -->|Two| E[iPhone]
    C -->|Three| F[fa:fa-car Car]