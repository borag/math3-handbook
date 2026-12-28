---
title: Alıştırmalar
source: content/S17-functions-and-graphs/06-inverse/exercises.md
source_hash: "c3f8cd39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:finv-test {level=1}
Hangi fonksiyonlar birebirdir? Bir ispat verin ya da çıktısı aynı olan iki girdi bulun.

(a) $4 - 7x$ (b) $x^2 + 1$ (c) $x^3 - x$ (d) $\frac{1}{x + 2}$ (e) $|x|$ (f) $\sqrt x$
:::

::: exercise exr:finv-formula {level=1}
Tanım kümesiyle birlikte tersini bulun.

(a) $5x - 2$ (b) $\frac{x + 4}{3}$ (c) $x^3 - 8$ (d) $x \ne 0$ için $\frac1x + 2$
:::

::: exercise exr:finv-table {level=1}
$\{1, 2, 3, 4, 5\}$ kümesi üzerinde $f$ ve $g$ fonksiyonlarının değerleri şöyledir.

| $x$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $f(x)$ | 4 | 5 | 1 | 3 | 2 |
| $g(x)$ | 2 | 3 | 2 | 5 | 1 |

(a) $f^{-1}$ fonksiyonunun tablosunu yapın ve $f^{-1}\big(f^{-1}(1)\big)$ değerini bulun.

(b) $g$ fonksiyonunun neden tersi olmadığını açıklayın.
:::

::: exercise exr:finv-values {level=1}
$f(x) = 2x^3 + 1$ olsun. $f^{-1}$ için bir formül kullanmadan $f^{-1}(17)$, $f^{-1}(1)$, $f^{-1}(-15)$ ve $f^{-1}(-53)$ değerlerini bulun.
:::

::: exercise exr:finv-graph-points {level=1}
Artan bir $f$ fonksiyonunun grafiğinde $(-2, -3)$, $(0, 1)$, $(1, 4)$ ve $(3, 5)$ noktaları vardır.

(a) $f^{-1}$ fonksiyonunun grafiğinden dört nokta verin ve $f^{-1}(4)$ değerini bulun.

(b) Her grafiğin dört noktasını ve $y = x$ doğrusunu tek bir resimde çizin.
:::

::: exercise exr:finv-kelvin {level=1}
$C$ Celsius derecelik bir sıcaklık $K = C + 273.15$ kelvindir.

(a) Kelvini Celsius dereceye çeviren ters fonksiyonu bulun.

(b) Su, deniz seviyesinde 100 Celsius derecede kaynar. Bu kaç kelvindir? 0 kelvin kaç Celsius derecedir?
:::

::: exercise exr:finv-fraction {level=2}
$x \ne -3$ için $f(x) = \frac{2x - 1}{x + 3}$ olsun. $f^{-1}$ fonksiyonunu, $f$ fonksiyonunun görüntü kümesini ve $f^{-1}$ fonksiyonunun görüntü kümesini bulun. $f^{-1}(f(0)) = 0$ olduğunu kontrol edin.
:::

::: exercise exr:finv-restrict {level=2}
$f(x) = x^2 + 6x$ olsun.

(a) $f$ fonksiyonunu tepe noktası biçiminde yazın.

(b) $f$ fonksiyonunun $[-3, \infty)$ ve $(-\infty, -3]$ aralıklarına kısıtlamalarının terslerini, tanım kümeleriyle birlikte bulun.

(c) $[-3, \infty)$ aralığına kısıtlama için $f^{-1}(16)$ değerini bulun ve kontrol edin.
:::

::: exercise exr:finv-increasing {level=2}
$f(x) = x^3 + 3x$ olsun.

(a) $f$ fonksiyonunun artan olduğunu ispatlayın.

(b) $f^{-1}(4)$, $f^{-1}(14)$ ve $f^{-1}(-36)$ değerlerini bulun.

(c) $f$ ve $f^{-1}$ fonksiyonlarının grafiklerinin kesiştiği bütün noktaları bulun.
:::

::: exercise exr:finv-compose {level=2}
$f(x) = 2x + 1$ ve $g(x) = x^3$ olsun.

(a) $(g \circ f)^{-1}$ fonksiyonunu iki yolla bulun: $y = (2x + 1)^3$ denklemini çözerek ve @thm:finv-composite ile.

(b) $(f \circ g)^{-1}$ fonksiyonunu bulun.
:::

::: exercise exr:finv-self {level=2}
(a) $x \ne 3$ için $f(x) = \frac{3x + 4}{x - 3}$ fonksiyonunun kendi tersi olduğunu gösterin.

(b) $x \ne 2$ için $g(x) = \frac{kx + 1}{x - 2}$ fonksiyonunun kendi tersi olmasını sağlayan $k$ sayısını bulun.
:::

::: exercise exr:finv-meet {level=2}
(a) $x \ge 0$ için $y = x^2$ grafiğinin, kendi tersinin grafiğiyle kesiştiği noktaları bulun.

(b) $x \ge 0$ için $y = x^2 + 1$ grafiğinin, kendi tersinin grafiğiyle kesişmediğini gösterin. İki grafiği de çizin.
:::

::: exercise exr:finv-moved {level=2}
$g(x) = (x - 2)^3 + 1$ olsun.

(a) $y = g(x)$ denklemini çözerek $g^{-1}$ fonksiyonunu bulun.

(b) @ex:finv-moved ile $g^{-1}$ fonksiyonunu bulun ve sonuçları karşılaştırın.

(c) $g^{-1}$ fonksiyonunun grafiğini, $y = \sqrt[3]{x}$ grafiğinin ötelenmiş bir kopyası olarak anlatın.
:::

::: exercise exr:finv-disc {level=2}
Yarıçapı $r$ cm olan bir dairenin alanı $A(r) = \pi r^2$ santimetrekaredir.

(a) $A$ için neden $[0, \infty)$ tanım kümesini alıyoruz? Alanı yarıçapa çeviren ters fonksiyonu bulun.

(b) Alanı 50 cm² olan bir dairenin yarıçapını bulun ve sonucu yüzde birler basamağına yuvarlayın.
:::

::: exercise exr:finv-mobius {level=3}
$c \ne 0$ ve $ad - bc \ne 0$ için, $x \ne -\frac dc$ olmak üzere $f(x) = \frac{ax + b}{cx + d}$ olsun.

(a) $x \ne \frac ac$ için $f^{-1}(x) = \frac{dx - b}{-cx + a}$ olduğunu gösterin.

(b) $f$ fonksiyonunun ancak ve ancak $a + d = 0$ ise kendi tersi olduğunu gösterin.

(c) $ad - bc = 0$ olursa ne olur? $\frac{2x + 4}{x + 2}$ ifadesini deneyin.
:::

::: exercise exr:finv-root-sum {level=3}
$x \ge 0$ için $f(x) = x + \sqrt x$ olsun.

(a) $f$ fonksiyonunun artan olduğunu gösterin ve görüntü kümesini bulun.

(b) $f^{-1}(6)$ ve $f^{-1}(12)$ değerlerini bulun.

(c) $f^{-1}$ için bir formül bulun. Bölüm 5'teki gibi $u = \sqrt x$ iç fonksiyonunu kullanın.
:::

::: exercise exr:finv-pieces {level=3}
$x \le 1$ için $f(x) = 2x$ ve $x > 1$ için $f(x) = x + 1$ olsun.

(a) $f$ fonksiyonunun artan olduğunu gösterin.

(b) $f^{-1}$ fonksiyonunu parçalı fonksiyon olarak bulun.

(c) $f$ ve $f^{-1}$ fonksiyonlarının grafiklerini tek bir resimde çizin.
:::

::: exercise exr:finv-one-sided {level=3}
$x \ge 0$ için $f(x) = \sqrt x$ ve bütün gerçek $x$ için $g(x) = x^2$ olsun.

(a) Her $x \ge 0$ için $g(f(x)) = x$ olduğunu gösterin.

(b) $f(g(x)) = x$ eşitliğinin bazı $x$ değerleri için yanlış olduğunu gösterin.

(c) (a) ile (b) şıklarının @prop:finv-check ile neden çelişmediğini açıklayın. $f^{-1}$ fonksiyonu, $g$ fonksiyonunun hangi kısıtlamasıdır?

(d) Genel olarak ispatlayın: $f$ fonksiyonunun tanım kümesindeki her $x$ için $g(f(x)) = x$ ise $f$ birebirdir.
:::

::: exercise exr:finv-cubic {level=3}
$f(x) = x^3 + 3x^2 + 3x + 5$ olsun.

(a) Uygun $p$ ve $q$ sayılarıyla $f(x) = (x + p)^3 + q$ yazın.

(b) $f$ fonksiyonunun birebir olduğunu gösterin ve $f^{-1}$ fonksiyonunu bulun.

(c) $f^{-1}(12)$ ve $f^{-1}(4)$ değerlerini bulun.
:::

::: exercise exr:finv-herschel {level=4 source=miller2026trig}
1813'te John Herschel, ters fonksiyon için $-1$ üssünü kullanmaya başladı. Bu alıştırma, bu işaretin Bölüm 5'teki yinelemelere neden uyduğunu gösterir. $f$, tanım kümesi $A$ ve görüntü kümesi $A$ olan birebir bir fonksiyon olsun. $n \ge 1$ için $f^{-n} = (f^{-1})^n$ olsun, yani $f^{-1}$ fonksiyonunun $n$. yinelemesi.

(a) Her $n \ge 1$ için $f^n$ fonksiyonunun birebir olduğunu ve $(f^n)^{-1} = f^{-n}$ olduğunu ispatlayın.

(b) $m \ge n \ge 1$ için $f^m \circ f^{-n} = f^{m - n}$ olduğunu ispatlayın.

(c) $f(x) = 2x + 1$ olsun. Pozitif, sıfır ve negatif her tam sayı $n$ için $f^n(x) + 1 = 2^n (x + 1)$ olduğunu gösterin.

(d) $f(x) = 2x$ için bir an $f^{-1}(x)$ ifadesini $\frac{1}{f(x)}$ olarak okuyun. O zaman $x = 2$ için $f\big(f^{-1}(x)\big) \ne x$ olduğunu gösterin. Yinelemelerin hangi kuralı bozulur?
:::

## Konuşalım

1. Günlük hayattan geri alınabilen ve geri alınamayan süreçlere örnekler verin. Farkı yaratan nedir?
2. Birebir bir fonksiyonun tersinin olması için neden hem tanım kümesine hem de görüntü kümesine ihtiyaç vardır? Görüntü kümesini unutursak ne yanlış olur?
3. Düşey doğru testi ile yatay doğru testi birbirine benziyor. $y = x$ doğrusuna göre yansıma aracılığıyla bu iki test nasıl ilişkilidir?
4. Tersini elde etmek için bir fonksiyonu kısıtladığınızda bir seçim yaparsınız. Karekök için bu seçimi kim yapar? Başka bir seçim de yararlı olabilir mi?
