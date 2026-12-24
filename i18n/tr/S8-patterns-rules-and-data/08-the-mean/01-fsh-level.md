---
title: Kuleleri eşitleyin
source: content/S8-patterns-rules-and-data/08-the-mean/01-fsh-level.md
source_hash: "74d87c37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in, elmaların hepsini saymadan onları paylaştırmak için bir yolu var. Her çocuk için bir küp kulesi yapar, her elma için bir küp koyar. Sonra bütün kuleler aynı yüksekliğe gelene kadar uzun kulelerden kısa kulelere küp taşır. @fig:fsh-level içinde onun hamleleri görülüyor.

::: figure fig:fsh-level {fig=s8-fsh-level width=1}
(a) 7, 3, 6 ve 4 küplük kuleler. Eren, çember içindeki 2 küpü Kim'in kulesinden kendi kulesine, çember içindeki küpü de Mai'nin kulesinden Sam'in kulesine taşır. Kesikli kareler küplerin nereye gideceğini gösterir. (b) Hamlelerden sonra dört kulenin hepsi 5 küp yüksekliğindedir.
:::

Kim'in kulesinde 2 küp fazla, Eren'in kulesinde 2 küp eksik var. Bu yüzden 2 küp Kim'den Eren'e gider. Mai'nin kulesinde 1 küp fazla, Sam'in kulesinde 1 küp eksik var. Bu yüzden 1 küp Mai'den Sam'e gider. Şimdi her kule 5 küp yüksekliğinde.

Kuleler eşitlendikten sonraki yüksekliğe sayıların **aritmetik ortalama**sı denir. 7, 3, 6 ve 4 sayılarının aritmetik ortalaması 5'tir. Aritmetik ortalama adil paydır: toplam eşit olarak paylaştırıldığında her birine düşen miktardır. İnsanlar aritmetik ortalamaya çoğu zaman sadece ortalama der.

::: example ex:fsh-three (Üç kule)
2, 9 ve 7 küplük kuleler. 9 küplük kule, 2 küplük kuleye 3 küp verir. 7 küplük kule de ona 1 küp verir. Şimdi kuleler 6, 6 ve 6 küp olur. 2, 9 ve 7 sayılarının aritmetik ortalaması 6'dır.
:::

::: pitfall pit:fsh-take-all (Eşitlemeyen hamleler)
Eren, Kim'in 7 küplük kulesinden 3 küpü kendi 3 küplük kulesine taşır. Şimdi onun kulesi 6, Kim'in kulesi 4 olur. Kuleler hâlâ eşit değildir. Yalnızca seviyenin üstündeki küpleri taşıyın ve yalnızca seviyenin altındaki yeri doldurun. Bir seferde bir küp taşıyıp yeniden de bakabilirsiniz.
:::

::: check chk:fsh-level
1. 5, 1 ve 3 küplük kuleleri eşitleyin. Aritmetik ortalamaları kaçtır?
2. 8, 2, 5 ve 5 küplük kuleleri eşitleyin. Aritmetik ortalamaları kaçtır?
3. Dört kulenin hepsi 6 küp yüksekliğinde. Aritmetik ortalamaları kaçtır?
:::
