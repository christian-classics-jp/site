# レランスのウィンケンティウス『備忘録』

レランスのウィンケンティウスの『備忘録』（Commonitorium）のラテン語原文からの翻訳。

制作：藤遥。全文を Claude Code（Anthropic の Claude）を使って訳した。

底本は A. Jülicher 編、*Vincenz von Lerinum: Commonitorium pro catholicae fidei antiquitate et universitate adversus profanas omnium haereticorum novitates*（Sammlung ausgewählter kirchen- und dogmengeschichtlicher Quellenschriften 10、Freiburg i. B. und Leipzig: J. C. B. Mohr, 1895）の pp. 1〜52。パブリックドメイン。archive.org のスキャン（[vincenzvonlerin00jlgoog](https://archive.org/details/vincenzvonlerin00jlgoog)）の画像から本文を起こし、[research/julicher-1895.txt](research/julicher-1895.txt) に置いた。

章（1〜33 章）の番号は底本に従う。底本には節の番号がなく、節の番号はこの訳で付けた。起こした章を 1 章 1 行のファイルにし、次のコマンドで文の切れ目ごとに分けた。

```sh
node tools/split-units.js <章.txt> books/vincent-commonitorium/research/julicher-1895.txt
```

1〜28 章が第一の備忘録、29〜33 章が二つの備忘録の要約にあたる。第二の備忘録の本体は失われた。28 章と 29 章の間にある写字生の注記は、この訳で 29:0 とした。

聖書の引用は口語訳聖書を参考にした。

調査に使った資料は [research/sources.md](research/sources.md)、校訂上の論点と訳での扱いは `research/cruxes/` にある。

| 節 | 範囲 | 訳 |
|---|---|---|
| chapter-01-03 | 1〜3 章 | [x] |
| chapter-04-05 | 4〜5 章 | [x] |
| chapter-06-07 | 6〜7 章 | [x] |
| chapter-08-10 | 8〜10 章 | [x] |
| chapter-11-12 | 11〜12 章 | [x] |
| chapter-13-14 | 13〜14 章 | [x] |
| chapter-15-16 | 15〜16 章 | [x] |
| chapter-17-19 | 17〜19 章 | [ ] |
| chapter-20-22 | 20〜22 章 | [ ] |
| chapter-23 | 23 章 | [ ] |
| chapter-24 | 24 章 | [ ] |
| chapter-25-27 | 25〜27 章 | [ ] |
| chapter-28 | 28 章 | [ ] |
| chapter-29-31 | 29〜31 章 | [ ] |
| chapter-32-33 | 32〜33 章 | [ ] |
