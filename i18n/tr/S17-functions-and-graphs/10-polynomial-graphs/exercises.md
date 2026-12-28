---
title: Alıştırmalar
source: content/S17-functions-and-graphs/10-polynomial-graphs/exercises.md
source_hash: "73d9495a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pgr-ends {level=1}
Her polinomun uç davranışını yazın.

(a) $3x^4 - x + 7$ (b) $2 - x^3$ (c) $-x^6 + 100x^5$ (d) $(x - 1)(2 - x)(x + 4)$ (e) $(1 - 2x)^3 (x + 1)^2$
:::

::: exercise exr:pgr-leading {level=1}
Çarpma işlemini yapmadan dereceyi ve baş terimi bulun.

(a) $(x + 1)^3 (x - 2)$ (b) $x(3 - x)^2 (2x + 1)$ (c) $(x^2 + 1)(4 - x^2)(x - 5)$
:::

::: exercise exr:pgr-mult {level=1}
Kökleri katlılıklarıyla birlikte yazın. Grafiğin hangi köklerde $x$ eksenini kestiğini, hangilerinde ona değdiğini söyleyin.

(a) $(x - 2)^2 (x + 1)$ (b) $x^3 (x - 4)$ (c) $-(x + 3)^4 (x - 1)^3$ (d) $(x^2 - 9)^2$
:::

::: exercise exr:pgr-chart {level=1}
Her polinom için bir işaret tablosu yapın.

(a) $(x - 1)(x + 3)(x - 4)$ (b) $x^2 (x - 2)$ (c) $-(x + 1)^3 (x - 2)^2$
:::

::: exercise exr:pgr-intercepts {level=1}
$p(x) = (x - 2)(x + 1)(x - 5)$ için $y$-kesenini, $x$-kesenlerini ve uç davranışı bulun. Sonra grafiği kabaca çizin.
:::

::: exercise exr:pgr-ivt-basic {level=1}
$x^3 + x - 3$ polinomunun 1 ile 2 arasında bir kökü olduğunu gösterin. Kökü onda birler basamağına yuvarlayarak bulun.
:::

::: exercise exr:pgr-sketch-cubic {level=2}
$p(x) = x^3 + 2x^2 - x - 2$ polinomunu çarpanlarına ayırın, bir işaret tablosu yapın ve grafiği kabaca çizin. $p(x) \le 0$ olan bütün $x$ değerlerini bulun.
:::

::: exercise exr:pgr-sketch-quartic {level=2}
$p(x) = x^4 - 4x^3 + 4x^2$ olsun.

(a) $p$'yi çarpanlarına ayırın, köklerini katlılıklarıyla birlikte bulun ve her $x$ için neden $p(x) \ge 0$ olduğunu açıklayın.

(b) $p(x) - 1 = (x - 1)^2 (x^2 - 2x - 1)$ olduğunu gösterin. Bu, grafiğin $(1, 1)$ noktası hakkında ne söylüyor?

(c) Grafiği kabaca çizin.
:::

::: exercise exr:pgr-division {level=2}
$p(x) = x^5 - 3x^4 + 3x^3 - x^2$ polinomunun 0 ve 1 köklerinin katlılıklarını bulmak için Horner yöntemini kullanın. $p$'yi birinci dereceden çarpanların kuvvetlerinin çarpımı olarak yazın.
:::

::: exercise exr:pgr-find {level=2}
Her polinomu bulun.

(a) Üçüncü dereceden bir polinomun grafiği $x$ eksenini $-3$, 0 ve 2 noktalarında kesiyor ve $(1, -8)$ noktasından geçiyor.

(b) Dördüncü dereceden bir polinomun grafiği $x$ eksenine 1 ve $-2$ noktalarında değiyor ve $(0, 12)$ noktasından geçiyor.

(c) Beşinci dereceden bir polinomun üç katlı kökü 0'dır, ekseni $\pm 1$ noktalarında keser ve $(2, 6)$ noktasından geçer.
:::

::: exercise exr:pgr-inequality {level=2}
Şu eşitsizlikleri sağlayan bütün $x$ değerlerini bulun.

(a) $(x - 1)(x - 2)(x - 3) \ge 0$; (b) $x^3 < 4x$; (c) $(x - 3)^2 (x + 1) > 0$.
:::

::: exercise exr:pgr-three-roots {level=2}
$p(x) = x^3 - 3x + 1$ olsun.

(a) $p(-2)$, $p(-1)$, $p(0)$, $p(1)$ ve $p(2)$ değerlerini hesaplayın ve $p$'nin üç gerçek kökü olduğunu gösterin.

(b) $p$'nin başka gerçek kökü olmadığını ve köklerin hiçbirinin rasyonel olmadığını açıklayın.
:::

::: exercise exr:pgr-level {level=2}
$p(x) = x^3 - 3x$ olsun.

(a) $p(x) - 2$ ve $p(x) + 2$ polinomlarını çarpanlarına ayırın.

(b) $x \le 2$ için $p(x) \le 2$ ve $x \ge -2$ için $p(x) \ge -2$ olduğunu gösterin. Grafiğin tepesi ve çukuru hangi noktalardır?

(c) Grafiği $y = 2$ ve $y = -2$ doğrularıyla birlikte kabaca çizin.
:::

::: exercise exr:pgr-square-box {level=2}
Kenarı 12 cm olan kare bir kartonun köşelerinden kenarı $x$ cm olan kareler kesip çıkarıyor ve üstü açık bir kutu katlıyoruz.

(a) Hacmin $V(x) = x(12 - 2x)^2$ olduğunu gösterin ve $x$'in alabileceği değerleri yazın.

(b) $V$'nin köklerini katlılıklarıyla birlikte bulun ve $V$'nin grafiğini bütün $\mathbb{R}$ üzerinde kabaca çizin.

(c) $V(x) - 128 = 4(x - 2)^2 (x - 8)$ olduğunu gösterin. Kutunun en büyük hacmi nedir?
:::

::: exercise exr:pgr-bound {level=3}
$p(x) = a_n x^n + \dots + a_0$ ve $a_n \ne 0$ olsun. $C$, @lem:pgr-tail içindeki gibi olsun. $p$'nin her $r$ gerçek kökünün $|r| < 1 + C$ eşitsizliğini sağladığını ispatlayın. Bu sınırı $x^5 - 10x + 3$ polinomuna uygulayın.
:::

::: exercise exr:pgr-even-two {level=3}
$p$ çift dereceli olsun, baş katsayısı pozitif olsun ve $p(0) < 0$ olsun. $p$'nin bir pozitif ve bir negatif kökü olduğunu ispatlayın. Tam iki gerçek kökü olan dördüncü dereceden bir örnek verin.
:::

::: exercise exr:pgr-shift {level=3}
$p$ bir polinom ve $a$ bir sayı olsun. @lem:pgr-near ispatındaki gibi $p(a + t) = c_0 + c_1 t + \dots + c_n t^n$ yazın.

(a) $a$'nın, ancak ve ancak $c_0 = c_1 = \dots = c_{k - 1} = 0$ ve $c_k \ne 0$ ise katlılığı $k$ olan bir kök olduğunu ispatlayın.

(b) (a) maddesini kullanarak $x^4 - 4x^3 + 6x^2 - 4x + 1$ polinomunun 1 kökünün ve $x^3 + 3x^2 + 3x + 1$ polinomunun $-1$ kökünün katlılığını bulun.
:::

::: exercise exr:pgr-count-solutions {level=3}
$p(x) = x^4 - 2x^2$ olsun.

(a) $p(x) + 1 = (x - 1)^2 (x + 1)^2$ olduğunu gösterin ve $p$'nin en küçük değerini bulun.

(b) Her $k$ sayısı için $p(x) = k$ denkleminin gerçek çözümlerinin sayısını bulun.
:::

::: exercise exr:pgr-odd-cubic {level=3}
$p(x) = x^3 + bx$ olsun; burada $b$ bir gerçek sayıdır.

(a) $p$'nin tek fonksiyon olduğunu gösterin ve köklerini $b < 0$, $b = 0$ ve $b > 0$ durumları için bulun.

(b) $b < 0$ için grafiğin orijinin solundaki en üst noktasının $x = -\sqrt{-b/3}$ noktasında olduğunu gösterin. İpucu: $p(x) - c$ polinomunun bu sayıda iki katlı kökü olacak şekilde $c$'yi bulun.
:::

::: exercise exr:pgr-parity {level=4 source=oconnor1996a}
Albert Girard 1629'da, $n$. dereceden bir denklemin her zaman $n$ çözümü olduğunu ileri sürdü. Gauss, bu türden bir teoremin ilk ispatını 1799'da verdi. S23'teki sonucu (@thm:fta-fundamental) şu biçimde kullanın: gerçek katsayılı her polinom; bir sabitin, birinci dereceden çarpanların ve $b^2 - 4d < 0$ olan $x^2 + bx + d$ biçimindeki ikinci dereceden çarpanların çarpımıdır.

(a) $n$. dereceden gerçek katsayılı bir polinomun, katlılıklarıyla sayılan gerçek köklerinin sayısının, $n$ çiftse çift, $n$ tekse tek olduğunu ispatlayın.

(b) Derecesi tek sayı olan bir polinomun bir gerçek kökü olduğunu bir kez daha çıkarın ve @cor:pgr-odd-root ile karşılaştırın.

(c) Beşinci dereceden bir polinomun yalnızca iki gerçek kökü var: 1 ve 2. Bu köklerin katlılıkları ve öbür kökler hakkında ne söyleyebilirsiniz? Birbirinden farklı iki örnek verin.
:::

## Konuşalım

1. Kabaca bir çizim ile bilgisayarın çizdiği grafik farklı görünebilir. Kabaca çizim neyi daha iyi gösterir, bilgisayar neyi daha iyi gösterir?
2. @lem:pgr-tail içindeki $R$ gibi bir sınırı bilmek, sınır çok büyük olsa bile neden yararlıdır?
3. Bir grafik $x$ eksenine değiyor. Bir değer tablosundan, grafiğin ona değdiğini mi yoksa birbirine çok yakın iki noktada mı kestiğini nasıl kontrol edebilirsiniz?
4. Kutu probleminde polinom bütün $x$ değerleri için anlamlıdır ama kutu yalnızca $0 < x < 10$ için anlamlıdır. Bir modelin tanım kümesinin yalnızca bir bölümünde geçerli olduğu başka problemler bulun.
