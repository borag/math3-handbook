---
title: "$y = x^2$ ve $y = ax^2$ fonksiyonlarının grafikleri"
source: content/S15-polynomials-and-quadratic-equations/09-parabolas/01-par-basic.md
source_hash: "28d242eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $x$ sayısı için tek bir $y$ sayısı veren kurala fonksiyon denir. $y = 2x + 1$ kuralı, grafiği bir doğru olan bir fonksiyondur. Bu bölümde kuralın içinde bir kare var.

::: definition def:par-quadratic-function (İkinci dereceden fonksiyon)
$a$, $b$, $c$ sayıları ve $a \ne 0$ olmak üzere $f(x) = ax^2 + bx + c$ kuralına **ikinci dereceden fonksiyon** denir. Buna karesel fonksiyon da denir. Grafiği, $y = ax^2 + bx + c$ eşitliğini sağlayan bütün $(x, y)$ noktalarının kümesidir.
:::

$f(x) = x^2$, $f(x) = -3x^2 + 1$ ve $f(x) = \frac{1}{2}x^2 - x + 4$ fonksiyonları ikinci derecedendir. $f(x) = 5x - 2$ fonksiyonu ikinci dereceden değildir, çünkü $a = 0$. $f(x) = x^3$ fonksiyonu da ikinci dereceden değildir. $x = 2$ noktasındaki değere $f(2)$ deriz: $f(x) = x^2 - x$ için $f(2) = 4 - 2 = 2$.

## $y = x^2$ fonksiyonunun grafiği

En basit durumla başlıyoruz. Bir tablo bazı noktaları verir.

| $x$ | $-3$ | $-2$ | $-1$ | $-\frac{1}{2}$ | $0$ | $\frac{1}{2}$ | $1$ | $2$ | $3$ |
|---|---|---|---|---|---|---|---|---|---|
| $y = x^2$ | 9 | 4 | 1 | $\frac{1}{4}$ | 0 | $\frac{1}{4}$ | 1 | 4 | 9 |

Noktaları işaretler ve düzgün bir eğriyle birleştiririz (@fig:par-table). $x = 0$ yakınında $x^2$ değerleri küçüktür: $0.1^2 = 0.01$ ve $0.01^2 = 0.0001$. Bu yüzden eğri altta düzdür. V harfindeki gibi keskin bir köşesi yoktur.

::: figure fig:par-table {fig=s15-par-table width=0.7}
Tablodaki noktalar ve bu noktalardan geçen $y = x^2$ grafiği. Grafik $y$ eksenine göre simetriktir ve en alçak noktası orijindir. Kesikli doğru parçaları $(-2, 4)$ ile $(2, 4)$ noktalarını ve $(-1, 1)$ ile $(1, 1)$ noktalarını birleştirir.
:::

Tablo üç özelliği gösteriyor. Bunları yalnızca tablodaki noktalar için değil, bütün $x$ değerleri için ispatlarız.

::: proposition prop:par-square-graph ($y = x^2$ fonksiyonunun grafiği)
1. Her $x$ için $x^2 \ge 0$ olur ve $x^2 = 0$ yalnızca $x = 0$ için doğrudur. Yani $(0, 0)$ grafiğin en alçak noktasıdır.
2. $(x, y)$ grafikte ise $(-x, y)$ de grafiktedir. Yani grafik, $y$ eksenine göre simetriktir.
3. $0 \le u < v$ ise $u^2 < v^2$ olur. Yani $y$ ekseninin sağında grafik yükselir, solunda alçalır.
:::

::: proof
1. Bir kare hiçbir zaman negatif değildir ve 0'dan farklı iki sayının çarpımı 0 olmaz.

2. $y = x^2$ ise $(-x)^2 = x^2 = y$ olur. Yani $(-x, y)$ noktası denklemi sağlar.

3. İki kare farkına göre (Bölüm 4) $v^2 - u^2 = (v - u)(v + u)$ olur. Burada $v - u > 0$ ve $v + u > 0$ olur, çünkü $v > u \ge 0$. Yani çarpım pozitiftir ve $v^2 > u^2$ olur. 2. maddeye göre grafiğin $y$ ekseninin solundaki kısmı, sağındaki kısmının simetriğidir. Bu yüzden orada $x$ büyüdükçe grafik alçalır.
:::

3\. madde ayrıca grafiğin bir daha hiç düzleşmediğini söyler. Değerler gittikçe daha hızlı büyür: $x = 1$ ile $x = 2$ arasında değer 3, $x = 2$ ile $x = 3$ arasında 5, $x = 3$ ile $x = 4$ arasında 7 artar.

## Parabol, tepe noktası ve eksen

::: definition def:par-parabola (Parabol)
İkinci dereceden bir fonksiyonun grafiğine **parabol** denir.
:::

::: definition def:par-vertex (Tepe noktası ve eksen)
Bir parabolün en alçak ya da en yüksek noktasına **tepe noktası** denir. Tepe noktasından geçen düşey doğru, parabolün **simetri ekseni**dir.
:::

$y = x^2$ için tepe noktası $(0, 0)$ ve simetri ekseni $y$ ekseni, yani $x = 0$ doğrusudur. Kısım 3, her parabolün bir tepe noktası olduğunu ve her parabolün simetri eksenine göre simetrik olduğunu gösterir.

*Parabol* sözcüğü Yunancadır. Yunan geometriciler eğriyi bir koninin kesiti olarak buldu ve Pergeli Apollonios, yaklaşık MÖ 200'de, kullandığımız adı ona verdi [@heath1921].

## $y = ax^2$ fonksiyonunun grafiği

Şimdi $a \ne 0$ sayısıyla çarpalım. Her $x^2$ değeri $a$ ile çarpılır:

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
|---|---|---|---|---|---|
| $y = x^2$ | 4 | 1 | 0 | 1 | 4 |
| $y = 2x^2$ | 8 | 2 | 0 | 2 | 8 |
| $y = \frac{1}{2}x^2$ | 2 | $\frac{1}{2}$ | 0 | $\frac{1}{2}$ | 2 |
| $y = -x^2$ | $-4$ | $-1$ | 0 | $-1$ | $-4$ |

$y = 2x^2$ grafiği her $x$ için $y = x^2$ grafiğinin iki katı yüksekliktedir, bu yüzden daha dar görünür. $y = \frac{1}{2}x^2$ grafiği yarı yüksekliktedir, bu yüzden daha geniş görünür. $y = -x^2$ grafiği, $y = x^2$ grafiğinin $x$ eksenine göre simetriğidir: aşağı doğru açılır (@fig:par-family).

::: figure fig:par-family {fig=s15-par-family width=0.8}
$y = \frac{1}{2}x^2$, $y = x^2$, $y = 2x^2$ ve $y = -x^2$ grafikleri. Hepsinin tepe noktası $(0, 0)$ ve ekseni $x = 0$ doğrusudur. Daha büyük bir $a$ daha dar bir grafik verir. $y = -x^2$ grafiği, $y = x^2$ grafiğinin $x$ eksenine göre simetriğidir.
:::

::: proposition prop:par-ax2 ($y = ax^2$ fonksiyonunun grafiği)
$a \ne 0$ olsun. $y = ax^2$ grafiğinin tepe noktası $(0, 0)$ ve simetri ekseni $x = 0$ doğrusudur.

1. $a > 0$ ise parabol yukarı doğru açılır: $(0, 0)$ en alçak noktasıdır.
2. $a < 0$ ise parabol aşağı doğru açılır: $(0, 0)$ en yüksek noktasıdır.
3. $0 < a < a'$ ise her $x \ne 0$ için $ax^2 < a'x^2$ olur: $y = a'x^2$ grafiği, tepe noktası dışında $y = ax^2$ grafiğinin yukarısındadır.
:::

::: proof
Her $x$ için $(-x)^2 = x^2$ olur, yani $a(-x)^2 = ax^2$ ve grafik $x = 0$ doğrusuna göre simetriktir.

1. $a > 0$ ve $x \ne 0$ ise $x^2 > 0$ olduğundan $ax^2 > 0$ olur. $x = 0$ için değer 0'dır. Yani 0 en küçük değerdir ve yalnızca $x = 0$ için alınır.

2. $a < 0$ ve $x \ne 0$ ise $ax^2 < 0$ olur. Yani 0 en büyük değerdir ve yalnızca $x = 0$ için alınır.

3. $x \ne 0$ için $a'x^2 - ax^2 = (a' - a)x^2$ olur. İki çarpan da pozitiftir, bu yüzden fark pozitiftir.
:::

Yani $a$'nın işareti yönü, mutlak değeri genişliği belirler. $a < 0$ için aynısı $\lvert a \rvert$ ile geçerlidir: $y = -2x^2$ grafiği $y = 2x^2$ grafiğinin $x$ eksenine göre simetriğidir ve $y = -x^2$ grafiğinden daha dardır.

::: pitfall pit:par-minus-square
$y = -x^2$ grafiği, $y = (-x)^2$ grafiği değildir. Birincisi $-(x^2)$ demektir: $x = 3$ için değeri $-9$'dur. İkincisi $(-x)^2 = x^2$ demektir: $x = 3$ için değeri $9$'dur. $y = (-x)^2$ grafiği, $y = x^2$ grafiğidir.
:::

::: pitfall pit:par-not-semicircle
Parabol bir çemberin yarısı değildir. Yarım çemberin iki ucu düşeydir ama parabol sonsuza kadar yukarı çıkar ve hiçbir zaman düşey olmaz. Tepe noktasından uzakta, $y = x^2$ eğrisinin iki kolu diktir ama yine de eğridir.
:::

::: check chk:par-basic
1. Hangi fonksiyonlar ikinci derecedendir? İkinci dereceden olanlar için $a$, $b$ ve $c$ değerlerini verin. (a) $f(x) = 3 - x^2$ (b) $f(x) = (x + 1)^2 - x^2$ (c) $f(x) = x(2x - 5)$.
2. $y = -\frac{1}{2}x^2$ için $x = -4, -2, 0, 2, 4$ değerlerinden bir tablo yapın. Parabol yukarı mı aşağı mı açılır?
3. En dardan en genişe doğru sıralayın: $y = 3x^2$, $y = \frac{1}{3}x^2$, $y = -x^2$.
4. $(-5, 50)$ noktası $y = 2x^2$ grafiğinde midir? $y$ koordinatı 50 olan hangi başka nokta grafiktedir?
:::
