---
title: İki işaretin arası
source: content/S3-multiplying-and-dividing/10-bar-graphs/03-between-two-marks.md
source_hash: "c8afe765"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, Eren ve Canan tatilde okudukları kitapları sayıyor. @fig:bgr-books içindeki sütun grafiğini çiziyorlar. Ölçek ikişer ikişer artıyor: 0, 2, 4, 6 ve böyle devam ediyor, tıpkı @sec:one-picture-for-two kısmında 2'yi gösteren resimler gibi. Canan'ın sütunu 12 işaretinde bitiyor, yani Canan 12 kitap okumuş. Kim'in sütunu 10'da bitiyor.

::: figure fig:bgr-books {fig=s3-bgr-books width=0.65}
Tatilde okunan kitaplar, ölçek ikişer ikişer artıyor: Canan 12, Eren 7, Kim 10.
:::

Eren'in sütunu 6 ile 8 işaretlerinin arasında, tam ortada bitiyor. 6 ile 8'in ortasındaki sayı 7'dir. Demek ki Eren 7 kitap okumuş.

::: proposition prop:bgr-between (İki işaretin ortası)
Ölçek ikişer ikişer artıyorsa, iki işaretin tam ortasında biten bir sütun, bu iki işaretin arasındaki sayıyı gösterir. Ölçek onar onar artıyorsa, iki işaretin tam ortasında biten bir sütun, alttaki işaretten 5 fazla olan sayıyı gösterir.
:::

::: proof (Neden işe yarar)
Ölçeğin her adımı aynı uzunluktadır. Ölçek ikişer ikişer artıyorsa bir adım 2'dir, yarım adım ise 1'dir. Ölçek onar onar artıyorsa bir adım 10'dur, yarım adım ise 5'tir. Tam ortada biten bir sütun, alttaki işaretin yarım adım ötesine gider.
:::

::: example ex:bgr-tens (Onar onar artan bir ölçek)
İşaretleri 0, 10, 20, 30 ve 40 olan bir grafikte bir sütun 30 ile 40'ın tam ortasında bitiyor. Sütun $30 + 5 = 35$ değerini gösterir.
:::

::: pitfall pit:bgr-half-step (Yarım adım her zaman 1 değildir)
Canan, 20 ile 30'un ortasında biten bir sütunu 21 diye okuyor. Ama adım 10'dur ve 10'un yarısı 5'tir. Sütun 25'i gösterir.
:::

::: check chk:bgr-books
1. Canan, Eren'den kaç kitap fazla okumuş?
2. Bir ölçek ikişer ikişer artıyor. Bir sütun 14 ile 16'nın tam ortasında bitiyor. Sütun neyi gösterir?
3. Bir ölçek beşer beşer artıyor. Bir sütun 0'dan sonraki üçüncü işarette bitiyor. Sütun neyi gösterir?
:::
