# 資料

訳と調査に使った資料。ファイルはリポジトリの `cache/`（git 管理外）に置く。取得し直すときは URL から同じ場所に保存し、SHA-256 の先頭 16 桁で同じものか確かめる。

| 資料 | 権利 | URL | cache のパス | SHA-256（先頭 16 桁） | 取得日 |
|---|---|---|---|---|---|
| 底本：C. Halm 編、Sulpicii Severi libri qui supersunt（Corpus Scriptorum Ecclesiasticorum Latinorum 1、Wien: C. Gerold, 1866）の OCR テキスト（Google のスキャン）。写本の略号は l. 6015〜6028（p. 108）、『マルティヌス伝』の題は l. 6037〜6039（VITA SANCTI MARTINI EPISCOPI ET CONFESSORIS）、本文は l. 6041（献呈の手紙）から l. 7647（27.7 の crediderit.）まで。印刷の pp. 109〜137。すぐ後（l. 7669〜）は手紙 I（EPISTVLA PRIMA. AD EVSEBIVM）で、訳さない。編者の序（l. 194〜450）のうち、写本の系統と本文の方針（l. 305〜418）を読んだ。OCR は u を n、x を i や s、A を .i と読む誤りが多いが、語の並びは保っている | パブリックドメイン（編者 Halm は 1809〜1882 年。archive.org の別の資料 `rhetoreslatinimi00halm` などの書誌に Halm, Karl, 1809-1882） | https://archive.org/download/sulpiciiseveril00halmgoog/sulpiciiseveril00halmgoog_djvu.txt | `cache/archive.org/sulpiciiseveril00halmgoog/sulpiciiseveril00halmgoog_djvu.txt` | c7acde4662f601c8 | 2026-11-21 |
| 同上のページ画像。番号は N＝印刷ページ＋10（n119＝p. 109、n120＝p. 110、n121＝p. 111、n123＝p. 113、n124＝p. 114、n129＝p. 119、n135＝p. 125、n143＝p. 133、n145＝p. 135、n147＝p. 137 を画像の柱で確かめた。最初のページ n119 には柱がなく、本文の題で確かめた）。`node tools/fetch.js https://archive.org/download/sulpiciiseveril00halmgoog/page/nN_w1600.jpg cache/archive.org/sulpiciiseveril00halmgoog/page/nN_w1600.jpg` で取る。w1600 を指定しても幅は 810 px で、`node tools/image.js crop` の `--scale 2` で拡大すると句読点まで読める。本を始めたときに、n119（66d042f9cf6f15cb）、n120（e716a7d278a8d22a）、n121（59a28af484339777）の p. 109 の 1 行目〜p. 111 の 25 行目から献呈の手紙と 1 章を起こした（2026-12-18）。n123（9ab823e4bfaccb90）と n129（83c8375d46ebe1da）で聖句の隔字体を、n135（d953162af6e3212b）、n143（5151be1559ce4bfc）、n145（1f64f1f3199e4642）で角括弧を、n124（359a693d41de1739）と n147（4fd65de0e526b50d）でページの組みと本文の終わりを確かめた。n126（f70432ea6eaa9192）と n127（8017ea89d765e8ef）で、V の欠けの範囲の校注と、6.2 の聖句が隔字体でないことを確かめた。n128（641f9d11870ae085）は取っただけで読んでいない。献呈の手紙と 1 章の 577 語を OCR の語の列とスクリプトで比べ、合わなかったのはどれも OCR の読み誤りか、行番号・節の番号の混入（0.1 の i quod の i、0.3 の K anres の K、1.1 の lo eiinde の lo、1.6 の lolegentes の lo など）だった。句読点で OCR と違うのは、0.1 の karissimo. （OCR はコンマ）、0.2 の spopondisti. （OCR はコンマ）、0.5 の erubescerem: （OCR はセミコロン）で、どれも拡大した画像で確かめた。chapter-02-04 では、n121（p. 111 の 26 行目から）、n122（7bf139313d1ab3da）、n123、n124、n125（1a5a61d9d52901d9。p. 115 の 2 行目まで）の本文と校注の全体を 2 倍に拡大して読み、2〜4 章を起こした。758 語を OCR の語の列とスクリプトで比べ、合わなかったのはどれも OCR の字の読み誤りか、行番号・節の番号の混入だった。3 章の節の番号は 5 までで、p. 114 の初めの 6 行（nec tamen statim … militauit）も 3.5 に入る | パブリックドメイン | https://archive.org/download/sulpiciiseveril00halmgoog/page/n119_w1600.jpg など | `cache/archive.org/sulpiciiseveril00halmgoog/page/` | 本文に記した | 2026-12-18 |
| 同上の書誌（archive.org の metadata）。編者の名（Karl Felix von Halm）と刊行年 1866 を確かめた。没年はない。印刷ページ番号の対応表（`_page_numbers.json`）は HTTP 404 で、ない。`sulpiciiseveril00halmgoog_scandata.xml`（79bc69e1237590b2）にもページ番号はない | 書誌 | https://archive.org/metadata/sulpiciiseveril00halmgoog | `cache/archive.org/sulpiciiseveril00halmgoog/metadata.json` | e2bebe9064d21791 | 2026-12-18 |
| A. Roberts 訳、On the Life of St. Martin（Nicene and Post-Nicene Fathers, Second Series XI）の CCEL の電子テキスト。レビューで読み比べる英訳。本文は l. 212（Preface to Desiderius は l. 216）〜1617（27 章の脚注 [43] の終わり）。章の番号は底本と同じで、節の番号はない。巻の初めの著者の紹介（l. 70〜208）から、著者の生没年（363 年ごろ生まれ、420 年没とされる）と、訳者が Halm 1866 のほかに Sigonius（1609）、Hornius（1664）、Vorstius（1709）の刊本も参照したこと（l. 125〜132）を取った | パブリックドメイン | https://ccel.org/ccel/schaff/npnf211/cache/npnf211.txt | `cache/ccel.org/npnf211.txt` | 8b1206d4e7488c65 | 2026-11-21 |
| 編者 Halm の生没年を確かめた、archive.org の書誌の検索結果（creator に Halm と 1882 を含む資料。Halm, Karl, 1809-1882 が `rhetoreslatinimi00halm`、`salvianipresbyte61salv` などに付く） | 書誌 | https://archive.org/advancedsearch.php?q=creator%3A%28halm+AND+1882%29&fl%5B%5D=identifier&fl%5B%5D=creator&fl%5B%5D=title&rows=10&output=json | `cache/archive.org/halm-search.json` | de0c7d642cabfb36 | 2026-12-18 |
| V. Giselinus 編、Opera（Antwerpen 1574）の OCR テキスト。chapter-00-01 の論点一覧で、献呈の手紙と 1 章の本文（pp. 179〜183、l. 6676〜6810）と、その範囲への注（pp. 361〜363、l. 13797〜13886）を読んだ。OCR はひどく崩れる。底本の 1 章を Prooemium、2 章を Cap. I と数える（後の章の番号のずれは確かめていない） | パブリックドメイン（1574 年刊） | https://archive.org/download/bub_gb_fM8PAAAAQAAJ/bub_gb_fM8PAAAAQAAJ_djvu.txt | `cache/archive.org/bub_gb_fM8PAAAAQAAJ/bub_gb_fM8PAAAAQAAJ_djvu.txt` | e24f205c2182379c | 2026-12-18 |
| 同上のページ画像。番号は N＝印刷ページ＋5。n184（p. 179、8bbf8299b4917b1e）、n187（p. 182、d59606e605f9ec3a）、n366（p. 361、6def0ab990e2e5ac）、n367（p. 362、3e234cc84806dc83）を読んだ。n378（3ca6557a3696d859）は取っただけ、n380（p. 375、51e58282f165b5cb）はページの対応を知るためだけに見た。chapter-02-04 の論点一覧では、本文の n188（p. 183、9114bf79a0d81913）、n190（p. 185、1c5bc174f2ed3099）、n191（p. 186、70f4a7c3e7c968c1）、n192（p. 187、237931463056920f）と、注の n368（p. 363、f95430355d0d7ec8）、n369（p. 364、6f0c2397adefc83e）、n370（p. 365、94d9858136df4dfb）を読んだ | パブリックドメイン | https://archive.org/download/bub_gb_fM8PAAAAQAAJ/page/n367_w1600.jpg など | `cache/archive.org/bub_gb_fM8PAAAAQAAJ/page/` | 本文に記した | 2026-12-18 |
| H. Pratje、Quaestiones Sallustianae ad L. Septimium et Sulpicium Severum … spectantes（Göttingen の学位論文、1874）の OCR テキスト。chapter-00-01 の論点一覧で、1.6（l. 4412〜4472）と 1.9（l. 1144〜1205）のサルスティウスとの並行を確かめた | パブリックドメイン（1874 年刊） | https://archive.org/download/4737844/4737844_djvu.txt | `cache/archive.org/4737844/4737844_djvu.txt` | 8acae10feb9c1e59 | 2026-12-18 |
| サルスティウス『カティリナ戦記』（The Latin Library の本文）。chapter-00-01 の論点一覧で、1 章（l. 23）、2.8〜2.9（l. 35）、3.1〜3.2（l. 39）、12.3（l. 87）を照合した | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/sall.1.html | `cache/www.thelatinlibrary.com/sall.1.html` | 5b6b01282b1cf0d7 | 2026-12-18 |
| リウィウス『ローマ建国史』序（The Latin Library の本文）。1.6 の照合に使った（l. 19） | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/livy/liv.pr.shtml | `cache/www.thelatinlibrary.com/livy/liv.pr.shtml` | e295ba5003e82497 | 2026-12-18 |
| ホラティウス『書簡詩』1 巻（The Latin Library の本文）。0.2 の照合に使った（1.18.71、l. 1079） | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/horace/epist1.shtml | `cache/www.thelatinlibrary.com/horace/epist1.shtml` | 731acdf23d009346 | 2026-12-18 |
| ホラティウス『詩論』（The Latin Library の本文）。0.2 の照合に使った（389〜390、l. 20 の中） | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/horace/arspoet.shtml | `cache/www.thelatinlibrary.com/horace/arspoet.shtml` | 8e1078af5291b602 | 2026-12-18 |
| ウルガタ（Clementine 版）の電子テキスト。0.3 で第一コリント四・二〇 を照合した（1 行目に全文が入っているので `in sermone est regnum` で引く） | パブリックドメイン（古代の訳） | https://raw.githubusercontent.com/seven1m/open-bibles/master/lat-clementine.usfx.xml | `cache/raw.githubusercontent.com/seven1m/open-bibles/master/lat-clementine.usfx.xml` | 5da5f3c07fa6896d | 2026-12-18 |
| サルスティウス『ユグルタ戦記』（The Latin Library の本文）。1.9 の照合に使った（17.2、l. 223）。cache のファイルはほかの本で取得したもの | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/sall.2.html | `cache/www.thelatinlibrary.com/sall.2.html` | 72f42d548fc22a92 | 2026-11-19 |
| W. Hartel 編、S. Thasci Caecili Cypriani opera omnia I（CSEL 3.1、Wien 1868）の OCR テキスト。0.3 で、『証言集』3 巻が引く第一コリント四・二〇 の形を確かめた（l. 8571〜8574）。cache のファイルはほかの本で取得したもの | パブリックドメイン | https://archive.org/download/sthascicaecilic00hartgoog/sthascicaecilic00hartgoog_djvu.txt | `cache/archive.org/sthascicaecilic00hartgoog/sthascicaecilic00hartgoog_djvu.txt` | 2e0f38bc8baee5ae | 2026-11-16 |
| H. de Prato 編、Opera II（Verona 1754）の OCR テキスト。書誌は第 1・第 2 巻とするが、中身は『年代記』の第 2 巻だけで、『マルティヌス伝』はない。論点一覧には使っていない | パブリックドメイン | https://archive.org/download/bub_gb_57UtCV7BALUC/bub_gb_57UtCV7BALUC_djvu.txt | `cache/archive.org/bub_gb_57UtCV7BALUC/bub_gb_57UtCV7BALUC_djvu.txt` | 0db7b2fc5b9e93d5 | 2026-12-18 |
| J. Schell、De Sulpicio Severo Sallustianae, Livianae, Taciteae elocutionis imitatore（Münster 1892）の OCR テキスト。語法の研究。初めの部分と語の検索で見たかぎり、手紙と 1 章を扱う箇所は見つからず、使っていない | パブリックドメイン | https://archive.org/download/desulpiciosevero00sche/desulpiciosevero00sche_djvu.txt | `cache/archive.org/desulpiciosevero00sche/desulpiciosevero00sche_djvu.txt` | da43513885c631fb | 2026-12-18 |
| J. Fürtner、Textkritische Bemerkungen zu Sulpicius Severus（Landshut 1885）の OCR テキスト。手紙と 1 章の読みを論じた箇所は、語の検索では見つからなかった。chapter-02-04 の論点一覧で、A と F の校合の訂正（pp. 4〜6、l. 225〜300）と、2〜4 章に触れる箇所（l. 605〜615、1000〜1020、1503〜1506）を使った。校合の訂正は 0〜1 章の範囲（p. 110〜111）にもある | パブリックドメイン | https://archive.org/download/textkritischebemerkungenzusulpi/textkritischebemerkungenzusulpi_djvu.txt | `cache/archive.org/textkritischebemerkungenzusulpi/textkritischebemerkungenzusulpi_djvu.txt` | 3ff839c9fc7e8eca | 2026-12-18 |
| J. Bernays、Zu Sallustius und Sulpicius Severus（1861）の OCR テキスト。『年代記』の箇所だけを扱い、使っていない | パブリックドメイン | https://archive.org/download/jstor-41251032/41251032_djvu.txt | `cache/archive.org/jstor-41251032/41251032_djvu.txt` | 06856259f452fc38 | 2026-12-18 |
| The Latin Library のホラティウス『書簡詩』の目次。1 巻のファイルの場所を探すために取っただけ | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/horace/ep.shtml | `cache/www.thelatinlibrary.com/horace/ep.shtml` | c272cd4e47b642f4 | 2026-12-18 |
| H. Delehaye、Saint Martin et Sulpice Sévère（Analecta Bollandiana 38、1920、p. 5〜）の OCR テキスト。著者は Babut の Saint Martin de Tours と Gwynn の Liber Ardmachanus を批評する。chapter-02-04 の論点一覧で、写本の系統（l. 1205〜1863）、年代（l. 1864〜2690）、アントニオス伝との比較（l. 3111〜3350）、若いころの史実（l. 5790〜6060）を読んだ。著者の名は巻の目次（l. 34408）で確かめた | パブリックドメイン（1920 年刊。スキャンの前書きも公有とする） | https://archive.org/download/analectabollandianatom38/analectabollandianatom38_djvu.txt | `cache/archive.org/analectabollandianatom38/analectabollandianatom38_djvu.txt` | 4a4bd57a94f7e261 | 2026-12-18 |
| J. H. Reinkens、Martin von Tours（Breslau 1866）の OCR テキスト。chapter-02-04 の論点一覧で、付録 I の生年の論（pp. 245〜249、l. 11250〜11460）を読んだ。ひげ文字の OCR がひどく崩れるので、年の数とラテン語の引用を手がかりにした | パブリックドメイン（1866 年刊） | https://archive.org/download/martinvontoursd00reingoog/martinvontoursd00reingoog_djvu.txt | `cache/archive.org/martinvontoursd00reingoog/martinvontoursd00reingoog_djvu.txt` | db68a607d18efc75 | 2026-12-18 |
| M. Petschenig ほか編、Poetae christiani minores I（CSEL 16、1888）の OCR テキスト。パウリヌス・ペトリコルディアの韻文『マルティヌス伝』1 巻（l. 1095〜1500）を、2〜4 章の年齢と語の証人として読んだ。4.3 の uolentes は画像 `page/n32_w1600.jpg`（p. 25、75160343456d3993）で確かめた。画像の番号は N＝印刷ページ＋7（n35＝p. 28、b3b9af97ce5c1a47 でも確かめた。`_page_numbers.json` 49f1c86a270434e6 の leafNum とは違う） | パブリックドメイン（1888 年刊） | https://archive.org/download/poetaechristiani16paul/poetaechristiani16paul_djvu.txt | `cache/archive.org/poetaechristiani16paul/poetaechristiani16paul_djvu.txt` | 64aa5e436ffe8196 | 2026-12-18 |
| アンミアヌス・マルケリヌス『歴史』15 巻（The Latin Library の本文）。ユリアヌスが副帝になった日（15.8.17、l. 180） | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/ammianus/15.shtml | `cache/www.thelatinlibrary.com/ammianus/15.shtml` | 533b5808d63c2861 | 2026-12-18 |
| 同 16 巻。356 年の戦いとヴォルムス（16.2、l. 45。16.3.2、l. 53） | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/ammianus/16.shtml | `cache/www.thelatinlibrary.com/ammianus/16.shtml` | 607d47dd25ee12ed | 2026-12-18 |
| 同 17 巻。ガリアの兵士が賜金を受けていないこと（17.9.6、l. 194） | パブリックドメイン（古典の本文） | https://www.thelatinlibrary.com/ammianus/17.shtml | `cache/www.thelatinlibrary.com/ammianus/17.shtml` | 32aee41ff0b81b23 | 2026-12-18 |
| 『テオドシウス法典』7 巻（The Latin Library の本文）。古参兵の息子の軍務（7.22、l. 2906〜3117）を 2.5 で照合した | パブリックドメイン（古代の法） | https://www.thelatinlibrary.com/theodosius/theod07.shtml | `cache/www.thelatinlibrary.com/theodosius/theod07.shtml` | 6bc7b073ef336ac2 | 2026-12-18 |
| トゥールのグレゴリウス『フランク人の歴史』1 巻（The Latin Library の本文）。マルティヌスの生年（1.36、l. 327）と没年（1.48、l. 423） | パブリックドメイン（中世初期の本文） | https://www.thelatinlibrary.com/gregorytours/gregorytours1.shtml | `cache/www.thelatinlibrary.com/gregorytours/gregorytours1.shtml` | 4653fa16ee49d4d9 | 2026-12-18 |
| J. Wordsworth・H. J. White 編、Nouum Testamentum … Latine I（1889〜1898）の OCR テキスト。3.4 でマタイ二五・四〇、四五 の形を確かめた（l. 21180〜21305）。cache のファイルはほかの本で取得したもの | パブリックドメイン | https://archive.org/download/nouumtestamentum01whit/nouumtestamentum01whit_djvu.txt | `cache/archive.org/nouumtestamentum01whit/nouumtestamentum01whit_djvu.txt` | 0e7953a5a4159fc1 | 2026-10-31 |
| archive.org の検索結果（資料の識別子を探すため）：Babut の Saint Martin de Tours（`babut-martin.json`、553098bd58d27169。0 件）、CSEL 16（`poetae-christiani-minores.json`、61077dbf7c2b219b）、マルティヌスの研究書（`martin-tours-studies.json`、d6c71ff9ad28e48b）、Analecta Bollandiana（`analecta-bollandiana.json`、c09da4415e408734） | 書誌 | `https://archive.org/advancedsearch.php?q=<検索語>&rows=…&output=json`。検索語は順に `title:("saint martin de tours") AND creator:(babut)`、`title:(poetae christiani minores)`、`title:(martin) AND creator:(delehaye OR reinkens OR lecoy OR babut)`、`title:(analecta bollandiana)` | `cache/archive.org/search/` | 本文に記した | 2026-12-18 |

マルティヌスの没年（397 年）と執筆の年（397 年ごろ）は一般に知られた年で、上の資料では確かめていない。上の資料から分かるのは、この書がマルティヌスの存命中に世に出たこと（後に書かれた手紙 II が、著者のまぼろしに死後のマルティヌスが現れたことを語る。NPNF l. 1777〜）だけである。

## 章の始まり

底本の章の番号（太字）は OCR で崩れるので、書き出しの語で引く。「画像」は archive.org の `page/nN` の N。「英訳」は `cache/ccel.org/npnf211.txt` の行。

| 章 | 書き出し | OCR の行 | 印刷ページ | 画像 | 英訳の行 |
|---|---|---|---|---|---|
| 0（献呈の手紙） | Seuerus Desiderio fratri karissimo | 6041 | 109 | n119 | 216 |
| 1 | Plerique mortales studio et gloriae | 6094 | 110 | n120 | 263 |
| 2 | Igitur Martinus Sabaria Pannoniarum | 6171 | 111 | n121 | 386 |
| 3 | Quodam itaque tempore | 6254 | 113 | n123 | 459 |
| 4 | Interea inruentibus intra Gallias | 6314 | 114 | n124 | 518 |
| 5 | Exinde relicta militia | 6370 | 115 | n125 | 561 |
| 6 | Igitur Martinus inde progressus | 6431 | 116 | n126 | 614 |
| 7 | Cum iam Hilarius praeterisset | 6487 | 117 | n127 | 663 |
| 8 | Nec multo post, dum agrum | 6548 | 118 | n128 | 721 |
| 9 | Sub idem fere tempus | 6562 | 118 | n128 | 741 |
| 10 | Iam uero sumpto episcopatu | 6620 | 119 | n129 | 804 |
| 11 | Sed ut reliquas uirtutes eius | 6704 | 121 | n131 | 853 |
| 12 | Accidit autem insequenti tempore | 6730 | 121 | n131 | 889 |
| 13 | Item, cum in uico quodam | 6780 | 122 | n132 | 922 |
| 14 | Nec minorem sub idem | 6851 | 123 | n133 | 985 |
| 15 | Quid etiam in pago Aeduorum | 6934 | 125 | n135 | 1029 |
| 16 | Curationum uero tam potens | 6948 | 125 | n135 | 1051 |
| 17 | Eodem tempore Taetradii | 7001 | 126 | n136 | 1101 |
| 18 | Interea cum de motu | 7061 | 127 | n137 | 1144 |
| 19 | Arborius autem, uir praefectorius | 7104 | 128 | n138 | 1172 |
| 20 | Adque ut minora tantis inseram | 7131 | 128 | n138 | 1210 |
| 21 | Constat autem etiam angelos | 7233 | 130 | n140 | 1272 |
| 22 | Frequenter autem diabolus | 7288 | 131 | n141 | 1313 |
| 23 | Clarus quidam, adulescens | 7344 | 132 | n142 | 1362 |
| 24 | Animaduersum est tamen | 7416 | 133 | n143 | 1419 |
| 25 | Nam cum olim audita fide | 7478 | 134 | n144 | 1472 |
| 26 | Sed iam finem liber postulat | 7573 | 136 | n146 | 1521 |
| 27 | Nemo umquam illum uidit iratum | 7600 | 136 | n146 | 1562 |
