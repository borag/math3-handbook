---
title: "Fibonacci sayılarındaki örüntüler"
source: content/S20-sequences-and-series/07-recursion-fibonacci/04-rcs-patterns.md
source_hash: "50f8288f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fibonacci sayılarını bir satıra yazın ve örüntü arayın. Pek çok örüntü ortaya çıkar. Bazıları $F_{n+2} = F_{n+1} + F_n$ kuralından ve bir teleskopik toplamdan birkaç satırda çıkar. Diğerleri için Bölüm 8'in yöntemi gerekir.

## İlk terimlerin toplamı

İlk Fibonacci sayılarını toplayın:
$$ 1, \quad 1 + 1 = 2, \quad 1 + 1 + 2 = 4, \quad 4 + 3 = 7, \quad 7 + 5 = 12, \quad 12 + 8 = 20. $$
1, 2, 4, 7, 12, 20 toplamlarının her biri bir Fibonacci sayısından bir eksiktir: 2, 3, 5, 8, 13, 21.

::: proposition prop:rcs-sum (Fibonacci sayılarının toplamı)
Her $n \ge 1$ için şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} F_k = F_{n+2} - 1. $$
:::

::: proof
Kuralı $F_k = F_{k+2} - F_{k+1}$ biçiminde yazın. $b_k = F_{k+1}$ alınca her terim $F_k = b_{k+1} - b_k$ olur. @thm:sig-telescope gereğince şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} F_k = b_{n+1} - b_1 = F_{n+2} - F_2 = F_{n+2} - 1. $$
:::

$n = 10$ için toplam $F_{12} - 1 = 143$'tür. Kontrol edebilirsiniz: $1 + 1 + 2 + 3 + 5 + 8 + 13 + 21 + 34 + 55 = 143$.

## Karelerin toplamı

@fig:rcs-squares içindeki resimde olduğu gibi kenarları 1, 1, 2, 3, 5, 8 olan kareleri yan yana koyun. Kenarı 1 olan iki kareyle başlayın. Her yeni kare, elinizdeki dikdörtgenin uzun kenarı boyunca yerleşir ve sonuç yine bir dikdörtgendir. Dikdörtgenlerin kenarları $1 \times 2$, $2 \times 3$, $3 \times 5$, $5 \times 8$ ve $8 \times 13$'tür.

::: figure fig:rcs-squares {fig=s20-rcs-squares width=0.55}
Kenarları 1, 1, 2, 3, 5 ve 8 olan kareler $8 \times 13$ boyutunda bir dikdörtgeni doldurur. Yani $1^2 + 1^2 + 2^2 + 3^2 + 5^2 + 8^2 = 8 \cdot 13 = 104$.
:::

Dikdörtgenin alanı, karelerin alanlarının toplamıdır. Yani resim $F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1}$ olduğunu söyler. Bir teleskopik toplam bunu her $n$ için ispatlar.

::: proposition prop:rcs-squares (Karelerin toplamı)
Her $n \ge 1$ için şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} F_k^2 = F_n F_{n+1}. $$
:::

::: proof
$F_0 = 0$ alın. Her $k \ge 1$ için kural $F_{k+1} - F_{k-1} = F_k$ verir, dolayısıyla şu eşitlik geçerlidir:
$$ F_k F_{k+1} - F_{k-1} F_k = F_k \left(F_{k+1} - F_{k-1}\right) = F_k^2. $$
$b_k = F_{k-1} F_k$ alınca her terim $F_k^2 = b_{k+1} - b_k$ olur. @thm:sig-telescope gereğince toplam $b_{n+1} - b_1 = F_n F_{n+1} - F_0 F_1 = F_n F_{n+1}$ olur.
:::

## Çift ve tek

Çift Fibonacci sayılarını işaretleyin: 2, 8, 34, 144, 610 ve 2584. Bunlar $F_3, F_6, F_9, F_{12}, F_{15}$ ve $F_{18}$'dir. @fig:rcs-parity örüntüyü gösteriyor.

::: figure fig:rcs-parity {fig=s20-rcs-parity width=0.8}
$F_1$'den $F_{18}$'e kadar Fibonacci sayıları altışarlı satırlarda. İçi dolu nokta çift sayıyı, içi boş nokta tek sayıyı gösterir. Tek, tek, çift örüntüsü tekrarlanır, bu yüzden çift sayılar üçüncü ve altıncı sütunu doldurur.
:::

::: proposition prop:rcs-parity (Her üçüncü Fibonacci sayısı çifttir)
$n$, 3'e bölünüyorsa $F_n$ çifttir; $n$, 3'e bölünmüyorsa $F_n$ tektir.
:::

::: proof
$F_{n+2}$'nin çift mi tek mi olduğu yalnızca $F_{n+1}$ ve $F_n$'ye bağlıdır: tek artı tek çifttir, tek artı çift tektir, çift artı tek tektir. $p_n$, $F_n$ ve $F_{n+1}$ için “tek” ya da “çift” sözcüklerinden oluşan ikili olsun. O zaman sabit bir kural $p_{n+1}$'i $p_n$'den hesaplar. İkililer $p_1 = (\text{tek}, \text{tek})$ ile başlar, sonra $p_2 = (\text{tek}, \text{çift})$ ve $p_3 = (\text{çift}, \text{tek})$ gelir, $p_4 = (\text{tek}, \text{tek})$ ile yine başa dönülür. $(p_n)$ ve $(p_{n+3})$ dizileri aynı kuralı izler ve başlangıçları aynıdır, bu yüzden @prop:rcs-same-start gereğince eşittir. Demek ki tek, tek, çift örüntüsü periyodu 3 olacak biçimde tekrarlanır.
:::

## Cassini özdeşliği

Bir Fibonacci sayısının iki komşusunu çarpın ve sonucu o sayının karesiyle karşılaştırın:
$$ F_2 F_4 = 1 \cdot 3 = F_3^2 - 1, \qquad F_3 F_5 = 2 \cdot 5 = F_4^2 + 1, \qquad F_4 F_6 = 3 \cdot 8 = F_5^2 - 1. $$
Fark her zaman 1'dir ve işareti her adımda değişir.

::: theorem thm:rcs-cassini (Cassini özdeşliği)
Her $n \ge 1$ için şu eşitlik geçerlidir:
$$ F_{n+1} F_{n-1} - F_n^2 = (-1)^n. $$
:::

Tablo özdeşliği $n = 1$ ile $8$ arasında kontrol eder. Bir tablo özdeşliği her $n$ için ispatlamaz. İspatı Bölüm 8 tümevarımla verir [@graham1994, Kısım 6.6].

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| $F_{n+1} F_{n-1}$ | 0 | 2 | 3 | 10 | 24 | 65 | 168 | 442 |
| $F_n^2$ | 1 | 1 | 4 | 9 | 25 | 64 | 169 | 441 |
| fark | $-1$ | 1 | $-1$ | 1 | $-1$ | 1 | $-1$ | 1 |

::: example ex:rcs-puzzle (Kare nereye gidiyor?)
$8 \times 8$ boyutunda bir kareyi @fig:rcs-puzzle içindeki gibi iki üçgene ve iki yamuğa kesin. Dört parçayı yeni bir biçimde birleştirin, $5 \times 13$ boyutunda bir dikdörtgeni dolduruyor gibi görünürler. Ama $8 \cdot 8 = 64$ ve $5 \cdot 13 = 65$'tir. $n = 6$ için Cassini özdeşliği $F_7 F_5 - F_6^2 = 13 \cdot 5 - 64 = 1$ der. Parçalar tam oturmaz. Dikdörtgenin köşegeni boyunca alanı 1 olan ince bir boşluk vardır.
:::

::: figure fig:rcs-puzzle {fig=s20-rcs-puzzle width=0.8}
Solda: dört parçaya kesilmiş $8 \times 8$ boyutunda bir kare. Sağda: aynı parçalar $5 \times 13$ boyutunda bir dikdörtgende. $\frac{3}{8}$ ve $\frac{2}{5}$ eğimleri eşit değildir, bu yüzden uzun kenarlar tek bir doğru üzerinde durmaz. Aralarındaki ince boşluğun alanı 1'dir.
:::

::: check chk:rcs-patterns
1. @prop:rcs-sum ile $F_1 + F_2 + \dots + F_{15}$ toplamını bulun.
2. @prop:rcs-squares ile $1^2 + 1^2 + 2^2 + 3^2 + 5^2 + 8^2 + 13^2$ toplamını bulun.
3. $F_{100}$ çift mi tek mi?
4. Cassini özdeşliğini $n = 10$ için kontrol edin.
:::
