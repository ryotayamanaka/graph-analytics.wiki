データベースからデータをロードする際、データベースのプロパティ・グラフからではなく、ノード表＆エッジ表からなる「Two Tables 形式」を用いることも可能。この方法は、既存の表データから（ピボット変換せずに）データをロードできるので便利だが、ノードとエッジのプロパティが表の列に対応するので、ノードやエッジに様々なタイプがある場合は、それらを同じ表で管理するのは煩雑になるので、プロパティ・グラフ（とそれを管理する Java API）を使った方がよいと考えられる。

[PGX 2.3.1 Document: Oracle Two Tables RDBMS Format](https://docs.oracle.com/cd/E56133_01/2.3.1/reference/loader/database/two-tables-rdbms-format.html)

このドキュメントには書かれていないが、エッジ表に「EL」という列がエッジのラベルに対応している模様。

    CREATE TABLE ttf_nodes (
      vid NUMBER(10)
    , vp1 VARCHAR2(255)
    , vp2 VARCHAR2(255)
    );

    CREATE TABLE ttf_edges (
      eid NUMBER(10)
    , svid NUMBER(10)
    , dvid NUMBER(10)
    , el VARCHAR2(255)
    , ep1 VARCHAR2(255)
    );

    insert into ttf_nodes values (1, 'John', 'Smith');
    insert into ttf_nodes values (2, 'Mary', 'Smith');
    insert into ttf_edges values (1, 1, 2, 'likes', 'very much');

ロード用の定義ファイル（ttf.json）を作成

    {
      "jdbc_url": "jdbc:oracle:thin:@localhost:1521/orcl",
      "format": "two_tables",
      "datastore": "rdbms",
      "username": "opg_user",
      "password": "oracle",
      "nodes_table_name": "ttf_nodes",
      "edges_table_name": "ttf_edges",
      "node_props": [{
        "name": "vp1",
        "type": "string"
      },{
        "name": "vp2",
        "type": "string"
      }],
      "edge_props": [{
        "name": "ep1",
        "type": "string"
      }]
    }

    G = session.readGraphWithProperties("/home/oracle/work/ttf.json")
