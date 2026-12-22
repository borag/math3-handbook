---
title: "Alıştırmalar"
source: content/C5-data-analysis/04-ridge-lasso/exercises.md
source_hash: "6ca6a64b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rgl-one-variable {level=1}
$X$'in tek bir $x \ne 0$ sütunu olsun. Ridge regresyonunun $\hat\beta_\lambda = x^{\mathsf T} y / (x^{\mathsf T} x + \lambda)$ verdiğini ve bunun, en küçük kareler katsayısının $\operatorname{df}(\lambda)$ katı olduğunu gösterin. Hangi $\lambda$ için en küçük kareler katsayısının yarısıdır?
:::

::: exercise exr:rgl-soft-numbers {level=1}
$X$ üç sütunlu, $X^{\mathsf T} X = n I$ ve en küçük kareler katsayıları $z = (3, -0.5, 1.2)$ olsun. $\lambda = 1$ için lasso çözümünü, $\lambda = n$ için ridge çözümünü ve 1 eşiğinde sert eşikleme çözümünü verin. Hangi çözümün 1-normu en küçüktür?
:::

::: exercise exr:rgl-augmented {level=1}
@eq:rgl-ridge ridge kestiricisinin, altına $\sqrt{\lambda} I$'nın $p$ satırı eklenmiş $X$ matrisi ve $p$ sıfır eklenmiş $y$ vektörü için en küçük kareler kestiricisi olduğunu gösterin. $\lambda > 0$ olduğunda bu matrisin sütunları neden her $X$ için bağımsızdır?
:::

::: exercise exr:rgl-equal-columns {level=1}
$X$'in $x_1 = x_2 = x$ olan iki eşit sütunu olsun. Ridge regresyonunun bunlara eşit katsayılar verdiğini ve her birinin $\frac12 x^{\mathsf T} y / (x^{\mathsf T} x + \lambda/2)$ olduğunu gösterin. Bunu, ağırlığı birçok biçimde bölüştürebilen lassoyla karşılaştırın (@exr:rgl-unique).
:::

::: exercise exr:rgl-lambda-max {level=1}
$n = 4$ olsun, $X$'in sütunları $(1, 1, -1, -1)$ ve $(1, -1, 1, -1)$ olsun ve $y = (3, 1, -1, -3)$ olsun. $\lambda_{\max}$'ı ve $\lambda = \frac12$ için lasso çözümünü hesaplayın. Çözümünüzde @eq:rgl-kkt koşulunu kontrol edin.
:::

::: exercise exr:rgl-wine-df {level=1 compute=true}
Eğitim şaraplarında $\operatorname{df}(\lambda) = 5$ olan $\lambda$ ridge ağırlığını @eq:rgl-df üzerinde ikiye bölmeyle bulun. Test hatası nedir? Onu, lasso yoluna ilk giren beş ölçüm üzerindeki en küçük kareler uyumuyla karşılaştırın.
:::

::: exercise exr:rgl-df-derivative {level=2}
@thm:rgl-effective-df teoremini $X$'in tekil değer ayrışımı olmadan yeniden ispatlayın: $X^{\mathsf T} X$'in $\mu_j$ özdeğerlerini ve $\operatorname{tr} H_\lambda = \operatorname{tr}\big( (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} X \big)$ özdeşliğini kullanın. Sonra $\operatorname{df}'(\lambda) = -\sum_j \mu_j / (\mu_j + \lambda)^2$ olduğunu ve $\operatorname{df}$'nin $[0, \infty)$ üzerinde dışbükey olduğunu gösterin.
:::

::: exercise exr:rgl-posterior-cov {level=2}
$X$'in rankı $p$, indirgenmiş tekil değer ayrışımı $X = UDV^{\mathsf T}$ olsun. @prop:rgl-ridge-prior önermesinin 2. maddesindeki $\sigma^2 (X^{\mathsf T} X + \lambda I)^{-1}$ sonsal kovaryansını $V$ ve $d_j$'ler cinsinden yazın. Her $w$ birim vektörü için $w^{\mathsf T} \beta$'nın sonsal varyansının $\sigma^2 w^{\mathsf T} (X^{\mathsf T} X)^{-1} w$'den küçük olduğunu gösterin. $\tau \to \infty$ olduğunda sonsal beklenen değerin limiti nedir?
:::

::: exercise exr:rgl-prior-lasso {level=2}
@prop:rgl-ridge-prior önermesinin 2. maddesinde her $\beta_j$'ye, yoğunluğu $\frac{1}{2\tau} e^{-\lvert b \rvert / \tau}$ olan bağımsız Laplace önselini verin. Sonsal modun, $\lambda = \sigma^2 / (n\tau)$ ile @eq:rgl-lasso problemini çözdüğünü gösterin. Tek katsayılı modelde, $X = \mathbf{1}$ ve $n = 1$ için, $y \ne 0$ olduğunda sonsal beklenen değerin neden 0 olmadığını, modun ise küçük $\lvert y \rvert$ için neden 0 olduğunu açıklayın.
:::

::: exercise exr:rgl-orthonormal-net {level=2}
$X^{\mathsf T} X = nI$ ve $z = X^{\mathsf T} y / n$ olsun. @eq:rgl-elastic-net elastik ağının çözümünün şu olduğunu gösterin:
$$ \hat b_j = \frac{S_{\lambda\alpha}(z_j)}{1 + \lambda(1 - \alpha)} . $$
Bunu @thm:rgl-orthonormal ile karşılaştırın: hangi katsayılar 0'dır ve ötekiler nasıl küçültülür?
:::

::: exercise exr:rgl-elastic-update {level=2}
Elastik ağın koordinat güncellemesinin şu olduğunu ispatlayın:
$$ b_j = \frac{S_{\lambda\alpha}\big( x_j^{\mathsf T} r_j / n \big)}{\lVert x_j \rVert^2 / n + \lambda(1 - \alpha)} , $$
burada gösterim @prop:rgl-coordinate-update önermesindekidir. $\alpha < 1$ olduğunda iki eşit sütunun minimum noktasında eşit katsayılar aldığını gösterin.
:::

::: exercise exr:rgl-wine-raw {level=2 compute=true}
Şarapların lasso yolunu LARS ile, kendi birimlerinde merkezlenmiş ölçümlerle, $s_j$'ye bölmeden uydurun. İlk giren dört ölçüm hangileridir ve $\lambda_{\max}$ nedir? @fig:rgl-lasso-path ile karşılaştırın ve farkı @pit:ols-ridge-scale ile açıklayın.
:::

::: exercise exr:rgl-wine-seed {level=2 compute=true}
@fig:rgl-test-error hesabını, aynı kuralla ama 5 tohumuyla çekilen test kümesiyle yineleyin. En küçük test hatası hangi ağırlıklardadır ve seçilen lasso hangi ölçümleri tutar? Lasso yolunun ilk dört ölçümü değişir mi?
:::

::: exercise exr:rgl-wine-path {level=2 compute=true}
@sec:rgl-coordinate kısmındaki 100 ağırlık için sıcak başlangıçlı koordinat inişini yazın. Katsayıların 0'dan ayrılma sırasını ve her ağırlıktaki test hatasını kaydedin ve sırayı @sec:rgl-path kısmındaki düğümlerle karşılaştırarak kontrol edin. Her ağırlık kaç tarama gerektirir?
:::

::: exercise exr:rgl-lean {level=2 lean=true}
Her gerçek $X$ matrisi ve her $t > 0$ için $X^{\mathsf T} X + t I$'nın pozitif tanımlı olduğunu Lean'de, Mathlib ile ispatlayın. Demek ki @eq:rgl-ridge ridge kestiricisi vardır. `Matrix.posSemidef_conjTranspose_mul_self` ve `Matrix.PosDef.posSemidef_add` lemmalarını kullanın.

```lean
import Mathlib.LinearAlgebra.Matrix.PosDef
import Mathlib.Algebra.Order.Star.Real

open Matrix

example {n p : ℕ} (X : Matrix (Fin n) (Fin p) ℝ) {t : ℝ} (ht : 0 < t) :
    (Xᵀ * X + t • (1 : Matrix (Fin p) (Fin p) ℝ)).PosDef := by
  sorry
```
:::

::: lean exr:rgl-lean
:::

::: exercise exr:rgl-kkt-direct {level=3}
@thm:rgl-lasso-kkt teoremini alt diferansiyeller olmadan ispatlayın. “Gerek” yönü için, her iki işaretten küçük $t$'ler için $F(\hat b + t e_j)$'yi $F(\hat b)$ ile karşılaştırın. “Yeter” yönü için, her $b$ için $F(b) - F(\hat b) \ge \frac{1}{2n} \lVert X(b - \hat b) \rVert^2$ olduğunu @eq:rgl-kkt koşulundan gösterin.
:::

::: exercise exr:rgl-unique {level=3}
$E$, @prop:rgl-fit-unique önermesindeki küme olsun ve $X_E$'nin sütunlarının doğrusal bağımsız olduğunu varsayalım. Lassonun tek bir minimum noktası olduğunu ve bunun, $A = E$ ve $s_j = x_j^{\mathsf T} r / (n\lambda)$ işaretleriyle @eq:rgl-piece içindeki vektör olduğunu gösterin. $X_E$'nin sütunlarının bağımlı olduğu ve minimum noktasının tek olmadığı, iki sütunlu bir örnek verin.
:::

::: exercise exr:rgl-path-two {level=3}
$0 < \rho < 1$ olmak üzere $X^{\mathsf T} X / n = \begin{bmatrix} 1 & \rho \\ \rho & 1 \end{bmatrix}$ ve $c_1 > c_2 > 0$ olmak üzere $X^{\mathsf T} y / n = (c_1, c_2)$ olsun. Bütün lasso yolunu @eq:rgl-piece ile hesaplayın: ikinci katsayının girdiği düğümü ve iki parçayı bulun. Sütununun $y$ ile kovaryansı pozitif olduğu hâlde, ikinci katsayının $c_2 > \rho c_1$ ise pozitif işaretle, $c_2 < \rho c_1$ ise negatif işaretle girdiğini gösterin.
:::

::: exercise exr:rgl-fast-rate {level=3}
@prop:rgl-fast-rate önermesini ispatlayın. @eq:rgl-basic eşitsizliğinden ve $\lVert \beta^* \rVert_1 - \lVert \hat\beta_\lambda \rVert_1 \le \sum_{j \in S} \lvert \Delta_j \rvert - \sum_{j \notin S} \lvert \Delta_j \rvert$ eşitsizliğinden, $\Delta$'nın @def:rgl-restricted-eigenvalue tanımındaki konide olduğunu gösterin. Sonra $\sum_{j \in S} \lvert \Delta_j \rvert \le \sqrt{k} \lVert \Delta \rVert$ eşitsizliğini kullanın.
:::

::: exercise exr:rgl-tibshirani {level=4 source=tibshirani1996}
R. Tibshirani lassoyu $\lVert b \rVert_1 \le t$ kısıtı altında en küçük kareler olarak tanımladı.

1. Her $\lambda > 0$ için aynı çözümleri veren bir $t$ bulunduğunu ve bir en küçük kareler çözümünün alabileceği en küçük 1-normun altındaki her $t > 0$ için böyle bir $\lambda$ bulunduğunu gösterin. @thm:rgl-lasso-kkt teoremini ve [[karush-kuhn-tucker-conditions|KKT koşullarını]] kullanın.
2. $\lVert b \rVert_1 \le t$'nin ancak ve ancak $2^p$ işaret vektörü $s$'nin hepsi için $s^{\mathsf T} b \le t$ ise geçerli olduğunu, dolayısıyla problemin bir kuadratik program olduğunu gösterin.
3. Ortonormal sütunlar için $\lambda$'yı $t$'nin fonksiyonu olarak bulun.
:::

::: exercise exr:rgl-lars {level=4 source=efron2004}
Lasso değişikliği olmadan en küçük açı regresyonu hiçbir zaman bir değişken çıkarmaz.

1. @alg:rgl-lars algoritmasının $d_A$ yönü boyunca bütün aktif kovaryansların aynı hızla düştüğünü, dolayısıyla mutlak değerce eşit kaldığını gösterin.
2. Satır 4'ün adımını türetin: $C = \lambda$ ile, bir sonraki değişken $\gamma = \min^+ \{ (C - c_k)/(1 - a_k), (C + c_k)/(1 + a_k) \}$ adımında girer; minimum $k \notin A$ üzerindendir ve $\min^+$ en küçük pozitif değeri alır.
3. Satır 9 olmadan bir katsayının bir parça üzerinde işaret değiştirebileceğini ve sonucun o zaman @eq:rgl-kkt koşulunu bozduğunu gösterin. İki yolun, böyle bir ilk işaret değişimine kadar uyuştuğu sonucuna varın.
:::

## Konuşalım

- Şaraplarda lasso ve ridge regresyonu, 400 test şarabının gürültüsü içinde, en küçük karelerden daha iyi öngörmüyor. Altı ölçümlü daha basit bir model aynı derecede iyi öngörüyorsa bildirilmeye değer mi, neden?
- Lasso bir ayırmayla altı, başka bir ayırmayla on ölçüm seçti. Bu, seçilen ölçümleri kalitenin nedenleri olarak yorumlamak hakkında ne söyler?
- @sec:rgl-recovery kısmındaki teoremler gerçek bir seyrek $\beta^*$ varsayar. Bu, şarabın kimyası hakkında makul bir inanç mıdır?
