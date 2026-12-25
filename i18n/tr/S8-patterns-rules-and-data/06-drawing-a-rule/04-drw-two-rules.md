---
title: Aynı ızgarada iki kural
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/04-drw-two-rules.md
source_hash: "2fe95d6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in kasabasında iki taksi firması var. A firması açılışta 5 lira, her kilometre için 1 lira alır: $k + 5$. B firması açılışta 1 lira, her kilometre için 3 lira alır: $3k + 1$. Hangisi daha ucuz? Kim, @fig:drw-two içindeki gibi iki kuralı aynı ızgarada çizer.

::: figure fig:drw-two {fig=s8-drw-two width=0.9}
A firması, $k + 5$, ve B firması, $3k + 1$, aynı ızgarada. Doğrular $(2, 7)$ noktasında kesişir: 2 km için ikisi de 7 lira alır. Kesişimden önce B daha ucuzdur, sonra A daha ucuzdur.
:::

Kısa bir yolculukta B'nin doğrusu daha aşağıdadır, bu yüzden B firması daha ucuzdur. B'nin doğrusu daha diktir, çünkü her kilometrede 3 yükselir, A'nın doğrusu ise 1 yükselir. Bu yüzden B'nin doğrusu A'nın doğrusuna yetişir ve onu geçer. Doğrular $(2, 7)$ noktasında kesişir: 2 km için iki firma da 7 lira ister. 2 km'den uzun bir yolculukta A firması daha ucuzdur.

| km | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| A, $k + 5$ | 5 | 6 | 7 | 8 | 9 |
| B, $3k + 1$ | 1 | 4 | 7 | 10 | 13 |

Tablo da aynı hikâyeyi anlatır: iki satır 2 km'de eşittir ve ondan sonra yer değiştirir.

::: example ex:drw-cheaper (Hangisi daha ucuz?)
6 km için A firmasının ücreti $6 + 5 = 11$ lira, B firmasının ücreti $18 + 1 = 19$ lira olur. A, 8 lira daha ucuzdur. Grafikte iki doğru arasındaki fark 6 km'de 8'dir.
:::

::: pitfall pit:drw-steeper (Daha dik olan her zaman daha pahalı değildir)
Eren şöyle diyor: “B'nin doğrusu daha dik, bu yüzden B firması her zaman daha pahalıdır.” 1 km için B 4 lira, A 6 lira alır. Daha dik bir doğru daha hızlı yükselir ama daha aşağıdan başlayabilir. İstediğiniz girdide doğruların yüksekliklerini karşılaştırın.
:::

::: check chk:drw-two-rules
1. Kilometre sayısı doğal sayı olan hangi yolculuklarda B daha ucuzdur?
2. $2n$ ve $n + 4$ kurallarını aynı ızgarada çizin. Doğrular nerede kesişir?
3. Üçüncü bir firma olan C, her kilometre için 4 lira alır ve açılışta hiçbir şey almaz. C hiç A'dan daha ucuz olur mu?
:::
