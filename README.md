# php-oop-practice

## 概要
COACHTECH 教材 Tutorial 7-3「オブジェクト指向 ハンズオン演習」で作成した成果物です。
ユーザーの名前と年齢を保持する'User'クラスを呈g氏、複数人のインスタンスを生成して自己紹介の出力と成人判定（18歳以上かどうか）を行うプログラムを作成した。

## 使用技術
- PHP 8.2
- Docker / Docker Compose (Nginx)

## 学んだこと
- `class` を用いた設計図の定義と、プロパティ（`$name`、`$age`）およびメソッド（`introduce`、`isAdult`）の実装方法
- コンストラクタ（`__construct`）を使って、インスタンス生成（`new`）と同時に初期値をセットする仕組み
- 真偽値（`true / false`）を返す判定用メソッドを定義し、呼び出し側の `if` 文と組み合わせて出力内容を出し分ける方法
- 
- 取り組んでいる際に、WEBサイトのログインなどで使用していそうな部分だなと感じました

## 動作確認
## 動作確認
1.Dockerコンテナを起動します。
   ```bash
   docker compose up -d
2.ブラウザで以下のURLにアクセスし、3人分の自己紹介と成人判定が正しく出力されることを確認します。http://localhost:8000/7-3-4_hands-on/practice/user.php
