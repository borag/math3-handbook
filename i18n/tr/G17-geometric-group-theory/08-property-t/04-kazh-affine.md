---
title: Hilbert uzayları üzerinde etkiler
source: content/G17-geometric-group-theory/08-property-t/04-kazh-affine.md
source_hash: "c0c6d8f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir üniter temsil $0$ vektörünü her zaman sabit bırakır. Doğrusal olmayan izometrilerle verilen bir etkinin bir noktayı sabit bırakması gerekmez: $\mathbb{Z}$, $\mathbb{R}$ üzerinde $x \mapsto x + k$ ile etki eder. Bu kısımda (T) özelliğinin sabit noktalar hakkında bir önerme olduğunu ispatlıyoruz.

## Afin etkiler

Bu kısımda $\mathcal{H}$ bir *gerçek* Hilbert uzayıdır. Karmaşık bir Hilbert uzayı da $\operatorname{Re}\langle x, y \rangle$ iç çarpımıyla ve aynı normla gerçek bir Hilbert uzayıdır ve üniter operatörleri o zaman ortogonaldir. $U$ bir ortogonal operatör ve $b$ bir vektör olmak üzere $x \mapsto Ux + b$ dönüşümleri, $\mathcal{H}$'nin izometrilerinden oluşan bir grup oluşturur.

::: definition def:kazh-affine-action (Afin izometrik etki)
$G$'den $x \mapsto Ux + b$ dönüşümlerinin grubuna giden bir $\alpha$ homomorfizmasına $G$'nin $\mathcal{H}$ üzerinde bir **afin izometrik etki**si (affine isometric action) denir. Şöyle yazarız:
$$ \alpha(g)x = \pi(g)x + b(g) . $$
O zaman $\pi$, ortogonal operatörlere giden bir homomorfizmadır ve $\alpha$'nın *doğrusal kısmı* adını alır. $b \colon G \to \mathcal{H}$ fonksiyonu $\alpha$'nın *koçevrimi*dir.
:::

$\alpha(gh)x = \alpha(g)\alpha(h)x$ eşitliğinden şunu görürüz: $\alpha(g)$ dönüşümleri ancak ve ancak $\pi$ bir homomorfizma ise ve şu eşitlik sağlanıyorsa bir etki oluşturur:
$$ b(gh) = b(g) + \pi(g)b(h) \qquad \text{şu elemanların hepsi için: } g, h \in G . $$ {#eq:kazh-cocycle}
Özel olarak $b(1) = 0$ olur. $\pi(g)$ uzunlukları koruduğu için $\|b(gh)\| \leq \|b(g)\| + \|b(h)\|$ olur. Buna göre $b$'nin uzunluğu, üreteçlerden oluşan sonlu simetrik bir $S$ kümesi üzerinde en çok $r$ ise şu geçerlidir:
$$ \| b(g) \| \leq r\,|g|_S . $$ {#eq:kazh-cocycle-growth}
$b(g)$ vektörü $\alpha(g)0$'dır, yani $g$'nin orijini taşıdığı yerdir. $x$, $\alpha$'nın bir sabit noktası ise $b(g) = x - \pi(g)x$ olur, dolayısıyla $\|b(g)\| \leq 2\|x\|$ olur.

::: definition def:kazh-fh ((FH) özelliği)
Bir $G$ grubunun gerçek bir Hilbert uzayı üzerindeki her afin izometrik etkisinin bir sabit noktası varsa $G$ grubu **(FH) özelliği**ne (property (FH)) sahiptir denir.
:::

$\mathbb{Z}$'nin $\mathbb{R}$ üzerindeki etkisi, $\mathbb{Z}$'nin (FH) özelliğine sahip olmadığını gösterir.

## Sınırlı bir kümenin merkezi

::: lemma lem:kazh-centre (Sınırlı bir kümenin merkezi)
$A \neq \emptyset$, $\mathcal{H}$'nin sınırlı bir alt kümesi olsun ve $r(z) = \sup_{x \in A} \|x - z\|$ olsun. $r$'nin en küçük değerini aldığı tek bir $z$ noktası vardır. $\mathcal{H}$'nin kendi üzerine örten ve $\varphi(A) = A$ koşulunu sağlayan her $\varphi$ izometrisi $z$'yi sabit bırakır.
:::

::: proof
$\varrho$, $r$'nin en büyük alt sınırı olsun. Orta noktası $m = \frac12(y + z)$ olan $y, z \in \mathcal{H}$ için ve $x \in A$ için, $x - y$ ile $x - z$'ye uygulanan paralelkenar yasası (@def:hilb-parallelogram-law) şunu söyler:
$$ \|x - m\|^2 = \tfrac12\|x - y\|^2 + \tfrac12\|x - z\|^2 - \tfrac14\|y - z\|^2 . $$
$x$ üzerinden en küçük üst sınırı alır ve $\varrho \leq r(m)$ eşitsizliğini kullanırız. Bu şunu verir:
$$ \|y - z\|^2 \leq 2r(y)^2 + 2r(z)^2 - 4\varrho^2 . $$ {#eq:kazh-two-centres}
$r(y) = r(z) = \varrho$ ise $y = z$ olur. Demek ki böyle en çok bir nokta vardır. Şimdi $r(z_n) \to \varrho$ olsun. @eq:kazh-two-centres eşitsizliğine göre $z_n$'ler bir Cauchy dizisi oluşturur. $z$ bu dizinin limiti olsun. O zaman her $n$ için $r(z) \leq r(z_n) + \|z_n - z\|$ olur, dolayısıyla $r(z) = \varrho$ olur. Son olarak, $\varphi(A) = A$ ise $r(\varphi(z)) = r(z)$ olur ve buradan $\varphi(z) = z$ elde edilir.
:::

Bölüm 9 bunu eğriliği en çok $0$ olan bütün tam uzaylar için ispatlar (@prop:catz-centre). @fig:kazh-centre, düzlemdeki bir yörünge için $z$ noktasını gösterir.

::: figure fig:kazh-centre {fig=g17-kazh-centre width=0.95}
Solda: düzlemin izometrilerinden oluşan bir grup altında altı noktalı bir yörünge ve bu yörüngenin, grubun sabit bıraktığı merkezi. Sağda: merkezleri $y$ ve $z$ olan aynı yarıçaplı iki disk bir kümeyi içeriyorsa, $m$ orta noktası çevresindeki daha küçük bir disk de o kümeyi içerir.
:::

::: corollary cor:kazh-bounded (Sınırlı yörüngeler)
$G$ bir grup olsun.

1. $G$'nin bir afin izometrik etkisinin ancak ve ancak $b$ koçevrimi sınırlı ise bir sabit noktası vardır.
2. $\pi$, $G$'nin bir üniter temsili olsun, $v \neq 0$ ve $c < 1$ olsun. Bütün $g \in G$ için $\|\pi(g)v - v\| \leq c\|v\|$ ise $\pi$'nin $\neq 0$ olan bir sabit vektörü vardır.
:::

::: proof
1. Bir sabit nokta $b$'yi sınırlı yapar. $b$ sınırlı ise $0$'ın $\{ b(g) : g \in G \}$ yörüngesi, $G$'nin koruduğu sınırlı bir kümedir. Demek ki $G$ bu kümenin merkezini sabit bırakır.

2. $A = \{ \pi(g)v \}$ yörüngesi sınırlıdır ve $G$ bu yörüngenin $z$ merkezini sabit bırakır. $A$'nın bütün noktalarının uzunluğu $\|v\|$'dir, dolayısıyla $r(0) = \|v\|$ olur. Ama $r(v) \leq c\|v\| < \|v\|$ olur. Buna göre $0$ merkez değildir ve $z \neq 0$ olur.
:::

## Bir Hilbert uzayının üsteli

(T) özelliğini bir afin etki için kullanmak üzere bir üniter temsile ihtiyacımız var. Bunu, $\mathcal{H}$'den, bu izometrilerin doğrusal hâle geldiği çok daha büyük bir uzaya giden bir dönüşümden elde ederiz.

::: lemma lem:kazh-exponential (Bir Hilbert uzayının üsteli)
$\mathcal{H}$ gerçek bir Hilbert uzayı olsun. Öyle bir karmaşık $\mathcal{E}$ Hilbert uzayı ve öyle bir $u \colon \mathcal{H} \to \mathcal{E}$ dönüşümü vardır ki $u(x)$ vektörlerinin sonlu doğrusal bileşimleri $\mathcal{E}$'de yoğundur ve şu geçerlidir:
$$ \langle u(x), u(y) \rangle = e^{-\|x - y\|^2/2} \qquad \text{şu vektörlerin hepsi için: } x, y \in \mathcal{H} . $$ {#eq:kazh-gauss}
$U$ ortogonal olmak üzere her $\varphi(x) = Ux + b$ dönüşümü için, $\mathcal{E}$'nin, bütün $x$'ler için $U_\varphi u(x) = u(\varphi(x))$ koşulunu sağlayan tek bir $U_\varphi$ üniter operatörü vardır. Böyle iki dönüşüm için $U_{\varphi\psi} = U_\varphi U_\psi$ olur.
:::

::: proof
*$u$ dönüşümü.* @prop:hilb-zorn ve @thm:hilb-parseval gereğince $\mathcal{H} = \ell^2(I)$ alabiliriz. Bu, $\sum x_i^2 < \infty$ koşulunu sağlayan gerçek $x = (x_i)_{i \in I}$ ailelerinin uzayıdır. $k \geq 0$ için $x^{\otimes k} \in \ell^2(I^k)$, $(i_1, \dots, i_k)$ yerindeki elemanı $x_{i_1}x_{i_2} \cdots x_{i_k}$ olan aile olsun. $k = 0$ için bu, $1$ sayısıdır. Mutlak yakınsak $\langle x, y \rangle = \sum_i x_iy_i$ toplamının $k$'inci kuvvetini açarız ve şunu elde ederiz:
$$ \langle x^{\otimes k}, y^{\otimes k} \rangle = \langle x, y \rangle^k . $$
Demek ki $\operatorname{EXP}(x) = \big( x^{\otimes k}/\sqrt{k!} \big)_{k \geq 0}$, karmaşık $\bigoplus_{k \geq 0} \ell^2(I^k)$ Hilbert uzayının bir vektörüdür ve $\langle \operatorname{EXP}(x), \operatorname{EXP}(y) \rangle = \sum_k \langle x, y \rangle^k/k! = e^{\langle x, y \rangle}$ olur. $u(x) = e^{-\|x\|^2/2}\operatorname{EXP}(x)$ olsun. O zaman $\langle u(x), u(y) \rangle$, $e$'nin $\langle x, y \rangle - \frac12\|x\|^2 - \frac12\|y\|^2 = -\frac12\|x - y\|^2$ kuvvetidir. $\mathcal{E}$, bütün $u(x)$'lerin germesinin kapanışı olsun.

*Operatörler.* $c_1, \dots, c_n$ karmaşık sayılar ve $x_1, \dots, x_n \in \mathcal{H}$ olsun. $\varphi$ uzaklıkları koruduğu için şu geçerlidir:
$$ \Big\| \sum_j c_j\,u(\varphi(x_j)) \Big\|^2 = \sum_{j,k} c_j\bar c_k\,e^{-\|x_j - x_k\|^2/2} = \Big\| \sum_j c_j\,u(x_j) \Big\|^2 . $$
Demek ki $0$ olan bir bileşim $0$'a gider ve $\sum c_ju(x_j) \mapsto \sum c_ju(\varphi(x_j))$, $\mathcal{E}$'nin yoğun bir alt uzayı üzerinde iyi tanımlı bir doğrusal izometridir. $\varphi^{-1}$'in dönüşümü bunun tersidir, dolayısıyla bu izometri bir $U_\varphi$ üniter operatörüne genişler. $u(x)$ vektörleri üzerindeki değerler sınırlı bir operatörü belirler. Demek ki yalnız bir $U_\varphi$ vardır ve $U_\varphi U_\psi = U_{\varphi\psi}$ olur.
:::

## Delorme ve Guichardet teoremi

::: theorem thm:kazh-delorme-guichardet (Delorme, Guichardet)
Sonlu üreteçli bir grup ancak ve ancak (FH) özelliğine sahip ise (T) özelliğine sahiptir.
:::

::: proof
*(T) özelliği bir sabit nokta verir.* $(S, \varepsilon)$ bir Kazhdan çifti ve $\alpha(g)x = \pi(g)x + b(g)$ bir afin izometrik etki olsun. Her $t > 0$ için $\alpha_t(g)x = \pi(g)x + t\,b(g)$ dönüşümleri de bir etki oluşturur, çünkü $tb$, @eq:kazh-cocycle eşitliğini sağlar. @lem:kazh-exponential gereğince $\pi_t(g) = U_{\alpha_t(g)}$ operatörleri $G$'nin $\mathcal{E}$ üzerinde bir üniter temsilini oluşturur. Bu temsil $u(0)$ birim vektörünü $u(tb(g))$'ye taşır, dolayısıyla şu geçerlidir:
$$ \| \pi_t(g)u(0) - u(0) \|^2 = 2 - 2e^{-t^2\|b(g)\|^2/2} . $$
$t \to 0$ iken bu, sonlu sayıdaki $g \in S$ elemanlarının her biri için $0$'a gider. Her $s \in S$'nin $u(0)$'ı en çok $\frac12\varepsilon$ kadar oynattığı bir $t > 0$ sabitleyelim. $\delta = \frac12$ ile @lem:kazh-near gereğince her $g \in G$, $u(0)$'ı en çok $1$ kadar oynatır. Bu, $e^{-t^2\|b(g)\|^2/2} \geq \frac12$ demektir, dolayısıyla şu geçerlidir:
$$ \| b(g) \|^2 \leq \frac{2 \ln 2}{t^2} \qquad \text{şu elemanların hepsi için: } g \in G . $$
Buna göre $b$ sınırlıdır ve @cor:kazh-bounded gereğince $\alpha$'nın bir sabit noktası vardır.

*(T) özelliğine sahip olmayan bir grup.* $S$, $G$'yi üreten sonlu simetrik bir küme olsun ve $G$'nin hiçbir Kazhdan çifti olmadığını varsayalım. $n \geq 1$ olsun. $(S, \frac{1}{n2^n})$ bir Kazhdan çifti olmadığı için, bir $\mathcal{H}_n$ uzayı üzerinde $\neq 0$ olan sabit vektörü bulunmayan bir $\pi_n$ temsili ve her $s \in S$'nin $\frac{1}{n2^n}$'den az oynattığı bir $v_n$ birim vektörü vardır. Şöyle tanımlayalım:
$$ b_n(g) = n\,(\pi_n(g)v_n - v_n) . $$
O zaman $b_n(gh) = n(\pi_n(g)\pi_n(h)v_n - \pi_n(g)v_n) + n(\pi_n(g)v_n - v_n) = \pi_n(g)b_n(h) + b_n(g)$ olur, dolayısıyla $b_n$, @eq:kazh-cocycle eşitliğini sağlar. $S$ üzerinde $2^{-n}$'den küçüktür ve @eq:kazh-cocycle-growth eşitsizliğine göre bütün $g$'ler için $\|b_n(g)\| \leq 2^{-n}|g|_S$ olur. Demek ki $\sum_n \|b_n(g)\|^2 < \infty$ olur ve $b(g) = (b_n(g))_n$, $\mathcal{H}_n$ uzaylarının $\mathcal{H}$ ortogonal toplamının bir vektörüdür. $\pi_n$'lerin $\pi$ toplamıyla birlikte, $G$'nin gerçek bir uzay olarak $\mathcal{H}$ üzerinde bir afin izometrik etkisini elde ederiz.

Bu etkinin bir $x = (x_n)_n$ sabit noktası olduğunu varsayalım. O zaman bütün $n$ ve $g$'ler için $b_n(g) = x_n - \pi_n(g)x_n$ ve $\| \pi_n(g)v_n - v_n \| = \frac1n\|b_n(g)\| \leq \frac{2\|x\|}{n}$ olur. Demek ki $n > 2\|x\|$ için bütün $g \in G$ elemanları $v_n$ birim vektörünü en çok bir $c < 1$ sayısı kadar oynatır. @cor:kazh-bounded gereğince $\pi_n$ temsilinin $\neq 0$ olan bir sabit vektörü vardır, bu bir çelişkidir. Demek ki $G$, (FH) özelliğine sahip değildir.
:::

İspatın ilk yarısı yalnızca bir Kazhdan çifti kullanır. İkinci yarısı sonlu bir üreteç kümesi gerektirir: (FH) özelliğine sahip sayılamaz gruplar vardır ve @thm:kazh-generated gereğince bunlar (T) özelliğine sahip değildir [@bekka2008, Kısım 2.12].

## Ağaçlar

Bir grubun bir ağaç üzerindeki ters çevirmesiz etkilerinin her biri bir köşeyi sabit bırakıyorsa grup FA özelliğine sahiptir (@def:bsth-fa). Sıradaki sonuç Watatani'ye aittir [@bekka2008, Kısım 2.3].

::: corollary cor:kazh-fa ((T) özelliği FA özelliğini gerektirir)
(FH) özelliğine sahip bir grup FA özelliğine sahiptir. Özel olarak, (T) özelliğine sahip bir grup FA özelliğine sahiptir.
:::

::: proof
$G$, yönlü ayrıtlarının kümesi $E$ olan bir ağaç üzerinde ters çevirmesiz etki etsin. $e$ ayrıtının öbür yöndeki hâli için $\bar e$ yazarız. $\mathcal{H}$, $f(\bar e) = -f(e)$ ve $\|f\|^2 = \frac12\sum_e f(e)^2 < \infty$ koşullarını sağlayan $f \colon E \to \mathbb{R}$ fonksiyonlarının gerçek Hilbert uzayı olsun. Grup bu uzay üzerinde $(\pi(g)f)(e) = f(g^{-1}e)$ ile etki eder.

İki $x$ ve $y$ köşesi için $c(x, y) \in \mathcal{H}$, $x$'ten $y$'ye giden yolun yönlü ayrıtları üzerinde $1$ değerini, bunların terslerinde $-1$ değerini ve başka her yerde $0$ değerini alsın. O zaman şunlar geçerlidir:
$$ \| c(x, y) \|^2 = d(x, y) , \qquad \pi(g)c(x, y) = c(gx, gy) , \qquad c(x, y) + c(y, z) = c(x, z) . $$
Son eşitlik için $x$'ten $y$'ye ve $y$'den $z$'ye giden yolları izleyin. İki kez kullandığımız ayrıtlar birbirini götürür, çünkü onları iki yönde kullanırız.

Bir $x$ köşesi sabitleyelim ve $b(g) = c(x, gx)$ olsun. O zaman $b(gh) = c(x, gx) + c(gx, ghx) = b(g) + \pi(g)b(h)$ olur, dolayısıyla $b$ bir koçevrimdir. (FH) özelliği gereğince $b$ sınırlıdır ve $d(x, gx) = \|b(g)\|^2$ sınırlıdır. Demek ki $x$'in yörüngesinin noktaları arasındaki yollar, $G$'nin koruduğu, sonlu çaplı bir $X$ alt ağacı oluşturur.

$X$'in çapı en az $2$ ise derecesi $1$ olan bütün köşeleri ve onların ayrıtlarını çıkarırız. Geriye kalan, $G$'nin koruduğu ve çapı $2$ daha küçük olan bir alt ağaçtır. Sonlu sayıda adımdan sonra elimizde bir köşe ya da bir ayrıt kalır. Ters çevirme yoktur, dolayısıyla $G$ bir köşeyi sabit bırakır. Son cümle @thm:kazh-delorme-guichardet ile elde edilir, çünkü o teoremin ilk yarısı bir Kazhdan çiftinden fazlasını gerektirmez.
:::

::: example ex:kazh-sl2 (SL(2, Z) grubu)
$SL(2, \mathbb{Z})$, $\mathbb{Z}/4$ ile $\mathbb{Z}/6$'nın $\mathbb{Z}/2$ üzerinden birleştirilmiş serbest çarpımıdır (@thm:bsth-sl2). @thm:bsth-fa gereğince FA özelliğine sahip değildir, dolayısıyla (T) özelliğine sahip değildir. Değişmelileştirmesi sonludur, bu yüzden @cor:kazh-abelian bunu göstermez.
:::

Sonucun karşıtı yanlıştır. Kısım 6.8'e göre sonsuz $\langle a, b \mid a^3, b^3, (ab)^3 \rangle$ grubu FA özelliğine sahiptir. Bu grubun sonlu indeksli bir $\mathbb{Z}^2$ alt grubu vardır, dolayısıyla grup amenabldır (@cor:amen-solvable) ve (T) özelliğine sahip değildir.

::: pitfall
Sınırlı bir yörünge bir Hilbert uzayında ya da bir ağaçta bir sabit nokta verir, ama bu her metrik uzay için doğru değildir. Bir çemberin, bir açının katları kadar dönmelerinin sınırlı yörüngeleri vardır ama sabit noktası yoktur.
:::

::: check chk:kazh-affine
1. $\alpha$, $\mathbb{Z}$'nin $\mathcal{H}$ üzerinde $b(1) = w$ olan ve doğrusal kısmı $\pi = 1$ olan bir etkisi olsun. $b(k)$'yi bulun. Ne zaman bir sabit nokta vardır?
2. $a, b \in \mathcal{H}$ arasındaki uzaklık $2$ olsun. $\{ a, b \}$ kümesinin merkezini ve $r$'nin $a$'daki değerini bulun ve @eq:kazh-two-centres eşitsizliğini bu iki nokta için deneyin.
3. $\|x - y\|^2 = 2 \ln 2$ için $u(x)$ ile $u(y)$ arasındaki uzaklık kaçtır? $\|x - y\| \to \infty$ iken $\langle u(x), u(y) \rangle$ ifadesine ne olur?
:::
