---
title: "Çok boyut ve yollar uzayı"
source: content/P4-stochastic-processes/10-brownian-construction/07-bmc-dimensions.md
source_hash: "479bca62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^d$'nin her eksenine bir gerçek Brown hareketi koyun. Sonuç eksenleri hatırlamaz.

::: definition def:bmc-brownian-rd ($\mathbb{R}^d$'de Brown hareketi)
Değerleri $\mathbb{R}^d$'de olan bir $B = (B^1, \ldots, B^d)$ sürecine, $B^1, \ldots, B^d$ koordinatları bağımsız Brown hareketleriyse **d boyutlu Brown hareketi** (d-dimensional Brownian motion) denir. $x \in \mathbb{R}^d$ için $x + B$ süreci, bu hareketin $x$'te başlatılmış hâlidir.
:::

::: lean def:bmc-brownian-rd
:::

Böyle bir süreç vardır: her biri bir Brown hareketi taşıyan $d$ olasılık uzayının çarpımının koordinatlarını alın. $s < t$ için $B_t - B_s$ artımının yoğunluğu $(2 \pi (t - s))^{-d/2} e^{-\lvert x \rvert^2 / (2 (t - s))}$'dir. Yoğunluk yalnızca $\lvert x \rvert$ uzunluğuna bağlıdır ve bu simetri bütün yol için geçerlidir.

::: proposition prop:bmc-rotation (Dönmeler) {lean="none: the proof needs joint Gaussianity of independent Gaussian processes, which Mathlib does not have"}
$B$ bir $d$ boyutlu Brown hareketi ve $Q$ bir $d \times d$ ortogonal matris olsun. O zaman $(Q B_t)_{t \ge 0}$ bir $d$ boyutlu Brown hareketidir. Özel olarak her $u$ birim vektörü için $\langle u, B_t \rangle$ bir gerçek Brown hareketidir.
:::

::: proof
$W_t = Q B_t$ olsun. $W$'nin hemen hemen her yolu süreklidir. Sonlu sayıda $t_1, \ldots, t_m$ anı için $B^i_{t_k}$ değişkenleri bir Gauss vektörü oluşturur, çünkü $d$ bağımsız Gauss vektöründen gelirler. Dolayısıyla onlara doğrusal bağlı olan $W^i_{t_k}$ değişkenleri de bir Gauss vektörü oluşturur (@prop:lind-gaussian-linear). Kovaryansları şudur:
$$ \operatorname{Cov}(W^i_s, W^j_t) = \sum_{k, l} Q_{ik} Q_{jl} \operatorname{Cov}(B^k_s, B^l_t) = \sum_k Q_{ik} Q_{jk} \min(s, t) = \begin{cases} \min(s, t) & i = j , \\ 0 & i \ne j , \end{cases} $$
çünkü $Q Q^{\mathsf T}$ birim matristir. $i = j$ için bu, her $W^i$'nin bir Brown hareketi olduğunu gösterir. Bağımsızlık için $i \ge 2$'yi sabitleyin. @prop:lind-uncorrelated-independent gereğince $W^i$'nin sonlu sayıda andaki değerleri, $W^1, \ldots, W^{i-1}$'in sonlu sayıda andaki değerlerinden bağımsızdır. Böyle olaylar iki σ-cebiri üreten π-sistemleri oluşturur, dolayısıyla @thm:indep-pi-system gereğince $W^i$, $(W^1, \ldots, W^{i-1})$'den bağımsızdır. Bu, $i = 2, \ldots, d$ için geçerlidir, dolayısıyla bütün koordinatlar bağımsızdır.

Bir $u$ birim vektörü için, birinci satırı $u$ olan ortogonal bir $Q$ alın.
:::

@fig:bmc-planar içindeki resim düzlemde bir yolu ve onun bir dönmesini gösterir.

::: figure fig:bmc-planar {fig=p4-bmc-planar width=1.0 panels=2}
$[0, 1]$ üzerinde, $2^{12}$ adımlı, simüle edilmiş bir düzlemsel Brown yolu, numpy tohumu $8$ ile. (a) $0$'daki başlangıcı ve sonu işaretlenmiş yol. (b) $0$ çevresinde $60$ derece döndürülmüş aynı yol. @prop:bmc-rotation gereğince iki resim de aynı dağılımdan gelir.
:::

::: example ex:bmc-direction (Yön düzgün dağılır)
$d = 2$ ve $t > 0$ olsun. $B_t$'nin dağılımını hiçbir dönme değiştirmez. Dolayısıyla $B_t$'nin açısı çember üzerinde düzgündür ve $\lvert B_t \rvert$'den bağımsızdır. Uzunluk için, yoğunlukta kutupsal koordinatlarla, $\mathbb{P}(\lvert B_t \rvert > r) = e^{-r^2/(2t)}$'dir.
:::

## Yollar uzayı

$C = C[0, \infty)$, sürekli $w \colon [0, \infty) \to \mathbb{R}$ fonksiyonlarının kümesi olsun ve metriği şu olsun:
$$ \rho(v, w) = \sum_{n=1}^\infty 2^{-n} \min\Big(1, \max_{0 \le t \le n} \lvert v(t) - w(t) \rvert\Big) . $$ {#eq:bmc-path-metric}
O zaman $\rho(w_k, w) \to 0$, ancak ve ancak her $n$ için $[0, n]$ üzerinde, yani her kompakt küme üzerinde, $w_k \to w$ düzgün ise geçerlidir. $\mathcal{C}$, P3'teki gibi, $w \mapsto w(t)$, $t \ge 0$, koordinatlarının $C$ üzerinde ürettiği σ-cebir olsun.

::: proposition prop:bmc-borel-cylinder (Yollar uzayının Borel kümeleri) {lean="none: the Polish metric on the continuous paths on the half line and the equality of the Borel and the cylinder sigma-algebras are long and are not in Lean yet"}
$(C, \rho)$ metrik uzayı tam ve ayrılabilirdir, dolayısıyla $C$ bir Polonya uzayıdır. Borel σ-cebiri $\mathcal{C}$'dir.
:::

::: proof
*Tam.* $(w_k)$, $\rho$ için bir Cauchy dizisi olsun. O zaman her $n$ için $[0, n]$ üzerinde düzgün bir Cauchy dizisidir, dolayısıyla orada sürekli bir fonksiyona düzgün yakınsar (@cor:cmpl-continuous-functions). Farklı $n$'ler için limitler uyuşur ve $\rho(w_k, w) \to 0$ olan bir $w \in C$ tanımlar.

*Ayrılabilir.* Her $n$ için $C[0, n]$ uzayının sayılabilir yoğun bir kümesi vardır (@cor:sw-separable). Onun her $g$ fonksiyonunu $[n, \infty)$ üzerinde $g(n)$ sabitiyle sürdürün ve $A_n \subseteq C$ bu fonksiyonların kümesi olsun. $A_n$'lerin $A$ birleşimi sayılabilirdir. $w \in C$ ve $\varepsilon > 0$ olsun. $2^{-n} < \varepsilon/2$ olan bir $n$ ve $[0, n]$ üzerinde $\lvert g - w \rvert < \varepsilon/2$ olan bir $g \in A_n$ seçin. O zaman $\rho(g, w) < \varepsilon/2 + \sum_{j > n} 2^{-j} < \varepsilon$'dur. Dolayısıyla $A$ yoğundur.

*Borel kümeleri.* Her $w \mapsto w(t)$ koordinatı $\rho$ için süreklidir, dolayısıyla Borel ölçülebilirdir ve $\mathcal{C}$, Borel σ-cebirinin içindedir. Tersine, $v \in C$'yi sabitleyin. Fonksiyonlar sürekli olduğundan
$$ \max_{0 \le t \le n} \lvert v(t) - w(t) \rvert = \sup \{ \lvert v(q) - w(q) \rvert : q \in [0, n] \text{ rasyonel} \} $$
ifadesi, $w$'nin sayılabilir sayıda $\mathcal{C}$-ölçülebilir fonksiyonunun bir supremumudur. Dolayısıyla $w \mapsto \rho(v, w)$, $\mathcal{C}$-ölçülebilirdir ve her açık yuvar $\mathcal{C}$'dedir. $G$ açık bir küme olsun. Ayrılabilir bir uzayda $G$, içindeki, merkezleri $A$'da ve yarıçapları rasyonel olan yuvarların birleşimidir. Bu sayılabilir bir birleşimdir, dolayısıyla $G \in \mathcal{C}$'dir.
:::

P3 son iddiayı ispatsız ifade etti. Şimdi $\mathbb{W}$ Wiener ölçüsü (@def:brown-wiener-measure) bir Polonya uzayı üzerinde bir dağılımdır ve P3, Bölüm 5'in zayıf yakınsaklık teorisi ona uygulanır. Kitabın son kesimi bunu rastgele yürüyüşlerin limiti için kullanır.

Bunu Kısım 1.6 ile karşılaştırın. $\mathbb{R}^{[0, \infty)}$'da $C$ kümesi ölçülebilir değildir ve bir yolun ilginç fonksiyonlarından pek azı rastgele değişkendir. $C$'nin kendisinde ise $\mathcal{C}$ her açık kümeyi içerir, dolayısıyla yolun her sürekli fonksiyonu bir rastgele değişkendir. $\max_{0 \le t \le 1} w(t)$ ve $\int_0^1 w(t)^2 \, dt$ örneklerdir. Bütün yolları sürekli olan bir $X$ süreci, $C$'nin tek bir rastgele elemanıyla aynı şeydir: $\omega \mapsto X(\omega)$ dönüşümü, ancak ve ancak her $X_t$ bir rastgele değişkense $\mathcal{C}$ için ölçülebilirdir.

Aynı ispat, $\lvert \cdot \rvert$ Öklid normu olmak üzere, $C([0, \infty), \mathbb{R}^d)$ uzayı için de işler.

::: check chk:bmc-dimensions
1. $B$ düzlemsel bir Brown hareketi olsun. $(B^1_t + B^2_t)/\sqrt2$'nin ve $B^1_t + 2 B^2_t$'nin dağılımlarını bulun.
2. $\rho(v, w)$'yi $v = 0$ ve $w(t) = t$ için, sonra $v = 0$ ve $w = \frac12$ için hesaplayın.
3. $\{w \in C : w(t) \ge 0 \text{, bütün } t \in [0, 1] \text{ için}\}$ kümesi $\mathcal{C}$'de midir? Bir gerekçeyi koordinatlarla, bir gerekçeyi metrikle verin.
:::
