---
title: Alıştırmalar
source: content/P3-probability-theory/04-strong-law/exercises.md
source_hash: "5209d659"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:slaw-two-variances {level=1}
$\varepsilon_k$ hilesiz işaretler olsun. $S_n = \sum_{k \le n} \varepsilon_k / k$ ve $T_n = \sum_{k \le n} \varepsilon_k / \sqrt{k}$ olsun.

1. $\operatorname{Var}(S_n)$ ve $\operatorname{Var}(T_n)$ değerlerini ve bunların $n = 100$ için değerlerini hesaplayın.
2. $n \to \infty$ iken iki varyansın limitleri nedir? Cevabı @fig:slaw-opening içindeki iki panelle ilişkilendirin.
:::

::: exercise exr:slaw-maximal-five {level=1}
$n = 5$ hilesiz işaret ve onların $S_1, \ldots, S_5$ kısmi toplamlarını alın.

1. Yolları adım adım izleyerek $\mathbb{P}(\max_{k \le 5} |S_k| \ge 2)$ ve $\mathbb{P}(\max_{k \le 5} |S_k| \ge 3)$ değerlerini tam olarak bulun.
2. Bunları @thm:slaw-maximal ile verilen sınırla karşılaştırın. İkisinden hangisi için sınır işe yarar?
:::

::: exercise exr:slaw-power-06 {level=1}
$\sum_n \varepsilon_n / n^{0.6}$ hemen hemen kesin yakınsar mı? $\sum_n \varepsilon_n / n^{0.4}$ yakınsar mı? Her durumu karara bağlayan, bu bölümdeki sonucu belirtin.
:::

::: exercise exr:slaw-uniform-power {level=2}
$X_n$ bağımsız olsun ve bir $a > 0$ sayısı için $[-n^{-a}, n^{-a}]$ üzerinde düzgün dağılsın. Hangi $a$ değerleri için $\sum_n X_n$ hemen hemen kesin yakınsar? Her iki yönü de @thm:slaw-three-series ile ispatlayın.
:::

::: exercise exr:slaw-biased-signs {level=2}
$a > 0$ ve $b > 0$ olsun. $X_n$ bağımsız olsun. $X_n$, $\frac12 (1 + n^{-b})$ olasılıkla $n^{-a}$ değerini, aksi durumda $-n^{-a}$ değerini alsın.

1. $\mathbb{E}[X_n]$ ve $\operatorname{Var}(X_n)$ değerlerini hesaplayın.
2. Ancak ve ancak $a > \frac12$ ve $a + b > 1$ ise $\sum_n X_n$ serisinin hemen hemen kesin yakınsadığını gösterin.
3. $a = 0.6$ alın. Seri hangi $b$ değerleri için yakınsar?
:::

::: exercise exr:slaw-kronecker-weights {level=2}
1. $x_n$ gerçek sayılar olsun ve $\sum_n x_n / n$ yakınsak olsun. @lem:slaw-kronecker lemmasını $b_n = n$ ile kullanarak $\frac1n \sum_{k \le n} x_k \to 0$ olduğunu gösterin.
2. Karşıtının geçersiz olduğunu gösterin: $x_n = 1 / \log(n + 1)$ için ortalamalar $0$'a yakınsar ama $\sum_n x_n / n$ ıraksar.
3. Tüm $n$ için $b_n = 1$ olsun, yani $b_n$ sonsuza ıraksamasın. $\sum_n x_n / b_n$ yakınsak olup $\frac{1}{b_n} \sum_{k \le n} x_k \not\to 0$ olan $x_n$ sayıları bulun. @lem:slaw-kronecker ispatı $b_n \to \infty$ koşulunu nerede kullanır?
:::

::: exercise exr:slaw-renewal-exponential {level=2}
@prop:slaw-renewal içindeki $T_k$ ömürleri, ortalaması $1$ olan üstel dağılımlı olsun.

1. $\mathbb{P}(N_t \ge n) = \mathbb{P}(T_1 + \cdots + T_n \le t)$ olduğunu ve $N_t$'nin dağılımının ortalaması $t$ olan Poisson dağılımı olduğunu gösterin.
2. $\mathbb{E}[N_t / t]$ ve $\operatorname{Var}(N_t / t)$ değerlerini hesaplayın ve yayılımı, @ex:slaw-renewal-gamma örneğinde $t = 10^2, \ldots, 10^5$ için verilen $0.8000$, $0.9460$, $0.9812$ ve $0.9979$ hızlarıyla karşılaştırın.
3. Ömürler bağımsız ve aynı dağılımlı, pozitif ve ortalamaları sonsuz olduğunda hemen hemen kesin olarak $N_t / t \to 0$ olduğunu gösterin.
:::

::: exercise exr:slaw-not-necessary {level=2}
$X_n$ bağımsız olsun. $X_n = n^2$ ve $X_n = -n^2$ değerlerinin her birinin olasılığı $1/(2n^2)$, aksi durumda $X_n = 0$ olsun.

1. $\mathbb{E}[X_n] = 0$ ve $\sum_n \operatorname{Var}(X_n) / n^2 = \infty$ olduğunu gösterin.
2. Hemen hemen kesin olarak $S_n / n \to 0$ olduğunu gösterin. Demek ki @thm:slaw-kolmogorov teoremindeki koşul gerekli değildir.
:::

::: exercise exr:slaw-cauchy-median {level=2}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı standart Cauchy değişkenleri olsun. $M_n$, $X_1, \ldots, X_n$ değerlerinin bir ortancası olsun. Yani değerlerin en az yarısı $M_n$'den küçük ya da eşittir, en az yarısı da $M_n$'den büyük ya da eşittir.

1. $\varepsilon > 0$ olsun. $\mathbf{1}\{X_k \le \varepsilon\}$ göstergeleri için güçlü yasayı kullanarak, hemen hemen kesin olarak, yeterince büyük her $n$ için $M_n \le \varepsilon$ olduğunu gösterin.
2. Hemen hemen kesin olarak $M_n \to 0$ olduğu sonucuna varın. Cauchy dağılımının $0$ yakınındaki hangi özelliğini kullandınız?
:::

::: exercise exr:slaw-st-petersburg {level=2}
St. Petersburg oyununda $X$, $k = 1, 2, \ldots$ için $2^k$ değerini $2^{-k}$ olasılıkla alır.

1. $\mathbb{E}[\min(X, 2^m)] = m + 1$ olduğunu gösterin.
2. @prop:slaw-infinite-mean ispatından, her $m$ için hemen hemen kesin olarak $\liminf_n S_n / n \ge m + 1$ olduğu sonucuna varın.
3. Bir oyuncu her oyun için sabit bir $f$ ücreti öder. Ücret ne olursa olsun, oyuncunun net kazancının hemen hemen kesin olarak sonsuza ıraksadığını gösterin.
:::

::: exercise exr:slaw-hajek-renyi {level=3}
$X_1, X_2, \ldots$ ortalaması $0$ ve sonlu varyansları olan bağımsız değişkenler olsun ve $c_1 \ge c_2 \ge \cdots > 0$ olsun.

1. Hájek ve Rényi eşitsizliğini ispatlayın: $\lambda > 0$ ve $m \le n$ için
$$ \mathbb{P}\Big( \max_{m \le k \le n} c_k |S_k| \ge \lambda \Big) \le \frac{1}{\lambda^2} \Big( c_m^2 \sum_{k \le m} \operatorname{Var}(X_k) + \sum_{m < k \le n} c_k^2 \operatorname{Var}(X_k) \Big) . $$
@thm:slaw-maximal ispatındaki gibi $c_\tau |S_\tau| \ge \lambda$ olan ilk $\tau$ zamanını ve $\sum_k (c_k^2 - c_{k+1}^2) S_k^2$ toplamını kullanın.
2. $c_k = 1$ için bunun @thm:slaw-maximal sonucunu verdiğini gösterin.
3. $c_k = 1/k$ için @lem:slaw-kronecker lemmasını kullanmadan @thm:slaw-kolmogorov sonucunu çıkarın.
:::

::: exercise exr:slaw-levy-equivalence {level=3}
$X_1, X_2, \ldots$ bağımsız ve simetrik olsun. $S_n$'nin olasılıkta yakınsadığını varsayın.

1. Her $\varepsilon > 0$ için, tüm $n > m$ değerlerinde $\mathbb{P}(|S_n - S_m| \ge \varepsilon) \le \varepsilon$ olacak şekilde bir $m$ bulunduğunu gösterin.
2. $X_{m+1}, \ldots, X_n$ terimleri için @prop:slaw-levy-inequality sonucunu kullanarak $\mathbb{P}(\max_{m < k \le n} |S_k - S_m| \ge \varepsilon) \le 2 \varepsilon$ olduğunu gösterin.
3. $S_n$'nin hemen hemen kesin yakınsadığı sonucuna varın. Bu, simetri olmadan da geçerli olan Lévy teoremidir.
:::

::: exercise exr:slaw-marcinkiewicz {level=3}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun, ortalamaları $0$ olsun ve bir $1 < p < 2$ sayısı için $\mathbb{E}[|X_1|^p] < \infty$ olsun. Marcinkiewicz ve Zygmund güçlü yasasını, yani hemen hemen kesin olarak $S_n / n^{1/p} \to 0$ olduğunu ispatlayın. @prop:slaw-iid-truncation ispatını, $Y_n = X_n \mathbf{1}\{|X_n| \le n^{1/p}\}$ kesmesiyle ve @lem:slaw-kronecker lemmasını $b_n = n^{1/p}$ ile izleyin. $p > 1$ ve $p < 2$ koşullarını nerede kullanıyorsunuz?
:::

::: exercise exr:slaw-glivenko-free {level=3}
$F$ sürekli bir dağılım fonksiyonu olsun ve $U_1, U_2, \ldots$, $(0, 1)$ üzerinde bağımsız ve aynı dağılımlı düzgün değişkenler olsun.

1. Kantil dönüşümünü (@prop:pspace-quantile-sample) kullanarak $X_k = F^{-1}(U_k)$ değişkeninin dağılım fonksiyonunun $F$ olduğunu ve ancak ve ancak $U_k \le F(x)$ ise $X_k \le x$ olduğunu gösterin.
2. $X_k$ ve $F$ için $D_n$'nin, $U_k$ ve düzgün dağılım için $D_n$'ye eşit olduğunu gösterin. Böylece $D_n$'nin dağılımı $F$'ye bağlı değildir.
3. @prop:slaw-glivenko-cantelli sonucunu sürekli $F$ için düzgün durumdan ispatlayın ve düzgün durumu $x_j = j/m$ ızgarasıyla ispatlayın.
:::

::: exercise exr:slaw-kolmogorov-1928 {level=4 source=kolmogorov1928}
Kolmogorov'un 1928 tarihli “Über die Summen durch den Zufall bestimmter unabhängiger Größen” makalesi maksimal eşitsizliği ve üç seri teoremini ispatlar. Makaleyi okuyun ve onun iki eşitsizliğini ve üç seri teoremini bu bölümün diliyle ifade edin. Bunlar bu bölümün hangi ifadeleri olur? Sonra, 1930 tarihli notundaki $\sum_n \operatorname{Var}(X_n) / n^2 < \infty$ koşulunun (@thm:slaw-kolmogorov) @thm:slaw-variance-series ve @lem:slaw-kronecker aracılığıyla güçlü yasayı verdiğini gösterin.
:::

::: exercise exr:slaw-khinchin-1924 {level=4 source=khinchin1924}
Khinchin'in 1924 tarihli “Über einen Satz der Wahrscheinlichkeitsrechnung” makalesi, Bernoulli denemeleri için yinelenmiş logaritma yasasını ispatlar. Makaleyi okuyun ve sonucunu hilesiz işaretler için @prop:slaw-lil içindeki gibi ifade edin. Makalenin, $\theta > 1$ için $n_k = \lfloor \theta^k \rfloor$ zamanları boyunca binom kuyruklarını nasıl kullandığını izleyin ve hilesiz işaretler için üst yarıyı ispatlayın: her $\varepsilon > 0$ için, hemen hemen kesin olarak, yeterince büyük her $n$ için $S_n \le (1 + \varepsilon) \sqrt{2 n \log \log n}$ olur. $n_k$ ile $n_{k+1}$ arasındaki zamanlar için @thm:slaw-maximal ya da @prop:slaw-levy-inequality sonucunu ve $\mathbb{P}(S_n \ge x) \le e^{-x^2 / (2n)}$ sınırını kullanın.
:::

::: exercise exr:slaw-table-compute {level=2 compute=true}
$X_n$ bağımsız olsun. $X_n = n$ olasılığı $q_n = 1/(2n^2)$ olsun. Aksi durumda $X_n = n^{-0.6}$ ya da $X_n = -n^{-0.6}$ olsun ve koşullu olasılıkları sırasıyla $\frac12 + \frac14 n^{-b}$ ve $\frac12 - \frac14 n^{-b}$ olsun. Bu, `examples/P3/series` içindeki `TableLaw(b)` yapısıdır.

1. $c = 1$ düzeyiyle `ThreeSeries` kullanarak, $b = 0.5$ ve $b = 0.3$ için üç seriyi $N = 10^3$ ve $N = 10^6$'ya kadar hesaplayın.
2. Birinci serinin kesin limitini bulun ve her $b$ için hangi serilerin yakınsadığına karar verin. İkinci serinin $N$'den sonraki kuyruğunu bir integralle yaklaşık olarak hesaplayın.
3. $14$, $15$ ve $16$ tohumlarıyla `SeriesPath` kullanarak kısmi toplamları $n = 10, 10^2, \ldots, 10^6$ için hesaplayın. Yollar @thm:slaw-three-series hükmüyle uyuşuyor mu? $b = 0.3$ için büyümeyi ikinci seriyle açıklayın.
:::

::: exercise exr:slaw-lean {level=2 lean=true}
Mathlib'de `strong_law_ae`, ikişerli bağımsız, aynı dağılımlı ve integrallenebilir değişkenler için güçlü yasadır. İkinci momenti sonlu, bağımsız ve aynı dağılımlı bir dizinin $X_n^2$ kareleri için güçlü yasayı ispatlayın. Karelerin ikişerli bağımsızlığını elde etmek için `iIndepFun.comp` ve `iIndepFun.indepFun`, aynı dağılımlı olduklarını elde etmek için `IdentDistrib.comp` kullanın.

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} {m : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hint : Integrable (fun ω ↦ X 0 ω ^ 2) μ)
    (hindep : iIndepFun X μ) (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) :
    ∀ᵐ ω ∂μ, Tendsto (fun n : ℕ ↦ (n : ℝ)⁻¹ • ∑ i ∈ range n, X i ω ^ 2) atTop
      (𝓝 μ[fun ω ↦ X 0 ω ^ 2]) := by
  sorry
```
:::
