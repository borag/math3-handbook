---
title: "Iraksaklık"
source: content/N8-fourier-analysis/02-convergence-summability/08-fejr-divergence.md
source_hash: "dccfe26e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, serisi $0$'da ıraksayan sürekli bir fonksiyonu elle kurar. Fejér'i izler [@fejer1910]; ilk örnek du Bois-Reymond'undu [@duboisreymond1876].

Sup normunda küçük olan, ama $0$'da büyük kısmi toplamları olan bloklar toplarız. Her blok, A2, Kısım 8.7'deki testere dişinin kısmi toplamı olan
$$ Q_n(\theta) = \sum_{k=1}^{n} \frac{\sin k\theta}{k} , $$
fonksiyonundan kurulur.

::: lemma lem:fejr-sine-sums (Sinüs toplamları sınırlıdır) {lean="none: a bound on a trigonometric sum by a careful estimate; Mathlib has no such bound"}
Her $n \ge 1$ ve her gerçek $\theta$ için $|Q_n(\theta)| \le 1 + \pi$ olur.
:::

::: proof
$Q_n$ tek fonksiyondur, periyodu $2\pi$'dir ve $0$ ile $\pi$'de sıfırdır, dolayısıyla $0 < \theta < \pi$ olsun. $m$, $m \ge \frac{1}{\theta}$ olan en küçük tam sayı olsun; o zaman $m \ge 1$'dir ve her $k < m$ için $k < \frac1\theta$ olur.

Baş. $k < m$ için $|\sin k\theta| \le k\theta$'dır, dolayısıyla her terim mutlak değerce en çok $\theta$'dır. Böyle $m - 1 < \frac{1}{\theta}$ terim vardır, dolayısıyla toplamları en çok $1$'dir.

Kuyruk. $k \ge m$ için $T_k = \sum_{j=m}^{k} \sin j\theta$ olsun. Çarpım formülü $2 \sin \frac{\theta}{2} \sin j\theta = \cos (j - \frac12)\theta - \cos (j + \frac12)\theta$ verir, dolayısıyla toplam teleskopik olarak sadeleşir ve $\sin \frac{\theta}{2} \ge \frac{\theta}{\pi}$ ile şu elde edilir:
$$ |T_k| = \Big| \frac{\cos (m - \frac12)\theta - \cos (k + \frac12)\theta}{2 \sin \frac{\theta}{2}} \Big| \le \frac{1}{\sin \frac{\theta}{2}} \le \frac{\pi}{\theta} . $$
$\sin k\theta = T_k - T_{k-1}$ ve $T_{m-1} = 0$ ile kısmi toplama, $n \ge m$ için şunu verir:
$$ \sum_{k=m}^{n} \frac{\sin k\theta}{k} = \sum_{k=m}^{n-1} T_k \Big( \frac1k - \frac{1}{k + 1} \Big) + \frac{T_n}{n} . $$
$\frac1k - \frac{1}{k+1}$ ağırlıkları pozitiftir ve $\frac1n$ ile birlikte toplamları $\frac1m$'dir. Demek ki kuyruk en çok $\frac{\pi}{\theta m} \le \pi$'dir.
:::

## Bloklar

$m > n \ge 1$ tam sayıları için şu tanımlansın:
$$ B_{m,n}(\theta) = 2 \sin (m\theta) \, Q_n(\theta) = \sum_{k=1}^{n} \frac{\cos (m - k)\theta - \cos (m + k)\theta}{k} , $$ {#eq:fejr-block}
burada ikinci biçim $2 \sin m\theta \sin k\theta = \cos (m - k)\theta - \cos (m + k)\theta$ eşitliğinden gelir. Bundan üç olgu çıkar.

1. @lem:fejr-sine-sums gereğince her yerde $|B_{m,n}| \le 2(1 + \pi)$'dir ve $B_{m,n}(0) = 0$'dır.
2. $B_{m,n}$'nin frekansları $m - n \le |j| \le m + n$ içindedir. Demek ki $N < m - n$ için $S_N B_{m,n} = 0$ ve $N \ge m + n$ için $S_N B_{m,n} = B_{m,n}$ olur.
3. $S_m B_{m,n}$, frekansı $m$'den küçük olan $\cos (m - k)\theta$ terimlerini tutar, $\cos (m + k)\theta$ terimlerini atar. Demek ki şu elde edilir:
$$ S_m B_{m,n}(0) = \sum_{k=1}^{n} \frac1k \ge \log (n + 1) , $$
bu, toplamın $\int_1^{n+1} \frac{dx}{x}$ ile karşılaştırılmasından çıkar.

::: theorem thm:fejr-divergent (Fejér'in serisi ıraksayan sürekli fonksiyonu) {lean="none: Fejér's construction of a continuous function with a divergent Fourier series is not in Mathlib"}
$q \ge 1$ için $n_q = 2^{q^3}$ ve $m_q = 2 n_q$ olsun; ayrıca şunu alın:
$$ f(\theta) = \sum_{q=1}^{\infty} \frac{1}{q^2} B_{m_q, n_q}(\theta) . $$
O zaman $f$ çember üzerinde süreklidir, $f(0) = 0$'dır ve her $q$ için $S_{m_q} f(0) \ge q \log 2$ olur. Demek ki $f$'nin Fourier serisi $0$'da ıraksar.
:::

::: proof
1\. olgu gereğince $q$-uncu terim mutlak değerce en çok $\frac{2(1 + \pi)}{q^2}$'dir ve $\sum \frac{1}{q^2} < \infty$'dur. Weierstrass testi gereğince seri düzgün yakınsar, dolayısıyla $f$ süreklidir; her blok $0$'da sıfır olduğundan $f(0) = 0$'dır.

Düzgün yakınsaklık, katsayıların terim terim alınmasına izin verir: $B_q = B_{m_q, n_q}$ olmak üzere $\hat f(j) = \sum_q \frac{1}{q^2} \hat B_q(j)$ olur. 2. olgu gereğince $B_q$'nun frekansları $n_q \le |j| \le 3 n_q$ içindedir. Bu bantlar ayrıktır, çünkü $3 n_q < n_{q+1}$, $3 < 2^{3q^2 + 3q + 1}$ demektir ve bu, $q \ge 1$ için geçerlidir. Demek ki her $\hat f(j)$'ye en çok bir blok katkıda bulunur ve $S_N f = \sum_q \frac{1}{q^2} S_N B_q$ olur; bu, sıfırdan farklı sonlu sayıda terimi olan bir toplamdır.

$q$'yu sabitleyin ve $N = m_q = 2 n_q$ alın. $p < q$ için $B_p$'nin bandı $3 n_p < n_q \le N$'de biter, dolayısıyla $S_N B_p = B_p$'dir ve bu $0$'da sıfırdır. $p > q$ için $B_p$'nin bandı $n_p > 3 n_q > N$'de başlar, dolayısıyla $S_N B_p = 0$'dır. Yalnızca $p = q$ kalır ve 3. olgu gereğince şu elde edilir:
$$ S_{m_q} f(0) = \frac{1}{q^2} \sum_{k=1}^{n_q} \frac1k \ge \frac{\log (n_q + 1)}{q^2} \ge \frac{q^3 \log 2}{q^2} = q \log 2 . $$
:::

@fig:fejr-divergence içindeki resim $f$'nin $0$'daki kısmi toplamlarını gösteriyor. $N = n_q$ ile $N = 3 n_q$ arasında $q$ numaralı blok onları $0$'dan $\frac{1}{q^2} \sum_{k \le n_q} \frac1k$ tepesine çıkarır ve geri indirir. Tepeler yavaş büyür; dördüncüsü $N = 2^{65}$ gerektirir. Yine de Fejér teoremi gereğince $\sigma_N f(0) \to 0$ olur.

::: figure fig:fejr-divergence {fig=n8-fejr-divergence width=0.95}
(a) $2^{66}$'ya kadar $N$ için, Fejér'in fonksiyonunun $S_N f(0)$ kısmi toplamları $\log_2 N$'ye göre. Her blok $[q^3, q^3 + \log_2 3]$ üzerinde bir sivri uç verir. (b) $q = 1, \dots, 8$ için $S_{m_q} f(0)$ tepeleri, $q \log 2$ alt sınırıyla birlikte; tepeler $q \le 4$ için $1.5$, $1.53$, $2.14$ ve $2.81$'dir.
:::

## Operatör olarak kısmi toplamlar

$L^1(\mathbb{T})$ üzerinde, $C(\mathbb{T})$ üzerinde olduğu gibi, $S_N$'nin normu $L_N$'dir: Tonelli teoremi gereğince $\lVert D_N * f \rVert_1 \le L_N \lVert f \rVert_1$'dir ve $\lVert F_M \rVert_1 = 1$ olmak üzere $M \to \infty$ iken $S_N F_M = \sigma_M D_N \to D_N$ yakınsaması düzgündür. $L_N \to \infty$ olduğundan Banach-Steinhaus teoremi (@thm:omap-banach-steinhaus), kısmi toplamları $L^1$'de yakınsamayan bir $f \in L^1(\mathbb{T})$ verir. $L^2$'de kısmi toplamlar her zaman yakınsar: $S_N f$, $f$'nin $|n| \le N$ olan $e^{in\theta}$'ların germesi üzerine ortogonal izdüşümüdür ve sistem tamdır (@thm:hilb-trig-complete). $1 < p < \infty$ için $L^p$'de de yakınsarlar; bu, Bölüm 6'nın ifade ettiği M. Riesz teoreminin bir sonucudur.

## Hemen her yerde

::: remark rem:fejr-kolmogorov (Kolmogorov'un örneği, ispatsız)
Fourier serisi hemen her noktada ıraksayan bir $f \in L^1(\mathbb{T})$ vardır. Andrey Kolmogorov onu 1923'te, henüz öğrenciyken buldu [@kolmogorov1923] ve 1926'da her noktada ıraksayan bir seriye iyileştirdi. Katznelson'ın kitabı bir ispat verir [@katznelson2004, Bölüm II].
:::

::: remark rem:fejr-carleson (Carleson teoremi, ispatsız)
$f \in L^2(\mathbb{T})$ ise hemen her yerde $S_N f \to f$ olur. Bu, Lusin'in problemiydi ve Lennart Carleson onu 1966'da çözdü [@carleson1966]. Özel olarak, her sürekli fonksiyonun Fourier serisi hemen her yerde yakınsar.
:::

::: check chk:fejr-divergence
1. $B_{3,1}$ ve $B_{4,2}$'yi kosinüslerin toplamları olarak yazın ve $S_3 B_{3,1}(0)$ ile $S_4 B_{4,2}(0)$ değerlerini hesaplayın.
2. @thm:fejr-divergent ispatında blokların bantları neden ayrık olmalıdır?
3. Kolmogorov'un fonksiyonu integrallenebilirdir. Carleson teoremi ona neden uygulanmaz?
:::
