---
title: Deneyin ve görün
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/04-chc-try.md
source_hash: "6de5d06f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

6 gelme olabilirliği 6'da 1'dir. Her 6 atışta bir kez 6 gelir mi? Sam bir zarı 60 kez atıyor ve çetele tutuyor. @fig:chc-tally Sam'in sonuçlarını gösteriyor.

::: figure fig:chc-tally {fig=s8-chc-tally width=0.7}
Sam'in bir zarı 60 kez atışı. Her sayı 8 ile 12 arasında bir sayıda geldi. 6'da 1'lik olabilirlik $60 \div 6 = 10$ kezi düşündürür: kesikli çizgi.
:::

6'da 1'lik olabilirlik, her sayının yaklaşık $60 \div 6 = 10$ kez geleceğini düşündürür. 3 ve 6 dışında hiçbir sayı tam 10 kez gelmedi. Ama bütün sayılar 10'a yakın. Olabilirlik budur: sonuçlar, olabilirliğin düşündürdüğü sayıya yakın olur ama her seferinde onunla aynı olmaz. Ne kadar çok denerseniz, sonuçların bütün denemeler içindeki payı o kadar yaklaşır.

::: example ex:chc-coin (Bir madenî paranın on kez atılması)
Mai bir madenî parayı 10 kez atıyor ve 7 kez tura geliyor. Para hileli mi? Henüz söylenemez: yalnızca 10 atışta 7 tura nadir değildir. Parayı 100 kez daha atıyor ve 52 tura geliyor. Şimdi turaların payı $\frac{1}{2}$'e yakın ve para adil görünüyor.
:::

::: pitfall pit:chc-due (Bir sonuç hiçbir zaman “sırası gelmiş” olmaz)
Tom bir madenî parayı atıyor ve art arda 5 tura getiriyor. “Şimdi yazı gelme sırası.” diyor. Ama para hatırlamaz. Sonraki atışta yazı gelme olabilirliği hâlâ 2'de 1'dir.
:::

::: check chk:chc-try
1. Bir zarı 120 kez atıyorsunuz. Yaklaşık kaç kez 4 gelmesini beklersiniz?
2. Bir madenî parayı 50 kez atıyorsunuz. Eren, tam 25 tura gelmesi gerektiğini söylüyor. Haklı mı?
3. 4 eşit parçalı bir çarkın 1 parçası mavi. Kim çarkı 40 kez çeviriyor. Yaklaşık kaç kez mavi gelmesini beklersiniz?
:::
