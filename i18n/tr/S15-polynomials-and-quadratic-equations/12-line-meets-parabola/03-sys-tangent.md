---
title: "Teğet doğrular"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/03-sys-tangent.md
source_hash: "560bc830"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 2'de $y = 2x - 4$ doğrusu, $y = x^2 - 4x + 5$ parabolüyle tek bir noktada kesişti ve parabolü kesmedi. Parabole değdi. Düşey bir doğru da parabolle tek bir noktada kesişir, ama parabolü keser. Bu kısımda birinci türden doğruya bir ad veriyoruz ve bu türden bütün doğruları buluyoruz.

## Tanım

$y = ax^2 + bx + c$ parabolünün ekseni düşey bir doğrudur (@def:par-vertex). Eksene paralel doğrular düşey doğrulardır ve @prop:sys-vertical gereği her biri parabolle tek bir noktada kesişir. Bu doğruları saymıyoruz. @fig:sys-vertical, böyle bir doğruyu istediğimiz türden bir doğruyla karşılaştırıyor.

::: definition def:sys-tangent (Teğet)
$a \ne 0$ olsun. $y = ax^2 + bx + c$ parabolünün **teğet**i, düşey olmayan ve parabolle tek bir ortak noktası olan bir doğrudur. Ortak nokta değme noktasıdır ve doğrunun parabole bu noktada değdiğini söyleriz.
:::

@thm:sys-line-parabola gereği $y = mx + n$ doğrusu, ancak ve ancak birleşik denklem olan $ax^2 + (b - m)x + (c - n) = 0$ denkleminin diskriminantı 0 ise teğettir. O zaman kök bir çift katlı köktür (@def:qf-double-root) ve değme noktasının $x$ koordinatıdır.

::: figure fig:sys-vertical {fig=s15-sys-vertical width=1}
(a) $x = 1$ düşey doğrusu $y = x^2$ parabolüyle yalnızca $(1, 1)$ noktasında kesişir, ama parabolü keser: teğet değildir. (b) $y = 2x - 1$ doğrusu da parabolle yalnızca $(1, 1)$ noktasında kesişir. Parabol onun yukarısında kalır. Bu doğru, $(1, 1)$ noktasındaki teğettir.
:::

## y = x² parabolünün teğeti

::: proposition prop:sys-tangent-slope ($y = x^2$ parabolünün teğeti)
$t$ bir sayı olsun. $y = x^2$ parabolünün değme noktası $(t, t^2)$ olan tek bir teğeti vardır. Bu teğetin eğimi $2t$'dir ve denklemi şudur:
$$ y = 2tx - t^2. $$
:::

::: proof
$(t, t^2)$ noktasından geçen ve düşey olmayan bir doğrunun, bir $k$ eğimi için $y = k(x - t) + t^2$ denklemi vardır. Bu doğrunun $y = x^2$ ile ortak noktaları $x^2 = k(x - t) + t^2$ denkleminden, yani şu denklemden gelir:
$$ x^2 - t^2 - k(x - t) = 0, \qquad (x - t)(x + t - k) = 0. $$
Sıfır çarpım özelliği (@thm:zp-zero-product) gereği kökler $x = t$ ve $x = k - t$'dir. Doğrunun parabolle tek bir ortak noktası, iki kök eşit olduğunda, yani $k - t = t$ ya da $k = 2t$ olduğunda vardır. Başka her $k$ eğimi için doğrunun, $x = k - t$ olan ikinci bir ortak noktası olur. Demek ki $(t, t^2)$ noktasındaki tek teğetin eğimi $2t$'dir ve denklemi $y = 2t(x - t) + t^2 = 2tx - t^2$'dir.
:::

$2t$ eğimi $t$ ile birlikte büyür. $(0, 0)$ tepe noktasında teğet, yatay $y = 0$ doğrusudur. Sağda uzaklarda teğetler dik biçimde yükselir, solda ise dik biçimde alçalır (@fig:sys-tangents).

::: figure fig:sys-tangents {fig=s15-sys-tangents width=0.8}
$y = x^2$ parabolü ve $t = -1$, $0$, $1$ ve $2$ olan noktalardaki teğetleri. Eğimleri $-2$, $0$, $2$ ve $4$'tür. Her teğet $y$ ekseniyle $-t^2$ yüksekliğinde kesişir.
:::

$y = 2tx - t^2$ teğeti $y$ ekseniyle $(0, -t^2)$ noktasında kesişir. Değme noktası $x$ ekseninden ne kadar yukarıdaysa bu nokta da orijinden o kadar aşağıdadır. Böylece $(t, t^2)$ noktasındaki teğeti bir cetvelle çizebiliriz: değme noktasını $(0, -t^2)$ noktasıyla birleştirin. $t = 2$ için $(2, 4)$ ile $(0, -4)$ noktalarını birleştirin.

::: example ex:sys-tangent-at
$y = x^2$ parabolünün $(3, 9)$ noktasındaki teğetini bulun ve diskriminantla kontrol edin.

Burada $t = 3$ olduğundan teğet $y = 6x - 9$'dur. Kontrol: birleşik denklem $x^2 - 6x + 9 = 0$'dır ve $D = 36 - 36 = 0$'dır. Denklem $(x - 3)^2 = 0$ olur, yani tek ortak noktanın $x$ koordinatı 3'tür.
:::

## Her parabol

Aynı ispat her parabol için işe yarar. Parabolün teğetin hangi tarafında kaldığını da gösterir.

::: proposition prop:sys-tangent-general (Bir parabolün teğeti)
$a \ne 0$ olsun, $f(x) = ax^2 + bx + c$ olsun ve $t$ bir sayı olsun. $y = f(x)$ parabolünün değme noktası $(t, f(t))$ olan tek bir teğeti vardır. Eğimi $2at + b$'dir ve denklemi şudur:
$$ y = f(t) + (2at + b)(x - t). $$
Her $x$ için parabol ile bu teğet arasındaki yükseklik farkı şudur:
$$ f(x) - \big(f(t) + (2at + b)(x - t)\big) = a(x - t)^2. $$
:::

::: proof
$(t, f(t))$ noktasından geçen ve eğimi $k$ olan bir doğrunun denklemi $y = f(t) + k(x - t)$'dir. Parabol ile doğru arasındaki fark şudur:
$$ f(x) - f(t) - k(x - t) = a(x^2 - t^2) + b(x - t) - k(x - t) = (x - t)\big(a(x + t) + b - k\big). $$
Bu fark $x = t$ için ve $a(x + t) + b - k = 0$ olan $x$ için, yani $x = \frac{k - b}{a} - t$ için 0'dır. İki kök, ancak ve ancak $\frac{k - b}{a} = 2t$ olduğunda, yani $k = 2at + b$ olduğunda eşittir. Bu eğim için ikinci çarpan $a(x + t) + b - 2at - b = a(x - t)$ olur. Böylece fark $a(x - t)^2$'dir.
:::

$a > 0$ ise her $x \ne t$ için $a(x - t)^2 > 0$'dır. Yani yukarı açılan bir parabol her teğetinin yukarısında kalır ve teğete yalnızca değme noktasında değer. $a < 0$ ise parabol her teğetinin altında kalır. Bir teğet ile düşey bir doğru arasındaki fark budur: teğet parabolü kesmez.

$t = -\frac{b}{2a}$ olan tepe noktasında eğim $2at + b = 0$'dır. Demek ki tepe noktasındaki teğet, $y = x^2$ için gördüğümüz gibi yataydır.

::: example ex:sys-tangent-general
$y = x^2 - 4x + 5$ parabolünün $x = 3$ olan noktasındaki teğetini bulun.

Burada $a = 1$, $b = -4$ ve $f(3) = 9 - 12 + 5 = 2$'dir. Eğim $2 \cdot 1 \cdot 3 - 4 = 2$'dir. Teğet $y = 2 + 2(x - 3) = 2x - 4$'tür. Bu, @ex:sys-three-lines içindeki, parabole $(3, 2)$ noktasında değen doğrudur. Parabol ile bu doğru arasındaki yükseklik farkı $(x - 3)^2$'dir.
:::

## Verilen bir noktadan geçen teğetler

$y = x^2$ parabolünün altında kalan bir noktadan iki teğet çizebiliriz. Hangileri?

::: example ex:sys-from-point
$y = x^2$ parabolünün $(0, -1)$ noktasından geçen teğetlerini bulun.

Birinci yöntem. $(t, t^2)$ noktasındaki teğet $y = 2tx - t^2$'dir. Bu teğet $(0, -1)$ noktasından, $-1 = 2t \cdot 0 - t^2$ olduğunda, yani $t^2 = 1$ olduğunda geçer. Demek ki $t = 1$ ya da $t = -1$'dir. Teğetler $y = 2x - 1$ ve $y = -2x - 1$'dir ve değme noktaları $(1, 1)$ ile $(-1, 1)$'dir.

İkinci yöntem. $(0, -1)$ noktasından geçen ve düşey olmayan bir doğru $y = kx - 1$'dir. Birleşik denklem $x^2 - kx + 1 = 0$'dır. Doğru, $D = k^2 - 4 = 0$ olduğunda, yani $k = 2$ ya da $k = -2$ olduğunda teğettir. Aynı iki doğruyu buluruz (@fig:sys-from-point).
:::

::: figure fig:sys-from-point {fig=s15-sys-from-point width=0.8}
$(0, -1)$ noktasından $y = x^2$ parabolüne iki teğet gider. Parabole $(1, 1)$ ve $(-1, 1)$ noktalarında değerler ve eğimleri $2$ ile $-2$'dir.
:::

::: pitfall pit:sys-vertical-tangent (Tek bir ortak nokta yetmez)
$x = 2$ doğrusu $y = x^2$ parabolüyle yalnızca $(2, 4)$ noktasında kesişir. Yine de teğet değildir: düşeydir ve parabolü keser. Bir parabol için “tek bir ortak nokta”, teğeti yalnızca düşey olmayan doğrular için tanımlar. Başka eğriler için bu sözler teğeti vermez. $y = 3x - 2$ doğrusu $y = x^3$ grafiğine $(1, 1)$ noktasında değer ve grafikle $(-2, -8)$ noktasında yeniden kesişir. Sonraki ciltler böyle eğrilerin teğetini başka bir yolla tanımlar.
:::

::: check chk:sys-tangent
1. $y = x^2$ parabolünün $(-2, 4)$ noktasındaki teğetini bulun.
2. $y = 4x - 3$ doğrusu $y = x^2$ parabolünün bir teğeti midir? $y = 4x - 4$ doğrusu bir teğet midir?
3. $y = 2x^2 - x$ parabolünün $x = 1$ olan noktasındaki teğetini bulun.
4. $y = x^2$ parabolünün $(1, -8)$ noktasından geçen teğetlerini bulun.
:::
