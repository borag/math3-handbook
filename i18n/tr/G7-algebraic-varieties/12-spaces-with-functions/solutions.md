---
title: "Çözümler"
source: content/G7-algebraic-varieties/12-spaces-with-functions/solutions.md
source_hash: "f55f6ec4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vspc-opening
1. Evet. $\operatorname{char} k \ne 2$ olduğundan ikinci sayfada $s' = s/2$ koordinatını kullanabiliriz. O zaman $s' = 1/t$'dir ve bu, $\mathbb{P}^1$'in yapıştırmasıdır.
2. Bütün $t \ne 0$ için $f(t) = g(t)$ olan çiftler. O zaman $f$ ve $g$ aynı polinomdur.
3. $1/(1 + t)$ fonksiyonunun $t = 0$'daki değeri $1$'dir. İkinci sayfada $s/(s + 1)$'dir ve $s = 0$'daki değeri $0$'dır.
:::

::: answer chk:vspc-spaces
1. Evet, test edilecek bir şey yoktur. Böyle iki uzay arasındaki her dönüşüm bir morfizmadır.
2. Bu, $n = 1$ olmak üzere $Y = \mathbb{A}^1$ için @prop:vspc-to-affine önermesinin 1. maddesidir.
3. Bütün $Z \to k$ fonksiyonları. $Z$'nin her noktası $Z$ içinde açıktır ve tek bir nokta üzerinde her fonksiyon bir sabitin kısıtlamasıdır.
:::

::: answer chk:vspc-affine
1. İki nokta, örneğin $V(x^2 - x) \subseteq \mathbb{A}^1$. Maksimal idealler $k \times 0$ ve $0 \times k$'dir.
2. $xy = 1$ hiperbolü. $(x, y) \mapsto x$ dönüşümü $D(x) = \mathbb{A}^1 \setminus \{ 0 \}$'a bir izomorfizmadır.
3. $x$'in sınıfı $0$ değildir, ama karesi $0$'dır. $f^2 = 0$ olan bir fonksiyon yalnızca $0$ değerini alır, dolayısıyla $f = 0$'dır.
:::

::: answer chk:vspc-gluing
1. $u'' \ne 0$ için $\varphi_{20}(u'', v'') = (v''/u'', 1/u'')$. O zaman $\varphi_{20}(1/v, u/v) = (u, v)$'dir.
2. $\Gamma_{12}$ kümesi boştur, dolayısıyla kapalıdır ve sonuç ayrılmıştır. $\mathbb{A}^2$ içindeki iki $y(y - 1) = 0$ doğrusuna izomorftur, dolayısıyla afindir.
3. Parçalarla ilgili adımda. $\varphi_{ij}(V \cap U_{ij})$ kümesi $U_{ji}$ içinde açıktır ve bizim onun $X_j$ içinde açık olmasına gereksinimimiz vardır. Bu olmadan $\psi_i(X_i)$, $X$ içinde açık olmak zorunda değildir.
:::

::: answer chk:vspc-complete
1. $X \subseteq \mathbb{A}^n$ olsun. $n$ koordinat regüler fonksiyonlardır, dolayısıyla @prop:vspc-complete gereğince sabittirler.
2. Çarpım @prop:vspc-separated gereğince bir varyetedir. $X \times Y \times T \to T$ izdüşümü, $X \times (Y \times T) \to Y \times T$ ile $Y \times T \to T$'nin bileşkesidir. İkisi de kapalı kümeleri kapalı kümelere gönderir.
3. @prop:vspc-curves gereğince $C$'nin projektif olduğunu varsayabiliriz. O zaman $C \setminus \{ p \}$, @cor:cdiv-affine gereğince afindir. Sonsuz çoklukta noktası vardır, dolayısıyla koordinatlarından biri sabit değildir.
:::

::: answer chk:vspc-normal
1. $xy = 0$ eğrisi indirgenebilirdir, dolayısıyla bir normal varyete değildir. $y = x^2$ eğrisi $\mathbb{A}^1$'e izomorftur, dolayısıyla normaldir.
2. $t = y/x^2$ olsun. O zaman eğri üzerinde $t^2 = x$ ve $y = t^5$'tir, dolayısıyla $t$ tamdır ve halka, cismi $k(t)$ olan $k[t^2, t^5]$'tir. Normalleştirme, $\nu(t) = (t^2, t^5)$ ile $\mathbb{A}^1$'dir.
3. $\tilde{C}$ eğrisi normaldir, dolayısıyla @prop:vspc-codimension-two gereğince pürüzsüzdür. Bu nedenle fonksiyon cismi $k(C)$ olan pürüzsüz bir projektif eğriye izomorftur.
:::

::: answer chk:vspc-quotients
1. Değişmezler $k[t^2]$'dir, dolayısıyla bölüm, $t \mapsto t^2$ dönüşümüyle $\mathbb{A}^1$'dir.
2. $x^3$, $x^2y$, $xy^2$, $y^3$ tek terimlileri.
3. $d$ dereceli bir tek terimli, $c$'nin üssü $\pm d$ olan bir kuvvetiyle çarpılır. $k$ sonsuz olduğundan yalnızca sabitler değişmezdir. Bunlar hiçbir iki yörüngeyi ayırmaz.
:::

::: answer chk:vspc-line-bundles
1. $s_1(s) = s^3 s_0(1/s) = s - s^2$. Sıfırlar $t = 0$, $t = 1$ ve $s = 0$ noktalarıdır.
2. $(x_j/x_i)^d$ ve $(x_j/x_i)^e$ geçiş fonksiyonlarının çarpımı $(x_j/x_i)^{d + e}$'dir.
3. $(s_i)$ bu kesit olsun. O zaman sıfırı olmayan $s_i$ regüler fonksiyonlarıyla $g_{ij} = s_i \cdot 1 \cdot s_j^{-1}$'dir. Demek ki demet, @prop:vspc-transition önermesinin 2. maddesi gereğince aşikârdır.
:::

## Alıştırmalar

::: solution exr:vspc-two-origins
$X$ üzerindeki bir regüler fonksiyon, bütün $t \ne 0$ için $f(t) = g(t)$ olan bir $f(t)$ ve $g(s)$ polinom çiftidir, dolayısıyla $f = g$'dir. Bu nedenle $\mathcal{O}_X(X) = k[t]$'dir. Halkası bu olan varyete $\mathbb{A}^1$'dir ve $\varepsilon : X \to \mathbb{A}^1$, $t$ fonksiyonuyla verilir. İki orijini de $0$'a gönderir. Demek ki $\varepsilon$ birebir değildir ve @prop:vspc-affine-test gereğince $X$ afin değildir.
:::

::: solution exr:vspc-o-two
$g_{01} = t^2$ ve $g_{10} = s^2$'dir. $x_0^2$, $x_0x_1$, $x_1^2$ formları, $(s_0, s_1)$ çiftlerinin $(1, s^2)$, $(t, s)$, $(t^2, 1)$ tabanını verir. $s_0 = a + bt + ct^2$ ve $s_1 = as^2 + bs + c$ olsun. Kesit ancak ve ancak $a = 0$ ise $t = 0$'da, ancak ve ancak $c = 0$ ise $t = \infty$'da $0$'dır. Demek ki $b \ne 0$ olmak üzere $b \, (t, s)$'dir ve bu kesitin başka sıfırı yoktur.
:::

::: solution exr:vspc-swap
$e_1 = x + y$ ve $e_2 = xy$ olsun. Bir polinom ancak ve ancak $x^ay^b$ ve $x^by^a$'nın katsayıları her zaman eşit ise değişmezdir. Demek ki değişmezler, $(xy)^b$'lerin ve $m \ge 1$ olan $(xy)^b(x^m + y^m)$'lerin doğrusal bileşimleridir. $p_m = x^m + y^m$ koyalım. O zaman $p_1 = e_1$, $p_2 = e_1^2 - 2e_2$ ve $m \ge 3$ için $p_m = e_1p_{m - 1} - e_2p_{m - 2}$'dir. Demek ki bütün değişmezler $k[e_1, e_2]$ içindedir.

$x$ ve $y$ elemanları $T^2 - e_1T + e_2$'nin sıfırlarıdır. Demek ki $k(x, y)$, $k(e_1, e_2)$ üzerinde cebirseldir ve $e_1, e_2$ cebirsel bağımsızdır. Değişmezlerin halkası iki değişkenli bir polinom halkasıdır ve bölüm, $(x, y) \mapsto (x + y, xy)$ dönüşümüyle $\mathbb{A}^2$'dir.
:::

::: solution exr:vspc-not-prevariety
Bütün kümeler açık ve bütün fonksiyonlar regülerdir, dolayısıyla üç koşul sağlanır. $p_1, p_2, \dots$, $X$'in farklı noktaları ise $X \setminus \{ p_1, \dots, p_m \}$ kümeleri kapalıdır ve kesin azalan sonsuz bir zincir oluşturur. @lem:vspc-prevariety lemmasının 3. maddesi gereğince $X$ bir ön varyete değildir.

İkinci örnek için $X$, verilen açık kümelerle sonsuz olsun ve sabit fonksiyonlara regüler diyelim. Birinci koşul açıktır. İkincisi için: boş olmayan herhangi iki açık küme kesişir, dolayısıyla her $U_i$ üzerinde sabit olan bir fonksiyon birleşim üzerinde sabittir. Üçüncüsü için: $D(f)$ boştur ya da kümenin tamamıdır. $X$'in bir ön varyete olduğunu varsayalım ve $U$ boş olmayan bir afin açık alt küme olsun. Halkası $k$'dir, dolayısıyla @thm:vspc-affine gereğince $U$ yalnız bir noktadır. O zaman $X$ noktaların sonlu bir birleşimidir; bu bir çelişkidir.
:::

::: solution exr:vspc-affine-intersection
@prop:vspc-products gereğince $U \times V$, $X \times X$'in bir afin açık alt kümesidir ve halkası, $f \in k[U]$ ve $g \in k[V]$ olmak üzere $f(p)g(q)$ çarpımları tarafından üretilir. $\delta : U \cap V \to U \times V$, $p \mapsto (p, p)$ dönüşümü bir morfizmadır. Görüntüsü $Z = \Delta_X \cap (U \times V)$ kapalıdır, çünkü $X$ ayrılmıştır. Birinci izdüşüm bir $Z \to U \cap V$ morfizmasıdır ve $\delta$'nın tersidir. Demek ki $U \cap V$ bir afin varyetenin kapalı bir alt kümesine izomorftur ve afindir.

$U \times V$ afin varyetesinin $Z$ kapalı alt kümesi üzerindeki bir regüler fonksiyon, $k[U \times V]$'nin bir elemanının kısıtlamasıdır. Bu eleman, $f(p)g(q)$ çarpımlarının sonlu bir toplamıdır. $U \cap V$ üzerinde $f|_{U \cap V} \cdot g|_{U \cap V}$ çarpımlarının toplamı olur.
:::

::: solution exr:vspc-plane-two-origins
İki $X_1$ ve $X_2$ sayfası afin açık kümelerdir. Kesişimleri $\mathbb{A}^2 \setminus \{ (0, 0) \}$'a izomorftur ve bu, @prop:mrat-punctured gereğince afin değildir. Demek ki sonuç bir varyete değildir ve sağlanmayan koşul ayrılmışlıktır. Bunu doğrudan da görürüz: $\Gamma_{12}$, $p \ne (0, 0)$ olan $(p, p)$ ikililerinin kümesidir ve kapanışı iki orijinin ikilisini içerir.
:::

::: solution exr:vspc-same-morphisms
*1 ve 2.* İki koşul da $\varphi$'nin sürekli olduğunu ve bir $V$ açık kümesi üzerindeki her $f$ regüler fonksiyonu için $f \circ \varphi$'nin $\varphi^{-1}(V)$ üzerinde regüler olduğunu söyler. Demek ki aynıdırlar.

*2'den 3 çıkar.* $p \in X$ olsun. @prop:mrat-affine-basis gereğince $\varphi(p)$'nin bir $V$ afin açık komşuluğu vardır. $\iota : V \to \mathbb{A}^m$ kapalı bir alt küme üzerine bir izomorfizma ve $U = \varphi^{-1}(V)$ olsun. $\iota$'nın koordinatları $V$ üzerinde regüler fonksiyonlardır. Demek ki $\varphi$ ile bileşkeleri $U$ üzerinde regülerdir.

*3'ten 2 çıkar.* @prop:vspc-to-affine önermesinin 1. maddesi gereğince $\varphi : U \to V$ dönüşümü bir morfizmadır, dolayısıyla $Y$'ye bir morfizmadır. Bütün $p$ noktaları için $U$ kümeleri $X$'in bir açık örtüsüdür. Demek ki $\varphi$ bir morfizmadır.
:::

::: solution exr:vspc-ufd
1. @prop:intx-ufd-normal gereğince $k[X]$ halkası tam kapalıdır. @prop:intx-normal-local gereğince maksimal ideallerdeki yerelleştirmeleri tam kapalıdır ve bunlar $X$'in yerel halkalarıdır.
2. Halka $A = k[s^2, st, t^2]$'dir ve varyete @ex:vspc-cone-normal gereğince normaldir. $A$'nın her elemanının yalnızca derecesi çift sayı olan terimleri vardır. $f, g \in A$ olmak üzere $st = fg$ olsun. $f$ ve $g$'nin dereceleri, toplamı $2$ olan çift sayılardır, dolayısıyla biri sabittir. Demek ki $st$, $A$ içinde indirgenemezdir ve aynı biçimde $s^2$ ve $t^2$ indirgenemezdir. $(st)^2 = s^2 \cdot t^2$ denklemi iki çarpanlara ayrılış verir ve $st$, $s^2$'nin ya da $t^2$'nin sabit bir katı değildir. Demek ki $A$ bir tek türlü çarpanlama bölgesi değildir.
:::

::: solution exr:vspc-quartic
$x^3(x + 1)$ polinomu $k[x]$ içinde bir kare değildir, dolayısıyla $y^2 - x^3(x + 1)$ indirgenemezdir. $A$ eğrinin halkası ve $w = y/x$ olsun. O zaman $w^2 = x^2 + x$'tir, dolayısıyla $w$, $A$ üzerinde tamdır. $z = w - x$ koyalım. O zaman $z^2 + 2zx = x$'tir, dolayısıyla
$$ x = \frac{z^2}{1 - 2z} , \qquad w = z + x , \qquad y = xw . $$
Demek ki cisim $k(z)$'dir. $k[x, w] = k[x, z]$'nin, $f \in k[z]$ olmak üzere $f/(1 - 2z)^m$ kesirlerinin $R$ halkası olduğunu gösterelim. $k[x, z] \subseteq R$ kapsaması açıktır. $\operatorname{char} k = 2$ ise $R = k[z]$'dir. $\operatorname{char} k \ne 2$ ise $e = 1 - 2z$ koyalım. O zaman $4z^2 = 1 - 2e + e^2$ ve $4x = 1/e - 2 + e$'dir, dolayısıyla $1/e \in k[x, z]$'dir.

$R$ halkası $k[z]$'nin bir yerelleştirmesidir, dolayısıyla tam kapalıdır. $A$ üzerinde, tam eleman olan $w$ tarafından üretilir. Demek ki $R = \overline{A}$'dır. Normalleştirme, koordinatı $z$ olan ve $\operatorname{char} k \ne 2$ ise $z = 1/2$ noktası çıkarılmış doğrudur ve $\nu$ bu formüllerle verilir.

Karakteristik $2$'de $\nu(z) = (z^2, z^3 + z^4)$ ile $\mathbb{A}^1$'dir. Öteki bütün karakteristiklerde $\mathbb{A}^1$'e izomorf değildir, çünkü $1 - 2z$ sabit olmayan bir tersinir elemandır. $x = y = 0$ noktasının biricik ters görüntüsü $z = 0$'dır.
:::

::: solution exr:vspc-products
*Bir not.* $P$, $X' \times Y'$ kümesi üzerinde önermenin özelliğini taşıyan bir ön varyete olsun ve $U \subseteq X'$ ve $V \subseteq Y'$ açık olsun. $U \times V$ kümesi $P$ içinde açıktır, çünkü $U$ ve $V$'nin izdüşümler altındaki ters görüntülerinin kesişimidir. Bir $T \to U \times V$ dönüşümü ancak ve ancak $P$'ye bir morfizma ise bir morfizmadır. Demek ki $P$'nin açık bir alt kümesi olarak $U \times V$, $U$ ve $V$ için bu özelliği taşır.

*Kuruluş.* $X = \bigcup_i X_i$ ve $Y = \bigcup_j Y_j$ sonlu afin açık örtüler ve $P_{ij} = X_i \times Y_j$ afin çarpımlar olsun. $(X_i \cap X_l) \times (Y_j \cap Y_m)$ kümesi $P_{ij}$ içinde ve $P_{lm}$ içinde açıktır. Nota göre üzerindeki iki yapı da bu özelliği taşır, dolayısıyla biriciklik gereğince eşittirler. Demek ki $P_{ij}$'leri bu kümelerin birim dönüşümleriyle yapıştırabiliriz. @eq:vspc-inverse ve @eq:vspc-triple koşulları açıktır. @thm:vspc-gluing gereğince $X \times Y$ kümesi üzerinde, her $P_{ij}$'nin kendi yapısıyla açık bir alt küme olduğu bir ön varyete elde ederiz.

*Özellik.* İzdüşümler her $P_{ij}$ üzerinde morfizmalardır, dolayısıyla morfizmalardır. $\alpha : T \to X$ ve $\beta : T \to Y$ morfizmalar olsun. $\alpha^{-1}(X_i) \cap \beta^{-1}(Y_j)$ kümeleri $T$'nin bir açık örtüsüdür. Bunların her biri üzerinde $(\alpha, \beta)$, $P_{ij}$'ye bir morfizmadır. Demek ki $(\alpha, \beta)$ bir morfizmadır.

*Afin açık kümeler.* $U \subseteq X$ ve $V \subseteq Y$ afin ve açık olsun. Nota göre $X \times Y$'nin $U \times V$ açık alt kümesi, $U$ ve $V$ için bu özelliği taşır. Biriciklik gereğince, halkası $k[U] \otimes_k k[V]$ olan afin çarpımdır.

*İndirgenemez çarpanlar.* $X$ ve $Y$ indirgenemez olsun ve bütün $X_i$ ve $Y_j$'leri boş olmayan kümeler olarak alalım. Bunlar indirgenemezdir, dolayısıyla $P_{ij}$, @thm:avar-product gereğince indirgenemezdir. İki $P_{ij}$ ve $P_{lm}$ kümesi kesişir, çünkü $X_i \cap X_l$ ve $Y_j \cap Y_m$ boş değildir. $W$ ve $W'$, $X \times Y$'nin boş olmayan açık alt kümeleri olsun. O zaman $W$ bir $P = P_{ij}$ ile, $W'$ de bir $P' = P_{lm}$ ile kesişir. İndirgenemez $P$ kümesinde $W \cap P$ ve $P \cap P'$ açık kümeleri kesişir, dolayısıyla $W$, $P'$ ile kesişir. İndirgenemez $P'$ kümesinde $W \cap P'$ ve $W' \cap P'$ açık kümeleri kesişir. Demek ki $W \cap W' \ne \emptyset$'dir.
:::

::: solution exr:vspc-cyclic-three
*Halka.* $\omega^2 = \omega^{-1}$ olduğundan bir $x^ay^b$ tek terimlisi ancak ve ancak $a \equiv b \pmod 3$ ise değişmezdir. O zaman $xy$'nin bir kuvveti ile $x^3$'ün ya da $y^3$'ün bir kuvvetinin çarpımıdır. Demek ki değişmezler $k[x^3, y^3, xy]$'dir.

$\alpha : k[u, v, w] \to k[x, y]$, $u \mapsto x^3$, $v \mapsto y^3$, $w \mapsto xy$ olan homomorfizma olsun. $uv - w^3$ polinomu çekirdektedir. $uv - w^3$ modülünde her polinom, $a \ge 0$ olan $u^aw^c$ ve $b \ge 1$ olan $v^bw^c$ tek terimlilerinin bir doğrusal bileşimidir. Bunların $x^{3a + c}y^c$ ve $x^cy^{3b + c}$ görüntüleri farklı tek terimlilerdir, dolayısıyla doğrusal bağımsızdır. Demek ki çekirdek $uv - w^3$ tarafından üretilir ve bölüm $uv = w^3$ yüzeyidir.

*Tekil noktalar.* Çekirdek yüzeyin idealidir, dolayısıyla $uv - w^3$'ün türevlerini kullanırız. Bunlar $v$, $u$ ve $-3w^2$'dir. $\operatorname{char} k \ne 3$ olduğundan üçü birden yalnızca, yüzeyin üzerinde olan orijinde $0$'dır. Demek ki orijin biricik tekil noktadır.

*Normal.* Düzlem normaldir ve @thm:vspc-quotient teoreminden sonra, normal bir afin varyetenin bölümünün normal olduğunu gösterdik.
:::

::: solution exr:vspc-picard-pn
Dönüşüm bir homomorfizmadır, çünkü $\mathcal{O}(d)$ ve $\mathcal{O}(e)$'nin geçiş fonksiyonlarının çarpımı $\mathcal{O}(d + e)$'yi verir.

*Birebir.* $\mathcal{O}(d)$ aşikâr olsun. O zaman $\mathcal{O}(-d)$ de aşikârdır. $1$ sabiti aşikâr demetin bir kesitidir, dolayısıyla iki demetin de $0$ olmayan bir kesiti vardır. @prop:vspc-sections gereğince $d \ge 0$ ve $-d \ge 0$'dır, dolayısıyla $d = 0$'dır.

*Bir form boyunca mertebeler.* $P$ indirgenemez bir form olsun. Sıfırdan farklı bir $g \in k(\mathbb{P}^n)$, ortak çarpanı olmayan aynı dereceli iki formun bir $a/b$ oranıdır. $v_P(g)$, $P$'nin $a$'daki üssünden $P$'nin $b$'deki üssünün çıkarılmasıyla elde edilen sayı olsun. O zaman $v_P(gg') = v_P(g) + v_P(g')$'dür. $g$, $V(P)$ ile kesişen bir açık küme üzerinde regüler ve sıfırsız ise $v_P(g) = 0$'dır, çünkü ne $a$ ne de $b$ bu kümenin bir noktasında sıfır olur. Tersine, $V(P)$'nin $U$ açık kümesiyle kesiştiği bütün $P$'ler için $v_P(g) = 0$ ise $a$ ve $b$'nin $U$ üzerinde sıfırı yoktur. Demek ki $g$, $U$ üzerinde regüler ve sıfırsızdır.

*Örten.* $\mathcal{L}$'nin $U_1, \dots, U_r$ örtüsü için geçiş fonksiyonları $g_{ij}$ olsun. Bunlar $k(\mathbb{P}^n)$'nin sıfırdan farklı elemanlarıdır. $P$ indirgenemez bir form olsun ve $U_i$ ile $U_j$, $V(P)$ ile kesişsin. $V(P)$ indirgenemez olduğundan $U_i \cap U_j$ de $V(P)$ ile kesişir. Demek ki $v_P(g_{ij}) = 0$'dır ve $g_{i1} = g_{ij}g_{j1}$'den $v_P(g_{i1}) = v_P(g_{j1})$ elde ederiz. $n_P$, $U_i$'nin $V(P)$ ile kesiştiği bütün $i$'ler için bu ortak sayı olsun. Yalnızca sonlu sayıda $n_P$, $0$ değildir. Şunları koyalım:
$$ F = \prod_P P^{n_P} , \qquad d = \sum_P n_P \deg P . $$
Şimdi $a = 0, \dots, n$ olmak üzere $U_i \cap \{ x_a \ne 0 \}$ kümeleriyle örtüyü ve $h_{ia} = g_{i1} \, x_a^d/F$ fonksiyonlarını kullanalım. Bunların derecesi $0$'dır. $V(P)$, $U_i \cap \{ x_a \ne 0 \}$ ile kesişiyorsa $P$, $x_a$'nın bir katı değildir ve $v_P(h_{ia}) = v_P(g_{i1}) - n_P = 0$'dır. Demek ki $h_{ia}$ bu küme üzerinde regüler ve sıfırsızdır. Ortak kısımlarda
$$ g_{ij} = \frac{g_{i1}}{g_{j1}} = h_{ia} \Bigl( \frac{x_b}{x_a} \Bigr)^d h_{jb}^{-1} . $$
Ortadaki çarpanlar $\mathcal{O}(d)$'nin geçiş fonksiyonlarıdır. Demek ki @prop:vspc-transition gereğince $\mathcal{L} \cong \mathcal{O}(d)$'dir.
:::

::: solution exr:vspc-line-quotient
$\pi : \mathbb{P}^1 \to Y = \mathbb{P}^1/G$, @exr:vspc-orbit-space alıştırmasındaki bölüm olsun. $Y$ varyetesi $\mathbb{P}^1$'in görüntüsüdür. Demek ki indirgenemezdir ve @prop:vspc-complete gereğince tamdır. $W \subseteq \mathbb{P}^1$ açık kümeleriyle $W/G$ afin bölümleriyle örtülür. $k[W]$ halkası $k[W]^G$ üzerinde sonludur, dolayısıyla $\dim Y = 1$'dir. $W$ normal olduğundan $W/G$ normaldir ve @prop:vspc-codimension-two gereğince $Y$ pürüzsüzdür. @prop:vspc-curves gereğince $Y$ pürüzsüz bir projektif eğriye izomorftur.

$\pi$ morfizması baskındır ve $Y$ bir nokta değildir. @cor:mrat-luroth gereğince $Y$, $\mathbb{P}^1$'e birasyoneldir, dolayısıyla $k(Y) \cong k(\mathbb{P}^1)$'dir. @cor:cdiv-fields sonucunun 3. maddesi gereğince $Y \cong \mathbb{P}^1$'dir.

$t \mapsto \omega t$ için grup, $\mathbb{P}^1$'in iki sayfasını da kendisine gönderir. Üzerlerindeki değişmezler, $s = 1/t$ olmak üzere, $k[t^n]$ ve $k[s^n]$'dir. Demek ki $Y$, koordinatları $T = t^n$ ve $S = s^n$ olan iki doğrudan $S = 1/T$ ile yapıştırılır. Bölüm dönüşümü $[x_0 : x_1] \mapsto [x_0^n : x_1^n]$'dir.
:::

::: solution exr:vspc-bijective
$V \subseteq Y$, $U = \varphi^{-1}(V)$ afin ve $B = k[U]$, $A = k[V]$ üzerinde sonlu olan, boş olmayan bir afin açık küme olsun. $U \to V$'nin bir izomorfizma olduğunu göstermek yeter, çünkü böyle $V$ kümeleri $Y$'yi örter. $A \to B$ dönüşümü birebirdir, çünkü $\varphi$ örtendir. $K \subseteq L$ kesirler cisimleri olsun. Genişleme sonludur ve $\operatorname{char} k = 0$ olduğundan ayrılabilirdir.

İlkel eleman teoremi (A5, @thm:sepn-primitive-element) gereğince $L = K(b)$'dir ve $A$'nın bir elemanıyla çarptıktan sonra $b \in B$ alabiliriz. $b$'nin $K$ üzerindeki $f$ minimal polinomunun katsayıları $A$ içindedir, çünkü $A$ tam kapalıdır (@lem:intx-minpoly). $m$ onun derecesi ve $c \in A$, $0$ olmayan diskriminantı olsun. $B$'nin $A$ üzerindeki sonlu sayıdaki üreteci, $b$'nin, katsayıları $K$ içinde olan polinomlarıdır. Demek ki $B_h = A_h[b] \cong A_h[T]/(f)$ olan bir $h \in A$, $h \ne 0$ vardır.

$c(q)h(q) \ne 0$ olan bir $q \in V$ seçelim. $U$'nun $q$ üzerindeki noktaları, $q$'daki $A_h \to k$ değer alma dönüşümünü genişleten $B_h \to k$ homomorfizmalarıdır. Bunlar, katsayıları $q$'daki değerler olan $f_q \in k[T]$ polinomunun sıfırlarına karşılık gelir. $f_q$'nun diskriminantı $c(q) \ne 0$'dır, dolayısıyla $m$ nokta vardır. $\varphi$ birebir ve örten olduğundan $m = 1$ ve $L = K$'dir. Demek ki $B$, $A$ üzerinde tamdır ve $K$ içindedir. $A$ tam kapalı olduğundan $B = A$'dır ve $U \to V$ bir izomorfizmadır.

*Örnekler.* $\mathbb{A}^1 \to V(y^2 - x^3)$, $t \mapsto (t^2, t^3)$ normalleştirmesi, kaynağı normal olan sonlu, birebir ve örten bir dönüşümdür, ama bir izomorfizma değildir. Karakteristik $p$'de $\mathbb{A}^1 \to \mathbb{A}^1$, $t \mapsto t^p$ dönüşümü normal varyeteler arasında sonlu, birebir ve örtendir. Bir izomorfizma değildir, çünkü $k[t^p] \ne k[t]$'dir.
:::

::: solution exr:vspc-hironaka
1. $u_1 = 1$ sayfasında $b = u_2$ koyalım. Denklem $a_2 = a_1b$'dir, dolayısıyla sayfa, koordinatları $(a_1, b, a_3)$ olan uzay üzerinde bir grafiktir. $u_2 = 1$ sayfasında $c = u_1$ koyalım. O zaman $a_1 = a_2c$'dir ve koordinatlar $(a_2, c, a_3)$'tür. Sayfalar $c = 1/b$, $a_2 = a_1b$ ile yapıştırılır. Doğrunun dışında $[u_1 : u_2] = [a_1 : a_2]$'dir, dolayısıyla $\beta$'nın orada $a \mapsto (a, [a_1 : a_2])$ tersi vardır. Doğrunun bir noktası üzerinde her $[u_1 : u_2]$'ye izin verilir.

2. *$V_3$ üzerindeki patlatma.* $z = 1$ ve $x, y, w$ koordinatlarını alalım. Birinci patlatmanın sayfaları şunlardır:
   - koordinatları $(x, y, w_1)$ olan ve $w = xw_1$ olan I sayfası,
   - koordinatları $(w, y, x_1)$ olan ve $x_1 = 1/w_1$ olmak üzere $x = wx_1$ olan II sayfası.

   $c_2$'nin noktalarında $y = w = 0$'dır. $x \ne 0$ için ters görüntü I sayfasındadır ve $y = w_1 = 0$ ile verilir. Kapanış, I sayfasının $y = w_1 = 0$ doğrusudur ve II sayfasıyla kesişmez. İkinci patlatma I sayfasının yerine şu sayfaları koyar:
   - koordinatları $(x, y, w_2)$ olan ve $w_1 = yw_2$ olan $\mathrm{I}'$ sayfası,
   - koordinatları $(x, w_1, y_1)$ olan ve $y_1 = 1/w_2$ olmak üzere $y = w_1y_1$ olan $\mathrm{I}''$ sayfası.

   $X_3$, II, $\mathrm{I}'$ ve $\mathrm{I}''$ sayfalarıyla sonuç, $X_1$ ve $X_2$ de $V_1$ ve $V_2$ üzerindeki sonuçlar olsun. $X_4$, hiçbir doğruyla kesişmeyen $V_4 = \{ w \ne 0 \}$ sayfası olsun.

   *Yapıştırma.* $X_3$ ile $X_1$'i, $x \ne 0$ ve $z \ne 0$ olan $V_3 \cap V_1$ üzerinde karşılaştıralım. Üç doğrudan yalnızca $c_2$'nin orada noktaları vardır. Bu küme üzerinde $X_3$, $yv_2 = w_1v_1$ olan $(p, [v_1 : v_2])$ ikililerinin kümesidir. Burada $x \ne 0$ olmak üzere $w = xw_1$'dir, dolayısıyla $[v_1' : v_2'] = [v_1 : xv_2]$ ile bu, $yv_2' = wv_1'$ denklemidir. $X_1$ için, böyle bir değişiklik farkıyla, aynı denklemi buluruz. Demek ki $V_3 \cap V_1$ üzerinde bir izomorfizma vardır ve $c_2$'nin dışında birim dönüşümdür. Biricik olanıdır, çünkü iki taraf da varyetedir ve $c_2$'nin dışındaki kısım yoğundur. Öteki ortak kısımlar aynıdır ve $V_i \cap V_4$ üzerinde hiçbir şey değiştirilmedi. @eq:vspc-triple koşulu sağlanır, çünkü izomorfizmalar biriciktir. @thm:vspc-gluing gereğince bir $\psi : X \to \mathbb{P}^3$ morfizmasıyla bir $X$ ön varyetesi elde ederiz. Bütün sayfaları, $\mathbb{A}^3$'ün birbiriyle kesişen kopyalarıdır, dolayısıyla $X$ indirgenemezdir, pürüzsüzdür ve boyutu $3$'tür.

   *Ayrılmış.* $B$, $\mathbb{A}^3 \times \mathbb{P}^1$'in kapalı bir alt kümesidir, dolayısıyla bir varyetedir. @thm:vspc-normalization teoreminin akıl yürütmesini kullanırız: bir varyeteye morfizması olan bir ön varyete, bir açık örtü üzerindeki kısımları ayrılmış ise ayrılmıştır. Demek ki $X_1$, $X_2$, $X_3$ varyetelerdir ve o zaman $X$ de öyledir.

   *Tam.* Varyetelerin bir $M \to N$ morfizmasına, her $T$ varyetesi için $M \times T \to N \times T$ kapalı kümeleri kapalı kümelere gönderiyorsa *iyi* diyelim. $\mathbb{P}^1$ tam olduğundan $\mathbb{A}^3 \times \mathbb{P}^1 \to \mathbb{A}^3$ izdüşümü iyidir ve $B$ kapalı olduğundan $\beta$ da öyledir. İyi morfizmaların bileşkeleri iyidir ve özellik $N$'nin bir açık örtüsü üzerinde test edilebilir. Demek ki $\psi$ iyidir. $\mathbb{P}^3$ tam olduğundan $X$ tamdır.

3. Liflerin $X_3$ üzerindeki kısımlarını betimleyelim. $q_3$ noktası $x = y = w = 0$'dır. II sayfasında lifi, koordinatı $x_1$ olan $w = y = 0$'dır. $\mathrm{I}'$ sayfasında, koordinatı $w_2$ olan $x = y = 0$'dır. $\mathrm{I}''$ sayfasında $x = 0$ ve $w_1y_1 = 0$'dır, yani kesişen iki doğrudur. Demek ki lif iki eğriden oluşur.
   - $l_1^0$, $x_1 = 1/w_1$ olmak üzere, $\mathrm{I}''$ sayfasında $x = y_1 = 0$ ve II sayfasında $w = y = 0$'dır.
   - $m$, $w_2 = 1/y_1$ olmak üzere, $\mathrm{I}''$ sayfasında $x = w_1 = 0$ ve $\mathrm{I}'$ sayfasında $x = y = 0$'dır.

   Her biri $\mathbb{P}^1$'in bir kopyasıdır. $e \ne 0$ olmak üzere $c_2$'nin $x = e$ noktasının üzerindeki lif, $\mathrm{I}''$ sayfasında $x = e$, $w_1 = 0$ ve $\mathrm{I}'$ sayfasında $x = e$, $y = 0$'dır. Bu bir $l_2$ eğrisidir ve $e = 0$ için aynı denklemler $m$'yi verir. $e \ne 0$ olmak üzere $c_1$'in $y = e$ noktasının üzerindeki lif, $\mathrm{I}''$ sayfasında $x = 0$, $w_1y_1 = e$'dir. Bu bir $l_1$ eğrisidir ve $e = 0$ için denklemler $l_1^0 \cup m$'yi verir.

4. *$\mathbb{A}^2$ üzerindeki doğru demetleri aşikârdır.* $g_{ij}$, $\mathbb{A}^2$'nin bir $U_1, \dots, U_r$ örtüsü için geçiş fonksiyonları olsun. @exr:vspc-picard-pn alıştırmasının çözümündeki gibi, formların yerinde indirgenemez $P$ polinomlarıyla, $h_i = g_{i1}/F$, $U_i$ üzerinde regüler ve sıfırsız olacak biçimde $F = \prod P^{n_P}$ elde ederiz. O zaman $g_{ij} = h_ih_j^{-1}$'dir.

   *$l_2$ eğrileri ve $m$.* $S_2 \subseteq X_3$, $\mathrm{I}''$ sayfasında $w_1 = 0$ ve $\mathrm{I}'$ sayfasında $y = 0$ olan kapalı yüzey olsun. Koordinatları $(x, y_1)$ ve $(x, w_2)$ olan iki $\mathbb{A}^2$ sayfası vardır ve $w_2 = 1/y_1$'dir. Her sayfada $\mathcal{L}$ aşikârdır. Demek ki $\mathcal{L}|_{S_2}$, $w_2 \ne 0$ için sıfırı olmayan tek bir fonksiyonla verilir. $k[x, w_2, w_2^{-1}]$'in tersinir elemanları, $\gamma \in k$, $\gamma \ne 0$ olmak üzere $\gamma w_2^b$'lerdir. $\mathrm{I}'$'yü birinci sayfa ve $\mathrm{I}''$'yü ikinci sayfa olarak alalım. Geçiş fonksiyonu $\gamma w_2^b$'dir ve her $x = e$ eğrisine kısıtlaması $\mathcal{O}(b)$'dir. Demek ki bütün bu $l_2$'lerin ve $m$'nin derecesi $b$'dir.

   *$l_1$ eğrileri ve $l_1^0$.* $S_1 \subseteq X_3$, II sayfasında $w = 0$ ve $\mathrm{I}'$ ile $\mathrm{I}''$ sayfalarında $x = 0$ olan kapalı yüzey olsun. Üç sayfası, koordinatları $(y, x_1)$, $(y, w_2)$ ve $(w_1, y_1)$ olan $\mathbb{A}^2$ kopyalarıdır ve $\mathcal{L}$ bunların her biri üzerinde aşikârdır. $\mathrm{I}''$ ve II sayfaları $w_1 \ne 0$ olan yerde kesişir, dolayısıyla
   $$ g_{\mathrm{I}'',\mathrm{II}} = \gamma_1 w_1^a , \qquad g_{\mathrm{I}',\mathrm{I}''} = \gamma_2 w_2^{b'} $$
   olur; burada $\gamma_1, \gamma_2 \ne 0$ sabitlerdir. $l_1^0$ üzerinde birinci fonksiyon $x_1 = 1/w_1$'den $w_1$'e geçiş fonksiyonudur, dolayısıyla derece $a$'dır. $m$ üzerinde ikincisi $b'$ derecesini verir, dolayısıyla $b' = b$'dir. Şimdi $w_1 = yw_2$'dir ve @eq:vspc-cocycle şunu verir:
   $$ g_{\mathrm{I}',\mathrm{II}} = \gamma_1\gamma_2 \, y^a \, w_2^{a + b} . $$
   $y = e \ne 0$ olan $l_1$ eğrisi $\mathrm{I}'$ ve II sayfalarındadır ve $x_1 = 1/(ew_2)$'dir. Demek ki $\mathcal{L}$'nin onun üzerindeki derecesi her $e$ için $a + b$'dir.

   Demek ki formül $c_1$'in $V_3$ içindeki noktaları için geçerlidir. $c_2 \cap V_3$ üzerindeki $l_2$ eğrileri bütün $l_2$'leri içerir, çünkü $c_2$'nin başka hiçbir doğru üzerinde olmayan noktalarında $x \ne 0$ ve $z \ne 0$'dır. Aynısı, $y \ne 0$ ve $z \ne 0$ ile, $c_1$ için de doğrudur.

5. $1, 2, 3$ indislerini devirli olarak permüte edersek kuruluş değişmez. Demek ki $c_2$ ile $c_3$'ün ortak noktasının üzerinde $l_2^0$ ve $c_3$ ile $c_1$'in ortak noktasının üzerinde $l_3^0$ eğrileri vardır. $d_i = \deg(\mathcal{L}|_{l_i})$ ve $d_i^0 = \deg(\mathcal{L}|_{l_i^0})$ ile şunlar vardır:
   $$ d_1 = d_1^0 + d_2 , \qquad d_2 = d_2^0 + d_3 , \qquad d_3 = d_3^0 + d_1 . $$
   Demek ki $X$ üzerindeki her $\mathcal{L}$ doğru demeti için $d_1^0 + d_2^0 + d_3^0 = 0$'dır.

   $X$'in bir $\mathbb{P}^N$'nin kapalı bir alt varyetesi olduğunu varsayalım ve $\mathcal{L}$, $\mathcal{O}(1)$'in kısıtlaması olsun. $l \subseteq X$, $l \cong \mathbb{P}^1$ olan bir eğri olsun. $l$'nin bir noktasında sıfır olan ve başka bir noktasında sıfır olmayan bir doğrusal form vardır. Bu, $\mathcal{L}|_l$'nin, bir sıfırı olan ve $0$ olmayan bir kesitini verir. $d < 0$ için $\mathcal{O}(d)$ demetinin böyle bir kesiti yoktur, $d = 0$ için ise kesitler sabitlerdir. Demek ki $\deg(\mathcal{L}|_l) \ge 1$'dir. O zaman $d_1^0 + d_2^0 + d_3^0 \ge 3$'tür; bu bir çelişkidir. Demek ki $X$ projektif değildir.
:::

::: solution exr:vspc-orbit-space
*Afin açık kümeler içindeki yörüngeler.* $X \subseteq \mathbb{P}^n$ ve kapanışı $\overline{X}$ olsun, $Z = \overline{X} \setminus X$ olsun ve $O = \{ p_1, \dots, p_r \}$ bir yörünge olsun. $Z$ kümesi kapalıdır. Her $i$ için $p_i$ noktası kapalı $Z \cup (O \setminus \{ p_i \})$ kümesinde değildir. Demek ki bu küme üzerinde sıfır olan ve $p_i$'de sıfır olmayan bir $F_i$ formu vardır. $F_i$'yi, $p_i$'de $0$ olmayan bir doğrusal formun bir kuvvetiyle çarpalım; böylece bütün $F_i$'lerin derecesi aynı ve en az $1$ olsun. O zaman $F = F_1 + \dots + F_r$, $Z$ üzerinde sıfır olur ve $O$'nun hiçbir noktasında sıfır olmaz. @prop:mrat-veronese gereğince $F$'yi bir doğrusal form olarak ele alabiliriz. Demek ki $V(F)$'nin $\mathbb{P}^n$ içindeki tümleyeni afindir ve $U = \overline{X} \setminus V(F)$ de afindir. $X$'in, $O$'yu içeren açık bir alt kümesidir.

$g \in G$ olmak üzere $gU$ kümeleri afin ve açıktır ve $gO = O$'yu içerirler. @exr:vspc-affine-intersection gereğince $W = \bigcap_{g \in G} gU$ afindir. $O$'yu içerir ve $G$ onu kendisine gönderir.

*Bir ön varyete.* $\pi : X \to X/G$ yörüngelere dönüşüm olsun. Bir $V$ kümesi, $\pi^{-1}(V)$ açık ise açıktır ve $f : V \to k$, $f \circ \pi$ regüler ise regülerdir. @def:vspc-space tanımının üç koşulu sağlanır, çünkü $X$ üzerinde sağlanırlar. $X$'in her açık örtüsünün sonlu bir alt örtüsü vardır, dolayısıyla yukarıdaki gibi sonlu sayıda $W_1, \dots, W_r$ kümesi $X$'i örter. $\pi^{-1}(\pi(W_i)) = W_i$ olduğundan $\pi(W_i)$ kümesi açıktır. @thm:vspc-quotient teoreminin 3. maddesi gereğince $W_i/G$ afin varyetesidir. Demek ki $X/G$ bir ön varyetedir.

*Ayrılmış.* $\Delta$, $X/G$'nin köşegeni olsun. $X \times X$ içindeki ters görüntüsü, sonlu sayıdaki $g \in G$'nin grafiklerinin birleşimidir, dolayısıyla kapalıdır. $W_i \times W_j \to \pi(W_i) \times \pi(W_j)$ dönüşümü örtendir ve $k[W_i] \otimes_k k[W_j]$, $k[W_i]^G \otimes_k k[W_j]^G$ üzerinde sonlu bir cebirdir. Demek ki dönüşüm sonludur ve kapalı kümeleri kapalı kümelere gönderir (@prop:vdim-finite). $\Delta$'nın $\pi(W_i) \times \pi(W_j)$ içindeki kısmı, ters görüntüsünün görüntüsüdür, dolayısıyla kapalıdır. Bu kümeler çarpımı örter ve $\Delta$ kapalıdır.

*Madde 4.* @thm:vspc-quotient teoreminin 4. maddesinin ispatı yalnızca liflerin yörüngeler olduğunu ve artık tanım olan 3. maddeyi kullandı. Demek ki burada da geçerlidir.
:::

::: solution exr:vspc-sign-invariants
Girdi, satırları $(1, 1, 0)$ ve $(0, 1, 1)$ olmak üzere $n = (2, 2)$'dir. Program $(2, 0, 0)$, $(0, 2, 0)$, $(0, 0, 2)$ ve $(1, 1, 1)$ döndürür. $u = x^2$, $v = y^2$, $w = z^2$ ve $m = xyz$ ile $m^2 = uvw$'dir. $k[x, y, z]$ halkası değişmezler üzerinde sonludur, dolayısıyla onların boyutu $3$'tür. Bu nedenle $u, v, w, m$'deki polinom halkasından dönüşümün çekirdeği, yüksekliği $1$ olan bir asal idealdir. $m^2 - uvw$'yi içerir ve bu, $uvw$ bir kare olmadığından indirgenemezdir. Demek ki başka bağıntı yoktur.

Bütün işaret değişiklikleri için üreteçler, hiçbir bağıntısı olmayan $x^2, y^2, z^2$'dir ve bölüm $\mathbb{A}^3$'tür.
:::

::: solution exr:vspc-lean
$\prod_{g \in G} (T - gb)$ polinomunun başkatsayısı $1$'dir ve $b$, $g = 1$'in çarpanından dolayı bir sıfırdır. Bir $h \in G$ elemanı çarpanları permüte eder, dolayısıyla katsayıları sabit bırakır.

```lean
import Mathlib.RingTheory.Invariant.Basic

example {G B : Type*} [Group G] [Finite G] [CommRing B] [MulSemiringAction G B] (b : B) :
    ∃ f : Polynomial (FixedPoints.subring B G), f.Monic ∧ Polynomial.aeval b f = 0 := by
  have : Fintype G := Fintype.ofFinite G
  have hs : ((MulSemiringAction.charpoly G b).coeffs : Set B) ⊆ FixedPoints.subring B G := by
    intro c hc
    obtain ⟨n, -, rfl⟩ := Polynomial.mem_coeffs_iff.mp hc
    exact fun g => MulSemiringAction.smul_coeff_charpoly b n g
  refine ⟨(MulSemiringAction.charpoly G b).toSubring _ hs, ?_, ?_⟩
  · exact (Polynomial.monic_toSubring _ _ hs).mpr (MulSemiringAction.monic_charpoly G b)
  · have h : ((MulSemiringAction.charpoly G b).toSubring _ hs).map
        (algebraMap (FixedPoints.subring B G) B) = MulSemiringAction.charpoly G b :=
      Polynomial.map_toSubring _ _ hs
    rw [Polynomial.aeval_def, ← Polynomial.eval_map, h, MulSemiringAction.eval_charpoly]
```

Mathlib'de polinomun adı `MulSemiringAction.charpoly`'dir. `hs` ifadesi bütün katsayılarının $G$ tarafından sabit bırakıldığını söyler, dolayısıyla `toSubring` polinomu alt halkaya taşıyabilir.
:::
