---
title: "Eğrilik ve büyüme"
source: content/G8-riemannian-geometry/05-jacobi-fields/05-jac-growth.md
source_hash: "dadf85a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kısa jeodezikler

::: proposition prop:jac-taylor (Birinci düzeltme)
$v, w \in T_pM$ ortonormal ve $K = K(v, w)$ olsun. $\gamma_v$ boyunca $J(0) = 0$ ve $J'(0) = w$ olan Jacobi alanı şunları sağlar:
$$ |J(t)|^2 = t^2 - \tfrac{1}{3} K t^4 + O(t^5) , \qquad |J(t)| = t - \tfrac{1}{6} K t^3 + O(t^4) . $$ {#eq:jac-taylor}
:::

::: proof
$J$'yi paralel bir çatıda yazın; böylece $J$'nin türevleri bileşenlerinin türevleridir. @eq:jac-equation gereğince $J''(0) = -R_\gamma J(0) = 0$'dır. Bir türev daha $J''' = -R_\gamma' J - R_\gamma J'$ verir; burada $R_\gamma'$, matrisin türevidir. Dolayısıyla, $t = 0$'daki $R_\gamma$ ile, $J'''(0) = -R_\gamma w$'dir. Taylor formülü $J(t) = tw - \frac{t^3}{6} R_\gamma w + O(t^4)$'tür ve
$$ |J(t)|^2 = t^2 - \tfrac{2}{6} \, t^4 \langle R_\gamma w, w \rangle + O(t^5) . $$
Burada $\langle R_\gamma w, w \rangle = \langle R(w, v)v, w \rangle = K$'dir. İkinci formül kareköktür.
:::

Demek ki $K(v, w)$, $v, w$ düzlemindeki iki jeodeziğin birbirinden uzaklaşmasını doğrularınkinden ayıran ilk terimdir. @fig:jac-growth bunu tam fonksiyonlarla karşılaştırıyor. Bir çember üzerinde integrali alındığında bu, yine @eq:rcur-circle formülüdür.

::: figure fig:jac-growth {fig=g8-jac-growth width=1.0}
(a) $k = -1, -\frac{1}{2}, 0, \frac{1}{2}, 1$ sabit eğrilikleri için, en yüksek eğriden en alçağa doğru, $|J| = \mathrm{sn}_k(t)$ uzunluğu. (b) Aynı eğriler için $6(t - |J|)/t^3$ sayısı. @eq:jac-taylor formülünün söylediği gibi $t \to 0$ iken limiti $k$'dir.
:::

## En çok sıfır olan eğrilik

::: proposition prop:jac-nonpositive ($K \le 0$ ise eşlenik nokta yoktur)
$\gamma \colon [0, b] \to M$ sabit olmayan bir jeodezik olsun ve bir $\gamma'(t)$'yi içeren her $\sigma$ düzlemi için $K(\sigma) \le 0$ olduğunu varsayın. O zaman $\gamma(0)$'ın $\gamma$ boyunca eşlenik noktası yoktur. $J$, $J(0) = 0$ ve $J'(0) = w$ olan bir Jacobi alanı ise $|J|$ dışbükey bir fonksiyondur ve
$$ |J(t)| \ge t \, |w| \qquad \text{aralık: } 0 \le t \le b . $$ {#eq:jac-growth}
:::

::: proof
$w \ne 0$ olsun. Her $t$ için $\langle R_\gamma J, J \rangle$ sayısı, $K(J, \gamma')$ çarpı $J, \gamma'$'nün paralelkenarının alanının karesidir, ikisi bağımlıysa $0$'dır. Dolayısıyla $\langle R_\gamma J, J \rangle \le 0$'dır ve
$$ \tfrac{1}{2} \big( |J|^2 \big)'' = |J'|^2 + \langle J, J'' \rangle = |J'|^2 - \langle R_\gamma J, J \rangle \ge 0 . $$
Demek ki $(|J|^2)'$ hiçbir zaman azalmaz. Paralel bir çatıda $J = tw + O(t^2)$ olduğundan küçük $t > 0$ için pozitiftir. Dolayısıyla $|J|^2$ kesin artandır ve $(0, b]$ üzerinde $J \ne 0$'dır. Eşlenik nokta yoktur.

$(0, b]$ üzerinde $|J|$ fonksiyonu, $|J|' = \langle J, J' \rangle / |J|$ ile pürüzsüzdür ve Cauchy-Schwarz eşitsizliği gereğince
$$ |J|'' = \frac{|J'|^2 - \langle R_\gamma J, J \rangle}{|J|} - \frac{\langle J, J' \rangle^2}{|J|^3} \ge -\frac{\langle R_\gamma J, J \rangle}{|J|} \ge 0 $$ {#eq:jac-convex}
olur. Demek ki $|J|$ dışbükeydir. Bir dışbükey fonksiyon $0$'daki teğetinin üstünde kalır. $|J|(0) = 0$ ve $t \to 0$ iken $|J|/t \to |w|$ olduğundan bu, @eq:jac-growth eşitsizliğidir.
:::

Demek ki $K \le 0$ ise $\exp_p$ bir vektörü hiçbir zaman kısaltmaz. $v \in \mathcal{E}_p$ ve $J(1) = d(\exp_p)_v(w)$ ile eşitsizlik şudur:
$$ | d(\exp_p)_v(w) | \ge |w| . $$ {#eq:jac-expanding}
Bölüm 8, $M$ tam ve $K \le 0$ ise $\exp_p$'nin bir örtü olduğunu bundan çıkarır.

*Varsayım keskindir.* $\mathbb{R}^n$'de her $t$ için eşitlik vardır. Yarıçapı büyük bir $a$ olan herhangi bir küre üzerinde $\frac{1}{a^2}$ eğriliği istediğiniz ölçüde küçüktür, ama $|J| = a \sin\frac{t}{a} < t$'dir ve $a\pi$'de bir eşlenik nokta vardır. @eq:jac-growth eşitsizliğinde $t = b$'de eşitlik varsa dışbükey $|J|$ fonksiyonu $[0, b]$ üzerinde $t|w|$'dir. @eq:jac-convex gereğince orada $\langle R_\gamma J, J \rangle = 0$'dır. Ama eğrilik, $\gamma$'nın istediğiniz ölçüde yakınında negatif olabilir (@exr:jac-linear-growth).

$0$'ın yerine başka bir $k$ sabitiyle, $\mathrm{sn}_k$ ile üstten ve alttan benzer sınırlar vardır (Bölüm 9).

::: check chk:jac-growth
1. Başlangıçta $K = 4$ ise, aralarındaki açı $0.01$ olan birim hızlı iki jeodeziğin $t = \frac{1}{2}$'deki uzaklığını tahmin edin.
2. $K \le 0$ olsun ve $J$, $J(0) = 0$ ve $|J(1)| = 3$ olan bir Jacobi alanı olsun. Dışbükeylik $|J(2)|$ hakkında ne söyler?
3. @prop:jac-nonpositive ispatı $J(0) = 0$ olmasını nerede kullanır?
:::
