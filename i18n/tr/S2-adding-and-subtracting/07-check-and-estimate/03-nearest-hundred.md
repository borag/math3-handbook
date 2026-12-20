---
title: En yakın yüzlük
source: content/S2-adding-and-subtracting/07-check-and-estimate/03-nearest-hundred.md
source_hash: "226cf1c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okulda 368 çocuk var. Müdür, okulda “yaklaşık 400 çocuk” olduğunu söylüyor. Sayıyı en yakın yüzlüğe yuvarlıyor. @fig:est-round-hundred içindeki sayı doğrusuna bakın. 368, 300 ile 400 arasındadır. 368'den 400'e 32 adım vardır. 368'den geriye 300'e 68 adım vardır. Demek ki daha yakın olan yüzlük 400'dür.

::: figure fig:est-round-hundred {fig=s2-est-round-hundred width=0.8}
300'den 400'e kadar olan sayılar. 324, 300'e daha yakındır; 368 ise 400'e daha yakındır. Kesikli çizgi ortadaki 350'yi gösterir.
:::

324, 300'den 24 adım, 400'den 76 adım uzaktadır, bu yüzden 300'e yuvarlanır. Orta nokta 350'dir ve onluklardaki kuralın aynısıyla yukarı, 400'e yuvarlanır.

::: proposition prop:est-round-hundred (En yakın yüzlüğe yuvarlayın)
Bir sayıyı en yakın yüzlüğe yuvarlamak için onlar basamağındaki rakama bakın. Rakam 0, 1, 2, 3 ya da 4 ise aşağı yuvarlayın: yüzlükleri koruyun, onlukları ve birlikleri 0 yapın. Rakam 5, 6, 7, 8 ya da 9 ise yukarı yuvarlayın: bir yüzlük ekleyin, onlukları ve birlikleri 0 yapın.
:::

::: proof (Neden işe yarar)
Onlar basamağındaki rakam, sayının ortanın altında olup olmadığını söyler. Onlar basamağındaki rakam 4 ya da daha küçükse sayı, aşağıdaki yüzlüğün 50 fazlasından küçüktür, bu yüzden aşağıdaki yüzlüğe daha yakındır. Onlar basamağındaki rakam 5 ya da daha büyükse sayı, aşağıdaki yüzlüğün 50 fazlasına eşit ya da ondan büyüktür. O zaman yukarıdaki yüzlüğe daha yakındır ya da tam ortadadır ve kural yukarı yuvarlamayı söyler.
:::

::: example ex:est-round-hundreds (Birkaç sayıyı yuvarlayın)
En yakın yüzlüğe yuvarlayın. 512'de 1 onluk var, bu yüzden aşağı yuvarlanıp 500 olur. 279'da 7 onluk var, bu yüzden yukarı yuvarlanıp 300 olur. 951'de 5 onluk var, bu yüzden yukarı yuvarlanıp 1000 olur. 48'de 4 onluk var ve yüzlük yok, bu yüzden aşağı yuvarlanıp 0 olur.
:::

::: pitfall pit:est-round-twice (Sayının kendisinden bir kez yuvarlayın)
Kim, 349'u en yakın yüzlüğe yuvarlıyor. Önce onu en yakın onluğa yuvarlıyor: 350. Sonra 350'yi en yakın yüzlüğe yuvarlıyor: 400. Oysa 349, 300'den 49 adım, 400'den 51 adım uzaktadır. 300'e daha yakındır. İki kez yuvarlamak sayıyı fazla uzağa götürdü. En yakın yüzlüğe yuvarlamak için sayının kendisinin onlar basamağındaki rakama bakın: 349'da 4 onluk var, bu yüzden 300'e yuvarlanır.
:::

::: check chk:est-round-hundred
1. En yakın yüzlüğe yuvarlayın: 230, 470, 650, 819.
2. 449'u en yakın yüzlüğe yuvarlayın. Sonra en yakın onluğa yuvarlayın.
3. En yakın yüzlüğe yuvarlandığında 600 olan bir sayı var. Bu sayı en az kaç olabilir? En çok kaç olabilir?
:::
