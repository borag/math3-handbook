---
title: Kareler
source: content/S12-geometry-and-transformations/07-squares-and-roots/01-sqr-squares.md
source_hash: "d40648b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $x$ sayısının karesi $x^2 = x \cdot x$ olur. Bu, $x$ sayısının üssü 2 olan kuvvetidir. Adı geometriden gelir. Kenarı $s$ olan bir karenin alanı $s \cdot s = s^2$ olur. @fig:sqr-area, kenarları 1'den 5'e kadar olan kareleri birim karelere bölünmüş olarak gösteriyor. Kenarı 4 olan bir kare, 4 satırdır ve her satırda 4 birim kare vardır. Bu yüzden alanı $4^2 = 16$ olur.

::: figure fig:sqr-area {fig=s12-sqr-area width=0.85}
Kenarları 1, 2, 3, 4 ve 5 olan kareler. Kenarı $n$ olan bir kare, $n$ satırdır ve her satırda $n$ birim kare vardır. Bu yüzden alanı $n^2$ olur.
:::

Doğal sayıların kareleri $0, 1, 4, 9, 16, 25, 36$ gibi devam eder. Bunlara kare sayı ya da tam kare sayı denir. Bu bölümün her kısmında onları kullanırsınız, bu yüzden bilmek işinize yarar. Tablo, $11^2$ ile $20^2$ arasındaki kareleri veriyor.

| $n$ | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $n^2$ | 121 | 144 | 169 | 196 | 225 | 256 | 289 | 324 | 361 | 400 |

İki bilgi tabloyu hiç emek harcamadan uzatır. Birincisi, $(10n)^2 = 100\, n^2$ olur. Bu yüzden $30^2 = 900$ ve $120^2 = 14\,400$ bulunur. İkincisi, $\left(\frac{n}{10}\right)^2 = \frac{n^2}{100}$ olur. Bu yüzden $1.3^2 = 1.69$ ve $0.7^2 = 0.49$ bulunur. Bir sayıya bir sıfır daha eklenince karesine iki sıfır daha eklenir.

## Negatif sayıların kareleri

Negatif bir sayının da karesi vardır. İşaret kuralına göre iki negatif sayının çarpımı pozitiftir. Bu yüzden $(-3)^2 = (-3) \cdot (-3) = 9$ olur. Parantezlere dikkat edin: $-3^2$ ifadesi $-(3^2) = -9$ demektir, çünkü kuvvet eksi işaretinden önce gelir.

::: proposition prop:sqr-square-nonneg (Hiçbir kare negatif değildir)
Her $x$ sayısı için $x^2 \ge 0$ olur. Ayrıca $x^2 = 0$ yalnızca $x = 0$ için doğrudur.
:::

::: proof
$x > 0$ ise $x \cdot x$ iki pozitif sayının çarpımıdır, dolayısıyla pozitiftir. $x < 0$ ise $x \cdot x$ iki negatif sayının çarpımıdır, dolayısıyla o da pozitiftir. $x = 0$ ise $x^2 = 0 \cdot 0 = 0$ olur.
:::

Bir sayının ve ters işaretlisinin karesi aynıdır, çünkü $(-x)^2 = (-x) \cdot (-x) = x \cdot x = x^2$ olur. @fig:sqr-negative, kare almayı bir sayı doğrusundan ötekine giden oklar olarak gösteriyor. $-3$'ten ve $3$'ten çıkan oklar aynı noktada, 9'da biter.

::: figure fig:sqr-negative {fig=s12-sqr-negative width=0.85}
Üstteki doğrudaki her $x$ sayısı, alttaki doğrudaki karesi $x^2$'ye gider. $-3$'ten ve $3$'ten çıkan oklar 9'da, $-2$'den ve $2$'den çıkan oklar 4'te biter. Hiçbir ok 0'ın solunda bitmez.
:::

## Kesirlerin ve ondalık gösterimlerin kareleri

Bir kesrin karesini almak için payın ve paydanın karesini alın: $\left(\frac{p}{q}\right)^2 = \frac{p}{q} \cdot \frac{p}{q} = \frac{p^2}{q^2}$ olur. @fig:sqr-fraction bunu alanlarla gösteriyor. (a)'da bir birim kare 3 satıra bölünmüştür ve her satırda 3 eşit parça vardır. Kenarı $\frac{2}{3}$ olan kare, 2 satırın her birinde 2 parçayı kaplar. Bu, 9 parçanın 4'üdür. Bu yüzden $\left(\frac{2}{3}\right)^2 = \frac{4}{9}$ olur.

::: figure fig:sqr-fraction {fig=s12-sqr-fraction width=0.7}
(a) Kenarı $\frac{2}{3}$ olan kare, birim karenin 9 parçasının 4'ünü kaplar. (b) Kenarı $0.3$ olan kare, birim karenin 100 parçasının 9'unu kaplar.
:::

Buradaki ondalık gösterimleri, paydası 10, 100 ya da 1000 olan kesirlerle yazabiliriz. @fig:sqr-fraction (b)'de kenar $0.3 = \frac{3}{10}$ olur. Bu yüzden alan $\frac{9}{100} = 0.09$ olur. Karenin ondalık basamak sayısı, sayınınkinin iki katıdır.

::: example ex:sqr-squares (Kesirlerin ve ondalık gösterimlerin kareleri)
$$
\left(\frac{3}{4}\right)^2 = \frac{9}{16}, \qquad \left(-\frac{5}{2}\right)^2 = \frac{25}{4}, \qquad 0.4^2 = 0.16, \qquad 1.2^2 = 1.44, \qquad 0.05^2 = 0.0025.
$$
:::

::: pitfall pit:sqr-decimal (0.3'ün karesi 0.9 değildir)
Öğrenciler sık sık $0.3^2 = 0.9$ yazar. Ama $0.9$ sayısı $3 \cdot 0.3$ olur, $0.3 \cdot 0.3$ değil. @fig:sqr-fraction (b), kenarı $0.3$ olan karenin 100 küçük parçanın yalnızca 9'unu kapladığını gösteriyor. 0 ile 1 arasındaki bir sayının karesi, sayının kendisinden küçüktür.
:::

Dikkat kutusunun son cümlesi, $0 < x < 1$ olan her $x$ sayısı için doğrudur. $x < 1$ eşitsizliğinin iki tarafını pozitif $x$ sayısıyla çarpın. $x \cdot x < x \cdot 1$ bulursunuz, yani $x^2 < x$ olur. $x > 1$ için aynı adım $x^2 > x$ verir.

## Daha büyük sayının karesi daha büyüktür

0 ya da pozitif sayılarda karelerin sıralaması, sayıların sıralamasıyla aynıdır. Bu bilgi, bütün bölümün temelidir.

::: proposition prop:sqr-order (Kareler sıralamayı korur)
$0 \le x < y$ olsun. O zaman $x^2 < y^2$ olur.
:::

@fig:sqr-bigger nedeni gösteriyor. Kenarı $y$ olan kare, kenarı $x$ olan kareyi içerir ve geriye bir şerit kalır. Şeridin alanı 0'dan büyüktür. İspat aynı şeyi sayılarla söyler.

::: figure fig:sqr-bigger {fig=s12-sqr-bigger width=0.4}
Kenarı $y$ olan kare, kenarı $x$ olan kare ile bir şeritten oluşur. Bu yüzden $y^2$, $x^2$'den büyüktür.
:::

::: proof
$x < y$ eşitsizliğinin iki tarafını $x \ge 0$ sayısıyla çarpın. $x \cdot x \le x \cdot y$ bulursunuz. İşaret $<$ değil $\le$ olur, çünkü $x$ 0 olabilir. Sonra $y > 0$ olur, çünkü $y > x \ge 0$ doğrudur. $x < y$ eşitsizliğinin iki tarafını $y$ ile çarpın. $x \cdot y < y \cdot y$ bulursunuz. İki sonucu birleştirin:
$$
x^2 = x \cdot x \le x \cdot y < y \cdot y = y^2.
$$
Böylece $x^2 < y^2$ olur.
:::

$0 \le x$ koşulu gereklidir. $x = -5$ ve $y = 2$ için $x < y$ olur ama $x^2 = 25$ sayısı $y^2 = 4$ sayısından büyüktür.

::: check chk:sqr-squares
1. $(-6)^2$, $-6^2$, $\left(\frac{2}{5}\right)^2$ ve $0.6^2$ değerlerini hesaplayın.
2. Hangi iki sayının karesi 64'tür?
3. $0.1^2$ sayısı $0.1$'den büyük mü, küçük mü? Hesap makinesi kullanmadan açıklayın.
4. Hesaplamadan söyleyin: $3.9^2$ ve $4.1^2$ sayılarından hangisi daha büyüktür? Bu kısmın hangi sonucunu kullandınız?
:::
