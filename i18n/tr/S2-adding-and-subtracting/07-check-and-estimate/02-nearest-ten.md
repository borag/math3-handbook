---
title: En yakın onluk
source: content/S2-adding-and-subtracting/07-check-and-estimate/02-nearest-ten.md
source_hash: "6858ca6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın 47 bilyesi var. Arkadaşı kaç bilyesi olduğunu soruyor ve Canan “yaklaşık 50” diyor. Neden 40 değil de 50? @fig:est-round-ten içindeki sayı doğrusuna bakın. 47, 40 ile 50 arasındadır. 47'den 50'ye 3 adım vardır. 47'den geriye 40'a 7 adım vardır. Demek ki 50 daha yakın olan onluktur.

::: figure fig:est-round-ten {fig=s2-est-round-ten width=0.8}
40'tan 50'ye kadar olan sayılar. 43, 40'a daha yakındır, 47 ise 50'ye daha yakındır. Kesikli çizgi ortadaki 45'i gösterir.
:::

Bir sayının yerine en yakın onluğu koymaya, sayıyı en yakın onluğa **yuvarlamak** denir. Yani 47, 50'ye yuvarlanır. 43 ise 40'a yuvarlanır, çünkü 43, 40'a 3 adım, 50'ye 7 adım uzaktadır.

Peki ya 45? 45 tam ortadadır: 40'a 5 adım, 50'ye 5 adım uzaktadır. İki onluk da eşit yakınlıktadır. Bu yüzden herkesin kabul ettiği bir kural vardır: ortadaki sayı yukarı yuvarlanır. 45, 50'ye yuvarlanır.

::: proposition prop:est-round-ten (En yakın onluğa yuvarlayın)
Bir sayıyı en yakın onluğa yuvarlamak için birler basamağındaki rakama bakın. Rakam 0, 1, 2, 3 ya da 4 ise aşağı yuvarlayın: onlukları koruyun ve birlikleri 0 yapın. Rakam 5, 6, 7, 8 ya da 9 ise yukarı yuvarlayın: bir onluk ekleyin ve birlikleri 0 yapın.
:::

::: proof (Neden işe yarar)
Birler basamağındaki rakama $d$ deyin. O zaman aşağıdaki onluk $d$ adım geridedir, yukarıdaki onluk ise $10 - d$ adım ileridedir. $d$ 0, 1, 2, 3 ya da 4 olduğunda $d$, $10 - d$'den küçüktür, bu yüzden aşağıdaki onluk daha yakındır. $d$ 6, 7, 8 ya da 9 olduğunda yukarıdaki onluk daha yakındır. $d$ 5 olduğunda ikisi de 5 adım uzaktadır ve kural yukarı yuvarlamayı söyler.
:::

::: example ex:est-round-tens (Birkaç sayıyı yuvarlayın)
En yakın onluğa yuvarlayın. 62'nin birliği 2'dir, bu yüzden aşağı yuvarlanıp 60 olur. 85'in birliği 5'tir, bu yüzden yukarı yuvarlanıp 90 olur. 96'nın birliği 6'dır, bu yüzden yukarı yuvarlanıp 100 olur: dokuz onluk ile bir onluk daha on onluk eder. 368, 370'e yuvarlanır, 203 ise 200'e yuvarlanır. 70 gibi 0 ile biten bir sayı zaten bir onluktur, bu yüzden 70 olarak kalır.
:::

::: pitfall pit:est-tens-digit-only (Yalnızca onluklara değil, birliklere bakın)
Eren, “38'in 3 onluğu var” diyerek 38'i 30'a yuvarlıyor. Oysa 38, 40'a 2 adım, 30'a 8 adım uzaktadır. En yakın onluk 40'tır. Yuvarlamak, birlikleri atmak değildir. Aşağıdaki onluk ile yukarıdaki onluk arasında seçim yapmak için birler basamağındaki rakama bakın.
:::

::: check chk:est-round-ten
1. En yakın onluğa yuvarlayın: 23, 58, 71, 95.
2. 30 ile 40 arasındaki hangi sayılar 40'a yuvarlanır?
3. 245 ve 504'ü en yakın onluğa yuvarlayın.
:::
