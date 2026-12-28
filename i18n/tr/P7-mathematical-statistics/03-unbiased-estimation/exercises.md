---
title: Alıştırmalar
source: content/P7-mathematical-statistics/03-unbiased-estimation/exercises.md
source_hash: "14e9e4a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:unbi-poisson-square {level=1}
Ortalaması $\lambda$ olan $n$ bağımsız Poisson sayımından $\lambda^2$'nin en iyi yansız kestiricisini bulun.
:::

::: exercise exr:unbi-exponential-information {level=1}
Yoğunluğu $\frac1\beta e^{-x/\beta}$, $x > 0$ olan $n$ bağımsız değerin, $\beta$ ortalaması hakkındaki ve $\frac1\beta$ hızı hakkındaki bilgisini hesaplayın. İkisinden hangisinin alt sınıra ulaşan bir yansız kestiricisi vardır?
:::

::: exercise exr:unbi-normal-information {level=1}
$N(\mu, \sigma^2)$'nin bilgi matrisini $(\mu, \sigma)$ parametrelerine ve $(\mu, \sigma^2)$ parametrelerine göre bulun. $n$ değerden $\sigma^2$ için alt sınır nedir? $S^2$ ona ulaşır mı?
:::

::: exercise exr:unbi-root {level=1}
Tura olasılığı $p \in (0, 1)$ olan bir paranın $n$ atışından $\sqrt p$'nin yansız kestiricisi olmadığını gösterin.
:::

::: exercise exr:unbi-exponential-of-mean {level=2}
$X_1, \ldots, X_n$ bağımsız ve dağılımları $N(\theta, 1)$ olsun. $e^\theta$'nın en iyi yansız kestiricisini bulun. Varyansının $e^{2\theta}(e^{1/n} - 1)$ olduğunu ve her $n$ için $\frac1n e^{2\theta}$ alt sınırının üstünde kaldığını gösterin. @thm:unbi-hcr daha iyi bir sınır verir mi?
:::

::: exercise exr:unbi-groups {level=2}
On ürünün her biri, bağımsız olarak, $p$ olasılıkla kusurludur. Bütün grubun testi yalnızca en az birinin kusurlu olup olmadığını söyler. Kusurlu ürünlerin sayısındaki ve testin sonucundaki, $p$ hakkındaki bilgiyi bulun. $p = 0.01$ ve $p = 0.2$ için bilginin ne kadarı kalır?
:::

::: exercise exr:unbi-product {level=2}
$X$ ve $Y$ bağımsız ve dağılımları $N(\alpha, 1)$ ve $N(\beta, 1)$ olsun. $\alpha\beta$'nın bir yansız kestiricisi için alt sınırı ve en iyi yansız kestiricinin varyansını bulun.
:::

::: exercise exr:unbi-equality-family {level=2}
$\Theta$ açık bir aralık olsun ve model $I > 0$ ile bilgi koşullarını sağlasın. $T$, hemen hemen kesin olarak sabit olmayan ve $E_\theta T^2$'si her $\theta$ yakınında sınırlı olan gerçek değerli bir istatistik olsun ve her $\theta \in \Theta$ noktasında @eq:unbi-cramer-rao alt sınırına ulaşsın. $\mu$'ye göre hemen her $x$ için $p_\theta(x) = e^{a(\theta) T(x) - b(\theta)} p_{\theta_0}(x)$ olduğunu gösterin.
:::

::: exercise exr:unbi-location {level=2}
$f > 0$, $\mathbb{R}$ üzerinde $J = \int f'^2/f < \infty$ olan sürekli türevlenebilir bir yoğunluk olsun. $f(x - \theta)$, $\theta \in \mathbb{R}$ yoğunluklarının $I(\theta) = J$ ile bilgi koşullarını sağladığını gösterin. Dağılım fonksiyonu $\frac{1}{1 + e^{-x}}$ olan lojistik dağılım için $J$'yi hesaplayın.
:::

::: exercise exr:unbi-gini {level=2}
$(0, 1)$ üzerinde düzgün dağılımlı $n$ bağımsız değer için Gini'nin ortalama farkının varyansını hesaplayın. Bu istatistik neyi kestirir?
:::

::: exercise exr:unbi-same-information {level=3}
Model bilgi koşullarını sağlasın ve $T$, her $\theta$ için $I_T(\theta) = I(\theta)$ olan bir istatistik olsun.

1. $\Theta$ bağlantılı olsun. $T$'nin yeterli olduğunu gösterin. İpucu: skorun bir yol boyunca integralini alın.
2. $\Theta = (0, 1) \cup (2, 3)$ olan bir model ve yeterli olmayan böyle bir $T$ bulun.
:::

::: exercise exr:unbi-van-trees-vector {level=4 source=gilllevit1995}
Model $\Theta \subseteq \mathbb{R}^k$ üzerinde bilgi koşullarını sağlasın. $w = u^2$ bir önsel yoğunluk olsun; burada $u \ge 0$, $\mathbb{R}^k$ üzerinde sürekli türevlenebilirdir ve $\Theta$'nın kompakt bir alt kümesinin dışında $0$'dır. $\psi \colon \Theta \to \mathbb{R}$ sürekli türevlenebilir olsun. $J = 4 \int \nabla u \nabla u^{\mathsf T} \, d\theta$, $M = \int I w \, d\theta + J$ ve $a = \int w \nabla \psi \, d\theta$ olsun. $M$'nin tersinir olduğunu ve her gerçek değerli $T$ istatistiği için $\int E_\theta (T - \psi(\theta))^2 w(\theta) \, d\theta \ge a^{\mathsf T} M^{-1} a$ olduğunu gösterin.
:::

::: exercise exr:unbi-hcr-constant {level=3}
$B_n = \sup_{0 < u < 1} \frac{u^2}{(1 - u)^{-n} - 1}$ olsun. $n^2 B_n \to \max_{x > 0} \frac{x^2}{e^x - 1} = 0.6476\ldots$ olduğunu ve maksimumun $x = 2(1 - e^{-x})$ denkleminin pozitif kökünde alındığını gösterin.
:::

::: exercise exr:unbi-negative-chance {level=2 compute=true}
`examples/P7/bounds` içindeki `NegativeChance` ile beşer değerlik altı parti için @eq:unbi-negative olasılığının $\sigma_A^2/\sigma^2$'ye göre tablosunu yapın. Hangi oranlar için $0.05$'in altındadır? İkişer değerlik on beş partiyle karşılaştırın.
:::

::: exercise exr:unbi-lean {level=2 lean=true}
@thm:unbi-zero-covariance teoreminin cebirini Lean'de ispatlayın. Bir iç çarpım uzayında $d$, bir $Z$ alt uzayına ortogonal olsun. O zaman $u \in Z$ olan hiçbir $d + u$ vektörü $d$'den kısa değildir. Yararlı bir ad `norm_add_sq_real` adıdır.

```lean
example {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℝ H] (Z : Submodule ℝ H)
    (d : H) (hd : ∀ u ∈ Z, inner ℝ d u = 0) (u : H) (hu : u ∈ Z) :
    ‖d‖ ≤ ‖d + u‖ := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** @fig:unbi-score-projection yardımıyla, bilinmeyen bir ölçeğin bir şeklin kestirimini neden kötüleştirdiğini açıklayın.
- **Tartışın.** Bir program parti varyansını $-12$ olarak bildiriyor. Rapora ne yazarsınız?
- **Proje.** Aynı türden beş şeyi, her birini dörder kez ölçün. İki varyans bileşenini de kestirin.
