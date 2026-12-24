---
title: 2, 5 ve 10 ile bölünebilme
source: content/S4-big-numbers/08-factors-and-multiples/04-fmul-divisible.md
source_hash: "447f15a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

3475 gibi büyük bir sayıyı bölmek zaman alır. 2, 5 ve 10 için daha hızlı bir yol var: son rakama bakın.

## Bir şeyi söylemenin üç yolu

24 sayısı 6 ile kalansız **bölünebilir**, çünkü $24 \div 6 = 4$ olur ve kalan yoktur. Kısaca “24, 6 ile bölünebilir” deriz. Yani şu üç cümle aynı şeyi söyler:

- 24, 6 ile bölünebilir;
- 6, 24'ün bir çarpanıdır;
- 24, 6'nın bir katıdır.

Ama 24, 5 ile kalansız bölünemez, çünkü $24 \div 5 = 4$ kalan 4 olur.

## Son rakama bakın

@fig:s4-fmul-hundred içindeki resimde iki yüzlük tablo var. Birincisinde 2'nin katları renklendirilmiş. İkincisinde 5'in katları renklendirilmiş.

::: figure fig:s4-fmul-hundred {fig=s4-fmul-hundred width=1}
(a) 2'nin katları 0, 2, 4, 6 ve 8 ile biten sütunları oluşturur. (b) 5'in katları 0 ve 5 ile biten sütunları oluşturur.
:::

Renklendirilmiş sayılar tam sütunlar oluşturur ve bir sütundaki bütün sayıların son rakamı aynıdır. Bu yüzden son rakam, bir sayının 2'nin ya da 5'in katı olup olmadığını söyler. Son sütun iki tabloda da renklidir: 10'un katları 0 ile biter.

::: proposition prop:fmul-last-digit (Son rakam kuralı)
Bir doğal sayının son rakamı 0, 2, 4, 6 ya da 8 ise sayı 2 ile bölünebilir. Son rakamı 0 ya da 5 ise 5 ile bölünebilir. Son rakamı 0 ise 10 ile bölünebilir.
:::

::: proof (Neden işe yarar)
@fig:s4-fmul-tens içindeki resme bakın. Bir onluk 5 çifttir, bu yüzden her onluk artan kalmadan çiftlere ayrılır. Bir onluk aynı zamanda 2 tane beştir. 47 gibi bir sayı 4 onluk ve 7 birliktir. 4 onluk artan kalmadan çiftlere de, beşlere de ayrılır. Yüzlükler ve binlikler için de böyledir, çünkü onlar da onluklardan oluşur. Yani yalnızca birliklerden artan olabilir. 47 için 7 birlik 3 çift yapar ve 1 artar. Bu yüzden 47, 2 ile bölünemez.
:::

::: figure fig:s4-fmul-tens {fig=s4-fmul-tens width=0.75}
(a) Bir onluk 5 çifttir. (b) Bir onluk 2 tane beştir. (c) 47, 4 onluk ve 7 birliktir: onluklar çift oluşturur, 7 birlik ise 3 çift yapar ve 1 artar.
:::

::: example ex:fmul-big-numbers (Büyük sayılar)
3475, 2 ile, 5 ile ya da 10 ile bölünebilir mi? Peki 1230?

*Cevap.* 3475'in son rakamı 5'tir. Bu yüzden 3475, 5 ile bölünebilir. 2 ile bölünemez ve 10 ile de bölünemez. 1230'un son rakamı 0'dır. Bu yüzden 1230, 2 ile, 5 ile ve 10 ile bölünebilir.
:::

## 3 ve 9 için bir kural

3 ve 9 için son rakam bir şey söylemez. Bunun yerine rakamları toplayın. Rakamların toplamı 3 ile bölünebiliyorsa sayı 3 ile bölünebilir. Toplam 9 ile bölünebiliyorsa sayı 9 ile bölünebilir. 147 için toplam $1 + 4 + 7 = 12$'dir ve 12, 3 ile bölünebilir. Bu yüzden 147, 3 ile bölünebilir: $147 = 3 \times 49$. Nedeni şudur: $10 = 9 + 1$ ve $100 = 99 + 1$. Her onluk ve her yüzlük, 9'un bir katından 1 fazladır.

::: example ex:fmul-digit-sum (Rakamları toplayın)
225, 3 ile bölünebilir mi? 9 ile bölünebilir mi? 418, 3 ile bölünebilir mi?

*Cevap.* 225 için rakamların toplamı $2 + 2 + 5 = 9$'dur. 9 sayısı 3 ile ve 9 ile bölünebilir. Bu yüzden 225, 3 ile ve 9 ile bölünebilir: $225 = 9 \times 25$. 418 için toplam $4 + 1 + 8 = 13$'tür ve 13, 3 ile bölünemez. Bu yüzden 418, 3 ile bölünemez: $418 \div 3 = 139$ kalan 1.
:::

::: pitfall pit:fmul-three (Son rakam 3 için işe yaramaz)
Kim, 13'ün 3 ile bölünebildiğini söylüyor, çünkü 3 ile bitiyor. Ama $13 \div 3 = 4$ kalan 1 olur. 12 ise 2 ile biter ama 3 ile bölünebilir. Son rakam kuralı 2, 5 ve 10 için işe yarar, çünkü 10, 2'nin ve 5'in katıdır. 3 için işe yaramaz.
:::

::: check chk:fmul-divisible
1. 135, 240 ve 418 sayılarından hangileri 2 ile bölünebilir? 5 ile? 10 ile?
2. 5 ile bölünebilen ama 10 ile bölünemeyen dört basamaklı bir sayı yazın.
3. 252, 9 ile bölünebilir mi? Rakamların toplamını kullanın.
:::
