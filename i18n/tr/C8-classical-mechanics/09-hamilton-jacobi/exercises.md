---
title: "Alıştırmalar"
source: content/C8-classical-mechanics/09-hamilton-jacobi/exercises.md
source_hash: "0ddd987a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hjac-identity {level=1}
$S = \sum_i q^iP_i$'nin birim dönüşümü ürettiğini gösterin. Bir $a$ sabiti için $S = \sum_i (q^i + a^i)P_i$ hangi dönüşümü üretir?
:::

::: exercise exr:hjac-swap {level=1}
$n = 1$ için $S_1(q, Q) = qQ$'nun $(q, p) \mapsto (p, -q)$'yu ürettiğini gösterin. Bu dönüşümün dört tipten hangileri vardır?
:::

::: exercise exr:hjac-free {level=1}
$\mathbb{R}^n$'de, kütlesi $m$ olan serbest bir parçacık için @eq:hjac-time denklemini yazın. $S = m\lvert q - P \rvert^2/(2t)$'nin $t > 0$ için bir tam integral olduğunu gösterin. Burada $P$ ve $Q$'nun anlamı nedir?
:::

::: exercise exr:hjac-generating {level=2}
@prop:hjac-generating önermesini ispatlayın. Dönüşümü, $\alpha(q, P) = (q, \partial S/\partial q)$ ve $\beta(q, P) = (\partial S/\partial P, P)$ ile $\beta \circ \alpha^{-1}$ olarak yazın.
:::

::: exercise exr:hjac-oscillator {level=2}
@ex:hjac-oscillator örneğinde $E$ yerine $I = E/\nu$ parametresini alın. $S(q, I)$'yı, yeni konumu ve $K(I)$'yı bulun. $\nu = 1$ için @ex:cano-polar ile karşılaştırın.
:::

::: exercise exr:hjac-falling {level=2}
Bir birim kütle düzlemde $U = by$, $b > 0$ ile hareket ediyor. $P_1 = p_x$ ve $E$ parametreleriyle bir tam integral bulun. $P_1 \ne 0$ ise yörüngenin bir parabol olduğunu Jacobi teoremiyle gösterin.
:::

::: exercise exr:hjac-central {level=2}
1. @eq:hjac-central-motion içindeki ikinci denklemi $r' = w_r/m$ ve $\theta' = M/(mr^2)$'den türetin.
2. @eq:hjac-kepler-s içinde $\psi \in (-\frac\pi2, \frac\pi2)$ düğümden ölçülen açı olsun; o zaman $\cos\vartheta = \sin\iota\sin\psi$'dir. $\vartheta$ üzerinden integralin türevlerinin $M$'ye göre $\psi$, $M_3$'e göre $-(\varphi - h)$ olduğunu gösterin.
:::

::: exercise exr:hjac-running {level=2}
$m = k = 1$, $\mathbf{x} = (1, 0, 0)$ ve $\mathbf{p} = (0, 1.2, 0)$ için $E$, $a$, $\Lambda$ ve $\ell'$'yü hesaplayın. İlk kez hangi anda $\ell = \pi/2$ olur? O zaman cisim merkezin etrafındaki turun dörtte birinde midir?
:::

::: exercise exr:hjac-compute {level=2 compute=true}
@alg:hjac-quadrature algoritmasını örnek yörünge için $s_1 = \pi$ ve $N = 1, 2, 4, 8$ ile çalıştırın. $2t$'yi periyotla, $2\theta$'yı $2\pi$ ile karşılaştırın. $t$ neden daha $N = 1$ için kesindir?
:::

::: exercise exr:hjac-lean {level=2 lean=true}
$f$ sürekliyse $S(x) = \int_0^xf(s)\,ds$'nin türevinin $f(x)$ olduğunu Lean'de ispatlayın.

```lean
example (f : ℝ → ℝ) (hf : Continuous f) (x : ℝ) :
    HasDerivAt (fun u => ∫ s in (0 : ℝ)..u, f s) (f x) x := by
  sorry
```
:::

::: lean exr:hjac-lean
:::

::: exercise exr:hjac-time {level=3}
@prop:hjac-time önermesini ispatlayın. $(q, P, t)$'yi koordinat olarak kullanın, $dS$'nin $d$'sini alın ve çözümleri $\sum_i dq^i \wedge dp_i + dH \wedge dt$ formuyla karakterize edin.
:::

::: exercise exr:hjac-jacobi {level=3}
@thm:hjac-jacobi teoremini ispatlayın. 1\. madde için @eq:hjac-jacobi denkleminin $t$'ye göre, @eq:hjac-time denkleminin ise $P_i$'ye ve $q^i$'ye göre türevini alın.
:::

::: exercise exr:hjac-principal-function {level=3}
@thm:hjac-principal-function teoremini ispatlayın.
:::

::: exercise exr:hjac-turning {level=3}
@lem:hjac-turning lemmasını ispatlayın. Pürüzsüz bir $h$ fonksiyonuyla $g = (r - \rho)h$ yazın ve $s = \rho + y^2$ koyun.
:::

::: exercise exr:hjac-two-centers {level=3}
@prop:hjac-two-centers önermesini ispatlayın. 1\. ve 2. maddeler için $x + iy = c\cosh(\xi + i\eta)$'yı kullanın. 3\. madde için önce @prop:hjac-separation önermesinin 2. durumunda, $F = -(A_1 - HB_1)$ ile, $\{F, H\} = 0$ olduğunu gösterin.
:::

::: exercise exr:hjac-parabolic {level=3}
Bir birim kütle düzlemde $U = -k/r + bx$ ile hareket ediyor. Hamilton-Jacobi denklemini @eq:hjac-parabolic koordinatlarında değişkenlerine ayırın. $M = xp_y - yp_x$ ile, $p_yM - kx/r - \frac12by^2$'nin sabit olduğunu gösterin.
:::

::: exercise exr:hjac-optics {level=4 source=hamilton1834}
Hamilton'ın yöntemi bir ışının iki ucunu aynı biçimde ele alır [@hamilton1834], [@hamilton1835]. $W(q_0, q, E)$, $\mathbb{R}^3$'teki bir $m$ kütlesinin, iki ucun da bir fonksiyonu olarak alınan karakteristik fonksiyonu olsun.

1. $dW = p\,dq - p_0\,dq_0 + t\,dE$ olduğunu gösterin ve $W$ için iki kısmi diferansiyel denklemi yazın.
2. İndisi $\mathsf{n}(q)$ olan bir ortamda ışık ışınları, $\int\mathsf{n}\,d\lvert q \rvert$'nun durağan eğrileridir (Fermat ilkesi). Hangi indis için bunlar $E$ enerjili yörüngelerdir?
3. $m = 1$, $U = by$, $\rho = \lvert q - q_0 \rvert$ ve $s = 2E - b(y + y_0) > b\rho$ olsun. Şu fonksiyonun
$$ W = \frac{(s + b\rho)^{3/2} - (s - b\rho)^{3/2}}{3b} $$
iki denklemi de çözdüğünü gösterin.
:::

::: exercise exr:hjac-ellipsoid {level=4 source=jacobi1866}
$a_1 > a_2 > a_3 > 0$ olsun. $\sum x_i^2/a_i = 1$ elipsoidi üzerinde, bütün $x_i \ne 0$ olan bir nokta alın.

1. $\sum x_i^2/(a_i - \mu) = 1$'in köklerinin $0$, $\mu_1 \in (a_3, a_2)$ ve $\mu_2 \in (a_2, a_1)$ olduğunu gösterin ve $x_i^2$'yi $\mu_1$, $\mu_2$'den bulun.
2. $\mu_1$, $\mu_2$'nin ortogonal koordinatlar olduğunu gösterin. $A(\mu) = -4\prod_i(a_i - \mu)/\mu$ ile, elipsoit üzerindeki serbest bir birim kütle için şu eşitliği gösterin:
$$ H = \frac{A(\mu_1)p_1^2 - A(\mu_2)p_2^2}{2(\mu_2 - \mu_1)} . $$
3. Hamilton-Jacobi denklemini değişkenlerine ayırın ve böylece jeodezikleri integrallerle bulun.
:::
