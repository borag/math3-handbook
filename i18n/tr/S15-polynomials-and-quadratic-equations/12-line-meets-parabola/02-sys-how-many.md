---
title: "İki, bir ya da hiç nokta"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/02-sys-how-many.md
source_hash: "1c3a957f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Farklı iki doğru en fazla bir noktada kesişir. Bir doğru ile bir parabol, Kısım 1'deki gibi iki noktada kesişebilir. Tek bir noktada kesişebilirler mi, ya da hiç kesişmeyebilirler mi? Diskriminant bu soruyu çizim yapmadan cevaplar.

## Ortak noktaların sayısı

::: theorem thm:sys-line-parabola (Bir doğru ve bir parabol)
$a \ne 0$ olsun. $y = mx + n$ doğrusu ile $y = ax^2 + bx + c$ parabolünün ortak nokta sayısı,
$$ ax^2 + (b - m)x + (c - n) = 0 $$
denkleminin kök sayısı kadardır. Bu denklemin diskriminantı $D = (b - m)^2 - 4a(c - n)$ olsun. $D > 0$ ise iki ortak nokta vardır. $D = 0$ ise tek bir ortak nokta vardır. $D < 0$ ise ortak nokta yoktur.
:::

::: proof
Bir $(x, y)$ noktası, ancak ve ancak $y = mx + n$, $y = ax^2 + bx + c$ sistemini sağlıyorsa ortak noktadır. Kısım 1'deki yönteme göre çözümler, $x$ değeri $ax^2 + bx + c = mx + n$ denkleminin kökü olan $(x, mx + n)$ ikilileridir. Bu denklem $ax^2 + (b - m)x + (c - n) = 0$ denklemidir. Farklı kökler farklı noktalar verir, çünkü noktaların $x$ koordinatları farklıdır. Bu yüzden ortak nokta sayısı kök sayısına eşittir. $a \ne 0$ olduğundan denklem ikinci derecedendir ve @thm:qf-discriminant ile $D$'nin işaretinden kök sayısı bulunur.
:::

Birleşik denklemin baş katsayısı $a$'dır, yani parabolün baş katsayısıdır. Doğruda $x^2$ terimi yoktur. Bu yüzden birleşik denklem her zaman ikinci derecedendir ve en fazla iki kökü vardır. Bir doğru ile bir parabolün hiçbir zaman üç ortak noktası olmaz.

::: example ex:sys-three-lines
$y = x^2 - 4x + 5$ parabolünü ve $y = 2x - 3$, $y = 2x - 4$, $y = 2x - 5$ paralel doğrularını alın (@fig:sys-three-lines).

$y = 2x - 3$ için birleşik denklem $x^2 - 6x + 8 = 0$ olur. Burada $D = 36 - 32 = 4 > 0$ ve kökler 2 ile 4'tür. Ortak noktalar $(2, 1)$ ve $(4, 5)$'tir.

$y = 2x - 4$ için birleşik denklem $x^2 - 6x + 9 = 0$, yani $(x - 3)^2 = 0$ olur. Burada $D = 0$ ve tek ortak nokta $(3, 2)$'dir.

$y = 2x - 5$ için birleşik denklem $x^2 - 6x + 10 = 0$ olur. Burada $D = 36 - 40 < 0$ olduğundan doğru ile parabolün ortak noktası yoktur.
:::

::: figure fig:sys-three-lines {fig=s15-sys-three-lines width=0.8}
$y = x^2 - 4x + 5$ parabolü ve eğimi 2 olan üç paralel doğru. $y = 2x - 3$ doğrusu parabolü $(2, 1)$ ve $(4, 5)$ noktalarında keser. $y = 2x - 4$ doğrusu parabole $(3, 2)$ noktasında değer. $y = 2x - 5$ doğrusu parabolün altından geçer.
:::

Eğimi 2 olan bütün doğruları aynı anda inceleyebiliriz. $y = 2x + n$ doğrusu için birleşik denklem $x^2 - 6x + (5 - n) = 0$ olur. İndirgenmiş diskriminantı $D' = 9 - (5 - n) = n + 4$'tür. Buna göre doğru, parabolle $n > -4$ iken iki noktada, $n = -4$ iken tek bir noktada kesişir, $n < -4$ iken hiç kesişmez. Doğruyu yukarı öteledikçe ortak nokta sayısı 0'dan 1'e, 1'den 2'ye çıkar.

::: example ex:sys-lines-origin
Orijinden geçen hangi doğrular $y = x^2 + 1$ parabolüyle kesişir?

Orijinden geçen ve düşey olmayan bir doğrunun denklemi $y = kx$'tir. Birleşik denklem $x^2 - kx + 1 = 0$ olur ve $D = k^2 - 4$'tür. Bu yüzden $y = kx$ doğrusu, $k^2 > 4$ iken, yani $k > 2$ ya da $k < -2$ iken parabolle iki noktada kesişir. $k = 2$ ya da $k = -2$ iken tek bir noktada kesişir. $-2 < k < 2$ için ortak nokta yoktur. $x = 0$ düşey doğrusu parabolle $(0, 1)$ noktasında kesişir (@fig:sys-lines-origin).
:::

::: figure fig:sys-lines-origin {fig=s15-sys-lines-origin width=0.8}
$y = x^2 + 1$ parabolü ve orijinden geçen üç doğru. $y = x$ doğrusu parabolle kesişmez. $y = 2x$ doğrusu parabole $(1, 2)$ noktasında değer. $y = 3x$ doğrusu parabolü iki noktada keser.
:::

$k = 2$ için birleşik denklem $x^2 - 2x + 1 = (x - 1)^2 = 0$ olur. Tek ortak nokta $(1, 2)$'dir. $k = -2$ için bu nokta $(-1, 2)$'dir.

## Düşey doğrular

Teorem, $y = mx + n$ doğrularını ele alır. $x = p$ düşey doğrusunun böyle bir denklemi yoktur ve onu ayrı inceleriz. $y = ax^2 + bx + c$ parabolünde $x = p$ olan tek bir nokta vardır: $(p, ap^2 + bp + c)$ noktası. Bu yüzden her düşey doğru parabolle tek bir noktada kesişir.

::: proposition prop:sys-vertical (Düşey doğrular)
Her $x = p$ düşey doğrusu, $y = ax^2 + bx + c$ parabolüyle tek bir noktada kesişir. Bu nokta $(p, ap^2 + bp + c)$ noktasıdır.
:::

Bir çizimde, $y = x^2$ parabolünü kesen düşey bir doğru, parabolün altından yukarısına geçer. Parabolü keser. $y = 0$ doğrusu da $y = x^2$ parabolüyle tepe noktasında tek bir noktada kesişir ama parabolü kesmez: parabol onun bir yanında kalır. Kısım 3, bu iki türlü tek noktayı birbirinden ayırır.

::: pitfall pit:sys-which-discriminant (Yanlış denklemin diskriminantı)
Bir öğrenci, $y = 2x - 5$ doğrusunun $y = x^2 - 4x + 5$ parabolüyle kesişip kesişmediğine karar vermek için $x^2 - 4x + 5$ denkleminin diskriminantını hesaplar: $16 - 20 < 0$. Öğrenci ortak nokta olmadığı sonucuna varır. Sonuç tesadüfen doğrudur ama gerekçe yanlıştır. Bu diskriminant yalnızca parabolün $x$ ekseniyle kesişmediğini söyler. Aynı gerekçeyle öğrenci, $y = 2x - 3$ doğrusunun da parabolle kesişmediğini söylerdi. Oysa bu doğru parabolle iki noktada kesişir. Birleşik denklem $ax^2 + (b - m)x + (c - n) = 0$ denkleminin diskriminantını kullanın.
:::

::: check chk:sys-how-many
1. $y = x^2 - 3x + 4$ parabolü ile şu doğruların kaç ortak noktası vardır: (a) $y = x$ (b) $y = 2x - 2$ (c) $y = -x + 2$?
2. Hangi $n$ sayıları için $y = n$ doğrusu $y = x^2 - 6x + 11$ parabolüyle iki noktada kesişir?
3. $y = -2x$ doğrusu ile $y = x^2 + 1$ parabolünün tek bir ortak noktası olduğunu gösterin ve bu noktayı bulun.
4. Bir doğru ile bir parabolün tam olarak üç ortak noktası olabilir mi? Açıklayın.
:::
