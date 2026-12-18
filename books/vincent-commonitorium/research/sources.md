# 資料

訳と調査に使った資料。ファイルはリポジトリの `cache/`（git 管理外）に置く。取得し直すときは URL から同じ場所に保存し、SHA-256 の先頭 16 桁で同じものか確かめる。

| 資料 | 権利 | URL | cache のパス | SHA-256（先頭 16 桁） | 取得日 |
|---|---|---|---|---|---|
| 底本：A. Jülicher 編、Vincenz von Lerinum, Commonitorium（Sammlung ausgewählter kirchen- und dogmengeschichtlicher Quellenschriften 10、Freiburg i. B. und Leipzig: J. C. B. Mohr, 1895）の OCR テキスト（Google のスキャン）。本文は l. 794（1 章）〜3237（33 章の終わり）、EXPLICIT は l. 3239。校注は l. 3255 から（印刷の pp. 53〜60）、編者の序は l. 310 ごろ〜785。章の書き出しの行は下の表 | パブリックドメイン（1895 年刊、編者は 1938 年没） | https://archive.org/download/vincenzvonlerin00jlgoog/vincenzvonlerin00jlgoog_djvu.txt | `cache/archive.org/vincenzvonlerin00jlgoog/vincenzvonlerin00jlgoog_djvu.txt` | 65af01b501db6ca7 | 2026-11-21 |
| 同上のページ画像（幅 1,646 px）。番号は N＝印刷ページ＋19。n20〜n23（p. 1〜4）で 1〜3 章の本文を読んで起こした。n24（p. 5）で 5, 31 の汚れを確かめた。ほかは番号と記号、28 章と 29 章の境（n65＝p. 46）を見るために取った。SHA-256：n20 69b3570f13e349aa、n21 9e89a0931b41d5fc、n22 cb2ac410ca919f34、n23 9bec0a3d492dd16b、n24 c76b4d69ea8c1245、n29 45f01d8f448dfa63、n30 f7bb7feac8064b2d、n40 8d7380d36b22001d、n46 d91f4c27f635a57e、n47 2bb809e042462a8c、n50 2b1b008624e336fe、n55 0c8d49286ff3d6cc、n63 9b23cae75bed26e8、n65 efa24a5560deb424、n71 9d54cdec1905d5ff | 同上 | https://archive.org/download/vincenzvonlerin00jlgoog/page/nN_w1600.jpg | `cache/archive.org/vincenzvonlerin00jlgoog/page/nN_w1600.jpg` | 左の欄 | 2026-12-18 |
| 同上の書誌（archive.org の metadata）。編者を Jülicher, Adolf, 1857-1938 とする。印刷ページ番号の対応表（`_page_numbers.json`）は HTTP 404 で、ない | 書誌 | https://archive.org/metadata/vincenzvonlerin00jlgoog | `cache/archive.org/vincenzvonlerin00jlgoog/metadata.json` | f281c38c67d54396 | 2026-12-18 |
| 同じ版（Jülicher 1895）の別のスキャンの OCR テキスト。本文は l. 971〜3161（EXPLICIT は l. 3163）、校注は l. 3172〜3846、聖書の箇所の索引は l. 3851 から。起こした本文の突き合わせと、校注を読むのに使う。1〜3 章の語の列を比べ、違いはすべてこの OCR の読み誤りか、行番号・柱の混入だった | パブリックドメイン | https://archive.org/download/commonitoriumpro00vinc/commonitoriumpro00vinc_djvu.txt | `cache/archive.org/commonitoriumpro00vinc/commonitoriumpro00vinc_djvu.txt` | cbd28f65ed3765c2 | 2026-12-18 |
| 同上の印刷ページ番号の対応表（画像の番号＝印刷ページ＋26。画像では確かめていない） | 書誌 | https://archive.org/download/commonitoriumpro00vinc/commonitoriumpro00vinc_page_numbers.json | `cache/archive.org/commonitoriumpro00vinc/commonitoriumpro00vinc_page_numbers.json` | 472faed443fa80a7 | 2026-12-18 |
| 同上の書誌 | 書誌 | https://archive.org/metadata/commonitoriumpro00vinc | `cache/archive.org/commonitoriumpro00vinc/metadata.json` | 76c83b51009e9cf2 | 2026-12-18 |
| C. A. Heurtley 訳、The Commonitory（Nicene and Post-Nicene Fathers, Second Series XI）の CCEL の電子テキスト。レビューで読み比べる英訳。訳者の序は l. 11036 から、本文は l. 11337〜13897、その後に付録 I・II。章の番号は底本と同じ。序から、434 年という年代と、450 年 7 月までに没したとする推定を取った | パブリックドメイン（訳者は 1895 年没） | https://ccel.org/ccel/schaff/npnf211/cache/npnf211.txt | `cache/ccel.org/npnf211.txt` | 8b1206d4e7488c65 | 2026-11-21 |
| J.-P. Migne 編、Patrologia Latina 50（1846）の OCR テキスト。ウィンケンティウスの序は l. 52397 から、本文は l. 53400 ごろ〜57038。Baluze 系の本文と注。2 段組で OCR はひどく崩れる | パブリックドメイン | https://archive.org/download/patrologiae_cursus_completus_lat_vol_050/patrologiae_cursus_completus_lat_vol_050_djvu.txt | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/patrologiae_cursus_completus_lat_vol_050_djvu.txt` | 17d352ca4115b9dd | 2026-12-18 |
| 同上の書誌 | 書誌 | https://archive.org/metadata/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/metadata.json` | 524d093a74640c12 | 2026-12-18 |
| 1851 年の Oxford 版（C. M. 編）の OCR テキスト。Baluze、Ingolstadt、Klüpfel の版を使った本文と注。本文は l. 300 ごろ〜3881（quod ubique は l. 362） | パブリックドメイン（1851 年刊） | https://archive.org/download/vincentiilirine00vincgoog/vincentiilirine00vincgoog_djvu.txt | `cache/archive.org/vincentiilirine00vincgoog/vincentiilirine00vincgoog_djvu.txt` | 7e67d76c415b8af3 | 2026-12-18 |
| 同上の書誌 | 書誌 | https://archive.org/metadata/vincentiilirine00vincgoog | `cache/archive.org/vincentiilirine00vincgoog/metadata.json` | e6442a94a7e3e402 | 2026-12-18 |
| C. A. Heurtley 編、De fide et symbolo（1889）の OCR テキスト。『備忘録』の本文を含まないことを確かめただけで、使わない（書誌は同じ場所の `metadata.json`、2ce4c179b492ae75） | パブリックドメイン | https://archive.org/download/defideetsymbolod00heur/defideetsymbolod00heur_djvu.txt | `cache/archive.org/defideetsymbolod00heur/defideetsymbolod00heur_djvu.txt` | 275916abb602650c | 2026-12-18 |
| archive.org の書誌の検索結果。編者 Jülicher の生没年（1857-1938）を確かめた | 書誌 | https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=creator&fl%5B%5D=title&fl%5B%5D=year&rows=60&output=json&q=creator%3A%28julicher%20OR%20J%C3%BClicher%29 | `cache/archive.org/julicher-search.json` | 32d2dd6e45619d13 | 2026-12-18 |
| archive.org の書誌の検索結果。『備忘録』のほかの版を探した | 書誌 | https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=creator&fl%5B%5D=title&fl%5B%5D=year&rows=60&output=json&q=commonitorium%20AND%20mediatype%3Atexts | `cache/archive.org/commonitorium-search.json` | db71d9956ce049dd | 2026-12-18 |
| archive.org の書誌の検索結果。同じ目的。0 件 | 書誌 | https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=creator&fl%5B%5D=title&fl%5B%5D=year&rows=60&output=json&q=title%3A%28vincentius%20lerinensis%20OR%20vincentii%20lirinensis%20OR%20vincentii%20lerinensis%29 | `cache/archive.org/vincentius-search.json` | 28e3ee673ac7b27a | 2026-12-18 |
| archive.org の書誌の検索結果。英訳者 Heurtley の生没年（1806-1895）を確かめた | 書誌 | https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=creator&fl%5B%5D=title&fl%5B%5D=year&rows=60&output=json&q=creator%3A%28Heurtley%29 | `cache/archive.org/heurtley-search.json` | 52463d96460c768a | 2026-12-18 |
| H. B. Swete, The Old Testament in Greek II の OCR テキスト。ほかの本で取得し、cache にあったファイル。シラ書八・一四（l. 57362）の節番号を確かめた。1〜3 章の論点一覧で、箴言三・一（l. 36709〜36710）、二二・一七（l. 39978）、詩篇四六・一〇（l. 24108）を照合した | パブリックドメイン | https://archive.org/details/oldtestamentingr02swetuoft | `cache/archive.org/oldtestamentingr02swetuoft/oldtestamentingr02swetuoft_djvu.txt` | 03494c93e62c1672 | 2026-12-18 に参照 |
| 底本の校注の初めのページ（p. 53。1, 3〜5, 18）の画像（IIIF の 72 番、全体、3,292 px）。校注の略号の上付き数字（R¹・R²、b¹²）と、1〜3 章の 17 項目をすべて読んだ。OCR は 3, 25 を 3, 26 と、上付き数字を * などと読み誤る | パブリックドメイン | https://iiif.archive.org/iiif/vincenzvonlerin00jlgoog$72/full/full/0/default.jpg（`node tools/iiif-crop.js vincenzvonlerin00jlgoog 72 full …` で取得） | `cache/archive.org/vincenzvonlerin00jlgoog/pages/72_full.jpg` | 53b0289db0b79405 | 2026-12-18 |
| 1851 年の Oxford 版のページ画像（`tools/iiif-crop.js` の番号）。14 番＝p. 1（1.1 の初め。欄外の箇所も）、19 番＝p. 6（1.6〜1.7）を読んだ。15 番は図書館の印、24 番は白紙、34 番は序で、使わない（SHA-256：15 番 5f86bc12ce6f821c、24 番 8c34c7e7db51b042、34 番 0a73f787838f6cb6）。OCR には p. 2〜5 と p. 10〜23（3 章〜6 章の途中）がない | パブリックドメイン | https://archive.org/details/vincentiilirine00vincgoog | `cache/archive.org/vincentiilirine00vincgoog/pages/14_full.jpg`、`19_full.jpg` | 14 番 bc2c448fbab2f917、19 番 c54c8cf31c53c33b | 2026-12-18 |
| テレンティウス『フォルミオ』（The Latin Library の本文）。2.2 の quot homines の典拠（454 行、l. 550）を確かめた | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/ter.phormio.html | `cache/www.thelatinlibrary.com/ter.phormio.html` | b669607e31bef56a | 2026-12-18 |
| キケロ『善と悪の究極について』1 巻（The Latin Library の本文）。同じ句（15 節、l. 48）を確かめた | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/cicero/fin1.shtml | `cache/www.thelatinlibrary.com/cicero/fin1.shtml` | 9e3eed19ac488f7c | 2026-12-18 |
| ウルガタ（Clementine 版）の電子テキスト。cache のファイルはほかの本で取得したもの。1〜3 章の論点一覧で、申命記三二・七、箴言三・一、二二・一七、詩篇四五・一一、シラ書六・三四〜三五、エペソ五・一六、ヘブル一〇・二七 を照合した | パブリックドメイン（古代のラテン語訳） | https://raw.githubusercontent.com/seven1m/open-bibles/master/lat-clementine.usfx.xml | `cache/raw.githubusercontent.com/seven1m/open-bibles/master/lat-clementine.usfx.xml` | 5da5f3c07fa6896d | 2026-12-18 に参照 |
| Lewis & Short、A Latin Dictionary（1879）の電子テキスト（Perseus）。cache のファイルはほかの本で取得したもの。1〜3 章の語義（indico、invicem、militia、villula、peregrinus、probabilis、linea、norma、fere など）を引いた | パブリックドメイン（1879 年刊の本文。語義の事実だけを使う） | https://raw.githubusercontent.com/PerseusDL/lexica/master/CTS_XML_TEI/perseus/pdllex/lat/ls/lat.ls.perseus-eng1.xml | `cache/raw.githubusercontent.com/PerseusDL/lexica/master/CTS_XML_TEI/perseus/pdllex/lat/ls/lat.ls.perseus-eng1.xml` | 421782f2b444f270 | 2026-12-18 に参照 |
| H. B. Swete, The Old Testament in Greek I の OCR テキスト。cache のファイルはほかの本で取得したもの。1.1 の申命記三二・七（l. 40015〜40016）を照合した | パブリックドメイン | https://archive.org/details/oldtestamentingr01swetuoft | `cache/archive.org/oldtestamentingr01swetuoft/oldtestamentingr01swetuoft_djvu.txt` | ec01d2d2ff795aa3 | 2026-12-18 に参照 |
| W. Hartel 編、Sancti Pontii Meropii Paulini Nolani Epistulae（CSEL 29、1894）の OCR テキスト。cache のファイルはほかの本で取得したもの。1.3 の詩篇四六・一〇 を dominus の形で引く箇所（手紙 24、p. 212、l. 8426〜8432）を確かめた。手紙の番号は p. 209 の柱の画像（IIIF の 242 番、上半分。SHA-256 5f515885afec559e。`cache/archive.org/sanctipontiimer00hartgoog/pages/242_pct:0,0,100,50.jpg`）で確かめた。240 番の上端（ba04cf85deac14f8）は白く、使わない | パブリックドメイン（1894 年刊） | https://archive.org/download/sanctipontiimer00hartgoog/sanctipontiimer00hartgoog_djvu.txt | `cache/archive.org/sanctipontiimer00hartgoog/sanctipontiimer00hartgoog_djvu.txt` | 92bea683c6002a99 | 2026-12-18 に参照 |

R. S. Moxon 編（Cambridge, 1915。archive.org の `commonitoriumofv00vinc`、`cu31924029300353`、`bwb_C0-AUD-894`）は、編者の没年を確かめられないので使わない。

## 底本の OCR の章の書き出し

行は `vincenzvonlerin00jlgoog_djvu.txt` のもの。ページは印刷ページ。語数は OCR から数えた目安（計 12,700 語ほど）。

| 章 | 行 | ページ | 語数 |
|---|---|---|---|
| 1 | 794 | 1 | 353 |
| 2 | 857 | 2 | 295 |
| 3 | 924 | 4 | 162 |
| 4 | 950 | 4 | 346 |
| 5 | 1021 | 6 | 380 |
| 6 | 1090 | 7 | 456 |
| 7 | 1182 | 9 | 439 |
| 8 | 1272 | 11 | 259 |
| 9 | 1323 | 12 | 326 |
| 10 | 1385 | 13 | 349 |
| 11 | 1460 | 15 | 501 |
| 12 | 1560 | 17 | 499 |
| 13 | 1658 | 19 | 642 |
| 14 | 1758 | 21 | 406 |
| 15 | 1822 | 22 | 332 |
| 16 | 1887 | 24 | 298 |
| 17 | 1941 | 25 | 804 |
| 18 | 2084 | 28 | 266 |
| 19 | 2129 | 29 | 54 |
| 20 | 2137 | 29 | 360 |
| 21 | 2217 | 31 | 375 |
| 22 | 2286 | 32 | 259 |
| 23 | 2337 | 33 | 778 |
| 24 | 2501 | 37 | 492 |
| 25 | 2606 | 39 | 532 |
| 26 | 2708 | 41 | 340 |
| 27 | 2767 | 42 | 175 |
| 28 | 2808 | 43 | 714 |
| 29 | 2947 | 46 | 380 |
| 30 | 3020 | 48 | 236 |
| 31 | 3058 | 48 | 296 |
| 32 | 3125 | 50 | 264 |
| 33 | 3181 | 51 | 307 |

## 校注の番号と項目（5, 24〜13, 7）

別のスキャンの OCR（`commonitoriumpro00vinc_djvu.txt`）では、p. 54 の校注の項目（l. 3233〜3300）と「ページ, 行」の番号（l. 3303〜3429）が離れて並ぶ。順に対応させたもの。

| 番号 | 項目 |
|---|---|
| 5, 24 | dilacerata monasteria |
| 6, 9 | exilia |
| 6, 13 | rudis |
| 6, 17 | dissignare |
| 6, 19 | dissignare |
| 6, 23 | praedicamus plane |
| 6, 26 | maiorum fidei |
| 6, 31 | spiritaliter |
| 7, 8 | confessorum |
| 7, 16 | heredum |
| 7, 24 | radiati |
| 7, 26 | errorum |
| 7, 29 | foret |
| 8, 6 | divum |
| 8, 19 | est |
| 8, 20 | etenim |
| 9, 2 | quid |
| 9, 14 | contra |
| 9, 26 | pertimescunt |
| 10, 3 | multum longeque |
| 10, 3 | dissimilis |
| 10, 12 | etenim |
| 10, 19 | quod |
| 11, 9 | proficiunt |
| 11, 16 | revomentes |
| 11, 17 | exseruit |
| 11, 18 | aut |
| 12, 8 | sicut bis dico |
| 12, 15 | tantum ista |
| 12, 27 | anathemari |
| 13, 3 | sancta |
| 13, 7 | adnuntiant |
