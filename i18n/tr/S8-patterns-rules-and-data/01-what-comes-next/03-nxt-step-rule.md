---
title: Eşit sıçramalarla artan sayılar
source: content/S8-patterns-rules-and-data/01-what-comes-next/03-nxt-step-rule.md
source_hash: "6686a5cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan madenî para biriktiriyor. Başlangıçta 5 madenî parası var. Her hafta 3 madenî para ekliyor. 1, 2, 3 ve 4. haftalardan sonra 8, 11, 14 ve 17 madenî parası oluyor. @fig:nxt-hops bu sayıları bir sayı doğrusu üzerinde sıçramalar olarak gösteriyor.

::: figure fig:nxt-hops {fig=s8-nxt-hops width=1}
Canan'ın madenî paraları: 5'ten başlayıp her hafta 3 sıçrayarak 8, 11, 14 ve 17'ye. Bütün sıçramalar eşittir.
:::

5, 8, 11, 14, 17 listesinin bir başlangıcı ve bir sıçraması var. Liste 5'ten başlar ve her sayı kendinden önceki sayıdan 3 fazladır. Yani sıçrama 3'tür. “5'ten başlayın ve her seferinde 3 ekleyin” bir **adım kuralı**dır. Adım kuralı, ilk sayıyı ve her sayının kendinden önceki sayıdan nasıl bulunacağını söyler.

::: example ex:nxt-down (Azalan bir liste)
Eren'in 50 çıkartması var. Her gün bir arkadaşına 4 çıkartma veriyor. Günden güne 46, 42, 38, 34 çıkartması kalıyor. Adım kuralı “50'den başlayın ve her seferinde 4 çıkarın” olur.
:::

::: example ex:nxt-next (Sonraki sayılar)
Adım kuralı “2'den başlayın ve her seferinde 7 ekleyin” olsun. Liste 2, 9, 16, 23, 30, 37'dir. Her sayıyı bulmak için kendinden önceki sayıya 7 ekleyin.
:::

::: example ex:nxt-double (Büyüyen sıçramalar)
Kim'in bitkisinde 1 yaprak var. Her hafta yaprak sayısı iki katına çıkıyor: 1, 2, 4, 8, 16. Kural “1'den başlayın ve her seferinde iki katına çıkarın” olur. Bu bir kuraldır ama sıçramalar eşit değildir: 1, 2, 4 ve 8'dir. Bu kitapta bir adım kuralı her zaman aynı sayıyı ekler ya da çıkarır.
:::

Sonraki sayıyı bulmak için adım kuralını kullanmak kolaydır. Ama listede çok ilerideki bir sayı için kuralı pek çok kez kullanmanız gerekir. Canan'ın 20. haftadaki madenî para sayısı için 3'ü yirmi kez eklemeniz gerekir. Bölüm 3'te daha hızlı bir kural bulacaksınız.

::: pitfall pit:nxt-start (Listenin başı)
Kim “5'ten başlayın ve her seferinde 3 ekleyin” kuralını okuyor. 8, 11, 14, 17 yazıyor ve 5'i unutuyor. Başlangıç, listenin ilk sayısıdır. Önce onu yazın, sonra sıçramayı ekleyin.
:::

::: check chk:nxt-step
1. Listenin ilk 6 sayısını yazın: 4'ten başlayın ve her seferinde 5 ekleyin.
2. Listenin ilk 6 sayısını yazın: 60'tan başlayın ve her seferinde 8 çıkarın.
3. Canan'ın 5 madenî parası var ve her hafta 3 madenî para ekliyor. 8 hafta sonra kaç madenî parası olur?
:::
