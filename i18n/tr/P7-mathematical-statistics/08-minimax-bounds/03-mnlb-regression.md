---
title: Yerel polinomlarla regresyon
source: content/P7-mathematical-statistics/08-minimax-bounds/03-mnlb-regression.md
source_hash: "de4e7f70"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çekirdek kestirimi yerel bir ortalamadır. Bir regresyon fonksiyonu için yerel bir polinom, özellikle aralığın uçlarında, daha iyidir.

Gözlemler şunlardır:
$$ Y_i = g(x_i) + e_i , \qquad x_i = \frac in , \qquad i = 1, \ldots, n . $$ {#eq:mnlb-regression}
$e_i$ hataları bağımsızdır, ortalamaları $0$, varyansları en çok $\sigma^2$'dir. $[0, 1]$ üzerindeki $g$ fonksiyonu bilinmiyor.

$K$, $[-1, 1]$ dışında $0$ olan ve $0 \le K \le k_1$ olan bir çekirdek olsun ve $\lvert u \rvert \le \frac12$ için $K(u) \ge k_0 > 0$ olsun. Bir $l$ derecesini, bir $x \in [0, 1]$ noktasını ve bir $h$ bant genişliğini sabit tutun. $u_i = (x_i - x)/h$ olsun. Derecesi en çok $l$ olan bir $p$ polinomunu ağırlıklı en küçük kareler ile uydururuz:
$$ \text{şu toplamı} \quad \sum_{i=1}^n \big( Y_i - p(u_i) \big)^2 K(u_i) \quad \text{olabildiğince küçük yapın.} $$ {#eq:mnlb-local-fit}
$\hat g(x) = p(0)$'a **yerel polinom kestiricisi** (local polynomial estimator) denir. $l = 0$ için bu, $x$ yakınındaki gözlemlerin ağırlıklı bir ortalamasıdır, $l = 1$ için ise yerel bir doğrudan gelir.

$U(u) = (1, u, \ldots, u^l)^{\mathsf T}$ olsun ve şu olsun:
$$ B_x = \frac{1}{nh} \sum_{i=1}^n U(u_i) U(u_i)^{\mathsf T} K(u_i) . $$
En küçük karelerin normal denklemleri, $p$'nin katsayılarının $c$ vektörünün $B_x c = \frac{1}{nh} \sum_i U(u_i) K(u_i) Y_i$ denklemini sağladığını söyler. Demek ki tersinir bir $B_x$ için kestirici gözlemlere göre doğrusaldır:
$$ \hat g(x) = \sum_{i=1}^n w_i Y_i , \qquad w_i = \frac{1}{nh} \, U(0)^{\mathsf T} B_x^{-1} U(u_i) K(u_i) . $$ {#eq:mnlb-weights}

::: lemma lem:mnlb-weights (Bir yerel polinomun ağırlıkları) {lean="none: Mathlib has no weighted least squares fits"}
Yalnızca $l$'ye ve $K$'ye bağlı olan pozitif $\lambda_0$, $c_0$ ve $C$ sayıları vardır. Bütün $x \in [0, 1]$, $0 < h \le 1$ ve $nh \ge c_0$ olan $n$ için şunlar sağlanır:

1. $B_x$'in en küçük özdeğeri en az $\lambda_0$'dır.
2. Derecesi en çok $l$ olan her $q$ polinomu için $\sum_i w_i q(x_i) = q(x)$'tir.
3. $\lvert x_i - x \rvert > h$ için $w_i = 0$'dır. Ayrıca $\lvert w_i \rvert \le \frac{C}{nh}$ ve $\sum_i \lvert w_i \rvert \le C$'dir.
:::

::: proof
*Madde 1.* $x \le \frac12$ ise $J = [0, \frac12]$, öteki durumda $J = [-\frac12, 0]$ olsun. $h \le 1$ olduğundan $u \in J$ olan $x + hu$ noktaları $[0, 1]$'dedir. Bir $v$ birim vektörü için $p_v(u) = v^{\mathsf T} U(u)$ olsun. Bu bir polinomdur ve $0$ değildir. $\int_J p_v^2$ sayısı $v$'ye göre süreklidir ve pozitiftir. Demek ki bütün $v$ birim vektörleri ve iki $J$ aralığı üzerinden $\lambda_* > 0$ minimumu vardır.

Şimdi integrali bir toplamla karşılaştırırız. $u_i$ sayılarının adımı $\delta = \frac{1}{nh}$'dir. $u_i \in J$ olan $[u_i - \delta, u_i]$ aralıkları, sağ ucundaki, $\delta$'dan kısa bir parça dışında, $J$'yi örter. $\lvert u \rvert \le 1$ için $\lvert U(u) \rvert^2 \le l + 1$ ve $\lvert U'(u) \rvert^2 \le (l + 1)^3$'tür. Demek ki $p_v^2 \le l + 1$'dir ve $p_v^2$'nin türevi mutlak değerce en çok $2 (l + 1)^2$'dir. En çok $\frac{1}{2\delta} + 1$ aralık vardır. $\delta \le 1$ için bu şunu verir:
$$ \begin{aligned} \int_J p_v^2 &\le \sum_{u_i \in J} \big( \delta p_v(u_i)^2 + 2 (l + 1)^2 \delta^2 \big) + (l + 1) \delta \\ &\le \delta \sum_{u_i \in J} p_v(u_i)^2 + 4 (l + 1)^2 \delta . \end{aligned} $$
$J$ üzerinde $K \ge k_0$ olduğundan $v^{\mathsf T} B_x v = \delta \sum_i p_v(u_i)^2 K(u_i) \ge k_0 \big( \lambda_* - \frac{4(l + 1)^2}{nh} \big)$ elde ederiz. $c_0 = \max \big( 1, 8 (l + 1)^2/\lambda_* \big)$ ile bu en az $\lambda_0 = \frac12 k_0 \lambda_*$'dır.

*Madde 2.* $q(x + hu) = U(u)^{\mathsf T} c$ yazın; demek ki $q(x) = U(0)^{\mathsf T} c$'dir. O zaman şu sağlanır:
$$ \sum_i w_i q(x_i) = U(0)^{\mathsf T} B_x^{-1} \Big( \frac{1}{nh} \sum_i U(u_i) K(u_i) U(u_i)^{\mathsf T} \Big) c = U(0)^{\mathsf T} c . $$

*Madde 3.* $\lvert u_i \rvert > 1$ ise $K(u_i) = 0$'dır. Öteki durumda $\lvert w_i \rvert \le \frac{1}{nh} \cdot \frac{1}{\lambda_0} \sqrt{l + 1} \, k_1$'dir, çünkü $\lvert U(0) \rvert = 1$'dir ve $B_x^{-1}$ matrisinin normu en çok $\frac{1}{\lambda_0}$'dır. En çok $2nh + 1 \le 3nh$ tasarım noktası için $\lvert u_i \rvert \le 1$'dir. Demek ki $C = 3 k_1 \sqrt{l + 1}/\lambda_0$ iki sınır için de yeterlidir.
:::

::: theorem thm:mnlb-local-polynomial (Regresyon için üst sınır) {lean="none: Mathlib has no weighted least squares fits"}
$[0, 1]$ üzerinde $g \in \Sigma(\beta, L)$ olsun ve $l$ derecesi, $\beta$'dan kesin küçük olan en büyük tam sayı olsun. @lem:mnlb-weights lemmasındaki sayılarla, bütün $x \in [0, 1]$, $h \le 1$ ve $nh \ge c_0$ için şu sağlanır:
$$ E \big( \hat g(x) - g(x) \big)^2 \le C^2 \Big( \frac{L^2}{(l!)^2} h^{2\beta} + \frac{\sigma^2}{nh} \Big) . $$ {#eq:mnlb-local-bound}
$h = n^{-1/(2\beta + 1)}$ için sağ tarafın mertebesi, $g$'ye ve $x$'e göre düzgün olarak, $n^{-2\beta/(2\beta + 1)}$'dir. Koşul $n^{2\beta/(2\beta + 1)} \ge c_0$'dır.
:::

::: proof
$q$, $g$'nin $x$'teki, derecesi $l$ olan Taylor polinomu olsun; demek ki $q(x) = g(x)$'tir. Madde 2 gereğince yanlılık $\sum_i w_i \big( g(x_i) - q(x_i) \big)$'dir. Yalnızca $\lvert x_i - x \rvert \le h$ olan terimler sayılır. @eq:mnlb-taylor gereğince yanlılık mutlak değerce en çok $\frac{L}{l!} h^\beta \sum_i \lvert w_i \rvert \le \frac{CL}{l!} h^\beta$'dır. Varyans en çok $\sigma^2 \sum_i w_i^2 \le \sigma^2 \max_i \lvert w_i \rvert \sum_i \lvert w_i \rvert \le \frac{\sigma^2 C^2}{nh}$'dir.
:::

Uçlar burada özel bir durum gerektirmez. Ama yerel bir ortalamanın orada bir sorunu vardır (@fig:mnlb-endpoint).

::: example ex:mnlb-endpoint (Sol uç)
$g(x) = (1 + x)^2$ olsun; demek ki $g(0) = 1$'dir. $[0, h]$'deki noktalara eşit ağırlıklar verin ve $n$, toplamlar integral sayılacak kadar büyük olsun. Gözlemlerin $x = 0$'daki ortalamasının beklenen değeri $\frac1h \int_0^h (1 + t)^2 \, dt = 1 + h + \frac{h^2}{3}$'tür. Demek ki $g$ pürüzsüz olduğu hâlde yanlılığının mertebesi $h$'dir. Yerel doğrunun ağırlık fonksiyonu, $u = \frac th$ ile, $\frac1h (4 - 6u)$'dur, çünkü $\int_0^1 (4 - 6u) \, du = 1$ ve $\int_0^1 (4 - 6u) u \, du = 0$'dır. Beklenen değeri şudur:
$$ \int_0^1 (4 - 6u)(1 + hu)^2 \, du = 1 - \frac{h^2}{6} . $$
$h = 0.2$ için iki yanlılık $0.2133$ ve $-0.0067$'dir. Doğrunun bir bedeli vardır: $\int_0^1 (4 - 6u)^2 \, du = 4$'tür, dolayısıyla uçtaki varyansı ortalamanın varyansının dört katıdır. $h \to 0$ için $h^2$ mertebesinde bir yanlılık bu bedele değer.
:::

::: figure fig:mnlb-endpoint {fig=p7-mnlb-endpoint width=0.9 panels=2}
$h = 0.2$ ve $\frac34 (1 - u^2)$ çekirdeği için $g(x) = (1 + x)^2$'nin (kesikli), gözlemlerde hata yokken iki kestirimi. (a) Yerel ortalama (düz çizgi) iki uçta da yanlıştır. (b) Yerel doğrunun (düz çizgi), uçlarda da, yalnızca küçük bir yanlılığı vardır.
:::

## Veriden bant genişliği

[[cross-validation|Çapraz doğrulama]] yöntemi her gözlemi ötekilerden öngörür ve aşağıdaki kareler toplamı en küçük olan bant genişliğini alır:
$$ \sum_{i=1}^n \big( Y_i - \hat g_{-i}(x_i) \big)^2 . $$ {#eq:mnlb-leave-one}
Burada $\hat g_{-i}$, $i$ gözlemi olmadan yapılan kestirimdir. Yeni uyumlar gerekmez, çünkü iki uyum da tekse şu sağlanır:
$$ Y_i - \hat g_{-i}(x_i) = \frac{Y_i - \hat g(x_i)}{1 - w_i(x_i)} , $$ {#eq:mnlb-shortcut}
burada $w_i(x_i)$, $Y_i$'nin $\hat g(x_i)$'deki ağırlığıdır. Gerçekten, ötekilere $x_i$'de $\hat g_{-i}(x_i)$ gözlemini ekleyin. $i$ olmadan elde edilen uyumun orada hatası yoktur, dolayısıyla en iyi uyum olarak kalır. Demek ki $\hat g(x_i) - w_i(x_i) Y_i + w_i(x_i) \hat g_{-i}(x_i) = \hat g_{-i}(x_i)$ olur.

::: check chk:mnlb-regression
1. @eq:mnlb-weights $l = 0$ için hangi ağırlıkları verir?
2. Hangi $g$ fonksiyonları için yerel doğrunun hiç yanlılığı yoktur?
3. $h$, $x$ yakınında yalnızca bir tasarım noktası olacak kadar küçükse lemmanın 1. maddesinde ne ters gider?
:::
