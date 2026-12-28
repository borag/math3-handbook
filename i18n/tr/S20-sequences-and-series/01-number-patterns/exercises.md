---
title: Alıştırmalar
source: content/S20-sequences-and-series/01-number-patterns/exercises.md
source_hash: "8538f06b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:npt-first-terms {level=1}
Her dizinin ilk beş terimini yazın.

(a) $a_n = 3n - 1$ (b) $b_n = n^2 + 1$ (c) $c_n = (-1)^n n$ (d) $d_n = \frac{1}{n + 1}$
:::

::: exercise exr:npt-find-formula {level=1}
Her dizinin $n$. terimi için bir formül bulun.

(a) $4, 8, 12, 16, \dots$ (b) $10, 7, 4, 1, \dots$ (c) $\frac12, \frac23, \frac34, \frac45, \dots$ (d) $-1, 1, -1, 1, \dots$ (e) $2, 5, 10, 17, 26, \dots$
:::

::: exercise exr:npt-step-formula {level=1}
Tom'un 7 posta pulu var ve her ay 5 pul daha alıyor. Pullarının dizisinin ilk beş terimini, $n$. terim için bir formülü ve $a_{50}$ terimini yazın.
:::

::: exercise exr:npt-is-term {level=1}
(a) 150 sayısı, $a_n = 4n + 2$ dizisinin bir terimi midir? 152 bir terim midir?

(b) 72 sayısı, $b_n = n^2 - n$ dizisinin bir terimi midir? 80 bir terim midir?
:::

::: exercise exr:npt-table {level=1}
$3, 4, 7, 12, 19, 28$ dizisinin farklarını ve ikinci farklarını yazın. Sonra dizi için ikinci dereceden bir formül bulun.
:::

::: exercise exr:npt-dots-line {level=1}
$a_n = 10 - 3n$ dizisinin noktalarını $n = 1, \dots, 5$ için çizin. Noktalar hangi doğru üzerinde duruyor? Bu doğrunun eğimi kaçtır?
:::

::: exercise exr:npt-up-down {level=1}
Hangi diziler artan, hangileri azalan, hangileri ikisi de değildir?

(a) $5 - 2n$ (b) $\frac{1}{n^2}$ (c) $n^2 - 4n$ (d) $\frac{n - 1}{n}$
:::

::: exercise exr:npt-sticks {level=2}
@fig:npt-sticks kibrit çöplerinden yapılmış üçgenleri gösteriyor. Kenarı 1, 2, 3 ve 4 olan üçgenler 3, 9, 18 ve 30 çöp kullanıyor. Kenarı $n$ olan üçgendeki çöp sayısı için ikinci dereceden bir formül bulun. Kenarı 10 olan üçgen kaç çöp kullanır?
:::

::: figure fig:npt-sticks {fig=s20-npt-sticks width=0.85}
Kibrit çöplerinden yapılmış, kenarı 1, 2, 3 ve 4 olan üçgenler. 3, 9, 18 ve 30 çöp kullanıyorlar.
:::

::: exercise exr:npt-three {level=2}
Bir dizinin ikinci dereceden bir formülü var ve $a_1 = 2$, $a_2 = 7$, $a_3 = 16$. Formülü iki yolla bulun: ikinci farklarla ve üç denklemli bir sistemle. Sonra $a_{10}$ değerini hesaplayın.
:::

::: exercise exr:npt-cubes {level=2}
(a) İlk altı küpü $1, 8, 27, \dots$ yazın ve bunların farklarını, ikinci farklarını ve üçüncü farklarını bulun.

(b) $a_n = n^3$ dizisinin farklarının $3n^2 + 3n + 1$ olduğunu ve bütün üçüncü farklarının 6 olduğunu ispatlayın.
:::

::: exercise exr:npt-pancake {level=2}
Yuvarlak bir krepin üzerinden geçen düz kesimler, 1, 2, 3 ve 4 kesim için en çok 2, 4, 7 ve 11 parça verir. İkinci farkların 1 kaldığını varsayın. $n$ kesimle elde edilebilecek en çok parça sayısı için bir formül ve 10 kesim için değeri bulun.
:::

::: exercise exr:npt-hundred {level=2}
İlk dört terimi $1, 4, 9, 16$ olan ve beşinci terimi 100 olan bir formül bulun.
:::

::: exercise exr:npt-big-term {level=2}
990 sayısı, $a_n = n^2 - 3n$ dizisinin bir terimi midir? 1000 bir terim midir? Bulduğunuz her terimin konumunu verin.
:::

::: exercise exr:npt-towards-two {level=2}
$a_n = \frac{2n + 1}{n + 3}$ olsun.

(a) Dizinin artan olduğunu ispatlayın.

(b) Her $n$ için $a_n < 2$ olduğunu ispatlayın.

(c) Hangi konumdan itibaren $a_n$ ile 2 arasındaki fark $0.01$'den küçüktür?
:::

::: exercise exr:npt-ratios {level=2}
Oran ölçütünü kullanın. Her dizi hangi konumdan itibaren azalır?

(a) $\frac{n}{3^n}$ (b) $\frac{2^n}{n!}$, burada $n! = 1 \cdot 2 \cdots n$
:::

::: exercise exr:npt-no-quadratic {level=2}
Her $n \ge 1$ için $2^n$ değerini veren hiçbir $pn^2 + qn + r$ formülünün olmadığını ispatlayın. @prop:npt-quadratic önermesini kullanın.
:::

::: exercise exr:npt-third {level=3}
$(a_n)$, üçüncü farklarının hepsi $s$ sayısına eşit olan bir dizi olsun. Bazı $p$, $q$ ve $r$ sayıları için $a_n = \frac{s}{6}n^3 + pn^2 + qn + r$ olduğunu ispatlayın.
:::

::: exercise exr:npt-hexagons {level=3}
Merkezli altıgen sayılar $1, 7, 19, 37, \dots$ altıgenlerdeki noktaları sayar: ortada bir nokta vardır, çevresinde de 6, 12, 18, ... noktalı halkalar gelir. Her $n$ için $n$. altıgenin $3n^2 - 3n + 1$ noktası olduğunu ispatlayın.
:::

::: exercise exr:npt-sums {level=3}
$(a_n)$ dizisinin farkları sabit olsun ve $S_n = a_1 + a_2 + \dots + a_n$ ilk $n$ teriminin toplamı olsun. $(S_n)$ dizisinin ikinci farklarının sabit olduğunu ispatlayın. Bunu kullanarak $1 + 2 + \dots + n$ için bir formül bulun.
:::

## Konuşalım

1. Bir bulmaca $2, 4, 6, \dots$ dizisinin sonraki terimini soruyor. Bir arkadaşınız 10 diyor ve uyan bir kural veriyor. Arkadaşınız yanlış mı? Böyle bir bulmacaya verilen cevabı iyi yapan nedir?
2. $1, 2, 4, 8, 16, 31$ terimlerini oeis.org adresindeki Tam Sayı Dizileri Çevrimiçi Ansiklopedisi'nde arayın. Hangi problemler bu diziye götürür?
3. Proje. Karolardan ya da noktalardan kendi örüntünüzü yapın. İlk beş şekli sayın, farklarla bir formül bulun ve formülü, bu bölümdeki karolar için satranç tahtası renklerinin yaptığı gibi, bir resimle ispatlayın.
