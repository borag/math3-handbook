---
title: Alıştırmalar
source: content/P3-probability-theory/11-martingale-convergence/exercises.md
source_hash: "825b49b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:mconv-urn-one-two {level=1}
Pólya torbası $1$ kırmızı ve $2$ mavi topla başlıyor.

1. $M_\infty$ için yoğunluğu yazın ve $\mathbb{E}[M_\infty]$ değerini bulun.
2. $\mathbb{P}(M_\infty > \frac12)$ değerini bulun.
3. İlk iki çekilişin kırmızı olma olasılığını iki yolla bulun: doğrudan ve $\mathbb{E}[M_\infty^2]$ olarak.
:::

::: exercise exr:mconv-upcrossing-list {level=1}
$1, -1, 3, 0, 2, -2, 1, 4$ dizisinin $[0, 2]$ ve $[-1, 3]$ aralıklarını kaç kez yukarı geçtiğini sayın.
:::

::: exercise exr:mconv-bounded {level=1}
1. $(X_n)$, her $n$ için $\lvert X_n \rvert \le K$ olan bir martingal olsun. Hemen hemen kesin olarak ve $L^1$ içinde $X_n \to X_\infty$ olduğunu ve $X_n = \mathbb{E}[X_\infty \mid \mathcal{F}_n]$ olduğunu gösterin.
2. $(X_n)$, değerleri tam sayı olan ve $\sup_n \mathbb{E}\lvert X_n \rvert < \infty$ koşulunu sağlayan bir martingal olsun. Hemen hemen kesin olarak her yolun belli bir zamandan sonra sabit olduğunu gösterin.
:::

::: exercise exr:mconv-urn-hit {level=2}
Bir kırmızı ve bir mavi topla başlayan Pólya torbasında $\tau = \min\{n : M_n \ge \frac34\}$ olsun. Böyle bir $n$ yoksa $\tau = \infty$ alın.

1. $\mathbb{P}(\tau < \infty) \le \frac23$ olduğunu gösterin.
2. $\mathbb{P}(\tau < \infty) \ge \frac14$ olduğunu gösterin.
:::

::: exercise exr:mconv-branching-l2 {level=2}
$(Z_n)$, $Z_0 = 1$ ile başlayan, yavru ortalaması $m > 1$ ve yavru varyansı $\sigma^2 < \infty$ olan bir dallanma süreci olsun ve $W_n = Z_n / m^n$ alın.

1. $\mathbb{E}[W_{n+1}^2 \mid \mathcal{F}_n] = W_n^2 + \sigma^2 Z_n / m^{2n+2}$ olduğunu gösterin.
2. $\operatorname{Var}(W_n) = \sigma^2 (1 - m^{-n}) / (m (m - 1))$ eşitliğini çıkarın.
3. $L^2$ içinde $W_n \to W$ olduğunu, $\mathbb{E}[W] = 1$ olduğunu ve $\mathbb{P}(W > 0) > 0$ olduğunu gösterin.
4. $p_0 = p_1 = \frac14$ ve $p_2 = \frac12$ için $\operatorname{Var}(W)$ değerini bulun ve $\operatorname{Var}(W_{30})$ değerini $6$ tohumlu çalıştırmayla karşılaştırın.
:::

::: exercise exr:mconv-double-or-nothing {level=2}
$\xi_1, \xi_2, \ldots$ bağımsız ve aynı dağılımlı olsun, $\mathbb{P}(\xi_k = 0) = \mathbb{P}(\xi_k = 2) = \frac12$ ve $M_n = \xi_1 \cdots \xi_n$ alın.

1. Hemen hemen kesin olarak $M_n \to 0$ olduğunu ve $(M_n)$ dizisinin düzgün integrallenebilir olmadığını gösterin.
2. @thm:mconv-kakutani içindeki $\rho_k$ değerlerini bulun ve teoremi kontrol edin.
3. $M_0 = 1$ ve $M_\infty = 0$ olan negatif olmayan bir martingalin hiçbir zaman düzgün integrallenebilir olmadığını gösterin.
:::

::: exercise exr:mconv-dyadic-square {level=2}
$U$, $[0, 1)$ üzerinde düzgün dağılımlı olsun ve $\mathcal{D}_n$, @sec:mconv-levy-upward içindeki dyadik σ-cebirler olsun.

1. $[j 2^{-n}, (j + 1) 2^{-n})$ aralığında $\mathbb{E}[U^2 \mid \mathcal{D}_n]$ değerini bulun.
2. $\lvert \mathbb{E}[U^2 \mid \mathcal{D}_n] - U^2 \rvert \le 2^{1 - n}$ olduğunu gösterin ve $U = 0.7$ için bunu tabloyla kontrol edin.
:::

::: exercise exr:mconv-l2-cauchy {level=2}
$(X_n)$, $\sup_n \mathbb{E}[X_n^2] < \infty$ olan bir martingal olsun.

1. @eq:mconv-orthogonal eşitliğini kullanarak $m, n \to \infty$ iken $\mathbb{E}[(X_n - X_m)^2] \to 0$ olduğunu gösterin.
2. $\varepsilon_1, \varepsilon_2, \ldots$ bağımsız hilesiz işaretler olsun. $\sum_k \varepsilon_k / k$ serisinin hemen hemen kesin yakınsadığını gösterin ve toplamının ortalamasını ve varyansını bulun.
:::

::: exercise exr:mconv-polya-general {level=3}
$r$ kırmızı ve $b$ mavi topla başlayan bir Pólya torbasında her çekilişte top, kendi renginden $c \ge 1$ yeni topla birlikte torbaya geri konuyor. Kırmızı topların oranının hemen hemen kesin yakınsadığını gösterin ve limitin dağılımını bulun.
:::

::: exercise exr:mconv-levy-borel-cantelli {level=3}
$n \ge 1$ için $A_n \in \mathcal{F}_n$ olsun ve $p_n = \mathbb{P}(A_n \mid \mathcal{F}_{n-1})$ alın. $M_n = \sum_{k \le n} (1_{A_k} - p_k)$ olsun.

1. $(M_n)$ dizisinin bir martingal olduğunu gösterin.
2. $K > 0$ sabit olsun ve $\tau = \min\{n : p_1 + \cdots + p_{n+1} > K\}$ alın. $\tau$'nun bir durma zamanı olduğunu ve $M_{\tau \wedge n} \ge -K$ olduğunu gösterin.
3. $\{\sum_n p_n < \infty\}$ olayında hemen hemen kesin olarak yalnızca sonlu sayıda $A_n$ olayının gerçekleştiğini çıkarın.
:::

::: exercise exr:mconv-tail-zero-one {level=3}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun, $\mathbb{P}(X_1 = 1) = \mathbb{P}(X_1 = -1) = \frac12$ ve $S_n = X_1 + \cdots + X_n$ alın.

1. $A = \{S_n = 0 \text{ şu değerlerin sonsuz çoğu için: } n\}$ olayının bir kuyruk olayı olmadığını gösterin.
2. $A$ olayının değiştirilebilir olduğunu, dolayısıyla $\mathbb{P}(A)$ değerinin $0$ ya da $1$ olduğunu gösterin.
3. @thm:mconv-doob ve @prop:mart-stopped sonuçlarını kullanarak $\mathbb{P}(A) = 1$ olduğunu gösterin.
:::

::: exercise exr:mconv-doob1953 {level=4 source=doob1953}
Doob'un 1953 tarihli kitabı, yakınsaklık teoremlerini bütün tam sayılarla indislenen martingaller için ifade eder.

1. $n \to \infty$ iken yakınsaklık için koşulunu bulun ve @thm:mconv-doob ile karşılaştırın.
2. $n \to -\infty$ iken neyi ispatladığını bulun ve @thm:mconv-backward ile eşleştirin.
3. Bu teoremleri, artan ve azalan σ-cebirlere göre koşullu beklenen değerler için nasıl kullandığını bulun ve @thm:mconv-levy-upward ile karşılaştırın.
:::

::: exercise exr:mconv-kakutani1948 {level=4 source=kakutani1948}
Kakutani'nin 1948 tarihli makalesi, iki dağılımın $\rho(\mu, \nu) = \int \sqrt{d\mu \, d\nu}$ integraliyle çalışır.

1. $\nu = g \mu$ için $\int (\sqrt{g} - 1)^2 \, d\mu = 2 (1 - \rho)$ olduğunu gösterin.
2. $\rho_k \in (0, 1]$ için ancak ve ancak $\sum_k (1 - \rho_k) < \infty$ ise $\prod_k \rho_k > 0$ olduğunu gösterin.
3. Makaledeki dikotominin biçimini bulun ve @prop:mconv-kakutani-measures ile karşılaştırın.
:::

::: exercise exr:mconv-ks-compute {level=2 compute=true}
`examples/P3/mconv` içindeki `PolyaLimits` ve `KSBeta` fonksiyonlarını kullanın.

1. $(1, 1)$ ile başlayan $10^5$ torbada $M_{1000}$ değerinin dağılımı ile düzgün dağılım arasındaki Kolmogorov uzaklığını $1$'den $5$'e kadar olan tohumlar için bulun.
2. $(1, 2)$ ile başlayan torba için $\beta_{1,2}$ dağılımına olan uzaklığı düzgün dağılıma olan uzaklıkla karşılaştırın. İkincisini kesin olarak bulun.
3. Torba $1000$ yerine $10$ çekilişten sonra durduğunda $\beta_{1,1}$ dağılımına olan uzaklık nasıl değişir?
:::

::: exercise exr:mconv-lean-convergence {level=2 lean=true}
Mathlib, @thm:mconv-doob teoremini `MeasureTheory.Submartingale.ae_tendsto_limitProcess` olarak ispatlar. Koşulu `⨆ n, eLpNorm (f n) 1 μ < ∞` biçimindedir, yani `ℝ≥0∞` içinde $L^1$ normlarına bir sınırdır; limiti de `limitProcess` ile verilir. $L^1$ normları en çok $R$ olan bir martingalin hemen hemen kesin yakınsadığını ispatlayın.

```lean
open MeasureTheory Filter Topology
open scoped ENNReal NNReal

example {Ω : Type*} [mΩ : MeasurableSpace Ω] {μ : Measure Ω} [IsProbabilityMeasure μ]
    {𝒢 : Filtration ℕ mΩ} {X : ℕ → Ω → ℝ} (hX : Martingale X 𝒢 μ) (R : ℝ≥0)
    (hbdd : ∀ n, eLpNorm (X n) 1 μ ≤ R) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => X n ω) atTop (𝓝 c) := by
  sorry
```
:::
