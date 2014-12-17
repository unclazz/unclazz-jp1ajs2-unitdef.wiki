## ユニット定義パラメータ固有のアクセサ

[Wikiの最初のページ](https://github.com/mizukyf/jp1ajs2.unitdef/wiki)で触れたとおり、ユニット定義パラメータには`Unit#getParams(String)`メソッドを通じてアクセス可能です：

```java
final Maybe<Param> maybeSc = u.getParams("sc");
```

ユニット定義パラメータはパラメータ自体が複数宣言されていることがあり、かつまた、あるパラメータの値はカンマ区切りで複数の値を持つことができ、おまけにその個別の値は文字列や数値といったプリミティブ値だけでなくタプルもどきのこともあります。
そんなわけで、すこし複雑な構造を持つユニット定義パラメータにアクセスするのであれば、この方法が唯一の手段となることがしばしばです。

```java
// 下位ユニットの前後関係を定義するパラメータ"ar"を処理する
for (final Param ar : u.getParams("ar")) {
    // "ar"は単一値をとるパラメータで、その値はタプル形式
    if (ar.get(0).getFormat() == ParamValueFormat.TUPLE) {
        // ParamValue#getTupleValue()でタプルもどきオブジェクトを取得
        final Tuple t = ar.get(0).getTupleValue();
        t.get("f"); // => 先行ユニット名
        t.get("t"); // => 後続ユニット名
    }
}
```

しかしあるパラメータが単一の値しかとらず、しかも文字列・数値・真偽値のいずれかであるとすれば、次に示すアクセサが利用できます：

```java
// 引数で指定したパラメータの値を文字列として取得する
final Maybe<String> maybeString  = Params.getStringValues(u, "paramName");

// 引数で指定したパラメータの値を整数値として取得する
final Maybe<Integer> maybeInt  = Params.getIntValues(u, "paramName");

// 引数で指定したパラメータの値を真偽値として取得する
final Maybe<Boolean> maybeBool  = Params.getBoolValues(u, "paramName");
```

これらのメソッドの中では、`Params.getBoolValues(Unit, String)`だけがすこし特殊です。
このメソッドはパラメータの値が`"yes"`・`"y"`・`"on"`・`"true"`・`"t"`・`"1"`のとき`Boolean.TRUE`とみなし、
反対に`"no"`・`"n"`・`"off"`・`"false"`・`"f"`・`"0"`のとき`Boolean.FALSE`とみなします。
