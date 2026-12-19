---
title: Çift, tek ve ardışık
source: content/S11-expressions-and-equations/02-writing-expressions/04-even-odd-consecutive.md
source_hash: "dcb102a1"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

10 pulu ikililere ayırın. 5 ikili elde edersiniz ve hiç pul artmaz. 11 pulu ikililere ayırın. 5 ikili ve fazladan bir pul elde edersiniz. @fig:wri-even-odd iki sırayı gösteriyor.

::: figure fig:wri-even-odd {fig=s11-wri-even-odd width=0.7}
On pul 5 ikili oluşturur, bu yüzden $10 = 2 \cdot 5$. On bir pul 5 ikili ve fazladan bir pul oluşturur, bu yüzden $11 = 2 \cdot 5 + 1$.
:::

Bir sayının pulları hiç artan kalmadan ikililer oluşturuyorsa sayı çifttir. Bu durumda sayı, ikili sayısının 2 katıdır. Bir pul artıyorsa sayı tektir. Bir harfle bütün çift sayıları ve bütün tek sayıları aynı anda yazabiliriz. Bu kısımda harfler tam sayıların yerine geçer.

- Bir çift sayı, $n$ bir tam sayı olmak üzere $2n$ biçimindedir. $n = 0, 1, 2, 3$ için bu, $0, 2, 4, 6$ sayılarını verir.
- Bir tek sayı, $n$ bir tam sayı olmak üzere $2n + 1$ biçimindedir. $n = 0, 1, 2, 3$ için bu, $1, 3, 5, 7$ sayılarını verir.

$n$ harfi ikilileri sayar. Negatif bir $n$ için de aynı ifadeler geçerlidir: $2 \cdot (-3) = -6$ çifttir, $2 \cdot (-3) + 1 = -5$ ise tektir.

::: example ex:wri-next-even (Çift ve tek sayıların komşuları)
Adım 1. $2n$'den sonraki çift sayı 2 fazlasıdır, yani $2n + 2$'dir. $n = 5$ için bu, 10 ve 12'yi verir.

Adım 2. $2n + 1$'den sonraki tek sayı $2n + 3$'tür. $n = 5$ için bu, 11 ve 13'ü verir.

Adım 3. Çift $2n$ sayısından sonraki sayı, tek bir sayı olan $2n + 1$'dir. Böylece çift ve tek sayılar sayı doğrusunda sırayla gelir.
:::

## İki tek sayının toplamı

İki tek sayı alın: 7 ve 5. Her biri ikililer ve bir puldan oluşur. @fig:wri-odd-sum içinde artan iki pul birleşerek yeni bir ikili oluşturur. Böylece toplamda yalnızca ikililer vardır ve toplam çifttir. Harfler bu resmi bütün tek sayılar için bir ispata dönüştürür.

::: figure fig:wri-odd-sum {fig=s11-wri-odd-sum width=0.75}
$a = 3$ ile $7 = 2a + 1$ tek sayısı ve $b = 2$ ile $5 = 2b + 1$ tek sayısı. Artan iki pul yeni bir ikili oluşturur, böylece $12$ toplamı $6$ ikili eder.
:::

::: proposition prop:wri-odd-sum (İki tek sayının toplamı çifttir)
İki tek sayıyı toplarsanız toplam çifttir.
:::

::: proof
İki tek sayı farklı olabilir, bu yüzden onlara iki harf veririz. Birincisini $2a + 1$, ikincisini $2b + 1$ diye yazalım; burada $a$ ve $b$ tam sayılardır. Toplam $2a + 1 + 2b + 1$ olur. İki sayıdaki ikililer $2a + 2b$ verir, artan iki pul da bir ikili daha, yani 2 oluşturur. Böylece toplam $2a + 2b + 2$, yani $2(a + b + 1)$ olur. $a + b + 1$ sayısı bir tam sayıdır, dolayısıyla toplam bir tam sayının 2 katıdır. Yani toplam çifttir.
:::

::: lean prop:wri-odd-sum
:::

::: pitfall pit:wri-one-letter (İki sayı için tek harf)
Bazı öğrenciler iki tek sayıyı da $2n + 1$ diye yazar. O zaman toplam $(2n + 1) + (2n + 1) = 4n + 2$ olur. Bu, $7 + 7$ örneğindeki gibi, bir tek sayıyla aynı tek sayının toplamının çift olduğunu gösterir. $7 + 5$ hakkında hiçbir şey söylemez. Kendi başına değişebilen her sayıya yeni bir harf verin.
:::

## Ardışık tam sayılar

4, 5 ve 6 sayıları sayı doğrusunda birbirini izler. Her biri kendinden öncekinden 1 fazladır.

::: definition def:wri-consecutive (Ardışık tam sayılar) {lean="none: a name for the numbers n, n + 1, n + 2; the book states facts about them in propositions"}
Her biri kendinden öncekinden 1 fazla olan tam sayılara **ardışık tam sayılar** denir. Üç ardışık tam sayının ilki $n$ ise bu üç sayı $n$, $n + 1$ ve $n + 2$'dir.
:::

Üç ardışık tam sayıyı toplayın: $4 + 5 + 6 = 15$, $10 + 11 + 12 = 33$, $99 + 100 + 101 = 300$. Her toplam 3'ün katıdır. @fig:wri-consecutive bunun $4 + 5 + 6$ için nedenini gösterir. 6 karelik sütunun en üstündeki kareyi 4 karelik sütuna taşıyın. O zaman üç sütunun her birinde, ortadaki sayı olan 5 kare olur.

::: figure fig:wri-consecutive {fig=s11-wri-consecutive width=0.75}
(a) $4$, $5$ ve $6$ kareden oluşan üç sütun. Son sütunun en üstündeki kare ilk sütuna taşınır. (b) Şimdi her sütunda $5$ kare vardır, bu yüzden toplam $3 \cdot 5 = 15$ olur.
:::

::: proposition prop:wri-three-consecutive (Üç ardışık tam sayı)
Üç ardışık tam sayının toplamı, ortadaki sayının 3 katıdır. Dolayısıyla toplam 3'ün katıdır.
:::

::: proof
İlk tam sayıya $n$ deyin. O zaman üç tam sayı $n$, $n + 1$ ve $n + 2$ olur ve toplamları $n + (n + 1) + (n + 2)$'dir. @fig:wri-consecutive içindeki gibi, son sayıdan ilk sayıya 1 taşıyalım. Üç sayının her biri $n + 1$ olur ve toplam değişmez. Böylece toplam $3(n + 1)$ olur. Ortadaki sayı $n + 1$ olduğundan toplam, ortadaki sayının 3 katıdır. $n + 1$ bir tam sayı olduğu için toplam 3'ün katıdır.
:::

::: lean prop:wri-three-consecutive
:::

::: example ex:wri-middle (Beş ardışık tam sayı)
Ortadaki sayı $m$ olacak şekilde beş ardışık tam sayı yazın ve toplamlarını bulun.

Adım 1. Sayılar. $m$'den önceki iki sayı $m - 2$ ve $m - 1$'dir. $m$'den sonraki iki sayı $m + 1$ ve $m + 2$'dir.

Adım 2. Sayıları eşleştirin. Birinciyle sonuncu $(m - 2) + (m + 2) = 2m$ eder. İkinciyle dördüncü $(m - 1) + (m + 1) = 2m$ eder.

Adım 3. Toplam. Toplam $2m + 2m + m = 5m$ olur; bu, ortadaki sayının 5 katıdır. Kontrol: $1 + 2 + 3 + 4 + 5 = 15 = 5 \cdot 3$.
:::

3, 4 ve 6 sayıları ardışık tam sayılar değildir, çünkü 6, 4'ten 1 fazla değildir. Toplamları 13'tür ve 13, 3'ün katı değildir. Önerme bu tür sayılar hakkında hiçbir şey söylemez. 2, 4 ve 6 sayıları da ardışık tam sayılar değildir. Bunlar ardışık çift sayılardır: $2n$, $2n + 2$ ve $2n + 4$.

::: check chk:wri-consecutive
1. $2n$'den önceki çift sayıyı ve $2n + 1$'den önceki tek sayıyı yazın.
2. Üç ardışık tam sayının toplamı 51'dir. Bu sayıları bulun.
3. $n$ ile başlayan dört ardışık tam sayı yazın. $n$'nin kopyalarını ve birimleri sayarak toplamlarını yazın.
4. Ben, “$(2n + 1) + (2n + 1) = 4n + 2$, yani iki tek sayının toplamı çifttir” diye yazıyor. İspatında ne eksiktir?
:::
