---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/07-qr-algorithm/exercises.md
source_hash: "ba3a891b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:qra-unshifted-2x2 {level=1}
$A$ matrisinin satırları $(2, 1)$ ve $(1, 2)$ olsun. Kaydırmasız bir QR adımını elle yapın. $(2, 1)$ elemanı hangi çarpanla küçüldü ve bu çarpan $\lambda_2 / \lambda_1$ ile nasıl karşılaştırılır?
:::

::: exercise exr:qra-hessenberg-cost {level=1}
@alg:qra-hessenberg algoritmasının flop sayısını $n = 4$ için terim terim sayın ve $10 n^{3} / 3$ ile karşılaştırın.
:::

::: exercise exr:qra-block-complex {level=1}
$b c < 0$ iken satırları $(a, b)$ ve $(c, a)$ olan bloğun özdeğerlerini bulun. Bu, LAPACK'te $2 \times 2$ bloğun standart biçimidir.
:::

::: exercise exr:qra-tridiagonal-kept {level=2}
Herhangi bir gerçek kaydırmayla yapılan bir QR adımının, simetrik üç köşegenli bir matrisi simetrik üç köşegenli bıraktığını gösterin.
:::

::: exercise exr:qra-rayleigh-fails {level=2}
@prop:qra-rayleigh-fails önermesini ispatlayın. Sonra köşegeni sıfır olan her simetrik $2 \times 2$ matrisin, Rayleigh kaydırmasıyla yapılan adımın sabit noktası olduğunu gösterin.
:::

::: exercise exr:qra-first-column {level=2}
Üst Hessenberg bir $H$ için $(H - \sigma_1 I)(H - \sigma_2 I)$ matrisinin ilk sütununda en çok üç sıfırdan farklı eleman bulunduğunu ve $H$ gerçek, $\sigma_2 = \bar\sigma_1$ iken bu sütunun gerçek olduğunu gösterin.
:::

::: exercise exr:qra-interlace {level=2}
$d_1 < d_2$, $z_1 z_2 \ne 0$ ve $\rho > 0$ olsun. $\operatorname{diag}(d_1, d_2) + \rho z z^{\mathsf T}$ matrisinin özdeğerlerinin $d_1 < \lambda_1 < d_2 < \lambda_2$ eşitsizliğini sağladığını doğrudan gösterin. $\rho < 0$ olursa ne olur?
:::

::: exercise exr:qra-cuppen-cost {level=2}
@eq:qra-cuppen-cost eşitliğini türetin. Her birleştirme $r^{3}$ yerine $r^{2}$ maliyetinde olursa sayım nasıl değişir?
:::

::: exercise exr:qra-exact-shift {level=2}
$H$ indirgenmemiş ve $\lambda$ bir özdeğer olsun. $\lambda$ kaydırmasıyla yapılan bir QR adımının $h'_{n, n - 1} = 0$ ve $h'_{nn} = \lambda$ verdiğini gösterin.
:::

::: exercise exr:qra-cyclic {level=2}
$H$, mertebesi $n \ge 3$ olan devirli öteleme matrisi olsun: alt köşegeninde ve $(1, n)$ konumunda birler vardır. @eq:qra-double-shift kaydırmalarıyla yapılan Francis adımının $H$'yi işaretler farkıyla aynen verdiğini gösterin.
:::

::: exercise exr:qra-implicit-q-proof {level=3}
@thm:qra-implicit-q teoremini ispatlayın. Sonra $\operatorname{diag}(1, 1, 2)$ matrisinin Hessenberg biçimine ilk sütunları aynı ama sonuçları farklı iki ortogonal benzerlik dönüşümünü bulun.
:::

::: exercise exr:qra-rayleigh-quadratic-proof {level=3}
@thm:qra-rayleigh-quadratic teoremini ispatlayın. Sonra Wilkinson kaydırmasının da $\lvert h'_{n, n - 1} \rvert = O(\varepsilon^{2})$ verdiğini gösterin.
:::

::: exercise exr:qra-real-schur-proof {level=3}
@thm:qra-real-schur teoremini ispatlayın ve $2 \times 2$ blokların, karmaşık çiftler verilen herhangi bir sırada görünecek biçimde seçilebileceğini gösterin.
:::

::: exercise exr:qra-secular-proof {level=3}
@thm:qra-secular teoremini ispatlayın ve $D + \rho z z^{\mathsf T} - \lambda I$ matrisinin determinantından @eq:qra-gu-eisenstat eşitliğini türetin.
:::

::: exercise exr:qra-francis-kublanovskaya {level=4 source=francis1961}
Francis [@francis1961; @francis1962] ve Kublanovskaya [@kublanovskaya1962] tarafından yazılan makaleleri okuyun. Her biri QR algoritmasına nasıl ulaştı, Francis algoritmayı pratik kılmak için neyi ekledi ve Kublanovskaya yakınsama hakkında neyi ispatladı?
:::

::: exercise exr:qra-wilkinson-global {level=4 source=wilkinson1968}
Wilkinson'ın @thm:qra-wilkinson-global teoreminin ispatını ve Parlett'in anlatımını [@parlett1998, Bölüm 8] okuyun. Her adımda hangi nicelik azalır ve bu argüman Rayleigh kaydırması için neden başarısız olur?
:::

::: exercise exr:qra-laplacian {level=2 compute=true}
`examples/C3/hqr/` içindeki `Francis`, `SymmetricQR` ve `DivideConquer` programlarını 100 mertebeli ayrık Laplasyen üzerinde kullanın. Özdeğerleri $2 - 2 \cos(k \pi / 101)$ ile karşılaştırın ve iki QR yönteminin adımlarını sayın.
:::

::: exercise exr:qra-lean-trace {level=2 lean=true}
`Matrix.orthogonalGroup` içindeki $Q$ için $\operatorname{tr}(Q^{\mathsf T} A Q) = \operatorname{tr} A$ eşitliğini, `Matrix.trace_mul_comm` ve `Matrix.mem_orthogonalGroup_iff'` kullanarak Lean'de ispatlayın. Demek ki QR algoritması izi korur.

```lean
import Mathlib

open Matrix

theorem qra_trace {n : Type*} [Fintype n] [DecidableEq n]
    (A : Matrix n n ℝ) (Q : Matrix.orthogonalGroup n ℝ) :
    ((Q : Matrix n n ℝ)ᵀ * A * Q).trace = A.trace := by
  sorry
```
:::

::: lean exr:qra-lean-trace
:::

## Konuşalım

- Simetrik olmayan matrisler için QR algoritmasının global yakınsamasının bir ispatı yoktur, yine de her kütüphane ona dayanır. Hangi kanıt bunu makul kılar?
- Polinom köklerini neden $p$ üzerinde Newton yöntemiyle değil de $O(n^{3})$ maliyetli bir özdeğer yöntemiyle hesaplarsınız?
- Simetrik üç köşegenli bir matris için ne zaman ikiye bölme, simetrik QR ya da böl ve fethet yöntemini seçersiniz?
