Oracle Database 12c R2 (12.2.0.1) で Property Graph を使うための準備手順です。

### 初期化パラメータ（max_string_size）の変更

```
$ sqlplus / as sysdba

SQL> SHOW PARAMETER max_string_size
.. STANDARD
SQL> ALTER SYSTEM SET max_string_size='EXTENDED' scope=spfile;
SQL> SHUTDOWN IMMEDIATE
SQL> STARTUP UPGRADE
SQL> @?/rdbms/admin/utl32k.sql
SQL> SHUTDOWN IMMEDIATE
SQL> STARTUP
```

参考： [2.3 Property Graph Schema Objects for Oracle Database](http://docs.oracle.com/cd/E82638_01/SPGDG/using-property-graphs-oracle-database.htm#SPGDG-GUID-728A5FBC-998C-4675-9C0A-31C9195B737D)

```
In addition, the V column has a size of 15000, which requires
the enabling of 32K VARCHAR (MAX_STRING_SIZE = EXTENDED).
```

### データベース設定用のスクリプトを実行

```
$ cd $ORACLE_HOME/md/admin
$ sqlplus / as sysdba

SQL> @catopg.sql
```

ここまでで準備は完了です。

### Property Graph の作成をテスト

一般ユーザーの作成

```
CREATE USER opg_user IDENTIFIED BY oracle;
GRANT connect, resource TO opg_user;
CONNECT opg_user/oracle;
```

JAVA のパスを設定して、Groovy Shell を起動します。

```
export JAVA_HOME=${ORACLE_HOME}/jdk/jre/
export PATH=${JAVA_HOME}/bin:${PATH}
sh $ORACLE_HOME/md/property_graph/dal/groovy/gremlin-opg-rdbms.sh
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

### PGQL を使うためのパッチを適用

パッチをダウンロードして、README.txt の手順に従って適用します。

* Patch 25640325: MISSING PGQL FUNCTION IN ORACLE DATABASE RELEASE 12.2.0.1
