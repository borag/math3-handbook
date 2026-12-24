---
title: Bir sayının bazı parçaları
source: content/S5-fractions/08-fraction-of-number/02-some-parts-of-a-number.md
source_hash: "918e55b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi Kim'in sorusuna dönelim: 12'nin $\frac{2}{3}$ kadarı kaçtır? @fig:of-two-thirds-bar içindeki resme bakın. Şerit 12'dir. Her biri 4 olan 3 eşit parçaya bölünmüştür. İki parça boyalıdır.

::: figure fig:of-two-thirds-bar {fig=s5-of-two-thirds-bar width=0.75}
12'nin $\frac{2}{3}$ kadarının şerit modeli. 3 eşit parçanın her biri 4'tür. İki parça 8 eder.
:::

12'nin üçte biri 4'tür. Üçte iki, bu parçalardan ikisidir, yani $2 \times 4 = 8$ eder. İki adım yaparız:

1. Bir parçayı bulmak için paydaya böleriz: $12 \div 3 = 4$.
2. Parçaları almak için payla çarparız: $2 \times 4 = 8$.

::: example ex:of-three-quarters-20 (20'nin dörtte üçü)
20'nin $\frac{3}{4}$ kadarını bulun. 20'nin dörtte biri $20 \div 4 = 5$'tir. Dörtte üç $3 \times 5 = 15$ eder. Demek ki 20'nin $\frac{3}{4}$ kadarı 15'tir.
:::

::: example ex:of-five-sixths-36 (36'nın altıda beşi)
Bir sınıfta 36 kurşun kalem var. Bunların $\frac{5}{6}$ kadarı sivri. Kaç kalem sivri? 36'nın altıda biri $36 \div 6 = 6$'dır. Altıda beş $5 \times 6 = 30$ eder. Demek ki 30 kalem sivri. Diğer $36 - 30 = 6$ kalem sivri değil.
:::

## Bulmanın iki yolu

İkinci bir yol var. @fig:of-two-ways içindeki resme bakın. (a) yolunda yukarıdaki gibi önce böler, sonra çarparız. (b) yolunda önce çarparız: 12'lik iki şerit 24 eder. Sonra 24'ü 3 eşit parçaya böleriz. Bir parça $24 \div 3 = 8$'dir. İki yol da 8 verir.

::: figure fig:of-two-ways {fig=s5-of-two-ways width=0.95}
12'nin $\frac{2}{3}$ kadarını bulmanın iki yolu. (a) 12'yi 3'e bölün, sonra 2 parça alın. (b) 12'nin 2 kopyasını alın, sonra 24'ü 3'e bölün.
:::

::: proposition prop:of-fraction (Bir sayının kesir kadarı)
Bir sayının $\frac{a}{b}$ kadarını bulmak için sayıyı $b$'ye bölün ve sonucu $a$ ile çarpın. Önce $a$ ile çarpıp sonra $b$'ye de bölebilirsiniz. İki yol da aynı cevabı verir. Örneğin 12'nin $\frac{2}{3}$ kadarı $(12 \div 3) \times 2 = 8$'dir ve ayrıca $(12 \times 2) \div 3 = 8$'dir.
:::

::: proof (Neden işe yarar)
Birinci yol: $\frac{a}{b}$, büyüklüğü $\frac{1}{b}$ olan $a$ parçadır. Sayının bir parçası, önceki kısımdaki gibi, sayının $b$'ye bölünmesidir. Bu yüzden $a$ parça, bunun $a$ katıdır. İkinci yol, @fig:of-two-ways (b) içinde: sayı için $a$ tane şerit çizin ve uç uca koyun. Uzun şeridi $b$ eşit parçaya bölün. Uzun şeridin her parçasına, kısa şeritlerin her birinin $b$'de biri düşer. Böylece her parça, büyüklüğü “sayının $b$'ye bölümü” olan $a$ küçük parça taşır. Bu, birinci yoldaki miktarla aynıdır.
:::

Hangi yol daha iyidir? Birinci yol sayıları küçük tutar. Payda sayıyı bölüyorsa onu kullanın. 12'nin $\frac{2}{3}$ kadarında 3, 12'yi böler, bu yüzden önce bölün.

::: pitfall pit:of-forget-multiply (Tek adımda durmayın)
Böldükten sonra elinizde bir parça vardır. Pay 1 değilse bir de çarpmanız gerekir. Örneğin 20'nin $\frac{3}{4}$ kadarı 5 değildir. $3 \times 5 = 15$'tir.
:::

::: pitfall pit:of-divide-by-numerator (Paya bölmeyin)
Bazı okurlar 12'nin $\frac{2}{3}$ kadarını $12 \div 2 = 6$ diye bulur. Bu yolda yanlış sayı kullanılır. 3 olan payda, kaç eşit parça yapılacağını söyler. 2 olan pay, kaç parça alınacağını söyler.
:::

## Hepsi ve hiçbiri

12'nin $\frac{3}{3}$ kadarı kaçtır? Üçte bir 4'tür ve üçte üç $3 \times 4 = 12$ eder. Demek ki 12'nin $\frac{3}{3}$ kadarı 12'nin tamamıdır. Bu, Bölüm 1 ile uyumludur: üç tane üçte bir bir bütün eder. Aynı biçimde 12'nin $\frac{0}{3}$ kadarı 0'dır.

::: check chk:of-some-parts
1. 35'in $\frac{2}{5}$ kadarını bulun.
2. 24'ün $\frac{3}{8}$ kadarını bulun.
3. Canan'ın 18 bilyesi var. Bunların $\frac{2}{3}$ kadarını veriyor. Kaç bilyesi kalır?
:::
