`jp1ajs2.unitdef`のWikiにようこそ！
このWikiでは、プロジェクトの`README.md`に書いてある以上のこと──APIに含まれる個別の機能について説明しています。

## ユニット定義の読み取り

JP1/AJS2のユニット定義の読み取りには、ユニット定義に関するユーティリティである`Units`を使用します。
このクラスには文字列・入力ストリーム・ファイルのそれぞれからユニット定義を読み取るための`Units.from...`系メソッドが備わっています。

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

## ユニット定義の情報取得

いったん`Unit`オブジェクトが手に入ったら、ユニット定義の情報を取得することができます。

ユニット名や所有ユーザ名（[公式リファレンス](http://www.hitachi.co.jp/Prod/comp/soft1/manual/pc/d3K2543/AJSO0133.HTM)ではユニット属性パラメータと呼ばれているもの）、ユニット種別やコメントその他（[公式リファレンス](http://www.hitachi.co.jp/Prod/comp/soft1/manual/pc/d3K2543/AJSO0134.HTM)でユニット定義パラメータと呼ばれているもの）、そして下位ユニットのユニット定義情報にJavaコードからアクセスできます。

```java
// ユニット属性パラメータにアクセス
final String unitName = u.getName();
// 必須のユニット定義パラメータ`ty`にアクセス
final UnitType unitType = u.getType();
// 任意のユニット定義パラメータ`fd`にアクセス
final Maybe<Param> fd = u.getParam("fd");
// 下位ユニットのユニット定義リストを取得
final List<Unit> subUnits = u.getSubUnits();
```
