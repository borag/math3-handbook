---
title: "Eşlenik"
source: content/N12-spectral-theory/02-self-adjointness/02-sadj-adjoint.md
source_hash: "9c755700"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{H}$ üzerindeki sınırlı bir $T$ operatörü için eşlenik, bütün $x, y$'ler için $\langle T^* y, x \rangle = \langle y, T x \rangle$ olan operatördür (@def:sptr-hilbert-adjoint). Tanım kümesi olan bir operatör için formülü koruruz ve hangi $y$'ler için anlamlı olduğunu sorarız.

::: definition def:sadj-adjoint (Yoğun tanımlı bir operatörün eşleniği)
$A$, $\mathcal{H}$'de $D(A)$ tanım kümesi yoğun olan bir operatör olsun. $D(A^*)$, şu koşulu sağlayan bir $z \in \mathcal{H}$'nin bulunduğu $y \in \mathcal{H}$'lerin kümesi olsun:
$$ \langle y, A x \rangle = \langle z, x \rangle \quad \text{şu vektörlerin her biri için: } x \in D(A) , $$ {#eq:sadj-adjoint}
ve $A^* y = z$ diyelim. Tanım kümesi $D(A^*)$ olan $A^*$ operatörüne, $A$ gibi bir **yoğun tanımlı operatörün eşleniği** (adjoint of a densely defined operator) ya da $A$'nın eşleniği denir.
:::

$z$ vektörü biriciktir, çünkü yoğun $D(A)$ kümesine ortogonal bir vektör $0$'dır. $D(A)$'nın yoğun olmasını istemenin nedeni budur. Biriciklik $A^*$'ı doğrusal bir operatör yapar. Riesz ve Fréchet teoremi (@thm:hilb-riesz-frechet) gereğince $y \in D(A^*)$ olması, ancak ve ancak bir $C$ ve bütün $x \in D(A)$ için $|\langle y, A x \rangle| \le C \lVert x \rVert$ ise geçerlidir. $A$ sınırlıysa ve $D(A) = \mathcal{H}$ ise tanım, $D(A^*) = \mathcal{H}$ ile, @def:sptr-hilbert-adjoint tanımındaki eşleniği verir.

@eq:sadj-adjoint eşitliğinden hemen iki kural çıkar. $A \subset B$ ise ve $D(A)$ yoğunsa $B^* \subset A^*$'dır: daha büyük bir operatör @eq:sadj-adjoint içinde daha çok koşul verir, dolayısıyla onları daha az $y$ sağlar. Ayrıca $\lambda \ne 0$ için $(\lambda A)^* = \bar\lambda A^*$'dır.

::: example ex:sadj-multiplication-adjoint (Bir çarpma operatörü)
$(X, \mu)$ $\sigma$-sonlu bir ölçü uzayı ve $g$, $X$ üzerinde ölçülebilir bir fonksiyon olsun. @prop:ubd-multiplication-dense gereğince yoğun olan $D(M_g) = \{ f \in L^2(\mu) : g f \in L^2(\mu) \}$ üzerinde $M_g f = g f$ olsun. O zaman, aynı tanım kümesiyle, $M_g^* = M_{\bar g}$'dir. $M_{\bar g} \subset M_g^*$ kapsaması $\int \overline{\bar g h} \, f \, d\mu = \int \bar h \, g f \, d\mu$ özdeşliğidir; öteki kapsama @exr:sadj-multiplication-adjoint alıştırmasıdır. Özel olarak, $g$ gerçek olduğunda $M_g^* = M_g$'dir.
:::

## Zayıf türevler

Diferansiyel operatörler için, test fonksiyonlarının bütün $m$-inci türevlerine karşı integralleri sıfır olan fonksiyonlar üzerine bir olguya ihtiyacımız var.

::: lemma lem:sadj-weak-derivative (Zayıf türevi sıfır olan fonksiyonlar)
$(a, b)$ sınırlı bir aralık, $m \in \{1, 2\}$ ve $g \in L^2(a, b)$ olsun ve bütün $\varphi \in C_c^\infty(a, b)$ için $\int_a^b \bar g \, \varphi^{(m)} \, dx = 0$ olsun. O zaman $g$, hemen her yerde, derecesi $m$'den küçük olan bir polinoma eşittir.
:::

::: proof
$\int \psi_0 = 1$ olan bir $\psi_0 \in C_c^\infty(a, b)$'yi sabit tutalım. $\chi \in C_c^\infty(a, b)$ için $\chi - (\int \chi) \psi_0$ fonksiyonunun integrali $0$'dır, dolayısıyla $C_c^\infty(a, b)$'de olan $\varphi(x) = \int_a^x (\chi - (\int \chi) \psi_0)$ için $\varphi'$'ne eşittir. $m = 1$ için bu $\varphi$'ye uygulanan varsayım, $k = \int \bar g \, \psi_0$ olmak üzere $\int (\bar g - k) \chi = 0$ verir. $C_c^\infty(a, b)$, $L^2(a, b)$'de yoğun olduğundan hemen her yerde $\bar g = k$'dir. $m = 2$ için aynı $\varphi$'ye uygulanan varsayım, $c = \int \bar g \, \psi_0'$ olmak üzere $\int \bar g \, \chi' = c \int \chi$ verir. $\int x \chi' = - \int \chi$ olduğundan $\bar g + c x$ fonksiyonu varsayımı $m = 1$ ile sağlar, dolayısıyla sabittir.
:::

::: example ex:sadj-momentum-adjoint (Minimal momentumun eşleniği)
$A_c$, @sec:sadj-opening kısmındaki gibi $C_c^\infty(0, 1)$ üzerindeki $-i \frac{d}{dx}$ olsun. $A_c^* = A_{\max}$, yani $H^1(0, 1)$ üzerindeki $-i \frac{d}{dx}$ operatörü olduğunu gösterelim.

$H^1(0, 1)$'deki fonksiyonlar mutlak süreklidir, dolayısıyla onlar için kısmi integrasyon geçerlidir. $v \in H^1(0, 1)$ ve $u \in C_c^\infty(0, 1)$ ise sınır terimleri sıfırdır ve $\langle v, A_c u \rangle = \langle -i v', u \rangle$ olur. Demek ki $A_{\max} \subset A_c^*$'dır.

Tersine, $v \in D(A_c^*)$, $w = A_c^* v$ ve $W(x) = \int_0^x w$ olsun. $\varphi \in C_c^\infty(0, 1)$ için kısmi integrasyon $\int \bar w \varphi = - \int \bar W \varphi'$ verir ve @eq:sadj-adjoint, $\int \bar w \varphi = -i \int \bar v \varphi'$ olduğunu söyler. Çıkarınca bütün $\varphi$'ler için $\int \overline{(i v + W)} \, \varphi' = 0$ elde edilir. $m = 1$ ile @lem:sadj-weak-derivative gereğince $i v + W = c$ sabittir, dolayısıyla $v = i W - i c$, $H^1(0, 1)$'dedir ve $v' = i w$, yani $w = -i v'$'dür.
:::

## Eşleniğin grafiği

Bölüm 1'deki $\Gamma(A)$ grafiğinin $\mathcal{H} \oplus \mathcal{H}$ Hilbert uzayında olduğunu hatırlayın. $J(x, y) = (-y, x)$ olsun. O zaman $J$ üniterdir ve $J^2 = -1$'dir.

::: proposition prop:sadj-adjoint-graph (Eşleniğin grafiği)
$D(A)$ yoğun olsun. O zaman $\Gamma(A^*) = (J \Gamma(A))^\perp$'dir. Özel olarak $A^*$ kapalıdır.
:::

İspat @exr:sadj-adjoint-graph alıştırmasıdır: $(y, z) \perp J(x, A x) = (-A x, x)$ koşulu, @eq:sadj-adjoint içindeki $\langle y, A x \rangle = \langle z, x \rangle$ koşuludur. Ortogonal bir tümleyen kapalıdır, dolayısıyla $A^*$ kapalıdır. @fig:sadj-graph, $\mathcal{H} = \mathbb{R}$ için resmi gösteriyor.

::: figure fig:sadj-graph {fig=n12-sadj-graph width=0.85}
Solda: $\mathbb{R} \oplus \mathbb{R}$'de $A x = \frac{1}{2} x$'in grafiği, bunun $J$ altındaki görüntüsü, yani grafiğin dik açıyla döndürülmüş hâli, ve görüntünün ortogonal tümleyeni, yani $A^*$'ın grafiği. Burada $A^* = A$'dır. Sağda: bir grafiğin, $z \ne 0$ olan bir $(0, z)$ vektörü içeren kapanışı bir operatörün grafiği değildir.
:::

::: theorem thm:sadj-closable (Kapatılabilirlik ve eşlenik)
$A$ yoğun tanımlı olsun.

1. $A$, ancak ve ancak $D(A^*)$ yoğunsa kapatılabilirdir.
2. $A$ kapatılabilirse $\bar A = A^{**}$ ve $(\bar A)^* = A^*$'dır.
:::

::: proof
$J$ üniter olduğundan ortogonal tümleyenleri ortogonal tümleyenlere götürür ve $J^{-1} = -J$, bir alt uzayı onun $J$ görüntüsü üzerine götürür. @prop:sadj-adjoint-graph gereğince $\Gamma(A^*) = J (\Gamma(A)^\perp)$, dolayısıyla $\Gamma(A)^\perp = J \Gamma(A^*)$ olur ve @thm:hilb-decomposition gereğince şu elde edilir:
$$ \overline{\Gamma(A)} = \Gamma(A)^{\perp\perp} = (J \Gamma(A^*))^\perp . $$ {#eq:sadj-graph-closure}
$D(A^*)$'ın yoğun olduğunu varsayalım. O zaman @prop:sadj-adjoint-graph, $A^*$'a uygulanır ve @eq:sadj-graph-closure eşitliğinin sağ yanı $\Gamma(A^{**})$'dır. Demek ki grafiğin kapanışı bir operatörün grafiğidir, $A$ kapatılabilirdir ve $\bar A = A^{**}$'dır.

$D(A^*)$'ın yoğun olmadığını varsayalım ve $D(A^*)$'a ortogonal bir $z \ne 0$ seçelim. $y \in D(A^*)$ için $\langle (0, z), (-A^* y, y) \rangle = \langle z, y \rangle = 0$'dır, dolayısıyla $(0, z) \in (J \Gamma(A^*))^\perp = \overline{\Gamma(A)}$ olur. $z \ne 0$ ile $(0, z)$'yi içeren kapalı bir alt uzay bir grafik değildir, dolayısıyla $A$ kapatılabilir değildir (@prop:ubd-closable-criterion).

Son olarak, bir kümenin ve kapanışının ortogonal tümleyenleri aynıdır ve $J \overline{\Gamma(A)} = \overline{J \Gamma(A)}$'dır. Demek ki $\Gamma((\bar A)^*) = (J \Gamma(\bar A))^\perp = (J \Gamma(A))^\perp = \Gamma(A^*)$ olur.
:::

Örneğin @ex:sadj-momentum-adjoint gereğince $A_{\max}^* = A_c^{**} = \bar A_c$'dir ve @exr:sadj-derivative-adjoint bunu doğrudan hesaplar.

## Çekirdekler, toplamlar ve çarpımlar

::: proposition prop:sadj-kernel-range (Eşleniğin çekirdeği)
$D(A)$ yoğunsa $\ker A^* = (\operatorname{ran} A)^\perp$'dir.
:::

::: proof
Bir $y$ vektörü, ancak ve ancak @eq:sadj-adjoint $z = 0$ ile sağlanıyorsa, yani bütün $x \in D(A)$ için $\langle y, A x \rangle = 0$ ise $\ker A^*$'dadır.
:::

Bu, tanım kümesi olan operatörler için @prop:sptr-kernel-range önermesidir. $(\operatorname{ran} A)^{\perp\perp}$, $\operatorname{ran} A$'nın kapanışı olduğundan $A$'nın görüntüsü, ancak ve ancak $A^*$ birebirse yoğundur. Bunu, $A$'nın yerinde $A - z$ ile, @prop:sadj-sum-product önermesinin 3. maddesiyle birlikte kullanırız.

::: proposition prop:sadj-sum-product (Toplamlar ve çarpımlar)
$A$ ve $B$, $\mathcal{H}$'de operatörler olsun.

1. $D(A + B) = D(A) \cap D(B)$ yoğunsa $A^* + B^* \subset (A + B)^*$'dır.
2. $D(A)$, $D(B)$ ve $D(B A)$ yoğunsa $A^* B^* \subset (B A)^*$'dır.
3. $D(A)$ yoğunsa ve $B$, $D(B) = \mathcal{H}$ ile sınırlıysa $(A + B)^* = A^* + B^*$ ve $(B A)^* = A^* B^*$'dır. Özel olarak $z \in \mathbb{C}$ için $(A - z)^* = A^* - \bar z$'dir.
:::

::: proof
$y \in D(A^*) \cap D(B^*)$ ve $x \in D(A) \cap D(B)$ için $\langle y, (A + B) x \rangle = \langle (A^* + B^*) y, x \rangle$'tir; bu, 1. maddedir. $y \in D(A^* B^*)$, yani $B^* y \in D(A^*)$ olan $y \in D(B^*)$ ve $x \in D(B A)$ için $\langle y, B A x \rangle = \langle B^* y, A x \rangle = \langle A^* B^* y, x \rangle$'tir; bu, 2. maddedir.

Madde 3 için $D(B^*) = \mathcal{H}$'dir. $y \in D((A + B)^*)$ ise $x \mapsto \langle y, A x \rangle = \langle y, (A + B) x \rangle - \langle B^* y, x \rangle$, $D(A)$ üzerinde sınırlıdır, dolayısıyla $y \in D(A^*)$'dır. $y \in D((B A)^*)$ ise $D(B A) = D(A)$'dır ve $x \mapsto \langle B^* y, A x \rangle = \langle y, B A x \rangle$ sınırlıdır, dolayısıyla $B^* y \in D(A^*)$'dır. İki durumda da eşleniğin tanım kümesi sağ yanınkinden büyük değildir ve gerisini 1. ve 2. maddeler verir.
:::

Kapsamalar kesin olabilir. $A$ yoğun tanımlı ve sınırsız, $B = -A$ olsun. O zaman $\mathcal{H}$ üzerinde $(A + B)^* = 0$'dır, oysa $A^* + B^*$, $D(A^*)$ üzerinde $0$'dır. Ayrıca $D(A^*) \ne \mathcal{H}$'dir: aksi hâlde $A^*$ kapalı ve her yerde tanımlı, dolayısıyla sınırlı olurdu ve $A \subset A^{**}$ da öyle olurdu.

::: check chk:sadj-adjoint
1. $A$, yoğun $D \ne \mathcal{H}$ tanım kümesiyle sınırlı olsun. $A^*$ nedir ve $\bar A$ nedir?
2. Neden $(\bar A_c - z)^* = A_{\max} - \bar z$'dir ve o zaman @prop:sadj-kernel-range, $\bar A_c - z$'nin görüntüsü hakkında ne söyler?
:::
