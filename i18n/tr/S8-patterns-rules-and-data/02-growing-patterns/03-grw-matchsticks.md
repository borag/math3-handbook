---
title: Bir örüntü, onu görmenin iki yolu
source: content/S8-patterns-rules-and-data/02-growing-patterns/03-grw-matchsticks.md
source_hash: "2d720942"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren, @fig:grw-sticks içindeki gibi kibrit çöpleriyle yan yana kareler yapıyor. Bir kare için 4 çöp gerekir. Yan yana iki kare bir çöpü paylaşır, bu yüzden onlar için 8 değil, 7 çöp gerekir.

::: figure fig:grw-sticks {fig=s8-grw-sticks width=1}
Kibrit çöplerinden yapılmış 1, 2, 3 ve 4 karelik sıralar. Bunlar için 4, 7, 10 ve 13 çöp gerekir.
:::

Çöp sayıları 4, 7, 10, 13'tür. Liste 3'er 3'er artar: her yeni kare için bir üst, bir alt ve bir yan gerekir. Canan ve Eren 4 karelik sırayı iki ayrı biçimde görüyor, @fig:grw-two-ways içindeki gibi.

::: figure fig:grw-two-ways {fig=s8-grw-two-ways width=1}
4 karenin 13 çöpünü saymanın iki yolu. (a) Canan bir ilk kare görüyor, sonra öbür 3 karenin her biri için 3 çöp. (b) Eren solda bir çöp görüyor, sonra 4 karenin her biri için 3 çöp.
:::

::: example ex:grw-lan-way (Canan'ın yolu)
Canan 4 çöplük ilk kareyi görüyor. Öbür karelerin her biri 3 çöp ekliyor. 4 karelik bir sırada ilk kareden sonra 3 kare daha var, bu yüzden $4 + 3 \times 3 = 13$ çöp gerekir. 10 karelik bir sıra için $4 + 3 \times 9 = 31$ çöp gerekir.
:::

::: example ex:grw-ben-way (Eren'in yolu)
Eren solda bir çöp görüyor. Sonra her kare bir üst, bir alt ve bir sağ yan ekliyor: 3 çöp. 4 karelik bir sıra için $1 + 3 \times 4 = 13$ çöp gerekir. 10 karelik bir sıra için $1 + 3 \times 10 = 31$ çöp gerekir.
:::

İki yol da aynı sayıyı verir. Böyle olmalıdır: ikisi de aynı çöpleri sayar. İki yol aynı sonucu verdiğinde sayımdan emin olabilirsiniz. Eren'in yolunu kullanmak daha kolaydır, çünkü kare sayısı doğrudan çarpmaya girer.

::: proposition prop:grw-sticks (Yan yana kareler)
Kibrit çöplerinden yapılmış $n$ karelik bir sıra için $1 + 3 \times n$ çöp gerekir.
:::

::: proof (Neden işe yarar)
Eren gibi sayın. Solda bir çöp var. $n$ karenin her biri 3 çöp ekler: bir üst, bir alt ve bir sağ yan. Bu, $3 \times n$ çöp eder, soldaki çöple birlikte $1 + 3 \times n$ olur.
:::

::: example ex:grw-kim-way (Üçüncü bir yol)
Kim “Her karede 4 çöp var, bu yüzden 4 karede $4 \times 4 = 16$ çöp var. Ama kareler arasındaki 3 çöp iki kez sayıldı” diyor. Demek ki sıra için $16 - 3 = 13$ çöp gerekir. Bu yol da 13 verir.
:::

::: pitfall pit:grw-four-each (Her kareye dört çöp)
“Bir kare için 4 çöp gerekir, bu yüzden 10 kare için 40 çöp gerekir.” Bu sayım, paylaşılan her çöpü iki kez sayar. 10 karelik bir sırada paylaşılan 9 çöp var, bu yüzden $40 - 9 = 31$ çöp gerekir.
:::

::: check chk:grw-matchsticks
1. 6 karelik bir sıra için kaç çöp gerekir? Cevabı iki yolla bulun.
2. Eren'in 40 çöpü var. Yan yana kaç kare yapabilir? Artan çöp var mı?
3. Kibrit çöplerinden bir üçgen sırası yapılıyor. Her üçgen komşusuna göre ters duruyor. 1, 2, 3, 4 üçgen için 3, 5, 7, 9 çöp gerekiyor. 10 üçgen için kaç çöp gerekir?
:::
