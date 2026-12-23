---
title: "Hacimler"
source: content/G8-riemannian-geometry/05-jacobi-fields/06-jac-volume.md
source_hash: "500cab07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n \ge 2$ olsun ve $\gamma \colon [0, b] \to M$, $p$'den çıkan birim hızlı bir jeodezik olsun. @eq:jac-matrix içindeki $A$ matrisinin sütunları, $p$'de sıfır olan ve $\gamma'$'ye ortogonal olan Jacobi alanlarının bir tabanıdır ve
$$ A'' + R_\gamma A = 0 , \qquad A(0) = 0 , \quad A'(0) = 1 , $$ {#eq:jac-matrix-equation}
burada $R_\gamma$, onun $E_1, \dots, E_{n-1}$ çatısında $\gamma'^\perp$ üzerindeki matrisini de gösterir.

## Determinantın anlamı

::: definition def:jac-density (Hacim yoğunluğu)
$\theta(t) = \det A(t)$ fonksiyonuna $\gamma$ boyunca **jeodezik kutupsal koordinatlarda hacim yoğunluğu** (volume density in geodesic polar coordinates) denir. $\gamma'(0) = \xi$ olan jeodezik için $\theta(t, \xi)$ yazarız.
:::

Çatıya bağlı değildir, çünkü başka bir çatı, sabit bir ortogonal $B$ matrisiyle, $A$'yı $BAB^{-1}$'e değiştirir. $\exp_p$, $B_\rho(0)$'ı $B_\rho(p)$ görüntüsü üzerine difeomorf olarak götürsün ve @prop:jac-constant içindeki gibi $\Phi(r, \xi) = \exp_p(r\xi)$ olsun. @eq:jac-polar gereğince $d\Phi$, bir $\partial_r, E_1(0), \dots, E_{n-1}(0)$ ortonormal tabanını $\gamma'(r), J_1(r), \dots, J_{n-1}(r)$'ye götürür. Bunlar, hacmi $|\det A(r)|$ olan bir paralelyüzlü gerer. Dolayısıyla $B_\rho(p)$'de kompakt destekli her sürekli $F$ fonksiyonu için
$$ \int_{B_\rho(p)} F \, dV_g = \int_{S^{n-1}} \int_0^\rho F(\exp_p(r\xi)) \, \theta(r, \xi) \, dr \, d\xi . $$ {#eq:jac-polar-volume}
Burada $d\xi$, $T_pM$'nin birim küresinin ölçüsüdür ve sıradaki önerme gereğince $0 < r < \rho$ için $\theta > 0$'dır.

::: example ex:jac-densities (Boyutu 3 olan model uzaylar)
$k$ sabit eğriliği için $A = \mathrm{sn}_k(t) \cdot 1$, dolayısıyla $\theta = \mathrm{sn}_k(t)^{n-1}$'dir. $n = 3$ için bu, $S^3$ üzerinde $\sin^2 r$, $\mathbb{R}^3$ üzerinde $r^2$ ve $\mathbb{H}^3$ üzerinde $\sinh^2 r$'dir. @ex:rcur-balls içindeki gibi, $S^3$'te $r$ yarıçaplı yuvarın hacmi $4\pi \int_0^r \sin^2 s \, ds = 2\pi(r - \sin r \cos r)$'dir.
:::

## Radyal eğrilik denklemi

::: proposition prop:jac-radial ($A'A^{-1}$ matrisi)
$0 < t < t_1$ için $\gamma$ üzerinde $p$'nin eşlenik noktası olmadığını varsayın. Bu aralıkta $\det A > 0$'dır ve $U = A' A^{-1}$ matrisi simetriktir ve şu eşitliği sağlar:
$$ U' + U^2 + R_\gamma = 0 . $$ {#eq:jac-radial}
$t \to 0$ iken $U = \frac{1}{t} \cdot 1 - \frac{t}{3} R_\gamma(0) + O(t^2)$'dir.
:::

::: proof
Küçük $t > 0$ için $\det A(t) = t^{n-1}(1 + O(t)) > 0$'dır. $(0, t_1)$'de sıfırı yoktur, dolayısıyla pozitif kalır. $A'^{\mathsf{T}} A = A^{\mathsf{T}} A'$ eşitliğini (@eq:jac-lagrange) soldan $(A^{-1})^{\mathsf{T}}$ ile, sağdan $A^{-1}$ ile çarpın. Sonuç $U^{\mathsf{T}} = U$'dur. $A^{-1}$'in türevi $-A^{-1} A' A^{-1}$'dir, dolayısıyla
$$ U' = A'' A^{-1} - A' A^{-1} A' A^{-1} = -R_\gamma - U^2 . $$
@prop:jac-taylor içindeki gibi $A = t - \frac{t^3}{6} R_\gamma(0) + O(t^4)$ ve $A' = 1 - \frac{t^2}{2} R_\gamma(0) + O(t^3)$'tür. Dolayısıyla $U = \frac{1}{t} \big( 1 - \frac{t^2}{2} R_\gamma(0) \big) \big( 1 + \frac{t^2}{6} R_\gamma(0) \big) + O(t^2)$'dir.
:::

@eq:jac-radial denklemine **radyal eğrilik denklemi** (radial curvature equation) deriz. $U$ matrisi, $p$ çevresindeki kürelerin şeklidir. $X = \partial_r$, bir normal yuvarın ışınları boyunca birim alan olsun. $t$ yarıçaplı küreye teğet bir $J(t)$ vektörü, ışınların bir $f(s, t)$ ailesinden gelir ve $\nabla_J X = D_s \partial_t f = J' = UJ$'dir. Demek ki @def:rcur-second-form gösterimiyle $U = -S_X$'tir. $\mathbb{R}^n$'de bu $\frac{1}{t}$'dir, yani $t$ yarıçaplı kürenin eğriliğidir.

## Ricci eğriliğiyle bir eşitsizlik

::: proposition prop:jac-volume-density (Yoğunluğun içbükeyliği)
$n \ge 2$ olsun ve $0 < t < t_1$ için $\gamma$ üzerinde $p$'nin eşlenik noktası olmasın. Bu aralıkta
$$ \big( \theta^{1/(n-1)} \big)'' \le -\frac{\operatorname{Ric}(\gamma', \gamma')}{n - 1} \, \theta^{1/(n-1)} . $$ {#eq:jac-density-inequality}
$t$'de eşitlik ancak ve ancak $U(t)$ birim matrisin bir katı ise vardır.
:::

::: proof
@prop:jac-radial gereğince $\theta > 0$'dır ve $U$ simetriktir. $h = \operatorname{tr} U$ ile bir determinantın türevi $\theta' = \theta \operatorname{tr}(A'A^{-1}) = \theta \, h$'dir. @eq:jac-radial denkleminin izi şudur:
$$ h' = -\operatorname{tr} U^2 - \operatorname{Ric}(\gamma', \gamma') , $$ {#eq:jac-trace}
çünkü $\operatorname{tr} R_\gamma = \sum_a \langle R(E_a, \gamma')\gamma', E_a \rangle = \operatorname{Ric}(\gamma', \gamma')$'dür. $\mu_1, \dots, \mu_{n-1}$, simetrik $U$ matrisinin özdeğerleri olsun. Cauchy-Schwarz eşitsizliği gereğince
$$ h^2 = \Big( \sum_a \mu_a \Big)^2 \le (n - 1) \sum_a \mu_a^2 = (n-1) \operatorname{tr} U^2 , $$
ve eşitlik ancak ve ancak bütün $\mu_a$'lar eşitse vardır. $\varphi = \theta^{1/(n-1)}$ olsun. O zaman $\varphi' = \frac{h}{n-1} \varphi$'dir ve
$$ \varphi'' = \frac{\varphi}{n-1} \Big( h' + \frac{h^2}{n-1} \Big) \le \frac{\varphi}{n-1} \big( h' + \operatorname{tr} U^2 \big) = -\frac{\operatorname{Ric}(\gamma', \gamma')}{n-1} \, \varphi . $$
:::

Sabit eğrilikli uzaylarda $\varphi = \mathrm{sn}_k$'dir ve eşitlik vardır. $\operatorname{Ric} \ge 0$ ise $\varphi$ ilk eşlenik noktaya kadar içbükeydir. $\mathbb{H}^n$ için bu geçerli değildir, çünkü $\sinh$ dışbükeydir. İlk eşlenik noktadan sonra $\theta$ negatif olabilir.

::: example ex:jac-product-density ($S^2 \times \mathbb{R}$'deki ışınlar)
$S^2$'ye teğet bir $e$ birim vektörü, $s > 0$ ve $s^2 + c^2 = 1$ ile $\gamma' = s \, e + c \, \partial_z$ olsun. $E_1 \perp e$, $S^2$'ye teğet olsun ve $E_2 = c \, e - s \, \partial_z$ olsun. @eq:rcur-product gereğince $R_\gamma E_1 = s^2 E_1$ ve $R_\gamma E_2 = 0$'dır. Dolayısıyla Jacobi alanları $\frac{\sin st}{s} E_1$ ve $t E_2$'dir ve
$$ \theta(t) = \frac{t \sin st}{s} , \qquad \operatorname{Ric}(\gamma', \gamma') = s^2 . $$ {#eq:jac-product-density}
İlk eşlenik nokta $t = \frac{\pi}{s}$'dedir. Bu noktaya kadar $\varphi = \theta^{1/2}$ içbükeydir ve, @exr:jac-hundred çözümündeki gibi, eşitlikli denklemin $\mathrm{sn}_{s^2/2}$ çözümünün altında kalır (@fig:jac-density).
:::

::: figure fig:jac-density {fig=g8-jac-density width=1.0}
$S^2 \times \mathbb{R}$'nin ışınları boyunca, (a) $s = 1$ ve (b) $s = \frac{1}{2}$ için, $\frac{\pi}{s}$ ilk eşlenik noktasına kadar $\theta^{1/2}$ fonksiyonu. İçbükeydir. Kesikli eğri, @eq:jac-density-inequality içinde eşitliği sağlayan çözüm olan $\mathrm{sn}_{s^2/2}$'dir.
:::

::: check chk:jac-volume
1. $n$ boyutta $a$ yarıçaplı bir küre üzerinde $U$'yu ve $\theta$'yı hesaplayın.
2. $\operatorname{Ric} \ge 0$ olsun. İlk eşlenik noktaya kadar $\theta(t) \le t^{n-1}$ olduğunu gösterin.
3. @eq:jac-density-inequality ispatı, $U$'nun simetrik olmasını nerede kullanır?
:::
