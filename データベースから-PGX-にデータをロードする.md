データベースから PGX にデータをロードする方法には、以下のふたつがあります。

* プロパティ・グラフのデータをロードする（この記事）
* 通常の表からデータをロードする（[[Two Tables 形式からロードする]] を参照）

まず、[[データベースで Property Graph を作成]] の手順でプロパティ・グラフを作成します。

グラフをロードするための定義ファイルを作成します。

```
$ vi /tmp/connections.json

{
  "db_engine":"RDBMS",
  "jdbc_url":"jdbc:oracle:thin:@127.0.0.1:1521:orcl",
  "username":"opg_user",
  "password":"oracle",
  "max_num_connections":8,
  "error_handling":{},
  "format":"pg",
  "name":"connections",
  "vertex_props":[{"name":"name","type":"string","default":"no_name"}],
  "edge_props":[{"name":"weight","type":"integer","default":"1"}],
  "loading":{"load_edge_label":false}
}
```

PGX シェルを起動します。

    sh $ORACLE_HOME/md/property_graph/pgx/bin/pgx

データを PGX にロードします。

    G = session.readGraphWithProperties("/tmp/connections.json")

ノード数を確認します。

    G.getNumVertices()
    ==> 80

全てのノードの媒介中心性を計算します。

    Result = analyst.vertexBetweennessCentrality(G)

PGQL で結果を取得します。

```
G.queryPgql(" \
  SELECT n.name, n.betweenness \
  WHERE (n) ORDER BY n.betweenness DESC \
").print(5)
```

注意： 12.2.0.1 で PGQL を使うためには以下のパッチを適用する必要があります。

* Patch 25640325: MISSING PGQL FUNCTION IN ORACLE DATABASE RELEASE 12.2.0.1