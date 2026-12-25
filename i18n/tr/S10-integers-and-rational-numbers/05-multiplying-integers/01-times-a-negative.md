---
title: Negatif bir sayıyla çarpma
source: content/S10-integers-and-rational-numbers/05-multiplying-integers/01-times-a-negative.md
source_hash: "2f0e6401"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Mai 3 arkadaşının her birine 4 lira borçlu. Toplam borcu ne kadar? Toplam $4 + 4 + 4 = 12$ lira borcu var. İşaretli sayı olarak her borç $-4$'tür ve bakiyesi $(-4) + (-4) + (-4) = -12$ lira olur. 4 liralık üç borç, 12 liralık bir borç eder. Önceki kitaplarda $3 \times 4$, $4 + 4 + 4$ anlamına geliyordu. Bu yüzden $3 \times (-4) = -12$ yazmak mantıklıdır.

## Tekrarlı toplama

Doğal sayılarda çarpma, tekrarlı toplamadır: $3 \times 4$, her biri 4'e eşit 3 sayının toplamıdır. Toplanan sayı negatif olduğunda da aynı anlam geçerlidir.

::: definition def:imu-repeated (Bir doğal sayı ile bir sayının çarpımı) {lean="none: the school meaning of n x b as repeated addition; Mathlib has nsmul_eq_mul"}
$n$ bir doğal sayı ve $b$ herhangi bir sayı olmak üzere $n \times b$ çarpımı, her biri $b$'ye eşit $n$ sayının toplamıdır. $n = 0$ için çarpım 0 olur.
:::

Öyleyse $3 \times (-4) = (-4) + (-4) + (-4)$. Sayı doğrusunda bu, 0'dan başlayıp sola doğru 4 birimlik üç hareket yapmaktır. Hareketler @fig:imu-jumps içindeki gibi $-12$'de biter.

::: figure fig:imu-jumps {fig=s10-imu-jumps width=1}
0'dan başlayan üç $-4$ hareketi olarak $3 \times (-4)$. Hareketler $-12$'de biter.
:::

Pullarla $-4$, 4 negatif puldan oluşan bir gruptur. Böyle üç grup, @fig:imu-counters içindeki gibi 12 negatif pul eder. Pozitif pul olmadığı için hiç [[zero-pair|sıfır çifti]] yoktur ve değer $-12$'dir.

::: figure fig:imu-counters {fig=s10-imu-counters width=0.85}
Pullarla $3 \times (-4)$. Dörder negatif pullu üç grup 12 negatif pul eder, bu yüzden $3 \times (-4) = -12$.
:::

::: proposition prop:imu-whole-times-negative (Bir doğal sayı ile negatif bir sayının çarpımı)
$n$ bir doğal sayı ve $b$ bir pozitif sayı olmak üzere,
$$n \times (-b) = -(n \times b).$$
:::

::: proof
Tanıma göre $n \times (-b)$, her biri $-b$'ye eşit $n$ sayının toplamıdır. Bu sayıların hepsi negatiftir. Bölüm 3'e göre aynı işaretli sayıları toplarken mutlak değerlerini toplar ve işareti korursunuz. Mutlak değerler, her biri $b$'ye eşit $n$ sayıdır ve toplamları $n \times b$ olur. İşaret negatif olduğundan toplam $-(n \times b)$ olur. $n = 0$ için iki taraf da 0'dır.
:::

::: example ex:imu-repeated (Doğal sayılarla negatif sayıların çarpımı)
1. $3 \times (-4) = (-4) + (-4) + (-4) = -12$.
2. $5 \times (-2) = -10$.
3. $4 \times (-2.5) = -10$.
4. $2 \times (-\tfrac{3}{4}) = -\tfrac{6}{4} = -\tfrac{3}{2}$.
5. $1 \times (-7) = -7$ ve $0 \times (-7) = 0$.
:::

::: example ex:imu-repeated-non (Örnek olmayan bir durum)
Leo $3 \times (-4) = -1$ yazıyor. Farklı işaretli iki sayıyı toplama kuralını kullandı ve $3 + (-4)$ toplamını buldu. Ama $3 \times (-4)$, 3 ile $-4$'ün toplamı değildir. Her biri $-4$'e eşit üç sayının toplamıdır. Bu yüzden $3 \times (-4) = -12$.
:::

## Değişim hızları

Birçok değişim sabit bir hızla olur. Bir dalgıç her dakika 6 m aşağı iniyor. Dakikalık değişim $-6$ m'dir. 5 dakika sonunda değişim $5 \times (-6)$ olur.

::: example ex:imu-diver (Aşağı inen bir dalgıç)
Bir dalgıç $-2$ m'de. 5 dakika boyunca her dakika 6 m aşağı iniyor. Sonunda nerede olur?

Adım 1. Dakikalık değişimi işaretli bir sayı olarak yazın. Aşağı yön negatiftir, bu yüzden değişim $-6$ m'dir.

Adım 2. 5 dakikadaki değişim, her biri $-6$ olan 5 değişimin toplamıdır: $5 \times (-6) = -30$ m.

Adım 3. Değişimi başlangıç konumuna ekleyin: $-2 + (-30) = -32$.

Adım 4. Dalgıç $-32$ m'de, yani yüzeyin 32 m altındadır.
:::

::: pitfall pit:imu-not-adding (Çarpım toplam değildir)
Bölüm 3'teki toplama kuralları çarpımları vermez. $3 + (-4)$ işleminde iki sayı birbirini kısmen götürür ve toplam $-1$ olur. $3 \times (-4)$ işleminde ise her biri $-4$'e eşit üç sayı toplanır. Hiçbir şey birbirini götürmez, bu yüzden çarpım $-12$ olur. Önce şunu sorun: bu bir toplam mı, çarpım mı?
:::

::: check chk:imu-times-a-negative
1. $4 \times (-3)$ çarpımını bir toplam olarak yazın ve bulun. Bunu sayı doğrusunda gösterin.
2. Şunları bulun: $6 \times (-5)$, $2 \times (-1.5)$ ve $3 \times (-\tfrac{2}{5})$.
3. Sıcaklık 7 saat boyunca her saat 2 derece düşüyor. Sıcaklıktaki değişimi bulun.
4. $5 + (-3)$ ve $5 \times (-3)$ işlemlerinin sonuçlarını bulun.
:::
