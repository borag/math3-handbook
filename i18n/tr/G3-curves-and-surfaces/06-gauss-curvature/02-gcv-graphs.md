---
title: Grafikler ve yerel biçim
source: content/G3-curves-and-surfaces/06-gauss-curvature/02-gcv-graphs.md
source_hash: "0d325618"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzey, her noktanın yakınında teğet düzlemi üzerinde bir grafiktir (@prop:rsf-local-graph). Bu yüzden bir grafik için olan formüller, bir noktanın yakınındaki bütün yüzeyleri tanımlar ve yüksekliğin bir kritik noktasında kısa bir biçim alır.

## Bir grafiğin eğrilikleri

::: proposition prop:gcv-graph (Bir grafiğin eğrilikleri)
$h$, $\mathbb{R}^2$'nin bir açık kümesi üzerinde pürüzsüz bir fonksiyon olsun ve $\mathbf{x}(u, v) = (u, v, h(u, v))$ olsun ve harita normali $\mathbf{N} = (-h_u, -h_v, 1)/w$ alınsın; burada $w = \sqrt{1 + h_u^2 + h_v^2}$'dir. O zaman
$$ K = \frac{h_{uu}h_{vv} - h_{uv}^2}{w^4} , \qquad H = \frac{(1 + h_v^2)\,h_{uu} - 2h_uh_v\,h_{uv} + (1 + h_u^2)\,h_{vv}}{2w^3} . $$ {#eq:gcv-graph}
$h$'nin bir [[critical-point-rn|kritik noktasında]] $K$, $h$'nin [[hessian-matrix|Hesse matrisinin]] [[determinant|determinantıdır]] ve $H$ onun izinin yarısıdır.
:::

::: proof
$\mathbf{x}_u = (1, 0, h_u)$ ve $\mathbf{x}_v = (0, 1, h_v)$ ifadelerinden $E = 1 + h_u^2$, $F = h_uh_v$, $G = 1 + h_v^2$ ve $EG - F^2 = 1 + h_u^2 + h_v^2 = w^2$ buluruz. @exr:gmap-graph ile $e = h_{uu}/w$, $f = h_{uv}/w$ ve $g = h_{vv}/w$ olur. Bunları @eq:gcv-formulas içine koyun. Bir kritik noktada $h_u = h_v = 0$ ve $w = 1$ olur.
:::

::: lean prop:gcv-graph
:::

@fig:gcv-graph içindeki resim, $h(x, y) = x^2/2 - y^2/2 + x^3/3$ fonksiyonunun grafiğini gösterir. Hesse matrisi $\operatorname{diag}(1 + 2x, -1)$ olduğu için $K = -(1 + 2x)/w^4$ olur. Orijin, $K = -1$ olan bir kritik noktadır. Yüzey orada teğet düzlemi $z = 0$'ı keser ve orijinin yakınında $h$'nin seviye eğrileri, ikinci dereceden kısmının seviye eğrilerine benzer.

::: figure fig:gcv-graph {fig=g3-gcv-graph width=1.0}
Solda: $h(x, y) = x^2/2 - y^2/2 + x^3/3$ fonksiyonunun grafiği ve grafiğin orijindeki teğet düzlemi $z = 0$ ile kesiştiği eğri (kalın). Sağda: $c = 0, \pm 0.15, \pm 0.3$ için $h = c$ seviye eğrileri (düz çizgi) ve ikinci dereceden kısım $x^2/2 - y^2/2$'nin seviye eğrileri (kesikli çizgi). Kritik noktanın yakınında ikinci mertebeye kadar çakışırlar.
:::

## Yerel biçim

$K$'nin işareti, yüzeyin bir noktanın yakınında teğet düzleminin hangi tarafında kaldığını belirler. @fig:gcv-three-shapes içindeki resim üç durumu gösterir.

::: figure fig:gcv-three-shapes {fig=g3-gcv-three-shapes width=1.0}
Orijinde teğet düzlemi $z = 0$ olan üç grafik. Solda: $K = 1$ olan paraboloit $z = (x^2 + y^2)/2$ tek bir tarafta kalır. Ortada: $K = -1$ olan eyer $z = (x^2 - y^2)/2$ iki tarafta da yer alır. Sağda: $K = 0$ olan silindir $z = x^2/2$ düzleme bir doğru boyunca değer.
:::

::: theorem thm:gcv-local-shape (K'nin işareti ve teğet düzlem)
$\mathbf{p}$, $S$'nin bir noktası olsun ve $P = \mathbf{p} + T_{\mathbf{p}}S$, $\mathbf{p}$'deki teğet düzlem olsun.

1. $K(\mathbf{p}) > 0$ ise $\mathbf{p}$'nin $S$ içinde öyle bir $V$ komşuluğu vardır ki $V$'nin $\mathbf{p}$ dışındaki bütün noktaları $P$'nin kesin olarak tek bir tarafında kalır. $H(\mathbf{p}) > 0$ ise bu taraf $\mathbf{N}(\mathbf{p})$'nin gösterdiği taraftır, $H(\mathbf{p}) < 0$ ise öbür taraftır.
2. $K(\mathbf{p}) < 0$ ise $\mathbf{p}$'nin $S$ içindeki her komşuluğunda $P$'nin kesin olarak iki tarafında da noktalar vardır.
:::

::: proof
Koordinatları @prop:gmap-height içindeki gibi seçin: $\mathbf{p} = \mathbf{0}$, $T_{\mathbf{p}}S$ düzlemi $xy$ düzlemi ve $\mathbf{N}(\mathbf{p}) = (0, 0, 1)$ olsun. $\mathbf{p}$'nin yakınında yüzey, $h(0, 0) = 0$ ve $\nabla h(0, 0) = \mathbf{0}$ olan bir $z = h(x, y)$ grafiğidir. $(x, y, h(x, y))$ noktası, $h(x, y) > 0$ olduğunda $\mathbf{N}(\mathbf{p})$ tarafında kalır. @prop:gcv-graph ile $\operatorname{Hess} h(0, 0)$ Hesse matrisinin determinantı $K(\mathbf{p})$, izi $2H(\mathbf{p})$'dir.

$K(\mathbf{p}) > 0$ ise Hesse matrisinin iki özdeğeri de aynı işaretlidir ve bu işaret $H(\mathbf{p})$'nin işaretidir. Böylece $H(\mathbf{p}) > 0$ olduğunda Hesse matrisi pozitif tanımlıdır ve @thm:second-derivative-test-rn gereğince $h$'nin orijinde değeri $0$ olan kesin bir yerel minimumu vardır. O zaman orijinin yakınında, orijin dışında $h > 0$ olur. $H(\mathbf{p}) < 0$ olduğunda Hesse matrisi negatif tanımlıdır ve orijinin yakınında aynı şekilde $h < 0$ olur.

$K(\mathbf{p}) < 0$ ise özdeğerlerin işaretleri zıttır ve Hesse matrisi belirsizdir. @thm:second-derivative-test-rn teoreminin 3. maddesi gereğince, orijine istediğimiz kadar yakın noktalarda $h > 0$ olan doğrultular ve $h < 0$ olan doğrultular vardır.
:::

Teorem $K(\mathbf{p}) = 0$ iken hiçbir şey söylemez ve bütün durumlar ortaya çıkar. $z = x^4 + y^4$ yüzeyinin orijinde düzlemsel noktası vardır ve yüzey teğet düzleminin üstünde kalır. $z = y^2 + x^3$ yüzeyinin orada parabolik noktası vardır ve $x$ ekseni üzerinde iki işareti de alır. @fig:gmap-monkey içindeki $z = x^3 - 3xy^2$ maymun eyerinin düzlemsel bir noktası vardır ve altı sektörde iki işareti de alır. @fig:gcv-three-shapes içindeki silindir tek bir tarafta kalır ve teğet düzlemine bütün bir doğru boyunca değer.

$K > 0$ olan bir $S$ noktası eliptiktir ve onun yakınında $S$ bir kalot gibi görünür. Yani her noktasında $K > 0$ olan bir yüzey, küre gibi her noktada aynı yöne bükülür. Her noktasında $K < 0$ olan bir yüzey, her noktada bir eyerdir. Hiç kalot içermez, bu yüzden hiçbir noktada bir düzleme tek taraftan değemez.

::: check chk:gcv-graphs
1. $z = x^2 + xy + 2y^2$ grafiğinin orijindeki $K$ ve $H$ değerlerini bulun ve orijinin yakınında teğet düzleminin hangi tarafında kaldığına karar verin.
2. $(\pi/2, \pi/2)$ ve $(0, 0)$ noktalarının $h(x, y) = \sin x \sin y$ fonksiyonunun kritik noktaları olduğunu gösterin ve grafiğinin bu iki noktasında $K$'yi bulun.
:::
