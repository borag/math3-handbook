---
title: "Çözümler"
source: content/D4-probabilistic-method/03-second-moment/solutions.md
source_hash: "16d9d8ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smm-opening
1. @eq:smm-second-moment, $\mathbb{P}(X = 0) \le 20/100 = 0.2$ verir. $\varepsilon = 1/2$ ile @eq:smm-concentration, $\mathbb{P}(\lvert X - 10 \rvert \ge 5) \le 20/25 = 0.8$ verir, dolayısıyla $\mathbb{P}(5 < X < 15) \ge 0.2$ olur.
2. Olaylar bağımsızdır, bu yüzden boş bağıntı alınabilir. O zaman $\mu = mq$ ve $\Delta = 0$ olur, sınır da $\operatorname{Var} X \le mq$'dur, dolayısıyla $\mathbb{P}(X = 0) \le 1/(mq)$. Gerçek varyans $mq(1 - q)$'dur.
3. İki kopya, ortak üçgenin üç ayrıtını ortak kullanır. $A_S$ gerçekleşirse bu ayrıtlar bulunur, dolayısıyla $\mathbb{P}(A_T \mid A_S) = p^3$ olur ve bu, $0 < p < 1$ için $\mathbb{P}(A_T) = p^6$'dan büyüktür.
:::

::: answer chk:smm-paley
1. Burada $\operatorname{Var} X = 18 - 9 = 9$'dur. @eq:smm-second-moment $9/9 = 1$ verir, bu hiçbir şey söylemez. @eq:smm-pz-zero $9/18 = 1/2$ verir.
2. Son adım $(1 - \theta) \, \mathbb{E} X \le \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(B)}$ eşitsizliğinin karesini alır. Bunun için $(1 - \theta) \, \mathbb{E} X \ge 0$ gerekir; bu, $X \ge 0$ olduğundan doğrudur. $X = -1$ sabiti için eşitsizlik bozulur: $\mathbb{P}(X > -\theta) = 0$.
3. $\mathbb{P}(A_1 \cap A_2) = 1/(n(n - 1))$, buna karşılık $\mathbb{P}(A_1) \mathbb{P}(A_2) = 1/n^2$'dir. $\sigma$, 1'i sabit bırakıyorsa $\sigma(2)$, $n$ değer arasında değil, $n - 1$ değer arasında düzgün dağılımlıdır.
:::

::: answer chk:smm-hardy-ramanujan
1. $360 = 2^3 \cdot 3^2 \cdot 5$, dolayısıyla $\omega(360) = 3$ ve $\Omega(360) = 6$'dır. $1024 = 2^{10}$, dolayısıyla $\omega(1024) = 1$ ve $\Omega(1024) = 10$'dur.
2. Kovaryansların toplamı en çok $2K^2/N$'dir ve bu yalnızca $K$, $\sqrt{N}$'den çok daha küçük olduğunda küçüktür. $K = N^{1/10}$ ile $X$ sayımının $\omega(n)$'den farkı yine en çok 9'dur.
3. $p$'nin $n$'yi bölmesi olasılığı $1/p$ değil, $\lfloor N/p \rfloor / N$'dir. Yuvarlama yüzünden $\lfloor N/(pq) \rfloor / N$, iki olasılığın çarpımına tam olarak eşit değildir. İspat hatayı $2/N$ ile sınırlar.
:::

::: answer chk:smm-subset-sums
1. $\{2, 3, 4\}$'ün toplamları 0, 2, 3, 4, 5, 6, 7 ve 9'dur ve hepsi farklıdır, dolayısıyla yanıt evettir. $\{2, 3, 5\}$ için $2 + 3 = 5$'tir, dolayısıyla yanıt hayırdır.
2. Her alt kümenin olasılığı $2^{-k}$'dir. Toplamlar farklı olduğundan her değer en çok bir alt kümenin toplamıdır.
3. $k = 10$ için sınır $2045 / (3 \sqrt{30}) \approx 124.5$, sayma sınırı ise $1023/10 = 102.3$'tür. Conway ve Guy'ın kümeleri 309 verir ve daha iyi bir küme bilinmemektedir.
:::

::: answer chk:smm-k4
1. $\binom{1000}{4} p^6 = 1$ gerekir. $\binom{1000}{4} \approx 4.142 \cdot 10^{10}$ ile bu $p \approx 0.0170$ verir; $n^{2/3} = 100$ olduğundan bu $1.700 \, n^{-2/3}$'tür.
2. En çok bir ortak köşesi olan iki 4-kümenin ortak ikilisi yoktur. Bu yüzden olayları ayrık ayrıt kümelerine bağlıdır, bağımsızdır ve kovaryans 0'dır.
3. İki terim de $n^{-3/2}$ mertebesindedir: birincisi $72 n^{-3/2}$, ikincisi yaklaşık $96 n^{-3/2}$'dir. Demek ki büyük olan terimi, bir üçgeni ortak kullanan ikililer verir.
:::

::: answer chk:smm-clique
1. $f(10) = f(9) \cdot 91 / (10 \cdot 2^9) = 27.68 \cdot 91 / 5120 \approx 0.492$.
2. En çok bir ortak köşesi olan iki $k$-kümenin ortak ikilisi yoktur, dolayısıyla bunların klik olması olayları bağımsızdır.
3. $G(n, 1/2)$'nin tümleyeninin dağılımı $G(n, 1/2)$'nin dağılımıdır, çünkü her ikili, birbirinden bağımsız olarak, $1/2$ olasılıkla ayrıt değildir. $G$'nin bir bağımsız kümesi, tümleyeninin bir kliğidir. Dolayısıyla $\alpha(G(n, 1/2))$'nin dağılımı $\omega(G(n, 1/2))$'nin dağılımıdır.
:::

::: answer chk:smm-limits
1. Üsler $5 - 7 \cdot 0.7 = 0.1$ ve $4 - 6 \cdot 0.7 = -0.2$'dir.
2. Böyle bir şerit yoktur. $H'$'nün 4 köşesi ve 4 ayrıtı vardır, dolayısıyla $\mathbb{E} X_{H'}$ $(np)^4$ mertebesindedir; üçgenin beklenen sayısı ise $(np)^3$ mertebesindedir. İkisinin de eşiği $1/n$'dir, çünkü üçgenin yoğunluğu $H'$'nünkiyle aynıdır.
3. @eq:smm-pz-zero gereğince $\mathbb{E}[X^2] / (\mathbb{E} X)^2 \ge 1/\mathbb{P}(X > 0)$'dır ve bu sonsuza ıraksar. 1 çıkarın.
:::

## Alıştırmalar

::: solution exr:smm-triangle-variance
1. $\{1, 2, 3, 4\}$'ün 4 üçlüsünden herhangi ikisinin iki ortak köşesi vardır, dolayısıyla üçgenlerinin bir ortak ayrıtı vardır. $p = 1/2$ ile $\mu = 4p^3 = 0.5$'tir ve 12 sıralı ikili $\Delta = 12 p^5 = 0.375$ verir. Kesin varyans
$$ \operatorname{Var} T = 4 p^3 (1 - p^3) + 12 (p^5 - p^6) = 0.4375 + 0.1875 = 0.625 . $$
2. $K_5$'in 10 üçgeni vardır. İki üçgenin ancak ve ancak iki ortak köşesi varsa ortak bir ayrıtı vardır. Her ayrıt 3 üçgendedir, bu $3 \cdot 2 = 6$ sıralı ikili verir ve 10 ayrıt vardır, dolayısıyla 60 sıralı ikili vardır. O zaman $\mu = 1.25$, $\Delta = 60/32 = 1.875$ ve $\operatorname{Var} T = 10 \cdot (1/8)(7/8) + 60 (1/32 - 1/64) = 2.03125$ olur.
3. Sınırlar $0.875 \ge 0.625$ ve $3.125 \ge 2.03125$'tir. $\operatorname{Var} T / \mu^2$ oranı $2.5$ ve $1.3$'tür, dolayısıyla @thm:smm-second-moment bu küçük $n$'ler için hiçbir şey söylemez.
:::

::: solution exr:smm-fixed-points-small
Birim permütasyonun 3 sabit noktası, üç transpozisyonun her birinin 1 sabit noktası vardır; 3 uzunluğundaki iki döngünün sabit noktası yoktur. Dolayısıyla $\mathbb{E} F = (3 + 1 + 1 + 1)/6 = 1$, $\mathbb{E}[F^2] = (9 + 1 + 1 + 1)/6 = 2$ ve $\mathbb{P}(F \ge 1) = 4/6 = 2/3$ olur. $D_3 = 2$ olduğundan $1 - D_3/3!$ de $2/3$'tür. @prop:smm-fixed-points önermesinin $1/2$ sınırı sağlanır.
:::

::: solution exr:smm-clique-f100
$f(8) \approx 693.2$, $f(9) \approx 27.68$ ve $f(10) \approx 0.492$'dir, dolayısıyla $k_0 = 9$'dur. Oran $(100 - 9)/(10 \cdot 2^9) = 91/5120 \approx 0.0178$'dir ve $27.68 \cdot 0.0178 \approx 0.492$ olur. Birinci moment $\mathbb{P}(\omega \ge 10) \le 0.492$ verir; bu, en az yaklaşık yarı olasılıkla $\omega \le 9$ olduğunu söyler. Ayrıca $\mathbb{P}(\omega \ge 11) \le f(11) \approx 0.0039$ verir.
:::

::: solution exr:smm-binomial-zero
$\mathbb{E} X = 5$, $\operatorname{Var} X = 100 \cdot 0.05 \cdot 0.95 = 4.75$ ve $\mathbb{E}[X^2] = 29.75$'tir. @eq:smm-second-moment $4.75/25 = 0.19$, @eq:smm-pz-zero ise $4.75/29.75 \approx 0.160$ verir. Gerçek değer $0.95^{100} \approx 0.0059$'dur. Her iki sınır da ondan uzaktır. Sınırlar yalnızca iki moment kullanır, gerçek değer ise beklenen değere göre üstel olarak küçüktür.
:::

::: solution exr:smm-zero-bound
1. $X \ge 0$ olduğundan $X = X \mathbf{1}[X > 0]$'dır. Cauchy ve Schwarz $\mathbb{E} X \le \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(X > 0)}$ verir. En az 0 olan iki tarafın karesini alın ve $\mathbb{E}[X^2]$'ye bölün.
2. $\mathbb{P}(X = a) = q$ ve $\mathbb{P}(X = 0) = 1 - q$ ise $\mathbb{E} X = aq$ ve $\mathbb{E}[X^2] = a^2 q$'dur, dolayısıyla $(\mathbb{E} X)^2 / \mathbb{E}[X^2] = q = \mathbb{P}(X > 0)$.
3. $\mathbb{P}(X = 0) \le 1 - (\mathbb{E} X)^2 / \mathbb{E}[X^2] = \operatorname{Var} X / \mathbb{E}[X^2]$ ve $\mathbb{E}[X^2] = \operatorname{Var} X + (\mathbb{E} X)^2$'dir. Bu, en çok $\operatorname{Var} X / (\mathbb{E} X)^2$'dir ve 1'den küçüktür.
:::

::: solution exr:smm-pz-fourth
1. $i \ne j$ için $\mathbb{E}[\varepsilon_i \varepsilon_j] = 0$'dır, dolayısıyla $\mathbb{E}[S^2] = \sum_i a_i^2 = s^2$. $\mathbb{E}[S^4]$ içinde yalnızca her indisin çift sayıda geçtiği çarpımlar kalır: $\mathbb{E}[S^4] = \sum_i a_i^4 + 3 \sum_{i \ne j} a_i^2 a_j^2 = 3 s^4 - 2 \sum_i a_i^4 \le 3 s^4$.
2. @thm:smm-paley-zygmund teoremini $\theta = 1/4$ ile $X = S^2$'ye uygulayın: $\mathbb{P}(S^2 > s^2/4) \ge (3/4)^2 s^4 / \mathbb{E}[S^4] \ge (9/16)/3 = 3/16$. $S^2 > s^2/4$ olayı $\lvert S \rvert > s/2$ olayıdır.
:::

::: solution exr:smm-two-cycles
1. Bir $\{i, j\}$ ikilisi, $\sigma(i) = j$ ve $\sigma(j) = i$ olduğunda $\sigma$'nın bir döngüsüdür; bunun olasılığı $(n - 2)!/n!$'dir. $\binom{n}{2}$ ikili vardır, dolayısıyla $\mathbb{E} C = \binom{n}{2} / (n(n - 1)) = 1/2$. $C(C - 1)$ sayısı, farklı 2-döngülerin sıralı ikililerini sayar; bunlar ayrıktır. $\binom{n}{2} \binom{n - 2}{2}$ tane ayrık ikililerden oluşan sıralı ikili vardır ve her birinin olasılığı $(n - 4)!/n!$'dir, dolayısıyla $\mathbb{E}[C(C - 1)] = 1/4$.
2. $\mathbb{E}[C^2] = 1/4 + 1/2 = 3/4$'tür, dolayısıyla $\mathbb{P}(C \ge 1) \ge (1/4)/(3/4) = 1/3$. @thm:smm-second-moment, $\operatorname{Var} C / (\mathbb{E} C)^2 = (1/2)/(1/4) = 2$ verir; bu hiçbir şey söylemez. Gerçek limit $1 - e^{-1/2} \approx 0.393$'tür.
:::

::: solution exr:smm-triangle-threshold
Beklenen değer $\mu = \binom{n}{3} p^3 \le (np)^3/6$'dır ve $np \to 0$ olduğunda 0'a yakınsar. O zaman $\mathbb{P}(T > 0) \le \mu \to 0$ olur.

$np \to \infty$ olsun. O zaman $\mu \ge (n - 2)^3 p^3 / 6 \to \infty$ olur. İki üçgen, ortak bir ayrıtları, yani iki ortak köşeleri olduğunda bağımlıdır ve o zaman birleşimlerinin 5 ayrıtı vardır. Böyle $\binom{n}{3} \cdot 3 \cdot (n - 3)$ sıralı ikili vardır. Dolayısıyla
$$ \frac{\Delta}{\mu^2} = \frac{3 (n - 3)}{\binom{n}{3} p} = \frac{18 (n - 3)}{n (n - 1)(n - 2) \, p} \le \frac{18}{n^2 p} , $$
çünkü $n (n - 3) \le (n - 1)(n - 2)$'dir. Burada $n^2 p = n \cdot np \to \infty$ olur. @prop:smm-variance-indicators gereğince $\mathbb{P}(T = 0) \le 1/\mu + \Delta/\mu^2 \to 0$ olur.
:::

::: solution exr:smm-lambda-best
1. İspat, her $\lambda > 1$ için $1 - 1/\lambda^2 \le (\lambda n \sqrt{k} + 1)/2^k$ verir. $n$ için çözün.
2. $g(\lambda) = \lambda^{-1} - \lambda^{-3}$ olsun. O zaman $g'(\lambda) = -\lambda^{-2} + 3 \lambda^{-4}$ olur; bu, $\lambda^2 = 3$'te 0, öncesinde pozitif, sonrasında negatiftir. En büyük değer $g(\sqrt{3}) = 2/(3\sqrt{3}) \approx 0.385$'tir. Büyük $k$ için $-1$ terimi $2^k$'nin yanında küçüktür, dolayısıyla $\lambda = \sqrt{3}$ en iyi sınırı verir.
:::

::: solution exr:smm-subset-sums-search
@alg:smm-subset-sums içindeki arama ya da `MinLargest` programı en büyük elemanları 1, 2, 4, 7, 13, 24 ve 44 olarak verir. En büyük elemanları bunlar olan kümeler $\{1\}$, $\{1, 2\}$, $\{2, 3, 4\}$, $\{3, 5, 6, 7\}$, $\{6, 9, 11, 12, 13\}$, $\{11, 17, 20, 22, 23, 24\}$ ve $\{20, 31, 37, 40, 42, 43, 44\}$'tür. $k = 5$ için en büyük elemanı 13 olan tam olarak iki küme vardır: $\{3, 6, 11, 12, 13\}$ ve $\{6, 9, 11, 12, 13\}$.
:::

::: solution exr:smm-lean-chebyshev
$X = 0$ olan küme, $\mathbb{E} X \le \lvert X - \mathbb{E} X \rvert$ olan kümenin bir parçasıdır, çünkü orada $\lvert 0 - \mathbb{E} X \rvert = \mathbb{E} X$'tir. $c = \mathbb{E} X$ ile Chebyshev eşitsizliği büyük kümenin ölçüsünü sınırlar.

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} [IsFiniteMeasure μ]
    {X : Ω → ℝ} (hX : MemLp X 2 μ) (hpos : 0 < μ[X]) :
    μ {ω | X ω = 0} ≤ ENNReal.ofReal (variance X μ / (μ[X]) ^ 2) := by
  calc μ {ω | X ω = 0} ≤ μ {ω | μ[X] ≤ |X ω - μ[X]|} := by
        apply measure_mono
        intro ω hω
        simp only [Set.mem_setOf_eq] at hω ⊢
        rw [hω, zero_sub, abs_neg, abs_of_pos hpos]
    _ ≤ ENNReal.ofReal (variance X μ / (μ[X]) ^ 2) := meas_ge_le_variance_div_sq hX hpos
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: solution exr:smm-prime-set
@thm:smm-hardy-ramanujan teoreminin ispatını $K = N^{1/10}$ ve $X = \sum_{p \in P, \, p \le K} X_p$ ile izleyin. Oradaki gibi $\omega_P(n) - 9 \le X \le \omega_P(n)$'dir. Beklenen değer $\mathbb{E} X = S(K) + O(1)$'dir ve @eq:smm-mertens gereğince $S(N) - S(K) \le \sum_{K < p \le N} 1/p = \ln 10 + o(1)$'dir, dolayısıyla $\mathbb{E} X = S(N) + O(1)$ olur. Kovaryanslar önceki gibi sınırlanır, dolayısıyla $\operatorname{Var} X \le S(K) + 2 N^{-4/5} = S(N) + O(1)$ olur. $\lvert \omega_P(n) - S(N) \rvert > g \sqrt{S(N)}$ ise büyük $N$ için $\lvert X - \mathbb{E} X \rvert > \frac12 g \sqrt{S(N)}$ olur ve Chebyshev eşitsizliği olasılığı $4 (S(N) + O(1)) / (g^2 S(N)) \to 0$ ile sınırlar. $p \equiv 1 \pmod 4$ asalları için, Mertens'inkiyle aynı türden bir teorem $S(x) = \frac12 \ln \ln x + O(1)$ verir.
:::

::: solution exr:smm-subset-vectors
$Y = \sum_i \varepsilon_i v_i$ olsun; burada $\varepsilon_i \in \{0, 1\}$ bağımsız ve hilesizdir. Her $Y_c$ koordinatının varyansı $\sigma_c^2 = \frac14 \sum_i v_{i,c}^2 \le k n^2 / 4$'tür. Chebyshev eşitsizliği ve birleşim sınırı gereğince, en az bir $c$ için $\lvert Y_c - \mathbb{E} Y_c \rvert > \lambda \sigma_c$ olması olasılığı en çok $d/\lambda^2$'dir. Bu, $\sigma_c = 0$ olduğunda da geçerlidir, çünkü o zaman $Y_c$ sabittir. $\lambda = \sqrt{2d}$ alın; böylece bu en çok $1/2$ olur. $\{ y : \lvert y_c - \mathbb{E} Y_c \rvert \le \lambda \sigma_c \text{, her } c \text{ için} \}$ kapalı kutusunun olasılığı en az $1/2$'dir. Kutu en çok $\prod_c (2 \lambda \sigma_c + 1) \le (\sqrt{2dk} \, n + 1)^d$ tam sayı noktası içerir ve $Y$ her değeri $2^{-k}$ ya da 0 olasılıkla alır. Dolayısıyla $1/2 \le 2^{-k} (\sqrt{2dk} \, n + 1)^d$ olur.
:::

::: solution exr:smm-c4-threshold
Her 4-küme 4 uzunluğunda 3 döngü taşır, dolayısıyla $\mu = 3 \binom{n}{4} p^4 \le (np)^4/8$'dir. Bu, $np \to 0$ olduğunda 0'a yakınsar.

$np \to \infty$ olsun. O zaman $\mu \to \infty$ olur. İki farklı $C$ ve $C'$ 4-döngüsü, ortak bir ayrıtları olduğunda bağımlıdır. $F$, $v_F$ köşeli ve $e_F \ge 1$ ayrıtlı ortak alt çizgeleri olsun. Birleşimin $8 - v_F$ köşesi ve $8 - e_F$ ayrıtı vardır. $F$'nin tipleri şunlardır: bir ayrıt ($v_F = 2$, $e_F = 1$) ve üçüncü bir ortak köşeyle birlikte bir ayrıt ($3$, $1$). Ötekiler iki ayrıtlı bir yol ($3$, $2$) ve $C$ ile $C'$ aynı 4 köşeye sahip olduğunda karşılıklı iki ayrıttır ($4$, $2$). Her tipten ikililerin sayısı $O(n^{8 - v_F})$'dir, dolayısıyla bunların $\Delta / \mu^2$'ye katkısı $O(n^{8 - v_F} p^{8 - e_F} / (n^8 p^8)) = O(1 / (n^{v_F} p^{e_F}))$ olur. Her durumda $e_F \le v_F$'dir, dolayısıyla $n \ge 1$ kullanılarak $n^{v_F} p^{e_F} \ge (np)^{e_F} \to \infty$ olur. Demek ki $\Delta = o(\mu^2)$'dir ve yüksek olasılıkla $Y > 0$ olur.
:::

::: solution exr:smm-clique-p
$b = 1/p$ olsun. Oran $f_p(k + 1)/f_p(k) = (n - k) p^k / (k + 1)$'dir ve $k \ge \frac32 \log_b n$ için en çok $n^{-1/2}$'dir. @prop:smm-clique-k0 önermesindeki gibi $k_0 = 2 \log_b n - O(\log \log n)$ olur. Lemmada $h(i) = \binom{k}{i} \binom{n - k}{k - i} \binom{n}{k}^{-1} b^{\binom{i}{2}}$'dir. $i \le k/2$ için, $k \le 2 \log_b n + 1$ olduğunda $b^{(i - 1)/2} \le n^{1/2}$'dir ve toplam $O(k^4/n)$'dir. $i > k/2$ için, $j = k - i$ ile, taban en çok $k n \, b^{-(2k - j - 1)/2} \le \sqrt{b} \, k \, n^{-1/8}$'dir ve toplam büyük $n$ için en çok $1/f_p(k)$'dir. Dolayısıyla $\mathbb{P}(\omega < k) \le 2/f_p(k) + O(k^4/n)$ olur. O zaman @thm:smm-clique-two-point teoreminin ispatındaki iki durum hiç değişmeden geçer ve $k_0 / (2 \log_b n) \to 1$ olur.
:::

::: solution exr:smm-longest-run
1. $m = \lceil (1 + \varepsilon) \log_2 n \rceil$ olsun. Art arda $m$ turadan oluşan bir dizi, en çok $n$ yerden birinde, her birinde $2^{-m} \le n^{-1 - \varepsilon}$ olasılıkla başlar. Böyle yerlerin beklenen sayısı en çok $n^{-\varepsilon} \to 0$'dır.
2. $1 \le i \le n - k$ için $I_i$, $i$'inci atışın yazı, $i + 1, \dots, i + k$ atışlarının tura olmasının göstergesi olsun ve $Y = \sum_i I_i$ olsun. O zaman $\mathbb{P}(I_i = 1) = 2^{-k - 1}$ ve $\mu = (n - k) 2^{-k - 1} \ge (n - k) n^{\varepsilon - 1}/2 \to \infty$ olur. $\lvert i - j \rvert > k$ ise $I_i$ ve $I_j$ ayrık atışlara bağlıdır. $1 \le j - i \le k$ ise $j$'inci atış $I_i$ için tura, $I_j$ için yazı olmalıdır, dolayısıyla $\mathbb{P}(I_i I_j = 1) = 0$. Demek ki $\Delta = 0$, $\operatorname{Var} Y \le \mu$ ve $\mathbb{P}(Y = 0) \le 1/\mu \to 0$ olur. $Y > 0$ ise $R_n \ge k$'dir.
:::

::: solution exr:smm-normal-order
$S = \sum_{p \le N} 1/p = \ln \ln N + O(1)$ ve $L = \ln \ln N$ olsun. Asallara göre sayın: $\sum_{n \le N} \omega(n) = \sum_{p \le N} \lfloor N/p \rfloor \ge N S - N$, çünkü $N$'yi aşmayan en çok $N$ asal vardır ve her taban fonksiyonu 1'den az kaybettirir. Ayrıca
$$ \sum_{n \le N} \omega(n)^2 = \sum_{p \le N} \Bigl\lfloor \frac{N}{p} \Bigr\rfloor + \sum_{p \ne q, \, pq \le N} \Bigl\lfloor \frac{N}{pq} \Bigr\rfloor \le N S + N S^2 . $$
Dolayısıyla
$$ \sum_{n \le N} (\omega(n) - L)^2 \le N S + N S^2 - 2L (NS - N) + N L^2 = N (S - L)^2 + N S + 2 N L = O(N L) . $$
:::

::: solution exr:smm-clique-k0
$2 \log_2 n$ yakınındaki $k$ için $\binom{n}{k} = (1 + o(1)) \, n^k / k!$'dir, çünkü $k^2/n \to 0$. Stirling formülü $k! = (1 + o(1)) (k/e)^k \sqrt{2 \pi k}$ ile
$$ \log_2 f(k) = k \Bigl( \log_2 n - \log_2 k + \log_2 e - \frac{k - 1}{2} \Bigr) - \frac12 \log_2 (2 \pi k) + o(1) . $$
$k = d(n) + x$ koyun. O zaman $\log_2 k = 1 + \log_2 \log_2 n + o(1)$ ve $(k - 1)/2 = \log_2 n - \log_2 \log_2 n + \log_2 (e/2) + x/2$ olur. Parantez $-x/2 + o(1)$ olur, dolayısıyla $\log_2 f(k) = -k x/2 + o(k)$. Bu, $x = \varepsilon$ için $-\infty$'a, $x = -\varepsilon$ için $+\infty$'a gider. $f$ bu aralıkta $k$ ile azaldığından $k_0 = \lfloor d(n) + o(1) \rfloor$ olur. $n = 100$, 200, 1000 ve $10^6$ için $d(n)$ değerleri $9.71$, $11.30$, $15.18$ ve $33.11$, $k_0$ ise 9, 11, 15 ve 33'tür.
:::
