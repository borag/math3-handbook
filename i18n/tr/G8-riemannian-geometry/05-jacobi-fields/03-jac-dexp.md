---
title: "Üstel dönüşümün türevi"
source: content/G8-riemannian-geometry/05-jacobi-fields/03-jac-dexp.md
source_hash: "2866cb4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ailenin bütün jeodezikleri $p$'den başlıyorsa $J$ orada sıfırdır ve öbür uç noktalar $\exp_p$'nin değerleridir (@fig:jac-dexp).

::: proposition prop:jac-dexp (Üstel dönüşümün türevi)
$v \in \mathcal{E}_p$, $w \in T_pM$ ve $0 \le t \le 1$ için $\gamma(t) = \exp_p(tv)$ olsun. $\gamma$ boyunca $J(0) = 0$ ve $J'(0) = w$ olan Jacobi alanı şudur:
$$ J(t) = d(\exp_p)_{tv}(tw) . $$ {#eq:jac-dexp}
Özel olarak $d(\exp_p)_v(w) = J(1)$'dir.
:::

::: proof
$f(s, t) = \exp_p(t(v + sw))$ olsun. $\mathcal{E}_p$ kümesi açıktır ve kompakt $\{tv : 0 \le t \le 1\}$ doğru parçasını içerir. Dolayısıyla bir $\delta > 0$ için $f$, $(-\delta, \delta) \times [0, 1]$ üzerinde tanımlı ve pürüzsüzdür. Sabit $s$ için $t \mapsto f(s, t)$ eğrisi bir jeodeziktir. @thm:jac-equation teoreminin 1\. maddesi gereğince $J(t) = \partial_s f(0, t)$ bir Jacobi alanıdır ve zincir kuralı gereğince @eq:jac-dexp formülünün sağ tarafıdır. $f(s, 0) = p$'dir, dolayısıyla $J(0) = 0$'dır. $s \mapsto \partial_t f(s, 0) = v + sw$ eğrisi $T_pM$ vektör uzayında kalır, dolayısıyla $(0, 0)$'da $J'(0) = D_t \partial_s f = D_s \partial_t f = w$'dir.
:::

Gauss lemması bu ifadenin teğet kısmıdır. @eq:jac-tangential gereğince, $\alpha = 0$ ve $\beta = \langle w, v \rangle$ ile $\langle J, \gamma' \rangle = \alpha + \beta t$'dir. $t = 1$ için bu, @eq:rgeo-gauss eşitliğidir.

::: figure fig:jac-dexp {fig=g8-jac-dexp width=1.0}
(a) Birim kürenin teğet düzleminde, kenarı $0.3$ olan ve merkezinin $0$'a uzaklığı $2$ olan bir kare. (b) Onun $\exp_p$ altındaki görüntüsü. Işınlar boyunca olan kenarlar uzunluklarını korur. Enine kenarlar yaklaşık $\frac{\sin 2}{2} = 0.455$ ile çarpılır.
:::

## Sabit eğrilik

::: proposition prop:jac-constant (Sabit eğrilik)
$M$'nin eğriliği sabit ve $k$ olsun ve $\gamma$, $\gamma(0) = p$ olan birim hızlı bir jeodezik olsun. $w \perp \gamma'(0)$ olsun ve $E$, $\gamma$ boyunca $E(0) = w$ olan paralel alan olsun.

1. $J(0) = 0$ ve $J'(0) = w$ olan Jacobi alanı $J(t) = \mathrm{sn}_k(t) E(t)$'dir.
2. $\exp_p$, $B_\rho(0)$'ı görüntüsü üzerine difeomorf olarak götürsün. $q = \exp_p(r\xi)$, $0 < r < \rho$ ve $|\xi| = 1$ olan $(r, \xi)$ koordinatlarında metrik $dr^2 + \mathrm{sn}_k(r)^2 ds^2$'dir; burada $ds^2$, $T_pM$'nin birim küresinin metriğidir.
:::

::: proof
1\. Paralel taşıma $E \perp \gamma'$ olmasını korur, dolayısıyla $R_\gamma E = kE$'dir. O zaman $J(0) = 0$ ve $J'(0) = \mathrm{sn}_k'(0) E(0) = w$ ile $J'' + R_\gamma J = (\mathrm{sn}_k'' + k \, \mathrm{sn}_k) E = 0$'dır.

2\. $\Phi(r, \xi) = \exp_p(r\xi)$ olsun. O zaman $\gamma'(0) = \xi$ olan $\gamma$ jeodeziği için $d\Phi(\partial_r) = \gamma'(r)$'dir. $\xi$'de birim küreye teğet olan bir $w$ vektörü $\xi$'ye ortogonaldir ve $d\Phi(w) = d(\exp_p)_{r\xi}(rw) = J(r) = \mathrm{sn}_k(r) E(r)$'dir. Dolayısıyla $\langle d\Phi(w), \gamma' \rangle = 0$'dır ve taşıma bir izometri olduğundan $\langle d\Phi(w), d\Phi(w') \rangle = \mathrm{sn}_k(r)^2 \langle w, w' \rangle$'dür.
:::

Demek ki her noktanın yakınında, sabit eğriliği $k$ olan bir metrik, Kısım 1.3'ün model metriğidir.

Herhangi bir metrik için $J_w$, $J_w(0) = 0$ ve $J_w'(0) = w$ olan Jacobi alanı olsun. Aynı hesap, kutupsal koordinatlardaki metriği verir:
$$ \langle d\Phi(w), d\Phi(w') \rangle = \langle J_w(r), J_{w'}(r) \rangle , \qquad |d\Phi(\partial_r)| = 1 , \quad d\Phi(\partial_r) \perp d\Phi(w) . $$ {#eq:jac-polar}
$n = 2$ için ve bir $w$ birim vektörü için $J_w = fE$'dir; burada $E$ paralel bir birim alandır ve $f'' + Kf = 0$'dır. Bu, @thm:geo-jacobi-polar teoremidir.

::: example ex:jac-ellipse (Bir doğru parçasına dönüşen bir disk)
$M = S^2 \times \mathbb{R}$ olsun ve $\gamma$, $S^2$ çarpanında bir büyük çember olsun. $S^2$'ye teğet ve $\gamma'$'ye ortogonal olan $E_1$ paralel alanı için $R_\gamma E_1 = E_1$'dir, $E_2 = \partial_z$ için ise $R_\gamma E_2 = 0$'dır. $J'(0) = aE_1 + bE_2$ olan alan $a \sin t \, E_1 + b t \, E_2$'dir. Dolayısıyla $d(\exp_p)$, $t$ uzaklığında ışına ortogonal olan küçük bir diski, eksenleri $\frac{\sin t}{t}$ ve $1$ ile çarpılmış bir elipse götürür. $t = \pi$'de elips bir doğru parçasıdır.
:::

::: check chk:jac-dexp
1. $\mathbb{H}^2$ üzerindeki $\exp_p$, $|v| = 2$ olan $v$'de, $v$'ye ortogonal kısa bir vektörü hangi çarpanla gerer? Peki $v$'ye paralelse?
2. Hangi Jacobi alanı $d(\exp_p)_v(v)$'yi betimler?
3. Sabit eğriliği $k > 0$ olan bir manifold üzerinde, @prop:jac-constant içindeki $\rho$ en çok ne kadar büyük olabilir?
:::
