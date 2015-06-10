## ユニット定義のフォーマット

ユニット定義オブジェクトは`Unit#toString()`メソッドにより、ユニット定義を（再び）文字列表現に変換することができます：

```java
final Unit u = ...;
u.toString(); // => "unit=...;{...}"
```

`Units.toStream(OutputStream)`メソッドにより、何かしらの出力ストリームに定義情報文字列を出力することもできます：

```java
final Unit u = ...;
final OutputSteam out = new FileOutputStream("/path/to/output-file");
Units.writeToStream(u, out, Charset.forName("Windows-31J"));
out.close();
```

`Unit#toString()`や`Units.toStream(OutputStream)`は内部的に`Formatter`オブジェクトを使用しています。
このオブジェクトをカスタマイズすることでユニット定義情報を好みの形式で文字列化したり（例えばインデントの幅を変更するとか）、
定義情報そのものに何かしらの変更を加えつつ文字列化することができます。
