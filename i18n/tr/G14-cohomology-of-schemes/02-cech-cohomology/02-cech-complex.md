---
title: "Čech kompleksi"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/02-cech-complex.md
source_hash: "997b558a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sıralı kompleks

$X$ bir topolojik uzay ve $\mathfrak{U} = (U_i)_{i \in I}$, $I$ indis kümesi tam sıralı olan bir açık örtü olsun. $U_{i_0 \dots i_p} = U_{i_0} \cap \dots \cap U_{i_p}$ yazarız. A10, değişmeli grupların bir $\mathcal{G}$ ön demetinin $\check{C}^\bullet(\mathfrak{U}, \mathcal{G})$ Čech kompleksini tanımladı. Bir $c \in \check{C}^p(\mathfrak{U}, \mathcal{G})$ kozinciri, her $i_0 < \dots < i_p$ artan dizisi için bir tane olmak üzere, $c_{i_0 \dots i_p} \in \mathcal{G}(U_{i_0 \dots i_p})$ elemanlarının bir ailesidir ve
$$ (dc)_{i_0 \dots i_{p+1}} = \sum_{k=0}^{p+1} (-1)^k \, c_{i_0 \dots \widehat{i_k} \dots i_{p+1}} , $$ {#eq:cech-d}
şeklindedir; burada her terim $U_{i_0 \dots i_{p+1}}$'e kısıtlanır. $\mathfrak{U}$ sonsuz ise aile, çarpımın herhangi bir elemanıdır. Boş uzayın $I = \varnothing$ olan açık örtüsü vardır ve bunun kompleksi $0$'dır.

::: definition def:cech-cohomology (Čech kohomolojisi) {lean="none: Mathlib has the complex as CategoryTheory.cechComplexFunctor, and the definition is left to a later pass"}
$\mathfrak{U}$'nun $\mathcal{G}$'de değerli **Čech kohomolojisi** (Čech cohomology) $\check{H}^p(\mathfrak{U}, \mathcal{G}) = H^p(\check{C}^\bullet(\mathfrak{U}, \mathcal{G}))$'dir.
:::

$U_1, U_2, U_3$ gibi üç küme için komplekste her küme, her ikili ve üçlü için birer terim vardır (@fig:cech-nerve):
$$ \prod_i \mathcal{G}(U_i) \to \mathcal{G}(U_{12}) \times \mathcal{G}(U_{13}) \times \mathcal{G}(U_{23}) \to \mathcal{G}(U_{123}) , \qquad (dc)_{ij} = c_j - c_i , \qquad (dc)_{123} = c_{23} - c_{13} + c_{12} . $$ {#eq:cech-three}

::: figure fig:cech-nerve {fig=g14-cech-nerve width=0.95}
Solda: kesişimleriyle birlikte üç açık küme. Sağda: bunlara ait üçgen. Bir köşe bir $U_i$ kümesi, bir kenar bir $U_{ij}$ kesişimidir ve üçgen $U_{123}$'tür. Derecesi $0$, $1$ ya da $2$ olan bir kozincir her köşeye, her kenara ya da üçgene bir kesit koyar.
:::

::: example ex:cech-three-pieces (Orijini çıkarılmış uzay)
$X = \mathbb{A}^3_k \setminus \{0\}$, $x_1, x_2, x_3$ koordinatlarıyla ve $U_i = D(x_i)$ kümelerinden oluşan açık örtüyle verilsin. $U_{i_0 \dots i_p}$ üzerindeki fonksiyonlar, negatif bir üssün yalnızca $i_0, \dots, i_p$ yerlerinde bulunduğu $x_1^{a_1}x_2^{a_2}x_3^{a_3}$ tek terimlilerinin kombinasyonlarıdır. $d$ dönüşümleri tek terimliyi korur. Demek ki kompleks, her $(a_1, a_2, a_3) \in \mathbb{Z}^3$ için bir tane olmak üzere, küçük komplekslerin direkt toplamıdır. Bu küçük kompleks yalnızca üssün negatif olduğu yerlerin $N$ kümesine bağlıdır, çünkü $i_0 < \dots < i_p$'nin terimi $N \subseteq \{i_0, \dots, i_p\}$ ise $k$, değilse $0$'dır.

| $N$ | $0, 1, 2$ derecelerindeki boyutlar | kohomoloji |
| --- | --- | --- |
| hiçbir yer | $3 \to 3 \to 1$ | $0$ derecesinde $k$ |
| bir yer | $1 \to 2 \to 1$ | $0$ |
| iki yer | $0 \to 1 \to 1$ | $0$ |
| üç yerin hepsi | $0 \to 0 \to 1$ | $2$ derecesinde $k$ |

$N = \{1\}$ için dönüşümler $c_1 \mapsto (c_{12}, c_{13}) = (-c_1, -c_1)$ ve $(c_{12}, c_{13}) \mapsto c_{12} - c_{13}$'tür ve bu tamdır. Öteki satırlar benzerdir. Demek ki $\check{H}^0 = k[x_1, x_2, x_3]$ ve $\check{H}^1 = 0$'dır; $\check{H}^2$'nin tabanı ise $a, b, c \geq 1$ olan $x_1^{-a}x_2^{-b}x_3^{-c}$'lerdir.
:::

## Bütün sıralar birden

$I$'nın sırası bir seçimdir ve indis kümeleri arasındaki bir dönüşüm onu korumak zorunda değildir. Bu yüzden artan olmayan dizileri de kullanırız.

::: definition def:cech-alternating (Geniş kompleks ve alterne kozincirler) {lean="none: the definition is left to a later pass, with the results that use it"}
*Geniş Čech kompleksi* (full Čech complex) $\check{C}_{\mathrm{full}}^\bullet(\mathfrak{U}, \mathcal{G})$'nin terimleri, bütün $(i_0, \dots, i_p) \in I^{p+1}$ dizileri üzerinden $\prod \mathcal{G}(U_{i_0 \dots i_p})$'dir ve diferansiyeli @eq:cech-d ile verilir. Geniş kompleksin bir $c$ kozinciri, şu koşulları sağlıyorsa bir **alterne kozincir**dir (alternating cochain):

1. indislerden ikisi eşit olduğunda $c_{i_0 \dots i_p} = 0$'dır;
2. komşu iki indisin yerini değiştirdiğimizde $c$ işaret değiştirir.

Derecesi $p$ olan alterne kozincirler $\check{C}_{\mathrm{alt}}^p(\mathfrak{U}, \mathcal{G})$ grubunu oluşturur.
:::

$2$ tersinir ise 2. koşul 1. koşulu gerektirir. Karakteristik $2$'de gerektirmez, dolayısıyla ikisine de ihtiyacımız vardır.

Diziler üzerine bir lemma üç kompleksi karşılaştırır. Onu inceltmeler ve çarpımlar için yeniden kullanırız.

$L_p(I)$, $I^{p+1}$ üzerindeki serbest değişmeli grup olsun. $p \geq 1$ için $\partial(i_0, \dots, i_p) = \sum_k (-1)^k (i_0, \dots, \widehat{i_k}, \dots, i_p)$ ve $\varepsilon : L_0(I) \to \mathbb{Z}$ katsayıların toplamı olsun. O zaman $\partial\partial = 0$ ve $\varepsilon\partial = 0$'dır. $\mathfrak{V} = (V_j)_{j \in J}$, $X$'in ikinci bir açık örtüsü olsun ve her $j \in J$ için, bütün $i \in S(j)$'ler için $V_j \subseteq U_i$ olan boş olmayan bir $S(j) \subseteq I$ kümesi verilmiş olsun. Bir $\varphi : L_p(J) \to L_q(I)$ homomorfizması için $\varphi(j_0, \dots, j_p)$ yalnızca girdileri $S(j_0) \cup \dots \cup S(j_p)$'de olan dizileri içeriyorsa $\varphi$, *$S$ tarafından taşınır* deriz. O zaman $\varphi^\ast : \check{C}_{\mathrm{full}}^q(\mathfrak{U}, \mathcal{G}) \to \check{C}_{\mathrm{full}}^p(\mathfrak{V}, \mathcal{G})$'yi şöyle tanımlarız:
$$ (\varphi^\ast c)_{j_0 \dots j_p} = \sum_s n_s \, c_s |_{V_{j_0 \dots j_p}} \qquad \text{burada } \varphi(j_0, \dots, j_p) = \sum_s n_s \, s . $$ {#eq:cech-carried}
Geçen her $s$ dizisi için $V_{j_0 \dots j_p} \subseteq U_s$ olduğundan kısıtlama anlamlıdır. $\mathfrak{V} = \mathfrak{U}$ ve $S(i) = \{i\}$ için $\partial^\ast = d$'dir.

::: lemma lem:cech-carried (Taşınan iki dönüşüm homotoptur) {lean="none: the statement is left to a later pass, with the results that use it"}
Bütün $p \geq 0$ için $\varphi, \psi : L_p(J) \to L_p(I)$, $S$ tarafından taşınsın ve $\partial$ ile değişmeli olsun. $L_0(J)$ üzerinde $\varepsilon\varphi = \varepsilon\psi$ olsun. O zaman $\varphi^\ast$ ve $\psi^\ast$, $\check{C}_{\mathrm{full}}^\bullet(\mathfrak{U}, \mathcal{G}) \to \check{C}_{\mathrm{full}}^\bullet(\mathfrak{V}, \mathcal{G})$ kompleks dönüşümleridir, homotopturlar ve homotopi $\mathcal{G}$'de doğaldır.
:::

::: proof
$\varphi \mapsto \varphi^\ast$ kuralı toplamsaldır ve bileşkelerin sırasını tersine çevirir. Demek ki $\varphi^\ast d = d\varphi^\ast$, $\varphi\partial = \partial\varphi$'den çıkar. $S$ tarafından taşınan ve $h_{-1} = 0$ olmak üzere $\partial h_p + h_{p-1}\partial = \varphi - \psi$ olan $h_p : L_p(J) \to L_{p+1}(I)$ homomorfizmaları kuruyoruz. O zaman $dh^\ast + h^\ast d = \varphi^\ast - \psi^\ast$'dir.

$a \in I$ için $a \cdot (i_0, \dots, i_p) = (a, i_0, \dots, i_p)$ olsun ve bunu bir $L_p(I) \to L_{p+1}(I)$ homomorfizmasına genişletelim. $\partial$'nın tanımından şunu elde ederiz:
$$ \partial(a \cdot z) = z - a \cdot \partial z \ \text{ şunlar için: } z \in L_p(I), \ p \geq 1 , \qquad \partial(a \cdot z) = z - \varepsilon(z)(a) \ \text{ şunlar için: } z \in L_0(I) . $$ {#eq:cech-cone}
Her $j$ için $a(j) \in S(j)$ seçin ve $h_0, \dots, h_{p-1}$'in var olduğunu varsayın. Bir $\mathbf{j} = (j_0, \dots, j_p)$ taban elemanı için $z = (\varphi - \psi - h_{p-1}\partial)(\mathbf{j})$ ve $h_p(\mathbf{j}) = a(j_0) \cdot z$ koyun. Bu, $S$ tarafından taşınır. $p = 0$ için $\varepsilon(z) = 0$'dır, dolayısıyla $\partial h_0(\mathbf{j}) = z$'dir. $p \geq 1$ için $h_{p-1}$ üzerindeki koşul şunu verir:
$$ \partial z = (\varphi - \psi)(\partial\mathbf{j}) - \partial h_{p-1}(\partial\mathbf{j}) = h_{p-2}(\partial\partial\mathbf{j}) = 0 . $$
Demek ki @eq:cech-cone gereğince $\partial h_p(\mathbf{j}) = z$'dir ve bu, $h_p$ üzerindeki koşuldur.
:::

::: proposition prop:cech-alternating (Üç kompleks, bir kohomoloji) {lean="none: the statement uses alternating cochains, which this library has not stated yet"}

1. Alterne kozincirler geniş kompleksin bir alt kompleksini oluşturur. Artan dizilere kısıtlama, komplekslerin bir $\check{C}_{\mathrm{alt}}^\bullet(\mathfrak{U}, \mathcal{G}) \to \check{C}^\bullet(\mathfrak{U}, \mathcal{G})$ izomorfizmasıdır.
2. $\check{C}_{\mathrm{alt}}^\bullet(\mathfrak{U}, \mathcal{G}) \to \check{C}_{\mathrm{full}}^\bullet(\mathfrak{U}, \mathcal{G})$ içermesi bir homotopi denkliğidir. Artan dizilere $\check{C}_{\mathrm{full}}^\bullet(\mathfrak{U}, \mathcal{G}) \to \check{C}^\bullet(\mathfrak{U}, \mathcal{G})$ kısıtlaması da öyledir.

Özel olarak $\check{H}^p(\mathfrak{U}, \mathcal{G})$ grupları $I$'nın sırasına bağlı değildir.
:::

::: proof
*Madde 1.* $c$ alterne olsun ve $(i_0, \dots, i_{p+1})$'in iki indisi eşit olsun: $a < b$ olmak üzere $i_a = i_b$. @eq:cech-d içinde $k \neq a, b$ olan terimler $0$'dır. $i_a$'nın ve $i_b$'nin atıldığı iki dizi, bir girdinin $b - a - 1$ komşunun üzerinden taşınması kadar farklıdır. Demek ki iki terimin toplamı, $u = c_{i_0 \dots \widehat{i_b} \dots i_{p+1}}$ olmak üzere $(-1)^a(-1)^{b-a-1}u + (-1)^bu = 0$'dır. Şimdi $m$ ve $m + 1$ yerlerindeki komşuların yerini değiştirin. $k \neq m, m + 1$ olan terimler işaret değiştirir. $k = m$ ve $k = m + 1$ olan terimler yer değiştirir ve $(-1)^m$ ile $(-1)^{m+1}$ işaretleri zıttır. Demek ki $dc$ alternedir. Bir alterne kozincir, artan diziler üzerindeki değerleriyle belirlenir. Bu değerler herhangi değerler olabilir, çünkü eşit girdileri olmayan bir diziyi tam olarak bir permütasyonla sıralarız ve onun işaretini kullanırız.

*Madde 2.* $\sigma : L_p(I) \to L_p(I)$, eşit iki girdisi olan bir diziyi $0$'a, başka her diziyi ise sıralanmış dizi ile sıralayan permütasyonun işaretinin çarpımına göndersin. Bu, $S(i) = \{i\}$ tarafından taşınır ve $\varepsilon\sigma = \varepsilon$'dur. Tanım gereği $\sigma^\ast$, artan dizilere kısıtlamanın ardından 1. maddedeki izomorfizmanın tersinin uygulanmasıdır. Buradan bütün açık örtüler ve ön demetler için $\sigma^\ast d = d\sigma^\ast$ çıkar. Bütün $U_i$'leri bir noktaya eşit ve $\mathcal{G}$'yi değeri $\mathbb{Z}$ olan ön demet alın. O zaman kozincirler bütün $L_p(I) \to \mathbb{Z}$ homomorfizmalarıdır, dolayısıyla $\partial\sigma = \sigma\partial$'dır. @lem:cech-carried gereğince $\sigma^\ast$ dönüşümü birim dönüşüme homotoptur. Görüntüsü alterne kozincirlerin içindedir ve onların üzerinde birim dönüşümdür. Demek ki içerme ile $\sigma^\ast$, homotopi farkıyla birbirinin tersidir. Son iddia 1. maddeyle birlikte çıkar.
:::

Bundan sonra $\check{H}^p(\mathfrak{U}, \mathcal{G})$'deki bir sınıf, üç kompleksten herhangi birinin bir koçevrimiyle verilebilir.

## Daha ince açık örtüler

Bir $\mathfrak{V} = (V_j)_{j \in J}$ açık örtüsü için, her $j$ iken $V_j \subseteq U_{\lambda(j)}$ olan bir $\lambda : J \to I$ dönüşümü varsa $\mathfrak{V}$, $\mathfrak{U}$'nun bir *inceltmesidir*. Bu, şu kompleks dönüşümünü verir:
$$ \lambda^\ast : \check{C}_{\mathrm{full}}^\bullet(\mathfrak{U}, \mathcal{G}) \to \check{C}_{\mathrm{full}}^\bullet(\mathfrak{V}, \mathcal{G}) , \qquad (\lambda^\ast c)_{j_0 \dots j_p} = c_{\lambda(j_0) \dots \lambda(j_p)} |_{V_{j_0 \dots j_p}} , $$ {#eq:cech-refine}
ve bu dönüşüm alterne kozincirleri alterne kozincirlere gönderir.

::: proposition prop:cech-refinement (İnceltme) {lean="none: the statement is left to a later pass, with the results that use it"}
$\lambda$'nın indüklediği $\check{H}^p(\mathfrak{U}, \mathcal{G}) \to \check{H}^p(\mathfrak{V}, \mathcal{G})$ dönüşümü $\lambda$'nın seçimine bağlı değildir. İki açık örtünün her biri ötekinin bir inceltmesi ise dönüşüm bir izomorfizmadır.
:::

::: proof
$\mu$ ikinci bir seçim olsun ve $S(j) = \{\lambda(j), \mu(j)\}$ koyun. $(j_0, \dots, j_p) \mapsto (\lambda(j_0), \dots, \lambda(j_p))$ homomorfizmaları ve $\mu$ ile yazılan aynı homomorfizmalar @lem:cech-carried lemmasının hipotezlerini sağlar. Demek ki $\lambda^\ast$ ve $\mu^\ast$ homotoptur. $\mathfrak{U}$ da $\mathfrak{V}$'nin bir inceltmesi ise iki dönüşümün bileşkeleri, $\mathfrak{U}$'nun $\mathfrak{U}$ ile ve $\mathfrak{V}$'nin $\mathfrak{V}$ ile inceltmelerine aittir. Orada birim dönüşümü seçebiliriz.
:::

## Demetlerin kompleksi

Şimdi $\mathcal{F}$, $X$ üzerinde bir değişmeli grup demeti olsun. $V \subseteq X$ açık kümesi için $\mathfrak{U} \cap V$, $V$'nin $U_i \cap V$ kümelerinden oluşan açık örtüsüdür. $\check{C}^p(\mathfrak{U} \cap V, \mathcal{F})$ grupları, bir $\check{\mathcal{C}}^p(\mathfrak{U}, \mathcal{F})$ demetinin $V$ üzerindeki kesitleridir. Bu demet, $j : U_{i_0 \dots i_p} \to X$ içermeleri altındaki $j_\ast(\mathcal{F}|_{U_{i_0 \dots i_p}})$ direkt görüntülerinin çarpımıdır.

::: lemma lem:cech-resolution (Čech çözülümü) {lean="none: the statement uses the complex of sheaves of a cover, which this library has not stated yet"}
Demetlerin şu dizisi tamdır:
$$ 0 \to \mathcal{F} \to \check{\mathcal{C}}^0(\mathfrak{U}, \mathcal{F}) \to \check{\mathcal{C}}^1(\mathfrak{U}, \mathcal{F}) \to \cdots $$ {#eq:cech-resolution}
Daha kesin olarak, $V$ bir $U_j$'nin içinde bulunan bir açık küme olsun. O zaman $V$ üzerindeki kesitlerin kompleksi $0$'a homotoptur.
:::

::: proof
Homotopi, @thm:grss-cech teoreminin ispatındakidir. Alterne kozincirler kullanıyoruz. $p \geq 1$ ve $V$ üzerinde derecesi $p$ olan bir $c$ kozinciri için $(hc)_{i_0 \dots i_{p-1}} = c_{j i_0 \dots i_{p-1}}$ koyun. $V \subseteq U_j$ olduğundan bu, $V \cap U_{i_0 \dots i_{p-1}}$ üzerinde bir kesittir. $p = 0$ için $hc = c_j \in \mathcal{F}(V)$ olsun. $hc$ kozinciri alternedir ve
$$ (hdc)_{i_0 \dots i_p} = (dc)_{j i_0 \dots i_p} = c_{i_0 \dots i_p} - \sum_{k=0}^{p} (-1)^k c_{j i_0 \dots \widehat{i_k} \dots i_p} = c_{i_0 \dots i_p} - (dhc)_{i_0 \dots i_p} . $$ {#eq:cech-homotopy}
$p = 0$ için toplam $c_j$'dir, yani $hc$'nin $\check{C}^0$'daki görüntüsüdür. Demek ki bütün $p \geq 0$ derecelerinde $hd + dh = 1$'dir ve $s \in \mathcal{F}(V)$ için $(s|_{V \cap U_i})_i$ ailesinin $h$ altındaki görüntüsü $s$'dir. Bir $U_j$'nin içinde bulunan $V$ kümeleri topolojinin bir tabanıdır, dolayısıyla demetlerin dizisi tamdır.
:::

## Čech sınıflarından kohomoloji sınıflarına

$\mathcal{F} \to \mathcal{C}^\bullet(\mathcal{F})$ Godement çözülümü olsun. $H^i(\Gamma(X, \mathcal{C}^\bullet(\mathcal{F})))$ grupları @prop:shfc-godement gereğince bir tam delta funktörüdür ve $i > 0$ ve $\mathcal{F}$ injektif iken $0$'dır. Demek ki @cor:drvf-universal gereğince bunlar, bağlantı dönüşümleriyle birlikte $H^i(X, \mathcal{F})$ gruplarıdır. Bu bölümde hep bu çözülümle hesap yapıyoruz. $K^{p,q} = \check{C}^p(\mathfrak{U}, \mathcal{C}^q(\mathcal{F}))$ çift kompleksini ve şu iki kompleks dönüşümünü ele alın:
$$ \check{C}^\bullet(\mathfrak{U}, \mathcal{F}) \xrightarrow{\ \alpha\ } \operatorname{Tot}(K) \xleftarrow{\ \beta\ } \Gamma(X, \mathcal{C}^\bullet(\mathcal{F})) . $$ {#eq:cech-map}
$\alpha$ dönüşümü $\mathcal{F} \to \mathcal{C}^0(\mathcal{F})$'den gelir. $\beta$ dönüşümü bir kesiti, kısıtlamalarının $K^{0,q}$'daki ailesine gönderir. Her $\mathcal{C}^q(\mathcal{F})$ gevşektir, dolayısıyla @thm:grss-cech teoreminin 1. maddesi gereğince $K^{\bullet,q}$ satırının yalnızca $0$ derecesinde kohomolojisi vardır ve bu $\Gamma(X, \mathcal{C}^q(\mathcal{F}))$'dir. @cor:chcx-rows-qis gereğince $\beta$ bir kuazi izomorfizmadır. Böylece şu *karşılaştırma dönüşümünü* elde ederiz:
$$ \kappa^i = H^i(\beta)^{-1} H^i(\alpha) : \check{H}^i(\mathfrak{U}, \mathcal{F}) \to H^i(X, \mathcal{F}) . $$ {#eq:cech-kappa}

::: proposition prop:cech-map (Karşılaştırma dönüşümünün kuralları) {lean="none: the statement uses the comparison of Čech cohomology with sheaf cohomology, which Mathlib does not have"}

1. $\kappa^0$ dönüşümü $\Gamma(X, \mathcal{F})$'nin birim dönüşümüdür. Bütün $\kappa^i$'ler $\mathcal{F}$'de doğaldır. $\mathcal{F}$ bir $\mathcal{O}_X$ halka demeti üzerinde bir modül ise $\Gamma(X, \mathcal{O}_X)$ üzerinde doğrusaldırlar.
2. Geniş kompleks aynı dönüşümü verir. $\mathfrak{V}$, $\lambda$ ile $\mathfrak{U}$'nun bir inceltmesi ise $\kappa_{\mathfrak{V}}\lambda^\ast = \kappa_{\mathfrak{U}}$'dur. $X$ için ve, $\mathfrak{U} \cap W$ açık örtüsüyle, bir $W$ açık alt kümesi için $\kappa$ dönüşümleri $W$'ye kısıtlamalarla değişmelidir.
3. $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$, bütün $U_{i_0 \dots i_p}$'ler üzerindeki kesitleri de tam diziler oluşturan bir demet tam dizisi olsun. O zaman $0 \to \check{C}^\bullet(\mathfrak{U}, \mathcal{F}') \to \check{C}^\bullet(\mathfrak{U}, \mathcal{F}) \to \check{C}^\bullet(\mathfrak{U}, \mathcal{F}'') \to 0$ tamdır ve $\kappa$, bağlantı dönüşümleriyle değişmelidir.
:::

::: proof
@eq:cech-map içindeki bütün kuruluşlar $\mathcal{F}$'nin funktörleridir ve modüller için doğrusaldır (@thm:shfc-compare). Geniş kompleks için satırların kohomolojisi @prop:cech-alternating gereğince yine doğru olandır ve artan dizilere kısıtlama $\alpha$ ve $\beta$ ile değişmelidir. $\mathcal{F}$'de ve bütün $\mathcal{C}^q(\mathcal{F})$'lerde değerli geniş kompleksler üzerindeki $\lambda^\ast$ dönüşümü de $\alpha$ ve $\beta$ ile değişmelidir. $\mathcal{C}^q(\mathcal{F})|_W = \mathcal{C}^q(\mathcal{F}|_W)$ olduğundan $W$'ye kısıtlamalar da öyledir. 3. maddede tam dizilerin bir çarpımı tamdır ve $\mathcal{C}^q$ funktörleri her açık küme üzerindeki kesitlerde iki yandan tamdır. Demek ki $\alpha$ ve $\beta$, komplekslerin kısa tam dizilerinin dönüşümleridir ve bunlar bağlantı dönüşümleriyle değişmelidir.
:::

$1$ derecesinde karşılaştırma dönüşümü her zaman birebirdir ve koçekirdeği $\prod_j H^1(U_j, \mathcal{F})$'nin içindedir (@eq:grss-cech-h1). Sonraki lemma bunu, kesişimlerin daha düşük dereceli gruplarının $0$ olduğu her $i$ derecesi için söyler.

::: lemma lem:cech-low (Parçalar üzerinde sıfır olan sınıflar) {lean="none: the statement uses the comparison of Čech cohomology with sheaf cohomology, which Mathlib does not have"}
$i \geq 1$ olsun ve $0 < q < i$ olan bütün $q$'lar ve bütün $i_0 < \dots < i_p$'ler için $H^q(U_{i_0 \dots i_p}, \mathcal{F}) = 0$ olsun. O zaman $q < i$ için $\kappa^q$ bir izomorfizmadır ve
$$ 0 \to \check{H}^i(\mathfrak{U}, \mathcal{F}) \xrightarrow{\ \kappa\ } H^i(X, \mathcal{F}) \to \prod_{j \in I} H^i(U_j, \mathcal{F}) $$ {#eq:cech-low}
dizisi tamdır; burada son dönüşüm $U_j$ kümelerine kısıtlamadır.
:::

::: proof
$K$'nin birinci spektral dizisini alın (@thm:dbcx-double). Bu dizi, $\operatorname{Tot}(K)$'nin $p \geq m$ olan kısımlarla $F^m$ filtrasyonuna aittir. Sütunlar $E_1^{p,q} = \prod H^q(U_{i_0 \dots i_p}, \mathcal{F})$ ve $E_2^{p,0} = \check{H}^p(\mathfrak{U}, \mathcal{F})$ verir ve $0 < q < i$ için $E_r^{p,q} = 0$'dır. $n \leq i$ olsun. $r \geq 2$ iken $E_r^{n,0}$'a gelen bir diferansiyel $E_r^{n-r,r-1}$'de başlar. Bu $0$'dır, çünkü ya $n - r < 0$ ya da $0 < r - 1 < i$'dir. Demek ki $E_\infty^{n,0} = \check{H}^n(\mathfrak{U}, \mathcal{F})$'dir. Bu, $H^n = H^n(\operatorname{Tot}(K))$'nin $F^nH^n$ alt grubudur ve içermeyi $\alpha$ indükler. Buradan $\kappa^n$'nin birebir olduğu çıkar.

$H^n$'nin filtrasyonunun öteki katmanları, $p < n$ olan $E_\infty^{p,n-p}$ gruplarıdır. $0 < n - p < i$ ise bunlar $0$'dır. $n < i$ için bu, bütün $p < n$'ler için geçerlidir, dolayısıyla $\kappa^n$ örtendir. $n = i$ için $0 < p < i$ iken geçerlidir, dolayısıyla $F^1H^i = F^iH^i$, $\kappa^i$'nin görüntüsüdür. $F^1H^i$ ise $H^i \to E_\infty^{0,i} \subseteq E_1^{0,i} = \prod_j H^i(U_j, \mathcal{F})$'nin çekirdeğidir. Bu dönüşümü, $\operatorname{Tot}(K)$'nin $p = 0$ sütununa izdüşümü indükler. $\beta$'nın bu izdüşümle bileşkesi, $\mathcal{C}^q(\mathcal{F})$'nin bir kesitini $U_j$ kümelerine kısıtlar. Demek ki dönüşüm, sınıfların kısıtlanmasıdır.
:::

::: check chk:cech-complex

1. Dört kümeli bir açık örtü için $p = 0, 1, 2, 3$ iken $\check{C}^p$'nin kaç terimi vardır? Geniş kompleksin bu derecelerde kaç terimi vardır?
2. Derecesi $1$ olan bir $c$ kozinciri geniş kompleksin bir koçevrimi olsun. $c_{ii} = 0$ ve $c_{ij} = -c_{ji}$ olduğunu gösterin. Demek ki böyle her koçevrim alternedir.
3. $U_1$ ve $U_2$ kümeleri $X$'i örtsün. @eq:cech-low, $i = 1$ için hangi dizidir? Mayer-Vietoris dizisiyle karşılaştırın.
:::
