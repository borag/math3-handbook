---
title: "Rasyonel fonksiyonlar ve çarpmaya göre ters"
source: content/S17-functions-and-graphs/11-rational-functions/01-rfn-reciprocal.md
source_hash: "812337d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki polinomun bölümü genel olarak bir polinom değildir. Bölümler yeni bir fonksiyon ailesi verir. $\frac{m}{n}$ kesirlerinin tam sayıların ötesinde yeni sayılar vermesi gibi.

## Rasyonel fonksiyonlar

::: definition def:rfn-rational (Rasyonel fonksiyon)
$f$'nin tanım kümesindeki her $x$ için şu eşitliği sağlayan, $q$ sıfır polinomu olmamak üzere $p$ ve $q$ polinomları varsa $f$ fonksiyonuna rasyonel fonksiyon denir:
$$ f(x) = \frac{p(x)}{q(x)} $$
Bir problem başka türlü söylemedikçe tanım kümesi en geniş tanım kümesidir: $q(x) \ne 0$ olan bütün gerçek $x$ sayıları.
:::

Yani **rasyonel fonksiyon**lar, Bölüm 7'deki cebirsel kesirlerin fonksiyon olarak okunmuş hâlidir. Her $p$ polinomu, $q = 1$ alınarak bir rasyonel fonksiyondur. $\frac{30t}{t + 20}$ derişimi, Bölüm 1'deki $\frac{x}{x^2 + 1}$ fonksiyonu ve $\frac{x^3 - 1}{x^2 - 4}$ rasyonel fonksiyonlardır. $\frac{1}{\sqrt{x}}$ fonksiyonu rasyonel değildir, $|x|$ de değildir. Bu iki sonucu burada ispatlamıyoruz.

@thm:rft-at-most-n gereği, $q$ paydasının en çok $n$ kökü vardır. Burada $n$, paydanın derecesidir. Bu yüzden bir rasyonel fonksiyonun en geniş tanım kümesi, bütün doğrudan en çok $n$ sayının çıkarılmasıyla elde edilir.

::: example ex:rfn-domain (En geniş tanım kümeleri)
(a) $\frac{2x - 1}{x^2 - 5x + 6}$: payda $(x - 2)(x - 3)$ olduğundan tanım kümesi 2 ve 3 dışındaki bütün gerçek $x$ sayılarıdır.

(b) $\frac{x}{x^2 + 1}$: payda en az 1 olduğundan tanım kümesi $\mathbb{R}$'dir.

(c) $\frac{x^2 - 1}{x - 1}$: tanım kümesi $x \ne 1$ olan bütün $x$ sayılarıdır. Bu $x$ sayıları için değer $x + 1$'dir ama fonksiyon $x + 1$ polinomu değildir, çünkü 1'de değeri yoktur. Kısım 2 eksik noktaya boşluk der.
:::

## $\frac1x$ fonksiyonu

Polinom olmayan en basit rasyonel fonksiyon, tanım kümesi $x \ne 0$ olan $f(x) = \frac1x$ fonksiyonudur. Bu fonksiyon her sayıyı çarpmaya göre tersine götürür.

::: proposition prop:rfn-reciprocal (1/x fonksiyonu)
$x \ne 0$ için $f(x) = \frac1x$ olsun.

1. $f$ tek fonksiyondur ve her $x \ne 0$ için $f(f(x)) = x$ olur.
2. $f$, $(0, \infty)$ üzerinde azalandır ve $(-\infty, 0)$ üzerinde azalandır.
3. $f$'nin görüntü kümesi $y \ne 0$ olan bütün $y$ sayılarıdır.
4. Her $M > 0$ için: $0 < |x| < \frac1M$ ise $|f(x)| > M$ olur, $|x| > M$ ise $|f(x)| < \frac1M$ olur.
:::

::: proof
1. $f(-x) = \frac{1}{-x} = -\frac1x = -f(x)$ ve $f(f(x)) = \frac{1}{1/x} = x$.

2. $0 < a < b$ olsun. O zaman $f(a) - f(b) = \frac1a - \frac1b = \frac{b - a}{ab} > 0$ olur, çünkü $b - a > 0$ ve $ab > 0$. Yani $f(a) > f(b)$. $a < b < 0$ için aynı hesap işler, çünkü yine $ab > 0$.

3. $\frac1x$ değeri hiçbir zaman 0 olmaz, çünkü $x \cdot \frac1x = 1$. $y \ne 0$ için $x = \frac1y$ sayısı $f(x) = y$ eşitliğini sağlar.

4. $0 < |x| < \frac1M$ ise $|f(x)| = \frac{1}{|x|} > M$. $|x| > M$ ise $|f(x)| = \frac{1}{|x|} < \frac1M$.
:::

1\. madde, $f$'nin kendisinin ters fonksiyonu olduğunu söyler (@prop:finv-self). Bu yüzden grafiğin $y = x$ doğrusuna göre simetriği yine kendisidir. En önemli özellik 4. maddedir. 0'ın yakınında değerler mutlak değerce büyüktür, 0'dan uzakta küçüktür. Grafik pozitif $y$ ekseni boyunca yukarı çıkar, negatif $y$ ekseni boyunca aşağı iner ve iki uçta da $x$ eksenine yaklaşır. Eksenlerin hiçbiriyle kesişmez. Bu eğri bir hiperboldür ve iki parçasına kolları denir.

$g(x) = \frac{1}{x^2}$ fonksiyonu 0'ın yakınında ve uzağında aynı biçimde davranır, yalnızca bir farkla. Çift ve pozitiftir, bu yüzden iki kolu da $x$ ekseninin yukarısındadır. @fig:rfn-reciprocal iki grafiği gösteriyor.

::: figure fig:rfn-reciprocal {fig=s17-rfn-reciprocal width=1}
(a) $y = \frac1x$ grafiği. Bir kolu düzlemin birinci bölgesinde, bir kolu üçüncü bölgesindedir ve noktalı $y = x$ doğrusu simetri doğrusudur. (b) $y = \frac{1}{x^2}$ grafiği. İki kolu da $x$ ekseninin yukarısındadır ve grafik $y$ eksenine göre simetriktir.
:::

## Ötelenmiş hiperboller

Bölüm 2'de $\frac{x + 1}{x - 2} = 1 + \frac{3}{x - 2}$ yazmıştık (@ex:tr-fraction-moved). Bunun grafiği, $\frac1x$ grafiğinin düşey olarak 3 katına uzatılıp 2 birim sağa ve 1 birim yukarı ötelenmiş hâlidir. Aynısı iki birinci dereceden polinomun her bölümü için işler.

::: proposition prop:rfn-moebius (Birinci dereceden polinomların bölümü)
$c \ne 0$ olmak üzere $f(x) = \frac{ax + b}{cx + d}$ olsun ve $D = ad - bc$ alalım. O zaman her $x \ne -\frac{d}{c}$ için
$$ f(x) = \frac{a}{c} - \frac{D}{c^2} \cdot \frac{1}{x + \frac{d}{c}}. $$
$D \ne 0$ ise $f$'nin grafiği, $\frac1x$ grafiğinin $\frac{|D|}{c^2}$ çarpanıyla uzatılmış, $D > 0$ olduğunda $x$ eksenine göre yansıtılmış ve merkezi $\left(-\frac dc, \frac ac\right)$ noktası olacak biçimde ötelenmiş hâlidir. $D = 0$ ise $f$, tanım kümesinde $\frac ac$ sabit değerini alır.
:::

::: proof
$ax + b$ ifadesini $cx + d$ ifadesine bölün. Bölüm $\frac ac$ sayısıdır ve şu eşitlik vardır:
$$ ax + b = \frac ac (cx + d) + b - \frac{ad}{c} = \frac ac (cx + d) - \frac{D}{c}. $$
$cx + d = c\left(x + \frac dc\right)$ ifadesine bölün:
$$ f(x) = \frac ac - \frac{D}{c} \cdot \frac{1}{c\left(x + \frac dc\right)} = \frac ac - \frac{D}{c^2} \cdot \frac{1}{x + \frac dc}. $$
Bu, $A = -\frac{D}{c^2}$, $h = -\frac dc$ ve $k = \frac ac$ ile $A \cdot \frac{1}{x - h} + k$ biçimindedir ve dönüşümleri @thm:tr-combined verir. $D = 0$ ise ikinci terim 0'dır.
:::

$\left(-\frac dc, \frac ac\right)$ merkezi, $x = -\frac dc$ ve $y = \frac ac$ doğrularının kesiştiği noktadır. @thm:eo-centre gereği grafik bu noktaya göre simetriktir, çünkü $\frac{A}{t}$, $t$'ye göre tek fonksiyondur. @fig:rfn-moved içinde görüldüğü gibi grafik iki doğruya da yaklaşır.

::: figure fig:rfn-moved {fig=s17-rfn-moved width=0.6}
$y = \frac{3x - 1}{x - 2} = 3 + \frac{5}{x - 2}$ grafiği. Bu, $\frac1x$ grafiğinin düşey olarak 5 katına uzatılıp merkezi $(2, 3)$ olacak biçimde ötelenmiş hâlidir. Noktalı $x = 2$ ve $y = 3$ doğruları merkezde birbirini keser.
:::

::: example ex:rfn-moebius (Birinci dereceden polinomların bölümlerine üç örnek)
(a) $\frac{3x - 1}{x - 2}$: burada $3x - 1 = 3(x - 2) + 5$ olduğundan değer $3 + \frac{5}{x - 2}$'dir. Merkez $(2, 3)$'tür ve kollar, $\frac1x$'te olduğu gibi, merkezin sağ üstünde ve sol altındadır.

(b) $\frac{x}{1 - x}$: burada $x = -(1 - x) + 1$ olduğundan değer $-1 + \frac{1}{1 - x} = -1 - \frac{1}{x - 1}$'dir. Merkez $(1, -1)$'dir ve eksi işareti kolları yansıtır: kollar merkezin sol üstünde ve sağ altındadır.

(c) $\frac{2x + 4}{x + 2}$: burada $D = 2 \cdot 2 - 4 \cdot 1 = 0$'dır ve gerçekten $2x + 4 = 2(x + 2)$. Fonksiyon her $x \ne -2$ için 2 değerini alır. Grafiği, $(-2, 2)$ noktası çıkarılmış $y = 2$ doğrusudur.
:::

Önerme görüntü kümesini de verir. $D \ne 0$ ise $\frac{1}{x + d/c}$ terimi 0 dışındaki her değeri alır (@prop:rfn-reciprocal), bu yüzden $f$, $\frac ac$ dışındaki her değeri alır. Bu, $\frac{x + 1}{x - 2}$ için @ex:dom-range-fraction içinde bulduğumuz görüntü kümesidir.

::: pitfall pit:rfn-decreasing (Her kolda azalan)
$\frac1x$ fonksiyonu $(-\infty, 0)$ üzerinde ve $(0, \infty)$ üzerinde azalır. Aralıkları söylemeden “$\frac1x$ azalandır” demek ve sonra $-1 < 2$ eşitsizliğinden $\frac{1}{-1} > \frac12$ sonucunu çıkarmak yanlıştır. İki değeri karşılaştırmak için önce iki sayının aynı kolda olup olmadığını kontrol edin.
:::

::: check chk:rfn-reciprocal
1. $\frac{x + 3}{x^2 - 9}$, $\frac{1}{x^2 + 2x + 2}$ ve $\frac{x^2}{x^3 - x}$ ifadelerinin en geniş tanım kümesini bulun.
2. $\frac{2x + 5}{x + 1}$ ifadesini $k + \frac{A}{x - h}$ biçiminde yazın. Grafiğinin merkezini ve görüntü kümesini verin.
3. Hangi $x$ için $\frac{1}{x^2} > 100$ olur? Hangi $x$ için $\frac{1}{x^2} < 0.01$ olur?
:::
