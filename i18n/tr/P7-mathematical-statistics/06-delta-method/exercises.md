---
title: Alıştırmalar
source: content/P7-mathematical-statistics/06-delta-method/exercises.md
source_hash: "6ccd182a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dlth-reciprocal {level=1}
Verinin ortalaması $\mu > 0$ ve varyansı $\sigma^2 > 0$ olsun. $\sqrt n \, (1/\bar X - 1/\mu)$'nün ve $\sqrt n \, (\ln \bar X - \ln \mu)$'nün limit dağılımlarını bulun. Üstel veri için ikinci dağılımın özelliği nedir?
:::

::: exercise exr:dlth-square {level=1}
Verinin ortalaması $\mu$ ve varyansı $\sigma^2 > 0$ olsun. $\bar X^2$'nin limit dağılımını, doğru hızla, $\mu = 0$ ve $\mu \ne 0$ için bulun.
:::

::: exercise exr:dlth-log-odds {level=1}
Bağımsız iki grubun büyüklükleri $n_1, n_2 \to \infty$ ve başarı olasılıkları $p_1, p_2 \in (0, 1)$'dir. Kısım 6.1'deki $\hat\beta$'nın varyansının, sayımların terslerinin toplamıyla kestirildiğini gösterin. Tablonun bahis oranlarının oranı için bir aralık hesaplayın.
:::

::: exercise exr:dlth-median-mean {level=1}
$N(\mu, \sigma^2)$'den gelen veri için (ortanca, ortalama) çiftinin limit dağılımını bulun. Farkları neden ortalamadan neredeyse bağımsızdır?
:::

::: exercise exr:dlth-gini {level=2}
Gini'nin ortalama farkı, $\lvert X_i - X_j \rvert$'nin bütün $i < j$ çiftleri üzerinden ortalamasıdır. Varyansı sonlu olan veri için limit dağılımını bulun. Ortalaması $1$ olan üstel dağılım için varyansı hesaplayın.
:::

::: exercise exr:dlth-poisson-tests {level=2}
$40$ Poisson sayımının toplamı $50$'dir. Ortalamanın $1$ olduğu hipotezini @thm:dlth-wilks teoreminin üç istatistiğiyle test edin. Hangi veri $Q_n^W$'yi işe yaramaz kılar?
:::

::: exercise exr:dlth-invariance {level=2}
$g$ artan bir fonksiyon olmak üzere $\eta = g(\theta)$ olsun. $\eta$ için $Q_n^L$'den elde edilen aralığın, $\theta$ için olanın görüntüsü olduğunu gösterin. @exr:dlth-poisson-tests içindeki sayımlar için ortalamanın Wald aralığını, logaritmayla ve logaritmasız, hesaplayın.
:::

::: exercise exr:dlth-symmetry {level=2}
Bir tablonun $a$ satırı ve $a$ sütunu vardır ve olasılıkları pozitiftir. Bütün $i, j$ için $\pi_{ij} = \pi_{ji}$ hipotezi için Pearson istatistiğini ve serbestlik derecesini bulun.
:::

::: exercise exr:dlth-two-variances {level=2}
Büyüklüğü $n$ olan bağımsız iki örneklem, varyansları aynı ve standartlaştırılmış dördüncü momentleri aynı $\kappa = E(X - \mu)^4/\sigma^4 > 1$ olan dağılımlardan geliyor. $\sqrt n \, \ln(S_1^2/S_2^2)$'nin limit dağılımını bulun. $\%5$ düzeyindeki bir test, normal veri için olan kritik değeri alıyor. Laplace dağılımının değeri olan $\kappa = 6$ için limitteki büyüklüğünü bulun.
:::

::: exercise exr:dlth-quarter {level=2}
$Z \sim N(0, \mathbf{1}_2)$ olsun ve $S$, köşesi $0$ ve açısı $\alpha \in (0, \pi)$ olan kapalı bir açısal bölge olsun. $\lvert Z \rvert^2 - d(Z, S)^2$'nin dağılımının, ağırlıkları @eq:dlth-weights olan dağılım olduğunu gösterin. $S = I^{1/2} \{ h_1, h_2 \ge 0 \}$ için $\alpha$'yı ve $\alpha = \frac\pi2$ için $\%5$ düzeyindeki kritik değeri bulun.
:::

::: exercise exr:dlth-kendall {level=3}
$(X_i, Y_i)$ bağımsız ve aynı dağılımlı çiftler olsun ve $X_1$ ile $Y_1$'in dağılım fonksiyonları sürekli $F$ ve $G$ olsun. Kendall'ın $\hat\tau$ istatistiği, $\operatorname{sgn} \big( (X_i - X_j)(Y_i - Y_j) \big)$'nin bütün $i < j$ üzerinden ortalamasıdır. $X_1$ ve $Y_1$ bağımsız olsun. $\hat\tau$'nun izdüşümünü, kesin varyansını ve limit dağılımını bulun. $Y_1 = X_1$ için ne değişir?
:::

::: exercise exr:dlth-equations {level=3}
$\gamma$, $\theta_0$'ın bir komşuluğundan $\mathbb{R}^r$'ye iki kez sürekli türevlenebilir bir dönüşüm olsun, $\gamma(\theta_0) = 0$ olsun ve $\theta_0$'daki türevinin rankı $r$ olsun.

1. $\gamma(\theta) = 0$ hipotezinin Kısım 6.6'daki anlamda $r$ koşul koyduğunu gösterin.
2. $\delta$, $\theta_0$ yakınında sıfırları aynı olan böyle ikinci bir dönüşüm olsun. $\gamma$ ve $\delta$ için Wald istatistiklerinin farkının $o_P(1)$ olduğunu gösterin.
:::

::: exercise exr:dlth-boot-square {level=3}
Verinin ortalaması $0$ ve varyansı $\sigma^2 > 0$ olsun ve $W_n = \sqrt n \, \bar X$ olsun. $P^*(\bar X^{*2} < \bar X^2) = \Phi(2 \lvert W_n \rvert / \sigma) - \frac12 + o_P(1)$ olduğunu gösterin. Bootstrap'ın $\varphi(x) = x^2$ için tutarlı olmadığı sonucuna varın. $n \bar X^2$ için hangi rastgele değişkenin bootstrap dağılımı limitte doğrudur?
:::

::: exercise exr:dlth-degenerate {level=4}
$P g_j = 0$, $P g_j^2 = 1$ ve $i \ne j$ için $P g_i g_j = 0$ olmak üzere $h(x, y) = \theta + \sum_{j=1}^m \lambda_j \, g_j(x) g_j(y)$ olsun.

1. $\zeta_1 = 0$ olduğunu ve bağımsız standart normal $Z_j$'lerle $n (U_n - \theta) \Rightarrow \sum_j \lambda_j (Z_j^2 - 1)$ olduğunu gösterin.
2. $P$'nin sonlu sayıda değeri olsun. $\zeta_1 = 0$ olan her simetrik $h$'nin bu biçimde olduğunu gösterin.
3. Veri, olasılıkları $\pi_1, \ldots, \pi_m > 0$ olan hücrelerin numaraları olsun ve $h(x, y) = \mathbf{1}\{x = y\}/\pi_x - 1$ olsun. Bilinen olasılıklar için Pearson istatistiğini $U_n$ ile ifade edin ve limit dağılımını 1. maddeden çıkarın.
:::

::: exercise exr:dlth-sizes {level=2 compute=true}
Ortalaması $0.2$ olan bir Poisson dağılımı için üç testin $0.05$ düzeyindeki kesin büyüklüğünü $n = 20$, $50$, $100$ ve $200$ için hesaplayın. Düzeyine en yakın olan test hangisidir?
:::

::: exercise exr:dlth-lean {level=2 lean=true}
Tek değişken için delta yöntemini Lean'de ispatlayın. $r_n \to \infty$ yerine `hT` varsayımı vardır. `continuousAt_dslope_same` ve `TendstoInDistribution.continuous_comp_prodMk_of_tendstoInMeasure_const` işe yarar.

```lean
open MeasureTheory Filter

example {Ω Ω' : Type*} [MeasurableSpace Ω] [MeasurableSpace Ω']
    {μ : Measure Ω} [IsProbabilityMeasure μ] {ν : Measure Ω'} [IsProbabilityMeasure ν]
    (T : ℕ → Ω → ℝ) (Z : Ω' → ℝ) (r : ℕ → ℝ) (θ : ℝ) (φ : ℝ → ℝ)
    (hφ : Measurable φ) (hd : DifferentiableAt ℝ φ θ) (hm : ∀ n, AEMeasurable (T n) μ)
    (hT : TendstoInMeasure μ T atTop (fun _ => θ))
    (h : TendstoInDistribution (fun n ω => r n * (T n ω - θ)) atTop Z (fun _ => μ) ν) :
    TendstoInDistribution (fun n ω => r n * (φ (T n ω) - φ θ)) atTop
      (fun ω => Z ω * deriv φ θ) (fun _ => μ) ν := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Üç testin neden neredeyse aynı uzaklığı ölçtüğünü @fig:dlth-three-tests ile açıklayın.
- **Tartışın.** Bir program, bir varyans bileşeni için $\chi^2_1$'den bir p-değeri yazdırıyor. Onunla ne yaparsınız?
- **Proje.** @ex:dlth-three-intervals örneğindeki dört aralığı bildiğiniz bir veri için hesaplayın. Hangisine güvenirsiniz?
