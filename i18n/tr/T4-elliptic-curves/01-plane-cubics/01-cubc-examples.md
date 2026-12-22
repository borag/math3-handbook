---
title: Rasyonel noktalardan geçen doğrular
source: content/T4-elliptic-curves/01-plane-cubics/01-cubc-examples.md
source_hash: "89aa4856"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

T1 bir koniğin bütün rasyonel noktalarını, onlardan birinden geçen doğrularla buldu. Bir kübik üzerinde ise her doğru yalnızca bir yeni nokta verir.

## Konikler

$x^2 + y^2 = 1$ çemberinin $(-1, 0)$ rasyonel noktası vardır. Bu noktadan geçen ve eğimi $t$ olan doğru $y = t(x + 1)$ doğrusudur. Yerine koyunca şunu elde ederiz:
$$ x^2 + t^2(x + 1)^2 - 1 = (x + 1)\bigl( (1 + t^2)x - (1 - t^2) \bigr) = 0 . $$
Öbür kök $x = (1 - t^2)/(1 + t^2)$, $t$ rasyonel olduğunda rasyoneldir. $(-1, 0)$ noktasından bir rasyonel noktaya giden doğrunun eğimi de rasyoneldir (@fig:cubc-conic-line). T1 bunu, rasyonel noktası olan ve bir doğru çifti olmayan her konik için ispatladı (@prop:dio-conic-line).

::: figure fig:cubc-conic-line {fig=t4-cubc-conic-line width=0.6}
$(-1, 0)$ noktasından geçen ve eğimleri $t = 1/3$, $1/2$, $2$ ve $-1/2$ olan doğrular, $x^2 + y^2 = 1$ çemberini yeniden $(4/5, 3/5)$, $(3/5, 4/5)$, $(-3/5, 4/5)$ ve $(3/5, -4/5)$ noktalarında keser. Her rasyonel eğim bir rasyonel nokta verir ve $(-1, 0)$ dışındaki her rasyonel nokta tek bir eğimden gelir.
:::

## Kübikler

Şimdi $a$, $b$, $c$ rasyonel olmak üzere $y^2 = x^3 + ax^2 + bx + c$ kübiğini alalım. $y = mx + k$ doğrusu eğriyi şu denklemin köklerinde keser:
$$ x^3 + ax^2 + bx + c - (mx + k)^2 = x^3 + (a - m^2)x^2 + (b - 2mk)x + (c - k^2) = 0 . $$
Köklerin toplamı $m^2 - a$ olur. Bu yüzden $m$, $k$ ve iki kök rasyonel ise üçüncü kök de rasyoneldir. Artık tek bir rasyonel nokta yetmez: ikinci bir noktaya ve kirişe ya da bir noktadaki teğete ihtiyacımız var; teğet çift katlı bir kök verir.

::: example ex:cubc-chord-e4 (Dördüncü eğri üzerinde kirişler)
$y^2 + y = x^3 - x$ eğrisi $(0, 0)$ ve $(1, 0)$ noktalarını içerir. $y = 0$ doğrusu üzerinde denklem $x(x - 1)(x + 1) = 0$ olur, dolayısıyla $(-1, 0)$ eğri üzerindedir. $(1, 0)$ ve $(0, -1)$ noktalarından geçen $y = x - 1$ doğrusu $x^2(x - 1) = 0$ verir, yani doğru $(0, -1)$ noktasında teğettir.
:::

::: proposition prop:cubc-fermat-tangent (Bachet'nin teğeti)
$y^2 = x^3 - 2$ eğrisinin $(3, 5)$ noktasındaki teğeti $y = (27x - 31)/10$ doğrusudur. Bu doğru eğriyi yeniden tek bir noktada keser: $(129/100, 383/1000)$.
:::

::: proof
$2y\,y' = 3x^2$ eşitliğinden $(3, 5)$ noktasındaki eğim $27/10$ bulunur ve doğru elde edilir. Yerine koyunca şunu buluruz:
$$ x^3 - 2 - \left( \frac{27x - 31}{10} \right)^2 = x^3 - \frac{729}{100} x^2 + \frac{837}{50} x - \frac{1161}{100} = 0 . $$
$x = 3$ kökü çift katlıdır, çünkü $3x^2 - 27(27x - 31)/50$ türevi orada sıfır olur. Böylece üçüncü kök $729/100 - 6 = 129/100$ olur. Sonra $y = (27 \cdot 129/100 - 31)/10 = 383/1000$ bulunur.
:::

Aynı çizimi yinelemek $x = 2\,340\,922\,881/58\,675\,600$ değerini verir ve paydalar büyümeye devam eder (@exr:cubc-fermat-tangent). T1, tam sayı koordinatlı noktaların yalnızca $(3, \pm 5)$ olduğunu ispatladı (@prop:dio-mordell-minus-two).

## Neler ters gidebilir

Bir doğru üzerinde üç nokta sayımının üç açığı vardır.

1. Sonsuzdaki noktalar. $x = 3$ düşey doğrusu $y^2 = x^3 - 2$ eğrisini yalnızca $(3, \pm 5)$ noktalarında keser (@sec:cubc-projective).
2. Katlılık. $(3, 5)$ noktasındaki teğet eğriyi orada iki kez keser. @sec:cubc-intersection bunu sayar.
3. Eksik kökler. $y = 0$ doğrusu $y^2 = x^3 - 2$ eğrisini tek bir gerçek noktada keser, diğer ikisi karmaşıktır. Sayı yalnızca cebirsel kapalı bir cisim üzerinde üçtür.

Dördüncü bir sorun daha ciddidir. $y^2 = x^3$ eğrisinde her $y = tx$ doğrusu eğriyi $(0, 0)$ noktasında iki kez keser, bu yüzden orada teğet tanımlı değildir. Bu tür tekil noktalar @sec:cubc-singular kısmının konusudur.

::: check chk:cubc-examples
1. $(-1, 0)$ noktasından geçen ve eğimi $t = 3$ olan doğru $x^2 + y^2 = 1$ çemberini yeniden keser. Noktayı bulun.
2. $y^2 = x^3 + 1$ eğrisi $(0, 1)$ ve $(2, 3)$ noktalarını içerir. Bu noktalardan geçen doğrunun üçüncü noktasını bulun.
3. $y^2 = x^3 + ax^2 + bx + c$ eğrisinde $y = mx + k$ doğrusu eğriyi $x = x_1$ ve $x = x_2$ olan iki noktada keser. Üçüncü noktanın $x$ değerini $m$, $a$, $x_1$ ve $x_2$ cinsinden yazın.
:::
