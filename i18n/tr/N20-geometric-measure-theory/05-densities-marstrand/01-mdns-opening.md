---
title: Bir değere oturmayan bir yoğunluk
source: content/N20-geometric-measure-theory/05-densities-marstrand/01-mdns-opening.md
source_hash: "aa2d2108"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$C$ ortadaki üçte birler atılarak elde edilen Cantor kümesi ve $s = \log 2/\log 3 = 0.6309$ olsun; böylece $3^s = 2$ olur. $C$'nin *doğal ölçüsü* $\nu$, inşanın $k$ numaralı adımındaki $3^{-k}$ uzunluklu $2^k$ aralığın her birine $2^{-k}$ kütlesini verir. Dağılım fonksiyonu $F(t) = \nu([0, t])$, Cantor fonksiyonudur. Küçük bir yuvarın kütlesi için şu orana bakarız:
$$ q(x, r) = \frac{\nu(\overline{B}(x, r))}{(2r)^s} . $$ {#eq:mdns-quotient}

@ex:hcov-cantor-value gereğince $\mathcal{H}^s \llcorner C$ ölçüsü $\omega_s 2^{-s} \nu$'dür. Demek ki $q(x, r)$, yuvarın $\mathcal{H}^s \llcorner C$ ölçüsünün $\omega_s r^s$'ye bölümüdür ve $r \to 0$ için limitleri @def:hcov-density ile tanımlanan yoğunluklardır.

::: example ex:mdns-extremes ($0$ noktasındaki iki uç değer)
$x = 0$ noktasında yuvar, $C$'nin $[0, r]$ içindeki parçasını içerir; bu yüzden $0 < r \le 1$ için $q(0, r) = 2^{-s} F(r)/r^s$ olur. $F(r/3) = \frac12 F(r)$ ve $(r/3)^s = \frac12 r^s$ olduğundan, $r$ yerine $r/3$ koyarsak oran değişmez. İddiamız şudur:
$$ 4^{-s} \le q(0, r) \le 2^{-s} \qquad (0 < r \le 1) , $$ {#eq:mdns-extremes}
ve her iki değere de her periyotta ulaşılır.

*Üstten.* $F(r) \le r^s$ eşitsizliği @exr:haus-hausdorff alıştırmasının bir parçasıdır. $r = 3^{-j}$ noktasında eşitlik vardır.

*Alttan.* $F(t) \ge (t/2)^s$ eşitsizliğine ihtiyacımız var. $F(t)/(t/2)^s$ oranı süreklidir ve yukarıdaki periyoda sahiptir; bu yüzden $[\frac13, 1]$ içinde ulaşılan bir $m$ minimumu vardır. $m < 1$ olduğunu varsayalım. $[\frac13, \frac23]$ üzerinde $F = \frac12$ ve $(t/2)^s \le 3^{-s} = \frac12$ olur, bu yüzden oran en az $1$'dir. $[\frac23, 1]$ üzerinde, $0 \le u \le 1$ ve $v = \frac u2$ olmak üzere $t = \frac{2 + u}{3}$ yazalım. O zaman $(t/2)^s = \frac12 (1 + v)^s \le \frac12 (1 + v^s)$ olur ve şu elde edilir:
$$ F(t) = \tfrac12 + \tfrac12 F(u) \ge \tfrac12 + \tfrac m2 v^s > \tfrac m2 (1 + v^s) \ge m \, (t/2)^s . $$
Demek ki oran bütün aralık üzerinde $m$'den büyüktür ve bu bir çelişkidir. $F(t) \ge (t/2)^s$ eşitsizliğinde $t = 2 \cdot 3^{-j}$, $j \ge 1$ noktasında eşitlik vardır, çünkü $F(2/3) = \frac12 = (1/3)^s$ olur.
:::

Sayılarla yazarsak $2^{-s} = 0.6458$ ve $4^{-s} = \frac12 (\frac34)^s = 0.4170$ olur. @fig:mdns-opening ile gösterildiği gibi, oran her periyotta bir kez bu iki değer arasında gidip gelir. Demek ki $0$ noktasındaki alt yoğunluk $0.4170$, üst yoğunluk ise $0.6458$'dir.

$0$ noktası bir istisna değildir: @exr:hcov-different-densities gereğince iki yoğunluk $C$'nin her noktasında birbirinden farklıdır. Aynı boyutta, başka boşlukları olan ya da düzlemde yer alan daha iyi bir küme kurmayı deneyebiliriz. Hedef, $0 < \mathcal{H}^s(E) < \infty$ koşulunu sağlayan ve $\Theta^s(\mathcal{H}^s \llcorner E, x)$ yoğunluğu hemen her $x \in E$ noktasında var olan bir $E$ kümesidir. Pürüzsüz bir eğri ve $s = 1$ için bu doğrudur. Marstrand, $s$ bir doğal sayı değilse böyle bir kümenin var olmadığını 1954'te düzlemdeki kümeler için, 1964'te ise genel olarak ispatladı. Bu, bölümün ana teoremidir.

İspat için, $x$ yakınında bütün ölçüye $\frac1r$ ile büyütülmüş olarak bakarız. Yoğunluk hemen her noktada varsa, limitte, desteğin noktaları etrafındaki aynı yarıçaplı bütün yuvarların kütlesi aynıdır. Kısım 5.4, böyle ölçülerin yalnızca doğal sayı olan boyutlarda var olduğunu gösterir.

::: check chk:mdns-opening
1. $q(0, 1)$ nedir ve $q(0, \frac23)$ nedir?
2. $C$'nin hangi özelliği $q(0, r/3) = q(0, r)$ eşitliğini verir?
3. $r > 1$ için $q(0, r)$ değerini hesaplayın. Bu yarıçaplar yoğunluk için neden önemli değildir?
:::
