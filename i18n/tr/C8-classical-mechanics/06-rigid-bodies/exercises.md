---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/06-rigid-bodies/exercises.md
source_hash: "f95b33c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rigb-rod {level=1}
Kütlesi $m$, uzunluğu $l$ olan ince bir çubuk $\mathbf{e}_3$ boyunca uzanıyor ve yoğunluğu sabit. Bir ucu etrafındaki asal momentlerini bir integralle hesaplayın. Bunları merkez etrafındakilerle ve @prop:rigb-parallel-axis ile karşılaştırın.
:::

::: exercise exr:rigb-cube {level=1}
Kenarı $a$, kütlesi $m$ olan bir küpün, eksenler ayrıtlar boyunca olmak üzere, bir köşesi etrafındaki eylemsizlik tensörünü hesaplayın. Küpün köşegeninin bir asal eksen olduğunu gösterin ve üç asal momenti bulun.
:::

::: exercise exr:rigb-disk {level=1}
Kütlesi $m$, yarıçapı $r$ olan ince bir disk $b_3 = 0$ düzlemindedir. Merkez etrafındaki asal momentlerini bulun. Sonra kenarın bir noktası etrafındaki momentleri, diske dik eksen için, teğet için ve noktadan geçen çap için bulun.
:::

::: exercise exr:rigb-wobble {level=1}
Düz bir diski, küçük bir hatayla, kendi ekseni etrafında $\Omega_3$ hızıyla dönecek biçimde atıyorsunuz. O zaman ekseni $\mathbf{M}_s$ etrafında yalpalar. @prop:rigb-triangle ve @ex:rigb-symmetric ile yalpalamanın hızını $\Omega_3$ ile karşılaştırın.
:::

::: exercise exr:rigb-konig {level=2}
Sabit noktası olmayan bir cismin konumları $\mathbf{x}_i = \mathbf{y} + R\mathbf{b}_i$'dir; burada $\mathbf{y}$ kütle merkezidir ve $\sum_i m_i\mathbf{b}_i = \mathbf{0}$'dır. $-g\,\mathbf{e}_3$ yer çekiminde şunu gösterin:
$$ L = \tfrac12m\lvert\mathbf{y}'\rvert^2 - mg\,y_3 + \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} . $$
Atılan kitap neden yer çekimi yokmuş gibi döner?
:::

::: exercise exr:rigb-angular-velocity {level=2}
@prop:rigb-angular-velocity önermesini ispatlayın. Ayrıca, sürekli bir $\boldsymbol{\Omega}(t)$ ve $R(0) \in SO(3)$ ile $R' = R\hat{\boldsymbol{\Omega}}(t)$'nin bir çözümünün $SO(3)$'te kaldığını ispatlayın.
:::

::: exercise exr:rigb-triangle {level=2}
@prop:rigb-triangle önermesini ispatlayın. Sonra, üç eşitsizliği sağlayan her pozitif sayı üçlüsünün bir katı cismin asal momentlerinin üçlüsü olduğunu gösterin.
:::

::: exercise exr:rigb-integrals {level=2}
@prop:rigb-integrals önermesini ispatlayın.
:::

::: exercise exr:rigb-stationary {level=2}
@prop:rigb-stationary önermesini, herhangi $I_1, I_2, I_3 > 0$ asal momentleri için ispatlayın.
:::

::: exercise exr:rigb-precession {level=2}
$I_1 = I_2$, $\mathbf{M}_s \ne \mathbf{0}$, $\mathbf{m} = \mathbf{M}_s/\lvert\mathbf{M}_s\rvert$ ve $\kappa = \frac{I_3 - I_1}{I_1}\Omega_3$ olsun. Serbest cismin şöyle hareket ettiğini gösterin:
$$ R(t) = R\Bigl(\mathbf{m}, \frac{\lvert\mathbf{M}\rvert}{I_1}t\Bigr)\,R(0)\,R(\mathbf{e}_3, -\kappa t) . $$
$R(t)\mathbf{e}_3$ ekseninin konisinin açısını bulun. Eksen ne zaman hareketsiz durur?
:::

::: exercise exr:rigb-flip-time {level=2 compute=true}
@alg:rigb-euler için $I = (1, 2, 3)$ ile bir program yazın ve $\boldsymbol{\Omega}(0) = (10^{-3}, 1, 0)$'dan başlayın. $\Omega_2$'nin geri döndüğü ilk üç $t > 0$ anını bulun ve bunları @eq:rigb-flip-time ile karşılaştırın. Sonra $\boldsymbol{\Omega}(0)$'ı iki katına çıkarın. Bu anlara ne olur ve neden?
:::

::: exercise exr:rigb-lean {level=2 lean=true}
Mathlib'de bir dönme, `Matrix.specialOrthogonalGroup` içindeki bir matristir. Aşağıdaki üç olguyu ispatlayın. Sonuncusu, @prop:rigb-angular-velocity önermesinin ispatındaki, $A$'nın $R'$ yerine geçtiği adımdır. `Matrix.mem_orthogonalGroup_iff'` ve `Matrix.mem_specialOrthogonalGroup_iff` işe yarar olgulardır.

```lean
example (R : Matrix (Fin 3) (Fin 3) ℝ) (h : R ∈ Matrix.orthogonalGroup (Fin 3) ℝ) :
    R.transpose * R = 1 := by
  sorry

example (R : Matrix (Fin 3) (Fin 3) ℝ)
    (h : R ∈ Matrix.specialOrthogonalGroup (Fin 3) ℝ) : R.det = 1 := by
  sorry

example (R A : Matrix (Fin 3) (Fin 3) ℝ)
    (h : A.transpose * R + R.transpose * A = 0) :
    (R.transpose * A).transpose = -(R.transpose * A) := by
  sorry
```
:::

::: lean exr:rigb-lean
:::

::: exercise exr:rigb-torque {level=3}
Sabit noktası ve ideal kısıtları olan bir katı cisme $\mathbf{F}_i$ kuvvetleri etki etsin. @thm:lagm-dalembert teoreminden @eq:rigb-torque formüllerini ispatlayın. Sonuçtan, serbest cismin Euler denklemlerini yeniden türetin.
:::

::: exercise exr:rigb-lagrange-so3 {level=3}
Euler denklemlerini $SO(3)$ üzerindeki Lagrange denklemlerinden, Noether teoremi olmadan türetin.

1. $q(s, t)$, bir haritada pürüzsüz bir eğri ailesi ve $s = 0$'da $V = \partial q/\partial s$ olsun. $q(0, t)$'nin, ancak ve ancak bu eğriyi içeren bütün aileler için $s = 0$'da $\frac{d}{dt}\bigl(\frac{\partial L}{\partial v}V\bigr) = \frac{\partial L}{\partial s}$ ise Lagrange denklemlerini çözdüğünü gösterin.
2. Bir $R(s, t)$ ailesi için $\hat{\boldsymbol{\Omega}} = R^{\mathsf T}\partial_tR$ ve $\hat{\boldsymbol{\eta}} = R^{\mathsf T}\partial_sR$ olsun. $\partial_s\boldsymbol{\Omega} = \partial_t\boldsymbol{\eta} + \boldsymbol{\Omega} \times \boldsymbol{\eta}$ olduğunu gösterin.
3. $L = \frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$ için sonucu çıkarın.
:::

::: exercise exr:rigb-stability {level=3}
Üçüncü eksen hakkında @thm:rigb-stability teoreminin söylediğinden fazlasını ispatlayın.

1. $I_1 \le I_2 < I_3$ olsun. Yalnızca momentlere bağlı bir $C$ sabitiyle, her $t$ için $\Omega_1^2 + \Omega_2^2 \le C(\Omega_1(0)^2 + \Omega_2(0)^2)$ olduğunu gösterin. Üçüncü eksen kararlı mıdır?
2. $R(t)\mathbf{e}_3$ ile $\mathbf{M}_s$ arasındaki açının, $t = 0$'da küçükse, küçük kaldığını gösterin.
3. $I_1 < I_2 = I_3$ ise hangi durağan dönmeler kararlıdır?
:::

::: exercise exr:rigb-sleeping-top {level=3}
@prop:rigb-sleeping-top önermesindeki kararsızlığı ispatlayın. $p = I_3\Omega_3$ ile $p^2 < 4I_1mgl$ olsun. Küçük bir $\theta(0) > 0$'da, $\theta$ durgun olmak üzere, $M_3 = M_z = p$ ile başlayın ve $\theta$'nın, $\theta(0)$'a bağlı olmayan bir büyüklüğe kadar büyüdüğünü gösterin.
:::

::: exercise exr:rigb-poinsot-cones {level=4 source=poinsot1834}
Serbest hareketi Poinsot'nun resminden geliştirin. $\delta$, $\Pi$'nin $\mathbf{0}$'dan uzaklığı olsun.

1. $\mathcal{E}$'nin $\mathbf{w}$'deki teğet düzleminin $\mathbf{0}$'dan uzaklığının $1/\lvert\mathbb{I}\mathbf{w}\rvert$ olduğunu gösterin. Polhodun $\sum_i I_i(1 - \delta^2I_i)w_i^2 = 0$ konisi üzerinde bulunduğunu gösterin.
2. Bu koninin, uzayda sabit olan ikinci bir koni üzerinde kaymadan yuvarlandığını gösterin.
3. $I = (1, 2, 3)$ ve $\boldsymbol{\Omega}(0) = (1, 1, 1)$ başlangıcı için, $\Pi$'de herpolhodu içeren halkayı bulun.
:::

::: exercise exr:rigb-kovalevskaya {level=4 source=kowalevski1889}
Kovalevskaya topacında sabit nokta etrafında $I_1 = I_2 = 2I_3$'tür ve kütle merkezi eşit momentlerin düzlemindedir: $\mathbf{c} = l\mathbf{e}_1$. $\mu = mgl/I_3$ olsun.

1. @eq:rigb-heavy denklemlerini $z = \Omega_1 + i\Omega_2$, $\zeta = \gamma_1 + i\gamma_2$, $\Omega_3$ ve $\gamma_3$ için yazın.
2. $\lvert z^2 - \mu\zeta\rvert^2 = (\Omega_1^2 - \Omega_2^2 - \mu\gamma_1)^2 + (2\Omega_1\Omega_2 - \mu\gamma_2)^2$'nin sabit olduğunu gösterin.
3. Bunu bir hesapla, önce $I = (2, 2, 1)$ ve $\mu = 1$ için, sonra aynı $mgl = 1$ ve aynı fonksiyonla $I = (2, 2, 1.1)$ için test edin.
:::
