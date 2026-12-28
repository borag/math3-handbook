---
title: Alıştırmalar
source: content/P7-mathematical-statistics/01-models-sufficiency/exercises.md
source_hash: "c16c8c82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:smod-uniform-likelihood {level=1}
$\theta > 0$ olmak üzere $(0, \theta)$ üzerindeki düzgün dağılımdan alınan $n$ büyüklüğündeki bir örneklemin yoğunluğunu yazın. Tek bileşenli bir yeterli istatistik bulun ve $0.5$, $2$, $1.2$ örneklemi için olabilirlik fonksiyonunu çizin.
:::

::: exercise exr:smod-beta {level=1}
$a, b > 0$ için yoğunlukları $x^{a-1} (1 - x)^{b-1}$ ile orantılı olan, $(0, 1)$ üzerindeki beta dağılımlarını bir üstel aile olarak yazın. $\eta$, $T$, $h$, $A$ ve $\Xi$'yi verin ve $E \ln X$'i bir türev olarak bulun.
:::

::: exercise exr:smod-exponential-split {level=1}
$X_1$ ve $X_2$, aynı $b$ hızına sahip bağımsız üstel değişkenler olsun. $X_1 + X_2 = s$ verildiğinde $X_1$ değişkeninin $(0, s)$ üzerinde düzgün dağılımlı olduğunu gösterin. Toplamdan yeni bir ikiliyi nasıl üretirsiniz?
:::

::: exercise exr:smod-geometric {level=1}
Geometrik dağılım için $x = 0, 1, 2, \ldots$ ve $0 < p < 1$ olmak üzere $P(x) = p (1 - p)^x$'tir. Bunu $T(x) = x$ ile bir üstel aile olarak yazın. Ortalamayı ve varyansı $A$'dan bulun.
:::

::: exercise exr:smod-one-to-one {level=2}
1. $T$ yeterli olsun ve $f$, görüntüsü ve tersi ölçülebilir olan, birebir ölçülebilir bir dönüşüm olsun. $f(T)$'nin yeterli olduğunu gösterin.
2. Sabit bir istatistiğin ancak ve ancak modelin bütün dağılımları eşitse yeterli olduğunu gösterin.
:::

::: exercise exr:smod-three-normals {level=2}
$\theta \in \{0, 1, 2\}$ olmak üzere $N(\theta, 1)$'den alınan bir örneklem için toplamın minimal yeterli olduğunu gösterin. Toplam tam mıdır?
:::

::: exercise exr:smod-uniform-max {level=2}
$\theta > 0$ olmak üzere $(0, \theta)$ üzerindeki düzgün dağılımdan alınan bir örneklemin maksimumunun tam bir istatistik olduğunu gösterin.
:::

::: exercise exr:smod-shifted {level=2}
$n \ge 2$ büyüklüğündeki bir örneklemin yoğunluğu, bilinmeyen $a \in \mathbb{R}$ ve $b > 0$ ile, $x > a$ için $b e^{-b(x - a)}$'dır. $X_{(1)}$ ve $\sum_i (X_i - X_{(1)})$'in bağımsız olduğunu gösterin.
:::

::: exercise exr:smod-bounded-only {level=2}
$0 < \theta < 1$ için $P_\theta(X = -1) = \theta$ ve $x = 0, 1, 2, \ldots$ için $P_\theta(X = x) = (1 - \theta)^2 \theta^x$ olsun. $X$'in sınırlı tam olduğunu ama tam olmadığını gösterin.
:::

::: exercise exr:smod-space-shapes {level=3}
$\mu$, $\mathbb{R}$ üzerindeki Lebesgue ölçüsü olsun ve $T(x) = x$ olsun. $\Xi$'nin $[-1, 1]$, $(-1, 1]$ ve $\{0\}$ olduğu $h > 0$ fonksiyonları bulun.
:::

::: exercise exr:smod-double-exponential {level=3}
Bir örneklem, $\theta \in \mathbb{R}$ olmak üzere $\frac12 e^{-\lvert x - \theta \rvert}$ yoğunluğundan gelsin. Sıralanmış örneklemin minimal yeterli olduğunu gösterin.
:::

::: exercise exr:smod-subfamily {level=3}
$\{0, 1, 2, 3\}$ üzerinde $P_1 = (\frac12, \frac12, 0, 0)$, $P_2 = (\frac13, \frac23, 0, 0)$ ve $P_3 = (0, 0, \frac12, \frac12)$ olsun. $T(x) = x$'in $\{P_1, P_2, P_3\}$ için yeterli, $\{P_1, P_2\}$ için minimal yeterli olduğunu ama üç dağılımın hepsi için minimal yeterli olmadığını gösterin. @thm:smod-minimal-ratio teoreminin hangi varsayımı sağlanmaz? Minimal yeterli bir istatistik bulun.
:::

::: exercise exr:smod-koopman {level=4 source=barndorffnielsenpedersen1968}
$\mathcal{P}$, bir $I$ açık aralığı üzerinde, her birinin türevi sürekli olan pozitif $p_P$ yoğunluklarına sahip dağılımların bir ailesi olsun ve $P_0 \in \mathcal{P}$ olsun. Bir $n \ge 2$ için $T \colon I^n \to \mathbb{R}$ sürekli olsun ve her $P$ için $\prod_i p_P(x_i)/p_{P_0}(x_i)$ oranı her $x \in I^n$ noktasında $T(x)$'in bir fonksiyonu olsun. $q_P = \ln(p_P/p_{P_0})$ alın.

1. Açık bir disk üzerindeki hiçbir sürekli gerçek fonksiyonun birebir olmadığını gösterin.
2. Bütün $P, R \in \mathcal{P}$ ve $x, y \in I$ için $q_P'(x) \, q_R'(y) = q_P'(y) \, q_R'(x)$ olduğunu gösterin.
3. Bundan $\mathcal{P}$'nin tek istatistikli bir üstel aile olduğunu çıkarın.
:::

::: exercise exr:smod-fit-compute {level=2 compute=true}
@alg:smod-resample ile, toplamı $36$ olan on sayımlık $100\,000$ yeni küme üretin. @eq:smod-counts içindeki on sayımın varyansı büyük olduğunda reddeden uyum testinin $p$-değerini bulun. Ne sonuca varırsınız?
:::

::: exercise exr:smod-lean {level=2 lean=true}
Sonlu bir $\mathcal{X}$ için $h$ ifadesi $T$'nin yeterli olduğunu söyler. $T$'nin birebir bir fonksiyonunun da yeterli olduğunu Lean'de ispatlayın. İşe yarayacak bir ad `Function.Injective.eq_iff` adıdır.

```lean
example {Θ X 𝒯 𝒱 : Type*} [Fintype X] [DecidableEq 𝒯] [DecidableEq 𝒱]
    (P : Θ → X → ℝ) (T : X → 𝒯) (f : 𝒯 → 𝒱) (hf : Function.Injective f)
    (h : ∃ κ : 𝒯 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with T y = T x, P θ y) * κ (T x) x) :
    ∃ κ : 𝒱 → X → ℝ, ∀ θ x,
      P θ x = (∑ y with f (T y) = f (T x), P θ y) * κ (f (T x)) x := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Yeterli bir istatistiğin neyi tuttuğunu ve neyi attığını on atış ve bir deste kart kullanarak açıklayın.
- **Tartışın.** Bir laboratuvar, her ölçüm dizisinin yalnızca ortalamasını ve varyansını saklıyor. Hangi modellerde hiçbir şey kaybolmaz? Artık ne kontrol edilemez?
- **Proje.** Bir gazeteden ya da bir rapordan bir sayım tablosu seçin. Tek hızlı bir Poisson dağılımının uyup uymadığını @alg:smod-resample ile, bir kez varyansla, bir kez de kendi seçtiğiniz bir istatistikle test edin.
