---
title: Harf bir sayıdır
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/04-ltr-number.md
source_hash: "d2abfa60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kuraldaki harf her zaman bir sayıdır. Bir nesne değildir. @fig:ltr-legs masaları ve ayaklarını gösteriyor. Her masanın 4 ayağı var. Masa sayısına $m$ deyin. O zaman ayak sayısı $4m$ olur.

::: figure fig:ltr-legs {fig=s8-ltr-legs width=1}
Masalar ve ayaklar. 1 masanın 4 ayağı, 2 masanın 8 ayağı, 3 masanın 12 ayağı var. $m$ masa olduğunda $4m$ ayak vardır.
:::

Burada $m$ bir masa değil, 3 gibi bir masa sayısıdır. “$4m$” ayak sayısıdır: $m = 3$ için 12'dir. “4 masa” demek değildir.

::: example ex:ltr-any-letter (Her harf olur)
Ayakların kuralında herhangi bir harf kullanılabilir: $4m$, $4n$ ya da $4k$. Her biri “masa sayısının 4 katı” der. İnsanlar çoğu zaman sayının neyi saydığını hatırlatan bir harf seçer, masa sayısı için $m$ gibi.
:::

::: pitfall pit:ltr-thing (Nesne olarak harf)
Bir dükkânda bir kalemin fiyatı 3 lira. Eren “$3k$” yazıyor ve bunu “3 kalem” diye okuyor. Ama bir kuralda $k$ bir sayı olmalıdır. $k$ kalem sayısıysa $3k$ ödenecek paradır: $k = 4$ kalem için $3k = 12$. Harfin hangi sayının yerine geçtiğini her zaman söyleyin: “$k$, kalem sayısıdır”.
:::

::: example ex:ltr-two-letters (Birlikte değişen iki sayı)
@fig:ltr-legs içinde masa sayısı ile ayak sayısı birlikte değişir. Canan, masa sayısı için $m$, ayak sayısı için $A$ yazıyor. O zaman kural $A = 4m$ olur. $m = 6$ için $A = 24$.
:::

::: example ex:ltr-chairs (Masaların çevresindeki sandalyeler)
Kare masalar yan yana bir sıra hâlinde duruyor. Her masanın karşılıklı iki kenarında birer sandalye var. Sıranın iki ucunda da birer sandalye var. $m$ masa için $2m + 2$ sandalye var. $m = 1$ için: 4 sandalye. $m = 10$ için: 22 sandalye.
:::

::: check chk:ltr-number
1. Bir örümceğin 8 bacağı var. $s$ örümceğin bacakları için bir kural yazın. 7 örümceğin kaç bacağı var?
2. Bir kutuda 6 yumurta var. $k$ kutu sayısıysa $6k$ neyi gösterir? $k = 5$ için değerini bulun.
3. Eren “$5k$, 5 kedi demektir” yazıyor. Yanlışın ne olduğunu açıklayın ve $5k$'nin ne anlama gelebileceğini yazın.
:::
