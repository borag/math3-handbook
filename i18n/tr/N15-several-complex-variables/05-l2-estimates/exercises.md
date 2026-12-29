---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/05-l2-estimates/exercises.md
source_hash: "b458c9e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dbar-gauss-adjoint {level=1}
$\mathbb{C}$ üzerinde $\varphi = \lvert z \rvert^2$ olsun.

1. $k, m \ge 0$ tam sayıları ile $\alpha = z^k \bar z^m$ için $- \delta \alpha$'yı hesaplayın.
2. @eq:dbar-parts-one eşitliğini $\alpha = \bar z$ ve $v = \bar z^2$ için kontrol edin.
:::

::: exercise exr:dbar-bar-form {level=1}
$\mathbb{C}$ üzerinde $f = \bar z \, d\bar z$ ve $t > 0$ ile $\varphi = t \lvert z \rvert^2$ olsun. Minimal çözümü ve @eq:dbar-one-bound eşitsizliğinin iki tarafını bulun. İki tarafın oranı neden $t$'ye bağlı değildir?
:::

::: exercise exr:dbar-monomials {level=1}
$\mathbb{C}$ üzerinde $\varphi = \lvert z \rvert^2$ ve $k \ge 0$ olsun.

1. $\bar\partial u = \bar z^k \, d\bar z$'nin minimal çözümünü ve normunu bulun. Normu sınırla karşılaştırın.
2. Aynısını $\bar\partial u = z^k \, d\bar z$ için yapın. @eq:dbar-one-bound içinde eşitlik olduğunu gösterin.
:::

::: exercise exr:dbar-log-levi {level=1}
$n = 1$ ve $\varphi = \log(1 + \lvert z \rvert^2)$ olsun. $\lvert f \rvert_\varphi^2$'yi bulun ve @thm:dbar-one-variable teoreminin $\mathbb{C}$ üzerinde ne söylediğini yazın. $f = (1 + \lvert z \rvert^2)^{-2}$ ve $u = \bar z / (1 + \lvert z \rvert^2)$ için iki tarafı hesaplayın.
:::

::: exercise exr:dbar-derivative-domains {level=2}
$H^1$, $c \in \mathbb{C}$, $h \in L^2(0, 1)$ ve $u' = h$ olmak üzere, $[0, 1]$ üzerindeki bütün $u(x) = c + \int_0^x h(t) \, dt$ fonksiyonlarının kümesi olsun. $H^1_0$, $u(0) = u(1) = 0$ olan bütün $u \in H^1$'lerin kümesi olsun. $L^2(0, 1)$'de $A u = u'$, $\operatorname{dom} A = H^1$ üzerinde tanımlı olsun; $A_0$ da $H^1_0$ üzerinde aynısı olsun. $A_0^*$'ın $H^1$ üzerinde $- \frac{d}{dx}$ ve $A^*$'ın $H^1_0$ üzerinde $- \frac{d}{dx}$ olduğunu gösterin. Bunu @ex:dbar-boundary-condition ile karşılaştırın.
:::

::: exercise exr:dbar-double-adjoint {level=2}
$T \colon H_1 \to H_2$ kapalı ve yoğun tanımlı olsun. $\operatorname{dom} T^*$'ın $H_2$'de yoğun olduğunu ve $T^{**} = T$ olduğunu gösterin.
:::

::: exercise exr:dbar-range-not-closed {level=2}
$T$, $\ell^2$ üzerinde $k \ge 1$ için $T e_k = \frac1k e_k$ olan sınırlı operatör olsun. Görüntüsünün yoğun olduğunu ve kapalı olmadığını gösterin. $g = \sum_k \frac1k e_k$ için $T u = g$'nin çözümü olmadığını iki yolla gösterin: koordinatlarla ve @eq:dbar-dual-bound ile.
:::

::: exercise exr:dbar-parts {level=2}
1. @eq:dbar-parts içindeki iki formülü de ispatlayın.
2. $\Omega = \mathbb{C}^n$ ve $\varphi = \lvert z \rvert^2$ olsun. Bunların, $z_j$'lerin ve $\bar z_j$'lerin bütün $v$ ve $w$ polinomları için geçerli olduğunu gösterin.
:::

::: exercise exr:dbar-zero-origin {level=2}
$f \in C^\infty(\mathbb{C})$ ve $I = \int_{\mathbb{C}} \lvert f \rvert^2 \lvert z \rvert^{-2} e^{-\lvert z \rvert^2} \, d\lambda < \infty$ olsun. @thm:dbar-singular teoremini değil, @thm:dbar-one-variable teoremini kullanarak $\bar\partial u = f$'nin $\mathbb{C}$ üzerinde $u(0) = 0$ ve $\int_{\mathbb{C}} \lvert u \rvert^2 \lvert z \rvert^{-2} e^{-\lvert z \rvert^2} \, d\lambda \le I$ olan pürüzsüz bir çözümünü bulun.
:::

::: exercise exr:dbar-poincare {level=2}
$\Omega \subseteq \mathbb{C}^n$, $R$ yarıçaplı bir yuvarın içinde bir açık küme olsun ve $\alpha \in C^2(\Omega)$ kompakt destekli olsun. Şunu gösterin:
$$ \int_\Omega \lvert \alpha \rvert^2 \, d\lambda \le \frac{e R^2}{n} \int_\Omega \lvert \bar\partial \alpha \rvert^2 \, d\lambda . $$
İpucu: Levi formu negatif olan $- t \lvert z - a \rvert^2$ ağırlığını kullanın.
:::

::: exercise exr:dbar-strip {level=2}
$D$, $\{ \lvert \operatorname{Im} z \rvert < 1 \}$ şeridinin açık bir alt kümesi ve $f \in L^2(D)$ olsun. $\bar\partial u = f$'nin $\int_D \lvert u \rvert^2 d\lambda \le 2 e \int_D \lvert f \rvert^2 d\lambda$ olan bir çözümü olduğunu gösterin. $\{ \lvert \operatorname{Re} z \rvert < L, \ \lvert \operatorname{Im} z \rvert < 1 \}$ dikdörtgeni için $t \lvert z \rvert^2$ ağırlıklarından hangi çarpanı elde ederiz?
:::

::: exercise exr:dbar-ball {level=2}
$B_n$ yuvarı üzerinde, 0 ağırlığıyla, $\bar\partial u = d\bar z_1$'in minimal çözümünü bulun ve normunu hesaplayın.
:::

::: exercise exr:dbar-compute {level=2 compute=true}
1. @eq:dbar-disc-bound sınırının en küçük değerini bulan bir program yazın.
2. $\Delta$ üzerinde $f = \sum_{j=0}^m a_j \lvert z \rvert^{2j}$ için, 0 ağırlığıyla, minimal çözümü bulun. $m = 0, 1, \ldots, 4$ için, bütün $a$'lar üzerinde en büyük $\int_\Delta \lvert u \rvert^2 / \int_\Delta \lvert f \rvert^2$ oranını hesaplayın. Bunu 1. madde ile karşılaştırın.
:::

::: exercise exr:dbar-bounded {level=2}
$\Omega \subset \mathbb{C}^n$, çapı $R$ olan sınırlı ve sözde dışbükey bir küme olsun ve $f \in L^2_{(0,q)}(\Omega, 0)$, $\bar\partial f = 0$'ı sağlasın. $\bar\partial u = f$'nin $\int_\Omega \lvert u \rvert^2 d\lambda \le \frac{e R^2}{q} \int_\Omega \lvert f \rvert^2 d\lambda$ olan bir çözümü olduğunu gösterin.
:::

::: exercise exr:dbar-exact-q {level=3}
$f$ ve $u$, @ex:dbar-sharp-q içindeki gibi olsun ve $T$, $\mathbb{C}^n$ üzerinde bütün ağırlıkları $\varphi = \lvert z \rvert^2$'ye eşit olan operatör olsun.

1. $T^*$ için olan formülün $T^* f = q u$ verdiğini gösterin.
2. $v \in L^2_{(0,q-1)}(\mathbb{C}^n, \varphi)$, $\bar\partial v = f$'nin bir çözümü olsun. Kesme fonksiyonlarıyla $(f, f)_\varphi = (q u, v)_\varphi$ olduğunu gösterin.
3. $\lVert v \rVert_\varphi^2 \ge \frac{\pi^n}{q}$ olduğu ve eşitliğin yalnızca $v = u$ için sağlandığı sonucuna varın.
:::

::: exercise exr:dbar-entire-value {level=3}
$\varphi \in \operatorname{PSH}(\mathbb{C}^n)$ olsun ve $e^{-\varphi}$, $a$'nın bir komşuluğunda integrallenebilir olsun. $F(a) = 1$ olan ve şunu sağlayan bir $F$ tam fonksiyonunun var olduğunu gösterin:
$$ \int_{\mathbb{C}^n} \lvert F \rvert^2 e^{-\varphi} \, (1 + \lvert z \rvert^2)^{-n-2} \, d\lambda < \infty . $$
:::

::: exercise exr:dbar-donnelly-fefferman {level=4}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey ve $\varphi \in C^\infty(\Omega)$ çoklu alt harmonik olsun. $\psi \in C^\infty(\Omega)$ gerçek, Levi formu pozitif tanımlı ve $\Omega$ üzerinde $\lvert \bar\partial \psi \rvert_\psi \le 1$ olsun. Donnelly ve Fefferman, bu durumda $e^{-\psi}$ çarpanının kestirimden atılabileceğini buldu [@donnellyfefferman1983]. Teoremlerinin şu biçimini ispatlayın: $\bar\partial f = 0$ ve $\int_\Omega \lvert f \rvert_\psi^2 e^{-\varphi} d\lambda < \infty$ ise $\bar\partial u = f$ olan ve şunu sağlayan bir $u$ vardır:
$$ \int_\Omega \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le 4 \int_\Omega \lvert f \rvert_\psi^2 \, e^{-\varphi} \, d\lambda . $$
Adımların fikri [@berndtssoncharpentier2000] kaynağındandır.

1. $\Delta$ üzerinde $\psi = - \log(1 - \lvert z \rvert^2)$'nin varsayımı sağladığını gösterin. Teorem $\varphi = 0$ için ne söyler?
2. $\psi$ sınırlı ve $0 < t < 2$ olsun. $u$, $\varphi + t\psi$ ağırlığı için minimal çözüm olsun. $v = u e^{t \psi}$'nin, $\varphi + 2t\psi$ ağırlığı için $\bar\partial v = e^{t\psi} (f + t u \, \bar\partial \psi)$'nin minimal çözümü olduğunu gösterin.
3. @thm:dbar-hormander teoremini $v$'ye uygulayın ve $t = \frac12$ seçin.
4. $\psi$'nin sınırlı olduğu varsayımını kaldırın.
:::

::: exercise exr:dbar-lean {level=2 lean=true}
@lem:dbar-functional lemmasını Lean'de sınırlı operatörler için ispatlayın. Mathlib'de `adjoint T`, $T^*$'dır ve `inner ℂ g f`, `f`'ye göre doğrusaldır. `Submodule.exists_add_mem_mem_orthogonal` ve `exists_extension_norm_eq` teoremleri iki adım için yardımcı olur.

```lean
import Mathlib.Analysis.InnerProductSpace.Adjoint
import Mathlib.Analysis.InnerProductSpace.Projection.Basic
import Mathlib.Analysis.Normed.Module.HahnBanach

open ContinuousLinearMap InnerProductSpace

variable {H₁ H₂ H₃ : Type*}
  [NormedAddCommGroup H₁] [InnerProductSpace ℂ H₁] [CompleteSpace H₁]
  [NormedAddCommGroup H₂] [InnerProductSpace ℂ H₂] [CompleteSpace H₂]
  [NormedAddCommGroup H₃] [InnerProductSpace ℂ H₃]

theorem exists_solution (T : H₁ →L[ℂ] H₂) (S : H₂ →L[ℂ] H₃) (hST : ∀ u, S (T u) = 0)
    {g : H₂} (hg : S g = 0) {C : ℝ} (hC : 0 ≤ C)
    (h : ∀ f, S f = 0 → ‖inner ℂ g f‖ ≤ C * ‖adjoint T f‖) :
    ∃ u, T u = g ∧ ‖u‖ ≤ C := by
  sorry
```
:::

## Konuşalım

- Hörmander teoreminin ispatı bir çözüm verir, ama onun için bir formül vermez. Bunu Cauchy dönüşümüyle karşılaştırırsak ne kazanır, ne kaybederiz?
- Bir arkadaşınız şöyle diyor: “Daha büyük bir $\varphi$ ağırlık fonksiyonu kestirimin sol tarafını küçültür, dolayısıyla onu büyük seçebiliriz.” Sağ tarafa ne olur ve Levi formu ne yapar?
- İspatta ağırlıklar sınırın yakınında hızlı büyür. Bu büyümeyi hangi adım yeniden ortadan kaldırır ve sözde dışbükeylik nerede devreye girer?
