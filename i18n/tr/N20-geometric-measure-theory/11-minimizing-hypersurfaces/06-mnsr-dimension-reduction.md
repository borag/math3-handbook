---
title: Boyut indirgeme
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/06-mnsr-dimension-reduction.md
source_hash: "ce04c50b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düşük boyutlardaki koniler, yüksek boyutlardaki tekil noktalar hakkında ne söyler? Cevap, bir yönde değişmeyen konilerden gelir. Orada bir değişkeni atabiliriz.

## Bir doğruyla çarpımlar

::: lemma lem:mnsr-product (Çarpımlar) {lean="none: Mathlib has no sets of finite perimeter"}
$E \subset \mathbb{R}^n$ yerel sonlu çevreli olsun, $n \ge 2$. O hâlde $E \times \mathbb{R}$ kümesi $\mathbb{R}^{n+1}$ içinde ancak ve ancak $E$ kümesi $\mathbb{R}^n$ içinde en küçükleyen ise en küçükleyendir. Bu durumda $\operatorname{sing}(E \times \mathbb{R}) = \operatorname{sing}(E) \times \mathbb{R}$ olur.
:::

::: proof
$\mathbb{R}^{n+1}$ uzayının noktalarını $(y, t)$ diye yazarız. $B \subset \mathbb{R}^n$ bir açık yuvar, $I \subset \mathbb{R}$ sınırlı bir açık aralık olsun. Bir $F \subset \mathbb{R}^{n+1}$ Borel kümesi için $F_t = \{ y : (y, t) \in F \}$ olsun.

*Dilimler.* Şunu iddia ediyoruz:
$$ \int_I P(F_t; B) \, dt \le P(F; B \times I) , \qquad P(E \times \mathbb{R}; B \times I) = |I| \, P(E; B) . $$ {#eq:mnsr-slices}
$t \mapsto P(F_t; B)$ fonksiyonu ölçülebilirdir, çünkü $\int_{F_t} \operatorname{div} X \, dy$ integrallerinin sayılabilir çoklukta $X$ alanı üzerinden supremumudur; bu alanlar, izin verilen alanlar arasında $C^1$ normunda yoğundur. $P(F; B \times I) < \infty$ olsun ve $u_h$, @thm:fper-approximation ile $B \times I$ içinde $1_F$ için verilen fonksiyonlar olsun. Bir alt dizi için, hemen her $t$ için $L^1(B)$ içinde $u_h(\cdot, t) \to 1_{F_t}$ olur. Böylece @prop:fper-semicontinuous ve @thm:mct-fatou şunu verir:
$$ \int_I P(F_t; B) \, dt \le \liminf_{h \to \infty} \int_I \int_B |\nabla_y u_h| \, dy \, dt \le \lim_{h \to \infty} \int_{B \times I} |\nabla u_h| = P(F; B \times I) . $$
$F = E \times \mathbb{R}$ için bu, ikinci iddianın bir yarısıdır. Öbür yarısı için $B$ içinde $1_E$ için $u_h$ fonksiyonlarını alın ve $(y, t) \mapsto u_h(y)$ için @prop:fper-semicontinuous sonucunu kullanın.

*$E$ kümesinden $E \times \mathbb{R}$ kümesine.* $F$, $E \times \mathbb{R}$ için bir rakip olsun. @eq:mnsr-compact-form gereğince $W = B \times I$ alabiliriz. Hemen her $t \in I$ için $F_t$ dilimi, $B$ içinde $E$ için bir rakiptir. Bu yüzden $P(F; B \times I) \ge \int_I P(F_t; B) \, dt \ge |I| \, P(E; B) = P(E \times \mathbb{R}; B \times I)$ olur.

*$E \times \mathbb{R}$ kümesinden $E$ kümesine.* $F$, $B$ içinde $E$ için $P(F; B) < \infty$ olan bir rakip olsun. $T > 0$ için $F_T$, $|t| < T$ iken $F \times \mathbb{R}$ ile, $|t| \ge T$ iken $E \times \mathbb{R}$ ile çakışan küme olsun. $X = (X', X_{n+1})$, $C_c^1(B \times (-T-1, T+1); \mathbb{R}^{n+1})$ içinde $|X| \le 1$ olan bir alan olsun. $X'$ kısmını önce $y$ üzerinden, $\partial_t X_{n+1}$ türevini önce $t$ üzerinden integralleriz. $t = \pm T$ kapaklarında yalnızca $E \Delta F$ kümesinin noktaları birbirini götürmez. Bu yüzden
$$ P\big( F_T; B \times (-T-1, T+1) \big) \le 2T \, P(F; B) + 2 P(E; B) + 2 |E \Delta F| . $$ {#eq:mnsr-caps}
Sol taraf en az $(2T + 2) \, P(E; B)$ kadardır. $2T$ ile böler ve $T \to \infty$ limitini alırız: $P(E; B) \le P(F; B)$.

*Tekil kümeler.* $\partial(E \times \mathbb{R}) = \partial E \times \mathbb{R}$ olur ve $y$, $E$ için regülerse $(y, t)$ de $E \times \mathbb{R}$ için regülerdir. Tersine, $(y, t)$ noktası $E \times \mathbb{R}$ için regüler olsun ve $C$, $E$ kümesinin $y$ noktasındaki bir büyütme konisi olsun. O hâlde $C \times \mathbb{R}$, $E \times \mathbb{R}$ kümesinin $(y, t)$ noktasındaki bir büyütme konisidir. @cor:mnsr-regular-cone gereğince bu koni bir yarı uzaydır ve $e_{n+1}$ yönünde değişmez. Bu yüzden $C$ bir yarı uzaydır ve $y$ regülerdir.
:::

::: lemma lem:mnsr-split (Tepe noktasından uzakta büyütme) {lean="none: Mathlib has no sets of finite perimeter"}
$C \subset \mathbb{R}^n$ bir en küçükleyen koni, $p \in \partial C$ ve $p \ne 0$ olsun. $C^*$, $C$ konisinin $p$ noktasındaki bir büyütme konisi olsun.

1. $n = 2$ ise $C^*$ bir yarı düzlemdir. Bu yüzden $p$ bir regüler noktadır.
2. $n \ge 3$ ise, $p$ noktasının $e_n$ vektörünün pozitif bir katı olduğu koordinatlar seçin. O hâlde sıfır ölçülü bir küme farkıyla $C^* = C' \times \mathbb{R}$ olur; burada $C'$, $\mathbb{R}^{n-1}$ içinde bir en küçükleyen konidir. $C'$ konisi ancak ve ancak $p \in \operatorname{sing}(C)$ ise tekildir. Ayrıca $\operatorname{sing}(C^*) = \operatorname{sing}(C') \times \mathbb{R}$ olur.
:::

::: proof
$C_{p,r_j} \to C^*$ ve $s \in \mathbb{R}$ olsun. $C$ bir koni olduğundan, $1 + r_j s > 0$ için ve hemen her $z$ için şu geçerlidir:
$$ z + sp \in C_{p,r_j} \iff (1 + r_j s) \, p + r_j z \in C \iff p + \frac{r_j z}{1 + r_j s} \in C \iff \frac{z}{1 + r_j s} \in C_{p,r_j} . $$ {#eq:mnsr-translate}
$j \to \infty$ iken sol taraf $1_{C^*}(z + sp)$ fonksiyonuna $L^1_{\mathrm{loc}}$ içinde yakınsar. Sağ taraf $1_{C^*}(z)$ fonksiyonuna yakınsar, çünkü $C^*$ homotetiler altında değişmezdir. Bu yüzden her $s$ ve hemen her $z$ için $1_{C^*}(z + sp) = 1_{C^*}(z)$ olur. Fubini teoremi gereğince, $p$ vektörüne paralel hemen her doğrunun, bunun hemen her $s$ için geçerli olduğu bir $z$ noktası vardır. Bu yüzden $1_{C^*}$ o doğru üzerinde hemen her yerde sabittir. Böylece sıfır ölçülü bir küme farkıyla $C^* = C' \times \mathbb{R}$ olur ve $C'$, $\mathbb{R}^{n-1}$ içinde bir konidir.

$n = 2$ ise $C'$, sıfır ölçülü bir küme farkıyla, $\emptyset$, $\mathbb{R}$, $(0, \infty)$ ve $(-\infty, 0)$ kümelerinden biridir. İlk ikisi olanaklı değildir, çünkü $0 \in \partial C^*$. Bu yüzden $C^*$ bir yarı düzlemdir ve @cor:mnsr-regular-cone gereğince $p$ regülerdir.

$n \ge 3$ ise @lem:mnsr-product gereğince $C'$ bir en küçükleyen kümedir ve $\operatorname{sing}(C^*) = \operatorname{sing}(C') \times \mathbb{R}$ olur. $p$ noktası ancak ve ancak $C^*$ bir yarı uzay değilse tekildir. Bu, ancak ve ancak $C'$ bir yarı uzay değilse, yani $C'$ tekilse geçerlidir.
:::

@fig:mnsr-reduction içindeki koni, mekanizmanın bir çizimidir. Kısım 11.7'nin gösterdiği gibi, $\mathbb{R}^3$ içinde bir en küçükleyen koninin tekil ışını yoktur.

::: figure fig:mnsr-reduction {fig=n20-mnsr-reduction width=0.95}
(a) Tekil bir ışını olan bir koni. (b) Işının bir $p$ noktasındaki büyütme. Limitte koni, $p$ noktasından geçen doğruyla bir çarpıma dönüşür. Doğruya ortogonal kesit, bir eksik boyutta tekil bir konidir.
:::

## Tekil kümenin büyüklüğü

::: lemma lem:mnsr-content (İçerik limitte düşmez) {lean="none: Mathlib has no sets of finite perimeter"}
@thm:mnsr-compactness içindeki gibi $L^1_{\mathrm{loc}}(U)$ içinde $E_j \to E$ olsun, $K \subset U$ kompakt ve $s > 0$ olsun. O hâlde
$$ \limsup_{j \to \infty} \mathcal{H}^s_\infty\big( \operatorname{sing}(E_j) \cap K \big) \le \mathcal{H}^s_\infty\big( \operatorname{sing}(E) \cap K \big) . $$
$E$, $U$ içinde $\mathcal{H}^s(\operatorname{sing}(E)) > 0$ olan bir en küçükleyen küme ise, $\operatorname{sing}(E)$ kümesinin $\mathcal{H}^s$ ölçüsüne göre hemen her noktasında $\mathcal{H}^s(\operatorname{sing}(C)) > 0$ olan bir $C$ büyütme konisi vardır.
:::

::: proof
$\varepsilon > 0$ olsun. $\operatorname{sing}(E) \cap K$ kümesini, @eq:hcov-hausdorff içindeki toplamın içerikten en çok $\varepsilon$ kadar büyük olduğu sayılabilir çoklukta kümeyle örtün. $s > 0$ olduğundan her kümeyi biraz büyütebiliriz; öyle ki küme açık olur ve toplam en çok $\varepsilon$ kadar artar. $O$ bunların birleşimi olsun. O hâlde bütün büyük $j$ için $\operatorname{sing}(E_j) \cap K \subset O$ olur. Olmasaydı, sonsuz sayıda $j$ için $x_j \in \operatorname{sing}(E_j) \cap K \setminus O$ noktaları ve bunların bir $x \in K \setminus O$ yığılma noktası olurdu. @lem:mnsr-singular-limits gereğince $x \in \operatorname{sing}(E) \cap K \subset O$ olur, bu bir çelişkidir. Bu, ilk iddiayı gösterir.

@prop:hcov-content-density gereğince hemen her $x \in \operatorname{sing}(E)$ için, şunu sağlayan $r_j \to 0$ yarıçapları vardır:
$$ \mathcal{H}^s_\infty\big( \operatorname{sing}(E) \cap \overline{B}(x, r_j) \big) \ge 2^{-s-1} \omega_s r_j^s . $$ {#eq:mnsr-content-point}
$E_{x,r_j}$ dizisinin bir alt dizisi bir $C$ büyütme konisine yakınsar. $\operatorname{sing}(E_{x,r_j}) \cap \overline{B}(0, 1)$ kümelerinin içeriği en az $2^{-s-1} \omega_s$ kadardır. İlk iddia gereğince $\operatorname{sing}(C) \cap \overline{B}(0, 1)$ kümesinin içeriği de en az bu kadardır ve $\mathcal{H}^s \ge \mathcal{H}^s_\infty$ olur.
:::

$\mathcal{H}^s$ ölçüsünün ilk özelliği yoktur: zikzak biçiminde dizilmiş, uzunluğu $1$ olan doğru parçaları daha kısa bir doğru parçasına yaklaşabilir. İçerik yalnızca örtüleri görür ve limitin bir açık örtüsü, dizinin ilerisindeki bütün kümeleri örter.

::: theorem thm:mnsr-dimension-reduction (Boyut indirgeme) {lean="none: Mathlib has no sets of finite perimeter"}
$N \ge 2$, $\mathbb{R}^k$ uzayının $2 \le k < N$ için hiçbir tekil en küçükleyen koni içermediği bir sayı olsun. $E$, bir $U \subset \mathbb{R}^n$ açık kümesinde bir en küçükleyen küme olsun, $n \ge 2$.

1. $n < N$ ise $\operatorname{sing}(E) = \emptyset$ olur.
2. $n = N$ ise $\operatorname{sing}(E)$ kümesinin $U$ içinde yığılma noktası yoktur.
3. $n > N$ ise bütün $s > n - N$ için $\mathcal{H}^s(\operatorname{sing}(E)) = 0$ olur. Bu yüzden $\operatorname{sing}(E)$ kümesinin Hausdorff boyutu en çok $n - N$ olur.
:::

Bu yönteme **Federer boyut indirgemesi** (Federer's dimension reduction) denir.

::: proof
*Madde 1.* Bir $x \in \operatorname{sing}(E)$ noktasındaki bir büyütme konisi, $\mathbb{R}^n$ içinde bir en küçükleyen konidir ve @lem:mnsr-singular-limits gereğince tekildir. Ama böyle bir koni yoktur.

*Madde 2.* $x_j \in \operatorname{sing}(E)$, $x_j \ne x$ ve $x_j \to x \in U$ olsun. O hâlde $x \in \operatorname{sing}(E)$ olur. $r_j = |x_j - x|$ olsun. Bir alt dizi için $E_{x,r_j}$, $\mathbb{R}^N$ içindeki bir $C$ en küçükleyen konisine yakınsar ve birim kürenin $\frac{x_j - x}{r_j}$ noktaları bir $p$ noktasına yakınsar. @lem:mnsr-singular-limits gereğince $p \in \operatorname{sing}(C)$ ve $p \ne 0$ olur. $N = 2$ için bu, @lem:mnsr-split içindeki madde 1 ile çelişir. $N \ge 3$ için o lemmanın 2. maddesi $\mathbb{R}^{N-1}$ içinde bir tekil en küçükleyen koni verir, bu bir çelişkidir.

*Madde 3.* Önce $k \ge 3$ ve $\sigma > 1$ olsun ve $C$, $\mathbb{R}^k$ içinde $\mathcal{H}^\sigma(\operatorname{sing}(C)) > 0$ olan bir en küçükleyen koni olsun. $\mathbb{R}^{k-1}$ içinde $\mathcal{H}^{\sigma - 1}(\operatorname{sing}(C')) > 0$ olan bir $C'$ en küçükleyen konisinin var olduğunu iddia ediyoruz. $0$ noktası $\mathcal{H}^\sigma$ için sıfır ölçülü bir kümedir. Bu yüzden @lem:mnsr-content gereğince $\operatorname{sing}(C)$ içinde, $\mathcal{H}^\sigma(\operatorname{sing}(C^*)) > 0$ olan bir $C^*$ büyütme konisine sahip bir $p \ne 0$ noktası vardır. @lem:mnsr-split gereğince $\operatorname{sing}(C^*) = \operatorname{sing}(C') \times \mathbb{R}$ olur. $\mathcal{H}^{\sigma-1}(\operatorname{sing}(C')) = 0$ olduğunu varsayalım. O hâlde $\operatorname{sing}(C')$ kümesinin, çapları en çok $d_i$ olan $A_i$ kümeleriyle bir örtüsü vardır; burada $0 < d_i \le 1$ ve $\sum_i d_i^{\sigma-1} < \varepsilon$ olur. Her $i$ için, $J$ uzunluğu $d_i$ olan bir aralık olmak üzere, en çok $2 / d_i$ tane $A_i \times J$ kümesi $A_i \times [0, 1]$ kümesini örter ve bunların çapları en çok $\sqrt2 \, d_i$ olur. Şimdi
$$ \sum_i \frac{2}{d_i} \big( \sqrt2 \, d_i \big)^\sigma = 2^{1 + \sigma/2} \sum_i d_i^{\sigma-1} < 2^{1 + \sigma/2} \, \varepsilon . $$ {#eq:mnsr-product-cover}
Bu yüzden $\operatorname{sing}(C') \times [0, 1]$, $\mathcal{H}^\sigma$ için sıfır ölçülü bir kümedir ve $\operatorname{sing}(C') \times \mathbb{R}$ de öyledir. Bu bir çelişkidir.

Şimdi en az bir $s > n - N$ için $\mathcal{H}^s(\operatorname{sing}(E)) > 0$ olduğunu varsayalım. @lem:mnsr-content gereğince $\mathbb{R}^n$ içinde, tekil kümesinin $\mathcal{H}^s$ için ölçüsü pozitif olan bir en küçükleyen koni vardır. İddiayı $n - N$ kez, $k = n, n - 1, \dots, N + 1$ için uygularız. Bu adımlarda $\sigma$ üssü en az $s - (n - N) + 1 > 1$ olur. Sonunda $\mathbb{R}^N$ içinde, $\sigma = s - (n - N) > 0$ için $\mathcal{H}^\sigma(\operatorname{sing}(C)) > 0$ olan bir $C$ en küçükleyen konisi elde ederiz. Bu yüzden $\operatorname{sing}(C)$ bir $p \ne 0$ noktasını ve onunla birlikte bütün $\frac1j p$ noktalarını içerir. Bunların yığılma noktası $0$'dır, bu da madde 2 ile çelişir.
:::

*Bu sınır en iyisi midir?* $\mathbb{R}^N$ uzayının bir $C$ tekil en küçükleyen konisi olduğunu varsayalım. Madde 2 gereğince tekil kümesi $\{ 0 \}$ olur. O hâlde @lem:mnsr-product gereğince $C \times \mathbb{R}^m$, $\mathbb{R}^{N+m}$ içinde bir en küçükleyen kümedir ve tekil kümesi, boyutu $m$ olan $\{ 0 \} \times \mathbb{R}^m$ düzlemidir. Bu yüzden madde 3, $N$ cinsinden olabilecek en iyi sonuçtur. İspat yalnızca dört olgu kullanır: kompaktlık, monoton bir oran, büyütmesi düz olan noktalarda düzgünlük ve @eq:mnsr-translate içindeki parçalanma. Bu olguların geçerli olduğu başka varyasyonel problemler için de aynı biçimde işler.

::: check chk:mnsr-dimension-reduction
1. @thm:mnsr-dimension-reduction içindeki madde 2 neden madde 3'ün $n - N = 0$ olan bir durumu değildir?
2. Madde 3'ün ispatı, $s - (n - N)$ sayısının yalnızca negatif olmamasını değil, pozitif olmasını nerede kullanır?
3. Birinin $\mathbb{R}^k$ içinde bir tekil en küçükleyen koni bulduğunu varsayalım. Bu, $N$ hakkında ne söyler?
:::
