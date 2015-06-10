## ユニット定義の読み取り

JP1/AJS2のユニット定義の読み取りには、ユニット定義に関するユーティリティである`Units`を使用します。
このクラスには文字列・入力ストリーム・ファイルのそれぞれからユニット定義を読み取るための`Units.from...`系メソッドが備わっています。JP1/AJS2のユニット定義出力ツールは、使いようによって、同一ファイルに複数のルートユニットを出力することもありうるため、`Units`のAPIで定義情報をパースした結果も`List<Unit>`として返されます。

```java
// ユニット定義を文字列から読み取る
final List<Unit> us0 = Units.fromString("unit=...;{ty=g;...}}");

// ユニット定義を入力ストリームから読み取る
final List<Unit> us1 = Units.fromStream(new FileInputStream("/path/to/unit-defs"));

// ユニット定義をファイルから読み取る
final List<Unit> us2 = Units.fromFile(new File("/path/to/unit-defs"));
```
入力ストリームとファイルを引数とするメソッドは、デフォルトではシステムのデフォルト・キャラクターセット──つまり`Charset.defaultCharset()`が返す値（あるいは同じことですがシステム・プロパティの`file.encoding`の値）で情報を読み取るよう動作します。これらのメソッドにはキャラクターセット`Charset`を第2引数にとるバージョンが用意されています。

経験上のことでいうと、JP1/AJS2からエクスポートした定義情報ファイルは`Windows-31J`で作成されているようです。
