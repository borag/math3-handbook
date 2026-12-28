---
title: İkinci dereceden denkleme dönüşen denklemler
source: content/S15-polynomials-and-quadratic-equations/08-quadratic-formula/05-qf-reducible.md
source_hash: "38695178"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı denklemler ikinci dereceden değildir, ama yeni bir harf onları ikinci dereceden yapar. Yeni harfe göre ikinci dereceden denklemi çözeriz, sonra $x$'e döneriz. Geri dönerken her adım iki kök, bir kök ya da hiç kök vermeyebilir, bu yüzden sonda dikkatli olmalıyız.

## $ax^4 + bx^2 + c = 0$ biçimindeki denklemler

$x^4 - 5x^2 + 4 = 0$ denklemi 4. derecedendir. Ama $x$'in yalnızca çift kuvvetlerini içerir ve $x^4 = \left(x^2\right)^2$'dir. Yani bu denklem, $x^2$'ye göre ikinci dereceden bir denklemdir.

::: definition def:qf-biquadratic (İkinci dereceden denkleme dönüştürülebilen denklem)
$a$, $b$, $c$ sayılar ve $a \ne 0$ olmak üzere $ax^4 + bx^2 + c = 0$ biçimindeki denklem, $t = x^2$ yazılınca ikinci dereceden bir denkleme dönüşür. Böyle bir denkleme **ikinci dereceden denkleme dönüştürülebilen denklem** denir.
:::

Çözmek için $t = x^2$ alın. O zaman $ax^4 + bx^2 + c = at^2 + bt + c$ olur. $at^2 + bt + c = 0$ denkleminin $t$ köklerini bulun. Sonra her $t$ kökü için $x^2 = t$ denklemini çözün: $t > 0$ ise $x$ için iki değer, $t = 0$ ise bir değer verir, $t < 0$ ise hiç değer vermez.

::: example ex:qf-biquadratic
$x^4 - 5x^2 + 4 = 0$ denklemini çözün.

$t = x^2$ alın: $t^2 - 5t + 4 = 0$, yani $(t - 1)(t - 4) = 0$. Buradan $t = 1$ ya da $t = 4$ bulunur.

$x^2 = 1$ denkleminden $x = 1$ ya da $x = -1$. $x^2 = 4$ denkleminden $x = 2$ ya da $x = -2$. Denklemin dört kökü vardır: $-2$, $-1$, $1$, $2$ (@fig:qf-biquadratic).
:::

::: figure fig:qf-biquadratic {fig=s15-qf-biquadratic width=0.8}
$y = x^4 - 5x^2 + 4$ eğrisinin grafiği. $x$ eksenini $-2$, $-1$, $1$ ve $2$ noktalarında keser. Grafik $y$ eksenine göre simetriktir, çünkü $x$ ile $-x$ aynı $x^2$ değerini verir.
:::

Denklemde yalnızca $x^2$ göründüğü için kökler $\pm x$ çiftleri hâlinde gelir.

::: example ex:qf-biquadratic-reject
$x^4 + 3x^2 - 4 = 0$ denklemini çözün.

$t = x^2$ alın: $t^2 + 3t - 4 = 0$, yani $(t - 1)(t + 4) = 0$. Buradan $t = 1$ ya da $t = -4$ bulunur.

$x^2 = 1$ denkleminden $x = \pm 1$. $x^2 = -4$ denkleminin çözümü yoktur, çünkü bir karenin değeri hiçbir zaman negatif olmaz. Yani denklemin iki kökü vardır: $1$ ve $-1$.
:::

::: example ex:qf-biquadratic-none
$x^4 + 5x^2 + 6 = 0$ denklemini çözün.

$t = x^2$ alın: $t^2 + 5t + 6 = 0$, buradan $t = -2$ ya da $t = -3$. İkisi de negatiftir, bu yüzden uygun bir $x$ yoktur. Denklemin kökü yoktur.

Bunu hemen görebilirdik: $x^4 \ge 0$ ve $5x^2 \ge 0$ olduğundan sol taraf en az 6'dır.
:::

::: pitfall pit:qf-stop-at-t
$t$'ye göre denklemin kökleri cevap değildir. Soru $x$'i sorar. @ex:qf-biquadratic içinde “$t = 1$ ya da $t = 4$” cevabı işin yalnızca yarısıdır.
:::

Bu biçimdeki bir denklemin 0, 1, 2, 3 ya da 4 kökü olabilir. Örneğin $x^4 - x^2 = 0$ denklemi $t = 0$ ya da $t = 1$ verir, dolayısıyla üç kökü vardır: $0$, $1$, $-1$. $x^4 + x^2 = 0$ denklemi ise $t = 0$ ya da $t = -1$ verir, dolayısıyla tek kökü vardır: $0$.

## Başka değişken değiştirmeler

Bir ifade bir denklemde hem kendisi hem de karesi olarak göründüğünde aynı düşünce işe yarar.

::: example ex:qf-substitution
$\left(x^2 + x\right)^2 - 8\left(x^2 + x\right) + 12 = 0$ denklemini çözün.

$t = x^2 + x$ alın: $t^2 - 8t + 12 = 0$, yani $(t - 2)(t - 6) = 0$.

$x^2 + x = 2$ denkleminden $x^2 + x - 2 = 0$, yani $(x - 1)(x + 2) = 0$ ve $x = 1$ ya da $x = -2$.

$x^2 + x = 6$ denkleminden $x^2 + x - 6 = 0$, yani $(x - 2)(x + 3) = 0$ ve $x = 2$ ya da $x = -3$.

Kökler $-3$, $-2$, $1$, $2$'dir.
:::

Parantezleri açmak, $x$'in bütün kuvvetlerini içeren 4. dereceden bir denklem verirdi. Değişken değiştirme bunu önler.

::: example ex:qf-root-substitution
$x - 5\sqrt{x} + 6 = 0$ denklemini çözün.

$\sqrt{x}$ kökü için $x \ge 0$ gerekir. $t = \sqrt{x} \ge 0$ alın, yani $x = t^2$: $t^2 - 5t + 6 = 0$ ve $t = 2$ ya da $t = 3$. İkisi de 0'dan küçük değildir. $\sqrt{x} = 2$ denkleminden $x = 4$. $\sqrt{x} = 3$ denkleminden $x = 9$.

Kontrol edin: $4 - 5 \cdot 2 + 6 = 0$ ve $9 - 5 \cdot 3 + 6 = 0$.
:::

## Kesirli denklemler

::: example ex:qf-fraction
$x + \dfrac{6}{x} = 5$ denklemini çözün.

Kesir için $x \ne 0$ gerekir. İki tarafı $x$ ile çarpın: $x^2 + 6 = 5x$, yani $x^2 - 5x + 6 = 0$. Buradan $x = 2$ ya da $x = 3$. İkisi de 0 değildir, bu yüzden ikisi de köktür. Kontrol edin: $2 + 3 = 5$ ve $3 + 2 = 5$. @fig:qf-fraction iki çözümü kesişme noktaları olarak gösteriyor.
:::

::: figure fig:qf-fraction {fig=s15-qf-fraction width=0.75}
$x > 0$ için $y = x + \frac{6}{x}$ eğrisinin grafiği ve $y = 5$ doğrusu. $x + \frac{6}{x} = 5$ denkleminin kökleri olan $x = 2$ ve $x = 3$ noktalarında kesişirler. Eğrinin en alçak noktası $x = \sqrt{6}$ noktasındadır ve orada $y = 2\sqrt{6} \approx 4.9$'dur.
:::

$x$ ile çarpmak yalnızca $x \ne 0$ için güvenli bir adımdır. Payda $x$ içerdiğinde yeni denklemin bir kökü eski paydayı 0 yapabilir. Böyle bir sayı eski denklemin kökü değildir.

::: example ex:qf-fraction-false
$\dfrac{x^2}{x - 1} = \dfrac{1}{x - 1}$ denklemini çözün.

Kesirler için $x \ne 1$ gerekir. $x - 1$ ile çarpın: $x^2 = 1$, yani $x = 1$ ya da $x = -1$. Ama $x = 1$ paydayı 0 yapar, bu yüzden kök değildir. Tek kök $x = -1$'dir.

Kontrol edin: $\frac{1}{-2} = \frac{1}{-2}$.
:::

::: pitfall pit:qf-domain-first
Çarpmadan önce yasak değerleri yazın. Sonunda yasak olan her adayı eleyin. Unutulan bir kontrol, paydayı 0 yapan bir “kök” verir.
:::

## Kareköklü denklemler

::: example ex:qf-root-equation
$x = \sqrt{x + 6}$ denklemini çözün.

İki tarafın karesini alın: $x^2 = x + 6$, yani $x^2 - x - 6 = 0$ ve $(x - 3)(x + 2) = 0$. Adaylar $3$ ve $-2$'dir.

$x = 3$ için kontrol edin: $\sqrt{9} = 3$. Köktür. $x = -2$ için kontrol edin: $\sqrt{4} = 2$, $-2$ değil. Kök değildir. Tek kök $x = 3$'tür.
:::

$-2$ nereden geldi? @prop:zp-squaring uyarınca, $x^2 = \left(\sqrt{x + 6}\right)^2$ eşitliği ancak ve ancak $x = \sqrt{x + 6}$ ya da $x = -\sqrt{x + 6}$ olduğunda geçerlidir. $-2$ sayısı ikinci denklemi sağlar: $-\sqrt{4} = -2$. @fig:qf-root-curve, $y = x$ doğrusunu ve $y = \sqrt{x + 6}$ ile $y = -\sqrt{x + 6}$ eğrilerini gösteriyor.

::: figure fig:qf-root-curve {fig=s15-qf-root-curve width=0.75}
$y = x$ doğrusu, üstteki $y = \sqrt{x + 6}$ eğrisiyle $(3, 3)$ noktasında, alttaki $y = -\sqrt{x + 6}$ eğrisiyle $(-2, -2)$ noktasında kesişir. Kare aldıktan sonra denklem iki eğriyi birbirinden ayıramaz, bu yüzden iki noktayı da verir. Yalnızca ilki $x = \sqrt{x + 6}$ denkleminin köküdür.
:::

::: pitfall pit:qf-no-check
Kare aldıktan sonra kontrol bir seçenek değildir: çözümün parçasıdır. Bir karekök hiçbir zaman negatif olmaz, bu yüzden öbür tarafı negatif yapan bir aday hiçbir zaman kök değildir.
:::

::: check chk:qf-reducible
1. Çözün: (a) $x^4 - 13x^2 + 36 = 0$ (b) $x^4 - 2x^2 - 8 = 0$ (c) $2x^4 + 7x^2 + 3 = 0$.
2. $x - \dfrac{12}{x} = 1$ denklemini çözün.
3. $x + 2 = \sqrt{4x + 13}$ denklemini çözün ve iki adayı da kontrol edin.
4. Yalnızca $-3$ ve $3$ kökleri olan, $ax^4 + bx^2 + c = 0$ biçiminde bir denklem yazın.
:::
