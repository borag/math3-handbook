---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/04-curvature/exercises.md
source_hash: "56aa4353"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rcur-sphere-line {level=1}
$S^2 \times \mathbb{R}$'de birim normal vektörü $\nu$ olan düzlemin kesit eğriliğini bulun. Hangi değerler ortaya çıkar?
:::

::: exercise exr:rcur-sphere-ricci {level=1}
$S^n(r)$'nin $\operatorname{Ric}$'ini ve $\operatorname{scal}$'ini hesaplayın. Hangi $r$ için $\operatorname{Ric} = g$'dir?
:::

::: exercise exr:rcur-r-fourth {level=1}
$r > 0$ için $dr^2 + r^4 d\theta^2$'nin $K$'sini hesaplayın. Bu metrik $r = 0$'a pürüzsüz olarak genişler mi?
:::

::: exercise exr:rcur-ball-scal {level=1}
@ex:rcur-balls içindeki $\frac{3}{2} r^{-3} (r - \sin r \cos r)$ hacim oranını $r^4$'e kadar açın ve $S^3$'ün skaler eğriliğini okuyun.
:::

::: exercise exr:rcur-pair-symmetry {level=2}
$4$-doğrusal bir $R$ formu, @prop:rcur-symmetries içindeki 1 ve 2 özelliklerini taşısın. Özellik 3'ü cebirle ispatlayın. (Özellik 2'yi $X, Y, Z, W$'nin dört devirli sırası için yazın ve toplayın.)
:::

::: exercise exr:rcur-einstein-three {level=2}
$3$ boyutta bir Einstein metriğinin eğriliğinin sabit olduğunu ispatlayın.
:::

::: exercise exr:rcur-product {level=2}
$M = M_1 \times M_2$, çarpım metriğiyle verilsin.

1. $M$'nin $R$'sini, $\operatorname{Ric}$'ini ve $\operatorname{scal}$'ini çarpanlarınkilerle ifade edin.
2. $M$ ne zaman Einstein'dır?
3. Pozitif boyutlu iki manifoldun bir çarpımı için $K > 0$ olabilir mi?
:::

::: exercise exr:rcur-torus-four {level=2}
$x(s, t) = (\cos s, \sin s, \cos t, \sin t)$ simidi $\mathbb{R}^4$'tedir. $\mathrm{II}$'yi ve $\vec{H}$'yi hesaplayın ve @eq:rcur-gauss-sectional ile $K$'yi bulun.
:::

::: exercise exr:rcur-so-three {level=2}
1. $SU(2)$ üzerindeki iki yanlı değişmez her metriğin eğriliğinin sabit olduğunu gösterin.
2. $SO(3)$ üzerindeki $\frac{1}{2} \operatorname{tr}(A^{\mathsf{T}} B)$ metriği için $K$'yi hesaplayın. Hacmi nedir?
:::

::: exercise exr:rcur-zero-weyl {level=3}
$n \ge 4$ olsun. $S^n$, $\mathbb{H}^n$ ve $S^1 \times S^{n-1}$ için ve ayrıca $S^2 \times \mathbb{H}^2$ için $W = 0$ olduğunu gösterin. $S^2 \times S^2$ için $W \ne 0$ olduğunu gösterin.
:::

::: exercise exr:rcur-motions {level=3}
$\mathbb{C}$'nin $w \mapsto e^{i\varphi} w + z$ hareketleri, koordinatları $(x + iy, \varphi) = (z, \varphi)$ olan bir grup oluşturur.

1. $E_1 = \cos\varphi \, \partial_x + \sin\varphi \, \partial_y$, $E_2 = -\sin\varphi \, \partial_x + \cos\varphi \, \partial_y$ ve $E_3 = \partial_\varphi$'nin sol değişmez olduğunu ve onların ortonormal olduğu metriğin düz olduğunu gösterin.
2. $c > 0$ için $E_1, \frac{1}{c} E_2, E_3$ ortonormal olsun. $\operatorname{Ric}$'i hesaplayın. Metrik hangi $c$ için düzdür?
:::

::: exercise exr:rcur-heisenberg {level=3}
$\mathbb{R}^3$ üzerinde $(x, y, z)(x', y', z') = (x + x', y + y', z + z' + \frac{1}{2}(xy' - yx'))$ çarpımını ve @ex:rcur-heisenberg-discs içindeki metriği alın.

1. Metriğin sol değişmez olduğunu gösterin ve $[E_1, E_2] = E_3$ olan, öbür bütün parantezleri $0$ olan ortonormal bir çatı bulun.
2. Bu çatının düzlemlerinin kesit eğriliklerini ve $\operatorname{Ric}$'i hesaplayın. Hangi işaretler ortaya çıkar?
3. $t \mapsto (at, bt, 0)$ doğrularının jeodezik olduğunu gösterin.
:::

::: exercise exr:rcur-flat-hypersurface {level=3}
$n \ge 2$ olsun. $n$ boyutlu hiçbir kompakt düz manifoldun, indüklenmiş metrikle $\mathbb{R}^{n+1}$'in bir altmanifoldu olmadığını ispatlayın. ($0$'a en uzak olan bir noktaya bakın.)
:::

::: exercise exr:rcur-warped-einstein {level=3}
$g = dr^2 + f(r)^2 g_N$'nin boyutu $n$ olsun ve bir $k$ sabiti için $f'' = -kf$ olsun.

1. $f'^2 + kf^2$'nin sabit olduğunu ve $\operatorname{Ric}_N = (n-2)(f'^2 + kf^2) \, g_N$ ise $g$'nin Einstein olduğunu gösterin.
2. $5$ boyutlu, $\operatorname{Ric} = 4g$ olan ve eğriliği sabit olmayan bir Einstein metriği bulun.
:::

::: exercise exr:rcur-milnor {level=4 source=milnor1976}
Milnor sol değişmez metriklerin eğriliğini inceledi [@milnor1976]. $e_1, e_2, e_3$, $3$ boyutlu bir grup üzerinde $[e_2, e_3] = \lambda_1 e_1$, $[e_3, e_1] = \lambda_2 e_2$, $[e_1, e_2] = \lambda_3 e_3$ olan sol değişmez bir ortonormal çatı olsun. $\mu_i = \frac{1}{2}(\lambda_1 + \lambda_2 + \lambda_3) - \lambda_i$ koyun.

1. $K(e_1, e_2) = \mu_3(\mu_1 + \mu_2) - \mu_1 \mu_2$ ve $\operatorname{Ric}(e_1, e_1) = 2 \mu_2 \mu_3$ olduğunu, devirli kopyaların geçerli olduğunu ve $i \ne j$ için $\operatorname{Ric}(e_i, e_j) = 0$ olduğunu gösterin.
2. Üç $\operatorname{Ric}(e_i, e_i)$ sayısının işaretlerinin, sıra farkıyla, $(+, +, +)$, $(+, -, -)$, $(+, 0, 0)$, $(-, 0, 0)$ ya da $(0, 0, 0)$ olduğunu gösterin.
3. Bunların hangileri $\lambda_1, \lambda_2, \lambda_3 > 0$ için, yani $SU(2)$ durumunda ortaya çıkar?
4. Kalan iki durum için $\lambda_i$ sayıları bulun.
:::

::: exercise exr:rcur-chern {level=4 source=chern1944}
Chern, Gauss-Bonnet teoremini, çift sayı olan bütün boyutlarda, birim teğet vektörlerin manifoldu üzerindeki bir formla ispatladı [@chern1944]. Bunu kompakt yönlendirilmiş bir $M$ yüzeyi için yapın. $\pi \colon UM \to M$ birim vektörlerin demeti olsun ve $Je$, $+90^\circ$ döndürülmüş $e$ olsun.

1. $UM$'deki bir $e(t)$ eğrisi için $\alpha(e') = \langle D_t e, Je \rangle$ olsun. Bunun $UM$ üzerinde $d\alpha = -\pi^*(K \, dA)$ olan pürüzsüz bir $1$-form olduğunu ve her lif üzerindeki integralinin $2\pi$ olduğunu gösterin.
2. $X$, $p_1, \dots, p_k$ noktaları çıkarılmış $M$ üzerinde pürüzsüz bir birim alan olsun. $X^* \alpha$'nın $p_j$ çevresindeki küçük çemberler üzerinde integralini alın ve yarıçapı $0$'a götürün.
3. Pürüzsüz alanlar için @eq:rcur-index-sum formülünü çıkarın.
:::

::: exercise exr:rcur-schwarzschild {level=2 compute=true}
$m > 0$ için $r > 2m$ üzerinde, $S^2$ üzerindeki $ds^2$ ile, $\frac{dr^2}{1 - 2m/r} + r^2 ds^2$ metriğini alın. Pakette bu metrik `Schwarzschild` adıyla vardır.

1. $m = 1$ için on noktada $\operatorname{Ric}$'i ve $\operatorname{scal}$'i hesaplayın ve formüller tahmin edin.
2. Bunları @prop:rcur-warped ile ispatlayın.
:::

::: exercise exr:rcur-lean {level=2 lean=true}
@exr:rcur-pair-symmetry alıştırmasını, dört vektörün bir fonksiyonu için, Lean'de ispatlayın.

```lean
example {V : Type*} (R : V → V → V → V → ℝ)
    (h₁ : ∀ x y z w, R x y z w = -R y x z w) (h₂ : ∀ x y z w, R x y z w = -R x y w z)
    (h₃ : ∀ x y z w, R x y z w + R y z x w + R z x y w = 0) (x y z w : V) :
    R x y z w = R z w x y := by
  sorry
```
:::
