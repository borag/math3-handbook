---
title: Alıştırmalar
source: content/P3-probability-theory/13-brownian-motion/exercises.md
source_hash: "daff4109"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:brown-covariance {level=1}
$B$ bir Brown hareketi olsun. $\operatorname{Cov}(B_2, B_5)$, $\operatorname{Cov}(B_2 + B_5, B_5 - B_2)$ ve $\operatorname{Var}(B_1 + B_2 + B_3)$ değerlerini bulun.
:::

::: exercise exr:brown-increment-law {level=1}
$B_2 - B_1$ dağılımını, $\mathbb{P}(B_2 - B_1 > 1)$ olasılığını ve $\mathbb{P}(B_2 > B_1 > 0)$ olasılığını bulun.
:::

::: exercise exr:brown-bridge-variance {level=1}
$0 \le t \le 1$ için $X_t = B_t - t B_1$ olsun.

1. $\operatorname{Var} X_t$ değerini ve $s \le t$ için $\operatorname{Cov}(X_s, X_t)$ değerini bulun.
2. $\operatorname{Cov}(X_t, B_1) = 0$ olduğunu gösterin.
:::

::: exercise exr:brown-sum-law {level=1}
$B_1 + B_2$ dağılımını ve $\mathbb{P}(B_1 + B_2 > \sqrt{5})$ olasılığını bulun.
:::

::: exercise exr:brown-exit-numbers {level=1}
$\tau$, $B$'nin $(-2, 3)$ aralığından çıkış zamanı olsun. $B$'nin aralığı $-2$'den terk etme olasılığını, $3$'ten terk etme olasılığını ve $\mathbb{E}[\tau]$ değerini bulun.
:::

::: exercise exr:brown-scaling-covariance {level=2}
1. Hangi $a > 0$ değerleri için $(c^{-a} B_{ct})_{t \ge 0}$ her $c > 0$ için bir Brown hareketidir? Kovaryansı kullanın.
2. $\max_{s \le 4} B_s$ ile $2 \max_{s \le 1} B_s$ değişkenlerinin aynı dağılıma sahip olduğunu gösterin ve $\mathbb{P}(\max_{s \le 4} B_s \ge 2)$ olasılığını bulun.
:::

::: exercise exr:brown-time-inversion {level=2}
$X_0 = 0$ ve $t > 0$ için $X_t = t B_{1/t}$ olsun. $X$'in kovaryansını önce hesaplamadan, $0 \le u \le s < t$ için $X_t - X_s$ değişkeninin dağılımının $N(0, t - s)$ olduğunu ve $\operatorname{Cov}(X_u, X_t - X_s) = 0$ olduğunu gösterin. @prop:brown-increments ile $X$ için @def:brown-brownian tanımının 1. maddesini çıkarın.
:::

::: exercise exr:brown-qv-moments {level=2}
$\pi$, $[0, t]$ aralığının uzunlukları $h_1, \ldots, h_n$ olan $n$ parçaya bir bölüntüsü olsun.

1. $\mathbb{E}\, Q(B, \pi) = t$ ve $\operatorname{Var} Q(B, \pi) = 2 \sum_k h_k^2$ olduğunu gösterin.
2. $n$ parçalı bölüntüler arasında en küçük varyansın düzgün bölüntüde, yani $2t^2/n$ değerinde olduğunu gösterin.
3. Bunu, $t = 1$ ve $n = 64$ için @sec:brown-paths kısmındaki $0.03171$ örneklem varyansıyla karşılaştırın.
:::

::: exercise exr:brown-reflection-ten {level=2}
$S$ basit bir rastgele yürüyüş ve $M_{10} = \max_{k \le 10} S_k$ olsun.

1. @thm:brown-walk-reflection ile $\mathbb{P}(M_{10} \ge 3)$ olasılığını bulun ve sonucu @sec:brown-martingales kısmındaki yol sayımlarıyla kontrol edin.
2. $\mathbb{P}(M_{10} \ge 3, S_{10} = 0)$ olasılığını bulun.
:::

::: exercise exr:brown-bridge-psd {level=2}
$c(s, t) = \min(s, t) - st$ fonksiyonunun $[0, 1]$ üzerinde pozitif yarı tanımlı olduğunu hiçbir süreç kullanmadan gösterin. @eq:brown-min-psd eşitliğindeki gibi, $f = \sum_i a_i \mathbf{1}_{[0, t_i]}$ ile $\sum_{i,j} a_i a_j c(t_i, t_j)$ toplamını yazın.
:::

::: exercise exr:brown-levy-route {level=3}
Bu alıştırma @thm:brown-levy-construction teoremine giden ikinci bir yol verir.

1. Yalnızca $\mathbb{E} Z^4 = 3$ eşitliğini kullanarak, $M_n$ ispattaki gibi olmak üzere $\mathbb{P}(M_n > 2^{n/3}) \le \frac32 \, 2^{-n/3}$ olduğunu gösterin. @prop:brown-gaussian-tail önermesini kullanmadan serinin düzgün yakınsadığını çıkarın.
2. $h_0 = \mathbf{1}_{[0, 1]}$ olsun. $h_{n,k}$, $s_{n,k}$ fonksiyonunun desteğinin sol yarısında $2^{(n-1)/2}$, sağ yarısında $-2^{(n-1)/2}$ ve başka her yerde $0$ olsun. $s_{n,k}(t) = \int_0^t h_{n,k}$ ve $\int h_{n,k}^2 = 1$ olduğunu gösterin.
3. Bu Haar fonksiyonları $L^2[0, 1]$ uzayının bir ortonormal tabanını oluşturur. Parseval özdeşliğini kullanarak, bütün Schauder fonksiyonları $e$ üzerinden alınan toplam için $\sum_e e(s) \, e(t) = \min(s, t)$ olduğunu gösterin.
:::

::: exercise exr:brown-qv-route {level=3}
$\pi_n$, $[0, t]$ aralığının $n$ parçaya düzgün bölüntüsü olsun. O zaman $\sum_n \lvert \pi_n \rvert = \infty$ olur, bu yüzden @thm:brown-quadratic-variation ispatı hemen hemen kesin bir limit vermez.

1. $Z \sim N(0, 1)$ için $\mathbb{E}\big[(Z^2 - 1)^4\big] = 60$ olduğunu gösterin.
2. $\mathbb{E}\big[(Q(B, \pi_n) - t)^4\big] \le 72 t^4 / n^2$ olduğunu gösterin.
3. Hemen hemen kesin olarak $Q(B, \pi_n) \to t$ olduğunu çıkarın.
:::

::: exercise exr:brown-nowhere-route {level=3}
$\alpha > \frac12$, $M > 0$ olsun ve $K$, $K(\alpha - \frac12) > 1$ olan bir tam sayı olsun.

1. Hemen hemen kesin olarak, hiçbir $\delta > 0$ için, $[t, t + \delta]$ içindeki her $s$ değerinde $\lvert B_s - B_t \rvert \le M (s - t)^\alpha$ koşulunu sağlayan bir $t \in [0, 1)$ olmadığını gösterin. @thm:brown-nowhere-differentiable ispatındaki gibi, uzunluğu $1/n$ olan $K$ ardışık artımı kullanın.
2. @thm:brown-nowhere-differentiable teoremini 1. maddeden çıkarın.
:::

::: exercise exr:brown-reflection-route {level=3}
Bu alıştırma, @thm:brown-walk-reflection teoreminin ikinci formülünü özyinelemeyle ispatlar. $a \ge 0$ tam sayıları için $p_n(a) = \mathbb{P}(M_n \ge a)$ ve $r_n(a) = \mathbb{P}(S_n \ge a) + \mathbb{P}(S_n > a)$ olsun.

1. $n \ge 1$ ve $a \ge 1$ için, $p_{n-1}(0) = 1$ olmak üzere $p_n(a) = \frac12 p_{n-1}(a - 1) + \frac12 p_{n-1}(a + 1)$ olduğunu gösterin.
2. $r_n$ fonksiyonunun aynı özyinelemeyi sağladığını, $r_n(0) = 1$ olduğunu ve $p_0 = r_0$ olduğunu gösterin.
3. $p_n = r_n$ sonucuna varın ve $M_n / \sqrt{n} \Rightarrow \lvert Z \rvert$ olduğunu çıkarın.
:::

::: exercise exr:brown-wiener1923 {level=4 source=wiener1923}
Wiener'in 1923 tarihli makalesi, $B$'nin zaman üzerinden integralleri gibi, yolun fonksiyonellerinin ortalamalarını hesaplar [@wiener1923].

1. $(t, \omega) \mapsto B_t(\omega)$ fonksiyonunun $[0, 1] \times \Omega$ üzerinde ölçülebilir olduğunu ve $\mathbb{E} \int_0^1 B_t^2 \, dt = \frac12$ olduğunu gösterin.
2. $\mathbb{E}\big[(\int_0^1 B_t \, dt)^2\big] = \frac13$ olduğunu ve $\int_0^1 B_t \, dt$ değişkeninin dağılımının $N(0, \frac13)$ olduğunu gösterin.
:::

::: exercise exr:brown-levy1948 {level=4 source=levy1948}
Lévy, $B$'nin kesin süreklilik modülünü buldu [@levy1948]. @eq:brown-levy-series serisinden daha zayıf bir biçimini gösterin: hemen hemen kesin olarak öyle bir $C$ sabiti vardır ki
$$ \lvert B_t - B_s \rvert \le C \sqrt{h \log(1/h)} \quad \text{şu koşulu sağlayan her } s, t \in [0, 1] \text{ için: } \lvert t - s \rvert \le h \le \tfrac12 . $$
$\lvert F_n(t) - F_n(s) \rvert$ farkını iki yolla sınırlayın: çadırların eğimiyle ve yükseklikleriyle. Toplamı, $2^{-m} \approx h$ olan $m$ düzeyinde ikiye bölün.
:::

::: exercise exr:brown-grid-max {level=2 compute=true}
$[0, 1]$ üzerinde $n$ adımlı $100\,000$ ızgara yolundan $\mathbb{P}(\max_{k \le n} B_{k/n} \ge 1)$ olasılığını kestiren bir program yazın. $n = 10$, $100$ ve $1000$ için deneyin.

1. Kestirimleri $2(1 - \Phi(1)) = 0.3173$ ile ve hataları $0.25/\sqrt{n}$ ile karşılaştırın.
2. Siegmund düzeltmesine göre ızgara maksimumu, düzeyi $0.5826/\sqrt{n}$ kadar yukarı kaydırılmış gerçek maksimum gibi davranır. Kestirimleri $2\big(1 - \Phi(1 + 0.5826/\sqrt{n})\big)$ ile karşılaştırın.
:::

::: exercise exr:brown-lean-increment {level=2 lean=true}
Mathlib'de `ProbabilityTheory.IsPreBrownianReal B P`, $B$'nin ortalaması $0$ ve kovaryansı $\min(s, t)$ olan, `ℝ≥0` içindeki $t \ge 0$ ile indekslenmiş bir Gauss süreci olduğunu söyler. `variance_id_gaussianReal` lemması $N(0, v)$ dağılımının varyansının $v$ olduğunu söyler ve `IsPreBrownianReal.hasLaw_sub` bir artımın dağılımını verir. Bağımsız artımların ifadesini `#check` ile okuyun, sonra $\operatorname{Var}(B_t - B_s) = t - s$ olduğunu ispatlayın.

```lean
open MeasureTheory ProbabilityTheory
open scoped NNReal

#check @ProbabilityTheory.IsPreBrownianReal.hasIndepIncrements

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {B : ℝ≥0 → Ω → ℝ}
    (hB : IsPreBrownianReal B P) (s t : ℝ≥0) (hst : s ≤ t) :
    Var[B t - B s; P] = (t : ℝ) - s := by
  sorry
```
:::
