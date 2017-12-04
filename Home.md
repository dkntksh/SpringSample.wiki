# 検証環境
*  Windows10(64bit)
*  Java8
*  STS3.8.2(日本語化済)

# 環境設定
1. STSのダウンロード
 https://spring.io/tools/sts/all
2. STSの設定
* メモリ割り当て
* 文字コードのUTF-8化
* 改行コードの設定
* 日本語化
 Pleiadesダウンロード http://mergedoc.osdn.jp/
 解凍したファイルのplugins、featuresフォルダに入っている
"jp.sourceforge.mergedoc.pleiades"フォルダをそれぞれ
　\sts-bundle\sts-3.8.1.RELEASE\plugins
　\sts-bundle\sts-3.8.1.RELEASE\features
にコピーして追加する。
STS.iniの最終行に以下の2行を追加。
     -Xverify:none
     -javaagent:plugins/jp.sourceforge.mergedoc.pleiades/pleiades.jar

# STSへのプロジェクトのインポート方法
1. パッケージエクスプローラで右クリック→インポート
2. Maven→SVNからMavenプロジェクトをチェックアウトを選択
3. SCMURLにgitを選択し、このプロジェクトのURLを入力し、完了
https://github.com/dkntksh/SpringSample/

# DBのサンプルのための環境構築
1. mysqlをローカルにインストール(xamppでもOK)
2. mysqlにsampledbを追加する
3. src/main/resouces/sql/create_table_product.sqlを実行し、テーブル作成
4. 接続設定はsrc/main/resouces/jdbc_mysql.properiesと、src/main/app/config/PoolingDataSourceConfig.javaを確認して設定する。
