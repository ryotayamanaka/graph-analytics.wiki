### グラフの作成

一般ユーザーを作成します。

```
CREATE USER opg_user IDENTIFIED BY oracle;
ALTER USER opg_user QUOTA UNLIMITED ON users;
GRANT connect, resource TO opg_user;
CONNECT opg_user/oracle;
```

JAVA のパスを設定して、Groovy Shell を起動します。

```
export JAVA_HOME=${ORACLE_HOME}/jdk/jre/
export PATH=${JAVA_HOME}/bin:${PATH}
cd $ORACLE_HOME/md/property_graph/dal/groovy
sh gremlin-opg-rdbms.sh
```

データベースへの接続を作成します。

```
oracle = 
  new Oracle("jdbc:oracle:thin:@127.0.0.1:1521:orcl","opg_user","oracle");
```

connections という名前のプロパティ・グラフを作成します。

    opg = OraclePropertyGraph.getInstance(oracle, "connections"); 

新しいグラフにノードが格納されていないことを確認します。

    opg.countVertices();

グラフに既にデータがロードされている場合は消去します。

    opg.clearRepository();

### グラフへの初期データのロード

ローダーを作成します。

    opgdl = OraclePropertyGraphDataLoader.getInstance();

入力ファイルを指定します。

    vfile = "../../data/connections.opv";
    efile = "../../data/connections.ope";

ロードします。４つめの引数は並列度です。

    opgdl.loadData(opg, vfile, efile, 4/*dop*/);

ノードの数を確認します。

    opg.countVertices();
    ==>78

### グラフへのデータの追加

ノード ID の最大値を確認しておきます。

    opg.getMaxVertexID()
    ==>78

２つのノードを追加します。各ノードに任意の数のプロパティを追加することができます。

```
v1 = opg.addVertex(79l);
v1.setProperty("name", "John"); 

v2 = opg.addVertex(80l);
v2.setProperty("name", "Mary");
v2.setProperty("age", 30i);
```

ノードの数を確認します。

    opg.countVertices();
    ==>80

さらに、１つのエッジを追加します。

    opg.getMaxEdgeID()
    ==>1163
    e = opg.addEdge(1164l, v1, v2, "likes");

データベース上の操作なのでコミットが必要です。

    opg.commit();

### グラフのデータの参照

グラフの実体は表なので、SQL でデータを参照することができます。

```
SELECT COUNT(DISTINCT vid) FROM connectionsVT$;

COUNT(DISTINCTVID)
------------------
		80
```

プロパティが表の値として格納されています。

```
COL k FOR a10
COL v FOR a10

SELECT vid, k, t, v FROM connectionsVT$ WHERE vid=80;

       VID K                   T V
---------- ---------- ---------- ----------
        80 name                1 Mary
        80 age                 2 30
```

同様にエッジも確認します。

```
SELECT COUNT(DISTINCT eid) FROM connectionsGE$;

COUNT(DISTINCTEID)
------------------
	       165
```

プロパティが表の値として格納されています。

```
COL k FOR a10
COL v FOR a10
COL el FOR a20

SELECT eid, svid, dvid, el, k, t FROM connectionsGE$ WHERE eid=1001;

 EID       SVID       DVID       EL                   K                   T
---------- ---------- ---------- -------------------- ---------- ----------
      1001          1          3 collaborates         weight              3
```
