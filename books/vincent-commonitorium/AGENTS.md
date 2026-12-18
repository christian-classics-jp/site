# レランスのウィンケンティウス『備忘録』の決まり

レランスの修道の住まいの長老ウィンケンティウスが、ペレグリヌスの名で、エペソ公会議（431 年）の三年ほど後、434 年ごろに書いた書。ラテン語。公同の信仰の真理を異端の偽りから見分ける方法を、聖書と教会の伝承の二つに求め、「どこでも、いつも、すべての人によって信じられてきたこと」という基準を立てる。執筆の理由と基準（1〜3 章）、ドナトゥス派とアレイオス派、再洗礼の論争の例（4〜7 章）、ガラテヤ人への手紙と申命記による論（8〜10 章）、ネストリオス・フォティノス・アポリナリオス（11〜12 章）、三位一体と受肉についての脱線（13〜16 章）、オリゲネスとテルトゥリアヌス（17〜19 章）、ゆだねられたものと信仰の進歩（20〜24 章）、異端の者たちの聖書の使い方（25〜27 章）、教父たちの合意（28 章）。第二の備忘録は失われ、二冊の要約だけが残る（29〜33 章）。

次の本の決まりを、同じ語を同じ意味で使うかぎり引き継ぐ。ここには、この本で違うところと、この本に固有の決まりだけを書く。食い違うときはこのファイルを優先する。

- 異端・伝承・基準の語彙：『異端反駁』（`books/irenaeus-against-heresies/AGENTS.md`）。
- 論争のラテン語の文体、言い分の型、底本の起こし方の型：『テルトゥリアヌス小品集』（`books/tertullian-treatises/AGENTS.md`）と『護教論』（`books/tertullian-apology/AGENTS.md`）。
- 教会の一致と分裂の語彙：『キプリアヌス小品集』（`books/cyprian-treatises/AGENTS.md`）。
- 三位一体の語彙と東方の人名：『神学講話』（`books/gregory-nazianzen-theological-orations/AGENTS.md`）。
- 監督・修道の語彙：『マルティヌス伝』（`books/sulpicius-life-of-martin/AGENTS.md`）。

訳語表と名前の表は、本を始めたときに底本の OCR を通読して決めた既定。訳したページで合わなければ、理由を添えてここを直す。

## 節の形

- 章（1〜33）の番号は、底本（Jülicher 1895）のローマ数字に従う。Baluze の 1684 年の版の章割りで、英訳（NPNF）の章の番号も同じ。
- 節の番号はこの訳で付けたもので、底本にも英訳にもない。章の本文を `node tools/split-units.js` で、文の切れ目で 25 語以上のまとまりに切って番号を付ける。手で切り直さない。
- 底本の丸括弧の数字 (1)〜(43) は、16 世紀の版の別の章割り。章の途中にも出るので、底本テキストにも訳にも入れない。英訳の角括弧の数字 [1.]〜[87.] は英訳だけのもの。どちらもこの訳の節の番号とは合わないので、レビューで英訳と照らすときは、章と文の内容で照らす。
- 底本テキストは `research/julicher-1895.txt`。1 行 1 節で `<章>.<節> <本文>`（`2.5`）。
- 底本の 1 節ごとに、ラテン語の行、続けて訳の行を置く。訳の行は `2:5 ` のように章と節の番号で始める。
- 章の中では空行を入れない。章と章のあいだに空行を一つ入れる。
- 見出しは `# 1〜3 章　…` の形（章の範囲、中身）。英訳が各章に付ける題は底本にないので、見出しの参考にしない。
- 28 章の後、29 章の前に小型大文字で刷られた一文（p. 46 の 11〜14 行。Secundum commonitorium interlapsum est; neque ex eo amplius quidquam quam postrema particula remansit, id est sola recapitulatio, quae et subiecta est.）は、編者の序（p. IV）によれば写字生の付けた注記で、著者の文ではない。第二の備忘録が失われたことは読者に要るので、`29.0` の節として訳す。chapter-29-31 のページで、29〜31 章を split-units で足した後、`29.1` の行の前に `29.0 …` の行を普通の大文字・小文字で加える。著者の文でないことを訳注で示す。
- 底本の題（INCIPIT TRACTATUS PEREGRINI PRO CATHOLICAE FIDEI ANTIQUITATE ET UNIVERSITATE ADVERSUS PROFANAS OMNIUM HAERETICORUM NOVITATES）と結び（EXPLICIT TRACTATUS PEREGRINI CONTRA HAERETICOS）は、同じく写字生の手によるもので、底本テキストに入れない。書名は README から出る。
- ページの割り（`research/pages.json`）は、OCR の章ごとの語数（計 12,700 語ほど）と話の切れ目で、15 ページに分けた。章の途中では切らない。16 章の終わりの Nunc ad propositum redeamus（脱線の終わり）と、28 章と 29 章の境（第一の備忘録の終わり）はまたがない。1 ページは 490〜1,120 語ほど。

## 底本の扱い

- 本を始めたときに起こしたのは、最初のページの 1〜3 章の全部。最初のページのセッションは起こし足さずに page-context に進んでよい。次のページからは、各ページのセッションが page-context を作る前に、そのページの章を足す。足さないと page-context は空の抜粋を書き出す。
- 手順：`node tools/ocr-lines.js` に `pages.json` の `print` の一つ目の範囲から本文の行だけ（柱、聖書の箇所、`Vincenz von Lerinum.` と `1*` の折丁の印、Digitized by … を除く）を渡し、`--label <章>` を付けて 1 章 1 行のファイルにする。画像を見ながら `node tools/replace.js` の短い組で直し、`node tools/split-units.js` で底本テキストに足す。
- OCR（`vincenzvonlerin00jlgoog`）はきれいだが、行番号が語に貼りつき（omniums は omnium＋5、Adio は Ad＋10、Standern は 5＋tandem）、太い斜体の聖句をよく読み誤る（ridete は videte）。章の番号と (1) の形の番号も本文に混じるので除く。tarnen は tamen、nee は nec、eins は eius、uUa は ulla、ünde は Unde の読み誤り。
- 直し終えたら、同じ版の別のスキャンの OCR（`commonitoriumpro00vinc`。本文は l. 971〜3161、EXPLICIT は l. 3163）と語の列を比べ、違いがみな OCR の読み誤りか番号の混入であることを確かめる。二つの OCR が同じ誤りをすることもある（4 章、p. 5 の 31 行の fundata の後の `[` は、どちらの OCR にも出るが、画像では細い縦の汚れで、括弧ではない）ので、記号は必ず画像で確かめる。どの画像をどの範囲で読んだか、OCR と違ったところは `research/sources.md` の画像の行に書き足す。
- 画像の番号は、印刷ページ＋19（0020＝p. 1、0071＝p. 52。0020〜0024、0030、0040、0046、0050、0055、0063、0065、0071 を柱で確かめた）。IIIF（`tools/iiif-crop.js`）の番号も、`https://archive.org/download/vincenzvonlerin00jlgoog/page/nN_w1600.jpg` の N も同じ。幅 1,646 px あり、拡大しなくても句読点まで読める。`node tools/image.js crop <画像> pct:5,5,90,48` と `pct:5,48,90,48` の二つに切ると読みやすい。
- ページの組み：上が本文（行番号は奇数ページが右、偶数ページが左）、その下に聖書などの箇所（`1 Deut. 32, 7.` のように行番号と箇所）。校注はページの下になく、巻末の pp. 53〜60（Anmerkungen zur Textkritik）にまとめて「ページ, 行」で引く。`pages.json` の `print` の二つ目の範囲が、その章にあたる校注。`commonitoriumpro00vinc` の OCR では、p. 54 の校注（5, 24〜13, 7）の番号だけが本文から離れて l. 3303〜3429 に並ぶ。l. 3233 の dilacerata monasteria（5, 24）から l. 3300 の adnuntiant（13, 7）まで、並びの順に対応する。番号と項目の対応表は `research/sources.md` にある。
- 起こすのは本文だけ。章の番号、(1)〜(43)、行番号、柱、聖書の箇所は起こさない。行末で分けられた語はつなぐ。
- 綴り、大文字・小文字、句読点は刷られたとおり（literis、adtentione、conlatas、inlustranda、Arrius、Jovinianus、tentatio、Coronas でなく coronas）。deus、dominus は小文字、聖書を言う Lex は大文字（divinae Legis）で刷る。疑問符と感嘆符もそのまま起こす。
- 太い斜体は、聖書などの言葉の引用と借用（1.1 の interroga patres tuos …、17 章の humana … tentatio のように、地の文に織り込んだ語も）。底本テキストには普通の字で起こす。そのままの引用は、訳では『』に入れて出典を付ける。地の文に織り込んだ借用（下の欄に cf. が付く）は『』に入れず、口語訳の語を使って訳し、箇所を `// ` メモに書く。斜体で cf. がなくても、人の呼び名や悪口に使った名詞だけの借用（9.7 の vas electionis、magister gentium、9.8 の ranae、cyniphes、muscae moriturae）は同じ扱いにする。聖書でない引用（5 章と 28 章より後の教父や教皇の言葉）も斜体で刷られるので、引用なら『』に入れ、出典は `// ` メモに書く。
- 角括弧 [ ] は、編者が後の書き込みとみた語（14 章の saecularium [et Manichaeorum]。校注 21, 26）。底本テキストに残して訳さず、`// ` メモに書く。山括弧 < > は編者の補い（23 章の consolidet <et> firmet、28 章の publicae <ac> generalis）。底本テキストに残し、補って訳す。† は、編者が本文が壊れているとみた印（17 章の virum † aut facile deponeret。校注 27, 15 は、aut の前に同じ形の句が落ちたとみる）。底本テキストに残し、訳はそのまま読める形で行い、メモに書く。
- 編者は写本を自分では見ず、古い刊本とその注から本文を作った（序 pp. XI〜XIII）。校注の略号：s は Sichardus の 1528 年の初版、p は Pithoeus の 1586 年の版、b は Baluze の三つの版（1663、1669、1684 年。b¹〜b³）、R¹・R²・C・K は Baluze が使った四つの写本、i は写本の根拠のない流布本の読み（多くは Costerius 1552 年）。nach は「〜に従って」、om. は「欠く」、末尾の「— ?」は編者が決めかねていること。本文は初版を基にし、後の版の読みがよいところだけ改めてある。
- 訳は底本の読みに従い、ほかの読みが訳に関わるときだけ `// ` メモに書く。読者の理解が変わる箇所にだけ訳注を付ける。

## 文体

- 地の文は敬体（「〜です」「〜ます」）。著者は自分の覚えのために書くと言う（1.6）が、読まれることを見越して論を進めるので、『異端反駁』『テルトゥリアヌス小品集』と同じ文体にする。
- 書き手は「わたし」。dicimus、diximus など書き手一人のことを言う複数も「わたし」にするか、主語を出さない。キリスト者一般を言うときは「わたしたち」。例を挙げて示す側の複数（17.2 の inculcare debemus）も「わたし」。1 章の修道の暮らしを言う複数（vitantes … incolamus、condidimus）は、書き手一人のことなので「わたし」。
- 読み手に向けた二人称は「あなた」。だれとも決めない二人称（10 章の quem tu prophetam … putes）も、読み手への語りかけなので「あなた」でよい。
- 「ある人は言うだろう」（Dicet aliquis、Hic forsitan requirat aliquis）で導く問いや反論は、「」に入れて常体にし、「と、尋ねる人がいるかもしれません」などと受ける。答えは地の文の敬体。原文の問いと答えの速い運び（3 章の Quid, si …? Tunc …、10 章、24 章の Quid est …? と Quid tum?）は、問いを一つずつ立てて答える形のまま訳し、まとめない。
- 異端の者たちの言葉（9 章のペラギウス派、21 章、26 章）は「」に入れて常体にし、自分たちは「われわれ」、相手は「おまえたち」。21 章の、ひそかに誘う言葉（venite から capere secretum まで。et item も言葉の中）は箴言九章の女の誘いと重ねてあるので、どちらも「〜しなさい」とし、furtim を「こっそりと」でそろえる。
- 教父、監督、教皇の言葉の引用（5 章のアンブロシウス、6 章、28 章、30〜33 章）は『』に入れ、敬体にする。出典は本文に括弧で入れず、`// ` メモに書く。引用が章の中で節をまたぐときは、『』を節ごとに閉じず、引用の終わりで閉じる（verify の「unbalanced」の WARN は認める）。
- パウロなどの聖句をいくつもつなぐところ（7.5〜7.8）は、底本の字体で分ける。語句が全部斜体のままの引用は『』に入れる。著者が語尾を変えて自分の文に織り込んだところ（立体が混じる）は『』に入れず、口語訳の語を使って敬体で訳す。どちらにも、箇所ごとに出典を本文に付ける。つなぎの語（「この者たちは」「また」）は訳で補う。聖句の『』が節をまたぐときも、引用の終わりで閉じる（verify の「unbalanced」の WARN は認める）。聖句の文言で 60 字を超える WARN も認める。
- 使徒の言葉を書き手がふくらませて言い直すところ（8 章、22 章、24 章）は、聖句は『』に入れ、言い直しは地の文の敬体で訳す。ただし 22 章の Custodi, inquit, propter fures … から nova までと、24.1 の Devita, inquit, quasi viperam … percutiant のように、使徒がテモテに語り続ける形のところは、台詞として「」に入れ、常体の命令（「〜しなさい」）にする。くり返し引かれる聖句（Depositum, inquit, custodi）と著者の問い（Quid est depositum?）は、台詞を閉じて地の文に出し、聖句は『』に入れて「と言います」で受ける。この章の台詞と、21 章の異端の者たちの言葉が節をまたぐときも、終わりで閉じる（verify の「unbalanced」の WARN は認める）。
- 神、キリスト、聖霊の動作は尊敬語にする。受け身や可能と紛れる「〜られる」は避ける（「お試みになる」）。神が主語の sinere、pati、permittere は「お許しになる」とし、「しておかれる」としない。神の知恵やいつくしみが主語のとき（23.6、23.16）も尊敬語にする。神やことばが主語の受け身（15.3、16.6 の factus）は、「ご自身が造られ」では尊敬語と紛れるので、「〜そのものが造られ」「造られた方となり」とする。同じ一人を指す同格（15.5 の domini ac dei nostri filii autem sui）は、「方」を一度だけ使ってまとめる。口語訳の引用の中の「試みられる」はそのままにする。異端の説や、退ける誤解を述べるところ（12 章、14.1、14.3、15 章の一部）のことばとキリストには尊敬語を使わない（『異端反駁』3.18 と同じ）。使徒、教父、監督、教皇には尊敬語を使わない。
- 同じ形の句を重ねる修辞（5 章の列挙、20 章の nunc … nunc、23 章の nihil … nihil、33 章の inhaereant, adglutinentur, immoriantur）は、句の数を減らさず、短い文に分けて重ねる。接続詞なしに並ぶ名詞（universitatem antiquitatem consensionem、22.6 の ingenio exercitatione doctrina）は「、」で並べ、「と」でつながない。列の終わりの postremo は「そして」。
- ラテン語どうしの語呂合わせ（literas … lituras、nove … nova）は、訳で通じなければ意味だけを訳し、`// ` メモに原語を書く。
- 修辞疑問は「〜でしょうか」「〜ではありませんか」で終え、「？」は使わない。感嘆の文の「！」も、敬体の文の調子で足りるなら使わない。

## 固定する訳

2 章の基準の文は、次の形に固定する。要約（29 章）や紹介文などで引くときもこの形を使う。

- quod ubique, quod semper, quod ab omnibus creditum est：**どこでも、いつも、すべての人によって信じられてきたこと**。
- universitas／antiquitas／consensio：**普遍性、古さ、合意**（この順。編者の序〔p. VI〕は、著者がわざとこの順に並べたと言う）。下の訳語表の訳し分けを見る。

## 訳語表

| 原語 | 訳 |
|---|---|
| catholicus（ecclesia、fides、dogma など） | 公同の（公同の教会、公同の信仰）。『ポリュカルポスの殉教』『イグナティオスの手紙』と同じ。『キプリアヌス小品集』の「カトリック教会」は作品の題による訳で、ここでは引き継がない。2 章で著者は、すべてを普遍的に含むという名の意味そのものから論じるので、意味の見える訳にする |
| catholicum（2 章の、名詞として） | 公同のもの |
| catholici / Christianus catholicus | 公同の信仰に立つ人々／公同の信仰に立つキリスト者 |
| universitas / universalis・universaliter | 普遍性／普遍の・普遍的に（concilium universale は「公会議」。3.3 の universalis concilii decreta は「公会議の決定」）。部分（pars、portio）と対になって教会の全体を言うとき（5 章の non partis alicuius sed universitatis、27 章の universitatis integritatem）は「全体」 |
| antiquitas / vetustas / antiquitus | 古さ／古さ（2 語を区別しない。同じ文に並ぶときは vetustas を「古くからのもの」）。時代を言うとき（2.5、3.3 の in ipsa vetustate）は「その古い時代そのもの」／古くから |
| consensio / consensus | 合意（教父たちの一致した見解。unitas の「一致」と分ける） |
| unitas | 一致（教会の）／一つであること（三位一体とキリストのペルソナの。13〜16 章） |
| novitas / novitates / novus・novellus・novitius | 新しさ／新しいもの、新しい教え（文脈で）／新しい。antiquitas の「古さ」と必ず対になるように訳し、「革新」「新奇」としない |
| profanus / profanae novitates | 俗悪な（口語訳第一テモテ六・二〇 の「俗悪な」。この句をくり返し引く書なので、地の文でもそろえる）／俗悪な新しいもの。sacer、sacratus と対にされるところでは「神聖でない」を補ってよい |
| profanas vocum novitates（第一テモテ六・二〇） | 俗悪な新しい言葉。口語訳の「俗悪なむだ話」はギリシア語の別の読みに当たり、novitates に立つ論（21 章、24 章）が通らないので言い換える。初めて引くところに `// ` メモで口語訳の文言を書き、訳注を検討する |
| depositum / deponere | ゆだねられたもの（口語訳の「ゆだねられていること」。22 章で「何か、すなわち…」と名詞で説くので「もの」にする）／ゆだねる。1.5 の apud nos deposita も同じ |
| signaculum / signare / dissignare（5 章） | 封印／封印する／封印を解く。「地境」としない |
| vesania / sanitas | 狂気／健全さ（体についての 3.1 は「健康」）。4.1 と 5.6 で対にされる |
| sacrilegus | 神聖を汚す（『護教論』『テルトゥリアヌス小品集』と同じ） |
| traditio / tradere | 伝承（『異端反駁』と同じ。「伝統」としない）／伝える、伝え渡す |
| lex divina・divina Lex・sacra Lex | 神の律法。旧約の律法だけでなく聖書の全体を言う（25 章で預言者や福音書まで含む）ので、2.1 に訳注を付ける。sacra Lex は「聖なる律法」 |
| canon（scripturarum、divinus） | 正典 |
| scriptura / eloquia divina・oracula | 聖書／神のみことば。23.18 の scripturae chirographum は聖書でなく、会議の決定などの書いたものなので「書かれた証書」 |
| regula / regula fidei / norma / linea | 基準／信仰の基準（『異端反駁』の regula veritatis「真理の基準」とそろえる）／規範／線（2.3 の interpretationis linea は「解釈の線」） |
| dogma / doctrina / disciplina | 教理／教え。人の資質を言うとき（2.1 の sanctitate et doctrina praestantibus viris）は「学識」／教え（『護教論』。しつけや規律を言うところは「規律」） |
| sententia / definitio・definita / decretum / scita | 見解／定め／決定／定め。3 章の paucorum temeritas と対になる decreta は「決定」。18.3 の sententiae（テルトゥリアヌスの名文句）は「格言」。scita と definita が並ぶ 4.6 では scita を「決まり」、5.8 の decreta et definita は「決定と定め」。23.8 の definitio（教理の中身が定まっていること）も「定め」 |
| sensus / intelligentia（ecclesiastica） | 理解、意味（聖書の。文脈で。intelligentia と並ぶ 23.3 と、23.18 の fidei sensus は「意味」、catholicus sensus は「公同の理解」、23.8 の、手足と並ぶ sensus は「感覚」）／理解（教会の） |
| interpretari / exponere | 解釈する／説き明かす。2.3 の propheticae et apostolicae interpretationis は「預言者と使徒の書の解釈」（預言者や使徒がする解釈ではない。29 章の scripturae caelestis intelligentia が言い換え）。異端の説などについての exponere（12 章）は「述べる」 |
| haeresis / haeretici / haeretica pravitas | 異端／異端の者たち（『異端反駁』と同じ）／異端のよこしまさ |
| schisma / schismatici | 分裂（『キプリアヌス小品集』と同じ）／分裂の者たち |
| error / fraus・fraudulentia / perfidia | 誤り／欺き／不信仰（『マルティヌス伝』と同じ） |
| maiores / patres / sancti patres | 先祖たち、先人たち（文脈で。聖句の中は口語訳。教会の信仰、戒め、定めを残した人々を言うとき〔4.6、5.2、5.5〕と、maiorum memoria〔11.5〕の「先人たちの時代に」は「先人たち」）／父たち（教会の。「教父」と補わない。教皇や使徒も入りうる）／聖なる父たち |
| sacerdos | 祭司。この書ではおもに監督を指す（会議に集う sacerdotes、Gallorum sacerdotes）。『マルティヌス伝』と同じく「祭司」とし、初めに出るところでメモに書く |
| episcopus / antistes / presbyter / clericus / levita | 監督／監督／長老／聖職者／レビ人（執事のこと。メモに書く） |
| papa / apostolica sedes | 教皇（この書ではローマの監督だけに付く。6 章のステファヌス、32 章のクシストゥスとケレスティヌス。当時の papa はほかの監督にも使われた呼び名なので、初めて出るところでメモに書く）／使徒座 |
| magister / magisterium / doctor / tractator | 教師／教師の務め、教え（文脈で）／教師、教える者（magister と並ぶとき）／説き明かす者（28 章） |
| magistri probabiles（3.4、29 章） | 認められた教師（「確からしい」ではない） |
| confessor / martyr | 告白者（信仰を言い表して苦しみを受けた人）／殉教者。5.9 の confessorum principes は「告白者たちのかしら」 |
| angeli / archangeli | 御使たち／御使のかしらたち（口語訳ユダ九） |
| monasterium / remotior villula / saecularis militia | 修道の住まい（『マルティヌス伝』と同じ。紹介文では読者に通じやすい「修道院」を使う）（1.3 の habitaculum は「居所」）／人里離れた小さな村／世の務め（1.4。兵役か役人の勤めか決まらないので「軍務」としない。メモに書く） |
| religio / pietas / impietas | 信心（4.1、6.3、6.6、7.4。形容詞 religiosus は、人には「信心深い」〔6.2〕、5.6 の religiosae vetustatis は「敬虔な古さ」。21 章と 23 章の、教えとして信じ守るものの全体を言う religio も「信心」で通し、23.8 の christiana religio は「キリスト教の信心」。fides の「信仰」、pietas の「敬虔」と分ける。1.4 の portus religionis は「信仰生活の港」）／敬虔（聖句でも。口語訳第一テモテ六・五 の「信心」、第二テモテ二・一六 の「不信心」は使わず、メモに書く）。7.3 の laesae pietatis は、親への「敬い」。23.16 の divina pietas は、神の「いつくしみ」／不敬虔 |
| prima fides（第一テモテ五・一二） | 最初の信仰。口語訳の「初めの誓い」では、7.4 の immutatae fidei とも、8 章の primae fidei ともつながらない |
| rebaptizare | 洗礼を授け直す（6.4 に訳注） |
| adinventio / vaniloquium | 新しく考え出されたこと（動詞 adinvenire は「考え出す」。11.12）／むだ話（口語訳第二テモテ二・一六）。7.6 の vaniloqui は、そのままの引用なので口語訳テトス一・一〇 の「空論に走る者」。profanas vocum novitates「俗悪な新しい言葉」とは別の句 |
| praepositi（22.2） | 指導者（『キプリアヌス小品集』と同じ。「監督」と分ける） |
| credere（人に物を。22 章） / auctor・institutor（22.4） | 任せる／作り出す者・立てる者。depositum の「ゆだねる」と分ける。doctrina は 22.4 では「教え」、22.6 では「学識」 |
| forma・formula / exemplum | 手本／例。6.1 の告白者たちの exemplum は「模範」。教会で起こった人や出来事（11.1、17〜19 章）は「実例」、聖書から引いた箇所（17.7）は「引用」 |
| moles（exemplorum、voluminum、probationum） | 積み重ね。21.2 の、押しつぶす力としての moles は「重い塊」 |
| secta | 派（異端の。17.1）／学派（哲学の。18.2）。12.3 のフォティノスの secta は「説」 |
| scientia / philosophia divina（17 章） | 知識（17.5 の graeca、hebraea は「ギリシア語の学問」「ヘブル語の学問」）／神の哲学（「人間の哲学」と対） |
| fides（人やその主張への。17.3） | 信用。「信仰」としない |
| commonitorium | 備忘録（書名も本文も） |
| recapitulatio / recapitulare | 要約／要約する（『異端反駁』の「まとめ直す」は救いについての語なので使わない） |
| evangelizare / adnuntiare / praedicare | 宣べ伝える／告げ知らせる／宣べる。著者は初めの二つを同じことに使い、24 章と 33 章ではガラテヤ一・九 を adnuntiaverit で引く |
| accipere / semel（信仰について） | 受ける（ガラテヤ一・九 の accepistis も。口語訳の「受けいれた」は使わない）／一度。semel の付く受け身は「一度伝えられ、受けられた」と完了の形にし、「〜てきた」としない（21.1） |
| cauta・sancta（cavere、sancire の受け身。9 章） | 定められた |
| damnare | 退ける（教えや誤りを）。人についての裁きは「有罪とする」 |
| magisterium と documentum（10.1） | 教会の教えの実例。「文書」としない |
| temeritas / audacia / praesumptio / curiositas | 向こう見ず／大胆さ、厚かましさ／思い上がり／詮索 |
| tentatio / tentare | 試み／試みる（口語訳申命記一三・三）。10〜20 章を貫く語なので「誘惑」としない。人の名や persona の属格が付く tentatio（17.3、17.14）は、その人が受けた試みではなく「〜という試み」。第一コリント一〇・一三 を織り込む 17.14 も、口語訳の「試錬」を「試み」にする。tentare が「〜しようとする」の意味のところは別 |
| propheta aut somniator（申命記一三章） | 預言者または夢みる者（口語訳） |
| dii alieni / errores extranei | ほかの神々（口語訳）／よその誤り。著者が alienus を extraneus と言い換えるつながりは `// ` メモに書く |
| anathema（sit）/ anathemare | のろわるべきである（口語訳ガラテヤ一・八）／のろわれた者とする。16 章の Anathema … Photino は「フォティノスはのろわるべきである」。宣言なので、地の文の敬体の中でもこの文だけ常体にし、掛かる分詞は「この者は、〜」と次の文で受ける。anathemare の命令や受け身（9.7、24.11）は「のろわれた者とせよ」とし、anathema sit と分ける |
| vipera / scorpio / basiliscus（24.1） | 毒蛇／さそり／バシリスク（『テルトゥリアヌス小品集』と同じ） |
| scelus / impietas / flagitium / turpitudo（24.8〜24.9） | 悪行／不敬虔／恥知らずな行い／恥ずべき行い |
| auctor malorum（24.8） | 悪を作り出す者（22.4 の auctor「作り出す者」とそろえる） |
| beatus / benedictus / inquam（16 章） | 幸いな／祝福された。Beata … ecclesia の五度のくり返しは、「（わたしは言います。）教会は幸いです。」の短い文を五度とも出す |
| haereses（第一コリント一一・一九）/ probati | 異端／試された者（『キプリアヌス小品集』と同じ。口語訳の「分派」「ほんとうの者」では論が通らない） |
| profectus / proficere / permutatio / mutare | 進歩／進歩する（7.7〜7.8 の、不敬虔へ proficiunt と、それ以上は proficiunt は、どちらも「進む」）／変質（23 章で対にされる。「変化」ではなく、別のものになること。動詞 permutare は「変質させる」、commutare〔23.13〕は「別のものに変える」。23.4 の status habitusque mutetur は、許される側の変わりようなので「変質」を使わない）／変える。人のそなえる profectus（11.4）は「長所」 |
| nove … nova（22 章） | 新しい言い方で…新しいことを |
| trinitas / unitas trinitatis / trinitatis plenitudo | 三位一体／三位一体が一つであること／三位一体の完全さ（12.4、13 章）。24.7 で語を入れ替えた unitatis trinitas は「一つでありながら三位であること」 |
| unus（神とキリストについて） | unus deus は「唯一の神」（16.3、16.7）、unus Christus は「一人のキリスト」、本性や実体やペルソナが一つなのは「一つ」。「一人の神」は、ペルソナが一つと読めるので使わない |
| facere / creare（15.3、16.6 の、肉とことばについて） | 造る／創造する（並ぶので分ける。一語だけで出る 13.10 の creatus は「造られた方」のままでよい） |
| homo（15.2、15.6、16.5 の、神と結ばれた） | 人。ことばが受け取った人間の本性のことで、人間一般でも、すでにいた別の人でもないので、「キリストのうちで」「この方」を補う |
| dominus maiestatis（15.3、26 章。第一コリント二・八） | 栄光の主（口語訳）。maiestas はほかでは「威光」 |
| solitarius（12 章） | ただひとり。神（12.3）にもキリスト（12.4、12.10）にも同じ語を使う |
| adsumere（12.10、13 章、15 章の、ことばが人を） | 受け取る。ことばが主語の分詞 adsumentis は「受け取る側である、ことば」、人の adsumptus は「受け取られた」とし、「受け取ることば」と続けない |
| iactitare（10.3、12 章） | 誇る |
| gratia humana（11.4）、人の gratia（17.9、17.13、17.16） | 人々の好意（gratia divina「神の恵み」と同じ語であることはメモに書く）。17.10 の、知恵の gratia は「恵み」 |
| sancti（populus と対になるとき。11.2） | 聖なる人々。「聖徒」としない |
| aedificator / aedificatio（ecclesiae。11.12） | 教会を建てる人／建てるもの。口語訳の「徳を高める」は使わない |
| lepra（11.12） | 重い皮膚病（ほかの本と同じ） |
| persona | ペルソナ。『神学講話』の πρόσωπον と同じ。14 章で著者は、役者の演じる persona（仮面、役）と比べて論じるので、「位格」では論が通らない。三位一体とキリストについての訳注は、初めて出る 12.4 に付けた。役者の persona は「役（ペルソナ）」とし、14 章の初めの訳注は、役者の仮面や役をも言う語だという点だけにする。人一人を言う persona（10 章の excellentes personae、17 章の tanta persona、23.4）は「人」「人物」 |
| substantia / consubstantialis / substantivus・subsistere | 実体／実体を同じくする／実体のある（「人のペルソナ」の「人」に掛かって読めない語順にする。副詞 substantive は「実体をもって」）・実在する（13.8 の ex … natura subsistens は「〜から成り立つ」）。『神学講話』の οὐσία は「本質」だが、14 章で見せかけ（simulatio）と対にされ（per substantiam）、substantivus、subsistere と語をつなぐので、ラテン語の書ではこの本で「実体」とする（『護教論』22.5 と同じ）。消えない中身を言う語として通す |
| natura / proprietas | 本性／固有性（どちらも『神学講話』と同じ）。23 章の、教理や芽の proprietas は「固有の性質」、23.18 の呼び名の proprietas は「的確さ」 |
| numerus（23 章） | 23.4 の numeri は、全体を作る「部分」。numerus aetatis は「年齢の数」、membrorum numerus は「手足の数」 |
| institutio / distinctio（23 章） | 教え（21.1 の terrena institutio は「地上の制度」）／細やかな区別（仕上げではっきり分かれること。16 章の三位一体と本性の distinctio は「区別」） |
| informare / expressus・enucleatus / confirmatus（23.16） | 下描きする（「形のない」ではない）／言い表された・説き明かされた／確かにされた（firmare の「確かにする」とそろえる） |
| excolere / limare・polire（23 章） | 手入れする（畑にも、教理にも）／やすりをかける・磨く |
| consignare（6.6、23.18） | 引き渡す |
| divinitas・deitas / humanitas | 神性／人性 |
| verbum（deus verbum、dei verbum） | ことば（神であることば、神のことば）。ヨハネ一章の引用だけ口語訳の「言」 |
| theotocos / christotocos | 神の母（テオトコス）／キリストの母（クリストトコス）。12 章で初めて出るところだけ括弧の読みを付ける。「神の母」は『神学講話』と同じ |
| confusio / conversio（神性と人性の） | 混合／転化（変わって別のものになること） |
| mens / ratio / sensus / intellectus（12 章、13 章の、人の魂の） | 知性／理性／感覚。13.1 の pro sensu mentis は、目や耳の感覚と紛れるので「知性の働きの代わりに」／理解する力（13.11） |
| alius atque alius / aliud atque aliud（13 章） | 別の方と別の方／別のものと別のもの。男性はだれか（ペルソナ）、中性は何か（実体）を言う。三位一体と救い主の二つの文で、語の順だけが入れ替わる形にし、「ペルソナ」「実体」を補わない（すぐ後の答えが説く）。alter … alter は「A である方と、B である別の方」、ペテロとパウロには「別のパウロ」 |
| quaternitas（13.3、16 章） | 四位一体。trinitas をもじった語で、父、二人の子、聖霊で四つになる |
| corruptibilis / corruptio（13.12、14.6、16 章の、本性の） | 損なうような／損なわれること |
| incommutabilis / commutatus（13.10、14.9） | 変わりえない、変わることのない／変化を受けた。退けられる conversio の「転化」と分ける |
| agere / actio / actus（14 章） | 人を目的語にするとき（quem agit）は「演じる」、actus は「芝居」「演技」、actio は「行い」、役がなくなる話（14.9）では「演技」。imitari は「まねる」、simulare・fingere は「装う」、simulatio・simulatorius は「見せかけ（の）」、imitativus は「まねた」（16 章の simulatoriae … substantivae も 14.9 とそろえる）、adumbratus・adumbrate・putativus は「見せかけの」 |
| suscipere / gerere（14 章） | 本性や人間のもの（nostra、naturam）は「受け取る」、役やペルソナは「引き受ける」／（人間のことを）行う |
| gratia / liberum arbitrium（24 章） | 恵み／自由意志 |
| synodus / concilium | 会議／会議。固有の名としてのエペソの会議は「エペソ公会議」、基準として言う concilium universale は「公会議」 |

## 文型の訳し方

- 長い複文は、主文の動詞を先に見つけ、従属節を「〜ので」「〜とき」「〜ために」でつなぐか、切れ目で分ける。分けたときは、理由なら「〜からです」、目的なら「〜ためです」で主文とのつながりを残す。目的の「ため」は、分詞でなく ut 節の主動詞に付ける（1.4 の placantes … vitare possimus は「避けられるようになるため」）。「こうして」で結果に変えない（7.1）。長い目的の節は「次のため」と予告せず、主動詞の目的を「〜ためです」と先に出し、関係節の描写は後の文に回す（20.6）。仮定を挟む長い理由の文でも「〜からです」を落とさない（15.1）。奥義や教えの中身を言う quod 節は、「その奥義とは、次のことです」と中身を先に出し、中の propter の句は後から「〜からです」で付ける（15.6）。教えや決まりを言う ut 節の中の、接続法の関係節（23.8 の quod … admittat … sustineat）は、「〜からです」にせず、「〜てはなりません」「〜べきです」と求めの形を続ける。関係節の videant、cognoverit など、認める側の動詞は「見える」「分かる」と出し、関係節を理由の文に変えない（1.7、3.4）。
- omnes は、基準の文（2.4）では「すべての人」。祭司や教師など、限った人々を受けるとき（2.5、3.4、28〜29 章）は「その全員」「すべての祭司と教師」とし、だれの全員かを示す。
- enim、nam、namque、etenim は「というのも、」「〜からです」で受けて因果を残す。修辞疑問の前の nam（5.5）と enim（18.1）も「というのも、〜でしょうか」で残す。quamobrem は、分けた初めの文でなく、主動詞の文に付ける（17.15）。例を挙げる nam は「たとえば」でもよい。igitur、ergo、itaque は「そこで」「それで」。話に戻る igitur は「さて」（7.4 のように、脱線の終わりを言う文のすぐ後も）。
- 文を分けるとき、ut opinor などの挿入は、掛かる動詞の文に付け、事実として述べた部分に付けない（6.5）。tantus や tam の列挙を受ける ut は、「これほどのものがそろっていたのです」のように受け直し、「ですから」だけでつながない（6.8）。結果の ut の中に譲歩の etsi があるとき（17.18）は、「そのため、〜」で結果を先に出し、「たとえ〜としてもです」を後に付ける。間接疑問（quam、quanta）は「どれほど〜かということです」で受け、独立した感嘆の文にしない（6.3、7.5）。
- scilicet、videlicet、id est の言い換えは「すなわち」「つまり」で受け、落とさない。Quid est …? に答える Id est, quod …（22.4）は言い換えでなく答えなので、「それは、〜もの」とする。このことばの説明で論が進む（8 章、10 章、22 章、24 章）。聖句から切り出した一語を説く id est（24.4 の Vocum, id est）は、その語だけの言い換えにし、掛かる相手の名詞（novitates）を混ぜない。
- hoc unum … ut（23.16）の中身は ut 節の動詞で出し、動名詞の奪格（tractando）は「〜して」と従える。quoque の「も」は直前の語に付け、主語に移さない（23.10 の triticei quoque dogmatis は「同じく麦である教理」）。「疑いはない」と先に言うときは、その中身をすぐ後に置く（23.6）。
- quasi、velut、quidam（quaedam … tentatio、quasi generali）の和らげは、「いわば」「〜のような」で出す。だれが何にたとえられるかが紛れるときは、「〜と見て」「〜から逃げるように」と開く（11.8）。比喩が重なるときは一度でよい。形容詞に付く quidam（17.11 の incredibili quadam、18.2 の mira quadam）も「いわば」。人に付く quidam（10.1 の excellentes quaedam personae、10.6 の quosdam magistros）は「ある」で残す。
- fere は軽い「およそ」「ほとんど」で残す。2.5 の omnia fere は「およそすべて」とし、基準の根拠を崩すように強く訳さない。
- 「〜でないか、あるいは少なくとも」（vel certe、aut certe）は断りを落とさない。2.5 の omnium vel certe paene omnium「すべての、あるいは少なくともほとんどすべての」は、基準の中身に関わる。
- eo quod、quod＋接続法で異端の者たちの言い分を伝えるところは、受けて、著者の主張と分ける。本人が主語の文は「〜と言います」「〜と言うのです」、説の中身だけを述べる文は「〜というのです」「〜といいます」。文を分けたときは、分けたどの文もこの形で終える（12.10）。説の理由を言う eo quod は「〜からだ、というのです」とし、理由と伝聞の両方を残す（24.8、24.9）。13〜15 章も同じ。続く誤解や説の全体を「」に入れて常体にしてもよい（14.1、14.3）。
- 「A でなく B」（non … sed）の対句は、両側の形をそろえる。non solum … sed etiam は「〜だけでなく、〜も」。tantum や solum のない non iam … sed（4.2）は「もう〜ではなく」。neque enim …, sed（5.8）の sed は「むしろ」で出す。
- 奪格の独立句は主文の動詞に掛け、別の命令や文に立てない。不定詞をまとめて受ける文（24.4 の … ignorasse errasse … pronuntietur）では、期間の奪格を、受ける動詞でなく不定詞の側に置く。9.8 の nobis auctoribus は「〜として」、13.14 の salva unitate は「〜を損なわずに」、14.9 の manente substantia は「〜したまま」。et hoc、idque の付け足しの強めは「しかも、〜」で出す（9.8）。
- 否定文のすぐ後で、否定された中身を関係代名詞などが受けるとき（13.12 の qui est error proprius Arrianorum）は、「それは」で済ませず「変えたとするのは」のように中身を言い直す。
- 神性が体や肉になることを退ける文（13.3、13.12）は「〜に変わる」とし、受肉を言う「人となる」と分ける。
- 弟子や世間の評判として述べること（10.3 の iactitant）は、だれの言葉かが分かる形にし、著者の断定に見える「〜のことです」で切らない。
- 著者自身が forsitan や credo で立てて退ける問い（8.5、9.1、9.3、11.10、17.7〜17.9）は、「」に入れず「もしかすると、〜でしょうか」とし、Ergo et … は「それなら、〜も…ことになります」で受ける。
- 同格の属格（5.8 の sacerdotum, … veritatis heredum）は「A、すなわち B の C」とつながず、「この A は B です」と別の文にする。
- adeo ut、tam … ut、tantus … qui・quae＋接続法の程度は「〜ほど」で出し、別の出来事や物の説明のように切り離さない（4.2、5.5、20.4）。
- 聖句のすぐ後でその語を一つずつ取り上げて説くところ（10 章、21 章、22 章、24 章、25 章、28 章）は、聖句と地の文で同じ訳語を使う。口語訳の文言ではその語が出ないときは、聖句のほうを原文に寄せて言い換え、`// ` メモに口語訳の文言を書く。

## 聖書の引用

- 引用はラテン語訳の形で、著者は少しずつ言い換える。口語訳の文言に当たる語がないときは、その語句を入れず、理由をメモに書く。1.1 の箴言二二・一七 は、底本は「知恵ある者の言葉にあなたの耳を傾けよ」の部分だけ。
- 著者の引用の語が口語訳と違い、話の続きがその語に立つときは、口語訳を基に、その語だけを底本に寄せる。1.1 の申命記三二・七 は patres tuos（複数）を「父たち」とし（すぐ後の sancti patres につながる）、箴言三・一 は sermones、verba を「言葉」とする。1.3 の詩篇四六・一〇 は dominus を「主」とする。
- 底本は詩篇をラテン語訳の番号とヘブル語の番号で並べて示す（Ps. 45 (46), 11）。節の番号も口語訳と違うことがある（口語訳では詩篇四六・一〇）。出典は口語訳の番号で示し、`// ` メモに底本の番号を書く。
- 5.3 の liber signatus propheticus（黙示録五・一〜五）は、口語訳の「巻物」でなく「書」とする。次の liber sacerdotalis「祭司の書」（ニカイア公会議の信条）と対になるため。
- 口語訳にない書（21 章の Sirac. 8, 17）は、底本から訳して『』に入れ、出典は `（シラ書八・一四）` の形で書く。底本の番号はラテン語訳のもので、Swete の七十人訳では八章一四節（`cache/archive.org/oldtestamentingr02swetuoft/` の OCR の l. 57362、μὴ δικάζου μετὰ κριτοῦ。欄外に 14 (17)）。
- ガラテヤ一・八〜九 は、次の形に固定する（praeterquam quod、praeter id quod は「〜以外のこと」。口語訳の「福音に反すること」では、付け加えることも禁じる 9 章の論が通らない）。24 章と 33 章の adnuntiaverit の形は「告げ知らせる」に替える。24.11 は底本が「あなたがた」を欠き、終わりが anathemate（命令）なので、『もしある人が、受けたこと以外のことを告げ知らせるなら、その人をのろわれた者とせよ』とした。33 章は accepistis、anathema sit なので、固定の形に従う。
  - 『しかし、たといわたしたちであろうと、天からの御使であろうと、わたしたちが宣べ伝えたこと以外のことをあなたがたに宣べ伝えるなら、その人はのろわるべきである』
  - 『わたしたちが前に言っておいたように、今わたしは重ねて言う。もしある人が、あなたがたの受けたこと以外のことをあなたがたに宣べ伝えるなら、その人はのろわるべきである』
- 第一テモテ六・二〇〜二一 は、著者が 21 章、22 章、24 章で語を切り出して説くので、次の形に固定する（33 章も）。切り出した片も同じ語にし、初めに引いた文に出典を付け、すぐ後の片には付け直さない。口語訳との違いは、O の「ああ」（22.1 で説く）、「ゆだねられたもの」「俗悪な新しい言葉」「偽って知識と名づけられたもの」（21.4 で「名」を説く。『異端反駁』の「偽って名づけられた知識」と同じ語）、promittentes の「約束して」（21.5 で説く。口語訳は「熱中して」）。底本に O がない所では「ああ、」を落とす。
  - 『ああ、テモテよ。あなたにゆだねられたものを守りなさい。俗悪な新しい言葉と、偽って知識と名づけられたものの反対論とを避けなさい。ある人々はそれを約束して、信仰からそれてしまったのである』
- 箴言九・一五〜一八（21.7〜21.8）は、古いギリシア語訳の形で、次の「地から生まれた者」の問いが口語訳の文言では通らないので、底本から訳す。
- 申命記一三・一〜三 は、著者が語を切り出して説くので、次の形に固定する。11 章、17〜19 章の短い引用も、この訳語でそろえ、底本で省かれた語（「または夢みる者」「心をつくし、精神をつくして」など）は訳でも落とす。11.4 の tentat vos … si diligatis eum an non は『あなたがたの神、主は、あなたがたを試みられる。あなたがたが主を愛するか、どうかを』とした。quia で始まる 17.15 は「試みられるからである」とし、deus のない 18.5 は「神」を落として『あなたがたの主は、』とする。
  - 『もし、あなたのうちに預言者または夢みる者が起って』『しるしや奇跡を前もって告げ、その告げたことが実現して』『あなたに、「さあ、ほかの神々に、あなたがこれまで知らなかった神々に、われわれは従い、仕えよう」と言っても』『あなたはその預言者または夢みる者の言葉に聞き従ってはならない』
  - 『あなたがたの神、主は、あなたがたを試みられるからである。あなたがたが、心をつくし、精神をつくして、主を愛するか、どうかが明らかになるためである』
- 26 章などの、名を挙げずに退ける恵みの説は、編者の序がアウグスティヌスの側の人々を指すとみる。論点一覧で扱い、訳の本文には補わない。

## 名前の表

東方の人の名はギリシア語の形、西方の人の名はラテン語の形で書く。聖書にある名は口語訳の表記（Maria はマリヤ。virgo は「おとめ」）。

| 原語 | 訳 |
|---|---|
| Peregrinus（1.1） | ペレグリヌス（著者の筆名。「寄留の者」の意味でもあるので訳注を付ける） |
| Vincentius Lerinensis | レランスのウィンケンティウス（書名と紹介文） |
| Novatianus / Sabellius / Donatus・Donatistae | ノウァティアヌス／サベリオス（『神学講話』と同じ）／ドナトゥス・ドナトゥス派 |
| Arrius・Arriani / Eunomius / Macedonius | アレイオス・アレイオス派（既訳と同じ）／エウノミオス／マケドニオス |
| Photinus / Apollinaris / Nestorius | フォティノス／アポリナリオス／ネストリオス |
| Priscillianus / Jovinianus | プリスキリアヌス／ヨウィニアヌス |
| Pelagius・Pelagiani / Caelestius / Julianus（28 章） | ペラギウス・ペラギウス派／カエレスティウス／ユリアヌス |
| Ambrosius / Gratianus / Hilarius | アンブロシウス／グラティアヌス／ヒラリウス（『マルティヌス伝』と同じ） |
| Agrippinus / Stephanus（6 章） / Cyprianus | アグリッピヌス／ステファヌス／キプリアヌス |
| Origenes / Porphyrius / Philippus imperator / Alexander imperator | オリゲネス／ポルフュリオス／皇帝フィリップス／皇帝アレクサンデル |
| Tertullianus / Montanus | テルトゥリアヌス／モンタノス |
| Marcion / Apelles / Praxeas / Hermogenes / Gnostici | マルキオン／アペレス／プラクセアス／ヘルモゲネス／グノーシス派 |
| Valentinus / Simon magus / Paulus Samosatenus | ウァレンティノス／魔術師シモン／サモサタのパウロス |
| Manichaei | マニ教徒（『アントニオス伝』『神学講話』と同じ） |
| Cyrillus / Athanasius / Theophilus / Petrus（30 章） | キュリロス／アタナシオス／テオフィロス／ペトロス（使徒ペテロと分ける） |
| Gregorius de Nazianzo / Basilius / Gregorius Nyssenus | ナジアンゾスのグレゴリオス／バシレイオス／ニュッサのグレゴリオス |
| Felix / Julius / Capreolus | フェリクス／ユリウス／カプレオルス |
| Xystus / Caelestinus | クシストゥス／ケレスティヌス |
| Bassus et Antiochus（29 章） | バッススとアンティオコス（431 年の執政官） |
| Bellona / Furia | 戦の女神ベッローナ／復讐の女神フリア（4.4。「…の女神」は訳で補う） |
| Cham / Noe / Moyses / Beseleel / Timotheus | ハム／ノア／モーセ／ベザレル／テモテ（口語訳） |
| Sirmium / Pannoniae / Mediolanum / Carthago / Ephesus / Ariminum | シルミウム／パンノニア（『マルティヌス伝』と同じ）／ミラノ（同）／カルタゴ／エペソ（口語訳）／リミニ（底本は Ariminensis。メモに書く） |
