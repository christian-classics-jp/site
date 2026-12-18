# 資料

訳と調査に使った資料。ファイルはリポジトリの `cache/`（git 管理外）に置く。取得し直すときは URL から同じ場所に保存し、SHA-256 の先頭 16 桁で同じものか確かめる。

| 資料 | 権利 | URL | cache のパス | SHA-256（先頭 16 桁） | 取得日 |
|---|---|---|---|---|---|
| 底本：A. Jülicher 編、Vincenz von Lerinum, Commonitorium（Sammlung ausgewählter kirchen- und dogmengeschichtlicher Quellenschriften 10、Freiburg i. B. und Leipzig: J. C. B. Mohr, 1895）の OCR テキスト（Google のスキャン）。本文は l. 794（1 章）〜3237（33 章の終わり）、EXPLICIT は l. 3239。校注は l. 3255 から（印刷の pp. 53〜60）、編者の序は l. 310 ごろ〜785。章の書き出しの行は下の表 | パブリックドメイン（1895 年刊、編者は 1938 年没） | https://archive.org/download/vincenzvonlerin00jlgoog/vincenzvonlerin00jlgoog_djvu.txt | `cache/archive.org/vincenzvonlerin00jlgoog/vincenzvonlerin00jlgoog_djvu.txt` | 65af01b501db6ca7 | 2026-11-21 |
| 同上のページ画像（幅 1,646 px）。番号は N＝印刷ページ＋19。n20〜n23（p. 1〜4）で 1〜3 章、n23〜n26（p. 4〜7）で 4〜5 章、n26〜n30（p. 7〜11）で 6〜7 章、n30〜n34（p. 11〜15）で 8〜10 章、n34〜n38（p. 15〜19）で 11〜12 章、n38〜n41（p. 19〜22）で 13〜14 章、n41〜n44（p. 22〜25）で 15〜16 章、n44〜n48（p. 25〜29）で 17〜19 章、n48〜n52（p. 29〜33）で 20〜22 章の本文を読んで起こした。n24（p. 5）の 5, 31 の `[` は縦の汚れ。4〜7 章の OCR の違いは、行番号の混入と字の読み誤り（6.9 の Et o rerum の o の脱落など）だけだった。8〜10 章も同じで、違いは行番号の混入（i5、lo、so など）と、斜体の聖句のコンマ・終止符と字の読み誤り（evangeli%et、media tui、Herum dico、Quitty など）だけだった。11〜12 章も同じで、libidines（17, 5）は libidine と行番号 5、loqui（16, 10）は qui と行番号 10 の混入。13〜14 章も同じで、違いは番号の混入と字の読み誤り（alteram は alterum、Substantive は substantive、putative は putativo）だけだった。15〜16 章も同じで、違いは番号の混入と字の読み誤り（propter «am は eam、ipsai5 は ipsa、supemaes は supernae など）だけだった。17〜19 章も同じで、違いは番号の混入と字の読み誤り（hie は hic、te7itat は tentat、Providentia は providentia など）だけだった。20〜22 章も同じで、違いは番号の混入と字の読み誤り（content! は contenti、TimoIhecy は Timothee、exhort^iwr は exhortatur など）だけだった。17.13 の †（27, 15）は OCR が -j- と読む。p. 21 の 33 行の右の点は汚れ。p. 17 と p. 18 の境の横線は、挿入を閉じる一本が行末と行頭に刷られているので、一本にした。15, 25 の pratereamus（praetereamus の誤植）は刷られたまま起こした。ほかは番号と記号、28 章と 29 章の境（n65＝p. 46）を見るために取った。SHA-256：n20 69b3570f13e349aa、n21 9e89a0931b41d5fc、n22 cb2ac410ca919f34、n23 9bec0a3d492dd16b、n24 c76b4d69ea8c1245、n25 c9d5d048c28017a4（2026-12-18）、n26 f967a2de64471ce1（同）、n27 3186e68e28e31cb4（同）、n28 277e347eab903532（同）、n29 45f01d8f448dfa63、n30 f7bb7feac8064b2d、n31 6584caabdaf7b902（2026-12-18）、n32 a2f24ed08652bafa（同）、n33 dd14b05690b0f6e1（同）、n34 ccec8da891708faa（同）、n35 8d6efc809af44bd8（同）、n36 dd3d7d07fb50300e（同）、n37 09683839e8274daa（同）、n38 f159d630eb27503c（同）、n39 d817f3b18d6e272b（同）、n40 8d7380d36b22001d、n41 800482298007a2f2（2026-12-18）、n42 aca898049af6e343（同）、n43 bb22723573332785（同）、n44 b9f40e4d1f16bb93（同）、n45 2ca15537771f7537（同）、n46 d91f4c27f635a57e、n47 2bb809e042462a8c、n48 c301929791d8314d（2026-12-18）、n49 d0330dc5f445c531（同）、n50 2b1b008624e336fe、n51 78c93e86820fe4af（同）、n52 f2adde67bd9e9a9e（同）、n55 0c8d49286ff3d6cc、n63 9b23cae75bed26e8、n65 efa24a5560deb424、n71 9d54cdec1905d5ff | 同上 | https://archive.org/download/vincenzvonlerin00jlgoog/page/nN_w1600.jpg | `cache/archive.org/vincenzvonlerin00jlgoog/page/nN_w1600.jpg` | 左の欄 | 2026-12-18 |
| 同上の書誌（archive.org の metadata）。編者を Jülicher, Adolf, 1857-1938 とする。印刷ページ番号の対応表（`_page_numbers.json`）は HTTP 404 で、ない | 書誌 | https://archive.org/metadata/vincenzvonlerin00jlgoog | `cache/archive.org/vincenzvonlerin00jlgoog/metadata.json` | f281c38c67d54396 | 2026-12-18 |
| 同じ版（Jülicher 1895）の別のスキャンの OCR テキスト。本文は l. 971〜3161（EXPLICIT は l. 3163）、校注は l. 3172〜3846、聖書の箇所の索引は l. 3851 から。起こした本文の突き合わせと、校注を読むのに使う。1〜14 章と 17〜22 章の語の列を比べ、違いはすべてこの OCR の読み誤りか、行番号・柱の混入だった | パブリックドメイン | https://archive.org/download/commonitoriumpro00vinc/commonitoriumpro00vinc_djvu.txt | `cache/archive.org/commonitoriumpro00vinc/commonitoriumpro00vinc_djvu.txt` | cbd28f65ed3765c2 | 2026-12-18 |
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
| Lewis & Short、A Latin Dictionary（1879）の電子テキスト（Perseus）。cache のファイルはほかの本で取得したもの。1〜3 章の語義（indico、invicem、militia、villula、peregrinus、probabilis、linea、norma、fere など）を引いた。13〜14 章では persona、adumbro、ago、actus、subsisto、commuto などを引いた | パブリックドメイン（1879 年刊の本文。語義の事実だけを使う） | https://raw.githubusercontent.com/PerseusDL/lexica/master/CTS_XML_TEI/perseus/pdllex/lat/ls/lat.ls.perseus-eng1.xml | `cache/raw.githubusercontent.com/PerseusDL/lexica/master/CTS_XML_TEI/perseus/pdllex/lat/ls/lat.ls.perseus-eng1.xml` | 421782f2b444f270 | 2026-12-18 に参照 |
| H. B. Swete, The Old Testament in Greek I の OCR テキスト。cache のファイルはほかの本で取得したもの。1.1 の申命記三二・七（l. 40015〜40016）を照合した | パブリックドメイン | https://archive.org/details/oldtestamentingr01swetuoft | `cache/archive.org/oldtestamentingr01swetuoft/oldtestamentingr01swetuoft_djvu.txt` | ec01d2d2ff795aa3 | 2026-12-18 に参照 |
| W. Hartel 編、Sancti Pontii Meropii Paulini Nolani Epistulae（CSEL 29、1894）の OCR テキスト。cache のファイルはほかの本で取得したもの。1.3 の詩篇四六・一〇 を dominus の形で引く箇所（手紙 24、p. 212、l. 8426〜8432）を確かめた。手紙の番号は p. 209 の柱の画像（IIIF の 242 番、上半分。SHA-256 5f515885afec559e。`cache/archive.org/sanctipontiimer00hartgoog/pages/242_pct:0,0,100,50.jpg`）で確かめた。240 番の上端（ba04cf85deac14f8）は白く、使わない | パブリックドメイン（1894 年刊） | https://archive.org/download/sanctipontiimer00hartgoog/sanctipontiimer00hartgoog_djvu.txt | `cache/archive.org/sanctipontiimer00hartgoog/sanctipontiimer00hartgoog_djvu.txt` | 92bea683c6002a99 | 2026-12-18 に参照 |
| 底本の校注の p. 54（5, 23〜13, 7）の画像（IIIF の 73 番、全体、3,292 px）。4〜5 章にかかわる 5, 23〜7, 16 の 11 項目を読んだ。OCR は上付き数字を読み誤る | パブリックドメイン | https://iiif.archive.org/iiif/vincenzvonlerin00jlgoog$73/full/full/0/default.jpg（`node tools/iiif-crop.js vincenzvonlerin00jlgoog 73 full …` で取得） | `cache/archive.org/vincenzvonlerin00jlgoog/pages/73_full.jpg` | 1e17c72359b7adba | 2026-12-18 |
| J.-P. Migne 編、Patrologia Latina 16（Garnier の 1880 年刷。扉の画像で確かめた）の OCR テキスト。アンブロシウス『信仰について』の本文と、ベネディクト会の版の注。5 章の引用元は 2 巻 141 節（l. 50614〜。2 巻 16 章の題は l. 50452）と 3 巻 128 節（l. 52951〜、注 92 は l. 53065〜）。2 段組で OCR は崩れる | パブリックドメイン（1880 年刊） | https://archive.org/download/patrologiaecur16mign/patrologiaecur16mign_djvu.txt | `cache/archive.org/patrologiaecur16mign/patrologiaecur16mign_djvu.txt` | 95bf8c5ddeb945d3 | 2026-12-18 |
| 同上のページ画像（`tools/iiif-crop.js` の番号）。310 番（上 60%。col. 611〜612）、311 番（col. 613〜614。141 節と注 38）、324 番（全体。col. 639〜640。128 節と注 92）を読んだ。7 番の下 40% は扉の刊行年、8 番は目次、325 番の上端は番号合わせ（SHA-256：7 番 b2a353a77e70efde、8 番 59f7f4bb0c199e8f、325 番 1c6031c8aa52974b） | 同上 | https://archive.org/details/patrologiaecur16mign | `cache/archive.org/patrologiaecur16mign/pages/310_pct:0,0,100,60.jpg`、`311_pct:0,5,100,55.jpg`、`324_full.jpg` | 310 番 0c48a6e8658b1c3c、311 番 d65bb76db220c188、324 番 eea395b5fa06fc38 | 2026-12-18 |
| 同上の書誌と印刷ページ番号の対応表（書誌の刊行年は 1800 と誤る。対応表の番号は、調べた範囲に当たらず使えない） | 書誌 | https://archive.org/metadata/patrologiaecur16mign 、https://archive.org/download/patrologiaecur16mign/patrologiaecur16mign_page_numbers.json | `cache/archive.org/patrologiaecur16mign/metadata.json`、`patrologiaecur16mign_page_numbers.json` | 9ffdcdb7437d4401、82adce8cfec37c45 | 2026-12-18 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号）。325 番（col. 641〜642。4 章。右の欄の注は `325_pct:40,55,60,30.jpg`、72a9d8564e44f083）、326 番（全体。col. 643〜644。4〜5 章）を読んだ。327 番の上端は col. 645〜646。印刷ページ番号の対応表（c8e9a38e4385b4fc）は柱の番号と合わず、使えない | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/325_pct:0,5,100,55.jpg`、`326_full.jpg`、`327_pct:0,0,100,12.jpg` | 325 番 4d52906208fd7c57、326 番 781ca78a4fc180ec、327 番 359ea618e34e369c | 2026-12-18 |
| archive.org の書誌の検索結果（アンブロシウスと PL 16 の版を探した） | 書誌 | 順に https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=title&fl%5B%5D=year&rows=60&output=json&q=patrologiae%20AND%20ambrosii%20AND%20mediatype%3Atexts 、https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=title&fl%5B%5D=year&fl%5B%5D=volume&rows=100&output=json&q=%28creator%3A%28ambrose%20OR%20ambrosius%29%20OR%20title%3A%28ambrosii%29%29%20AND%20mediatype%3Atexts%20AND%20language%3A%28lat%20OR%20latin%29 、https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=title&fl%5B%5D=year&fl%5B%5D=volume&rows=100&output=json&q=title%3A%28patrologiae%20cursus%20completus%29%20AND%20%28title%3A16%20OR%20volume%3A16%20OR%20identifier%3A%2A016%2A%29 | `cache/archive.org/ambrosius-search.json`、`ambrosii-opera-search.json`、`pl16-search.json` | 272867443e41acf3、a59357722e2e6ff8、56f79574321bf042 | 2026-12-18 |
| C. Halm 編、Sulpicii Severi libri qui supersunt（CSEL 1、1866）の OCR テキスト。cache のファイルはほかの本で取得したもの。4〜5 章の論点一覧で、『年代記』2 巻 41〜45 章（l. 5376〜5640。リミニの会議）を読んだ | パブリックドメイン（1866 年刊） | https://archive.org/download/sulpiciiseveril00halmgoog/sulpiciiseveril00halmgoog_djvu.txt | `cache/archive.org/sulpiciiseveril00halmgoog/sulpiciiseveril00halmgoog_djvu.txt` | c7acde4662f601c8 | 2026-12-18 に参照 |
| ヒエロニムスの著作の英訳（NPNF 第 2 集第 6 巻）の CCEL の電子テキスト。cache のファイルはほかの本で取得したもの。『ルキフェル派駁論』18〜19 章（l. 36705〜36815。リミニの会議と監督たちの涙）から事実を取った | パブリックドメイン（1892 年刊） | https://ccel.org/ccel/schaff/npnf206/（取得した本の記録がなく、テキストの正確な URL は確かめていない） | `cache/ccel.org/npnf206.txt` | 53fb977f33ea3d92 | 2026-12-18 に参照 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号、全体）。327 番（col. 645〜646。5 章の終わり〜6.11）、328 番（col. 647〜648。6.11〜8 章の初め）の本文と注を読んだ | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/327_full.jpg`、`328_full.jpg` | 327 番 220dc18407865daa、328 番 0698004eaa0c2c7d | 2026-12-18 |
| W. Hartel 編、S. Thasci Caecili Cypriani opera omnia（CSEL 3.2）の OCR テキスト。キプリアヌスの手紙。6.6 のステファヌスの言葉（手紙 74, 1〜2、pp. 799〜800、l. 39039〜39086）と、アグリッピヌスの決定（手紙 71, 4、l. 37580〜37586。手紙 73, 3、l. 37906〜37916）を確かめた。スキャンには 3.1（1868 年）も入っていて、手紙の巻の扉は 1871 年（l. 21014） | パブリックドメイン（1871 年刊） | https://archive.org/download/corpusscriptor203cypruoft/corpusscriptor203cypruoft_djvu.txt | `cache/archive.org/corpusscriptor203cypruoft/corpusscriptor203cypruoft_djvu.txt` | a01246c953339dfa | 2026-12-18 |
| archive.org の書誌の検索結果（CSEL 3.2 のスキャンを探した） | 書誌 | https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=title&fl%5B%5D=year&fl%5B%5D=volume&rows=60&output=json&q=title%3A%28cypriani%29%20AND%20title%3A%28opera%20OR%20hartel%29%20AND%20mediatype%3Atexts | `cache/archive.org/cypriani-opera-search.json` | c6a6b3227555ca55 | 2026-12-18 |
| W. Hartel 編、S. Thasci Caecili Cypriani opera omnia（CSEL 3.1、Wien 1868）の OCR テキスト。cache のファイルはほかの本で取得したもの。256 年のカルタゴの会議の議事録の題と冒頭（l. 19863〜19950）を確かめた | パブリックドメイン（1868 年刊） | https://archive.org/details/sthascicaecilic00hartgoog | `cache/archive.org/sthascicaecilic00hartgoog/sthascicaecilic00hartgoog_djvu.txt` | 2e0f38bc8baee5ae | 2026-12-18 に参照 |
| A. Roberts と J. Donaldson 編、Ante-Nicene Fathers 第 5 巻の CCEL の電子テキスト。cache のファイルはほかの本で取得したもの。フィルミリアノスの手紙（CSEL の 75, 19。l. 39634〜39647）と、カルタゴの会議の表題（l. 57226〜57250）から事実を取った | パブリックドメイン | https://ccel.org/ccel/schaff/anf05/cache/anf05.txt | `cache/ccel.org/anf05.txt` | a02b61c36f07edd4 | 2026-12-18 に参照 |
| A. C. McGiffert 訳、エウセビオス『教会史』（NPNF 第 2 集第 1 巻）の CCEL の電子テキスト。cache のファイルはほかの本で取得したもの。7 巻 3 章（l. 37116〜37121）、7 章のディオニュシオスの言葉（l. 37382〜37390）、アグリッピヌスの会議の年の注（l. 37087〜37090）から事実を取った | パブリックドメイン（1890 年刊） | https://ccel.org/ccel/s/schaff/npnf201/cache/npnf201.txt | `cache/ccel.org/npnf201.txt` | b9104097771d6f5c | 2026-12-18 に参照 |
| 底本の校注の p. 55（13, 12〜22, 4）の画像（IIIF の 74 番、全体、3,292 px）。8〜10 章にかかわる 13, 12〜15, 5 の 9 項目を読んだ | パブリックドメイン | https://iiif.archive.org/iiif/vincenzvonlerin00jlgoog$74/full/full/0/default.jpg（`node tools/iiif-crop.js vincenzvonlerin00jlgoog 74 full …` で取得） | `cache/archive.org/vincenzvonlerin00jlgoog/pages/74_full.jpg` | 96a835e250080678 | 2026-12-18 |
| 底本の p. 39（24 章の終わり〜25 章の初め）の画像（IIIF の 58 番、上 40%）。24 章のガラテヤ一・九 の引用の字体を確かめた | パブリックドメイン | https://archive.org/details/vincenzvonlerin00jlgoog | `cache/archive.org/vincenzvonlerin00jlgoog/pages/58_pct:0,0,100,40.jpg` | 0f92fe8ee42f29bd | 2026-12-18 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号、全体）。329 番（col. 649〜650。8.1〜10.4 と注）、330 番（col. 651〜652。10.4〜11 章。左の欄の上だけ読んだ） | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/329_full.jpg`、`330_full.jpg` | 329 番 29289ad0db5b58e2、330 番 59061f2f83a91a0e | 2026-12-18 |
| C. Ziwsa 編、S. Optati Milevitani libri VII（CSEL 26、1893）の OCR テキスト。9.8 の muscae moriturae の句（7 巻 4、pp. 173〜174、l. 12586〜12660）を確かめた | パブリックドメイン（1893 年刊） | https://archive.org/download/soptatimilevita01ziwsgoog/soptatimilevita01ziwsgoog_djvu.txt | `cache/archive.org/soptatimilevita01ziwsgoog/soptatimilevita01ziwsgoog_djvu.txt` | e6f83e2b8b52a319 | 2026-12-18 |
| archive.org の書誌の検索結果（オプタトゥスの版を探した） | 書誌 | https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=title&fl%5B%5D=year&rows=60&output=json&q=title%3Aoptati%20AND%20mediatype%3Atexts | `cache/archive.org/optatus-search.json` | 81a7da92b0d9f426 | 2026-12-18 |
| アウグスティヌス『パルメニアヌスの手紙駁論』2 巻のラテン語本文。同じ句を引く 2, 10, 20〜22 を確かめた。枠だけのページ（`contro_parmeniano_2.htm`、d5c2824ace8127b2）は使わない | 本文はパブリックドメイン（古代の著作）。サイトの注や訳は使わない | https://www.augustinus.it/latino/contro_parmeniano/contro_parmeniano_2_libro.htm | `cache/www.augustinus.it/latino/contro_parmeniano/contro_parmeniano_2_libro.htm` | 7bc3ad74101d650d | 2026-12-18 |
| アウグスティヌス『ペティリアヌスの手紙駁論』2 巻のラテン語本文。Migne の注がここを挙げるので調べたが、musca の語はなかった。枠だけのページ（`contro_petiliano_2.htm`、057b7999d921da2c）は使わない | 同上 | https://www.augustinus.it/latino/contro_petiliano/contro_petiliano_2_libro.htm | `cache/www.augustinus.it/latino/contro_petiliano/contro_petiliano_2_libro.htm` | 07dd0772b823988a | 2026-12-18 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号、全体）。331 番（col. 653〜654。11.6〜12.8 の途中と注）。11〜12 章の論点一覧で、上の行の 330 番の残り（11 章の初めから、左右の欄と注）と合わせて読んだ | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/331_full.jpg` | c012071c95bef80a | 2026-12-18 |
| 1851 年の Oxford 版のページ画像（`tools/iiif-crop.js` の番号＝印刷ページ＋11。46 ページと 49 ページの柱で確かめた。1〜9 ページは＋13）。57 番（p. 46。12.5 の non のない本文と注）を読んだ。60 番の上 30%（`60_pct:0,0,100,30.jpg`、ca6b046acd55de66）は番号合わせ | パブリックドメイン | https://archive.org/details/vincentiilirine00vincgoog | `cache/archive.org/vincentiilirine00vincgoog/pages/57_full.jpg` | 6625f677fda133c5 | 2026-12-18 |
| C. A. Bernoulli 編、ヒエロニムスとゲンナディウス『著名者列伝』（1895）の OCR テキスト。cache のファイルはほかの本で取得したもの。アポリナリオス（104 章、l. 5446〜5454）とフォティノス（107 章、l. 5471〜5481）を確かめた | パブリックドメイン（1895 年刊） | https://archive.org/details/devirisinlustri00jerogoog | `cache/archive.org/devirisinlustri00jerogoog/devirisinlustri00jerogoog_djvu.txt` | 45dd507157edf851 | 2026-12-18 に参照 |
| J. K. Fotheringham 編、ヒエロニムス『年代記』（1923）の OCR テキスト。cache のファイルはほかの本で取得したもの。アポリナリオス（l. 46031〜46033）とフォティノスの死（l. 46307〜46309）を確かめた | パブリックドメイン（米国、1923 年刊。Fotheringham は 1936 年没） | https://archive.org/details/jerome-eusebii_chronici_canones_fotheringham_1923 | `cache/archive.org/jerome-eusebii_chronici_canones_fotheringham_1923/jerome-eusebii_chronici_canones_fotheringham_1923_djvu.txt` | ba569d21b5b5ab67 | 2026-12-18 に参照 |
| A. Robertson 編、Select Writings and Letters of Athanasius（NPNF 第 2 集第 4 巻、1892）の CCEL の電子テキスト。cache のファイルはほかの本で取得したもの。序から、フォティノスの年代と書（l. 3030〜3045、4215〜4237、4526〜4532）と、アレイオス派の受肉の説（序 l. 2139〜2147、注 l. 42572〜42580）の事実を取った | パブリックドメイン（1892 年刊） | https://ccel.org/ccel/schaff/npnf204/cache/npnf204.txt | `cache/ccel.org/npnf204.txt` | d2f362ce989db695 | 2026-12-18 に参照 |
| C. G. Browne と J. E. Swallow 訳、ナジアンゾスのグレゴリオスの手紙（NPNF 第 2 集第 7 巻、1894）の CCEL の電子テキスト。cache のファイルはほかの本で取得したもの。アポリナリオスの説についての手紙 101、202 と序（l. 46015〜46487）から事実を取った | パブリックドメイン（1894 年刊） | https://ccel.org/ccel/schaff/npnf207/cache/npnf207.txt | `cache/ccel.org/npnf207.txt` | 56d84cfa94dee313 | 2026-12-18 に参照 |
| 底本の校注の p. 56（22, 5〜）の画像（IIIF の 75 番、全体）。14 章にかかわる 22, 5 と 22, 19 を読んだ。13〜14 章の残りの 12 項目（19, 17〜22, 4）は、上の行の 74 番で読んだ | パブリックドメイン | https://iiif.archive.org/iiif/vincenzvonlerin00jlgoog$75/full/full/0/default.jpg（`node tools/iiif-crop.js vincenzvonlerin00jlgoog 75 full …` で取得） | `cache/archive.org/vincenzvonlerin00jlgoog/pages/75_full.jpg` | a5bd57dc7d9dc279 | 2026-12-18 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号、全体）。332 番（col. 655〜656。13 章と、アレイオス派についての注）、333 番（col. 657〜658。13 章の終わり〜15 章の初めと、マニ教徒の語についての注）を読んだ | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/332_full.jpg`、`333_full.jpg` | 332 番 8192953955ec47a9、333 番 2f85c27f5da2136d | 2026-12-18 |
| A. Roberts と J. Donaldson 編、Ante-Nicene Fathers 第 3 巻の CCEL の電子テキスト。cache のファイルはほかの本で取得したもの。13〜14 章の論点一覧で、『マルキオン駁論』3 巻 8 章（l. 30593〜30596）と『プラクセアス駁論』27 章（l. 62291〜62303）を参照した | パブリックドメイン | https://ccel.org/ccel/schaff/anf03/cache/anf03.txt | `cache/ccel.org/anf03.txt` | 9299f3fae7c08024 | 2026-12-18 に参照 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号、全体）。334 番（col. 659〜660。16 章〜17 章の初めと注）を読んだ。15〜16 章の論点一覧では、上の行の 333 番の右の欄（15 章）も読んだ | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/334_full.jpg` | 4de85f8d4fa95e74 | 2026-12-18 |
| 1851 年の Oxford 版のページ画像（`tools/iiif-crop.js` の番号＝印刷ページ＋11）。71〜73 番（p. 60〜62。15 章）、76 番（p. 65。16 章の終わり）を読んだ。15〜16 章の校注（22, 33〜25, 10）の 16 項目は、上の行の底本の 75 番で読んだ。ほかに、上の行のウルガタ（詩篇二一・一七、箴言八・二二、シラ書一・四、イザヤ六・三、ルカ二・四〇、ヨハネ一・一四、三・一三、第一コリント二・八、コロサイ二・三）、Swete II（箴言八・二二、l. 37688）、Lewis & Short、NPNF 第 2 集第 4 巻（l. 16606〜16625）、第 7 巻（l. 46210〜46274）も参照した | パブリックドメイン | https://archive.org/details/vincentiilirine00vincgoog | `cache/archive.org/vincentiilirine00vincgoog/pages/71_full.jpg`、`72_full.jpg`、`73_full.jpg`、`76_full.jpg` | 71 番 3e213413689f1be3、72 番 031e763e7360d1dc、73 番 b3f9d3885ff48707、76 番 f77cc840fa147495 | 2026-12-18 |
| 底本の校注の p. 57（27, 30〜）の画像（IIIF の 76 番、全体）。17〜19 章にかかわる 27, 30〜29, 13 の 7 項目を読んだ。17 章の残りの 13 項目（25, 19〜27, 23）は、上の行の 75 番で読んだ | パブリックドメイン | https://iiif.archive.org/iiif/vincenzvonlerin00jlgoog$76/full/full/0/default.jpg（`node tools/iiif-crop.js vincenzvonlerin00jlgoog 76 full …` で取得） | `cache/archive.org/vincenzvonlerin00jlgoog/pages/76_full.jpg` | 200bc6eec070fa7c | 2026-12-18 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号）。335 番（col. 661〜662。17.4〜17.10 と注）、336 番（col. 663〜664。17.10〜18.5 と注）、337 番の上 20%（col. 665。18.5〜19 章の初め）を読んだ。17 章の初めは、上の行の 334 番の右の欄 | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/335_full.jpg`、`336_full.jpg`、`337_pct:0,0,100,20.jpg` | 335 番 1a177bcc06f29239、336 番 15d4c39087495c31、337 番 501fd1518fe74cf9 | 2026-12-18 |
| 1851 年の Oxford 版のページ画像（`tools/iiif-crop.js` の番号＝印刷ページ＋11）。77 番の下 45%（p. 66。17.2 の vere）、79 番（p. 68。17.5〜17.8）、85 番（p. 74。18.3〜18.4 の fidelior）を読んだ。ほかに 17〜19 章の論点一覧で、cache にあるウルガタ（申命記一三・一〜三、第一コリント一〇・一三、ヘブル一一・三二）、Lewis & Short、『著名者列伝』53〜54 章（l. 4619〜4734）、『年代記』（l. 43729〜43731、43814〜43820）、エウセビオスの英訳（5 巻 14 章、6 巻）、NPNF 第 2 集第 6 巻（手紙 58、80、84）、ANF 第 3 巻（l. 812〜813）も参照した | パブリックドメイン | https://archive.org/details/vincentiilirine00vincgoog | `cache/archive.org/vincentiilirine00vincgoog/pages/77_pct:0,55,100,45.jpg`、`79_full.jpg`、`85_full.jpg` | 77 番 fa4820c9279b20e0、79 番 a500f5b98f67ffc1、85 番 896525535de26874 | 2026-12-18 |
| キケロ『トゥスクルム荘対談集』1 巻（The Latin Library の本文）。17.13 の「誤るほうがよい」の言葉のもと（39 節、l. 171）を確かめた | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/cicero/tusc1.shtml | `cache/www.thelatinlibrary.com/cicero/tusc1.shtml` | d8a01534b917b6fa | 2026-12-18 |
| W. Dindorf 編、エウセビオス『教会史』（Teubner、1871）の OCR テキスト。cache のファイルはほかの本で取得したもの。17.11 のポルフュリオスの言葉（6 巻 19 章、l. 13564〜13565）を確かめた | パブリックドメイン（1871 年刊） | https://archive.org/details/eusebiicaesarie00dindgoog | `cache/archive.org/eusebiicaesarie00dindgoog/eusebiicaesarie00dindgoog_djvu.txt` | 2b2fcc92d12803d6 | 2026-12-18 に参照 |
| ポワティエのヒラリウスの著作集（Oberthür 編、1788 年ごろ。書誌の年による）の一巻の OCR テキスト。18.4 の引用（マタイ注解 5, 1）を探したが、マタイ注解の本文を収めた巻ではないらしく、検索しても当たらなかった（OCR は崩れる）。使わない | パブリックドメイン | https://archive.org/download/shilariipictavo00obergoog/shilariipictavo00obergoog_djvu.txt | `cache/archive.org/shilariipictavo00obergoog/shilariipictavo00obergoog_djvu.txt` | d2c21ec2f94049e1 | 2026-12-18 |
| archive.org の書誌の検索結果（ヒラリウスの版を探した） | 書誌 | https://archive.org/advancedsearch.php?fl%5B%5D=identifier&fl%5B%5D=title&fl%5B%5D=year&fl%5B%5D=volume&rows=60&output=json&q=%28title%3A%28hilarii%29%20OR%20identifier%3A%2Alat_vol_009%2A%29%20AND%20mediatype%3Atexts | `cache/archive.org/hilarii-search.json` | a8d9edcad055e76e | 2026-12-18 |
| Patrologia Latina 50 のページ画像（`tools/iiif-crop.js` の番号、全体）。337 番（col. 665〜666。20 章〜21.4）、338 番（col. 667〜668。左の欄で 21.5〜22 章）を読んだ | パブリックドメイン（1846 年刊） | https://archive.org/details/patrologiae_cursus_completus_lat_vol_050 | `cache/archive.org/patrologiae_cursus_completus_lat_vol_050/pages/337_full.jpg`、`338_full.jpg` | 337 番 645f4d28d195179d、338 番 73c594c8e901c0e1 | 2026-12-18 |
| 1851 年の Oxford 版のページ画像（`tools/iiif-crop.js` の番号＝印刷ページ＋11）。88 番（p. 77。20.1）、89 番（p. 78。20.1〜20.5）、95 番（p. 84。21.6〜21.8）、98 番（p. 87。22.6〜22.7）を読んだ。20〜22 章の校注（29, 21〜33, 15）の 22 項目は、上の行の底本の 76 番で読んだ。ほかに 20〜22 章の論点一覧で、cache にあるウルガタ（第一コリント一一・一九、マタイ三・一二、一三・二四〜三九、二五・一四〜一八、ヨハネ四・一〇〜一四、箴言九・一三〜一八、二二・二八、シラ書八・一四〜一七、伝道一〇・八、第一テモテ六・二〇〜二一、出エジプト三一・一〜六 など）、Swete II（箴言九・一五〜一八 l. 37893〜37903、二二・二八 l. 40031、伝道一〇・八 l. 43510、シラ書八・一四 l. 57362）、Lewis & Short、ANF 第 3 巻（『異端者への抗弁』3 章、25〜26 章、l. 21594〜21640、22942〜23030）も参照した | パブリックドメイン | https://archive.org/details/vincentiilirine00vincgoog | `cache/archive.org/vincentiilirine00vincgoog/pages/88_full.jpg`、`89_full.jpg`、`95_full.jpg`、`98_full.jpg` | 88 番 9d2557753f2fb639、89 番 6799c95941164f8a、95 番 8047a16f91f425cc、98 番 fd7f1dc2404c23c0 | 2026-12-18 |
| Robinson & Pierpont, The New Testament in the Original Greek: Byzantine Textform（2018 年版）の電子テキスト（第一テモテ）。cache のファイルはほかの本で取得したもの。六・二〇〜二一（l. 113〜114）の κενοφωνίας を確かめた | パブリックドメイン（リポジトリの LICENSE.txt） | https://raw.githubusercontent.com/byztxt/byzantine-majority-text/master/csv-unicode/ccat/with-variants/1TI.csv | `cache/raw.githubusercontent.com/byztxt/byzantine-majority-text/1TI.csv` | d92ec3d0ea1f1e4e | 2026-12-18 に参照 |
| W. W. Harvey 編、エイレナイオス『異端反駁』1 巻（Cambridge, 1857）の OCR テキスト。cache のファイルはほかの本で取得したもの。2 巻 14 章 7 の vocum novitates（l. 41276〜41331）と、καινοφωνίας についての注（l. 41302〜41307、41359〜41380）を確かめた | パブリックドメイン（1857 年刊） | https://archive.org/details/sanctiirenaeiep01harvgoog | `cache/archive.org/sanctiirenaeiep01harvgoog/sanctiirenaeiep01harvgoog_djvu.txt` | ba2aabd6de5bf524 | 2026-12-18 に参照 |
| ウェルギリウス『アエネーイス』2 巻（The Latin Library の本文）。cache のファイルはほかの本で取得したもの。20.6 の fidissimam stationem と比べる statio male fida（23 行、l. 43）を確かめた | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/vergil/aen2.shtml | `cache/www.thelatinlibrary.com/vergil/aen2.shtml` | 4f4bec0b930cc470 | 2026-12-18 に参照 |
| Swete, The Old Testament in Greek II のページ画像（`tools/iiif-crop.js` の番号＝印刷ページ＋19）。452 番（p. 433。箴言九・一三〜一八）を読んだ。470 番の上端（bf6874c89a840d63）は番号合わせ | パブリックドメイン | https://archive.org/details/oldtestamentingr02swetuoft | `cache/archive.org/oldtestamentingr02swetuoft/pages/452_pct:0,10,100,50.jpg` | 9c040413252d9d07 | 2026-12-18 |

`cache/archive.org/metadata/patrologiae_cursus_completus_lat_vol_016`（中身は `{}`。この識別子の書誌はない）と空の `cache/ccel.org/ccel/` は、取得に失敗した跡で、使わない。アウグスティヌスの反ドナトゥス派の書を収める NPNF 第 1 集第 4 巻（https://ccel.org/ccel/schaff/npnf104/cache/npnf104.txt）は HTTP 403 で取れなかった（2026-12-18）。ソクラテスとソゾメノスの『教会史』を収める NPNF 第 2 集第 2 巻（https://ccel.org/ccel/schaff/npnf202/cache/npnf202.txt）は、2 分待っても応答がなく、止めた（2026-12-18）。ヒラリウスのマタイ注解を収めるはずの Patrologia Latina 9（https://archive.org/download/patrologiae_cursus_completus_lat_vol_009/patrologiae_cursus_completus_lat_vol_009_djvu.txt）は HTTP 503 で取れなかった（2026-12-18。空の `cache/archive.org/patrologiae_cursus_completus_lat_vol_009/` が残る）。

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
