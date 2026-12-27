---
title: Pürüzsüz atlaslar
source: content/G4-manifolds/01-smooth-manifolds/03-smf-atlases.md
source_hash: "2d06fb54"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir topolojik manifoldun haritaları vardır ve biz bu haritalarda analiz yapmak istiyoruz. $M$ üzerindeki bir $f$ fonksiyonu, $p$ noktasındaki bir $(U, \varphi)$ haritası için $f \circ \varphi^{-1}$ pürüzsüz olduğunda $p$ yakınında pürüzsüz sayılmalıdır. Bunun anlamlı olması için cevap haritaya bağlı olmamalıdır. $(V, \psi)$, $p$ noktasındaki ikinci bir harita ise $\psi(p)$ yakınında $f \circ \psi^{-1} = (f \circ \varphi^{-1}) \circ (\varphi \circ \psi^{-1})$ olur. O hâlde $\varphi \circ \psi^{-1}$ harita değişiminin pürüzsüz olması gerekir.

## Geçiş dönüşümleri

::: definition def:smf-transition (Geçiş dönüşümü)
$(U, \varphi)$ ve $(V, \psi)$, bir topolojik $n$-manifold $M$ üzerinde iki harita olsun. $\varphi$'den $\psi$'ye **geçiş dönüşümü** (transition map) şudur:
$$ \psi \circ \varphi^{-1} \colon \varphi(U \cap V) \to \psi(U \cap V) . $$
:::

::: lean def:smf-transition
:::

$\varphi(U \cap V)$ ve $\psi(U \cap V)$ kümeleri $\mathbb{R}^n$ içinde açıktır, çünkü $U \cap V$ hem $U$ içinde hem $V$ içinde açıktır ve $\varphi$ ile $\psi$ homeomorfizmadır. Geçiş dönüşümü, bu iki küme arasında tersi $\varphi \circ \psi^{-1}$ olan bir homeomorfizmadır. $\mathbb{R}^n$'nin açık kümeleri arasında bir dönüşümdür, bu yüzden pürüzsüz olmasının ne anlama geldiğini N2 söyler.

::: definition def:smf-compatible (Pürüzsüz uyumlu haritalar)
Bir topolojik manifoldun $(U, \varphi)$ ve $(V, \psi)$ haritalarına, $U \cap V = \emptyset$ ise ya da $\psi \circ \varphi^{-1}$ ve $\varphi \circ \psi^{-1}$ geçiş dönüşümlerinin ikisi de pürüzsüz ise **pürüzsüz uyumlu** (smoothly compatible) haritalar denir. O zaman her geçiş dönüşümü, $\mathbb{R}^n$'nin açık kümeleri arasında bir [[diffeomorphism|difeomorfizma]]dır.
:::

::: lean def:smf-compatible
:::

İki yön de gereklidir. $\mathbb{R}$'den $\mathbb{R}$ üzerine $t \mapsto t^3$ dönüşümü pürüzsüz ve bir homeomorfizmadır, ama tersi $0$ noktasında pürüzsüz değildir.

::: proposition prop:smf-stereographic-transition (Stereografik geçiş dönüşümü) {lean="none: this library has not stated it yet"}
$S^2$ üzerindeki stereografik haritalar $\varphi_N$ ve $\varphi_S$, görüntüleri $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ olan $S^2 \setminus \{ N, S \}$ kümesinde örtüşür. Geçiş dönüşümü
$$ \varphi_S \circ \varphi_N^{-1}(\mathbf{u}) = \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} , \qquad \mathbf{u} \ne \mathbf{0} , $$ {#eq:smf-inversion}
dönüşümüdür ve kendi tersidir. Jacobi determinantı $-1/\lVert \mathbf{u} \rVert^4$'tür. Bu yüzden iki harita pürüzsüz uyumludur.
:::

::: proof
$\mathbf{u} \ne \mathbf{0}$ için $p = (x, y, z) = \varphi_N^{-1}(\mathbf{u})$ olsun, böylece $z \ne \pm 1$ olur. @ex:smf-stereographic örneğinden $\lVert \mathbf{u} \rVert^2 = (1 + z)/(1 - z)$ olur. Buna göre şu bulunur:
$$ \varphi_S(p) = \frac{(x, y)}{1 + z} = \frac{(x, y)}{1 - z} \cdot \frac{1 - z}{1 + z} = \frac{\mathbf{u}}{\lVert \mathbf{u} \rVert^2} . $$
$\iota(\mathbf{u}) = \mathbf{u}/\lVert \mathbf{u} \rVert^2$ dönüşümü $\lVert \iota(\mathbf{u}) \rVert = 1/\lVert \mathbf{u} \rVert$ eşitliğini sağlar, dolayısıyla $\iota(\iota(\mathbf{u})) = \mathbf{u}$ olur. Koordinatları, paydası $\lVert \mathbf{u} \rVert^2 \ne 0$ olan polinomların oranlarıdır, bu yüzden $\iota$ pürüzsüzdür. $r^2 = (u^1)^2 + (u^2)^2$ alınırsa Jacobi matrisi şudur:
$$ \frac{1}{r^4} \begin{pmatrix} r^2 - 2(u^1)^2 & -2u^1u^2 \\ -2u^1u^2 & r^2 - 2(u^2)^2 \end{pmatrix} , $$
determinantı da $\big( (r^2 - 2(u^1)^2)(r^2 - 2(u^2)^2) - 4(u^1u^2)^2 \big)/r^8 = (r^4 - 2r^4)/r^8 = -1/r^4$ eder.
:::

$\iota$ dönüşümü, birim çembere göre ters çevirmedir. @fig:smf-transition bunun kutupsal bir ızgaraya ne yaptığını gösteriyor. $0$ noktasından çıkan her ışın kendine gider, $r$ yarıçaplı çember $1/r$ yarıçaplı çembere gider ve birim çember sabit kalır. Jacobi determinantının işareti negatiftir: $\iota$ yönlendirmeyi tersine çevirir.

::: figure fig:smf-transition {fig=g4-smf-transition width=0.9}
İki stereografik haritanın $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$ geçiş dönüşümü. (a) Yarıçapları $0.5$, $1$ ve $2$ olan ve gölgeli bir dilimi bulunan kutupsal ızgara. (b) Görüntüsü: $0.5$ ve $2$ yarıçaplı çemberler yer değiştirir, ışınlar ve birim çember yerinde kalır, dilim birim çemberin dışına geçer.
:::

## Atlaslar

::: definition def:smf-atlas (Pürüzsüz atlas)
Bir topolojik $n$-manifold $M$ için **pürüzsüz atlas** (smooth atlas), tanım kümeleri $M$'yi örten ve ikişer ikişer pürüzsüz uyumlu olan $\mathcal{A} = \{ (U_\alpha, \varphi_\alpha) \}$ harita ailesidir.
:::

::: lean def:smf-atlas
:::

İki stereografik harita, @prop:smf-stereographic-transition gereğince $S^2$ için bir pürüzsüz atlas oluşturur. Bir uzayın birçok atlası vardır. @sec:smf-four-examples içindeki altı grafik haritası $S^2$ için ikinci bir pürüzsüz atlas oluşturur ve @sec:smf-examples bunun birinciyle aynı analizi verdiğini gösterir. “Aynı”nın ne demek olduğunu söylemek için, bir atlasla uyumlu bütün haritaları toplarız.

::: lemma lem:smf-compatible-pair (Bir atlasla uyumlu iki harita)
$\mathcal{A}$, $M$'nin bir pürüzsüz atlası olsun. $(U, \varphi)$ ve $(V, \psi)$, $M$'nin $\mathcal{A}$'daki her haritayla pürüzsüz uyumlu iki haritası olsun. O zaman $(U, \varphi)$ ve $(V, \psi)$ birbiriyle pürüzsüz uyumludur.
:::

::: proof
$\mathbf{x} \in \varphi(U \cap V)$ ve $p = \varphi^{-1}(\mathbf{x})$ olsun. $\mathcal{A}$'dan, $p \in W$ olacak şekilde bir $(W, \theta)$ haritası seçin. $\mathbf{x}$'i içeren $\varphi(U \cap V \cap W)$ açık kümesi üzerinde şu eşitlik vardır:
$$ \psi \circ \varphi^{-1} = (\psi \circ \theta^{-1}) \circ (\theta \circ \varphi^{-1}) . $$
Varsayım gereğince iki çarpan da pürüzsüzdür. Böylece $\psi \circ \varphi^{-1}$ tanım kümesinin her noktasının yakınında pürüzsüzdür ve pürüzsüzlük yerel bir özelliktir. Aynı akıl yürütme $\varphi$ ile $\psi$ yer değiştirerek uygulanırsa $\varphi \circ \psi^{-1}$'in pürüzsüz olduğu görülür.
:::

::: lean lem:smf-compatible-pair
:::

Uyumluluk genel olarak geçişken değildir: $\mathbb{R}$'nin $t \mapsto t^3$ ve $t \mapsto t$ haritalarının her biri, $(1, 2)$ açık kümesinin $t \mapsto t^3$ haritasıyla uyumludur ve birbirleriyle uyumlu değildir. Lemma, aradaki haritaların tanım kümelerinin $M$'yi örtmesini ister.

::: definition def:smf-maximal-atlas (Maksimal atlas)
$M$'nin bir pürüzsüz atlası $\mathcal{A}$, daha büyük bir pürüzsüz atlasın içinde yer almıyorsa **maksimal atlas** (maximal atlas) olur. O zaman $\mathcal{A}$'nın bütün haritalarıyla pürüzsüz uyumlu olan her harita zaten $\mathcal{A}$'dadır.
:::

::: lean def:smf-maximal-atlas
:::

::: theorem thm:smf-maximal-atlas (Her atlas bir maksimal atlasın içindedir) {lean="none: this library has not stated it yet"}
$\mathcal{A}$, bir topolojik manifold $M$'nin pürüzsüz bir atlası olsun.

1. $M$'nin $\mathcal{A}$'daki her haritayla pürüzsüz uyumlu bütün haritalarının oluşturduğu $\overline{\mathcal{A}}$ ailesi maksimal bir pürüzsüz atlastır. $\mathcal{A}$'yı içeren tek maksimal pürüzsüz atlas da budur.
2. İki pürüzsüz atlas $\mathcal{A}$ ve $\mathcal{B}$ ancak ve ancak $\mathcal{A} \cup \mathcal{B}$ bir pürüzsüz atlas ise aynı maksimal atlası verir.
:::

::: proof
1. $\mathcal{A}$'nın her haritası, atlas tanımı gereğince $\mathcal{A}$'nın öbür haritalarıyla uyumludur. Kendisiyle de uyumludur, çünkü kendisine geçiş dönüşümü birim dönüşümdür. Böylece $\mathcal{A} \subseteq \overline{\mathcal{A}}$ olur ve $\overline{\mathcal{A}}$'nın tanım kümeleri $M$'yi örter. $\overline{\mathcal{A}}$'nın herhangi iki haritası @lem:smf-compatible-pair ile birbiriyle uyumludur. Yani $\overline{\mathcal{A}}$ bir pürüzsüz atlastır.

Maksimaldir. $(U, \varphi)$, $\overline{\mathcal{A}}$'nın her haritasıyla uyumlu bir harita olsun. O zaman $\mathcal{A} \subseteq \overline{\mathcal{A}}$'nın her haritasıyla uyumludur, dolayısıyla $\overline{\mathcal{A}}$'dadır. Böyle tek atlas odur. $\mathcal{M}$, $\mathcal{A} \subseteq \mathcal{M}$ koşulunu sağlayan maksimal bir atlas olsun. $\mathcal{M}$'nin her haritası $\mathcal{A}$'nın her haritasıyla uyumludur, yani $\mathcal{M} \subseteq \overline{\mathcal{A}}$ olur. $\mathcal{M}$ maksimal ve $\overline{\mathcal{A}}$ bir atlas olduğundan $\mathcal{M} = \overline{\mathcal{A}}$ bulunur.

2. $\mathcal{A} \cup \mathcal{B}$ bir pürüzsüz atlas olsun. Onun maksimal atlası hem $\mathcal{A}$'yı hem $\mathcal{B}$'yi içerir, bu yüzden madde 1 gereğince $\overline{\mathcal{A}}$ ve $\overline{\mathcal{B}}$'ye eşittir. Tersine, $\overline{\mathcal{A}} = \overline{\mathcal{B}}$ olsun. O zaman $\mathcal{A} \cup \mathcal{B}$ bu tek atlasın içindedir, dolayısıyla haritaları ikişer ikişer uyumludur ve tanım kümeleri $M$'yi örter.
:::

::: definition def:smf-smooth-structure (Pürüzsüz yapı)
Bir topolojik manifold $M$ üzerinde **pürüzsüz yapı** (smooth structure), $M$'nin maksimal bir pürüzsüz atlasıdır.
:::

::: lean def:smf-smooth-structure
:::

::: definition def:smf-smooth-manifold (Pürüzsüz manifold)
$n$ boyutlu bir **pürüzsüz manifold** (smooth manifold), bir topolojik $n$-manifold $M$ ile $M$ üzerinde bir pürüzsüz yapıdan oluşur.
:::

::: lean def:smf-smooth-manifold
:::

::: definition def:smf-chart (Pürüzsüz harita)
$M$ bir pürüzsüz manifold olsun. $M$'nin pürüzsüz yapısında bulunan bir haritaya $M$'nin bir **pürüzsüz harita**sı (smooth chart) denir. $\varphi(U)$ kümesi $\mathbb{R}^n$'nin açık bir yuvarı olan bir $(U, \varphi)$ pürüzsüz haritasının $U$ tanım kümesine pürüzsüz koordinat yuvarı (smooth coordinate ball) denir.
:::

::: lean def:smf-chart
:::

Uygulamada maksimal bir atlası hiçbir zaman yazmayız. Fazlasıyla büyüktür: örneğin her pürüzsüz haritanın, tanım kümesinin her açık alt kümesine kısıtlamasını içerir. Biz bir pürüzsüz atlas veririz ve @thm:smf-maximal-atlas onu bir pürüzsüz yapı yapar. Böylece iki stereografik haritasıyla birlikte $S^2$ bir pürüzsüz manifolddur. “$S^2$'nin bir pürüzsüz haritası” dediğimizde bu ikisiyle uyumlu herhangi bir haritayı kastederiz. Bir pürüzsüz manifoldun her noktası bir pürüzsüz koordinat yuvarı içindedir, çünkü bir pürüzsüz haritayı $\varphi(U)$ içinde $\varphi(p)$ çevresindeki bir yuvara kısıtlayabiliriz.

Bundan sonra, başka türlü söylemedikçe manifold pürüzsüz manifold, bir manifoldun haritası da pürüzsüz harita demektir.

## Doğru üzerinde iki yapı

::: proposition prop:smf-cube-root ($t^3$ haritası) {lean="none: this library has not stated it yet"}
$\varphi(t) = t$ ve $\psi(t) = t^3$ dönüşümleri, $\mathbb{R}$'nin tanım kümesi $\mathbb{R}$ olan haritalarıdır. Her biri tek başına bir pürüzsüz atlastır ve ikisi pürüzsüz uyumlu değildir. Dolayısıyla $\mathbb{R}$ üzerinde iki farklı pürüzsüz yapı verirler.
:::

::: proof
$\psi$ dönüşümü, sürekli tersi $t \mapsto t^{1/3}$ olan, $\mathbb{R}$'den $\mathbb{R}$'ye sürekli ve birebir örten bir dönüşümdür, yani bir homeomorfizmadır ve $(\mathbb{R}, \psi)$ bir haritadır. Tek haritalı bir atlas pürüzsüz bir atlastır, çünkü bir haritanın kendisine geçiş dönüşümü birim dönüşümdür. $\varphi \circ \psi^{-1}(t) = t^{1/3}$ geçiş dönüşümünün $0$ noktasındaki fark bölümü $h^{1/3}/h = h^{-2/3}$'tür ve $h \to 0$ iken sınırlı değildir. Bu yüzden $0$ noktasında türevlenebilir değildir ve haritalar uyumlu değildir. @thm:smf-maximal-atlas gereğince iki maksimal atlas farklıdır.
:::

@fig:smf-cube-root iki geçiş dönüşümünü gösteriyor. Küpkökün $0$ noktasında düşey bir teğeti vardır. İki yapı farklı harita kümeleridir. Bölüm 2, $t \mapsto t^{1/3}$ dönüşümünün $\psi$ haritalı $\mathbb{R}$'den $\varphi$ haritalı $\mathbb{R}$'ye bir difeomorfizma olduğunu gösterir; yani iki manifold difeomorfizma farkıyla aynıdır.

::: figure fig:smf-cube-root {fig=g4-smf-cube-root width=0.8}
$\mathbb{R}$'nin $\varphi(t) = t$ ve $\psi(t) = t^3$ haritalarının geçiş dönüşümleri. (a) $\psi \circ \varphi^{-1}(t) = t^3$ pürüzsüzdür. (b) $\varphi \circ \psi^{-1}(t) = t^{1/3}$ dönüşümünün $0$ noktasında düşey bir teğeti vardır, bu yüzden pürüzsüz değildir.
:::

İki orijinli doğru aynı dersi başka bir biçimde verir.

::: proposition prop:smf-two-origins (İki orijinli doğrunun bir pürüzsüz atlası vardır) {lean="none: this library has not stated it yet"}
$L$, $0_i$ noktasını $0$'a, diğer her $x$ noktasını $x$'e götüren $\varphi_i \colon U_i \to \mathbb{R}$ haritalarıyla iki orijinli doğru olsun. İki harita bir pürüzsüz atlas oluşturur ve $L$ ikinci sayılabilirdir ve Hausdorff değildir.
:::

::: proof
$U_1 \cap U_2$ kesişimi, iki orijin çıkarılmış $L$'dir ve $\varphi_1(U_1 \cap U_2) = \mathbb{R} \setminus \{ 0 \}$ olur. $\varphi_2 \circ \varphi_1^{-1}$ geçiş dönüşümü $\mathbb{R} \setminus \{ 0 \}$'nin birim dönüşümüdür ve pürüzsüzdür. Diğer iki iddia @prop:spq-two-origins ve @sec:smf-charts içindeki açıklamalardır.
:::

Demek ki pürüzsüz geçiş dönüşümleri bir uzayı Hausdorff yapmaz. Bir pürüzsüz manifoldun tanımının bir topolojik manifoldla başlamasının nedeni budur.

## Harita lemması

Çoğu zaman elimizde doğal koordinat dönüşümleri olan bir küme vardır ve henüz bir topoloji yoktur. Sonraki teorem topolojiyi ve pürüzsüz yapıyı tek adımda kurar. @sec:smf-projective bunu Grassmann manifoldları için kullanır.

::: theorem thm:smf-chart-lemma (Pürüzsüz manifold harita lemması) {lean="none: this library has not stated it yet"}
$M$ bir küme, $\{ U_\alpha \}$ de $M$'nin alt kümelerinden oluşan ve $\varphi_\alpha \colon U_\alpha \to \mathbb{R}^n$ dönüşümleri olan bir aile olsun. Şunlar sağlansın:

1. her $\varphi_\alpha$ birebir olsun ve $\varphi_\alpha(U_\alpha)$, $\mathbb{R}^n$ içinde açık olsun;
2. her $\alpha$ ve $\beta$ için $\varphi_\alpha(U_\alpha \cap U_\beta)$ kümesi $\mathbb{R}^n$ içinde açık olsun;
3. $U_\alpha \cap U_\beta \ne \emptyset$ olduğunda $\varphi_\beta \circ \varphi_\alpha^{-1} \colon \varphi_\alpha(U_\alpha \cap U_\beta) \to \varphi_\beta(U_\alpha \cap U_\beta)$ dönüşümü pürüzsüz olsun;
4. $U_\alpha$ kümelerinden sayılabilir tanesi $M$'yi örtsün;
5. $M$ içindeki her $p \ne q$ için, ya $p$ ile $q$'yu birlikte içeren bir $U_\alpha$ olsun ya da ayrık $U_\alpha \ni p$ ve $U_\beta \ni q$ kümeleri olsun.

O zaman $M$ üzerinde, her $U_\alpha$'nın açık ve her $\varphi_\alpha$'nın görüntüsü üzerine bir homeomorfizma olduğu tek bir topoloji vardır. Bu topolojiyle $M$ bir topolojik $n$-manifolddur ve $\{ (U_\alpha, \varphi_\alpha) \}$, $M$'nin bir pürüzsüz atlasıdır.
:::

::: proof
$\mathcal{B}$, $V$ kümesi $\mathbb{R}^n$ içinde açık olmak üzere $\varphi_\alpha^{-1}(V)$ kümelerinin ailesi olsun. $\mathcal{B}$'nin bir topolojinin tabanı olduğunu gösteriyoruz. Kümeleri $M$'yi örter, çünkü $U_\alpha = \varphi_\alpha^{-1}(\varphi_\alpha(U_\alpha))$ kümeleri örter. Kümelerinden ikisi için şu eşitlik vardır:
$$ \varphi_\alpha^{-1}(V) \cap \varphi_\beta^{-1}(W) = \varphi_\alpha^{-1}\Big( V \cap (\varphi_\beta \circ \varphi_\alpha^{-1})^{-1}(W) \Big) , $$
burada $\varphi_\beta \circ \varphi_\alpha^{-1}$, koşul 3'teki, $\varphi_\alpha(U_\alpha \cap U_\beta)$ üzerindeki dönüşümdür. Bu dönüşüm, koşul 2 ve 3 gereğince açık bir küme üzerinde süreklidir, bu yüzden $W$'nin ters görüntüsü $\mathbb{R}^n$ içinde açıktır. Böylece kesişim $\mathcal{B}$'dedir ve $\mathcal{B}$ bir tabandır.

Bu topolojide her $U_\alpha$ açıktır. $\varphi_\alpha$ dönüşümü $U_\alpha$ üzerinde süreklidir, çünkü $\varphi_\alpha^{-1}(V)$ bir taban kümesidir. Açıktır, çünkü yukarıdaki formül $V = \varphi_\alpha(U_\alpha)$ ile $\varphi_\alpha$'nın $U_\alpha \cap \varphi_\beta^{-1}(W)$ kümesini açık bir kümenin üzerine götürdüğünü gösterir. Yani $\varphi_\alpha$, açık görüntüsü üzerine bir homeomorfizmadır. Bu iki özelliği taşıyan herhangi bir topolojide $\mathcal{B}$'nin her kümesi açıktır ve her açık küme $O$, $\mathcal{B}$'de bulunan $O \cap U_\alpha = \varphi_\alpha^{-1}(\varphi_\alpha(O \cap U_\alpha))$ kümelerinin birleşimidir. Böylece topoloji tektir.

Manifold koşullarını kontrol etmek kalıyor. $M$, haritalar sayesinde yerel Öklidyendir. Hausdorff'tur: aynı $U_\alpha$ kümesindeki iki noktanın, $\mathbb{R}^n$'nin açık bir kümesine homeomorf olan $U_\alpha$ içinde ayrık komşulukları vardır ve ayrık $U_\alpha$ ile $U_\beta$ kümelerinin iki noktası bu kümelerle ayrılır. İkinci sayılabilirdir: $\mathbb{R}^n$'nin açık bir kümesine homeomorf bir uzay olarak her $U_\alpha$'nın sayılabilir bir tabanı vardır ve sayılabilir çoklukta $U_\alpha$ $M$'yi örter. Son olarak, haritalar koşul 3 gereğince pürüzsüz uyumludur.
:::

İki orijinli doğruda $0_1$ ve $0_2$ noktaları için koşul 5 bozulur.

## Bir atlası bilgisayarla test etmek

Bir atlasın bilgisayarla yapılan testi, bir haritadaki yanlış işaret ya da yanlış tanım kümesi gibi hataları çabuk bulur. `examples/G4/atlas` paketi, $S^2$'nin bir haritasını dört fonksiyonla betimler: tanım kümesinin noktaları için bir test, $\varphi$ dönüşümü, $\varphi^{-1}$ tersi ve görüntüsünün noktaları için bir test.

::: algorithm alg:smf-transition (Bir atlasın geçiş dönüşümlerini test etmek)
Girdi: $S^2$'nin iki haritası $(U, \varphi)$ ve $(V, \psi)$, bir $[-L, L]^2$ karesi, bir $n$ ızgara boyutu ve bir $m > 0$ payı.

1. $[-L, L]^2$ içindeki $n \times n$ ızgaranın her $\mathbf{u}$ noktası için $\mathbf{u}$ ile ondan $m$ uzaklıktaki sekiz noktanın $\varphi(U \cap V)$ içinde olup olmadığını test edin. Değilse sonraki noktaya geçin.
2. $p = \varphi^{-1}(\mathbf{u})$ değerini hesaplayın ve $\lVert \varphi(p) - \mathbf{u} \rVert$ değerini kaydedin.
3. $\psi \circ \varphi^{-1}$ dönüşümünün $\mathbf{u}$ noktasındaki Jacobi matrisini, $h = 10^{-6}$ adımlı merkezî farklarla hesaplayın ve determinantının mutlak değerini kaydedin.
4. Test edilen nokta sayısını, 2. adımın en büyük hatasını ve 3. adımın en küçük determinantını döndürün.
:::

```go file=examples/G4/atlas/atlas.go region=transition
// Transition returns the transition map from chart a to chart b, u -> b.Phi(a.Inv(u)), and reports whether u lies
// in the image under a of the overlap of the two domains.
func Transition(a, b Chart, u Vec2) (Vec2, bool) {
    if !a.Image(u) {
        return Vec2{}, false
    }
    p := a.Inv(u)
    if !a.In(p) || !b.In(p) {
        return Vec2{}, false
    }
    return b.Phi(p), true
}

// Jacobian returns the 2 by 2 Jacobian matrix of the transition from a to b at u, by central differences with the
// step h, and its determinant.
func Jacobian(a, b Chart, u Vec2, h float64) (j [2][2]float64, det float64) {
    for c := 0; c < 2; c++ {
        up, um := u, u
        up[c] += h
        um[c] -= h
        fp, _ := Transition(a, b, up)
        fm, _ := Transition(a, b, um)
        for r := 0; r < 2; r++ {
            j[r][c] = (fp[r] - fm[r]) / (2 * h)
        }
    }
    return j, j[0][0]*j[1][1] - j[0][1]*j[1][0]
}

// Report is the result of a test of one transition map.
type Report struct {
    From, To   string
    Samples    int     // the sample points that lie in the overlap
    MaxRoundup float64 // the largest |a.Phi(a.Inv(u)) - u|
    MinAbsDet  float64 // the smallest |det| of the Jacobian at the samples
}

// Check evaluates the transition map from a to b at the n by n points of the grid [-L, L]^2 that lie in the image of
// the overlap, at a distance at least margin from the edge of that image. It checks that a.Inv is a right inverse of
// a.Phi there, and records the smallest |det| of the Jacobian of the transition map.
func Check(a, b Chart, n int, L, margin float64) Report {
    rep := Report{From: a.Name, To: b.Name, MinAbsDet: math.Inf(1)}
    for i := 0; i < n; i++ {
        for k := 0; k < n; k++ {
            u := Vec2{-L + 2*L*(float64(i)+0.5)/float64(n), -L + 2*L*(float64(k)+0.5)/float64(n)}
            if !inside(a, b, u, margin) {
                continue
            }
            rep.Samples++
            back := a.Phi(a.Inv(u))
            rep.MaxRoundup = math.Max(rep.MaxRoundup, math.Hypot(back[0]-u[0], back[1]-u[1]))
            _, det := Jacobian(a, b, u, 1e-6)
            rep.MinAbsDet = math.Min(rep.MinAbsDet, math.Abs(det))
        }
    }
    return rep
}

// inside reports whether the disc of radius margin about u lies in the image of the overlap, tested at its centre
// and eight points of its edge.
func inside(a, b Chart, u Vec2, margin float64) bool {
    if _, ok := Transition(a, b, u); !ok {
        return false
    }
    for k := 0; k < 8; k++ {
        t := float64(k) * math.Pi / 4
        if _, ok := Transition(a, b, Vec2{u[0] + margin*math.Cos(t), u[1] + margin*math.Sin(t)}); !ok {
            return false
        }
    }
    return true
}
```

İki stereografik harita için test, 1000 rastgele noktada @prop:smf-stereographic-transition ile uyuşur. Tablo Jacobi matrislerinden dördünü veriyor. Her biri bir yansımanın katıdır, çünkü $\iota$ açıları korur ve yönlendirmeyi tersine çevirir.

| $\mathbf{u}$ | $\varphi_S \circ \varphi_N^{-1}$ dönüşümünün Jacobi matrisi | determinant |
| --- | --- | --- |
| $(1, 0)$ | $\begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}$ | $-1$ |
| $(2, 0)$ | $\begin{pmatrix} -1/4 & 0 \\ 0 & 1/4 \end{pmatrix}$ | $-1/16$ |
| $(1, 1)$ | $\begin{pmatrix} 0 & -1/2 \\ -1/2 & 0 \end{pmatrix}$ | $-1/4$ |
| $(1/2, 0)$ | $\begin{pmatrix} -4 & 0 \\ 0 & 4 \end{pmatrix}$ | $-16$ |

Küçük bir determinant, bir geçiş dönüşümünün difeomorfizma olmayabileceği bir noktayı haber verir. Izgara noktalarında yapılan bir test pürüzsüzlüğü ispatlayamaz, çünkü bir ızgara, $t^{1/3}$ gibi bir dönüşümün tek kötü noktasını gözden kaçırabilir.

::: check chk:smf-atlases
1. $\varphi_S \circ \varphi_N^{-1}$ geçiş dönüşümünü $\mathbf{u} = (3, 4)$ noktasında ve orada Jacobi determinantını bulun.
2. $\psi(t) = t^3 + t$ haritası, $\mathbb{R}$'nin birim haritasıyla pürüzsüz uyumlu mudur?
3. $\mathcal{A}$, $\mathbb{R}$'nin $\{ (\mathbb{R}, t \mapsto t) \}$ atlası olsun. $(0, \infty) \to \mathbb{R}$, $t \mapsto \log t$ haritası, $\mathcal{A}$'nın maksimal atlasında mıdır?
:::
