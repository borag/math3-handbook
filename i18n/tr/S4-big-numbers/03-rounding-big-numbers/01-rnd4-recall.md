---
title: En yakın onluk ve en yakın yüzlük
source: content/S4-big-numbers/03-rounding-big-numbers/01-rnd4-recall.md
source_hash: "64c998ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S2, Bölüm 7'de bir sayıyı en yakın onluğa ve en yakın yüzlüğe [[round|yuvarlamayı]] öğrendiniz. Burada bunu dört basamaklı sayılarla yeniden yapıyoruz.

## 4372'yi yuvarlama

4372'ye @fig:s4-rnd4-recall içindeki iki sayı doğrusunda bakın.

::: figure fig:s4-rnd4-recall {fig=s4-rnd4-recall width=1}
(a) 4372, 4370 ile 4380 arasındadır. 4370'e 2, 4380'e 8 uzaklıktadır. (b) 4372, 4300 ile 4400 arasındadır. 4300'e 72, 4400'e 28 uzaklıktadır. Kesikli çizgiler orta noktaları gösterir.
:::

En yakın onluğa yuvarlamak için 4372'nin arasında olduğu iki onluğu bulun: 4370 ve 4380. 4372, (a) resminde görüldüğü gibi 4370'e 2, 4380'e 8 uzaklıktadır. Yani daha yakın onluk 4370'tir ve 4372, 4370'e yuvarlanır.

En yakın yüzlüğe yuvarlamak için 4372'nin arasında olduğu iki yüzlüğü bulun: 4300 ve 4400. 4372, (b) resminde görüldüğü gibi 4300'e 72, 4400'e 28 uzaklıktadır. Yani daha yakın yüzlük 4400'dür. En yakın yüzlüğe yuvarlanınca 4372, 4400 olur. Bunu orta noktadan da görebilirsiniz: 4300 ile 4400'ün orta noktası 4350'dir ve 72, 50'den büyüktür, yani 4372 orta noktayı geçmiştir.

## Ortadaki sayı yukarı yuvarlanır

4350 için ne yapacağız? 4350 tam ortadadır: 4300'e 50, 4400'e 50 uzaklıktadır. İki yüzlük de eşit uzaklıktadır. S2'de olduğu gibi insanlar bir kural üzerinde anlaşmıştır: ortadaki sayı yukarı yuvarlanır. Bu yüzden 4350, 4400'e yuvarlanır. Aynı biçimde 4375, en yakın onluğa yuvarlanınca 4380 olur.

::: example ex:rnd4-four-digits (Birkaç sayıyı yuvarlayın)
6819'u ve 2350'yi en yakın onluğa ve en yakın yüzlüğe yuvarlayın.

*Cevap.* 6819, 6810 ile 6820 arasındadır. 6810'a 9, 6820'ye 1 uzaklıktadır, bu yüzden en yakın onluğa yuvarlanınca 6820 olur. 6800 ile 6900 arasındadır ve 6800'ü yalnızca 19 geçmiştir, bu yüzden en yakın yüzlüğe yuvarlanınca 6800 olur. 2350 zaten bir onluktur, bu yüzden en yakın onluğa yuvarlanınca 2350 kalır. 2300 ile 2400'ün orta noktasıdır, bu yüzden en yakın yüzlüğe yukarı yuvarlanır ve 2400 olur.
:::

::: pitfall pit:rnd4-cut-off (Yuvarlamak, kesip atmak değildir)
Eren, 4372'yi en yakın yüzlüğe yuvarlıyor. 43 yüzlüğü tutuyor ve 4300 yazıyor. Ama 4372, 4300'e 72, 4400'e yalnızca 28 uzaklıktadır. Yuvarlamak rakamları kesip atmaz. İki yüzlükten daha yakın olanı bulur.
:::

::: check chk:rnd4-recall
1. 3846'yı en yakın onluğa ve en yakın yüzlüğe yuvarlayın.
2. 7250'yi en yakın yüzlüğe yuvarlayın.
3. 1608 hangi iki yüzlüğün arasındadır? Hangisi daha yakındır?
:::
