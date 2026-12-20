---
title: Öteleme
source: content/S12-geometry-and-transformations/04-slides-flips-turns/02-mov-slides.md
source_hash: "7e780cd5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir öteleme bütün sayfayı dönmeden, bir doğru boyunca kaydırır. Her nokta aynı uzaklık kadar aynı yönde gider. @fig:mov-slide-arrows içinde bir bayrağın $A$, $B$, $C$ köşeleri ve bayrağın dışındaki bir $P$ noktası dört ok boyunca hareket ediyor. Dört ok, tek bir okun kopyalarıdır: aynı uzunluktadırlar, paraleldirler ve aynı yöne bakarlar.

::: figure fig:mov-slide-arrows {fig=s12-mov-slide-arrows width=0.7}
$(3, 1)$ okuyla bir öteleme. $A$, $B$, $C$ ve $P$ noktalarından görüntülerine giden oklar eşit ve paraleldir. Bayrak dönmez.
:::

## Ötelemenin kuralı

Koordinat düzleminde oku iki sayıyla anlatırız: ne kadar sağa ve ne kadar yukarı gittiğiyle.

::: definition def:mov-slide (Öteleme)
$a$ ve $b$ iki sayı olsun. $(a, b)$ ile **öteleme** şu harekettir:
$$
(x, y) \mapsto (x + a, \; y + b).
$$
Her nokta $a$ birim sağa ve $b$ birim yukarı gider. Ötelemeye günlük dilde kaydırma da denir.
:::

Negatif bir sayı ters yöne götürür: $a = -2$ 2 birim sola, $b = -3$ ise 3 birim aşağı götürür. $(0, 0)$ ile öteleme hiçbir noktayı oynatmaz. Her noktayı bulunduğu yerde bırakan harekettir.

::: example ex:mov-slide-triangle (Koordinat düzleminde bir üçgen)
Köşeleri $A(1, 2)$, $B(4, 2)$ ve $C(1, 4)$ olan üçgeni $(4, -3)$ ile öteleyin.

Adım 1. Her birinci koordinata 4, her ikinci koordinata $-3$ ekleyin.

Adım 2. $A' = (1 + 4, \; 2 - 3) = (5, -1)$.

Adım 3. $B' = (4 + 4, \; 2 - 3) = (8, -1)$ ve $C' = (1 + 4, \; 4 - 3) = (5, 1)$.

@fig:mov-slide-grid üçgeni ve görüntüsünü gösteriyor. $A$'dan $A'$'ya giden ok 4 birim sağa ve 3 birim aşağı gider.
:::

::: figure fig:mov-slide-grid {fig=s12-mov-slide-grid width=0.75}
$(4, -3)$ ile öteleme, $A(1, 2)$, $B(4, 2)$, $C(1, 4)$ üçgenini $A'(5, -1)$, $B'(8, -1)$, $C'(5, 1)$ üçgenine götürür. Görüntü aynı biçime ve aynı büyüklüğe sahiptir ve aynı yöne bakar.
:::

Kural geriye doğru da işler. Bir noktayı ve görüntüsünü biliyorsanız ötelemeyi bulabilirsiniz. $(2, 7)$ noktası, $(-1 - 2, \; 9 - 7) = (-3, 2)$ ile ötelemede $(-1, 9)$ noktasına gider. Görüntünün koordinatlarından noktanın koordinatlarını çıkarın.

## Öteleme uzunlukları korur

Öteleme, temel bilgiye göre bir izometridir. Koordinatlarla nedenini de görebiliriz. $P(x_1, y_1)$ ve $Q(x_2, y_2)$ noktalarını alın. $P$'den $Q$'ya gitmek için $x_2 - x_1$ kadar sağa ve $y_2 - y_1$ kadar yukarı gidersiniz. $(a, b)$ ile ötelemeden sonra, $P'$'den $Q'$'ya gitmek için
$$
(x_2 + a) - (x_1 + a) = x_2 - x_1 \quad \text{kadar sağa, ve} \quad (y_2 + b) - (y_1 + b) = y_2 - y_1 \quad \text{kadar yukarı gidersiniz}.
$$
$P'$'den $Q'$'ya yürüyüş, $P$'den $Q$'ya yürüyüşün aynısıdır. Yalnızca başlangıç noktası yenidir. Bu yüzden $P'Q'$ doğru parçası, $PQ$ ile aynı uzunluğa ve aynı yöne sahiptir. Özellikle, bir öteleme her doğruyu kendisine paralel bir doğruya ya da kendisine götürür.

## İki öteleme

$(4, 0)$ ile, sonra $(-1, 3)$ ile öteleseniz ne olur? İlk öteleme $(x, y)$ noktasını $(x + 4, y)$ noktasına götürür. İkincisi bu noktayı $(x + 4 - 1, \; y + 0 + 3) = (x + 3, y + 3)$ noktasına götürür. @fig:mov-two-slides okları uç uca gösteriyor.

::: figure fig:mov-two-slides {fig=s12-mov-two-slides width=0.65}
$(4, 0)$ ile bir öteleme ve ardından $(-1, 3)$ ile bir öteleme, bayrağı $(3, 3)$ ile tek bir ötelemenin götürdüğü yere götürür.
:::

::: proposition prop:mov-two-slides (İki öteleme tek bir öteleme verir)
$(a, b)$ ile öteleme ve ardından $(c, d)$ ile öteleme, $(a + c, \; b + d)$ ile ötelemeyi verir. Özellikle, $(-a, -b)$ ile öteleme, $(a, b)$ ile ötelemeyi geri alır.
:::

::: proof
İlk öteleme $(x, y)$ noktasını $(x + a, y + b)$ noktasına götürür. İkinci öteleme bu noktayı $\bigl((x + a) + c, \; (y + b) + d\bigr) = \bigl(x + (a + c), \; y + (b + d)\bigr)$ noktasına götürür. Bu, $(a + c, b + d)$ ile ötelemenin kuralıdır. $c = -a$ ve $d = -b$ için $(0, 0)$ ile ötelemeyi buluruz ve bu, her noktayı bulunduğu yerde bırakır.
:::

::: pitfall pit:mov-slide-order (Önce sağa, sonra yukarı)
Bir öğrenci $(2, 5)$ noktasını $(3, -2)$ ile öteliyor ve $(0, 8)$ yazıyor. Öğrenci ikinci koordinata $3$, birinci koordinata $-2$ eklemiş. Ötelemenin birinci sayısı $x$ ile, yani yatay yönle; ikinci sayısı $y$ ile, yani dikey yönle ilgilidir. Görüntü $(2 + 3, \; 5 - 2) = (5, 3)$ noktasıdır.
:::

::: check chk:mov-slides
1. $(-3, 4)$ noktasını $(5, -6)$ ile öteleyin.
2. Bir öteleme $(1, 1)$ noktasını $(-2, 5)$ noktasına götürüyor. Bu hangi ötelemedir? $(0, 0)$ noktasını nereye götürür?
3. $(7, -2)$ ile ötelemeyi hangi öteleme geri alır?
4. $(2, 1)$ ile bir öteleme, ardından $(-5, 3)$ ile bir öteleme yapılıyor. Hangi tek öteleme aynı sonucu verir?
:::
