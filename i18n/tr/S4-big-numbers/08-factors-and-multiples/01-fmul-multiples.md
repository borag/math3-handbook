---
title: Katlar
source: content/S4-big-numbers/08-factors-and-multiples/01-fmul-multiples.md
source_hash: "11b51fce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

6'dan başlayarak altışar sayın: 6, 12, 18, 24, 30 ve böyle devam eder. Bu kısımda bu sayılara bir ad verecek, bir sayının bunlardan biri olup olmadığını anlamayı öğreneceksiniz.

## altışar sıçramalar

Eren sayı doğrusunda 0'dan başlar ve altışar sıçrar. Vardığı yerleri @fig:s4-fmul-hops içindeki resimde görebilirsiniz.

::: figure fig:s4-fmul-hops {fig=s4-fmul-hops width=0.9}
0'dan başlayan altışar sıçramalar. 6, 12, 18, 24, 30 ve 36'ya varırlar.
:::

Eren $1 \times 6 = 6$, $2 \times 6 = 12$, $3 \times 6 = 18$, $4 \times 6 = 24$ ve $5 \times 6 = 30$ sayılarına varır. Bu sayılar 6'nın **kat**larıdır. 6'nın katı, 6'nın bir sayma sayısıyla (1, 2, 3 ve devamı) çarpımıdır. 6'nın ilk beş katı 6, 12, 18, 24 ve 30'dur. Liste burada durmaz: Eren her zaman bir sıçrama daha yapabilir.

2'nin katları 2, 4, 6, 8, 10 ve böyle devam eder. Bunları çift sayılar olarak tanıyorsunuz. 10'un katları 10, 20, 30, 40 ve böyle devam eder.

## Kat mı?

@fig:s4-fmul-rows içindeki resimde 3 satır var, her satırda 6 pul. Toplam 18 pul var, yani 18, 3 tane altıdır. Bu, 18'in 6'nın katı olduğunu söyler. Ayrıca 18'in 3'ün de katı olduğunu söyler, çünkü 18, 6 tane üçtür.

::: figure fig:s4-fmul-rows {fig=s4-fmul-rows width=0.6}
3 satır altışar pul 18 eder. Yani 18, 6'nın da katıdır, 3'ün de.
:::

20, 6'nın katı mı? Bölün: $20 \div 6 = 3$ kalan 2. Altışar üç sıçrama 18'e varır, bir sonraki sıçrama ise 20'nin üzerinden atlayıp 24'e varır. Demek ki 20, 6'nın katı değildir. Bir sayıyı 6'ya böldüğünüzde kalan 0 ise o sayı 6'nın katıdır.

::: example ex:fmul-is-multiple (Kat mı, değil mi?)
42, 7'nin katı mı? 50, 8'in katı mı?

*Cevap.* $6 \times 7 = 42$, yani 42, 7'nin katıdır. 50 için $6 \times 8 = 48$ ve $7 \times 8 = 56$. 50 sayısı bunların arasındadır ve $50 \div 8 = 6$ kalan 2. Demek ki 50, 8'in katı değildir.
:::

## İki kat birlikte

Kim'in 12, Canan'ın 18 çıkartması var. İki sayı da 6'nın katıdır. İkisinin birlikte 30 çıkartması var ve 30 da 6'nın katıdır. Bu her zaman böyledir.

::: proposition prop:fmul-add-multiples (İki katı toplamak)
Bir sayının iki katını toplarsanız toplam da o sayının katıdır.
:::

::: proof (Neden işe yarar)
@fig:s4-fmul-sum içindeki resme bakın. 12, altışarlık 2 satırdır, 18 de altışarlık 3 satır. Satırları bir araya getirin. $2 + 3 = 5$ tane altışarlık satır elde edersiniz ve bu $5 \times 6 = 30$ eder. Aynı biçimde, kaç tane altışarlık satır olursa olsun, başka kaç tane altışarlık satırla birleşince yine altışarlık satırlar oluşur.
:::

::: figure fig:s4-fmul-sum {fig=s4-fmul-sum width=0.6}
Altışarlık 2 satır (12 dolu pul) ile altışarlık 3 satır (18 halka) birlikte altışarlık 5 satır yapar, bu da 30'dur.
:::

::: pitfall pit:fmul-smaller (Katlar daha küçük değildir)
Eren, $6 \div 3 = 2$ olduğu için 2 ve 3'ün 6'nın katı olduğunu söylüyor. Oysa 6'nın katları, altışar sıçramaların vardığı sayılardır: 6, 12, 18 ve böyle devam eder. 6'nın hiçbir katı 6'dan küçük değildir. 6'nın en küçük katı 6'nın kendisidir, çünkü $1 \times 6 = 6$.
:::

::: check chk:fmul-multiples
1. 7'nin ilk beş katını yazın.
2. 45, 5'in katı mı? 6'nın katı mı?
3. Kim'in 24, Canan'ın 16 kartı var. İki sayı da 8'in katıdır. Toplamadan, toplamlarının 8'in katı olup olmadığını söyleyin.
:::
