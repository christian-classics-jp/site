# 校訂上の論点

レランスのウィンケンティウス『備忘録』の本文で、写本と刊本の読みが分かれる箇所、構文や語の意味の取り方が分かれて訳に響く箇所、聖書や古典の引用・暗示の形が訳に影響する箇所の一覧。ページ（`src/<節>/`）ごとに `<節>.md` を置く。訳は底本（Jülicher 1895 の本文、`../julicher-1895.txt`）の読みのとおりに行い、ほかの読みは記録にとどめる。訳注は、ほかの読みを知ると一般の読者の理解が変わる箇所にだけ付ける。各項の見出しのラベルは底本テキストの行頭のラベル（章.節）。

略号と資料の所在は次のとおり。資料の URL と取得情報は [../sources.md](../sources.md) にある。「l.」は各資料の OCR テキスト（`_djvu.txt` など）の行番号。

- 底本：A. Jülicher 編（1895）。「p. 4, 12」は印刷ページとその行。OCR は `vincenzvonlerin00jlgoog`。本文の画像は `cache/archive.org/vincenzvonlerin00jlgoog/page/nN_w1600.jpg`（N＝印刷ページ＋19）。
- 校注：底本の巻末の Anmerkungen zur Textkritik（pp. 53〜60）。「校注 4, 12」のように、本文のページと行で引く。OCR は上付きの数字（R¹ と R²、b¹² など）をよく読み誤るので、画像で読む。p. 53（1, 3〜5, 18）は `cache/archive.org/vincenzvonlerin00jlgoog/pages/72_full.jpg`、p. 54（5, 23〜13, 7）は `73_full.jpg`、p. 55（13, 12〜22, 4）は `74_full.jpg`、p. 56（22, 5〜）は `75_full.jpg`。
- 校注の略号（p. 53 と、編者の序 pp. XI〜XIII、OCR l. 690〜760）：
  - s：Sichardus の 1528 年の初版。底本の本文はこれを基にする。
  - p：Pithoeus の 1586 年の版。使った写本は C だけとみられる（序 p. XII）。
  - b：Baluze の三つの版。b¹＝1663 年、b²＝1669 年、b³＝1684 年。
  - R¹・R²・C・K：Baluze が使った四つの写本。C は Colbertinus（もと Pithoeus のもの。序 p. XII、l. 727）。R¹ は Migne の注が「古い Codex Regius」、R² は「新しい」ほうと呼ぶもの（1.1 の箴言三・一 の読みが校注と一致する）。K は、Migne の序が挙げる残りの一つ、コルビーの修道院の写本とみられる（PL 50 l. 52742〜52750、53399）。底本の編者は写本を自分では見ていない。
  - i：写本の根拠のない流布本の読み（多くは Costerius 1552 年）。
  - nach は「〜に従って」、om. は「欠く」、vgl. は「参照」、末尾の「— ?」は編者が決めかねている印。
  - 校注は、使った刊本から分かる異読を漏れなく挙げる方針（綴りの違いと誤植を除く。序 p. XIII、l. 750〜754）。R¹・R²・C・K は、Baluze の注から分かる分だけ。
- 底本の索引（Register）：巻末の語の索引。編者の語の取り方が分かる。1〜3 章にかかわる項目は OCR の l. 4480〜6635 の間にある（indicere は l. 5534、Lex は l. 5650、sancti は l. 6304）。
- Migne：PL 50（1846）。本文は col. 637 から（OCR l. 53408〜）。前に載る Galland の序（Migne が再録したもの）は、Baluze の 1684 年の版を使ったと言う（l. 52740〜52744）が、校注から推す b³ と食い違うところがある（3.3 の concilii）。底本の編者は、新しい版はほとんどが b³ を写そうとしたもので、Galland の版でも誤りがないわけではなく、Migne の本文は比較的信頼できるとする（序 p. XII、l. 704〜713）。b³ の実物は見ていない。注に Baluze の注（Bal.）を含む。11〜12 章は col. 651〜655（画像 330・331、OCR l. 54384〜54701。col. 655 は OCR だけ）。13〜14 章は col. 655〜658（画像 332・333、OCR l. 54702〜54910）。15〜16 章は col. 658〜660（画像 333 の右の欄・334、OCR l. 54911〜55037）。
- Oxford 1851：`vincentiilirine00vincgoog`。この OCR とスキャンは、p. 1 の後が p. 6〜9、その次が p. 24 で、間の本文（1.1 の終わり〜1.6 の初めと、3 章〜6 章の終わり近く）がない。1.1 の初め、1.6〜1.7、2 章には使える。欠けた部分については何の証拠にもならない。p. 24 は 6.10 の途中から（OCR l. 489〜）。11〜12 章は p. 40〜49（OCR l. 956〜1236）で欠けがなく、p. 46 は画像 `pages/57_full.jpg`（この範囲は印刷ページ＋11 が画像番号）。13〜14 章は p. 50〜59（OCR l. 1263〜1538）。15〜16 章は p. 60〜65（OCR l. 1556〜1728。p. 60〜62、65 は画像 `71`〜`73`、`76_full.jpg`）。
- NPNF：C. A. Heurtley の英訳（`cache/ccel.org/npnf211.txt`）。1〜3 章は l. 11337〜11514、4〜5 章は l. 11515〜11735、6〜7 章は l. 11736〜11940、8〜10 章は l. 11941〜12093、11〜12 章は l. 12094〜12292、13〜14 章は l. 12293〜12469、15〜16 章は l. 12472〜12622。付録 I（アタナシオス信条との比較）は l. 13899〜13955。
- PL 16：アンブロシウス『信仰について』の本文と注（Migne、1880 年刷。`cache/archive.org/patrologiaecur16mign/`）。5 章の引用元は 2 巻 16 章 141 節（col. 613）と 3 巻 15 章 128 節（col. 639〜640）。OCR は崩れるので、`pages/310_…`、`311_…`、`324_full.jpg` の画像で読む。
- 『年代記』：スルピキウス・セウェルス『年代記』（Halm 編、CSEL 1。`sulpiciiseveril00halmgoog`）。リミニの会議は 2 巻 41〜45 章（l. 5376〜5640）。
- 『ルキフェル派駁論』：ヒエロニムスの書の英訳（NPNF 第 2 集第 6 巻。`cache/ccel.org/npnf206.txt`）。リミニの会議は 18〜19 章（l. 36705〜36815）、キプリアヌスの会議のその後は 23 章（l. 36965〜36971）。
- CSEL 3.2：キプリアヌスの手紙（Hartel 編。`corpusscriptor203cypruoft`）。6 章のステファヌスの言葉は手紙 74, 1（p. 799、OCR l. 39040〜）、アグリッピヌスは手紙 71, 4（l. 37580〜）と 73, 3（l. 37906〜）。手紙の番号はこの版のもの。
- CSEL 3.1：同じ全集の前の巻（`sthascicaecilic00hartgoog`）。256 年のカルタゴの会議の議事録（Sententiae episcoporum）は l. 19863〜21127。
- ANF 5：キプリアヌスの手紙などの英訳（`cache/ccel.org/anf05.txt`）。手紙の番号は CSEL より一つ小さい（手紙 74 はここでは 73）。フィルミリアノスの手紙（CSEL の 75）は l. 39214〜。
- エウセビオス『教会史』：英訳（NPNF 第 2 集第 1 巻。`cache/ccel.org/npnf201.txt`）。洗礼の論争は 7 巻 2〜9 章（l. 37050 ごろ〜）。
- オプタトゥス：ミレウィスのオプタトゥス『ドナトゥス派駁論』（Ziwsa 編、CSEL 26。`soptatimilevita01ziwsgoog`）。9.8 の「死ぬはえ」の句は 7 巻 4（pp. 173〜174、OCR l. 12586〜12660）。
- 『パルメニアヌスの手紙駁論』：アウグスティヌスの書の 2 巻（`cache/www.augustinus.it/latino/contro_parmeniano/contro_parmeniano_2_libro.htm`）。同じ句は 10 章 20〜22 節。
- ウルガタ：Clementine 版の電子テキスト（`cache/raw.githubusercontent.com/seven1m/open-bibles/master/lat-clementine.usfx.xml`。全文が 1 行目に入っているので、章と節で引く）。
- Swete I・II：七十人訳の OCR（`cache/archive.org/oldtestamentingr01swetuoft/`、`oldtestamentingr02swetuoft/`）。
- L&S：Lewis & Short、A Latin Dictionary（1879）の電子テキスト（`cache/raw.githubusercontent.com/PerseusDL/lexica/master/CTS_XML_TEI/perseus/pdllex/lat/ls/lat.ls.perseus-eng1.xml`）。「l.」はこのファイルの行番号。語義の事実だけを使う。
- 『著名者列伝』：ヒエロニムスの書（Bernoulli 編、1895。`devirisinlustri00jerogoog`）。アポリナリオスは 104 章（l. 5446〜5454）、フォティノスは 107 章（l. 5471〜5481）。
- ヒエロニムス『年代記』：Fotheringham 編（1923。`jerome-eusebii_chronici_canones_fotheringham_1923`）。アポリナリオスは l. 46031〜46033、フォティノスの死は l. 46307〜46309。ただ『年代記』と書くときは、上のスルピキウス・セウェルスの書（フォティノスは 2 巻 36 章、l. 5149〜5175）。
- カッシアヌス：『ネストリオスに反対する、主の受肉について』の英訳（NPNF と同じ `cache/ccel.org/npnf211.txt`。l. 47075〜）。430 年ごろの、著者と同じ地方の書。レポリウスの撤回の手紙の引用（1 巻 5 章）は l. 47339〜47415、homo を人間の本性の意味で使うことについての訳者の注 2379 は l. 47445〜47451、呼び名の入れ替わり（4 巻 6〜7 章）は l. 49336〜49414。
- NPNF 2-4：アタナシオスの巻の、Robertson の序（`cache/ccel.org/npnf204.txt`）。フォティノスは l. 3030〜3045、4215〜4237、4526〜4532。信仰告白の書 Ecthesis の箴言八・二二 の読み方は l. 16606〜16625。
- NPNF 2-6：ヒエロニムスの手紙の英訳（`cache/ccel.org/npnf206.txt`。『ルキフェル派駁論』と同じ巻）。ポルフュリオスへの反論の巻数は l. 18464〜18469。
- NPNF 2-7：ナジアンゾスのグレゴリオスの手紙の英訳（`cache/ccel.org/npnf207.txt`）。アポリナリオスについての手紙 202（ネクタリオスあて）は l. 46076〜46143、手紙 101（クレドニオスあて）は l. 46161〜46487、その前の序は l. 46015〜46057。「別のだれか」と「別の何か」の区別は手紙 101 の l. 46225〜46237。
- ANF 3：テルトゥリアヌスの英訳（`cache/ccel.org/anf03.txt`）。『マルキオン駁論』3 巻 8 章は l. 30556〜、『プラクセアス駁論』27 章は l. 62219〜。
