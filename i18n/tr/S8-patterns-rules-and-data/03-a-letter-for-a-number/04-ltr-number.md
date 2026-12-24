---
title: Harf bir sayıdır
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/04-ltr-number.md
source_hash: "d2abfa60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kuraldaki harf her zaman bir sayıdır. Bir nesne değildir. @fig:ltr-legs masaları ve ayaklarını gösteriyor. Her masanın 4 ayağı var. Masa sayısına $t$ deyin. O zaman ayak sayısı $4t$ olur.

::: figure fig:ltr-legs {fig=s8-ltr-legs width=1}
Masalar ve ayaklar. 1 masanın 4 ayağı, 2 masanın 8 ayağı, 3 masanın 12 ayağı var. $t$ masa olduğunda $4t$ ayak vardır.
:::

Burada $t$ bir masa değil, 3 gibi bir masa sayısıdır. “$4t$” ayak sayısıdır: $t = 3$ için 12'dir. “4 masa” demek değildir.

::: example ex:ltr-any-letter (Her harf olur)
Ayakların kuralında herhangi bir harf kullanılabilir: $4t$, $4n$ ya da $4k$. Her biri “masa sayısının 4 katı” der. İnsanlar çoğu zaman sayının neyi saydığını hatırlatan bir harf seçer, masa sayısı için $t$ gibi (İngilizcede masa “table” demektir).
:::

::: pitfall pit:ltr-thing (Nesne olarak harf)
Bir dükkânda bir kalem 3 tutuyor. Eren “$3p$” yazıyor ve bunu “3 kalem” diye okuyor. Ama bir kuralda $p$ bir sayı olmalıdır. $p$ kalem sayısıysa $3p$ ödenecek paradır: $p = 4$ kalem için $3p = 12$. Harfin hangi sayının yerine geçtiğini her zaman söyleyin: “$p$, kalem sayısıdır”.
:::

::: example ex:ltr-two-letters (Birlikte değişen iki sayı)
@fig:ltr-legs içinde masa sayısı ile ayak sayısı birlikte değişir. Canan, masa sayısı için $t$, ayak sayısı için $L$ yazıyor. O zaman kural $L = 4t$ olur. $t = 6$ için $L = 24$.
:::

::: example ex:ltr-chairs (Masaların çevresindeki sandalyeler)
Kare masalar yan yana bir sıra hâlinde duruyor. Her masanın üst kenarında bir sandalye ve alt kenarında bir sandalye var. Sıranın iki ucunda da birer sandalye var. $t$ masa için $2t + 2$ sandalye var. $t = 1$ için: 4 sandalye. $t = 10$ için: 22 sandalye.
:::

::: check chk:ltr-number
1. Bir örümceğin 8 bacağı var. $s$ örümceğin bacakları için bir kural yazın. 7 örümceğin kaç bacağı var?
2. Bir kutuda 6 yumurta var. $b$ kutu sayısıysa $6b$ neyi gösterir? $b = 5$ için hesaplayın.
3. Eren “$5c$, 5 kedi demektir” yazıyor. Yanlışın ne olduğunu açıklayın ve $5c$'nin ne anlama gelebileceğini yazın.
:::
