---
title: "Evrensel örtü grubu"
source: content/G12-lie-groups/04-lie-correspondence/03-lcor-universal-cover.md
source_hash: "e87e040a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\rho \colon SU(2) \to SO(3)$ dönüşümü bir [[covering-map|örtü dönüşümü]] ve bir homomorfizmadır, $SU(2)$ de basit bağlantılıdır. Her bağlantılı $G$ Lie grubunun böyle bir örtüsü olduğunu gösteriyoruz. G5'in [[universal-cover|evrensel örtüsü]] bir uzaydır; burada bir grup olur.

## Örtü olan homomorfizmalar

::: lemma lem:lcor-covering-hom (Diferansiyeli birebir örten homomorfizmalar) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$G$ ve $H$ bağlantılı Lie grupları olsun ve $F \colon G \to H$, $dF_e \colon \mathfrak{g} \to \mathfrak{h}$ birebir örten olacak biçimde bir Lie grubu homomorfizması olsun.

1. $F$ örtendir ve $\ker F$, $G$'nin merkezinin ayrık bir alt grubudur.
2. $F$ bir örtü dönüşümüdür.
3. $H$ basit bağlantılı ise $F$ bir izomorfizmadır.
:::

::: proof
1\. $F$'nin rankı her noktada aynıdır (@prop:gliea-constant-rank), dolayısıyla $F$ yerel bir difeomorfizmadır. Görüntüsü, bağlantılı $H$ grubunun açık bir alt grubudur, dolayısıyla $H$'dir (@prop:gliea-components). $N = \ker F$ olsun. $F$, $e$'nin yakınında birebir olduğundan $e$'nin bir komşuluğu $N$ ile yalnızca $e$'de kesişir, dolayısıyla $N$ ayrıktır. Bağlantılı bir grubun ayrık bir normal alt grubu, yine @prop:gliea-components gereğince merkezîdir.

2\. $W$, $e$'nin öyle bir açık komşuluğu olsun ki $F$, $W$'den açık bir küme üzerine bir difeomorfizma olsun ve $w, w' \in W$ olmak üzere $w^{-1}w' \in N$ yalnızca $w = w'$ için geçerli olsun. $y = F(x)$ olsun. $F(z) \in yF(W)$ ise bir $w \in W$ için $F(z) = F(xw)$'dir, dolayısıyla $n \in N$ olmak üzere $z = xwn$'dir. $n$ merkezî olduğundan
$$ F^{-1}(yF(W)) = \bigcup_{n \in N} nxW . $$
Bu açık kümeler ayrıktır: $nxw = n'xw'$ ise $w^{-1}w' = n(n')^{-1} \in N$'dir, dolayısıyla $w = w'$ ve $n = n'$'dür. Ayrıca $F$ bunların her birini difeomorf olarak $yF(W)$ üzerine gönderir. Demek ki $yF(W)$ düzgün örtülür.

3\. $n \in N$ olsun ve $\gamma$, $G$ içinde $e$'den $n$'ye bir yol olsun. O zaman $F \circ \gamma$, $e$'de bir ilmektir. $H$ basit bağlantılı olduğundan bu ilmek, uç noktaları sabit tutularak sabit ilmeğe homotoptur. Demek ki yükseltmesi olan $\gamma$, $e$'deki sabit yolla aynı noktada biter (@cor:covr-path-homotopy). Buradan $n = e$'dir. Demek ki $F$ birebirdir, örtendir ve yerel bir difeomorfizmadır; bu da onu bir izomorfizma yapar.
:::

## Grup olarak örtü

$G$ bağlantılı bir Lie grubu olsun. Bir manifold olarak yol bağlantılı, yerel yol bağlantılı ve [[semilocally-simply-connected|yarı yerel basit bağlantılıdır]]. Demek ki @thm:covr-universal gereğince bir $p \colon \widetilde G \to G$ evrensel örtüsü, yani $\widetilde G$ basit bağlantılı olmak üzere bir örtü dönüşümü vardır.

::: theorem thm:lcor-universal-cover-group (Evrensel örtü grubu) {lean="none: Mathlib has no universal cover of a space"}
$G$ bağlantılı bir Lie grubu, $p \colon \widetilde G \to G$ onun evrensel örtüsü ve $\tilde e$, $\widetilde G$'nin $p(\tilde e) = e$ olan bir noktası olsun.

1. $\widetilde G$ topolojik uzayının, birim elemanı $\tilde e$ olan ve $p$'yi bir homomorfizma ve yerel bir difeomorfizma yapan yalnız bir Lie grubu yapısı vardır. Demek ki $dp_{\tilde e}$ bir Lie cebiri izomorfizmasıdır.
2. $p$'nin çekirdeği $\widetilde G$'nin merkezinin ayrık bir alt grubudur.
3. $G$ içinde $e$'deki bir $\gamma$ ilmeği için $\tilde\gamma$, $\tilde e$'de başlayan yükseltmesi olsun. O zaman $[\gamma] \mapsto \tilde\gamma(1)$, $\pi_1(G, e)$'den $\ker p$'ye bir izomorfizmadır.
4. $p' \colon G' \to G$, $G'$ basit bağlantılı ve $dp'$ birebir örten olmak üzere bir Lie grubu homomorfizması ise $p' \circ f = p$ olan yalnız bir $f \colon \widetilde G \to G'$ izomorfizması vardır.
:::

Bu yapıyla $\widetilde G$'ye $G$'nin **evrensel örtü grubu** (universal covering group) diyoruz. İspatın planı $G$'nin çarpımını ve ters almasını yükseltmektir. Grup kuralları geçerlidir, çünkü bir yükseltmeyi bir noktadaki değeri belirler.

::: proof
*Adım 1: çarpım.* $\widetilde G \times \widetilde G$ ve $\widetilde G \times \widetilde G \times \widetilde G$ uzayları basit bağlantılı (@prop:fgrp-product) ve yerel yol bağlantılıdır. @cor:covr-simply-connected-lift gereğince sürekli $(x, y) \mapsto p(x)p(y)$ dönüşümünün, $\tilde m(\tilde e, \tilde e) = \tilde e$ olan yalnız bir $\tilde m \colon \widetilde G \times \widetilde G \to \widetilde G$ yükseltmesi vardır. Demek ki $p(\tilde m(x, y)) = p(x)p(y)$'dir. Aynı biçimde $x \mapsto p(x)^{-1}$'in, $\tilde\iota(\tilde e) = \tilde e$ olan bir $\tilde\iota$ yükseltmesi vardır.

*Adım 2: grup kuralları.* $(x, y, z) \mapsto \tilde m(\tilde m(x, y), z)$ ve $(x, y, z) \mapsto \tilde m(x, \tilde m(y, z))$ dönüşümleri aynı $(x, y, z) \mapsto p(x)p(y)p(z)$ dönüşümünün yükseltmeleridir ve $(\tilde e, \tilde e, \tilde e)$'de uyuşurlar. Bağlantılı bir uzay üzerinde bir noktada uyuşan iki yükseltme eşittir (@prop:covr-unique-lift). Demek ki $\tilde m$ birleşmelidir. $x \mapsto \tilde m(x, \tilde e)$, $x \mapsto \tilde m(\tilde e, x)$ ve $x \mapsto x$ dönüşümleri, $p$'nin $\tilde e$'yi sabit bırakan yükseltmeleridir, dolayısıyla eşittirler. $x \mapsto \tilde m(x, \tilde\iota(x))$ ve $x \mapsto \tilde m(\tilde\iota(x), x)$ dönüşümleri, $\tilde e$'deki değeri $\tilde e$ olmak üzere, $e$ sabit dönüşümünün yükseltmeleridir, dolayısıyla sabittirler. Buradan $\widetilde G$, çarpımı ve ters alması sürekli olan bir gruptur ve $p$ bir homomorfizmadır.

*Adım 3: pürüzsüz yapı.* $\widetilde G$, bir Hausdorff uzayının örtüsü olarak bir Hausdorff uzayıdır. Her noktanın, $p$'nin homeomorfizmayla $G$'nin bir haritasının tanım kümesi üzerine gönderdiği bir açık komşuluğu vardır. Bu dönüşümler ve ardından $G$'nin haritaları, $\widetilde G$'nin haritalarıdır. Bunların geçiş dönüşümleri $G$'nin geçiş dönüşümleridir, dolayısıyla pürüzsüzdür.

Sayılabilir bir tabana ihtiyacımız var. $K$, $\tilde e$'nin $K = K^{-1}$ olan kompakt bir komşuluğu olsun. $K$'nin $j$ elemanının çarpımlarından oluşan $K^j$ kümelerinin birleşimi açık bir alt gruptur, dolayısıyla kapalıdır da ve $\widetilde G$ bağlantılı olduğundan $\widetilde G$'dir. Her $K^j$ kompakttır, dolayısıyla onu haritaların sonlu sayıda tanım kümesi örter. Demek ki sayılabilir çoklukta tanım kümesi $\widetilde G$'yi örter ve her birinin sayılabilir bir tabanı vardır.

Bu yapıyla $p$ yerel bir difeomorfizmadır. Her noktanın yakınında $\tilde m$, $(x, y) \mapsto p(x)p(y)$ ve ardından $p$'nin yerel bir tersidir. Demek ki $\tilde m$ pürüzsüzdür, aynı biçimde $\tilde\iota$ da öyledir.

*Adım 4: teklik.* 1\. maddedeki gibi herhangi bir yapıda çarpım ve ters alma, $\tilde e$'deki değeri $\tilde e$ olan yükseltmelerdir, dolayısıyla $\tilde m$ ve $\tilde\iota$'dırlar. $p$ yerel bir difeomorfizma olduğundan haritalar bellidir. Bu, 1. maddeyi ispatlar. 2\. madde @lem:lcor-covering-hom lemmasıdır.

*Adım 5: 3. madde.* Dönüşüm iyi tanımlıdır, çünkü homotop ilmeklerin yükseltmelerinin bitiş noktası aynıdır (@cor:covr-path-homotopy). Örtendir: $x \in \ker p$ için $\tilde e$'den $x$'e bir yol alın ve onu izdüşürün. Birebirdir: $\tilde\gamma(1) = \tilde e$ ise $\tilde\gamma$ basit bağlantılı bir uzayda bir ilmektir, dolayısıyla bir noktaya büzülebilir ve $p$ bu homotopiyi $G$'ye taşır. Şimdi $\gamma$ ve $\delta$ iki ilmek ve $a = \tilde\gamma(1) \in \ker p$ olsun. Önce $\gamma$ boyunca, sonra $\delta$ boyunca giden yolun yükseltmesi, $\tilde\gamma$ ve ardından $a\tilde\delta$'dır, çünkü $p(a\tilde\delta(t)) = \delta(t)$'dir. Bu, $a\tilde\delta(1) = \tilde\gamma(1)\tilde\delta(1)$'de biter. Demek ki dönüşüm bir homomorfizmadır.

*Adım 6: 4. madde.* @lem:lcor-covering-hom gereğince $p'$ dönüşümü bir örtüdür, dolayısıyla $p$'nin, $p' \circ f = p$ ve $f(\tilde e) = e'$ olan yalnız bir $f \colon \widetilde G \to G'$ yükseltmesi vardır; burada $e'$, $G'$'nün birim elemanıdır. $(x, y) \mapsto f(xy)$ ve $(x, y) \mapsto f(x)f(y)$ dönüşümleri aynı dönüşümün yükseltmeleridir ve $(\tilde e, \tilde e)$'de uyuşurlar, dolayısıyla $f$ bir homomorfizmadır. $\tilde e$'nin yakınında $f$, $p$ ve ardından $p'$'nün yerel bir tersidir. Demek ki pürüzsüzdür ve $df$ birebir örtendir, $f$ de @lem:lcor-covering-hom lemmasının 3. maddesi gereğince bir izomorfizmadır.
:::

@fig:lcor-cover ilk örneği, yani çember grubunu ve onun $\mathbb{R}$ evrensel örtü grubunu gösterir.

::: figure fig:lcor-cover {fig=g12-lcor-cover width=1.0}
(a) Çemberin $p(t) = e^{it}$ evrensel örtüsü; $\mathbb{R}$, çemberin üzerinde bir helis olarak çizilmiştir. $1$'in üzerindeki noktalar $2\pi\mathbb{Z}$ çekirdeğidir. (b) Aynı çekirdek doğru üzerinde. Çemberin çevresinde $k$ kez dolanan bir ilmek, $0$'dan $2\pi k$'ye bir yola yükselir. $k = 2$ olan $\gamma$ ve $k = -1$ olan $\delta$ ilmeklerinden sonra yükseltme $4\pi - 2\pi = 2\pi$'dedir.
:::

::: proposition prop:lcor-pi1-abelian (Lie gruplarının temel grupları) {lean="none: Mathlib has the fundamental group of a space, but not the result that it is abelian for a topological group"}
$G$ bağlantılı bir Lie grubu olsun. O zaman $\pi_1(G, e)$ değişmelidir. $e$'deki iki $\gamma$ ve $\delta$ ilmeği için $t \mapsto \gamma(t)\delta(t)$ ilmeği $[\gamma][\delta]$ sınıfındadır.
:::

::: proof
@thm:lcor-universal-cover-group gereğince $\pi_1(G, e)$ grubu, $\widetilde G$'nin merkezinin bir alt grubuna izomorftur. $p$ bir homomorfizma olduğundan, $t \mapsto \gamma(t)\delta(t)$'nin $\tilde e$'den başlayan yükseltmesi $t \mapsto \tilde\gamma(t)\tilde\delta(t)$'dir. Bitiş noktası $\tilde\gamma(1)\tilde\delta(1)$'dir ve bu, $[\gamma][\delta]$'nın görüntüsüdür.
:::

Demek ki temel grupları değişmeli olmayan, cinsi $2$ olan bir yüzey ya da bir sekiz şekli Lie grubu olamaz. Önerme hesap da yapar: sınıfları çarpmak için ilmekleri çarpın.

::: example ex:lcor-un-cover ($U(n)$'nin evrensel örtü grubu)
$n \ge 1$ olsun ve $p \colon SU(n) \times \mathbb{R} \to U(n)$, $p(A, t) = e^{it}A$ olsun. Skalerler matrislerle değişmeli olduğundan bu bir homomorfizmadır. $(X, s) \mapsto X + isI$ diferansiyeli birebir örtendir, çünkü $Y \in \mathfrak{u}(n)$, $\big(Y - \frac1n(\operatorname{tr} Y)I\big) + \frac1n(\operatorname{tr} Y)I$'dır ve $\operatorname{tr} Y \in i\mathbb{R}$'dir. $SU(n)$ grubu basit bağlantılıdır (@thm:gsub-pi1-classical), dolayısıyla $SU(n) \times \mathbb{R}$ basit bağlantılıdır. @thm:lcor-universal-cover-group gereğince bu, $U(n)$'nin evrensel örtü grubudur.

Çekirdek, $\det(e^{-it}I) = e^{-int} = 1$, yani $k \in \mathbb{Z}$ olmak üzere $t = 2\pi k/n$ olan $(e^{-it}I, t)$ çiftlerinden oluşur. Demek ki
$$ \ker p = \{ (e^{-2\pi ik/n}I, 2\pi k/n) : k \in \mathbb{Z} \} \cong \mathbb{Z} , $$
ve @thm:gsub-pi1-classical teoremindeki gibi $\pi_1(U(n)) \cong \mathbb{Z}$'dir. $n \ge 2$ için üreteç $\mathbb{R}$ çarpanında değildir.
:::

::: check chk:lcor-universal-cover
1. $\mathbb{R}^n/\mathbb{Z}^n$ simidinin evrensel örtü grubunu ve çekirdeği bulun.
2. $O(3)$ grubu bağlantılı değildir. @thm:lcor-universal-cover-group teoreminin hangi varsayımı bozulur ve ispat bunu nerede kullanır?
3. İki noktası çıkarılmış $\mathbb{R}^2$ uzayı bir Lie grubu olabilir mi?
:::
