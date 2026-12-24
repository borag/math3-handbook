---
title: Önce onluklara bakın
source: content/S1-numbers-to-100/08-tens-and-ones/03-compare.md
source_hash: "737f51bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

52 mi büyük, 48 mi? @fig:compare-tens içindeki resme bakın. 52'de 5 onluk deste var, 48'de ise yalnızca 4 onluk deste var. 48'de daha çok tek çubuk var, ama 8 tek çubuk bir desteden azdır. Yani 52 daha büyüktür: $52 > 48$.

::: figure fig:compare-tens {fig=s1-compare-tens width=0.55}
52 ve 48. Çerçeveli deste, 48'de olmayan onluktur.
:::

::: proposition prop:compare-tens-first (Önce onluklara bakın)
İki basamaklı iki sayıyı karşılaştırmak için önce onluklara bakın. Onluğu daha çok olan sayı daha büyüktür. Onluklar aynıysa daha çok birliği olan sayı daha büyüktür.
:::

::: proof (Neden işe yarar)
Bir onluk fazlası, on çubuk fazlası demektir. Öbür sayının tek çubukları en çok 9 fazla olabilir. 9 çubuk bir onluktan azdır, bu yüzden birlikler bir onluğun yerini hiçbir zaman tutamaz. Birlikler ancak onluklar aynı olduğunda karar verir.
:::

::: example ex:compare-same-tens (Aynı onluklar)
63 mü büyük, 67 mi? İkisinde de 6 onluk var. Sonra birliklere bakın: 7, 3'ten fazladır. Yani $67 > 63$.
:::

::: pitfall pit:bigger-digit (Büyük bir rakam büyük bir sayı demek değildir)
Bazı çocuklar 9 büyük bir rakam olduğu için 29'un 31'den büyük olduğunu düşünür. Ama 29'da yalnızca 2 onluk var, 31'de ise 3 onluk var. 9 birler basamağında olduğu için yalnızca 9 değerindedir. Her zaman önce onlar basamağına bakın.
:::

::: check chk:compare
1. 71 mi büyük, 17 mi?
2. 45 mi büyük, 48 mi?
3. 39 ile 40 arasına $<$ ya da $>$ yazın.
:::
