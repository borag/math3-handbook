---
title: "Durağan süreçler"
source: content/P4-stochastic-processes/09-gaussian-processes/03-gpr-stationary.md
source_hash: "c23d2ad2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $T$; $\mathbb{R}$, $[0, \infty)$ ya da $\mathbb{Z}$'dir.

::: definition def:gpr-stationary (Durağan süreç)
Bütün $n$'ler, bütün $t_1, \ldots, t_n \in T$ ve her $i$ için $t_i + h \in T$ olan bütün $h$'ler için $(X_{t_1 + h}, \ldots, X_{t_n + h})$ ve $(X_{t_1}, \ldots, X_{t_n})$ vektörlerinin dağılımı aynıysa $(X_t)_{t \in T}$ sürecine **durağan süreç** (stationary process) denir. Buna kesin durağan da denir.
:::

::: lean def:gpr-stationary
:::

::: definition def:gpr-weakly-stationary (Zayıf durağan süreç)
Bütün $t$'ler için $\mathbb{E}[X_t^2] < \infty$ ise, $\mathbb{E}[X_t]$ ortalaması $t$'ye bağlı değilse ve farkın bir $r$ fonksiyonu için $\operatorname{Cov}(X_s, X_t) = r(t - s)$ ise gerçek bir $(X_t)_{t \in T}$ sürecine **zayıf durağan süreç** (weakly stationary process) denir.
:::

::: lean def:gpr-weakly-stationary
:::

$r$ fonksiyonuna da $X$'in kovaryansı denir. $r$ çift fonksiyondur, $r(0)$ her $X_t$'nin varyansıdır ve Cauchy-Schwarz eşitsizliği gereğince $|r(h)| \le r(0)$'dır.

::: proposition prop:gpr-stationary (İki tür durağanlık) {lean="none: this library has not stated the part on Gaussian processes yet"}
1. $\mathbb{E}[X_t^2] < \infty$ olan durağan bir süreç zayıf durağandır.
2. Zayıf durağan bir Gauss süreci durağandır.
:::

::: proof
1. $X_t$'nin dağılımı ve $(X_s, X_t)$'nin dağılımı ortak bir kaydırma altında değişmez, dolayısıyla ortalama sabittir ve kovaryans yalnızca $t - s$'ye bağlıdır.
2. $(X_{t_i + h})_i$ ve $(X_{t_i})_i$ vektörleri Gauss vektörleridir. Ortalama vektörleri aynıdır ve elemanları $r(t_j - t_i)$ olan kovaryans matrisleri de aynıdır. Dolayısıyla dağılımları aynıdır (@def:lind-gaussian-vector).
:::

Madde 2 Gauss varsayımını gerektirir. $X_t$, $t \in \mathbb{Z}$, bağımsız olsun; çift sayı olan $t$'ler için dağılımı $\mathcal{N}(0, 1)$ olsun, tek sayı olan $t$'ler için ise $\pm 1$ değerlerinin her birini $\frac12$ olasılıkla alsın. Ortalama $0$'dır ve $r(h) = \mathbf{1}\{h = 0\}$'dır, ama $X_0$ ile $X_1$'in dağılımları farklıdır.

## Spektral ölçü

$\mathbb{R}$ üzerindeki olanaklı sürekli $r$ fonksiyonları P3'ün Bochner teoreminden çıkar. $\mathbb{R}$ üzerindeki bir $\mu$ ölçüsüne, bütün $A$ Borel kümeleri için $\mu(-A) = \mu(A)$ olduğunda simetrik denir.

::: theorem thm:gpr-spectral (Durağan bir kovaryansın spektral gösterimi) {lean="none: Bochner's theorem is not in Mathlib"}
$r \colon \mathbb{R} \to \mathbb{R}$ sürekli olsun. O zaman $r$, ancak ve ancak aşağıdaki eşitliği sağlayan, $\mathbb{R}$ üzerinde sonlu ve simetrik bir $\mu$ Borel ölçüsü varsa $\mathbb{R}$ üzerinde zayıf durağan bir sürecin kovaryansıdır:
$$ r(t) = \int_{\mathbb{R}} \cos(tx) \, \mu(dx) \qquad (t \in \mathbb{R}) . $$ {#eq:gpr-spectral}
$\mu$ ölçüsü biriciktir ve $\mu(\mathbb{R}) = r(0)$'dır. Ayrıca $\int_{\mathbb{R}} |r(t)| \, dt < \infty$ ise $\mu$'nün sınırlı ve sürekli olan şu yoğunluğu vardır:
$$ f(x) = \frac{1}{2\pi} \int_{\mathbb{R}} e^{-itx} r(t) \, dt = \frac1\pi \int_0^\infty \cos(tx) \, r(t) \, dt . $$ {#eq:gpr-spectral-density}
:::

::: proof
@eq:gpr-spectral eşitliğinin geçerli olduğunu varsayın. $\mu$'nün simetrisi gereğince $\sin(tx)$'in integrali $0$'dır, dolayısıyla $r(t) = \int e^{itx} \mu(dx)$'tir. O zaman gerçek $a_j$'ler için
$$ \sum_{j, k} a_j a_k \, r(t_j - t_k) = \int_{\mathbb{R}} \Big| \sum_j a_j e^{i t_j x} \Big|^2 \mu(dx) \ge 0 , $$
ve $r$ çift fonksiyondur. Dolayısıyla $K(s, t) = r(t - s)$ bir kovaryans fonksiyonudur ve @thm:gpr-existence, kovaryansı bu olan merkezlenmiş bir Gauss süreci verir.

Tersine, $r$ zayıf durağan bir sürecin kovaryansı olsun. $r(0) = 0$ ise $r = 0$'dır ve $\mu(\mathbb{R}) = r(0)$ olduğundan $\mu = 0$ biricik seçenektir. $r(0) > 0$ ve $g = r / r(0)$ olsun. O zaman $g$ süreklidir ve $g(0) = 1$'dir. Bochner teoremi, $z_j = a_j + i b_j$ karmaşık sayıları için bir eşitsizlik gerektirir. $g$ çift fonksiyon olduğundan
$$ \sum_{j, k} g(t_j - t_k) z_j \overline{z_k} = \sum_{j, k} g(t_j - t_k) (a_j a_k + b_j b_k) \ge 0 , $$
çünkü $b_j a_k - a_j b_k$ içeren terimler ikişer ikişer birbirini götürür. @prop:chf-bochner gereğince $g$, bir $\nu$ dağılımının karakteristik fonksiyonudur. $\nu(-A)$ dağılımının karakteristik fonksiyonu $\overline{g} = g$'dir, dolayısıyla bu dağılım @thm:chf-uniqueness gereğince $\nu$'dür. Demek ki $\nu$ simetriktir, $g(t) = \int \cos(tx) \, \nu(dx)$'tir ve $\mu = r(0) \nu$, @eq:gpr-spectral eşitliğini sağlar.

Biriciklik için: @eq:gpr-spectral eşitliğini sağlayan her $\mu$'nün toplam kütlesi $r(0)$'dır ve $\mu / r(0)$, karakteristik fonksiyonu $g$ olan bir dağılımdır. $\nu$'nün yoğunluğunu @prop:chf-density verir, ikinci biçim ise $r$'nin çift fonksiyon olmasını kullanır.
:::

::: definition def:gpr-spectral-measure (Spektral ölçü)
$X$, $\mathbb{R}$ üzerinde, kovaryansı $r$ sürekli olan zayıf durağan bir süreç olsun. Bu türden bir $X$ için @thm:gpr-spectral teoremindeki $\mu$ ölçüsüne **durağan sürecin spektral ölçüsü** (spectral measure of a stationary process) denir. $\mu$'nün bir $f$ yoğunluğu varsa $f$, $X$'in spektral yoğunluğudur.
:::

::: lean def:gpr-spectral-measure
:::

::: example ex:gpr-spectral-pairs (Üç spektral ölçü)
1. $\lambda > 0$ olmak üzere $r(t) = e^{-\lambda |t|}$ için spektral yoğunluk $\lambda / (\pi (\lambda^2 + x^2))$'dir. $\lambda = 1$ için bu, Cauchy yoğunluğudur (@ex:chf-laplace-cauchy); genel durumu $t \mapsto \lambda t$ ölçeklemesi verir.
2. $r(t) = e^{-t^2/(2\ell^2)}$ için spektral ölçü, karakteristik fonksiyonu $r$ olan $\mathcal{N}(0, 1/\ell^2)$'dir. Büyük bir $\ell$ uzunluğu düşük frekanslar demektir.
3. $x > 0$ olmak üzere $r(t) = \cos(xt)$ için spektral ölçünün $x$ ve $-x$ noktalarının her birinde $\frac12$ kütlesi vardır. Daha genel olarak, $c_k, x_k > 0$ olmak üzere, $\mu$'nün $k \le n$ için $\pm x_k$'de $\frac12 c_k$ kütleleri olsun. Bağımsız standart normal $A_k$, $B_k$ için
$$ X_t = \sum_{k=1}^{n} \sqrt{c_k} \, \big( A_k \cos(x_k t) + B_k \sin(x_k t) \big) $$ {#eq:gpr-finite-spectrum}
süreci bir Gauss sürecidir ve kovaryansı $\sum_k c_k \cos(x_k (t - s))$'dir.
:::

3'te süreç, bağımsız dalgaların toplamıdır ve açısal frekansı $x_k$ olan dalganın varyansa katkısı $c_k$'dir. Genel spektral ölçü, $r(0)$ varyansını bütün frekanslara yayar (@fig:gpr-spectral).

::: figure fig:gpr-spectral {fig=p4-gpr-spectral width=1.0 panels=2}
$r(0) = 1$ olan iki kovaryans ve spektral yoğunlukları. (a)'da $e^{-|t|}$'nin $0$'da bir köşesi vardır, $e^{-t^2/2}$ ise orada pürüzsüzdür. (b)'de birincisinin yoğunluğu, yüksek frekanslarda çok kütlesi olan Cauchy yoğunluğu, ikincisininki standart normal yoğunluktur.
:::

Sürecin ne kadar pürüzlü olduğuna $\mu$'nün kuyruğu karar verir. @eq:gpr-variogram gereğince
$$ \mathbb{E}\Big[ \Big( \frac{X_{t+h} - X_t}{h} \Big)^2 \Big] = \int_{\mathbb{R}} \frac{2 (1 - \cos(hx))}{h^2} \, \mu(dx) \to \int_{\mathbb{R}} x^2 \, \mu(dx) \qquad (h \to 0) . $$ {#eq:gpr-slope}
İntegrali alınan fonksiyon en çok $x^2$'dir ve $x^2$'ye yakınsar. Dolayısıyla limit, sağ taraf sonluysa baskın yakınsaklıkla, sonsuzsa Fatou lemmasıyla geçerlidir. Kareli üstel için limit $1/\ell^2$'dir. $e^{-\lambda |t|}$ için sonsuzdur: fark bölümlerinin kareler ortalamasında limiti yoktur.

Spektral ölçüsünün, bir aralık üzerinde pozitif olan bir yoğunluğu bulunan bir $r$ kovaryansı, kesin anlamda pozitif tanımlıdır. Nedeni şudur: farklı $t_j$'lerle $\sum_j a_j e^{i t_j x}$ toplamı $x$'e göre analitiktir ve bir aralık üzerinde $0$ ise bütün $a_j$'ler $0$'dır. Dolayısıyla @fig:gpr-spectral içindeki iki kovaryansın matrisleri farklı anlar için tersinirdir.

::: pitfall pit:gpr-white-noise (Durağan bir kovaryansın spektral ölçüsü olmayabilir)
$r$'nin sürekliliği bir varsayımdır. Bağımsız standart normal $X_t$ değişkenleri, $t \in \mathbb{R}$, $r(t) = \mathbf{1}\{t = 0\}$ olan durağan bir Gauss süreci oluşturur. Hiçbir $\mu$ ölçüsü bu $r$ için @eq:gpr-spectral eşitliğini sağlamaz, çünkü sağ taraf $t$'ye göre süreklidir.
:::

::: check chk:gpr-stationary
1. $[0, \infty)$ üzerindeki Brown hareketi zayıf durağan mıdır?
2. Zayıf durağan bir sürecin spektral ölçüsü $3 \delta_0$'dır. Değerleri hakkında ne biliyorsunuz?
3. $r(t) = \max(1 - |t|, 0)$, $\mathbb{R}$ üzerinde bir kovaryans mıdır? @eq:gpr-spectral-density ifadesini hesaplayın.
:::
