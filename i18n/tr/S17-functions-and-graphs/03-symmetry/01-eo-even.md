---
title: "Çift fonksiyonlar"
source: content/S17-functions-and-graphs/03-symmetry/01-eo-even.md
source_hash: "4989d259"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = x^2$ grafiğinin çizildiği kâğıdı $y$ ekseni boyunca katlayın. Parabolün sol yarısı sağ yarısının tam üzerine düşer. $(-2, 4)$ noktası $(2, 4)$ noktasıyla, $(-3, 9)$ noktası $(3, 9)$ noktasıyla çakışır. Nedeni $(-x)^2 = x^2$ kuralıdır: $x$ ve $-x$ girdileri aynı çıktıyı verir. Bu kısımda bu özelliğe sahip fonksiyonlara ad veriyoruz ve bunun grafik için ne anlama geldiğini ispatlıyoruz.

## Tanım

Önce tanım kümesi için bir koşula ihtiyacımız var. $f$ fonksiyonu 2'yi kabul edip $-2$'yi kabul etmiyorsa $f(2)$ ile $f(-2)$'yi karşılaştıramayız.

::: definition def:eo-symmetric-domain (Simetrik küme)
Bir $D$ gerçek sayı kümesinde, $D$ içindeki her $x$ için $-x$ de $D$ içindeyse bu küme simetriktir.
:::

$\mathbb{R}$, $[-3, 3]$, $(-1, 1)$ ve “$x \ne 0$ olan bütün $x$” kümeleri simetriktir. $[0, \infty)$ ve $[-1, 2]$ kümeleri simetrik değildir.

::: definition def:eo-even (Çift fonksiyon)
$f$, tanım kümesi $D$ simetrik olan bir fonksiyon olsun. $D$ içindeki her $x$ için $f(-x) = f(x)$ ise $f$ çifttir.
:::

Bu türden fonksiyonlara **çift fonksiyon**lar denir. $x^2$, $x^4$, $x^6$, sabit bir fonksiyon, $\frac{1}{x^2 + 1}$ ve $\frac{1}{x^2}$ fonksiyonları çifttir. Örneğin her $x$ için $\frac{1}{(-x)^2 + 1} = \frac{1}{x^2 + 1}$ olur. S10'daki $|x|$ mutlak değeri de çifttir, çünkü $|-x| = |x|$. Bölüm 4 bunu inceler.

## Çift bir fonksiyonun grafiği

$y$ eksenine göre yansıma, $(p, q)$ noktasını $(-p, q)$ noktasına gönderir. Bu yansıma bir nokta kümesini kendi üzerine gönderiyorsa, kümenin $y$ eksenine göre simetrik olduğunu söyleriz.

::: theorem thm:eo-even-graph (Çift bir fonksiyonun grafiği)
$f$, tanım kümesi simetrik olan bir fonksiyon olsun. $f$, ancak ve ancak grafiği $y$ eksenine göre simetrikse çifttir: grafiğin her $(p, q)$ noktası için $(-p, q)$ noktası da grafik üzerindedir.
:::

::: proof
$f$ çift olsun ve $(p, q)$ grafik üzerinde olsun. O zaman $q = f(p)$ olur. $-p$ sayısı tanım kümesindedir ve $f(-p) = f(p) = q$ olur. Yani $(-p, q)$ grafik üzerindedir.

Şimdi grafiğin bu özelliğe sahip olduğunu varsayalım ve $x$ tanım kümesinde olsun. $(x, f(x))$ noktası grafik üzerindedir, dolayısıyla $(-x, f(x))$ noktası da grafik üzerindedir. Grafiğin $-x$ üzerindeki noktasının yüksekliği $f(-x)$ olduğundan $f(-x) = f(x)$ olur. Böylece $f$ çifttir.
:::

Bölüm 2'nin diliyle, $f$ ancak ve ancak $f(-x) = f(x)$ ise, yani grafiğin $y$ eksenine göre simetriği olan $y = f(-x)$ grafiği, grafiğin kendisiyse çifttir (@thm:tr-mirror-y).

::: example ex:eo-quartic
$f(x) = x^4 - 4x^2 + 3$ olsun. O zaman $f(-x) = (-x)^4 - 4(-x)^2 + 3 = x^4 - 4x^2 + 3 = f(x)$ olur, çünkü $-x$'in çift kuvveti, $x$'in aynı kuvvetine eşittir. Yani $f$ çifttir. @fig:eo-even grafiği gösteriyor. Kökleri $u = x^2$ değişken değiştirmesiyle buluruz: $u^2 - 4u + 3 = (u - 1)(u - 3)$, dolayısıyla $x^2 = 1$ ya da $x^2 = 3$ olur. Kökler $\pm 1$ ve $\pm\sqrt3$'tür. Teoremin öngördüğü gibi çiftler hâlinde gelirler.
:::

::: figure fig:eo-even {fig=s17-eo-even width=0.8}
$y = x^4 - 4x^2 + 3$ çift fonksiyonu. $y$ eksenine göre yansıma grafiği kendi üzerine gönderir. $\pm1$ ve $\pm\sqrt3$ kökleri çiftler hâlinde gelir, en alçak iki nokta da öyle.
:::

## İşin yarısı

Teorem emek kazandırır. Çift bir fonksiyonu çizmek için grafiği $x \ge 0$ için çizin ve onu $y$ eksenine göre yansıtın. Çift bir fonksiyonun değerlerini bulmak için bunları $x \ge 0$ için bulun. $f$'nin görüntü kümesi, tanım kümesinin $x \ge 0$ olan kısmında $f$'nin görüntü kümesidir, çünkü $f(-x)$, $f(x)$ değerini yineler.

::: example ex:eo-bump
$f(x) = \frac{1}{x^2 + 1}$ olsun. Fonksiyon çifttir, bu yüzden $x \ge 0$ için inceleriz. Orada $x$ büyüdükçe $x^2 + 1$ büyür, dolayısıyla kesir küçülür. $x = 0$ iken değeri 1'dir ve pozitif kalır. $0 < y \le 1$ için $x = \sqrt{\frac1y - 1}$ girdisi $f(x) = y$ verir. Yani görüntü kümesi $(0, 1]$'dir. Grafik, tepesi $(0, 1)$ noktasında olan bir tümsektir ve iki yanda aynıdır.
:::

## Çift olmayan fonksiyonlar

Bir fonksiyonun çift olduğunu ispatlamak için tanım kümesindeki her $x$ için $f(-x) = f(x)$ olduğunu göstermeliyiz. Çift olmadığını ispatlamak için $f(-x) \ne f(x)$ olan tek bir $x$ yeter.

::: example ex:eo-not-even
(a) $\mathbb{R}$ üzerinde $f(x) = x^2 + 2x$ olsun. O zaman $f(1) = 3$ ve $f(-1) = -1$ olur. Yani $f$ çift değildir. Grafiği, ekseni $x = 0$ değil $x = -1$ olan bir paraboldür.

(b) $g(x) = x^2$ fonksiyonunu $[-1, 2]$ tanım kümesinde alalım. Tanım kümesi simetrik değildir: $g$, 2'yi kabul eder ama $-2$'yi kabul etmez. Yani $g$, kuralı çift bir fonksiyonun kuralı olsa da çift değildir. @fig:eo-not-even iki durumu da gösteriyor.
:::

::: figure fig:eo-not-even {fig=s17-eo-not-even width=1}
Çift olmayan iki fonksiyon. (a) $y = x^2 + 2x$: $1$ ve $-1$ üzerindeki noktaların yükseklikleri farklıdır. (b) $[-1, 2]$ üzerinde $y = x^2$: tanım kümesi simetrik değildir ve grafiğin $(1, 2]$ üzerindeki kısmının $y$ eksenine göre simetriği grafikte yoktur.
:::

::: pitfall pit:eo-one-pair (Bir nokta çifti ispat değildir)
$f(x) = x^2 + x^3 - x$ fonksiyonunda $f(1) = 1$ ve $f(-1) = 1$'dir. Bu, fonksiyonu çift yapmaz: $f(2) = 10$ ama $f(-2) = -2$'dir. 1 ve $-1$ gibi iki girdide değerlerin eşit olması hiçbir şeyi ispatlamaz. Çift olduğunun ispatı, tanım kümesindeki herhangi bir $x$ için yapılmalıdır.
:::

::: check chk:eo-even
1. En geniş tanım kümelerinde bunlardan hangileri çifttir: $3x^2 - 5$, $x^2 - x$, $\frac{2}{x^4 + 1}$, $\sqrt{x}$, $\sqrt{9 - x^2}$?
2. Çift bir $f$ fonksiyonunda $f(4) = -7$ ve $f(-1) = 2$'dir. $f(-4)$ ve $f(1)$ değerlerini bulun.
3. Çift bir fonksiyonun grafiği $(3, 5)$ ve $(-2, 0)$ noktalarından geçiyor. Grafiğin iki noktasını daha söyleyin.
4. $\mathbb{R}$ üzerinde $f(x) = 6$ sabit fonksiyonu çift midir? $[0, 1]$ tanım kümesinde çift midir?
:::
