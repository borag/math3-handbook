---
title: İki tür üçgen
source: content/G17-geometric-group-theory/04-hyperbolic-groups/01-hypg-opening.md
source_hash: "bcc6f0d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde köşeleri $(0, 0)$, $(n, 0)$ ve $(0, n)$ olan üçgeni alın. Uzun kenarın ortası olan $(\frac n2, \frac n2)$ noktasının diğer iki kenara uzaklığı $\frac n2$'dir. Bu uzaklık $n$ ile birlikte büyür.

Bir ağaçta iki nokta yalnız bir jeodezikle birleştirilir. Bir üçgenin üç kenarı bir üçayak oluşturur ve her kenar diğer ikisinin birleşimi içindedir. Uzaklık her zaman $0$'dır. Hiperbolik düzlemde uzaklık $0$ değildir, ama bütün üçgenler için ortak bir sınır vardır.

## İdeal üçgenler

$\mathbb{H}^2$ üst yarı düzlem olsun. $\mathbb{H}^2$'nin bir doğrusu, düşey bir yarı doğru ya da merkezi gerçek eksen üzerinde olan bir yarım çemberdir. $\mathbb{R} \cup \{\infty\}$ kümesinin herhangi iki farklı noktası yalnız bir doğrunun uçlarıdır. Bir ideal üçgen, $\mathbb{R} \cup \{\infty\}$ kümesinin üç farklı noktasından, yani köşelerinden, ve bunların arasındaki üç doğrudan, yani kenarlarından oluşur. Köşeler $\mathbb{H}^2$'nin noktaları değildir.

::: lemma lem:hypg-vertical (Düşey bir doğruya uzaklık)
$x + iy$ noktasının $\operatorname{Re} z = x_0$ doğrusuna uzaklığı olan $s$, $\sinh s = \frac{\lvert x - x_0 \rvert}{y}$ eşitliğini sağlar.
:::

::: proof
$h = \lvert x - x_0 \rvert$ olsun. @eq:qiso-half-plane gereğince $x_0 + it$ noktasına uzaklık olan $d$ şunu sağlar:
$$ \cosh d = 1 + \frac{h^2 + (t - y)^2}{2ty} = \frac{h^2 + y^2}{2ty} + \frac{t}{2y} \geq \frac{\sqrt{h^2 + y^2}}{y} , $$
eşitlik $t = \sqrt{h^2 + y^2}$ için geçerlidir. Buna göre $\cosh^2 s = 1 + \frac{h^2}{y^2}$ olur.
:::

::: proposition prop:hypg-plane (Hiperbolik düzlemde üçgenler)
$\mathbb{H}^2$ içindeki bir üçgenin köşeleri $\mathbb{H}^2$ içinde olsun ya da üçgen ideal olsun. Bir kenarın her noktasının diğer iki kenarın birleşimine uzaklığı en çok $\log(1 + \sqrt2) = 0.8814$'tür. İdeal üçgenler için daha küçük bir sabit mümkün değildir.
:::

::: proof
*İdeal üçgenler.* $z \mapsto -\frac{1}{z - a}$ ve $\lambda > 0$ olmak üzere $z \mapsto \lambda z + t$ dönüşümleri izometridir. Birincisi $a$ köşesini $\infty$'a taşır, ikincisi iki gerçek noktayı $-1$ ve $1$'e taşır. Bu yüzden köşeler $-1, 1, \infty$ olsun ve $p$, $-1$ ile $1$ arasındaki kenar üzerinde bulunsun. Bu kenar $\lvert z \rvert = 1$ yarım çemberidir ve $0 < \theta < \pi$ olmak üzere $p = e^{i\theta}$'dır. @lem:hypg-vertical gereğince $p$'nin iki düşey kenara uzaklıkları olan $s_1$ ve $s_2$ şunu sağlar:
$$ \sinh s_1 \sinh s_2 = \frac{1 - \cos\theta}{\sin\theta} \cdot \frac{1 + \cos\theta}{\sin\theta} = 1 . $$
Buna göre küçük olanı en çok $\sinh s = 1$ eşitliğini sağlayan $s$ sayısı kadardır, bu sayı da $\log(1 + \sqrt2)$'dir. $p = i$ için her ikisi de bu sayıya eşittir.

*Köşeler $\mathbb{H}^2$ içinde.* Üç köşe bir doğru üzerindeyse her kenar diğer ikisinin birleşimi içindedir. Bu yüzden $x, y, z$ bir doğru üzerinde olmasın ve $p$, $[x, y]$ kenarının bir iç noktası olsun. $p$'nin $0$ merkezinde olduğu disk modelini kullanın. $x$, $y$ ve $z$'den geçen yarıçaplar birim çemberin $x', y', z'$ noktalarında biter ve $x' = -y'$ olur. Birinci kısma göre $x'$'nden $z'$'ne giden doğru üzerindeki bir $q$ noktası için $d(p, q) \leq \log(1 + \sqrt2)$ olur ya da aynısı $x'$ yerine $y'$ ile geçerlidir. İki durum benzerdir. $x'$'nden $z'$'ne giden doğru diski iki parçaya ayırır ve $x$ ile $z$, $0$'ın bulunduğu parçadadır. $x$ ve $z$'den geçen doğru onunla en çok bir noktada kesişir, bu yüzden $[x, z]$, $0$'ın bulunduğu parçada kalır. $[x, z]$, $x$'ten geçen ve $z$'den geçen çaplarla yalnızca kendi uçlarında kesişir, bu yüzden $x'$ ve $z'$'ne giden yarıçapların arasındaki dilimde kalır. Buna göre $q$'dan geçen yarıçapı $0$ ile $q$ arasındaki bir $q'$ noktasında keser ve $d(p, q') \leq d(p, q)$ olur.
:::

::: example ex:hypg-ideal (Bir ideal üçgenin iç teğet çemberi)
Köşeler $-1, 1, \infty$ olsun (@fig:hypg-ideal). Merkezi $2i$ ve yarıçapı $1$ olan Öklid çemberi üç kenara $i$'de ve $\pm 1 + 2i$'de değer. Sanal ekseni $i$ ve $3i$'de keser, bu yüzden hiperbolik merkezi $i\sqrt3$ ve hiperbolik yarıçapı $\frac12 \log 3 = 0.5493$'tür. Üç değme noktasının birbirine uzaklığı $\operatorname{arcosh} \frac32 = 0.9624$'tür. $\operatorname{Re} z = 1$ kenarının $i$'ye en yakın noktası başka bir noktadır: $0.8814$ uzaklığındaki $1 + i\sqrt2$.
:::

::: figure fig:hypg-ideal {fig=g17-hypg-ideal width=1.0}
İç teğet çemberiyle birlikte bir ideal üçgen. (a) Yarı düzlemde, köşeleri $-1$, $1$ ve $\infty$. Renkli doğru parçaları $i$'yi diğer iki kenarın en yakın noktaları olan $\pm 1 + i\sqrt2$ ile birleştirir, uzaklık $0.8814$'tür. (b) Aynısı diskte.
:::

::: check chk:hypg-opening
1. $\cos\theta = \frac35$ olmak üzere $e^{i\theta}$ noktasının $\operatorname{Re} z = 1$ doğrusuna uzaklığı nedir?
2. Düzlemdeki bir üçgenin köşeleri $(0, 0)$, $(0.1, 0)$, $(0, 0.1)$'dir. Bir kenar diğer ikisinden en çok ne kadar uzaktır? Bu, büyük üçgenler hakkında neden hiçbir şey söylemez?
:::
