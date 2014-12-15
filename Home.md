`jp1ajs2.unitdef`のWikiにようこそ！
このWikiでは、プロジェクトの`README.md`に書いてある以上のこと──APIに含まれる個別の機能について説明しています。

## ユニット定義の読み取り

JP1/AJS2のユニット定義の読み取りには、ユニット定義に関するユーティリティである`Units`を使用します。
このクラスには文字列・入力ストリーム・ファイルのそれぞれからユニット定義を読み取るためのメソッドが備わっています。

```java
// ユニット定義を文字列から読み取る
final Unit u0 = Units.fromString("unit=...;{ty=g;...}}");

// ユニット定義を入力ストリームから読み取る
final Unit u1 = Units.fromStream(new FileInputStream("/path/to/unit-defs"));

// ユニット定義をファイルから読み取る
final Unit u2 = Units.fromFile(new File("/path/to/unit-defs"));
```
入力ストリームとファイルを引数とするメソッドは、デフォルトでは`UTF-8`で情報を読み取るよう動作します。
これらのメソッドにはキャラクターセット`Charset`を第2引数にとるバージョンが用意されています。

経験上のことでいうと、JP1/AJS2からエクスポートした定義情報ファイルは`Windows-31J`で作成されているようですから、
実際の使用シーンでは`Charset.forName(...)`でキャラクターセットを指定することになります。

