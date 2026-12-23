---
title: "Dirichlet polinomları"
source: content/T3-analytic-number-theory/10-large-sieve/06-anls-dirichlet-polynomials.md
source_hash: "7b0dccb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n^{-it}$ sayıları, $t$ değişkeninde, frekansları $\log n$ olan dalgalardır. $\log n$'den sonraki boşluk yaklaşık $\frac1n$'dir. @thm:anls-hilbert teoreminin 2. maddesindeki ağırlıkların nedeni budur.

## Ortalama değer

Katsayıları karmaşık olan sonlu bir $D(s) = \sum_{n \le N} a_n n^{-s}$ toplamına **Dirichlet polinomu** (Dirichlet polynomial) denir. Ona $s = it$ doğrusu üzerinde bakarız. Başka bir $s = \sigma + it$ doğrusu $a_n$'yi $a_n n^{-\sigma}$'ya dönüştürür.

::: theorem thm:anls-mean-value (Bir Dirichlet polinomunun ortalama değeri)
Bütün $a_1, \dots, a_N$ karmaşık sayıları, bütün $T_0$ gerçek sayıları ve bütün $T > 0$ için
$$ \Big| \int_{T_0}^{T_0 + T} \Big| \sum_{n \le N} a_n n^{-it} \Big|^2 dt - T \sum_{n \le N} |a_n|^2 \Big| \le 4\pi \sum_{n \le N} (n + 1) |a_n|^2 . $$ {#eq:anls-mean-value}
Demek ki integral, mutlak bir sabitle, $\sum_{n \le N} |a_n|^2 (T + O(n))$'dir.
:::

::: proof
Çarpımı açın. $m = n$ olan terimler $T \sum |a_n|^2$ verir. $m \ne n$ için $a_m \overline{a_n} \, e^{-it(\log m - \log n)}$'nin integrali şudur:
$$ i \, \frac{a_m \overline{a_n} \, e^{-iT_1(\log m - \log n)} - a_m \overline{a_n} \, e^{-iT_0(\log m - \log n)}}{\log m - \log n} , \qquad T_1 = T_0 + T . $$
Demek ki bu terimlerin toplamı, $\lambda_n = \log n$ ve $a_n n^{-iT_1}$ ile $a_n n^{-iT_0}$ katsayılarıyla, @thm:anls-hilbert teoremindeki gibi iki formun farkıdır. $m > n$ için $\log m - \log n \ge \log(1 + \frac1n) \ge \frac1{n + 1}$'dir. Demek ki $\delta_n = \frac1{n + 1}$ alabiliriz. 2. madde gereğince her form en çok $2\pi \sum (n + 1)|a_n|^2$'dir.
:::

## Kritik doğru üzerinde ζ'nın kareler ortalaması

Bölüm 2, $\sigma > \frac12$ için $|\zeta(\sigma + it)|^2$'nin ortalamasını bulur. $\sigma = \frac12$ doğrusu üzerinde $\sum \frac1n$ toplamı ıraksar ve ortalama büyür.

::: theorem thm:anls-zeta-mean-square (Kritik doğru üzerinde kareler ortalaması)
$T \ge 2$ için, mutlak bir sabitle, $\int_0^T |\zeta(\frac12 + it)|^2 \, dt = T \log T + O(T)$ olur.
:::

::: proof
$T \ge 1$ ve $T \le t \le 2T$ olsun. $x = T$ ile @lem:anzf-approximation gereğince
$$ \zeta(\tfrac12 + it) = D(t) + E(t) , \quad D(t) = \sum_{n \le T} n^{-1/2 - it} , \quad E(t) = \frac{T^{1/2 - it}}{-\frac12 + it} + O(T^{-1/2}) . $$
$|{-\frac12} + it| \ge T$ olduğundan bütün aralık üzerinde $E(t) = O(T^{-1/2})$'dir. @thm:anls-mean-value ve @prop:ands-basic-sums gereğince
$$ \int_T^{2T} |D(t)|^2 \, dt = \sum_{n \le T} \frac1n (T + O(n)) = T \log T + O(T) . $$
Ayrıca $\int_T^{2T} |E|^2 = O(1)$'dir. Cauchy-Schwarz eşitsizliği gereğince karışık terimler $O((T \log 2T)^{1/2}) = O(T)$'dir. Demek ki
$$ \int_T^{2T} |\zeta(\tfrac12 + it)|^2 \, dt = T \log T + O(T) \quad\text{şunun için: } T \ge 1 . $$ {#eq:anls-dyadic}
Şimdi $T \ge 2$ olsun ve $J$, $1 \le 2^{-J} T < 2$ olan tam sayı olsun. @eq:anls-dyadic eşitliğini $2^{-1}T, 2^{-2}T, \dots, 2^{-J}T$ için kullanırız. $[2^{-J}T, T]$ üzerindeki integral şudur:
$$ \sum_{j = 1}^J \big(2^{-j} T (\log T - j \log 2) + O(2^{-j} T)\big) = T \log T + O(T) , $$
çünkü $2^{-J} T < 2$ ile $\sum_{j \le J} 2^{-j} = 1 - 2^{-J}$'dir ve $\sum j 2^{-j}$ yakınsar. $[0, T]$'nin geri kalanı üzerindeki integral sınırlıdır.
:::

| $T$ | $\int_0^T \lvert \zeta(\frac12 + it) \rvert^2 \, dt$ | $T \log T$ | $T (\log \frac T{2\pi} + 2\gamma - 1)$ |
| --- | --- | --- | --- |
| 100 | 295.6 | 460.5 | 292.2 |
| 500 | 2276.4 | 3107.3 | 2265.6 |
| 1000 | 5212.5 | 6907.8 | 5224.3 |

$O(T)$ hatası görünür durumdadır. Son sütunda asimptotik formülün sonraki terimi de vardır. Bunu [@titchmarsh1986, Bölüm 7]'den aktarıyoruz. @fig:anls-mean-square ikisini de gösterir.

::: figure fig:anls-mean-square {fig=t3-anls-mean-square width=0.85}
Düz çizgi: $|\zeta(\frac12 + it)|^2$'nin 0'dan $T$'ye integrali. Kesikli: ana terim $T \log T$. Noktalı: sonraki terimle birlikte ana terim, $T(\log \frac T{2\pi} + 2\gamma - 1)$. Düz çizgi ile noktalı çizgi hemen hemen aynıdır.
:::

::: check chk:anls-dirichlet-polynomials
1. $a_n = 1$ için @thm:anls-mean-value, polinomun hangi $N$ uzunlukları için bir asimptotik formül verir?
2. @thm:anls-zeta-mean-square ispatında neden bütün $[0, T]$ aralığı üzerinde $x = T$ almayız?
:::
