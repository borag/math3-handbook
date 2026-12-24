---
title: Hangi sayı daha büyük?
source: content/S2-adding-and-subtracting/02-count-to-1000/05-order-three-digits.md
source_hash: "25c03905"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in sınıfında 389 kapak var. Canan'ın sınıfında 412 kapak var. Hangi sınıfta daha fazla kapak var? @fig:count-compare içindeki bloklara bakın.

::: figure fig:count-compare {fig=s2-count-compare width=1}
(a) 389, 3 yüzlük, 8 onluk ve 9 birliktir. (b) 412, 4 yüzlük, 1 onluk ve 2 birliktir.
:::

Canan'ın sınıfının 4 plakası var. Eren'in sınıfının yalnızca 3 plakası var. Eren'in bütün çubukları ve küpleri bir araya gelse bile bir plaka daha etmez. Yani 412, 389'dan büyüktür. Bunu $412 > 389$ ya da $389 < 412$ diye yazarız.

::: proposition prop:thou-compare (Üç basamaklı sayıları karşılaştırma)
İki üç basamaklı sayıyı karşılaştırmak için önce yüzlüklere bakın. Yüzlüğü fazla olan sayı büyüktür. Yüzlükler aynıysa onluklara bakın. Onluklar da aynıysa birliklere bakın.
:::

::: proof (Neden işe yarar)
Bir sayıda en çok 9 onluk ve 9 birlik olabilir. Bu 99 eder ve 99, bir yüzlükten küçüktür. Bu yüzden bir yüzlük fazla olması, öbür sayının bütün onluklarından ve birliklerinden daha değerlidir. Aynı şekilde, bir onluk fazla olması 9 birlikten daha değerlidir.
:::

::: example ex:thou-same-hundreds (Yüzlükler aynı)
452 ile 437'yi karşılaştırın. İkisinde de 4 yüzlük var. O hâlde onluklara bakın: 5 onluk ve 3 onluk. 5 onluk daha fazladır. Yani $452 > 437$.
:::

::: example ex:thou-same-tens (Yüzlükler ve onluklar aynı)
528 ile 526'yı karşılaştırın. İkisinde de 5 yüzlük ve 2 onluk var. O hâlde birliklere bakın: 8, 6'dan büyüktür. Yani $528 > 526$.
:::

::: pitfall pit:thou-big-digits
Eren şöyle diyor: “389, 412'den büyüktür, çünkü 3, 8 ve 9 büyük rakamlardır.” Bu yanlıştır. Önce yüzlüklere bakın. 412'de 4 yüzlük var, 389'da ise yalnızca 3. Burada onluklardaki ve birliklerdeki rakamların önemi yoktur.
:::

Üç basamaklı bir sayı, bir ya da iki basamaklı her sayıdan büyüktür. Yani $102 > 98$. 102'de bir yüzlük var, 98'de hiç yok.

## Sayıları sıralayın

Sayıları en küçükten en büyüğe doğru sıralamak için önce en küçük sayıyı bulun. Sonra kalan sayıların en küçüğünü bulun ve böyle devam edin.

::: example ex:thou-order (Dört sayıyı sıralayın)
504, 450, 540 ve 405 sayılarını en küçükten en büyüğe doğru sıralayın. İki sayıda 4 yüzlük var: 450 ve 405. Bunlardan 405'in onluğu daha az, bu yüzden en küçük odur. Sonra 450 gelir. İki sayıda 5 yüzlük var: 504 ve 540. Bunlardan 504'ün onluğu daha az. Yani sıra 405, 450, 504, 540 olur. Sayı doğrusunda küçük sayı her zaman solda yer alır.
:::

::: check chk:thou-greater
1. 671 mi büyük, 617 mi? $>$ ile yazın.
2. 309 mu küçük, 390 mı? $<$ ile yazın.
3. 820, 280, 802 ve 208 sayılarını en küçükten en büyüğe doğru sıralayın.
:::
