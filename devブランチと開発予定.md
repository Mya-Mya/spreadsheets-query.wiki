# 進行|dev2
**データの読み込みは必要な時だけ行うようにする。**
* 操作の対象となるシートのヘッダー行(1行目)
* カラム名からカラムIDもしくは添字への対応

これらのデータを生成するにはシートへの読み込みが必要で、時間がかかる。現状は、これらのデータが必要ない場合にも必ず生成されてしまっている。

**データの操作の種類やアルゴリズムをチェーンメソッドで選択できるようなポータルAPIを整備する。**

関数呼び出しの選択肢
* `open(spreadsheetId, sheetName)` : Spreadsheetを開く。
  * `select(selectingColumnNames)` : QUERY関数を用いた高速なデータの抽出を始める。
  * `delete(whereClause)` : 線形探索を用いたデータの削除を始める。
  * algorithms : アルゴリズムを選択する。
    * querylang07 : QUERY関数を用いたアルゴリズムを選択する。
      * `selectWhere(selectingColumnNames, whereClause)` : `WhereClause`オブジェクトを組み合わせてデータを抽出する。
    * linearsearch : 線形探索を用いる。
      * `selectWhere(whereClause)` : `WhereClause`オブジェクトを組み合わせてデータを抽出する。
      * `deleteWhere(whereClause)` : `WhereClause`オブジェクトを組み合わせてデータを削除する。
      * `selectIf([any]->boolean)` : 関数を用いてデータを抽出する。
      * `deleteIf([any]->boolean)` : 関数を用いてデータを削除する。

# [終了|dev1](https://github.com/Mya-Mya/spreadsheets-query/tree/dev1)
**線形探索を用いてデータを抽出 / 削除する`linearsearch`を作る。**

**`Querylang07`によるデータの抽出の結果を`SelectResult`型にする。**

# [終了|dev0](https://github.com/Mya-Mya/spreadsheets-query/tree/dev0)
**QUERY関数を用いてデータを抽出するquerylang07を作る。**