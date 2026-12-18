# 資料

訳と調査に使った資料。ファイルはリポジトリの `cache/`（git 管理外）に置く。取得し直すときは URL から同じ場所に保存し、SHA-256 の先頭 16 桁で同じものか確かめる。

| 資料 | 権利 | URL | cache のパス | SHA-256（先頭 16 桁） | 取得日 |
|---|---|---|---|---|---|
| 底本：C. Halm 編、Sulpicii Severi libri qui supersunt（Corpus Scriptorum Ecclesiasticorum Latinorum 1、Wien: C. Gerold, 1866）の OCR テキスト（Google のスキャン）。写本の略号は l. 6015〜6028（p. 108）、『マルティヌス伝』の題は l. 6037〜6039（VITA SANCTI MARTINI EPISCOPI ET CONFESSORIS）、本文は l. 6041（献呈の手紙）から l. 7647（27.7 の crediderit.）まで。印刷の pp. 109〜137。すぐ後（l. 7669〜）は手紙 I（EPISTVLA PRIMA. AD EVSEBIVM）で、訳さない。編者の序（l. 194〜450）のうち、写本の系統と本文の方針（l. 305〜418）を読んだ。OCR は u を n、x を i や s、A を .i と読む誤りが多いが、語の並びは保っている | パブリックドメイン（編者 Halm は 1809〜1882 年。archive.org の別の資料 `rhetoreslatinimi00halm` などの書誌に Halm, Karl, 1809-1882） | https://archive.org/download/sulpiciiseveril00halmgoog/sulpiciiseveril00halmgoog_djvu.txt | `cache/archive.org/sulpiciiseveril00halmgoog/sulpiciiseveril00halmgoog_djvu.txt` | c7acde4662f601c8 | 2026-11-21 |
| 同上のページ画像。番号は N＝印刷ページ＋10（n119＝p. 109、n120＝p. 110、n121＝p. 111、n123＝p. 113、n124＝p. 114、n129＝p. 119、n135＝p. 125、n143＝p. 133、n145＝p. 135、n147＝p. 137 を画像の柱で確かめた。最初のページ n119 には柱がなく、本文の題で確かめた）。`node tools/fetch.js https://archive.org/download/sulpiciiseveril00halmgoog/page/nN_w1600.jpg cache/archive.org/sulpiciiseveril00halmgoog/page/nN_w1600.jpg` で取る。w1600 を指定しても幅は 810 px で、`node tools/image.js crop` の `--scale 2` で拡大すると句読点まで読める。本を始めたときに、n119（66d042f9cf6f15cb）、n120（e716a7d278a8d22a）、n121（59a28af484339777）の p. 109 の 1 行目〜p. 111 の 25 行目から献呈の手紙と 1 章を起こした（2026-12-18）。n123（9ab823e4bfaccb90）と n129（83c8375d46ebe1da）で聖句の隔字体を、n135（d953162af6e3212b）、n143（5151be1559ce4bfc）、n145（1f64f1f3199e4642）で角括弧を、n124（359a693d41de1739）と n147（4fd65de0e526b50d）でページの組みと本文の終わりを確かめた。n126（f70432ea6eaa9192）と n127（8017ea89d765e8ef）で、V の欠けの範囲の校注と、6.2 の聖句が隔字体でないことを確かめた。n122（7bf139313d1ab3da）と n128（641f9d11870ae085）は取っただけで読んでいない。献呈の手紙と 1 章の 577 語を OCR の語の列とスクリプトで比べ、合わなかったのはどれも OCR の読み誤りか、行番号・節の番号の混入（0.1 の i quod の i、0.3 の K anres の K、1.1 の lo eiinde の lo、1.6 の lolegentes の lo など）だった。句読点で OCR と違うのは、0.1 の karissimo. （OCR はコンマ）、0.2 の spopondisti. （OCR はコンマ）、0.5 の erubescerem: （OCR はセミコロン）で、どれも拡大した画像で確かめた | パブリックドメイン | https://archive.org/download/sulpiciiseveril00halmgoog/page/n119_w1600.jpg など | `cache/archive.org/sulpiciiseveril00halmgoog/page/` | 本文に記した | 2026-12-18 |
| 同上の書誌（archive.org の metadata）。編者の名（Karl Felix von Halm）と刊行年 1866 を確かめた。没年はない。印刷ページ番号の対応表（`_page_numbers.json`）は HTTP 404 で、ない。`sulpiciiseveril00halmgoog_scandata.xml`（79bc69e1237590b2）にもページ番号はない | 書誌 | https://archive.org/metadata/sulpiciiseveril00halmgoog | `cache/archive.org/sulpiciiseveril00halmgoog/metadata.json` | e2bebe9064d21791 | 2026-12-18 |
| A. Roberts 訳、On the Life of St. Martin（Nicene and Post-Nicene Fathers, Second Series XI）の CCEL の電子テキスト。レビューで読み比べる英訳。本文は l. 212（Preface to Desiderius は l. 216）〜1617（27 章の脚注 [43] の終わり）。章の番号は底本と同じで、節の番号はない。巻の初めの著者の紹介（l. 70〜208）から、著者の生没年（363 年ごろ生まれ、420 年没とされる）と、訳者が Halm 1866 のほかに Sigonius（1609）、Hornius（1664）、Vorstius（1709）の刊本も参照したこと（l. 125〜132）を取った | パブリックドメイン | https://ccel.org/ccel/schaff/npnf211/cache/npnf211.txt | `cache/ccel.org/npnf211.txt` | 8b1206d4e7488c65 | 2026-11-21 |
| 編者 Halm の生没年を確かめた、archive.org の書誌の検索結果（creator に Halm と 1882 を含む資料。Halm, Karl, 1809-1882 が `rhetoreslatinimi00halm`、`salvianipresbyte61salv` などに付く） | 書誌 | https://archive.org/advancedsearch.php?q=creator%3A%28halm+AND+1882%29&fl%5B%5D=identifier&fl%5B%5D=creator&fl%5B%5D=title&rows=10&output=json | `cache/archive.org/halm-search.json` | de0c7d642cabfb36 | 2026-12-18 |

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
