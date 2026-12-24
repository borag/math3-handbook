---
title: Hamlelerle çıkarma
source: content/S2-adding-and-subtracting/03-add-in-your-head/03-hops-back-and-up.md
source_hash: "3eb680c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın 63 boncuğu var. Bunlardan 28'ini bir zincir için kullanıyor. Kaç boncuk kalır? Bu, $63 - 28$ işlemidir. Canan boş sayı doğrusunda geriye doğru sıçrıyor. @fig:head-back-line içindeki resme bakın.

::: figure fig:head-back-line {fig=s2-head-back-line width=1}
$63 - 28$: önce 20 geri giderek 43'e, sonra 3 geri giderek onluğa, yani 40'a, sonra 5 daha geri giderek 35'e gelin.
:::

Canan 28'i 20 ve 8 olarak ayırıyor. 20 geri gidiyor, 63'ten 43'e geliyor. Sonra 8 çıkarması gerekiyor. 43'ten 40'a kadar 3 vardır, bu yüzden 3 geri giderek 40'a geliyor. Sonra kalan 5'i de geri gidiyor ve 35'e ulaşıyor. Demek ki $63 - 28 = 35$.

::: example ex:head-back-52 (Geriye sıçrayın)
$82 - 47$. 40 geri gidin: 82'den 42'ye gelin. Sonra 7 çıkarın: 2 geri giderek 40'a, 5 daha geri giderek 35'e gelin. Demek ki $82 - 47 = 35$.
:::

## İleriye doğru sayın

Eren, $63 - 28$ işlemini başka bir yolla yapıyor. Şöyle düşünüyor: “28 ile kaç toplarsam 63 olur?” 28'den başlıyor ve 63'e doğru ileriye doğru sıçrıyor. @fig:head-count-up içindeki resme bakın.

::: figure fig:head-count-up {fig=s2-head-count-up width=1}
İleriye doğru sayarak $63 - 28$: 28'den 30'a 2'lik bir sıçrama, 30'dan 60'a 30'luk bir sıçrama ve 60'tan 63'e 3'lük bir sıçrama. Sıçramalar $2 + 30 + 3 = 35$ eder.
:::

Eren, 28'den 30'a 2 sıçrıyor. Sonra 30'dan 60'a 30 sıçrıyor. Sonra 60'tan 63'e 3 sıçrıyor. Sıçramaları topluyor: $2 + 30 + 3 = 35$. Bu, Canan'ın bulduğu cevapla aynıdır.

::: proposition prop:head-count-up (Çıkarmak için ileriye doğru sayın)
$63 - 28$ işlemini bulmak için 28'den başlayıp 63'e doğru ileriye doğru sıçrayabilirsiniz. Sıçramaların toplamı farkı verir.
:::

::: proof (Neden işe yarar)
Fark, sayı doğrusunda 28'den 63'e olan uzaklıktır. Canan bu yolu 63'ten geriye doğru 28'e gider. Eren aynı yolu 28'den ileriye doğru 63'e gider. Yolun uzunluğu iki yönde de aynıdır. Bu yüzden Eren'in sıçramaları toplanınca fark bulunur.
:::

İleriye doğru saymak, iki sayı birbirine yakınsa iyidir. $71 - 68$ için ileriye doğru sayın: 68'den 70'e 2, 70'ten 71'e 1 vardır. Demek ki fark 3'tür. 68 geri gitmek çok daha uzun sürerdi.

::: pitfall pit:head-answer-is-hops
İleriye doğru sayarken cevap, durduğunuz sayı değil, sıçramaların toplamıdır. @fig:head-count-up içinde Eren 63'te durur. Ama cevap 35'tir; bu, bütün sıçramalarının uzunluğudur.
:::

::: check chk:head-hops-back
1. $74 - 36$ işlemini geriye sıçramalarla yapın.
2. $91 - 87$ işlemini ileriye doğru sayarak yapın.
3. $65 - 29$ işlemini en çok sevdiğiniz yolla yapın. Sonra öbür yolla da yapın.
:::
