---
title: Alıştırmalar
source: content/P3-probability-theory/08-large-deviations/exercises.md
source_hash: "02a6a11f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ldev-coin-rate {level=1}
$S_{100}$, başarı olasılığı $p = 0.1$ olan $100$ denemedeki başarı sayısı olsun.

1. $p = 0.1$ olan Bernoulli dağılımı için $I(0.05)$ değerini hesaplayın.
2. $\mathbb{P}(S_{100} \le 5)$ olasılığını sınırlamak için @thm:ldev-upper teoreminin 2. maddesini kullanın ve sınırı, kesin değer olan $0.057577$ ile karşılaştırın.
:::

::: exercise exr:ldev-chernoff-100 {level=1}
$S_{100}$, hilesiz bir madenî paranın $100$ atışındaki tura sayısı olsun.

1. $\mathbb{P}(S_{100} \ge 60)$ olasılığını Chebyshev eşitsizliğiyle (@thm:chebyshev-inequality), Chernoff sınırıyla ve Hoeffding eşitsizliğiyle sınırlayın. Üç sınırı, kesin değer olan $0.028444$ ile karşılaştırın.
2. Hilesiz bir madenî para için Chernoff sınırının Hoeffding sınırından hiçbir zaman büyük olmadığını gösterin.
:::

::: exercise exr:ldev-poisson-cgf {level=1}
Ortalaması $1$ olan $n$ bağımsız Poisson değişkeninin toplamı, ortalaması $n$ olan bir Poisson değişkenidir.

1. Ortalaması $20$ olan Poisson dağılımlı $N$ için $\mathbb{P}(N \le 10)$ olasılığını sınırlamak üzere, ortalaması $1$ olan Poisson dağılımının oran fonksiyonunu kullanın.
2. Sınırı, kesin değer olan $0.010812$ ile karşılaştırın. Sınır, kesin değerin kaç katıdır?
:::

::: exercise exr:ldev-exponential-rate {level=2}
$X_1, X_2, \ldots$, $\operatorname{Exp}(1)$ dağılımlı bağımsız ve aynı dağılımlı değişkenler olsun.

1. $\Lambda$ fonksiyonunu ve tanım kümesini hesaplayın. Her $x > 0$ için $I(x) = x - 1 - \log x$ olduğunu gösterin.
2. $\mathbb{P}(S_n \ge 2n) \le e^{-n(1 - \log 2)}$ olduğunu gösterin.
3. $S_n$, hızı $1$ olan bir Poisson sürecinin $n$. varış zamanıdır. Bunu kullanarak $\mathbb{P}(S_n \ge 2n)$ olasılığını bir Poisson olasılığı olarak yazın ve $n = 10$ ile $n = 100$ için sınırla karşılaştırın. $n = 10$ için sınırı @exr:ldev-poisson-cgf alıştırmasındaki sınırla karşılaştırın ve iki sınırın neden aynı olduğunu açıklayın.
:::

::: exercise exr:ldev-poisson-tilt {level=2}
1. Ortalaması $\lambda$ olan Poisson dağılımının eğilmiş dağılımının, ortalaması $\lambda e^\theta$ olan Poisson dağılımı olduğunu gösterin.
2. $\Lambda'(\theta)$ değerini bulmak için @prop:ldev-tilted-mean önermesinin 1. maddesini kullanın ve $\Lambda'(\theta) = x$ denkleminden Poisson oran fonksiyonu $I(x) = x \log(x/\lambda) - x + \lambda$ ifadesini türetin.
3. $p$ parametreli Bernoulli dağılımının eğilmiş dağılımının, $pe^\theta/(1 - p + pe^\theta)$ parametreli Bernoulli dağılımı olduğunu gösterin.
:::

::: exercise exr:ldev-rate-zero {level=2}
$k = 1, 2, \ldots$ için $\mathbb{P}(X = k) = c/k^3$ olsun; burada $c = 1/\sum_k k^{-3}$.

1. $X$'in sonlu bir $m$ ortalamasına sahip olduğunu ve her $\theta > 0$ için $\Lambda(\theta) = \infty$ olduğunu gösterin.
2. Her $x \ge m$ için $I(x) = 0$ olduğunu gösterin.
3. $\mathbb{P}(S_n \ge nx) \ge c/\lceil nx \rceil^3$ olduğunu gösterin. $\mathbb{P}(S_n \ge nx)$ için neden üstel bir sınırın mümkün olmadığını ve @thm:ldev-upper teoreminin hangi hipotezinin sağlanmadığını açıklayın.
:::

::: exercise exr:ldev-type-count {level=2}
1. $6$ harfli bir alfabede uzunluğu $10$ olan $3003$ tip bulunduğunu kontrol edin.
2. Hilesiz madenî para ve $n = 10$ için $\nu = (0.4, 0.6)$ olmak üzere $\mathbb{P}(L_{10} = \nu)$ değerini hesaplayın ve @eq:ldev-types içindeki sınırları kontrol edin.
3. $k$ harfli bir alfabede uzunluğu $n$ olan en çok $(n + 1)^{k - 1}$ tip bulunduğunu gösterin ve @eq:ldev-types içindeki alt sınırı $(n + 1)^{-(k - 1)} e^{-nH(\nu \mid \mu)}$ biçiminde iyileştirin.
:::

::: exercise exr:ldev-sixes {level=2}
Hilesiz bir zarı $n$ kez atın ve $\Gamma = \{\nu \in \Delta : \nu_6 \ge \frac13\}$ olsun.

1. $s = \nu_6$ olsun ve $s < 1$ iken $\nu'$, $a \le 5$ için $\nu_a/(1 - s)$ dağılımı olsun. $H(\nu \mid \mu) = s \log(6s) + (1 - s) \log\frac{6(1 - s)}{5} + (1 - s) H(\nu' \mid \mu')$ olduğunu gösterin; burada $\mu'$, $\{1, \ldots, 5\}$ üzerinde düzgün dağılımdır.
2. @thm:ldev-sanov teoremini kullanarak $\frac1n \log \mathbb{P}(\text{en az } n/3 \text{ altı})$ ifadesinin $-0.082287$ değerine yakınsadığını gösterin.
3. Bunun, $p = \frac16$ olan Bernoulli dağılımı için neden $-I(\frac13)$ olduğunu açıklayın.
:::

::: exercise exr:ldev-hoeffding-weak {level=2}
$p = 0.1$ ve $x = 0.2$ olsun.

1. Bernoulli oran fonksiyonu $I(x)$ değerini ve @eq:ldev-hoeffding-rate içindeki Hoeffding oranı $2(x - p)^2$ değerini hesaplayın.
2. $\mathbb{P}(S_{100} \ge 20)$ üzerindeki iki sınırı, kesin değer olan $0.0019786$ ile karşılaştırın.
3. $x \to p$ iken $I(x)/(2(x - p)^2) \to 1/(4p(1 - p))$ olduğunu gösterin. Hoeffding oranı neden yalnızca $p$, $\frac12$'e yakınken gerçek orana yakındır?
:::

::: exercise exr:ldev-geometric {level=2}
Hilesiz bir madenî parayı $n$. tura gelene kadar atın ve $T_n$ atış sayısı olsun.

1. $T_n$, $k \ge 1$ için $\mathbb{P}(X = k) = 2^{-k}$ olan $n$ bağımsız geometrik değişkenin toplamıdır. $\Lambda$ fonksiyonunu ve tanım kümesini hesaplayın.
2. $I(4) = 4 \log \frac32 - \log 3 = 0.523248$ olduğunu ve bu değerin $\theta = \log \frac32$ noktasında alındığını gösterin.
3. $\{T_n > 4n\} = \{4n \text{ atışta en çok } n - 1 \text{ tura}\}$ olduğunu gösterin ve $I(4)$ değerinin, @eq:ldev-coin-rate içindeki hilesiz madenî para oranıyla $4 I_{\mathrm{coin}}(\frac14)$ değerine eşit olduğunu kontrol edin. İki sayının neden aynı olması gerektiğini açıklayın.
:::

::: exercise exr:ldev-cycles {level=3}
$K_n$, $[n]$ kümesinin düzgün rastgele bir permütasyonunun devir sayısı olsun ve $H_n = \sum_{j \le n} 1/j$ olsun. @prop:lind-cycles önermesine göre $K_n$, parametreleri $1/j$ olan bağımsız Bernoulli değişkenlerinin toplamıdır.

1. $\mathbb{E}[e^{\theta K_n}] \le \exp\big((e^\theta - 1) H_n\big)$ olduğunu gösterin.
2. Buradan, $a \ge 1$ için $\mathbb{P}(K_n \ge a H_n) \le \exp\big(-H_n (a \log a - a + 1)\big)$ olduğunu çıkarın.
3. $n = 1000$ ve $a = 2$ için sınırı hesaplayın ve $\mathbb{P}(K_{1000} \ge 15) = 0.0046183$ olan kesin değerle karşılaştırın.
:::

::: exercise exr:ldev-window {level=3}
$\Lambda$, $\mathbb{R}$ üzerinde sonlu olsun, $\Lambda'(\theta) = x$ olsun ve $\delta > 0$ olsun.

1. @thm:ldev-cramer teoreminin ispatının 4. adımındaki eğmeyi ve Chebyshev eşitsizliğini kullanarak şunu gösterin:
$$ \mathbb{P}(\lvert S_n - nx \rvert < n\delta) \ge e^{-n(I(x) + \lvert\theta\rvert\delta)} \Big( 1 - \frac{\Lambda''(\theta)}{n\delta^2} \Big) . $$
2. Sınırı, hilesiz madenî para için $x = 0.6$, $\delta = 0.05$ ve $n = 100$ değerleriyle hesaplayın ve $0.13387$ olan kesin değerle karşılaştırın.
3. Sınır çok küçüktür. Penceredeki $S_n$ değerlerinden hangileri olasılığın çoğunu taşır?
:::

::: exercise exr:ldev-gibbs-die {level=3}
Sonlu bir küme üzerindeki bir $\nu$ dağılımının entropisi $h(\nu) = -\sum_a \nu_a \log \nu_a$ ifadesidir.

1. $\{1, \ldots, 6\}$ üzerindeki bir $\nu$ dağılımı için, $\mu$ düzgün dağılım olmak üzere $h(\nu) = \log 6 - H(\nu \mid \mu)$ olduğunu gösterin.
2. @thm:ldev-contraction teoreminden, ortalaması $4$ olan ve $\{1, \ldots, 6\}$ üzerinde tanımlı dağılımlar arasında en büyük entropiye @fig:ldev-tilting içindeki eğilmiş dağılımın sahip olduğunu çıkarın ve bu entropiyi hesaplayın.
3. $f : A \to \mathbb{R}$ olsun ve $\min f < c < \max f$ olsun. $\sum_a \nu_a f(a) = c$ koşulunu sağlayan, $A$ üzerindeki $\nu$ dağılımları arasında en büyük entropinin yalnızca kütleleri $e^{\beta f(a)}$ ile orantılı olan bir dağılımda alındığını gösterin.
:::

::: exercise exr:ldev-sanov-empty-interior {level=3}
Hilesiz bir madenî para atın ve $\{\text{yazı}, \text{tura}\}$ üzerindeki bir dağılımı $(1 - y, y)$ biçiminde yazın.

1. $\Gamma_1 = \{(1 - y, y) : y = 1/\sqrt2\}$ olsun. Her $n$ için $\mathbb{P}(L_n \in \Gamma_1) = 0$ olduğunu, buna karşın $\inf_{\Gamma_1} H$ değerinin sonlu olduğunu gösterin. @thm:ldev-sanov teoremindeki hangi sınır burada keskindir?
2. $\Gamma_2 = \{(\frac12, \frac12)\}$ olsun. $\frac1{2m} \log \mathbb{P}(L_{2m} \in \Gamma_2) \to 0 = -\inf_{\Gamma_2} H$ olduğunu gösterin.
3. Bu iki örnek, içi boş olan kümeler hakkında ne söylüyor?
:::

::: exercise exr:ldev-cramer1938 {level=4 source=cramer1938}
Cramér'in 1938 tarihli makalesini, 2018 tarihli İngilizce çevirisinden okuyun. $X_1$ dağılımı üzerindeki koşullarını ve eğilmiş dağılım için kullandığı adı bulun. $n$ ile birlikte büyüyen $x$ için $\mathbb{P}(S_n > m n + x \sigma \sqrt{n})$ üzerindeki sonucunu yazın ve bu sonucun @thm:ldev-cramer teoremindeki $I$ üssünü nasıl verdiğini açıklayın.
:::

::: exercise exr:ldev-sanov1957 {level=4 source=sanov1957}
Sanov'un 1957 tarihli makalesini okuyun. Kullandığı dağılımlar uzayını ve topolojiyi, ayrıca $H(\nu \mid \mu)$ oranının kendi biçimini bulun. Yöntemini, @thm:ldev-sanov teoreminin ispatındaki tiplerin sayılmasıyla karşılaştırın.
:::

::: exercise exr:ldev-tilted-sim {level=2 compute=true}
Go paketindeki `TiltedCoinTailWith` fonksiyonu, hilesiz madenî para için $\mathbb{P}(S_n \ge 0.6n)$ olasılığını, tura olasılığı $q$ olan bir para atarak kestirir; $q$'nun $0.6$ olması gerekmez.

1. $10^4$ çalıştırma ve $n$'ye eşit tohumla, $q = 0.55$, $0.6$, $0.65$ ve $0.7$ için ve $n = 500$ ile $1000$ için kestirimleri ve göreli hatalarını hesaplayın. Bunları $4.47 \times 10^{-6}$ ve $1.3642 \times 10^{-10}$ olan kesin değerlerle karşılaştırın.
2. Hangi $q$ en iyisidir? @prop:ldev-importance sonrasındaki tartışmayı kullanarak açıklayın.
3. $q = 0.7$ ve $n = 500$ için kestirim çok küçüktür, ama bildirilen göreli hata $1$'den küçüktür. Nedenini açıklayın.
:::

::: exercise exr:ldev-lean {level=2 lean=true}
Mathlib'de moment üreten fonksiyon `ProbabilityTheory.mgf`, Chernoff sınırı `measure_ge_le_exp_mul_mgf`, bağımsız değişkenler için çarpım kuralı `iIndepFun.mgf_sum` ve aynı dağılıma sahip değişkenler için `mgf_congr_of_identDistrib` vardır. @thm:ldev-upper teoreminin 1. maddesindeki gibi, $n$ bağımsız ve aynı dağılımlı değişkenin toplamı için Chernoff sınırını ispatlayın.

```lean
open MeasureTheory ProbabilityTheory Real Finset

example {Ω : Type*} {mΩ : MeasurableSpace Ω} {μ : Measure Ω} [IsProbabilityMeasure μ]
    {X : ℕ → Ω → ℝ} (hmeas : ∀ i, Measurable (X i)) (hindep : iIndepFun X μ)
    (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) (n : ℕ) (x t : ℝ) (ht : 0 ≤ t)
    (hint : Integrable (fun ω ↦ exp (t * ∑ i ∈ range n, X i ω)) μ) :
    μ.real {ω | n * x ≤ ∑ i ∈ range n, X i ω} ≤ exp (-t * (n * x)) * mgf (X 0) μ t ^ n := by
  sorry
```
:::
