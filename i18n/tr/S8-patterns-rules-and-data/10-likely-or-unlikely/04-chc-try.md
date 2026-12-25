---
title: Deneyin ve görün
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/04-chc-try.md
source_hash: "6de5d06f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

6 gelme olasılığı 6'da 1'dir. Her 6 atışta bir kez 6 gelir mi? Sam bir zarı 60 kez atıyor ve çetele tutuyor. @fig:chc-tally Sam'in sonuçlarını gösteriyor.

::: figure fig:chc-tally {fig=s8-chc-tally width=0.7}
Sam'in bir zarı 60 kez atışı. Her sayı 8 ile 12 arasında bir sayıda geldi. Olasılık 6'da 1 olduğu için $60 \div 6 = 10$ kez beklenir: kesikli çizgi.
:::

Olasılık 6'da 1 olduğu için her sayının yaklaşık $60 \div 6 = 10$ kez gelmesi beklenir. 3 ve 6 dışında hiçbir sayı tam 10 kez gelmedi. Ama bütün sayılar 10'a yakın. Olasılık budur: sonuçlar, olasılığa göre beklenen sayıya yakın olur ama her seferinde onunla aynı olmaz. Ne kadar çok denerseniz, bir sonucun bütün denemeler içindeki payı olasılığa o kadar yaklaşır.

::: example ex:chc-coin (Bir madenî paranın on kez atılması)
Mai bir madenî parayı 10 kez atıyor ve 7 kez tura geliyor. Para hileli mi? Henüz söylenemez: yalnızca 10 atışta 7 tura nadir değildir. Parayı 100 kez daha atıyor ve 52 tura geliyor. Şimdi turaların payı $\frac{1}{2}$'e yakın ve para hilesiz görünüyor.
:::

::: pitfall pit:chc-due (Bir sonuç hiçbir zaman “sırası gelmiş” olmaz)
Tom bir madenî parayı atıyor ve art arda 5 tura getiriyor. “Şimdi yazı gelme sırası.” diyor. Ama para hatırlamaz. Sonraki atışta yazı gelme olasılığı hâlâ 2'de 1'dir.
:::

::: check chk:chc-try
1. Bir zarı 120 kez atıyorsunuz. Yaklaşık kaç kez 4 gelmesini beklersiniz?
2. Bir madenî parayı 50 kez atıyorsunuz. Eren, tam 25 tura gelmesi gerektiğini söylüyor. Haklı mı?
3. 4 eşit parçalı bir çarkın 1 parçası mavi. Kim çarkı 40 kez çeviriyor. Yaklaşık kaç kez mavi gelmesini beklersiniz?
:::
