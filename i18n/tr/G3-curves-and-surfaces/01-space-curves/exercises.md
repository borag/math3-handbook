---
title: Alıştırmalar
source: content/G3-curves-and-surfaces/01-space-curves/exercises.md
source_hash: "5677e135"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:scv-three-curves {level=1}
Her eğrinin eğriliğini ve burulmasını @thm:scv-any-parameter ile bulun.

1. $(3t - t^3, \, 3t^2, \, 3t + t^3)$.
2. $(e^t, \, e^{-t}, \, \sqrt{2}\,t)$.
3. $(\cosh t, \, \sinh t, \, t)$.

Bu üç eğriden hangileri genel helistir?
:::

::: exercise exr:scv-twisted-cubic-planes {level=1}
$(t, t^2, t^3)$ burulmuş kübiğinin $t = 1$ noktasındaki oskülatör düzleminin, normal düzleminin ve rektifiyan düzleminin denklemlerini bulun.
:::

::: exercise exr:scv-rigid-matrix {level=1}
1. Orijini $(1, 2, 3)$ noktasına, $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ standart tabanını da $\mathbf{T} = \mathbf{e}_2$, $\mathbf{N} = \mathbf{e}_3$, $\mathbf{B} = \mathbf{e}_1$ çatısına taşıyan yön koruyan rijit hareketi bulun.
2. $F_1$ ve $F_2$, $\mathbf{p}_1$ ve $\mathbf{p}_2$ noktalarındaki iki pozitif yönlü ortonormal çatının satırlarından oluşan matrisler olsun. Birinci nokta ve çatıyı ikinciye taşıyan tek rijit hareketin $M(\mathbf{x}) = F_2^{\mathsf T}F_1(\mathbf{x} - \mathbf{p}_1) + \mathbf{p}_2$ olduğunu ve bu hareketin yön koruyan bir hareket olduğunu gösterin.
:::

::: exercise exr:scv-evolute-parabola {level=1}
$y = x^2/2$ parabolünün evolütünün $(-t^3, \, 1 + 3t^2/2)$ olduğunu gösterin ve bunu $y = 1 + \tfrac{3}{2}\lvert x \rvert^{2/3}$ grafiği olarak yazın. Evolüt nerede regüler değildir?
:::

::: exercise exr:scv-planar-det {level=2}
1. $\boldsymbol{\gamma}$, bir aralıkta $C^3$ sınıfından bir eğri olsun ve her yerde $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \ne \mathbf{0}$ ve $\det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''') = 0$ olsun. $\boldsymbol{\gamma}$'nın bir düzlemde bulunduğunu gösterin.
2. $t > 0$ için $\boldsymbol{\gamma}(t) = (t, e^{-1/t^2}, 0)$, $t < 0$ için $\boldsymbol{\gamma}(t) = (t, 0, e^{-1/t^2})$ ve $\boldsymbol{\gamma}(0) = \mathbf{0}$ olsun. $\boldsymbol{\gamma}$'nın regüler ve $C^\infty$ sınıfından olduğunu, determinantın her yerde $0$ olduğunu ve $\boldsymbol{\gamma}$'nın bir düzlemde bulunmadığını gösterin.
:::

::: exercise exr:scv-cone-helix {level=2}
$x^2 + y^2 = z^2$ konisi üzerinde bulunan $(t\cos t, \, t\sin t, \, t)$ konik helisinin eğriliğini ve burulmasını bulun. Bu eğri bir genel helis midir?
:::

::: exercise exr:scv-log-spiral {level=2}
$s > 0$ için $\kappa(s) = 1/s$ olan, $\boldsymbol{\beta}(1) = \tfrac{1}{2}(1, -1)$ ve $\mathbf{T}(1) = (1, 0)$ koşullarını sağlayan düzlemsel birim hızlı eğriyi bulun. Bu eğrinin kutupsal koordinatlarda $r = a e^{\varphi}$ biçiminde bir logaritmik spiral olduğunu gösterin.
:::

::: exercise exr:scv-sphere-curvature {level=2}
$\boldsymbol{\beta}$, yarıçapı $r$ olan küre üzerinde $\kappa > 0$ olan birim hızlı bir eğri olsun. Her noktada $\kappa \ge 1/r$ olduğunu ve eşitliğin ancak ve ancak $\boldsymbol{\beta}$ bir büyük çember ise her noktada sağlandığını gösterin.
:::

::: exercise exr:scv-exp-skew {level=2}
$K$, $K^{\mathsf T} = -K$ koşulunu sağlayan gerçek bir $3 \times 3$ matris olsun. $\exp(K)$'nın determinantı $1$ olan ortogonal bir matris olduğunu gösterin. $F(s) = \exp((s - s_0)K)F_0$ ifadesinin $F(s_0) = F_0$ koşuluyla $F' = KF$ denklemini çözdüğünü gösterin ve bunu kullanarak @cor:scv-helix-unique sonucundaki helisin çatısını kapalı biçimde verin.
:::

::: exercise exr:scv-cylinder {level=3}
$\boldsymbol{\beta}$, $\mathbf{T} \cdot \mathbf{u} = \cos\theta$, $0 < \theta < \pi$ koşulunu sağlayan birim hızlı bir genel helis olsun. $\boldsymbol{\beta}_\perp = \boldsymbol{\beta} - (\boldsymbol{\beta} \cdot \mathbf{u})\mathbf{u}$, bu eğrinin $\mathbf{u}$'ya dik düzleme izdüşümü olsun. $\boldsymbol{\beta}_\perp$'nin hızının $\sin\theta$, eğriliğinin $\kappa/\sin^2\theta$ olduğunu gösterin. Bir genel helisin, bir düzlem eğrisi üzerindeki silindirde bulunduğunu ve $\kappa$ sabit olduğunda dairesel helis olduğu sonucunu çıkarın.
:::

::: exercise exr:scv-osculating-sphere {level=3}
$\boldsymbol{\beta}$, $\kappa > 0$ ve $\tau(s_0) \ne 0$ olan birim hızlı bir eğri ve $f(s) = \lVert \boldsymbol{\beta}(s) - \mathbf{c} \rVert^2$ olsun. Ancak ve ancak $s_0$ noktasında $\mathbf{c} = \boldsymbol{\beta}(s_0) + \rho\mathbf{N} + \rho'\sigma\mathbf{B}$ ise $f'(s_0) = f''(s_0) = f'''(s_0) = 0$ olduğunu gösterin. Bu küre, $s_0$ noktasındaki oskülatör küredir.
:::

::: exercise exr:scv-bertrand {level=3}
$\boldsymbol{\beta}$, $\kappa > 0$ ve $\tau \ne 0$ olan birim hızlı bir eğri olsun.

1. $\boldsymbol{\beta}$'nın, ancak ve ancak $a\kappa + b\tau = 1$ olacak şekilde $a \ne 0$ ve $b$ sabitleri varsa bir Bertrand eğrisi olduğunu gösterin. Eşinin $\boldsymbol{\beta} + a\mathbf{N}$ olduğunu ve karşılıklı noktalardaki teğetler arasındaki açının sabit olduğunu gösterin.
2. Bir dairesel helisin sonsuz sayıda Bertrand eşi olduğunu gösterin.
:::

::: exercise exr:scv-unique-direct {level=3}
@thm:scv-fundamental teoreminin 2. maddesini @thm:scv-linear-ode teoremini kullanmadan ispatlayın. İki eğrinin $\kappa$ ve $\tau$ fonksiyonları ve $s_0$ noktasındaki çatıları aynı olsun ve $f = \mathbf{T}_1 \cdot \mathbf{T}_2 + \mathbf{N}_1 \cdot \mathbf{N}_2 + \mathbf{B}_1 \cdot \mathbf{B}_2$ olsun. $f' = 0$ olduğunu gösterin ve çatıların çakıştığı sonucunu çıkarın.
:::

::: exercise exr:scv-rebuild-compute {level=2 compute=true}
$(\cosh t, \sinh t, t)$ eğrisinin $t = 0$ noktasından itibaren yay uzunluğu $s = \sqrt{2}\sinh t$'dir ve $\kappa(s) = \tau(s) = 1/(2 + s^2)$'dir. `examples/G3/frenet` içindeki `Rebuild` fonksiyonunu kullanarak bu eğriyi $[0, 5]$ aralığında, $t = 0$ noktasındaki noktasından ve çatısından, $n = 25$, $50$ ve $100$ adımla yeniden kurun. Son noktayı kesin noktayla karşılaştırın ve yöntemin mertebesini tahmin edin.
:::

::: exercise exr:scv-lean {level=2 lean=true}
Mathlib'de `u ⬝ᵥ v`, `Fin 3 → ℝ` vektörlerinin iç çarpımıdır ve `u ⨯₃ v` bunların vektörel çarpımıdır. Bir ortonormal çiftin $\mathbf{T} \times \mathbf{N}$ binormalinin, ikisine de dik bir birim vektör olduğunun ispatını tamamlayın.

```lean
open Matrix

example (T N : Fin 3 → ℝ) (hT : T ⬝ᵥ T = 1) (hN : N ⬝ᵥ N = 1) (hTN : T ⬝ᵥ N = 0) :
    (T ⨯₃ N) ⬝ᵥ T = 0 ∧ (T ⨯₃ N) ⬝ᵥ N = 0 ∧ (T ⨯₃ N) ⬝ᵥ (T ⨯₃ N) = 1 := by
  sorry
```

Üçüncü iddiayı A1'in hangi özdeşliği verir?
:::

::: lean exr:scv-lean
:::

::: exercise exr:scv-frenet-paper {level=4 source=frenet1852}
Frenet'nin 1852 tarihli makalesini okuyun [@frenet1852]. Frenet, teğetin, asal normalin ve oskülatör düzlemin ekseninin koordinat eksenleriyle yaptığı açıların kosinüslerini kullanır. Ayrıca bir yay elemanının temas açısı $\omega$'yı ve burulma açısı $u$'yu kullanır. Asal normalin kosinüslerinin diferansiyelleri için verdiği formülleri bulun ve bunları @eq:cur-frenet içindeki gösterimle yazın. Hangi bağıntıyı Lancret'ye atfeder ve bu bağıntı $\mathbf{N}'$ hakkında ne söyler?
:::

::: exercise exr:scv-serret-paper {level=4 source=serret1851}
Serret'nin 1851 tarihli makalesini okuyun [@serret1851]. $\alpha$, $\xi$ ve $\lambda$ teğetin, asal normalin ve oskülatör düzlemin ekseninin bir koordinat ekseniyle yaptığı açılar olmak üzere, $d\cos\alpha$, $d\cos\lambda$ ve $d\cos\xi$ için verdiği formülleri bulun. Bunları @eq:cur-frenet içindeki gösterimle yazın ve onun burulmaya verdiği işareti bizimkiyle karşılaştırın. Bu sonuçlardan bazılarını ilk olarak nereye göndermişti?
:::

::: exercise exr:scv-bertrand-paper {level=4 source=bertrand1850}
Bertrand'ın 1850 tarihli incelemesini okuyun [@bertrand1850]. Bertrand, regle yüzeyleri, asal normallerini içerdikleri eğrilerin sayısına göre dört sınıfa ayırır. Sonsuz sayıda eğri içeren sınıfı hangi yüzeyler oluşturur? İki eğrilik yarıçapı arasındaki doğrusal bağıntısını bulun ve bunu @exr:scv-bertrand alıştırmasındaki $a\kappa + b\tau = 1$ ile karşılaştırın. Sabiti $0$ olduğunda ne elde eder?
:::
