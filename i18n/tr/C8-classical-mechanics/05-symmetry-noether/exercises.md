---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/05-symmetry-noether/exercises.md
source_hash: "5e84fd3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:symn-charge {level=1}
@pit:symn-momentum uyarısındaki yük için, $z = 0$ ile, $p_y$'yi kullanarak, $\nu = eB/m$ ve sabit bir $x_0$ ile $x'' = -\nu^2(x - x_0)$ olduğunu gösterin.
:::

::: exercise exr:symn-lifts {level=1}
Hangi dönüşümler $L = \frac12(x'^2 + y'^2) - x^2y^2$'nin simetrileridir: $(x, y) \mapsto (y, x)$ dönüşümü mü, $(-x, y)$ dönüşümü mü, $90$ derecelik dönme mi, $(2x, \frac12y)$ dönüşümü mü? Noether teoremi bir integral verir mi?
:::

::: exercise exr:symn-screw-chart {level=1}
@ex:symn-screw örneğindeki $L$'yi, $U = f(r, \theta - z/\beta)$ ile $(r, \theta, z)$ silindirik koordinatlarında yazın. İntegrali bu koordinatlarda bulun. $\theta$'nın yerine $w = \theta - z/\beta$ koyun. $z$, $(r, w, z)$ haritasında döngüsel midir?
:::

::: exercise exr:symn-polar {level=1}
$L = \frac12m(r'^2 + r^2\theta'^2) - U(r, \theta)$ için $\theta$ ne zaman döngüseldir? $U = mgr\sin\theta$ ağırlığı için $dp_\theta/dt$'yi bulun ve onu bir tork olarak okuyun.
:::

::: exercise exr:symn-cyclic {level=2}
@prop:symn-cyclic önermesinin birinci kısmını @thm:symn-noether teoreminden türetin.
:::

::: exercise exr:symn-clairaut {level=2}
Bir nokta bir dönel yüzey üzerinde serbestçe hareket ediyor. $r$ onun eksene uzaklığı, $\alpha$ hız vektörü ile paralel çember arasındaki açı olsun. $r\cos\alpha$'nın sabit olduğunu gösterin. Yarıçapı $r_0$ olan bir paralel boyunca başlayan bir noktanın eksene hiçbir zaman $r_0$'dan daha yakın gelmediğini gösterin.
:::

::: exercise exr:symn-so2 {level=2}
Düzlem üzerinde $L = \frac12m\lvert\mathbf{v}\rvert^2 + \frac12eB(x_1v_2 - x_2v_1)$ olsun. $SO(2)$'nin $L$'yi koruduğunu gösterin ve momentum dönüşümünü bulun. Açısal momentum sabit midir?
:::

::: exercise exr:symn-oscillator {level=2}
$x'' = -x^{2n-1}$, $n \ge 1$'in periyodunun genliğe nasıl bağlı olduğunu bulmak için @prop:symn-similarity önermesini kullanın. Hangi $n$ için ona bağlı değildir?
:::

::: exercise exr:symn-virial {level=2}
@prop:symn-virial önermesini ispatlayın.
:::

::: exercise exr:symn-spherical {level=2}
@eq:symn-spherical-r formülünü türetin. $c \ne 0$ için $U_{\mathrm{eff}}$'in en küçük olduğu $\theta_0$ açısını bulun ve $\theta$'nın onun çevresindeki küçük salınımlarının $\nu$ açısal frekansı için $\nu^2 = \frac g\ell(1 + 3\cos^2\theta_0)/\cos\theta_0$ olduğunu gösterin.
:::

::: exercise exr:symn-lean {level=2 lean=true}
Vektörel çarpımın Jacobi özdeşliğini ve @prop:symn-so3 önermesinin arkasındaki parantez formülünü Lean'de ispatlayın. Mathlib'de `jacobi_cross`, `lie_lie` ve `Cross.lieRing` örneği vardır.

```lean
example (a b c : Fin 3 → ℝ) :
    crossProduct a (crossProduct b c) + crossProduct b (crossProduct c a)
      + crossProduct c (crossProduct a b) = 0 := by
  sorry

attribute [local instance] Cross.lieRing

example (a b c : Fin 3 → ℝ) :
    ⁅⁅a, b⁆, c⁆ = crossProduct a (crossProduct b c) - crossProduct b (crossProduct a c) := by
  sorry
```
:::

::: lean exr:symn-lean
:::

::: exercise exr:symn-three-bodies {level=2 compute=true}
@ex:symn-three-bodies örneğindeki hareketi $0 \le t \le 5$ için Runge-Kutta yöntemiyle ve $h = 0.02$, $0.01$, $0.005$ adımlarıyla hesaplayın. $\mathbf{P}$, $\mathbf{K}$, $\mathbf{M}$ ve $E$'nin en büyük hatalarını kaydedin. Hangileri $h^4$ gibi düşer?
:::

::: exercise exr:symn-noether {level=3}
@prop:symn-up-to-derivative önermesini ispatlayın. $X$, $L$'yi koruyorsa $I_X$'in hareketler boyunca sabit olduğu sonucunu çıkarın. Sonra $L = \frac12m\lvert\mathbf{v}\rvert^2 - mgz$ ve $X = \mathbf{e}_3$ alın ve $f$'yi ve integrali bulun.
:::

::: exercise exr:symn-equivariance {level=3}
$\Phi_g(p) = g \cdot p$ yazın. $\xi_Q(g \cdot p) = d(\Phi_g)_p\bigl( (\mathrm{Ad}_{g^{-1}}\xi)_Q(p) \bigr)$ olduğunu gösterin. Sonra @prop:symn-equivariance önermesini ispatlayın.
:::

::: exercise exr:symn-ten-integrals {level=3}
@prop:symn-ten-integrals önermesini ispatlayın. 1. madde için önce $U(R\mathbf{x} + \mathbf{b}) - U(\mathbf{x})$'in $\mathbf{x}$'e bağlı olmadığını gösterin.
:::

::: exercise exr:symn-boost {level=3}
@prop:symn-boost önermesini ispatlayın.
:::

::: exercise exr:symn-noether1918 {level=4 source=noether1918}
Noether, bir dönüşüm grubunun koruduğu integralleri inceledi. Birinci teoremi $\rho$ parametreli bir grup hakkında, ikincisi $\rho$ keyfî fonksiyona bağlı bir grup hakkındadır. Bir eğri boyunca $\mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i}$ yazın.

1. $X_1, \dots, X_\rho$ alanları $L$'yi korusun. Hareket olsun olmasın, her pürüzsüz eğri boyunca, her $a$ için, $\sum_i \mathcal{E}_iX_a^i$'nin durumun bir fonksiyonunun türevi olduğunu gösterin.
2. @eq:symn-extended içindeki $\hat{L}$ için, $\kappa > 0$ iken $\hat{L}(q, t, \kappa w, \kappa u) = \kappa\hat{L}(q, t, w, u)$ olduğunu gösterin. $\int\hat{L}\,d\tau$'nun, parametrenin türevi pozitif olan hiçbir değişimi altında değişmediği sonucunu çıkarın.
3. $\hat{\mathcal{E}}_i$, $\hat{\mathcal{E}}_t$, $\hat{L}$'ye ait olsun. Her eğri boyunca $\sum_i \hat{\mathcal{E}}_iw^i + \hat{\mathcal{E}}_tu = 0$ olduğunu gösterin.
4. $\hat{L}$'nin $(w, u)$'ya göre ikinci türevlerinin matrisinin hiçbir zaman tersinir olmadığını gösterin.
:::

::: exercise exr:symn-jacobi {level=4 source=jacobi1836}
Kütleleri $1 - \mu$ ve $\mu$, $0 < \mu < 1$, olan iki cisim, $G = 1$ ile, birbirinden $1$ uzaklıkta ve $1$ açısal hızıyla, kütle merkezlerinin çevresinde çemberler üzerinde hareket ediyor. Onlara etki edemeyecek kadar hafif olan üçüncü bir cisim onların düzleminde hareket ediyor. Onlarla birlikte dönen çerçevede bunlar $(-\mu, 0)$ ve $(1 - \mu, 0)$'da kalır. $r_1$ ve $r_2$, $\mathbf{y} = (y_1, y_2)$'nin onlara uzaklıkları olsun ve
$$ V(\mathbf{y}) = -\frac{1 - \mu}{r_1} - \frac{\mu}{r_2} - \tfrac12\lvert\mathbf{y}\rvert^2 . $$

1. $\frac12\lvert\mathbf{y}'\rvert^2 + V(\mathbf{y})$'nin sabit olduğunu gösterin. (Birçok kitap bu sayının $-2$ katını kullanır.)
2. Denge noktalarından tam olarak ikisi için $y_2 \ne 0$ olduğunu ve bunlar için $r_1 = r_2 = 1$ olduğunu gösterin.
3. Tam olarak üçü için $y_2 = 0$ olduğunu, iki cismin doğru üzerinde bıraktığı aralıkların her birinde bir tane bulunduğunu gösterin.
4. $\mu = 0.01$ için beşinin hepsini ve $V$'nin değerlerini hesaplayın.
:::
