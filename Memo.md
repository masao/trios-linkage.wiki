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
80070   高齢者の夜間せん妄の管理        日本老年医学会雑誌      飯島 節;
150775  The antifungal compound totarol of ujopsis dolabrata var. hondai seeds selects fungi on seedling root surfaces.     Journal of Chemical Ecology     山路 恵子;
148252  スクエアステップを取り入れた運動教室に参加した高齢者がその後も自主的に運動を継続している理由日本公衆衛生雑誌        重松良祐 ; 中西礼 ; 齋藤真紀 ; 大藏倫博 ; 中垣内真樹 ; 中田由夫 ; 坂井智明 ; 中村容一 ; 栗本真弓 ; 田中喜代次 ;
```

この時点での件数は 195,655 件となっている：
```
$ wc -l ares_article.txt
195655 ares_article.txt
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