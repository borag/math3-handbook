---
title: Sayıları nokta olarak göstermek
source: content/S23-vectors-and-complex-numbers/07-complex-plane/01-numbers-as-points.md
source_hash: "1f20cd0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a + bi$ karmaşık sayısı, gerçek kısmı ve sanal kısmından oluşan $(a, b)$ ikilisiyle belirlenir (@rem:cx-pairs). Düzlemdeki bir nokta da bir gerçek sayı ikilisiyle, yani koordinatlarıyla belirlenir. Bu yüzden her karmaşık sayıyı bir nokta olarak çizebiliriz.

::: definition def:plane-complex-plane (Karmaşık düzlem)
$a + bi$ karmaşık sayısının $(a, b)$ noktası olduğu bir koordinat sistemi bulunan düzleme **karmaşık düzlem** denir. Bu düzlemde $x$ eksenine **gerçek eksen**, $y$ eksenine **sanal eksen** denir.
:::

::: lean def:plane-complex-plane
:::

Gerçek eksenin noktaları $a + 0i = a$ sayılarıdır, bu yüzden gerçek eksen önceki ciltlerdeki sayı doğrusudur. Sanal eksenin noktaları saf sanal sayılar olan $0 + bi = bi$ sayılarıdır. $0$ sayısı orijindir, $1$ sayısı $(1, 0)$ noktasıdır ve $i$ sayısı $(0, 1)$ noktasıdır (@fig:plane-points). Her karmaşık sayı bir noktadır ve her nokta bir karmaşık sayıdır. Bu yüzden $z$ karmaşık sayısının noktası için çoğu zaman “$z$ noktası” deriz.

::: figure fig:plane-points {fig=s23-plane-points width=0.62}
Karmaşık düzlem. $3 + 2i$ sayısı $(3, 2)$ noktasıdır: gerçek eksen boyunca 3 gidin, sonra 2 yukarı çıkın. $-1$ gerçek sayısı gerçek eksen üzerinde, $3i$ saf sanal sayısı sanal eksen üzerinde yer alır.
:::

@fig:cx-powers içindeki $1$, $i$, $-1$ ve $-i$ kuvvetleri, eksenlerin merkezi 0 ve yarıçapı 1 olan çemberle kesiştiği dört noktadır. $i$ ile her çarpma, bunlardan birini bu çemberin dörtte biri kadar ilerletir. Kısım 4, bunun her nokta için doğru olduğunu gösterir.

## Toplamlar vektörlerin toplamlarıdır

Her $z = a + bi$ karmaşık sayısı aynı zamanda $(a, b)$ vektörünü verir. Bu vektörün $0$ noktasından çıkan oku $z$ noktasında biter, bu yüzden bu vektör $z$ noktasının [[position-vector|yer vektörü]]dür. Şimdi karmaşık sayıların toplamını vektörlerin toplamıyla karşılaştırın:
$$ (a + bi) + (c + di) = (a + c) + (b + d)i, \qquad (a, b) + (c, d) = (a + c, b + d). $$
Toplamın kısımları, toplamın [[component|bileşenleri]]dir. Yani karmaşık sayıları toplamak için oklarını toplarız. [[parallelogram-rule|Paralelkenar kuralı]]na göre $z + w$ noktası, köşeleri $0$, $z$ ve $w$ olan paralelkenarın dördüncü köşesidir (@fig:plane-sum). Aynı biçimde, bir $t$ gerçek sayısı için $tz = ta + tbi$ sayısı vektörün $t(a, b)$ katıdır ve $-z$ sayısı [[opposite-vector|ters vektör]]dür.

Bölüm 2'deki “uç eksi başlangıç” kuralı (@thm:coord-arrow) artık şöyle okunur: $z$ noktasından $w$ noktasına giden ok, $w - z$ sayısının vektörüdür. Yani üçgen kuralının söylediği gibi $z + (w - z) = w$ olur.

::: figure fig:plane-sum {fig=s23-plane-sum width=0.85}
(a) $z = 3 + i$ ile $w = 1 + 2i$ sayılarının toplamı $z + w = 4 + 3i$ olur ve bu, paralelkenarın dördüncü köşesidir. (b) $z$'den $w$'ya giden ok, $w - z = -2 + i$ sayısının vektörüdür. 0'dan çizildiğinde $w - z$ noktasında biter.
:::

::: example ex:plane-parallelogram
$A = 1 + i$, $B = 4 + 2i$ ve $C = 5 + 5i$ noktaları bir $ABCD$ paralelkenarının üç köşesidir. $D$ noktasını bulun.

$ABCD$ paralelkenarında $A$'dan $B$'ye ve $D$'den $C$'ye giden oklar eşittir. Yani $B - A = C - D$ olur ve şunu buluruz:
$$ D = A + C - B = (1 + i) + (5 + 5i) - (4 + 2i) = 2 + 4i. $$
Kontrol edin: bir paralelkenarın köşegenleri birbirini ikiye böler ve gerçekten de $\frac{A + C}{2} = 3 + 3i = \frac{B + D}{2}$ olur.
:::

$z$'den $w$'ya giden doğru parçasının orta noktası, Bölüm 2'deki yer vektörlerinde olduğu gibi $\frac{z + w}{2}$ sayısıdır.

::: pitfall pit:plane-product (Çarpım, kısımlar ayrı ayrı çarpılarak hesaplanmaz)
Karmaşık sayıların toplamları vektörlerin toplamlarıdır. Ama $a + bi$ ile $c + di$ sayılarının çarpımı $(ac, bd)$ noktası değildir. Örneğin $(1 + i)(1 + i) = 2i$ olur, $1 + i$ değil. İki karmaşık sayının çarpımı yenidir: Bölüm 1 ile 3 arasındaki vektörlerin, yine düzlemin bir vektörü olan bir çarpımı yoktur. Çarpmanın noktalara ne yaptığını Kısım 4 ve Bölüm 8 gösterir.
:::

::: check chk:plane-points
1. $2 - 3i$, $-4$, $3i$ ve $-1 + i$ noktalarını çizin. Bunlardan hangileri bir eksen üzerindedir?
2. $z = 2 + i$ ve $w = -1 + 3i$ olsun. $z + w$, $w - z$ ve $3z$ sayılarını hesaplayın ve 0'dan çıkan oklar olarak çizin.
3. $0$, $1 + 2i$ ve $3 + i$ noktaları bir paralelkenarın üç köşesidir ve $0$ noktası dördüncü köşenin karşısındadır. Dördüncü köşeyi bulun.
:::
