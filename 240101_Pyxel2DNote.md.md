## 物理エンジンPyxel2D開発記

### 2024-01-01

年末年始に，「[JavaScriptで簡易物理エンジンを実装する](https://book.impress.co.jp/books/1122101041)」という書籍を読んでました．
練習も兼ねて，[簡易物理エンジン](https://thinkit.co.jp/article/8466)をpythonに移植して，pyxelで表示しようとしています．
見栄えがよくなったら，また公開するかもしれないです．

### 2024-01-09

年末年始に本屋で立ち読みした書籍に，JavaScriptで簡易物理エンジンを書く方法が紹介されていました．
そこで，Pythonに移植してみることにしました．
本日の作業進捗です．
- ベクトルクラス実装(Vec.py)
- 定数実装(Const.py)

### 2024-01-10

本日の作業進捗です．
- 矩形エンティティ実装(RectangleEntity.py)
- 線エンティティ実装(LineEntity.py)

### 2024-01-11

本日の作業進捗です．
- 円エンティティ実装(CircleEntity.py)
  - 円と線の衝突処理を実装
  - 円と線のデモ(Tiny2d.py)

### 2024-01-17

本日の作業進捗です．
- 円エンティティ実装(CircleEntity.py)
  - 円(動的)と円(動的)の衝突処理を実装
  - 円と矩形の衝突処理を実装
  - 線エンティティで実装していた枠を矩形エンティティに変更(Tiny2d.py)

### 2024-01-23

本日の作業進捗です．
- 円(静的)と円(動的)の衝突処理を実装
- 中央に大きな円を置いたデモ(Tiny2d.py)

### 2024-01-24

本日の作業進捗です．
- 円に色属性を追加
- サンプルデモが完成(Demo.py)

### 2024-01-27

デモが完成しました．

<img src="https://github.com/jay-kumogata/Pyxel2D/blob/main/screenshots/Demo03.gif" width=275>

### 2024-03-21

[オリジナル](https://book.impress.co.jp/books/1122101041)のデモは，550x500ピクセルでした．
ピクセル数を1/5に変更してみました．

<img src="https://github.com/jay-kumogata/Pyxel2D/blob/main/screenshots/Demo04.gif" width=275>

### 2024-03-29

[オリジナル](https://book.impress.co.jp/books/1122101041)でも紹介されていたパチンコゲームをPyxelに移植しました．
レトロな色調に変更しています．
パチンコ玉を弾いて，下のバーに当てると10点入ります．

<img src="https://github.com/jay-kumogata/Pyxel2D/blob/main/screenshots/Pachinko01.gif" width=275>

### 2024-04-01

少し空き時間ができたので，Peg Gameも作りはじめました．
杭を打って，玉が発射するところまで完成しました．
発射するキーがオートリピートになり，大量に玉がでるようになってしまいました．

### 2024-04-02

午後に空き時間ができたので，続きを作りました．
まず，玉が出る向きを変更できるようにしました．
self.dirという変数に角度(ラジアン)を代入するようにしています(0からπまで)．
計算機の座標系は上下が反転なので，それで砲台が下を向くようになります(文字だと判りづらいかもしれません)．
Pyxelの場合，矩形を回転させることができません．まじめに座標を回転させて，砲台を線で描画することにしました．
経過時間とスコアを表示するようにしました．
色々と追加して，ゲームとして成立するようになりました．

<img src="https://github.com/jay-kumogata/Pyxel2D/blob/main/screenshots/Peg03.gif" width=320>

### 2024-04-12

[オリジナル](https://book.impress.co.jp/books/1122101041)でも紹介されていたパチンコゲームをPyxelに移植しました．
レトロな色調に変更しています．
球を発射して，すべての杭に当たるまでの時間を競うゲームです．

<img src="https://github.com/jay-kumogata/Pyxel2D/blob/main/screenshots/Peg02.gif" width=320>

以上