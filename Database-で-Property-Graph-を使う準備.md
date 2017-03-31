Oracle Database 12c R2 (12.2.0.1) で Property Graph を使うための準備手順です。

### 初期化パラメータ（max_string_size）を変更します。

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

    In addition, the V column has a size of 15000, which requires the enabling of 32K VARCHAR (MAX_STRING_SIZE = EXTENDED).

### データベース設定用のスクリプトを実行

```
$ cd $ORACLE_HOME/md/admin
$ sqlplus / as sysdba

SQL> @catopg.sql
```

### PGQL を使うためのパッチを適用

パッチをダウンロードして、README.txt の手順に従って適用します。

* Patch 25640325: MISSING PGQL FUNCTION IN ORACLE DATABASE RELEASE 12.2.0.1


