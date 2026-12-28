---
title: Alıştırmalar
source: content/P7-mathematical-statistics/07-empirical-processes/exercises.md
source_hash: "ee6b2145"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dnkc-three-atoms {level=1}
$P$'nin $0$'da $\frac12$, $1$'de ve $2$'de $\frac14$ kütlesi olsun. $\mathbf{1}_{(-\infty, t]}$ yarı doğrularının sınıfının $L_1(P)$'deki parantezleme sayısını $\varepsilon = \frac14$ ve $\varepsilon = 0.3$ için bulun.
:::

::: exercise exr:dnkc-bridge-covariance {level=1}
$P$, $[0, 1]$ üzerinde düzgün ve $f_t = \mathbf{1}_{(-\infty, t]}$ olsun. $\operatorname{Cov}(G_P f_s, G_P f_t)$'yi bulun ve bir $W$ Brown hareketi için $W_t - t W_1$'in kovaryansıyla karşılaştırın. Varyans nerede en büyüktür?
:::

::: exercise exr:dnkc-size-three {level=1}
Büyüklüğü $3$ olan iki örneklem aynı sürekli dağılımdan gelir. En büyük uzaklıklarının dağılımını @eq:dnkc-two-samples ile bulun. Altı değerin hangi sıraları $1$ uzaklığını verir?
:::

::: exercise exr:dnkc-rational-intervals {level=1}
$\mathcal{F}$, uçları rasyonel olan aralıkların bütün sonlu birleşimlerinin göstergelerinden oluşsun. $[0, 1]$ üzerindeki düzgün dağılım ve her $n$ için $\lVert P_n - P \rVert_{\mathcal{F}} = 1$ olduğunu gösterin. Supremuma ulaşılır mı?
:::

::: exercise exr:dnkc-finite {level=2}
$P f_i^2 < \infty$ olmak üzere $\mathcal{F} = \{f_1, \ldots, f_m\}$ olsun. $\mathcal{F}$'nin $P$ için bir Donsker sınıfı olduğunu, önce @thm:dnkc-donsker ile, sonra yalnızca merkezî limit teoremiyle gösterin.
:::

::: exercise exr:dnkc-union {level=2}
$P$ için iki Donsker sınıfı $\mathcal{F}$ ve $\mathcal{G}$'nin birleşiminin $P$ için bir Donsker sınıfı olduğunu gösterin.
:::

::: exercise exr:dnkc-one-side {level=2}
1. @thm:dnkc-two-samples teoreminde $D^+$, $F_n - F_n'$'nün en büyük değeri olsun. $P(D^+ \ge \frac kn) = \binom{2n}{n+k} / \binom{2n}{n}$ olduğunu gösterin.
2. $x > 0$ için $P(\sup B > x) = e^{-2x^2}$ olduğunu gösterin.
:::

::: exercise exr:dnkc-discs {level=2}
Düzlemdeki bütün kapalı disklerin göstergelerinin sınıfının her $P$ için bir Donsker sınıfı olduğunu gösterin.
:::

::: exercise exr:dnkc-cramer-mises {level=2}
$F$ sürekli ve $C_n = n \int (F_n - F)^2 \, dF$, Cramér-von Mises istatistiği olsun. $C_n \Rightarrow \int_0^1 B(t)^2 \, dt$ olduğunu ve her $n$ için $E \, C_n = \frac16$ olduğunu gösterin.
:::

::: exercise exr:dnkc-trimmed-mean {level=2}
$0 < \alpha < \frac12$ ve $T(F) = \frac{1}{1 - 2\alpha} \int_\alpha^{1-\alpha} F^{-1}(u) \, du$ olsun. $F$, $[\alpha, 1 - \alpha]$ üzerinde @lem:dnkc-quantile lemmasının varsayımını sağlasın. $T$'nin $F$'deki Hadamard türevini ve $\sqrt n \, (T(F_n) - T(F))$'nin limit dağılımını bulun. Varyansı $N(0, 1)$ ve $\alpha = 0.1$ için hesaplayın.
:::

::: exercise exr:dnkc-lipschitz-functions {level=3}
$\mathcal{F}$, $f(0) = 0$ ve $\lvert f(s) - f(t) \rvert \le \lvert s - t \rvert$ olan bütün $f : [0, 1] \to \mathbb{R}$'lerden oluşsun. $\varepsilon \le 1$ için supremum uzaklığında $3 \varepsilon$ yarıçaplı $3^{1/\varepsilon}$ yuvarın $\mathcal{F}$'yi örttüğünü ve $\mathcal{F}$'nin $[0, 1]$ üzerindeki her $P$ için bir Donsker sınıfı olduğunu gösterin.
:::

::: exercise exr:dnkc-jump {level=3}
$\frac12$ olasılıkla $X = 0$ olsun, öteki durumda $X$, $[0, 1]$ üzerinde düzgün dağılımlı olsun. $\sqrt n \, \sup_t (F_n(t) - F(t))$'nin limit dağılımının dağılım fonksiyonunun, $x > 0$ için, $\Phi(2x) - \frac12 e^{-2x^2}$ olduğunu gösterin. $x = 1.2239$'un üstündeki olasılıkları sürekli bir $F$ için olanlarla karşılaştırın. İpucu: $(1 - t) \, W(t/(1-t))$, $[0, 1)$ üzerinde bir köprüdür.
:::

::: exercise exr:dnkc-regression-jump {level=3}
$X$, $[0, 1]$ üzerinde düzgün dağılımlı ve $Y = \mathbf{1}\{X > \theta_0\} + e$ olsun; burada $0 < \theta_0 < 1$, $e$, $X$'ten bağımsız, $E e = 0$ ve $E e^2 < \infty$'dur. $\hat\theta_n$, $\sum_i (Y_i - \mathbf{1}\{X_i > \theta\})^2$'yi $[0, 1]$ üzerinde en küçük yapsın. @thm:dnkc-rate ile $n (\hat\theta_n - \theta_0) = O_P(1)$ olduğunu gösterin. İpucu: $d(\theta) = \lvert \theta - \theta_0 \rvert^{1/2}$.
:::

::: exercise exr:dnkc-bridge-eigenvalues {level=4 source=andersondarling1952}
1. $j \ge 1$ için $\int_0^1 (\min(s, t) - s t) \sin(\pi j s) \, ds = \frac{1}{\pi^2 j^2} \sin(\pi j t)$ olduğunu gösterin.
2. Bağımsız $N(0, 1)$ dağılımlı $Z_j$ değişkenleriyle, hemen hemen kesin olarak $\int_0^1 B(t)^2 \, dt = \sum_{j \ge 1} Z_j^2 / (\pi^2 j^2)$ olduğunu gösterin.
3. Bu dağılımın ortalamasını, varyansını ve Laplace dönüşümünü bulun.
:::

::: exercise exr:dnkc-normality-table {level=2 compute=true}
@ex:dnkc-normality örneğini genişletin: $n = 20$ için $\hat D$'nin $\%10$, $\%5$ ve $\%1$ noktalarını bulun. $\%5$ düzeyindeki test, üstel bir dağılımdan gelen veri için ne sıklıkta reddeder?
:::

::: exercise exr:dnkc-lean {level=2 lean=true}
@thm:dnkc-gc-bracketing teoremini Lean'de, parantezlerin uçları için güçlü yasadan ispatlayın. Burada `E n f`, `f`'nin ilk $n$ veri üzerinden ortalamasıdır; bu, `f`'nin monoton bir fonksiyonudur.

```lean
open MeasureTheory Filter Topology

example {S : Type*} [MeasurableSpace S] {P : Measure S} (E : ℕ → (S → ℝ) → ℝ)
    (hE : ∀ n, Monotone (E n)) (F : Set (S → ℝ)) (hF : ∀ f ∈ F, Integrable f P)
    (hB : ∀ ε > 0, ∃ B : Finset ((S → ℝ) × (S → ℝ)),
      (∀ b ∈ B, Integrable b.1 P ∧ Integrable b.2 P ∧ ∫ x, b.2 x ∂P < ∫ x, b.1 x ∂P + ε ∧
        Tendsto (E · b.1) atTop (𝓝 (∫ x, b.1 x ∂P)) ∧
        Tendsto (E · b.2) atTop (𝓝 (∫ x, b.2 x ∂P))) ∧
      ∀ f ∈ F, ∃ b ∈ B, b.1 ≤ f ∧ f ≤ b.2) :
    ∀ ε > 0, ∀ᶠ n in atTop, ∀ f ∈ F, |E n f - ∫ x, f x ∂P| < ε := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** @fig:dnkc-equicontinuity yardımıyla eş sürekliliğin neyi yasakladığını açıklayın.
- **Tartışın.** Bootstrap neden ortanca için işe yarar da en iyi aralık için yaramaz?
- **Proje.** İlginizi çeken iki örneklemin en büyük uzaklığını ve onun kesin olasılığını bulun.
