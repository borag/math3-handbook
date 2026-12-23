---
title: "Zayıf-yıldız topolojisi"
source: content/N7-functional-analysis/07-weak-topologies/04-wtop-weak-star.md
source_hash: "642d4ce7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir normlu uzayın $X^*$ duali bir normlu uzaydır, dolayısıyla kendi zayıf topolojisi, yani bütün $\xi \in X^{**}$'ların başlangıç topolojisi vardır. $X^*$ üzerindeki fonksiyonellerin daha küçük bir ailesi, kanonik gömmenin $J(X)$ görüntüsüdür (@def:hahn-bidual): $x \in X$ noktalarındaki $f \mapsto f(x)$ değerlendirmeleri. Bu aile daha kaba bir topoloji verir ve o topolojinin daha çok kompakt kümesi vardır.

::: definition def:wtop-weak-star (Zayıf-yıldız topolojisi)
$X$ bir normlu uzay olsun. $x \in X$ olmak üzere $f \mapsto f(x)$ dönüşümlerinin başlangıç topolojisine $X^*$'ın **zayıf-yıldız topolojisi** (weak-star topology) denir. $X^*$ içindeki bir $(f_\alpha)$ ağı, her $x \in X$ için $f_\alpha(x) \to f(x)$ ise $f$'ye zayıf-yıldız yakınsar.
:::

::: lean def:wtop-weak-star
:::

Kısım 7.2'deki gibi, $x_1, \dots, x_n \in X$ ve $\varepsilon > 0$ olmak üzere
$$ V(f_0; x_1, \dots, x_n; \varepsilon) = \{ f \in X^* : |f(x_i) - f_0(x_i)| < \varepsilon \text{ şu değerler için: } i = 1, \dots, n \} $$ {#eq:wtop-basic-star}
kümeleri $f_0$'ın zayıf-yıldız komşuluklarının bir tabanını oluşturur. Bir ağın yakınsaması, bir fonksiyon ağının $X$'in her noktasındaki yakınsamasıdır. Demek ki zayıf-yıldız topolojisi, $X$ üzerindeki noktasal yakınsama topolojisinin $X^*$'a kısıtlanmışıdır. Toplama ve skalerle çarpma her $x$ noktasında sürekli olduğundan bu topolojiye göre süreklidir.

Zayıf-yıldız topolojisi Hausdorff'tur. $X^*$ içinde $f \ne g$ ise bir $x \in X$ için $f(x) \ne g(x)$ olur ve $V(f; x; \varepsilon)$ ile $V(g; x; \varepsilon)$ kümeleri $\varepsilon = \frac12 |f(x) - g(x)|$ için ayrıktır. Her $f \mapsto f(x)$ dönüşümü $J x \in X^{**}$'dır, dolayısıyla $X^*$'ın zayıf topolojisine göre süreklidir. Buradan, zayıf-yıldız topolojisinin $X^*$'ın zayıf topolojisinden daha kaba olduğu çıkar; o da norm topolojisinden daha kabadır. $J(X) = X^{**}$ ise $X^*$'ın zayıf ve zayıf-yıldız topolojileri eşittir.

İki topoloji $\ell^1 = c_0^*$ üzerinde farklıdır (@sec:bop-dual). $e_n \in \ell^1$ birim vektörleri $x \in c_0$'a $e_n(x) = x_n$ ile etki eder ve bu $0$'a yakınsar. Demek ki $e_n \to 0$ zayıf-yıldız yakınsar. $\ell^1$'in zayıf topolojisinde ise, @exr:wtop-unit-vectors alıştırmasının gösterdiği gibi, $(e_n)$ dizisinin limiti yoktur. Demek ki $\ell^1$'in zayıf-yıldız topolojisi onun zayıf topolojisinden kesin olarak daha kabadır.

## Ölçüler

$K$ kompakt bir Hausdorff uzayı olsun. @thm:rmk-dual gereğince her $f \in C(K)^*$, $K$ üzerindeki tek bir $\nu$ işaretli Radon ölçüsü için $f(u) = \int_K u \, d\nu$'dür ve $\lVert f \rVert = |\nu|(K)$ olur. @sec:bop-measures kısmındaki gibi $f$'yi $\nu$ ile özdeşleştiririz. O zaman bir $\nu_n$ ölçüler dizisi, ancak ve ancak şu geçerliyse $\nu$'ye zayıf-yıldız yakınsar:
$$ \int_K u \, d\nu_n \to \int_K u \, d\nu \qquad \text{şu fonksiyonların her biri için: } u \in C(K) . $$ {#eq:wtop-measures}
$K$ üzerindeki her sürekli fonksiyon sınırlı olduğundan, pozitif ölçüler için bu, ölçülerin @def:rmk-weak-convergence tanımındaki zayıf yakınsamasıdır. @prop:rmk-riemann-sums gereğince $\frac1n (\delta_{1/n} + \dots + \delta_{n/n})$ Riemann toplamları $[0, 1]$ üzerindeki Lebesgue ölçüsüne zayıf-yıldız yakınsar.

::: proposition prop:wtop-dirac (Dirac ölçüleri)
$K$ kompakt bir Hausdorff uzayı olsun.

1. $K$'den $C(K)^*$'a $t \mapsto \delta_t$ dönüşümü zayıf-yıldız topolojisine göre süreklidir ve $K$'den görüntüsü üzerine bir homeomorfizmadır.
2. $s \ne t$ ise $\lVert \delta_s - \delta_t \rVert = 2$ olur.
:::

::: proof
$t_\alpha \to t$, $K$ içinde yakınsak bir ağ olsun. Her $u \in C(K)$ için $\delta_{t_\alpha}(u) = u(t_\alpha) \to u(t) = \delta_t(u)$, dolayısıyla $\delta_{t_\alpha} \to \delta_t$ zayıf-yıldız yakınsar. @thm:fil-continuity-nets gereğince dönüşüm süreklidir. 2\. madde gereğince birebirdir. Kompakt bir uzaydan bir Hausdorff uzayına giden sürekli ve birebir bir dönüşüm, görüntüsü üzerine bir homeomorfizmadır (@thm:tcpt-homeomorphism).

2\. madde için, $|u(s) - u(t)| \le 2 \lVert u \rVert_\infty$ olduğundan $\lVert \delta_s - \delta_t \rVert \le 2$'dir. Urysohn lemması (@thm:ury-urysohn), $u(s) = 1$ ve $u(t) = -1$ olan sürekli bir $u \colon K \to [-1, 1]$ verir. O zaman $(\delta_s - \delta_t)(u) = 2$ olur.
:::

::: lean prop:wtop-dirac
:::

Demek ki $C[0, 1]^*$ içinde $\delta_{1/n}$ nokta kütleleri $\delta_0$'a zayıf-yıldız yakınsar, oysa her $n$ için $\lVert \delta_{1/n} - \delta_0 \rVert = 2$'dir. @fig:wtop-dirac içindeki resim bir $u$ fonksiyonunu ve $u(1/n)$ değerlerini gösteriyor.

::: figure fig:wtop-dirac {fig=n7-wtop-dirac width=0.95}
$[0, 1]$ üzerinde sürekli bir $u$ fonksiyonu ve $n = 1, \dots, 8$ için $1/n$'de sivri uçlar olarak çizilen $\delta_{1/n}$ nokta kütleleri. $\delta_{1/n}(u) = u(1/n)$ eşleşmesi, $u$'nun her sivri ucun üstündeki yüksekliğidir ve $u(0)$'a yakınsar.
:::

## Kutupsal kümeler

::: definition def:wtop-polar (Kutupsal küme)
$A$, bir $X$ normlu uzayının bir alt kümesi olsun. $A$'nın **kutupsal küme**si (polar set) şudur:
$$ A^\circ = \{ f \in X^* : |f(x)| \le 1 \text{ şu noktaların her biri için: } x \in A \} . $$
:::

::: lean def:wtop-polar
:::

Kutupsal küme, $x \in A$ için $\{ f : |f(x)| \le 1 \}$ kümelerinin kesişimidir. Bunların her biri zayıf-yıldız kapalı ve dışbükeydir, dolayısıyla $A^\circ$ zayıf-yıldız kapalı ve dışbükeydir. Daha büyük bir kümenin kutupsal kümesi daha küçüktür. Kapalı birim yuvarın kutupsal kümesi, $X^*$'ın normunun tanımı gereğince $\overline{B}_X^\circ = \overline{B}_{X^*}$'dır. $\{ \lVert x \rVert \le r \}$ yuvarının kutupsal kümesi $\{ \lVert f \rVert \le 1/r \}$ yuvarıdır.

## Dualde ayırma

$X^*$'ın zayıf-yıldız kapalı dışbükey bir kümesi, dışındaki her noktadan yalnızca $X^{**}$'ın bir noktasıyla değil, $X$'in bir noktasıyla da ayrılır. $C \subseteq X^*$ dışbükey ve zayıf-yıldız kapalı olsun ve $f_0 \in X^* \setminus C$ olsun. O zaman şu koşulu sağlayan bir $x \in X$ vardır:
$$ \sup_{f \in C} f(x) < f_0(x) . $$ {#eq:wtop-separation}

Bunu görmek için $C$ ile kesişmeyen bir $V(f_0; x_1, \dots, x_n; \varepsilon)$ temel kümesi alın. $Q f = (f(x_1), \dots, f(x_n))$ olsun; bu, $X^*$'dan $\mathbb{R}^n$'ye doğrusal bir dönüşümdür. O zaman $Q(C)$ dışbükeydir ve noktalarının $Q f_0$'a maksimum normundaki uzaklığı en az $\varepsilon$'dur. Demek ki $Q f_0$, $Q(C)$'nin kapalı ve dışbükey olan $D$ kapanışında değildir. $\mathbb{R}^n$ içinde $D$ ve $\{ Q f_0 \}$ kümeleriyle @thm:hahn-separation-strict, $\sup_{y \in D} \sum_i a_i y_i < \sum_i a_i f_0(x_i)$ olan $a_1, \dots, a_n$ sayılarını verir. $f(x) = \sum_i a_i f(x_i)$ olduğundan $x = \sum_i a_i x_i$ noktası @eq:wtop-separation koşulunu sağlar.

::: check chk:wtop-weak-star
1. $\ell^1 = c_0^*$ içinde $f_n = n e_n$ olsun. $(f_n)$ zayıf-yıldız yakınsar mı? Sınırlı mıdır?
2. $\nu_n$, $[0, 1]$ içinde yoğunluğu $[0, \frac1n]$ üzerinde $n$ ve başka yerde $0$ olan ölçü olsun. $u \in C[0, 1]$ için $\lim_n \int u \, d\nu_n$ değerini ve $\nu_n$'nin zayıf-yıldız limitini bulun.
3. $f(x) = a x_1 + b x_2$ fonksiyonelleri $(a, b)$ noktaları olarak yazıldığında, $(\mathbb{R}^2)^*$ içinde $\{ e_1, e_2 \}$ kümesinin kutupsal kümesini bulun.
:::
