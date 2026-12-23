---
title: Genel teorem
source: content/N2-multivariable-calculus/13-green/04-green-general.md
source_hash: "75d0ea63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problemde önce kapalı bir eğri gelir ve onun çevrelediği bölge hakkında soru sorarız. Bunun için eğrinin kendisini kesmemesi gerekir.

::: definition def:simple-closed-curve (Basit kapalı eğri)
$\boldsymbol{\gamma}(a) = \boldsymbol{\gamma}(b)$ olan ve $[a, b)$ üzerinde birebir olan bir $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$ eğrisine **basit kapalı eğri** (simple closed curve) denir.
:::

::: lean def:simple-closed-curve
:::

Çember, dikdörtgenin sınırı ve dışbükey bir çokgenin sınırı basit kapalı eğrilerdir. Sekiz şekli kapalı bir eğridir ama basit değildir, çünkü merkezinden iki kez geçer.

Basit kapalı bir eğrinin düzlemi bir içe ve bir dışa ayırdığı açık görünür. Genel bir sürekli eğri için bu zor bir teoremdir.

::: theorem thm:jordan-curve (Jordan eğri teoremi) {lean="none: Mathlib has no Jordan curve theorem"}
$C$, $\mathbb{R}^2$ içinde basit kapalı bir eğrinin izi olsun. O zaman $\mathbb{R}^2 \setminus C$, yol bağlantılı olan iki ayrık açık kümenin birleşimidir: $C$'nin sınırlı olan [iç]{.idx}i ve $C$'nin sınırlı olmayan [dış]{.idx}ı. $C$ eğrisi bunların her birinin sınırıdır.
:::

Biz **Jordan eğri teoremi**ni (Jordan curve theorem) ispatlamıyoruz.

Green teoreminin genel biçiminde $D$ bölgesi, bir eğrinin içi ile eğrinin birleşimidir ve $\partial D$, $D$ solunda kalacak biçimde dolaşılan eğridir. Buna denk olarak, $\partial D$'nin içteki her noktanın etrafındaki dolanım sayısı $+1$'dir (@def:winding-number). Bir bölgenin delikleri de olabilir ve her delik başka bir basit kapalı eğrinin içidir.

::: theorem thm:green-general (Green teoremi) {lean="none: the proof needs the Jordan curve theorem and Green's theorem for an elementary region, which this library has not stated yet"}
$C_0, C_1, \dots, C_k$, birbiriyle kesişmeyen parçalı $C^1$ basit kapalı eğriler olsun. $C_1, \dots, C_k$ eğrileri $C_0$'ın içinde olsun ve $i \ge 1$ olan her $C_i$, $j \ge 1$ olan diğer $C_j$ eğrilerinin dışında kalsın. $D$, $C_0$ üzerinde ya da içinde olan ve $i \ge 1$ olan hiçbir $C_i$'nin içinde olmayan noktaların kümesi olsun. $\mathbf{F} = (P, Q)$, $D$'yi içeren bir açık küme üzerinde $C^1$ sınıfından olsun. O zaman şu eşitlik sağlanır:
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA , $$
burada $\partial D$, saat yönünün tersine dolaşılan $C_0$ ile saat yönünde dolaşılan $C_1, \dots, C_k$ eğrilerinden oluşur.
:::

$D$ sonlu sayıda temel bölgeye kesilebiliyorsa teorem, @prop:green-pieces ile verilen önermedir. Genel ispat, @fig:green-circulation-cells içindeki resimde olduğu gibi $D$'yi bir ızgaranın küçük karelerinin birleşimleriyle yaklaşık olarak ifade eder ve sınır eğrisi yakınındaki hatayı denetler. Biz bunu vermiyoruz.

## Açı alanı

Teorem, delikler hariç $D$'nin tamamında $C^1$ sınıfından bir alan ister. Bölüm 12'deki açı alanı, bu koşul sağlanmadığında ne olduğunu gösterir. Bu alan şudur:
$$ \mathbf{A}(x, y) = \Big( \frac{-y}{x^2 + y^2}, \ \frac{x}{x^2 + y^2} \Big) \quad \text{şu küme üzerinde: } \mathbb{R}^2 \setminus \{ \mathbf{0} \} . $$ {#eq:green-angle-field}
Kısa bir hesap şunu verir:
$$ \frac{\partial}{\partial x} \frac{x}{x^2 + y^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2} = \frac{\partial}{\partial y} \frac{-y}{x^2 + y^2} , $$
yani $\operatorname{curl} \mathbf{A} = 0$ olur. Yarıçapı $r$ olan $C_r$ çemberi üzerinde, saat yönünün tersine $(r\cos t, r\sin t)$ olarak dolaşıldığında $\mathbf{A} \cdot d\mathbf{r} = (\sin^2 t + \cos^2 t) \, dt$ elde ederiz, dolayısıyla $\int_{C_r} \mathbf{A} \cdot d\mathbf{r} = 2\pi$ olur. Bu, disk için Green teoremiyle çelişmez, çünkü $\mathbf{A}$ merkezde tanımlı değildir. $\mathbf{A}$'nın bir gradyan alanı olmamasının nedeni budur (@prop:angle-form-not-exact).

::: proposition prop:green-angle-field (Açı alanının eğrisel integralleri) {lean="none: the proof needs Green's theorem in general and the Jordan curve theorem, which this library has not stated yet"}
$C$, orijinden geçmeyen ve saat yönünün tersine dolaşılan parçalı $C^1$ basit kapalı bir eğri olsun. O zaman orijin $C$'nin dışındaysa $\int_C \mathbf{A} \cdot d\mathbf{r} = 0$, orijin $C$'nin içindeyse $\int_C \mathbf{A} \cdot d\mathbf{r} = 2\pi$ olur.
:::

::: proof
Orijin $C$'nin dışındaysa $\mathbf{A}$, $C$'yi ve içini kapsayan bir açık küme üzerinde $C^1$ sınıfındandır. @thm:green-general gereğince eğrisel integral, $\operatorname{curl} \mathbf{A} = 0$ fonksiyonunun çift katlı integralidir, yani 0'dır.

Orijin $C$'nin içindeyse, $C$'nin içi bir açık küme olduğundan orijin merkezli, yarıçapı bir $r > 0$ olan kapalı bir disk içerir. $D$, $C$ üzerinde ya da içinde olan ve $C_{r/2}$'nin içinde olmayan noktaların kümesi olsun. Bu, @fig:green-hole içindeki resimde görülen tek delikli bölgedir ve $\mathbf{A}$ onu kapsayan bir açık küme üzerinde $C^1$ sınıfındandır. İç çember saat yönünde dolaşılmak üzere @thm:green-general gereğince şunu buluruz:
$$ \int_C \mathbf{A} \cdot d\mathbf{r} - \int_{C_{r/2}} \mathbf{A} \cdot d\mathbf{r} = \iint_D 0 \, dA = 0 . $$
Böylece $\int_C \mathbf{A} \cdot d\mathbf{r} = \int_{C_{r/2}} \mathbf{A} \cdot d\mathbf{r} = 2\pi$ olur.
:::

::: figure fig:green-hole {fig=n2-green-hole width=0.6}
Orijin etrafında, saat yönünün tersine dolaşılan basit kapalı bir $C$ eğrisi ve orijin etrafında, saat yönünde dolaşılan küçük bir çember. Aralarındaki boyalı bölge, açı alanının tanımlı olmadığı hiçbir nokta içermez ve skaler rotasyoneli orada 0'dır. Bu yüzden açı alanının her iki eğri üzerindeki eğrisel integralleri, ikisi de saat yönünün tersine dolaşıldığında, eşittir.
:::

::: remark rem:green-simply-connected (Sıfır rotasyonel ve korunumlu alanlar)
$\mathbf{F}$, bir $U$ açık kümesi üzerinde $C^1$ sınıfından olsun ve $\operatorname{curl} \mathbf{F} = 0$ olsun. $U$, kendi içindeki her basit kapalı eğrinin içini kapsıyorsa Green teoremi, $U$ içindeki her parçalı $C^1$ basit kapalı $C$ eğrisi için $\int_C \mathbf{F} \cdot d\mathbf{r} = 0$ verir. Buradan $\mathbf{F}$'nin bir gradyan alanı olduğu gösterilebilir. Orijini çıkarılmış düzlem bu koşulu sağlamaz ve açı alanı, sonucun da orada bozulduğunu gösterir. Topolojide bu deliksiz açık kümeler, her kapalı eğrinin bir noktaya büzülebildiği kümelerdir.
:::

::: check chk:green-general
1. $C$, $[1, 3] \times [-1, 1]$ karesinin sınırı olsun ve saat yönünün tersine dolaşılsın. $\int_C \mathbf{A} \cdot d\mathbf{r}$ kaçtır? $[-1, 1]^2$ karesinin sınırı için kaçtır?
2. $C$, saat yönünde dolaşılan $x^2/9 + y^2 = 1$ elipsi olsun. $\int_C \mathbf{A} \cdot d\mathbf{r}$ kaçtır?
:::
