---
title: "İki parabol"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/05-sys-two-parabolas.md
source_hash: "8888adeb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = f(x)$ ve $y = g(x)$ parabolleri, $f(x) = g(x)$ olduğu yerde buluşur. Denklemleri çıkarırız ve $x$ cinsinden tek bir denklem elde ederiz. Bu denklemin derecesi 2, 1 ya da 0 olabilir ve her durum ortaya çıkabilir.

## Denklemleri çıkarın

::: example ex:sys-parabolas-two
$y = x^2 - 2x$ ve $y = -x^2 + 4x - 4$ parabollerinin ortak noktalarını bulun.

Bir ortak noktada $x^2 - 2x = -x^2 + 4x - 4$ olur, yani $2x^2 - 6x + 4 = 0$ ya da $x^2 - 3x + 2 = 0$. Buradan $(x - 1)(x - 2) = 0$ ve $x = 1$ ya da $x = 2$ bulunur. Birinci denklem $y = -1$ ve $y = 0$ verir. Ortak noktalar $(1, -1)$ ve $(2, 0)$ noktalarıdır (@fig:sys-two-parabolas).

İkinci denklemde kontrol edin: $-1 + 4 - 4 = -1$ ve $-4 + 8 - 4 = 0$.
:::

::: example ex:sys-parabolas-one
$y = x^2 + 2x$ ve $y = x^2 - 4x + 6$ parabollerinin ortak noktalarını bulun.

$x^2 + 2x = x^2 - 4x + 6$ denklemi $6x = 6$ olur, çünkü $x^2$ terimleri birbirini götürür. Böylece $x = 1$ ve $y = 1 + 2 = 3$ bulunur. Parabollerin tek bir ortak noktası vardır: $(1, 3)$.
:::

@ex:sys-parabolas-one örneğinde parabollerin baş katsayısı aynıdır ve 1'dir. @prop:par-vertex-form uyarınca iki parabol de $y = x^2$ parabolünün ötelenmiş hâlidir, bu yüzden şekilleri aynıdır. Birbirini keserler, birbirine değmezler: $(1, 3)$ noktasında birinci parabolün teğetinin eğimi $2 + 2 = 4$, ikincinin eğimi $2 - 4 = -2$'dir.

::: figure fig:sys-two-parabolas {fig=s15-sys-two-parabolas width=1}
(a) $y = x^2 - 2x$ ve $y = -x^2 + 4x - 4$ parabolleri zıt yönlere açılır ve $(1, -1)$ ile $(2, 0)$ noktalarında buluşur. (b) $y = x^2 + 2x$ ve $y = x^2 - 4x + 6$ parabollerinin şekilleri aynıdır ve bu paraboller $(1, 3)$ noktasında bir kez buluşur.
:::

::: example ex:sys-parabolas-symmetric
$y = x^2$ ve $y = 4 - x^2$ parabollerinin ortak noktalarını bulun.

Burada $x^2 = 4 - x^2$ olur, yani $x^2 = 2$ ve $x = \sqrt2$ ya da $x = -\sqrt2$. İki durumda da $y = 2$ çıkar. Ortak noktalar $\left(\sqrt2, 2\right)$ ve $\left(-\sqrt2, 2\right)$ noktalarıdır. İki parabolün de simetri ekseni $y$ eksenidir, bu yüzden ortak noktalar bu eksene göre simetriktir.
:::

## En çok iki ortak nokta

::: proposition prop:sys-two-parabolas (İki parabol)
$y = a_1 x^2 + b_1 x + c_1$ ve $y = a_2 x^2 + b_2 x + c_2$, $(a_1, b_1, c_1) \ne (a_2, b_2, c_2)$ olan iki parabol olsun. O zaman bu parabollerin en çok iki ortak noktası vardır.
:::

::: proof
Ortak noktaların $x$ koordinatları
$$ (a_1 - a_2)x^2 + (b_1 - b_2)x + (c_1 - c_2) = 0, $$
denklemini sağlar ve böyle her $x$ tek bir nokta verir. $A = a_1 - a_2$, $B = b_1 - b_2$ ve $C = c_1 - c_2$ olsun. Bu üç sayının üçü birden 0 değildir. $A \ne 0$ ise denklem ikinci derecedendir ve en çok iki kökü vardır (@prop:zp-at-most-two). $A = 0$ ve $B \ne 0$ ise $Bx + C = 0$ denkleminin tek bir kökü vardır. $A = B = 0$ ise $C \ne 0$ olur ve $C = 0$ denkleminin kökü yoktur. Her durumda en çok iki kök vardır.
:::

İspat daha fazlasını verir. Parabollerin baş katsayıları aynı, $x$'in katsayıları farklıysa paraboller tek bir noktada buluşur. Yalnızca sabit terimleri farklıysa biri diğerinin yukarı ya da aşağı ötelenmiş hâlidir ve buluşmazlar.

Bölüm 9'da, $x$ koordinatları farklı üç nokta tek bir $ax^2 + bx + c$ fonksiyonunu belirliyordu (@prop:par-three-points). Bu önerme o sonucun bir kısmını yeniden verir: üç ortak noktası olan iki parabol aynı paraboldür.

## İki grafik nerede birbirine değer?

İki parabol, bir parabol ile teğeti gibi, birbirine değebilir. O zaman ortak noktalarının denkleminin çift katlı bir kökü vardır.

::: example ex:sys-parabolas-touch
$n$ hangi sayılar olduğunda $y = x^2$ ve $y = -x^2 + 4x + n$ parabollerinin tek bir ortak noktası vardır?

Denklem $x^2 = -x^2 + 4x + n$, yani $2x^2 - 4x - n = 0$ olur. İndirgenmiş diskriminantı $D' = 4 + 2n$'dir. Tam olarak bir ortak nokta $D' = 0$ olduğunda, yani $n = -2$ için vardır. O zaman çift katlı kök $x = 1$ ve ortak nokta $(1, 1)$ olur.

Bu noktada iki parabolün teğeti aynıdır. $y = x^2$ parabolünün $(1, 1)$ noktasındaki teğeti $y = 2x - 1$'dir. $y = -x^2 + 4x - 2$ parabolünün teğetinin eğimi $-2 + 4 = 2$'dir ve teğet $(1, 1)$ noktasından geçer, bu yüzden o da $y = 2x - 1$'dir. Birinci parabol bu doğrunun üstünde, ikincisi altında kalır.
:::

## İki eğrili bir problem

::: example ex:sys-bridge
Bir köprü çiziminde bir kablo $y = 0.02x^2 + 2$ boyunca sarkıyor, bir kemer de $y = -0.03x^2 + 12$ eğrisini izliyor. Burada $x$ ve $y$ metre cinsindendir ve $x = 0$ köprünün ortasıdır. Ortada kemerin yüksekliği 12 m, kablonun yüksekliği 2 m'dir. Kemer kabloyla nerede buluşur?

$0.02x^2 + 2 = -0.03x^2 + 12$ denklemi $0.05x^2 = 10$ verir, yani $x^2 = 200$ ve $x = \pm 10\sqrt2 \approx \pm 14.1$. Oradaki yükseklik $0.02 \cdot 200 + 2 = 6$'dır. Böylece kemer kabloyla $\left(\pm 10\sqrt2, 6\right)$ noktalarında buluşur, yani ortanın iki yanında yaklaşık 14.1 m uzakta.
:::

::: check chk:sys-two-parabolas
1. $y = x^2 - 3$ ve $y = 2x^2 - 7$ parabollerinin ortak noktalarını bulun.
2. $y = x^2 + 4x$ ve $y = x^2 + 2x + 6$ parabollerinin ortak noktalarını bulun.
3. $y = x^2 + 1$ ve $y = x^2 - 1$ parabollerinin ortak noktası olmadığını gösterin.
4. $n$ hangi sayılar olduğunda $y = x^2$ ve $y = -x^2 + n$ parabollerinin iki ortak noktası vardır?
:::
