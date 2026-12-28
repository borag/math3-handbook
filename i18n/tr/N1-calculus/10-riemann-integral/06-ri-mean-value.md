---
title: İntegraller için ortalama değer teoremi
source: content/N1-calculus/10-riemann-integral/06-ri-mean-value.md
source_hash: "39bdec3d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y_1, \dots, y_n$ gibi $n$ sayının ortalaması, toplamlarının $n$'ye bölümüdür. Eşit parçalı bir Riemann toplamının, $\frac{b - a}{n} \sum f(x_k)$, $b - a$'ya bölümü, $f$'nin $n$ değerinin ortalamasıdır. Parçalar inceldikçe bu ortalamalar $\frac{1}{b - a} \int_a^b f$ değerine yakınsar. Bu yüzden $[a, b]$ üzerinde integrallenebilir bir $f$ için $f$'nin $[a, b]$ üzerindeki ortalama değeri dediğimiz sayı şudur:
$$ \mu = \frac{1}{b - a} \int_a^b f $$
Alan olarak $\mu$, @fig:ri-mean-value-integral ile gösterildiği gibi, $[a, b]$ üzerinde kurulan ve grafiğin altındaki bölgeyle aynı alana sahip dikdörtgenin yüksekliğidir. Bir odanın sıcaklığı $t$ anında $f(t)$ ise bir gün boyunca ortalama sıcaklık $\mu$'dür.

::: figure fig:ri-mean-value-integral {fig=n1-mean-value-integral width=0.8}
$f(x) = 1 + x - 0.3x^2$ fonksiyonunun $[0, 3]$ üzerindeki integrali $4.8$'dir, bu yüzden ortalama değeri $\mu = 1.6$'dır. $[0, 3]$ üzerinde yüksekliği $\mu$ olan kesikli çizgili dikdörtgen, boyalı bölgeyle aynı alana sahiptir. Grafik $\mu$ yüksekliğini $c_1 \approx 0.785$ ve $c_2 \approx 2.549$ noktalarında keser.
:::

@eq:ri-integral-bounds gereğince ortalama değer, $f$'nin infimumu ile supremumu arasındadır. Sürekli bir fonksiyon için ikisi de birer değerdir ve ara değer teoremi boşluğu doldurur.

::: proposition prop:mean-value-integral (İntegraller için ortalama değer teoremi)
$f$, $[a, b]$ üzerinde sürekli olsun. O zaman şunu sağlayan bir $c \in [a, b]$ noktası vardır:
$$ \int_a^b f = f(c) \, (b - a) . $$
:::

::: proof
@thm:continuous-integrable gereğince $f$ integrallenebilirdir. Uç değer teoremine (@thm:extreme-value) göre, her $x \in [a, b]$ için $f(s) \le f(x) \le f(t)$ olacak şekilde $s, t \in [a, b]$ noktaları vardır. @eq:ri-integral-bounds gereğince şu olur:
$$ f(s) \le \mu = \frac{1}{b - a} \int_a^b f \le f(t) . $$
$s$ ile $t$ arasındaki kapalı aralıkta ara değer teoremi (@thm:intermediate-value) gereğince, bu ikisi arasında $f(c) = \mu$ olan bir $c$ noktası vardır. $s = t$ ise $c = s$ alın. O zaman $\int_a^b f = \mu (b - a) = f(c)(b - a)$ olur.
:::

::: lean prop:mean-value-integral
:::

::: example ex:ri-mean-numbers (Şeklin sayıları)
$[0, 3]$ üzerinde $f(x) = 1 + x - 0.3x^2$ için doğrusallık ve $\int_0^3 1 \, dx = 3$, $\int_0^3 x \, dx = \tfrac92$, $\int_0^3 x^2 \, dx = 9$ integralleri (@exr:ri-integral-x) şunu verir:
$$ \int_0^3 f = 3 + \frac92 - 0.3 \cdot 9 = 4.8 , \qquad \mu = 1.6 . $$
$1 + c - 0.3c^2 = 1.6$ denkleminin, yani $0.3c^2 - c + 0.6 = 0$ denkleminin kökleri $c = (1 \pm \sqrt{0.28})/0.6$'dır, yaklaşık $0.785$ ve $2.549$. İkisi de $[0, 3]$ içindedir, yani teoremdeki nokta tek olmak zorunda değildir.
:::

$[0, 1]$ üzerinde $x^2$ için ortalama değer $\tfrac13$'tür ve nokta $c = 1/\sqrt3 \approx 0.577$'dir. Bu nokta orta nokta $\tfrac12$ değildir: grafik sağda daha diktir ve oradaki büyük değerler ortalamayı yukarı çeker.

::: example ex:ri-mean-fails (Bir sıçrama teoremi bozar)
$[0, 1)$ üzerinde $f = 0$, $[1, 2]$ üzerinde $f = 1$ olsun. Toplamsallık ve @exr:ri-change-one-point gereğince $\int_0^2 f = 0 + 1 = 1$'dir, yani ortalama değer $\tfrac12$'dir. Fonksiyon $\tfrac12$ değerini hiç almaz, bu yüzden böyle bir $c$ noktası yoktur. Süreklilik gereklidir.
:::

İkinci bir biçim, integralin içine bir ağırlık koyar. Bölüm 13 bu biçimi sayısal integrasyonun hata sınırları için kullanır.

::: proposition prop:ri-weighted-mean-value (Ağırlıklı ortalama değer teoremi)
$f$ ve $g$, $[a, b]$ üzerinde sürekli olsun ve her $x$ için $g(x) \ge 0$ olsun. O zaman şunu sağlayan bir $c \in [a, b]$ noktası vardır:
$$ \int_a^b f g = f(c) \int_a^b g . $$
:::

::: proof
$fg$ çarpımı süreklidir, bu yüzden integrallenebilirdir. $f(s)$ ve $f(t)$, $f$'nin minimumu ve maksimumu olsun. $g \ge 0$ olduğundan her $x$ için $f(s) g(x) \le f(x) g(x) \le f(t) g(x)$ olur ve sıralama kuralı ile doğrusallık şunu verir:
$$ f(s) \int_a^b g \le \int_a^b fg \le f(t) \int_a^b g . $$
$\int_a^b g = 0$ ise dıştaki terimler 0'dır, bu yüzden $\int fg = 0$ olur ve her $c$ işe yarar. Aksi hâlde $\int g > 0$'dır ve $\int fg / \int g$ oranı $[f(s), f(t)]$ içindedir. @thm:intermediate-value gereğince bu oran, $s$ ile $t$ arasındaki bir $c$ için $f(c)$'ye eşittir.
:::

::: lean prop:ri-weighted-mean-value
:::

$g = 1$ için bu, @prop:mean-value-integral ile aynıdır. $g$ üzerindeki işaret koşulu olmadan sonuç geçersizdir: $[-1, 1]$ üzerinde $f(x) = g(x) = x$ için @exr:ri-integral-x gereğince $\int fg = \tfrac23$'tür ama $\int g = 0$'dır.

Sıradaki olgunun ispatı sürekliliği başka bir biçimde kullanır. Olgu, bir noktada pozitif olan sürekli bir fonksiyonun integralinin pozitif olduğunu söyler.

::: proposition prop:ri-positive-integral (Pozitif bir değer pozitif bir integral verir)
$f$, $[a, b]$ üzerinde sürekli olsun, her $x$ için $f(x) \ge 0$ olsun ve bir $x_0 \in [a, b]$ için $f(x_0) > 0$ olsun. O zaman $\int_a^b f > 0$'dır.
:::

::: proof
@prop:cont-sign gereğince, $|x - x_0| < \delta$ olan her $x \in [a, b]$ için $f(x) > f(x_0)/2$ olacak şekilde bir $\delta > 0$ vardır. $[p, q]$, $[a, b]$ ile $[x_0 - \delta/2, x_0 + \delta/2]$ aralıklarının kesişimi olsun; o zaman $p < q$ olur ve $[p, q]$ üzerinde $f(x) > f(x_0)/2$ olur. $[p, q]$ üzerinde $h = f(x_0)/2$, $[a, b]$ içinde başka her yerde $h = 0$ olsun. O zaman $f \ge h$ olur. Toplamsallık gereğince $\int_a^b h = 0 + h \cdot (q - p) + 0 > 0$ olur ve $p$ ile $q$ noktalarındaki değerleri @exr:ri-change-one-point halleder. Sıralama kuralı $\int f \ge \int h > 0$ sonucunu verir.
:::

::: lean prop:ri-positive-integral
:::

Demek ki $\int_a^b f = 0$ olan sürekli bir $f \ge 0$ fonksiyonu sıfır fonksiyonudur. @exr:ri-positive bunun için sürekliliğin gerekli olduğunu gösterir.

::: check chk:ri-mean-value
1. $f(x) = x$ fonksiyonunun $[a, b]$ üzerindeki ortalama değerini ve @prop:mean-value-integral içindeki $c$ noktasını bulun.
2. $[-1, 1]$ üzerinde $f(x) = x^2$ için @prop:mean-value-integral içindeki bütün $c$ noktalarını bulun.
3. @prop:ri-weighted-mean-value önermesini $g(x) = x$ ile kullanarak, her sürekli $f$ için bir $c \in [0, 1]$ noktasında $\int_0^1 x f(x) \, dx = \tfrac12 f(c)$ olduğunu gösterin.
:::
