## 2015-01-03

手元にあるDBダンプデータ（ファイル名：ares_20131008.pg_dump.bz2）から出発する。

まず、pg_restoreコマンドを用いてSQLファイルに戻す：
```
pg_restore ares_20131008.pg_dump > ares_20131008.sql
```

PostgreSQLに入れるのはおおげさすぎるので、ひとまずテキストファイルベースで扱ってみる。
まずは、タブ区切りテキストに直す：
```
./ares-import.rb ares_20131008.sql > ares_article.txt
```

書誌項目は必要最低限ということで、
1. 書誌ID
2. 論文タイトル
3. 掲載誌名
の3つに限っておく。
内容は以下のような感じ：
```
35425   11-24-ダンス-05 総合的な学習の時間と連動させた体力向上プロジェクト : 内発的動機づけを高める
問題解決学習(11 体育科教育,一般研究発表)     日本体育学会大会予稿集  三木, ひろみ
31223   ラジカルリサーチ        光学    谷田貝, 豊彦
48867   知的障害者を雇用する特例子会社の現状と課題      発達障害研究    松井, 優子;菅野, 和恵
```

この時点での件数は 164,706 件となっている：
```
$ wc -l ares_article.txt
164706 ares_article.txt
```

とは言いつつも、テキストファイルのままでは検索等がしづらいので、ひとまず SQLite3 で簡単なインデックスを作っておく：
```
./ares-indexing.rb ares_article.txt > log
```

つづいて、同定候補の抽出を行う。
まずは Baseline 手法から： ext-candidate-baseline.rb にて実行：
```
./ext-candidate-baseline.rb cinii2011.txt > baseline/cinii2011.res
./ext-candidate-baseline.rb cinii2012.txt > baseline/cinii2012.res
./ext-candidate-baseline.rb cinii2013.txt > baseline/cinii2013.res
```