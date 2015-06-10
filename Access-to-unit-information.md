## ユニット定義の情報取得

いったん`Unit`オブジェクトが手に入ったら、ユニット定義の情報を取得することができます。

ユニット名や所有ユーザ名（ユニット属性パラメータ）、ユニット種別やコメントその他（ユニット定義パラメータ）、そして下位ユニットのユニット定義情報にJavaコードからアクセスできます。

```java
// ユニット属性パラメータにアクセス
final String unitName = u.getName();

// 必須のユニット定義パラメータ`ty`にアクセス
final UnitType unitType = u.getType();

// 任意のユニット定義パラメータ`fd`にアクセス
final Optional<Param> fd = u.getParams("fd");

// 下位ユニットのユニット定義リストを取得
final List<Unit> subUnits = u.getSubUnits();
```

ユニット種別には非常に多くのバリエーションがあり、そのそれぞれに固有のユニット定義パラメータが存在します。それらのユニット定義パラメータはユニット種別にまったく固有の場合もあれば、複数のユニット種別で共通のものもあります。

`jp1ajs2.unitdef`では、インターフェースがデフォルトのメソッド実装を持てないというJava 7以前の制約と、ユニット種別ごとにインターフェースを用意することによる名前空間の混乱とを考慮して、`Unit`オブジェクトを介したユニット定義パラメータへのアクセスをロー・レベルなものにとどめています。
`List<Param> fd = u.getParams("fd")`というコード例にあきらかなとおり、すべてのユニット種別に必須でないパラメータにアクセスする際は、パラメータ名を引数にして`Unit#getParams(String)`メソッドを呼出し、結果として返された`List<T>`オブジェクトを介して、パラメータ情報にアクセスすることになります。

## 下位ユニットと子孫ユニットへのアクセス

先ほどサンプルコードで示したとおり下位ユニットには`Unit#getSubUnits()`メソッドでアクセスできます。
しかしほかにもいくつかの選択肢が用意されています：

```java
// 下位ユニットのリストを取得する
final List<Unit> subUnitList = u.getSubUnits();

// 名前指定で下位ユニット（子ユニット）を取得する
final Maybe<Unit> maybeSubUnits = u.getSubUnits("subUnitName");

// 名前指定で子孫ユニットを取得する
final Maybe<Unit> maybeDescendents = u.getDescendentUnits("subUnitName");
```
