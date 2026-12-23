---
title: "Teğet uzay"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/02-tspc-tangent.md
source_hash: "1a46a1bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğrusal kısımlar

$p = (p_1, \dots, p_n) \in \mathbb{A}^n$ ve $f \in k[x_1, \dots, x_n]$ olsun. $f$'nin $p$'deki [[formal-derivative|formal türevleri]] $k^n$ üzerinde bir doğrusal form, $f$'nin $p$'deki doğrusal kısmını verir:
$$ d_pf(v) = \sum_{i = 1}^n \frac{\partial f}{\partial x_i}(p) \, v_i , \qquad f(p + tv) = f(p) + t \, d_pf(v) + t^2(\dots) . $$ {#eq:tspc-linear-part}
İkinci formül her karakteristikte geçerlidir. Onu tek terimliler için kontrol etmek yeter; orada bu, çarpım kuralıdır (A5, @prop:sepn-derivative-rules). Ayrıca $d_p(fg) = f(p) \, d_pg + g(p) \, d_pf$ verir.

::: definition def:tspc-tangent (Teğet uzay)
$X \subseteq \mathbb{A}^n$ afin bir varyete ve $p \in X$ olsun. $X$'in $p$'deki **Zariski teğet uzayı** (Zariski tangent space) şu vektör uzayıdır:
$$ T_pX = \{ v \in k^n : d_pf(v) = 0 \text{, şu elemanların her biri için: } f \in I(X) \} . $$
:::

::: lean def:tspc-tangent
:::

Demek ki $v \in T_pX$, $X$'in her denkleminin $p + tv$ doğrusu üzerinde $t = 0$'da en az çift katlı bir sıfırı olduğunu söyler. $T_pX$'i $p + T_pX$ afin alt uzayı olarak çizeriz, ama o, orijini $p$'de olan bir vektör uzayıdır. Kısaca *teğet uzay* deriz.

$f_1, \dots, f_m$, $I(X)$'i üretsin. $f = \sum_j g_jf_j$ için, $f_j(p) = 0$ olduğundan çarpım kuralı $d_pf = \sum_j g_j(p) \, d_pf_j$ verir. Demek ki üreteçlerin $d_pf_j(v) = 0$ denklemleri yeter ve şu geçerlidir:
$$ T_pX = \ker J(p) , \quad \dim T_pX = n - \operatorname{rank} J(p) , \quad J = \left( \frac{\partial f_j}{\partial x_i} \right) . $$ {#eq:tspc-kernel}

::: pitfall pit:tspc-generators (Yalnızca kümeyi belirleyen denklemler)
$y = 0$ doğrusu $y = x^2$ parabolüyle yalnızca orijinde kesişir. Demek ki $X = V(y, \, y - x^2) = \{ 0 \}$'dır. İki polinomun da $0$'daki doğrusal kısmı $y$'dir ve bunlar $k \times \{ 0 \}$ doğrusunu bırakır. Ama bir noktanın ideali $(x, y)$'dir ve $T_0X = 0$'dır. İki polinom, $I(X)$'ten küçük olan $(y, x^2)$'yi üretir. @eq:tspc-kernel eşitliğini kullanmadan önce polinomlarınızın $I(X)$'i ürettiğini kontrol edin.
:::

İndirgenemez bir $f$ ile $X = V(f)$ hiperyüzeyi için $I(X) = (f)$'dir (@prop:avar-hypersurface). Demek ki $T_pX$, $d_pf = 0$ hiperdüzlemidir ya da $f$'nin bütün kısmi türevleri $p$'de sıfırsa $k^n$'nin tamamıdır.

::: example ex:tspc-sl (İzi sıfır)
$X = \mathrm{SL}_n(k) \subseteq \mathbb{A}^{n^2}$, $\det - 1$'in sıfır kümesi ve $p$, $E$ birim matrisi olsun. $\det(E + tA)$'nın açılımında yalnızca köşegenin çarpımında $t$'ye göre derecesi $1$ olan terimler vardır. Öteki her çarpımın köşegenin dışında en az iki çarpanı vardır. Demek ki şunlar geçerlidir:
$$ \det(E + tA) = 1 + t \, \operatorname{tr} A + t^2(\dots) , \qquad d_E(\det - 1) = \operatorname{tr} . $$
Bu nedenle $T_EX \subseteq \{ A : \operatorname{tr} A = 0 \}$ olur; bu, boyutu $n^2 - 1$ olan bir uzaydır. $\det - 1$'in $I(X)$'i ürettiğini bilmemiz gerekmez. $X$'in her bileşeninin boyutu $n^2 - 1$'dir (@exr:vdim-sl) ve aşağıdaki @eq:tspc-dim-bound gereğince bir teğet uzay hiçbir zaman varyeteden küçük değildir. Demek ki $T_E \mathrm{SL}_n(k)$, her karakteristikte, izi $0$ olan matrislerin uzayıdır.
:::

## Koordinatsız

Tanım, $\mathbb{A}^n$'ye gömmeyi kullanır. A7'de koordinatsız bir uzay vardır: $\mathcal{O}_{X,p}$ yerel halkasının $\mathfrak{m}_p/\mathfrak{m}_p^2$ [[zariski-cotangent-space|kotanjant uzayı]], yani $p$'de sıfır olan fonksiyonlar, böyle iki fonksiyonun çarpımları farkıyla (@fig:tspc-cotangent). Bunun elemanları $T_pX$ üzerindeki doğrusal formlar olmalıdır.

::: figure fig:tspc-cotangent {fig=g7-tspc-cotangent width=0.95}
Düzlemdeki bir $X$ eğrisi üzerinde $p$'nin yakınında seviye çizgileri. Solda: $\mathfrak{m}_p$ içinde, doğrusal kısmı $T_pX$ üzerinde özdeş olarak sıfır olmayan bir fonksiyon. $X$ boyunca birinci mertebeden değişir. Sağda: $p$'de doğrusal kısmı olmayan bir polinom; dolayısıyla sınıfı $\mathfrak{m}_p^2$'nin içindedir. $X$ boyunca yalnızca ikinci mertebeden değişir.
:::

*$p$'de bir türetme*, $D(fg) = f(p)D(g) + g(p)D(f)$ olan $k$-doğrusal bir $D : \mathcal{O}_{X,p} \to k$ dönüşümüdür. $p$'deki türetmeler bir vektör uzayı oluşturur. Bir örnek, bir $v$ yönündeki türevdir.

::: theorem thm:tspc-cotangent (Koordinatsız teğet vektörler) {lean="none: Mathlib has the cotangent space of a local ring, but no local ring of a variety at a point to compare with the tangent space of the Lean files"}
$X \subseteq \mathbb{A}^n$ afin bir varyete, $p \in X$ ve $\mathfrak{m}_p$, $\mathcal{O}_{X,p}$'nin maksimal ideali olsun.

1. Doğrusal kısımlar bir $\mathfrak{m}_p/\mathfrak{m}_p^2 \to (T_pX)^*$, $g/h \mapsto d_pg/h(p)$ izomorfizması tanımlar. Özel olarak $\dim T_pX = \dim \mathfrak{m}_p/\mathfrak{m}_p^2$ olur; bu, A7'deki $\operatorname{edim} \mathcal{O}_{X,p}$ gömme boyutudur (@def:rlr-edim).
2. $v \in T_pX$ için $D_v(g/h) = d_p g(v)/h(p) - g(p) \, d_ph(v)/h(p)^2$ dönüşümü $p$'de bir türetmedir. $v \mapsto D_v$ dönüşümü $T_pX$'in, $p$'deki türetmelerin uzayı üzerine bir izomorfizmasıdır.
:::

::: proof
Burada $g$ ve $h$, $h(p) \ne 0$ olan polinomlardır ve $\mathcal{O}_{X,p}$, $k[X]$'in $p$'nin maksimal idealindeki yerelleştirmesidir (@prop:mrat-local-ring). $W = \{ d_pf : f \in I(X) \} \subseteq (k^n)^*$ olsun. Bu bir doğrusal alt uzaydır ve $T_pX$, $W$'nin ortak sıfırlarının kümesidir.

*1\. madde, dönüşüm.* $\mathcal{O}_{X,p}$ içinde $g/h = g'/h'$ ve $g(p) = g'(p) = 0$ olsun. O zaman $e(p) \ne 0$ ve $e(gh' - g'h) \in I(X)$ olan bir $e$ polinomu vardır. Bu polinomun $p$'deki doğrusal kısmı $e(p)(h'(p) \, d_pg - h(p) \, d_pg')$'dür ve $T_pX$ üzerinde sıfırdır. Demek ki $d_pg/h(p)$ ve $d_pg'/h'(p)$, $T_pX$ üzerinde çakışır ve $\mathfrak{m}_p \to (T_pX)^*$ dönüşümü iyi tanımlıdır. Doğrusaldır. Çarpım kuralı gereğince $\mathfrak{m}_p$'nin iki elemanının çarpımlarında $0$'dır, dolayısıyla $\mathfrak{m}_p^2$ üzerinde $0$'dır.

*1\. madde, örten.* $x_i - p_i$ fonksiyonu, $k^n$'nin $T_pX$'e kısıtlanmış $i$'inci koordinatına gider. $T_pX$ alt uzayı üzerindeki her doğrusal form bunların bir bileşimidir.

*1\. madde, birebir.* $g/h$, $0$'a gitsin. O zaman $d_pg$, $T_pX$ üzerinde sıfırdır. $W$'nin ortak sıfırları üzerinde sıfır olan bir doğrusal form $W$'nin içindedir (A2, @prop:dual-annihilator-match). Demek ki bir $f \in I(X)$ için $d_pg = d_pf$ olur. $g - f$ polinomunun $p$'de sabit terimi de doğrusal terimi de yoktur. Demek ki $p$'de sıfır olan iki polinomun çarpımlarının bir toplamıdır. $\mathcal{O}_{X,p}$ içinde $f = 0$ olduğundan $g/h \in \mathfrak{m}_p^2$ elde ederiz.

*2\. madde.* $D_v$ formülü bölüm kuralıdır. Onu yazmanın başka bir yolu, $\varphi \in \mathcal{O}_{X,p}$ için $D_v(\varphi) = \ell_v(\varphi - \varphi(p))$'dir; burada $\ell_v$, 1. maddedeki doğrusal formun $v$'deki değeridir. Demek ki $D_v$ iyi tanımlı ve doğrusaldır. $\alpha, \beta \in \mathfrak{m}_p$ olmak üzere $\varphi = \varphi(p) + \alpha$ ve $\psi = \psi(p) + \beta$ yazın. O zaman $\varphi\psi - \varphi(p)\psi(p) = \varphi(p)\beta + \psi(p)\alpha + \alpha\beta$ ve $\ell_v(\alpha\beta) = 0$ olur. Bu, bir türetmenin kuralıdır.

Tersine, $D$, $p$'de bir türetme olsun. $1 = 1 \cdot 1$'den $D(1) = 2D(1)$ elde ederiz, dolayısıyla $D$ sabitlerde $0$'dır. Çarpım kuralı $\mathfrak{m}_p^2$ üzerinde $D = 0$ verir. Demek ki $\mathfrak{m}_p/\mathfrak{m}_p^2$ üzerindeki tek bir $\ell$ doğrusal formu için $D(\varphi) = \ell(\varphi - \varphi(p))$ olur. 1\. madde gereğince $\mathfrak{m}_p/\mathfrak{m}_p^2$, $T_pX$'in dual uzayıdır. Sonlu boyutlu bir uzay kendi ikinci dualidir, dolayısıyla tek bir $v \in T_pX$ için $\ell = \ell_v$ olur.
:::

Koninin tepe noktası için $I(X)$, $xz - y^2$ ile üretilir, dolayısıyla $T_oX = k^3$'tür ve $x, y, z$'nin sınıfları $\mathfrak{m}_o/\mathfrak{m}_o^2$'nin bir tabanıdır. A7 aynısını @ex:rlr-cone içinde buldu.

$\mathfrak{m}_p/\mathfrak{m}_p^2$ uzayı yalnızca yerel halkaya bağlıdır. Demek ki kuazi projektif bir $X$ varyetesinin $p$'deki teğet uzayını şimdi $\mathfrak{m}_p/\mathfrak{m}_p^2$'nin dual uzayı ya da $p$'deki türetmelerin uzayı olarak tanımlayabiliriz. Bir noktanın $X$ içinde bir $U$ afin açık komşuluğu vardır (@prop:mrat-affine-basis) ve $\mathcal{O}_{U,p} = \mathcal{O}_{X,p}$'dir. Demek ki $U$'nun bir afin uzaya her gömülüşü için $T_pX$, @def:tspc-tangent tanımındaki uzaydır. $p \mapsto q$ olan bir $X \to Y$ izomorfizması $T_pX \cong T_qY$ verir. $Y \subseteq X$ kapalı ve $p \in Y$ ise $Y$ üzerinde daha çok denklem sağlanır, dolayısıyla $T_pY \subseteq T_pX$ olur.

$\mathcal{O}_{X,p}$'nin Krull boyutu, $X$'in $p$'den geçen bileşenlerinin boyutlarının en büyüğüdür. Gerçekten de $\mathcal{O}_{X,p}$'nin asal ideal zincirleri, $p$'yi içeren indirgenemez kapalı alt kümelerin zincirleridir. @thm:vdim-trdeg gereğince $p$'den geçen her $Z$ bileşeninin, uzunluğu $\dim Z$ olan ve $p$'de biten bir zinciri vardır. Bu sayı için $\dim_p X$ yazarız; bu, $X$'in $p$'deki boyutudur. Bir Noether yerel halkası için $\dim \le \operatorname{edim}$'dir (A7, @prop:rlr-dim-edim), dolayısıyla şu geçerlidir:
$$ \dim T_pX \ge \dim_p X \qquad \text{şu noktaların her biri için: } p \in X . $$ {#eq:tspc-dim-bound}

::: check chk:tspc-tangent
1. $V(xy)$'nin $(0, 0)$ ve $(1, 0)$'daki teğet uzaylarını bulun.
2. $X = \mathbb{A}^n$ olsun. $p$'deki hangi türetme $e_i$'ye aittir ve $\mathfrak{m}_p/\mathfrak{m}_p^2$ içindeki hangi sınıf ona dualdir?
3. $\mathbb{A}^3$ içindeki üç koordinat ekseni ile $\mathbb{A}^2$ içinde $0$'dan geçen üç doğrunun ikisi de bir noktadan geçen üç doğru gibi görünür. Bu iki varyetenin izomorf olmadığını teğet uzaylarla gösterin.
:::
