---
title: Alıştırmalar
source: content/P3-probability-theory/05-weak-convergence/exercises.md
source_hash: "d3c481ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:wconv-uniform-grid {level=1}
$X_n$, $\{1/n, 2/n, \ldots, n/n\}$ kümesinin $n$ noktası üzerinde, $U$ ise $[0, 1]$ üzerinde düzgün olsun.

1. $X_n$'nin $F_n$ dağılım fonksiyonunu hesaplayın ve $0 \le x \le 1$ için $|F_n(x) - x| \le 1/n$ olduğunu gösterin.
2. @prop:wconv-cdf ile $X_n \Rightarrow U$ sonucunu çıkarın. $\mathbb{P}(X_n \in \mathbb{Q}) \to \mathbb{P}(U \in \mathbb{Q})$ olur mu? Cevabı @def:wconv-continuity-set ile açıklayın.
:::

::: exercise exr:wconv-dirac {level=1}
$x_n$ ve $x$, bir $S$ metrik uzayının noktaları olsun. @ex:wconv-point-masses örneği, $x_n \to x$ ise $\delta_{x_n} \Rightarrow \delta_x$ olduğunu gösterir. Karşıtını ispatlayın. $f(y) = \max(0, 1 - d(y, x)/\varepsilon)$ fonksiyonunu kullanın.
:::

::: exercise exr:wconv-normal-tight {level=1}
$M > 0$ ve $s_0 > 0$ olsun. $|m| \le M$ ve $0 < s \le s_0$ koşullarını sağlayan $N(m, s^2)$ normal dağılımlarının ailesinin sıkı olduğunu gösterin: $M$ ve $s_0$ cinsinden, $N(m, s^2)([-a, a]) \ge 0.99$ eşitsizliğini hepsi için birden sağlayan bir $[-a, a]$ aralığı bulun. $s > 0$ için $N(0, s^2)$ ailesi sıkı mıdır?
:::

::: exercise exr:wconv-closed-open {level=2}
$\mu_n$, $(0, 1/n)$ üzerindeki düzgün dağılım olsun.

1. $\mu_n \Rightarrow \delta_0$ olduğunu gösterin.
2. $\limsup_n \mu_n(F) < \delta_0(F)$ olan kapalı bir $F$ kümesi ve $\liminf_n \mu_n(G) > \delta_0(G)$ olan açık bir $G$ kümesi bulun.
3. $(-1, 1)$, $[0, 1]$, $(0, 2)$ ve $\{1/2\}$ kümelerinden hangileri $\delta_0$'ın süreklilik kümesidir? Hangileri için $\mu_n(A) \to \delta_0(A)$ sağlanır?
:::

::: exercise exr:wconv-discontinuity-set {level=2}
$h : S \to S'$ metrik uzaylar arasında bir fonksiyon ve $D_h$ onun süreksizlik noktalarının kümesi olsun. $k \ge 1$ için $A_k$, şu özelliği olan $x$ noktalarının kümesi olsun: her $\delta > 0$ için $d(x, y) < \delta$, $d(x, z) < \delta$ ve $d'(h(y), h(z)) \ge 1/k$ olan $y, z$ vardır.

1. $D_h = \bigcup_k A_k$ olduğunu gösterin.
2. Her $A_k$'nin kapalı olduğunu gösterin. Böylece $h$ Borel olmasa bile $D_h$ bir Borel kümesidir.
:::

::: exercise exr:wconv-shrinking-family {level=2}
$\mathcal{F}$, $n \ge 1$ için $N(0, 1/n)$ dağılımlarının ailesi olsun.

1. $\mathcal{F}$'nin sıkı olduğunu gösterin.
2. $\mathcal{F}$'nin dağılımlarından oluşan dizilerin bütün zayıf limitlerini bulun. $\delta_0$'ın bunlardan biri olduğunu ve $\mathcal{F}$'de bulunmadığını gösterin.
3. $\mathcal{F}$'nin göreli kompakt olduğu, ama zayıf yakınsaklık için kapalı olmadığı sonucunu çıkarın.
:::

::: exercise exr:wconv-wald {level=2}
$S_n$, parametreleri $n$ ve $p \in (0, 1)$ olan bir binom değişkeni ve $\hat p_n = S_n / n$ olsun.

1. $\sqrt{\hat p_n (1 - \hat p_n)}$'nin olasılıkta $\sqrt{p(1-p)}$'ye yakınsadığını gösterin.
2. Paydanın $0$ olduğu yerde hangi değer alınırsa alınsın $\sqrt{n} \, (\hat p_n - p) / \sqrt{\hat p_n (1 - \hat p_n)} \Rightarrow Z$ olduğunu gösterin.
3. $p = \frac12$ için $Y_n = \sqrt{n} \, (\hat p_n - p)$ olsun. $Y_n \Rightarrow N(0, \frac14)$ olduğunu, ama $Y_n' \Rightarrow N(0, \frac14)$ olan ikinci bir $Y_n'$ dizisi için $Y_n / Y_n'$'nün dağılımda $1$'e yakınsamak zorunda olmadığını gösterin. @thm:wconv-slutsky teoreminde ne bozulur?
:::

::: exercise exr:wconv-delta-method {level=2}
$\sqrt{n} \, (\hat\theta_n - \theta) \Rightarrow N(0, \sigma^2)$ olsun ve $g$, $\theta$ noktasında türevlenebilir olsun.

1. $\hat\theta_n$'nin olasılıkta $\theta$'ya yakınsadığını gösterin.
2. $g(t) - g(\theta) = (g'(\theta) + r(t))(t - \theta)$ yazın; burada $t \to \theta$ iken $r(t) \to 0$ ve $r(\theta) = 0$'dır. $r(\hat\theta_n)$'nin olasılıkta $0$'a yakınsadığını gösterin.
3. @thm:wconv-slutsky ile $\sqrt{n} \, (g(\hat\theta_n) - g(\theta)) \Rightarrow N(0, g'(\theta)^2 \sigma^2)$ sonucunu çıkarın.
4. Ortalaması $\theta$ olan bağımsız ve aynı dağılımlı üstel değişkenlerin örneklem ortalaması için $\sqrt{n} \, (1/\bar X_n - 1/\theta)$'nın limit dağılımını bulun.
:::

::: exercise exr:wconv-quantile-gap {level=2}
@exr:wconv-uniform-grid alıştırmasındaki gibi $\mu_n$, $\{1/n, \ldots, n/n\}$ üzerindeki ve $\mu$, $[0, 1]$ üzerindeki düzgün dağılım olsun. @prop:wconv-skorokhod-real önermesindeki kantil bağlaşımı için $\mathbb{E}|X_n - X|$ değerini hesaplayın ve bunun $\int |F_n(x) - F(x)| \, dx$ değerine eşit olduğunu kontrol edin.
:::

::: exercise exr:wconv-wasserstein {level=3}
$F$ ve $G$, ortalaması sonlu olan dağılımların dağılım fonksiyonları olsun. Şunu gösterin:
$$ \int_0^1 |F^{-1}(u) - G^{-1}(u)| \, du = \int_{-\infty}^\infty |F(x) - G(x)| \, dx . $$
İki taraf da, $\mathbb{R} \times (0, 1)$ içinde iki grafiğin arasında kalan $(x, u)$ noktalarının kümesinin alanıdır. @prop:rv-quantile-switch önermesindeki değiştirme kuralını kullanarak bu kümeyi iki biçimde tanımlayın ve Tonelli teoremini kullanın.
:::

::: exercise exr:wconv-semicontinuous {level=3}
Her $t$ için $\{f > t\}$ açıksa $f : S \to \mathbb{R}$ fonksiyonuna alttan yarı sürekli denir. Bir $S$ metrik uzayı üzerinde $\mu_n \Rightarrow \mu$ olsun.

1. $f$ alttan yarı sürekli ve alttan sınırlı olsun. $\liminf_n \int f \, d\mu_n \ge \int f \, d\mu$ olduğunu gösterin. @thm:wconv-portmanteau teoreminin (4) biçimini ve @prop:fub-tail-formula önermesini kullanın.
2. Buradan @thm:wconv-portmanteau teoreminin (3) biçimini çıkarın; @eq:wconv-fatou Fatou eşitsizliğini de @prop:wconv-skorokhod-real önermesini kullanmadan çıkarın.
:::

::: exercise exr:wconv-helly-compact {level=3}
$\bar{\mathbb{R}} = [-\infty, \infty]$ kümesini $d(x, y) = |\arctan x - \arctan y|$ metriğiyle alın. Bu, kompakt bir metrik uzaydır.

1. @thm:wconv-prokhorov ile $\bar{\mathbb{R}}$ üzerindeki her dağılım dizisinin zayıf yakınsak bir alt dizisi olduğunu gösterin.
2. Bunu kullanarak @thm:wconv-helly teoremini yeniden ispatlayın: $\bar{\mathbb{R}}$ üzerindeki limit dağılım eksik dağılım fonksiyonunu verir ve kaybolan kütle $\{-\infty, \infty\}$ kümesinin kütlesidir.
:::

::: exercise exr:wconv-prokhorov-real {level=3}
@thm:wconv-prokhorov teoreminin ikinci yarısını $\mathbb{R}$ üzerinde doğrudan ispatlayın. $\mathcal{F}$, $\mathbb{R}$ üzerinde, içindeki her dizinin zayıf yakınsak bir alt dizisi olan bir dağılım ailesi olsun. $\mathcal{F}$'nin sıkı olmadığını varsayın ve $\mu_n([-n, n]) \le 1 - \varepsilon$ olacak şekilde $\varepsilon > 0$ ile $\mu_n \in \mathcal{F}$ seçin. Limiti $\mu$ olan zayıf yakınsak bir alt dizi alın ve çelişkiye ulaşmak için @thm:wconv-portmanteau teoreminin (4) biçiminde $(-m, m)$ açık kümelerini kullanın.
:::

::: exercise exr:wconv-levy-metric {level=3}
1. @eq:wconv-levy Lévy uzaklığının $\mathbb{R}$ üzerindeki dağılım fonksiyonları üzerinde bir metrik olduğunu gösterin. Üçgen eşitsizliği için, $(F, G)$ için $\varepsilon_1$ ile ve $(G, H)$ için $\varepsilon_2$ ile verilen koşulların, $(F, H)$ için $\varepsilon_1 + \varepsilon_2$ ile verilen koşulu doğurduğunu gösterin.
2. $\mu_n \Rightarrow \mu$ ve $\varepsilon > 0$ olsun. $x_i - x_{i-1} < \varepsilon$, $F(x_0) < \varepsilon$ ve $F(x_k) > 1 - \varepsilon$ olacak şekilde $F$'nin $x_0 < x_1 < \cdots < x_k$ süreklilik noktalarını seçin. Yeterince büyük bütün $n$ için $L(F_n, F) \le 2\varepsilon$ olduğunu gösterin. Bu, @prop:wconv-metric önermesinin 1. maddesini tamamlar.
:::

::: exercise exr:wconv-prokhorov-1956 {level=4 source=prokhorov1956}
Prokhorov'un 1956 tarihli makalesinin ilk bölümünü okuyun. Prokhorov, tam ve ayrılabilir bir metrik uzay üzerindeki dağılımlarla ve @def:wconv-levy-prokhorov içindeki metrikle çalışır. Bir dağılım ailesinin göreli kompakt olması için verdiği koşulu bulun ve onu @def:wconv-tight ve @thm:wconv-prokhorov ile karşılaştırın. Prokhorov'un sonuçlarından hangilerini bu bölüm ispatlamadı?
:::

::: exercise exr:wconv-skorokhod-1956 {level=4 source=skorokhod1956}
Skorokhod'un 1956 tarihli makalesinin ilk kısımlarını okuyun. Temsil teoreminin ifadesini bulun ve onu @thm:wconv-skorokhod ile karşılaştırın. Skorokhod, yolları sıçrayabilen süreçlerle çalışır. Bu tür yollar arasındaki düzgün uzaklığın neden iyi bir metrik olmadığını ve onun yerine ne tür bir uzaklık koyduğunu kendi sözlerinizle açıklayın.
:::

::: exercise exr:wconv-distance-compute {level=2 compute=true}
@alg:wconv-kolmogorov-distance ve @alg:wconv-levy-distance algoritmalarını, $p = 0.1$ için standartlaştırılmış binom sayısına normal dağılıma karşı uygulayın.

1. $n = 10$, $100$, $1000$ ve $10^4$ için $K_n$ ve $L_n$ değerlerini ve $\sqrt{n} \, K_n$ ile $\sqrt{n} \, L_n$ çarpımlarını hesaplayın.
2. $K_n$ değerini, $p = 0.1$ için @prop:berry-esseen içindeki Berry-Esseen sınırıyla karşılaştırın.
3. Çarpımları, $p = 0.5$ ve $p = 0.3$ için @ex:wconv-distances içindeki çarpımlarla karşılaştırın. $p$'ye nasıl bağlıdırlar?
:::

::: exercise exr:wconv-lean {level=2 lean=true}
Mathlib'de bir $\Omega$ topolojik uzayındaki dağılımlar, zayıf yakınsaklık topolojisiyle `ProbabilityMeasure Ω` tipini oluşturur. @thm:wconv-portmanteau teoreminin kapalı küme biçimini (3) `ProbabilityMeasure.limsup_measure_closed_le_of_tendsto` ile ispatlayın. Ölçüler, kümeler üzerinde tanımlı ve `ℝ≥0∞` değerli fonksiyonlara dönüştürülür.

```lean
open MeasureTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] [TopologicalSpace Ω] [OpensMeasurableSpace Ω]
    [HasOuterApproxClosed Ω] {μ : ProbabilityMeasure Ω} {μs : ℕ → ProbabilityMeasure Ω}
    (hμ : Tendsto μs atTop (𝓝 μ)) {F : Set Ω} (hF : IsClosed F) :
    limsup (fun n ↦ (μs n : Measure Ω) F) atTop ≤ (μ : Measure Ω) F := by
  sorry
```
:::
