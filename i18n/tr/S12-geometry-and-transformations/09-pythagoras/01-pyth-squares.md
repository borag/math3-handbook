---
title: Kenarlar üzerindeki kareler
source: content/S12-geometry-and-transformations/09-pythagoras/01-pyth-squares.md
source_hash: "4fe90fc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dik üçgenin kenarlarının adları vardır. @fig:pyth-names iki dik üçgeni gösteriyor. İkincisi döndürülmüş durumda.

::: figure fig:pyth-names {fig=s12-pyth-names width=0.85}
Dik açısı $C$ köşesinde olan iki dik üçgen $ABC$. (a) Dik kenarlar altta ve solda. (b) Üçgen döndürülmüş ve hipotenüs altta. İkisinde de hipotenüs dik açının karşısındadır.
:::

::: definition def:pyth-names (Dik kenarlar ve hipotenüs)
Bir dik üçgende dik açıyı oluşturan iki kenara **dik kenar** denir. Dik açının karşısındaki kenara **hipotenüs** denir.
:::

Hipotenüs her zaman üstteki kenar ya da eğik kenar değildir. Dik açıya değmeyen kenardır. @fig:pyth-names (b) içinde hipotenüs, alttaki $AB$ kenarıdır. Bundan sonra şeklin harflerini kullanırız: dik açı $C$ köşesindedir, dik kenarlar $a = BC$ ve $b = AC$, hipotenüs $c = AB$ olur. Her kenar, karşısındaki köşenin küçük harfini taşır.

## Kareli kâğıtta kareler

Kareli kâğıda, köşeleri birim karelerin köşelerine gelecek biçimde, dik kenarları 4 ve 3 olan bir dik üçgen çizin. Sonra @fig:pyth-grid içindeki gibi her kenarın üzerine, üçgenin dışına doğru bir kare çizin.

::: figure fig:pyth-grid {fig=s12-pyth-grid width=0.6}
Dik kenarları 4 ve 3 olan bir dik üçgen ve her kenarı üzerinde bir kare. Dik kenarlar üzerindeki karelerde 16 ve 9 birim kare vardır. Hipotenüs üzerindeki kare eğiktir. Çevresindeki kenarı 7 olan kesikli kare, onun alanını verir: 25.
:::

Dik kenarlar üzerindeki kareleri saymak kolaydır: içlerinde $4^2 = 16$ ve $3^2 = 9$ birim kare vardır. Hipotenüs üzerindeki kare eğiktir ve içindeki birim karelerin çoğu kesiktir. Alanını bulmak için çevresine kenarı 7 olan kesikli kareyi çizin. Kesikli karenin alanı $7^2 = 49$'dur. Bu karenin içinde, eğik karenin dışında dik kenarları 3 ve 4 olan dört dik üçgen vardır. Her birinin alanı $\frac{1}{2} \cdot 3 \cdot 4 = 6$'dır. Böylece eğik karenin alanı şudur:
$$
49 - 4 \cdot 6 = 25 .
$$
Şimdi üç alanı karşılaştırın: $16 + 9 = 25$. Dik kenarlar üzerindeki iki karenin alanları toplamı, hipotenüs üzerindeki karenin alanına eşittir.

::: example ex:pyth-tilted (İki eğik kare daha)
Dik kenarları 1 ve 2 olan bir dik üçgenin, bir de dik kenarları 2 ve 3 olan bir dik üçgenin hipotenüsü üzerindeki karenin alanını bulun.

Çözüm. @fig:pyth-tilted iki eğik kareyi gösteriyor. Dik kenarları 1 ve 2 olan üçgen için çevredeki karenin kenarı $1 + 2 = 3$'tür ve dört üçgenin her birinin alanı $\frac{1}{2} \cdot 1 \cdot 2 = 1$'dir. Böylece eğik karenin alanı $9 - 4 = 5$ olur. Dik kenarları 2 ve 3 olan üçgen için çevredeki karenin kenarı 5'tir ve dört üçgenin her birinin alanı 3'tür. Böylece eğik karenin alanı $25 - 12 = 13$ olur.
:::

::: figure fig:pyth-tilted {fig=s12-pyth-tilted width=0.75}
(a) Kenarı 3 olan bir karenin içindeki eğik karenin alanı $9 - 4 = 5$'tir. (b) Kenarı 5 olan bir karenin içindeki eğik karenin alanı $25 - 12 = 13$'tür.
:::

Sonuçları bir tabloya yazın.

| Dik kenarlar | Dik kenarlar üzerindeki kareler | Hipotenüs üzerindeki kare |
| --- | --- | --- |
| 1 ve 2 | $1 + 4 = 5$ | 5 |
| 2 ve 3 | $4 + 9 = 13$ | 13 |
| 3 ve 4 | $9 + 16 = 25$ | 25 |

Her satır aynı örüntüyü verir. Ama üç satır bir ispat değildir. Bölüm 8, bir aramanın birçok durum bulup yine de doğruyu kaçırabileceğini gösterdi. Dik kenarlarının uzunluğu ne olursa olsun, doğal sayı olmasalar bile, her dik üçgen için geçerli bir gerekçe gerekir.

## Dik açısı olmayan bir üçgen

Örüntü her üçgen için doğru mu? @fig:pyth-not-right dik açısı olmayan iki üçgeni ve kenarları üzerindeki kareleri gösteriyor. Karelerin köşeleri birim karelerin köşelerindedir, bu yüzden alanları @fig:pyth-grid içindeki gibi bulunabilir.

::: figure fig:pyth-not-right {fig=s12-pyth-not-right width=0.95}
(a) $C$ köşesindeki açı dardır. $C$ köşesinde birleşen kenarlar üzerindeki karelerin alanları 10 ve 16'dır, üçüncü kenar üzerindeki karenin alanı 18'dir. (b) $C$ köşesindeki açı geniştir. Alanlar 5, 16 ve 29'dur.
:::

\(a) için $10 + 16 = 26$ olur ve bu 18'den büyüktür. (b) için $5 + 16 = 21$ olur ve bu 29'dan küçüktür. Demek ki örüntü her üçgen için doğru değildir. Örüntü için dik açı gerekir. @sec:pyth-converse bu iki üçgene geri dönüyor.

::: check chk:pyth-squares
1. $PQR$ dik üçgeninin dik açısı $Q$ köşesindedir. Hipotenüs hangi kenardır? Dik kenarlar hangileridir?
2. Dik kenarları 1 ve 3 olan bir dik üçgenin hipotenüsü üzerindeki karenin alanını, @fig:pyth-tilted içindeki gibi çevresine bir kare çizerek bulun.
3. Bir dik üçgenin dik kenarları 1 ve 1'dir. Hipotenüsü üzerindeki karenin alanı kaçtır? @prop:irr-diagonal ile karşılaştırın.
:::
