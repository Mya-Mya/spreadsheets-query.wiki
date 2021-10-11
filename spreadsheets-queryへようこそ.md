```
// カロリーが500未満かつ"丼"で終わる名前の食べ物を名前順に並べ、配列形式で取得する。

sq.open("Spreadsheet-ID", "FoodsSheet")
  .select(["name", "genre", "calorie"])
  .where(sq.And([
    sq.numberLessThan("calorie", 500)),
    sq.stringEndsWith("name","丼")
  ])
  .asc("name")
  .arrays()
```
# リンク集
[開発状況](https://github.com/Mya-Mya/spreadsheets-query/wiki/dev%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E3%81%A8%E9%96%8B%E7%99%BA%E4%BA%88%E5%AE%9A)

[使い方](https://github.com/Mya-Mya/spreadsheets-query/wiki/%E4%BD%BF%E3%81%84%E6%96%B9)

# 目指すものと特徴
* Spreadsheetにある情報をSQLと似た様式で抽出、削除、追加できるGASのライブラリ。
* いわゆる「SQLインジェクション」を防ぐため、「WHERE句」はオブジェクト指向プログラミングにより構築をする。悪意のあるコードが混入しないような仕組みを設ける。
* 情報の抽出には[The Google Visualization API Query Language](https://developers.google.com/chart/interactive/docs/querylanguage)を用いる。
同言語のコードを記述した[QUERY関数](https://support.google.com/docs/answer/3093343?hl=ja)を一時的にSpreadsheet上に貼り付け、その結果を読み取るという仕組み。
* 情報の削除には一般的な線形探索を用いる。
* 情報の追加にはSpreadsheet Serviceの関数をそのまま使う。
* これらのコードはWebpackを用いてGAS上で実行可能なコードに変換と集約をした後、Mya-MyaのGASにデプロイし、一般公開を行う。