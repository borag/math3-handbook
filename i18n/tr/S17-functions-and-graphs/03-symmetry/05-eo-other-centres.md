---
title: "Başka simetri doğruları ve başka simetri merkezleri"
source: content/S17-functions-and-graphs/03-symmetry/05-eo-other-centres.md
source_hash: "454c7c4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^2 - 4x + 1$ parabolü çift değildir ama bir simetri doğrusu vardır: ekseni, yani $x = 2$ doğrusu. $y = x^3 - 6x^2 + 9x - 4$ üçüncü dereceden polinomu tek fonksiyon değildir ama bir merkezi vardır: yarım dönüşün grafiği kendi üzerine gönderdiği bir nokta. Bu kısımda böyle simetri doğrularını ve merkezleri buluyoruz. Fikir, grafiği Bölüm 2'deki gibi, simetri doğrusu $y$ eksenine ya da merkez orijine gelene kadar taşımaktır.

## Düşey bir simetri doğrusu

$x = m$ düşey doğrusuna göre yansıma, $(m + t, q)$ noktasını $(m - t, q)$ noktasına gönderir. Bu yansıma grafiği kendi üzerine gönderiyorsa grafik $x = m$ doğrusuna göre simetriktir.

::: theorem thm:eo-line (Düşey bir doğruya göre simetri)
$f$ bir fonksiyon ve $m$ bir sayı olsun. $m + t$ tanım kümesinde olduğunda $m - t$ de tanım kümesinde olsun. Aşağıdaki üç ifade denktir.

1. $f$'nin grafiği $x = m$ doğrusuna göre simetriktir.
2. $m + t$ tanım kümesinde olan her $t$ için $f(m - t) = f(m + t)$.
3. $g(t) = f(t + m)$ fonksiyonu çifttir.
:::

::: proof
İkinci ve üçüncü ifadeler aynı şeyi söyler, çünkü $g(-t) = f(m - t)$ ve $g(t) = f(m + t)$. $g$'nin grafiği, $f$'nin grafiğinin $m$ birim sola taşınmış hâlidir (@thm:tr-horizontal). Bu taşıma $x = m$ doğrusunu $y$ eksenine gönderir ve $x = m$ doğrusuna göre birbirinin yansıması olan nokta çiftlerini $y$ eksenine göre birbirinin yansıması olan çiftlere gönderir. Bu yüzden 1. ifade $f$ için ancak ve ancak $g$'nin grafiği $y$ eksenine göre simetrikse doğrudur. @thm:eo-even-graph uyarınca bu, ancak ve ancak $g$ çiftse olur.
:::

::: example ex:eo-parabola-axis
$f(x) = x^2 - 4x + 1$ olsun. O zaman $g(t) = f(t + 2) = (t + 2)^2 - 4(t + 2) + 1 = t^2 - 3$ olur ve bu çifttir. Demek ki $f$'nin grafiği $x = 2$ doğrusuna göre simetriktir. @fig:eo-axis içinde $(0, 1)$ ile $(4, 1)$ ve $(1, -2)$ ile $(3, -2)$ çiftleri görülür. Bu, S15'teki simetri eksenidir: $y = ax^2 + bx + c$ için eksen $x = -\frac{b}{2a}$ doğrusudur (@thm:par-vertex).
:::

::: figure fig:eo-axis {fig=s17-eo-axis width=1}
(a) $y = x^2 - 4x + 1$ parabolü $x = 2$ doğrusuna (kesikli) göre simetriktir. Aynı yükseklikteki nokta çiftleri doğruya aynı uzaklıktadır. (b) $y = |x - 3| + 1$ grafiği $x = 3$ doğrusuna göre simetriktir.
:::

::: example ex:eo-abs-axis
$y = |x - 3| + 1$ grafiği, çift fonksiyon olan $|x| + 1$ grafiğinin 3 birim sağa taşınmış hâlidir. Bu yüzden $x = 3$ doğrusuna göre simetriktir. @fig:eo-axis içindeki (b) resmi bunu gösterir.
:::

## Bir simetri merkezi

$(m, c)$ noktası etrafındaki yarım dönüş, $(m + t, c + s)$ noktasını $(m - t, c - s)$ noktasına gönderir. Bu yarım dönüş grafiği kendi üzerine gönderiyorsa grafik $(m, c)$ noktasına göre simetriktir.

::: theorem thm:eo-centre (Bir noktaya göre simetri)
$f$ bir fonksiyon ve $(m, c)$ bir nokta olsun. $m + t$ tanım kümesinde olduğunda $m - t$ de tanım kümesinde olsun. Aşağıdaki üç ifade denktir.

1. $f$'nin grafiği $(m, c)$ noktasına göre simetriktir.
2. $m + t$ tanım kümesinde olan her $t$ için $f(m - t) + f(m + t) = 2c$.
3. $g(t) = f(t + m) - c$ tek fonksiyondur.
:::

::: proof
Üçüncü ifade, böyle her $t$ için $f(-t + m) - c = -\big(f(t + m) - c\big)$ der, yani $f(m - t) + f(m + t) = 2c$. Bu 2. ifadedir. $g$'nin grafiği, $f$'nin grafiğinin $m$ birim sola ve $c$ birim aşağı taşınmış hâlidir (@prop:tr-shifts-commute). Bu taşıma $(m, c)$ noktasını orijine gönderir ve $(m, c)$ noktasına göre simetrik olan nokta çiftlerini orijine göre simetrik çiftlere gönderir. Bu yüzden 1. ifade $f$ için ancak ve ancak $g$'nin grafiği orijine göre simetrikse doğrudur. @thm:eo-odd-graph uyarınca bu, ancak ve ancak $g$ tek fonksiyonsa olur.
:::

İkinci ifadeyi grafikte görebiliriz. $(m, c)$ noktası, $(m - t, f(m - t))$ noktasından $(m + t, f(m + t))$ noktasına giden doğru parçasının orta noktasıdır. İki yüksekliğin ortalaması $c$'dir.

## Her üçüncü dereceden polinomun bir merkezi vardır

::: proposition prop:eo-cubic-centre (Üçüncü dereceden bir polinomun merkezi)
$f(x) = x^3 + px^2 + qx + r$ olsun ve $m = -\frac p3$ alalım. O zaman $f$'nin grafiği $(m, f(m))$ noktasına göre simetriktir.
:::

::: proof
$f(t + m)$ ifadesini açın:
$$ (t + m)^3 + p(t + m)^2 + q(t + m) + r = t^3 + (3m + p)t^2 + (3m^2 + 2pm + q)t + (m^3 + pm^2 + qm + r). $$
$m = -\frac p3$ iken $t^2$'nin katsayısı $3m + p$ sıfırdır. Sabit terim $f(m)$'dir. Bu yüzden $k = 3m^2 + 2pm + q$ sayısı için $f(t + m) - f(m) = t^3 + kt$ olur. Bu polinom tek fonksiyondur (@prop:eo-polynomial). @thm:eo-centre uyarınca grafik $(m, f(m))$ noktasına göre simetriktir.
:::

::: example ex:eo-cubic-centre
$f(x) = x^3 - 6x^2 + 9x - 4$ olsun. Burada $p = -6$ olduğundan $m = 2$ ve $f(2) = 8 - 24 + 18 - 4 = -2$ olur. Merkez $(2, -2)$ noktasıdır. Bir nokta çiftiyle kontrol edin: $f(0) = -4$ ve $f(4) = 64 - 96 + 36 - 4 = 0$. Yüksekliklerin ortalaması $\frac{-4 + 0}{2} = -2$'dir. @fig:eo-centre grafiği ve çifti gösterir. Aynı üçüncü dereceden polinom Bölüm 2'de de görülmüştü: $y = x^3 - 3x$ grafiğinin 2 birim sağa ve 2 birim aşağı taşınmış hâli olarak.
:::

::: figure fig:eo-centre {fig=s17-eo-centre width=0.8}
$y = x^3 - 6x^2 + 9x - 4$ üçüncü dereceden polinomu $(2, -2)$ noktasına göre simetriktir. $(0, -4)$ ve $(4, 0)$ noktaları bir nokta çiftidir: merkez, aralarındaki doğru parçasının orta noktasıdır.
:::

::: example ex:eo-fraction-centre
Bölüm 2'de $\frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}$ yazmıştık. $m = 2$ ve $c = 1$ ile $g(t) = \frac{3}{t}$ tek fonksiyondur. Demek ki $\frac{x + 1}{x - 2}$ grafiği $(2, 1)$ noktasına göre simetriktir. Bu nokta grafiğin üzerinde değildir: grafiğin yaklaştığı $x = 2$ ve $y = 1$ doğrularının kesişme noktasıdır.
:::

::: pitfall pit:eo-centre-on-graph (Merkezin grafik üzerinde olması gerekmez)
$m$ noktasında tanımlı bir fonksiyon için, 2. ifadede $t = 0$ alınca $2f(m) = 2c$ bulunur. Bu yüzden merkez $(m, f(m))$ noktasıdır ve grafiğin üzerindedir. $m$ noktasında tanımlı olmayan bir fonksiyonda, @ex:eo-fraction-centre içindeki gibi, merkez grafiğin bir noktası değildir.
:::

::: check chk:eo-centres
1. $y = x^2 + 6x + 2$ grafiğinin $x = -3$ doğrusuna göre simetrik olduğunu gösterin.
2. $y = x^3 + 3x^2$ grafiğinin simetri merkezini bulun.
3. $f$'nin grafiği $x = 1$ doğrusuna göre simetriktir ve $f(5) = 7$'dir. $f$'nin başka bir değerini bulun.
4. $f$'nin grafiği $(1, 2)$ noktasına göre simetriktir ve $f(4) = 0$'dır. $f(-2)$ değerini bulun. 1 tanım kümesindeyse $f(1)$ değerini de bulun.
:::
