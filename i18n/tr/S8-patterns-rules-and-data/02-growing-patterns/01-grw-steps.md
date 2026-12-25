---
title: Büyüyen örüntüler
source: content/S8-patterns-rules-and-data/02-growing-patterns/01-grw-steps.md
source_hash: "955f3d59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:grw-opening içindeki artılara bir kez daha bakın. 1. adımda 5 karo var. 2. adımda 9 karo, 3. adımda 13 karo var. Canan sonraki adımı yapmak için her kolun ucuna bir karo daha koyuyor. Her adımın, kendinden önceki adıma yeni öğeler eklenerek kurulduğu örüntüye **büyüyen örüntü** denir. Bir adımın sırası, yani 1, 2, 3 ve böyle devam eden sayı, onun adım numarasıdır.

::: example ex:grw-next-cross (Sonraki artı)
4\. adımın her kolunda 4 karo var. Bu adımda $13 + 4 = 17$ karo var, çünkü 4 kolun her birine bir karo daha eklenir.
:::

Nokta örüntüleri de büyür. @fig:grw-dots Kim'in noktalardan yaptığı L şekillerini gösteriyor. Her L'nin köşesinde bir nokta ve bu noktadan çıkan, noktalardan oluşan iki kol var.

::: figure fig:grw-dots {fig=s8-grw-dots width=1}
Kim'in noktalardan yaptığı L şekilleri, 1. adımdan 4. adıma kadar. Her adımda her kolda bir nokta daha var.
:::

::: example ex:grw-corners (Kim'in L şekilleri)
1\. adımda 3 nokta, 2. adımda 5 nokta, 3. adımda 7 nokta ve 4. adımda 9 nokta var. Her adım 2 kolun her birine bir nokta ekler, bu yüzden sayı 2 artar. 5. adımda 11 nokta var.
:::

Büyüyen bir örüntünün sayıları bir liste oluşturur. Canan'ın artıları 5, 9, 13, 17 listesini verir ve liste dörder dörder artar. Kim'in L şekilleri 3, 5, 7, 9 listesini verir ve liste ikişer ikişer artar. Her adım her kola bir öğe ekler, bu yüzden sıçrama kolların sayısıdır.

::: example ex:grw-not-growing (Büyüyen bir örüntü değil)
Eren karoları diziyor: koyu, açık, koyu, açık, koyu, açık. Bu örüntü tekrarlıyor. Büyümüyor, çünkü hiçbir adım kendinden önceki adımdan büyük değil.
:::

::: pitfall pit:grw-one-more (Her kola bir tane daha)
Eren artıların 4. adımını 14 karoyla kuruyor. Yalnızca bir kola bir karo daha koymuş. Her kol büyümelidir, bu yüzden 4. adım için 3. adımdan 1 değil, 4 karo fazla gerekir.
:::

::: check chk:grw-steps
1. Canan'ın artılarının 5. adımını çizin. Bu adımda kaç karo var?
2. Kim'in L şekillerinin 6. adımında kaç nokta var?
3. Bir örüntünün her adımda birer nokta büyüyen 3 kolu var ve ortada nokta yok. 1. adımda 3 nokta var. 4. adımda kaç nokta var?
:::
