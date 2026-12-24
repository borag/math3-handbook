---
title: Sıfırlar ve çözümleme
source: content/S6-decimals-and-percent/02-decimal-places/03-zeros-and-expanded-form.md
source_hash: "95f5a74c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ondalık gösterimdeki sıfır çok şey değiştirebilir ya da hiçbir şeyi değiştirmeyebilir. Bu, sıfırın nerede olduğuna bağlıdır.

## Basamağı tutan sıfırlar

@fig:dpl-zeros içindeki resme bakın. 0.5 sayısında 5, onda birler basamağındadır, yani 5 tane onda birdir: yüzlük karenin 5 tam sütunu. 0.05 sayısında 0, onda birler basamağını tutar ve 5, yüzde birler basamağına kayar. Yani 0.05, 5 tane yüzde birdir: 5 küçük hücre.

::: figure fig:dpl-zeros {fig=s6-dpl-zeros width=0.75}
İki yüzlük kare. (a) 0.5, 5 sütun ya da 50 hücredir. (b) 0.05, 5 hücredir, yani bir sütunun yarısıdır.
:::

0.5, 0.05'in on katıdır. Ondalık noktadan sonraki sıfır, 5'i yerinde tutar. Aynı biçimde 3.07, 3.7 değildir. 0, “onda bir yok” der ve 7, 7 tane yüzde birdir.

## Sondaki sıfırlar

Bir ondalık gösterimin sonunda, 0 olmayan son rakamdan sonra gelen sıfır sayıyı değiştirmez. Örneğin 0.5 ve 0.50 aynı sayıdır: 5 tane onda bir, 50 tane yüzde birdir. Bu konuyu Bölüm 3'te daha ayrıntılı anlatacağız. Bir doğal sayının sonundaki sıfır ise sayıyı değiştirir: 5 ve 50 aynı sayı değildir.

## Toplam olarak bir ondalık gösterim

Bir ondalık gösterimi basamaklarına ayırabiliriz. @fig:dpl-expanded içindeki resme bakın. 2.345 sayısı 2 birlik, 3 tane onda bir, 4 tane yüzde bir ve 5 tane binde birdir. Tablonun her satırı bu parçalardan birini gösterir, son satır da bunların toplamını gösterir.

::: figure fig:dpl-expanded {fig=s6-dpl-expanded width=0.85}
Bir tabloda 2.345 sayısı, 2, 0.3, 0.04 ve 0.005 olarak ayrılmış. Dört satırın toplamı 2.345'tir.
:::

S2, Bölüm 1'de doğal sayıları $246 = 200 + 40 + 6$ gibi çözümlemiştiniz. Bir ondalık gösterim de çözümlenebilir:
$$2.345 = 2 + 0.3 + 0.04 + 0.005 = 2 + \frac{3}{10} + \frac{4}{100} + \frac{5}{1000}.$$

::: example ex:dpl-expand (Sıfır içeren bir çözümleme)
60.208 sayısını çözümleyin. Rakamlar 6 onluk, 0 birlik, 2 tane onda bir, 0 tane yüzde bir ve 8 tane binde birdir. 0 olan parçaları yazmayız:
$$60.208 = 60 + 0.2 + 0.008 = 60 + \frac{2}{10} + \frac{8}{1000}.$$
:::

::: example ex:dpl-from-expanded (Çözümlemeden ondalık gösterime)
$4 + \frac{9}{100} + \frac{1}{1000}$ ifadesini ondalık gösterim olarak yazın. 4 birlik, 9 tane yüzde bir ve 1 tane binde bir var; onda bir yok. Onda birler basamağına 0 koyun: 4.091.
:::

::: pitfall pit:dpl-lost-zero (Kaybolan sıfır)
Kim, $5 + \frac{7}{100}$ ifadesini 5.7 diye yazıyor. Ama 5.7, 5 bütün ve 7 tane onda birdir. 7 tane yüzde bir için onda birler basamağında bir 0 gerekir: 5.07. Emin olmadığınızda rakamları bir tabloya yazın.
:::

::: check chk:dpl-zeros
1. Bu sayılardan hangileri 0.4 ile aynıdır: 0.40, 0.04, 0.400, 4.0?
2. 9.506 sayısını çözümleyin.
3. $30 + \frac{1}{10} + \frac{6}{1000}$ ifadesini ondalık gösterim olarak yazın.
:::
