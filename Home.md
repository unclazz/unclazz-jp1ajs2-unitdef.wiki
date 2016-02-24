# `unclazz-jp1ajs2-unitdef`のWikiにようこそ！

このWikiでは、プロジェクトの`README.md`に書いてある以上のこと──APIに含まれる個別の機能について説明しています。
なお、もしまだ`README.md`をご覧になられていないのであればまずはそちらのご一読をおすすめします。

## APIの概要

`unclazz-jp1ajs2-unitdef`は、日立ソリューションズの製造・販売するJP1/AJS2のユニット定義情報をパースし、
JavaオブジェクトとしてアクセスするためのAPIです。
JP1/AJS2に関する各種ツールを構築する際の土台を提供することを意図して開発が行われています。
このページではAPIを構成する主要オブジェクトについて触れています。

また目的ごとに機能紹介のページが用意されています：

* [ユニット定義の読み取り](Parsing-unit-definition)
* [ユニット定義の情報取得](Access-to-unit-information)
* [ユニット定義パラメータへのアクセス](Using-parameter-accessor)
* [ユニット定義のフォーマット](Formatting-unit-definition)

## Unit/Unitsオブジェクト

`Unit`はJP1/AJS2のユニット定義をあらわすインターフェースです。
クライアント・コードはこのインターフェースを通じてユニット定義に含まれる情報
──ユニット名やその他のユニット属性パラメータや、sz・cm・fdといったユニット定義パラメータ、
そして下位ユニットの情報──にアクセスすることができます。

```java
final Unit u = ...;
u.getName(); // => ユニット名
u.getFullQualifiedName(); // => ユニット完全名
u.getAttributes(); // => ユニット属性パラメータ
u.getSubUnits(); // => 下位ユニットのリスト
```

`Units`は`Unit`オブジェクトのファクトリ/ユーティリティ・クラスです。
`Units.fromStream(InputStream)`とその同系統のメソッドは、各種の入力ソースから
ユニット定義情報を読み取って`Unit`オブジェクトを返します。

```java
final List<Unit> us = Units.fromString("unit=FOO,,,;{" +
    "ty=g;" + 
    "cm=\"This is a jobnet-group unit named #\"FOO#\".\";" + 
    "}");
final Unit u = us.get(0);
u.getName(); // => "FOO"
```

一方`toString()`や`writeToStream(Unit,Stream)`メソッドはその名前の通り`Unit`オブジェクトの書式化を行います。

## Parameter/ParameterValue

JP1/AJS2のユニット定義は、ユニットをノードとする木構造と
そのノードに紐づく1つ以上のユニット定義パラメータ（名前の重複が許容されるものとそうでないものがある）、
そしてそのパラメータに紐づく1つ以上の値という部品を中心として成り立っています。

このうちユニット、つまり`Unit`についてはすでに紹介しました。
その`Unit#getParameters()`メソッドを呼び出すとユニット定義パラメータをあらわす`Parameter`インターフェースのリストが得られます。
そして`Parameter#getValue(int)`メソッドを呼び出すとパラメータ値をあらわす`ParameterValue`インターフェースが得られます。

`ParameterValue`には3つの値のかたち──文字シーケンス、
二重引用符で囲われた文字シーケンス、そしてタプルのしずれか──をとります。
`ParameterValue`が提供するメソッドを通じてこれらのデータにアクセスすることができます。

## UnitQuery/ParameterQuery/ParameterValueQuery

`Unit`・`Parameter`・`ParameterValue`という3つのインターフェースを通じた木構造のトラバースは
もっとも基本的でローレベルの操作となります。
これに対して`UnitQuery`・`ParameterQuery`・`ParameterValueQuery`という3つのインターフェースを中核とした
より生産性の高いAPIが用意されています。

例えばユニット定義パラメータszの情報を読み取るには次のようにします：

```java
import static org.unclazz.jp1ajs2.unitdef.UnitQueries.*;
...
final Unit u = ...;
final List<MapSize> szs = u.query(sz()); // sz() = UnitQueries.sz()
```

またユニット定義パラメータelの0番めの文字シーケンス（下位ユニット名）を取得するには次のようにします：

```java
import static org.unclazz.jp1ajs2.unitdef.UnitQueries.*;
...
final Unit u = ...;
final List<CharSequence> el0s = u.query(parameter("el").valueAt(0)
    .asCharSeqence()); // parameter(String) = UnitQueries.parameter(String)
```


