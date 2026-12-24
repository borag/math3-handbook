---
title: Kesirlerin ondalık gösterimi
source: content/S6-decimals-and-percent/01-tenths-and-hundredths/05-fractions-as-decimals.md
source_hash: "9efd2904"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki her ondalık gösterim, paydası 10 ya da 100 olan bir kesirdir. Başka birçok kesir de böyle bir kesre dönüşebilir. O zaman onları da ondalık gösterimle yazabiliriz.

## Yarımlar ve beşte birler

@fig:tenth-halves-fifths içindeki resme bakın. İlk şerit yarımlara bölünmüş. Altındaki şerit ise onda birlere bölünmüş. Bir yarım, 5 tane onda bir ile aynı uzunluğu kaplar. Yani $\frac{1}{2} = \frac{5}{10} = 0.5$.

::: figure fig:tenth-halves-fifths {fig=s6-tenth-halves-fifths width=0.9}
Aynı uzunlukta dört şerit. Bir yarım, 5 tane onda bir ile aynı uzunluğu kaplar, yani 0.5'tir. Beşte iki, 4 tane onda bir ile aynı uzunluğu kaplar, yani 0.4'tür.
:::

Üçüncü şerit beşte birlere bölünmüş. Her beşte bir, 2 tane onda bir kaplar. Yani beşte iki, 4 tane onda bir kaplar: $\frac{2}{5} = \frac{4}{10} = 0.4$. Bu, S5, Bölüm 3'teki denk kesirler kuralıdır: payı ve paydayı aynı sayıyla çarpın.
$$\frac{2}{5} = \frac{2 \times 2}{5 \times 2} = \frac{4}{10} = 0.4.$$

::: example ex:tenth-fifths (Bütün beşte birler)
Her beşte biri ondalık gösterimle yazın. Payı ve paydayı 2 ile çarpın:
$$\tfrac{1}{5} = \tfrac{2}{10} = 0.2, \quad \tfrac{2}{5} = 0.4, \quad \tfrac{3}{5} = 0.6, \quad \tfrac{4}{5} = 0.8.$$
:::

## Dörtte birler

Dörtte bir, onda birlerle tam olarak ölçülemez. İki onda bir az gelir, üç onda bir ise fazla gelir. Bu yüzden yüzde birleri kullanırız. @fig:tenth-quarter içindeki resme bakın.

::: figure fig:tenth-quarter {fig=s6-tenth-quarter width=0.8}
Her biri kalın çizgilerle 4 eşit parçaya, yani dörtte birlere bölünmüş iki yüzlük kare. (a) Bir dörtte bir, 5 çarpı 5 hücrelik bir bloktur: 25 hücre, yani 0.25. (b) Dörtte üç, 75 hücre, yani 0.75'tir.
:::

Kalın çizgiler yüzlük kareyi 4 eşit bloğa böler. Her blokta 5 satır ve her satırda 5 hücre vardır, yani blokta 25 hücre vardır. Böylece karenin dörtte biri 25 tane yüzde bir, dörtte üçü 75 tane yüzde birdir:
$$\tfrac{1}{4} = \tfrac{25}{100} = 0.25, \qquad \tfrac{3}{4} = \tfrac{75}{100} = 0.75.$$

::: proposition prop:tenth-fraction-to-decimal (Kesirden ondalık gösterime)
Bir kesrin paydasını bir doğal sayıyla çarparak 10 ya da 100 elde edebiliyorsanız, kesri ondalık gösterimle yazabilirsiniz. Payı da aynı sayıyla çarpın. Yeni pay, onda birlerin ya da yüzde birlerin sayısını verir.
:::

::: proof (Neden işe yarar)
Bir kesrin payını ve paydasını aynı sayıyla çarpmak, ona denk bir kesir verir (S5, Bölüm 3). Resimlerde parçalar daha küçük eşit parçalara bölünür ve boyalı uzunluk değişmez. Örneğin $\frac{1}{4} = \frac{1 \times 25}{4 \times 25} = \frac{25}{100}$ olur ve @fig:tenth-quarter içinde her dörtte bir 25 hücreye bölünmüştür. Paydası 10 ya da 100 olan bir kesir, onda birin ve yüzde birin anlamı gereği bir ondalık gösterimdir.
:::

Bazı kesirlerde bu yol işe yaramaz. 3 ile hiçbir doğal sayının çarpımı 10 ya da 100 etmez. Bu yüzden $\frac{1}{3}$ kesrini onda birlerle ya da yüzde birlerle yazamayız. $\frac{1}{3}$ ile ne olduğunu Bölüm 7 gösterir.

::: example ex:tenth-mixed-quarter (Ondalık gösterim olarak tam sayılı kesir)
$2\frac{3}{4}$ ve $\frac{7}{20}$ kesirlerini ondalık gösterimle yazın.

*Cevap.* $\frac{3}{4} = 0.75$ olduğundan $2\frac{3}{4} = 2.75$ olur. $\frac{7}{20}$ için 5 ile çarpın: $\frac{7 \times 5}{20 \times 5} = \frac{35}{100} = 0.35$.
:::

## Ondalık gösterimden kesre geri dönmek

Geri dönmek için ondalık gösterimi onda birler ya da yüzde birler olarak yazın. Sonra kesri, S5, Bölüm 3'teki gibi en sade biçimde yazın.

::: example ex:tenth-back (Kesir olarak ondalık gösterimler)
0.6, 0.45 ve 1.5 sayılarını en sade biçimdeki kesirlerle yazın.

*Cevap.* $0.6 = \frac{6}{10} = \frac{3}{5}$. $0.45 = \frac{45}{100} = \frac{9}{20}$, çünkü 45 ve 100'ün ikisi de 5'e bölünür. $1.5 = 1\frac{5}{10} = 1\frac{1}{2}$.
:::

::: pitfall pit:tenth-digits-as-fraction (Ondalık gösterim, rakamlarından ibaret değildir)
Kim, bir 4 gördüğü için $\frac{1}{4}$ kesrinin 0.4 olduğunu düşünüyor. Ama 0.4, $\frac{4}{10}$ demektir ve bu $\frac{1}{4}$'den büyüktür. Aynı şekilde $\frac{1}{2}$ de 0.2 değildir. Önce her zaman onda birleri ya da yüzde birleri bulun: $\frac{1}{4} = \frac{25}{100} = 0.25$.
:::

::: check chk:tenth-fractions
1. $\frac{4}{5}$, $\frac{1}{20}$ ve $3\frac{1}{2}$ kesirlerini ondalık gösterimle yazın.
2. 0.8 ve 0.25 sayılarını en sade biçimdeki kesirlerle yazın.
3. $\frac{2}{3}$ kesrini neden yüzde birlerle yazamazsınız?
:::
