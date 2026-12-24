---
title: Şekil grafiği
source: content/S2-adding-and-subtracting/12-picture-graphs/02-picture-graph.md
source_hash: "b417022c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öğretmen çetele tablosundan bir çizim daha yapıyor. Her meyve için bir satır çiziyor. Her satırda her çocuk için bir meyve çiziyor. Meyvelerin hepsi aynı boydadır ve sütunlar hâlinde alt alta durur. Her meyveyi kendi resmiyle gösterdiği için buna nesne grafiği denir. Resimler yerine yıldız ya da kare gibi şekiller çizersek buna **şekil grafiği** denir. Grafiğin üstünde bir başlık vardır, böylece herkes grafiğin neyi gösterdiğini bilir. @fig:pic-picture, Kim'in sınıfının nesne grafiğidir.

::: figure fig:pic-picture {fig=s2-graph-picture width=0.85}
“En sevdiğimiz meyve” nesne grafiği. Her resim bir çocuğu gösterir.
:::

Şimdi hangi meyvenin kazandığını görmek için saymanız gerekmez. Elma satırı en uzundur, bu yüzden en çok çocuğun cevabı elmadır. Portakal satırı en kısadır.

::: proposition prop:pic-longest-row (En uzun satırda en çok şey vardır)
Bir nesne ya da şekil grafiğinde bütün resimler aynı boydadır ve aynı sütunlarda durur. O zaman en uzun satırda en çok, en kısa satırda en az şey vardır.
:::

::: proof (Neden işe yarar)
Aynı sütundaki resimler, @sec:match-one-to-one kısmındaki gibi, birebir eşleşir. İki satır alın. Kısa satırın her resminin uzun satırda tam üstünde ya da altında bir eşi vardır. Uzun satırda eşi olmayan resimler artar. Bu yüzden uzun satırda daha çok resim vardır.
:::

::: example ex:pic-how-many-more (Elma, portakaldan kaç fazla?)
@fig:pic-picture içindeki elma ve portakal satırlarına bakın. İlk 3 elmanın altında bir portakal vardır. Sonraki 4 elmanın eşi yoktur. Demek ki elma isteyen çocuk sayısı, portakal isteyen çocuk sayısından 4 fazladır. Bunu ileriye doğru sayarak da bulabilirsiniz: 3'ten 7'ye 4 vardır, yani $7 - 3 = 4$.
:::

::: pitfall pit:pic-uneven (Uzun satır her zaman daha fazla demek değildir)
Tom, @fig:pic-uneven içinde elma ve muz grafiği çiziyor. Elmaları birbirinden uzak, muzları birbirine yakın çiziyor. Elma satırı daha uzun görünüyor ama bu satırda 5 elma var, muz satırında ise 6 muz var. Resimler aynı boyda olmalı ve aynı sütunlarda durmalıdır. Ancak o zaman en uzun satırda en çok şey vardır.
:::

::: figure fig:pic-uneven {fig=s2-graph-uneven width=0.85}
Tom'un grafiği: geniş aralıklı 5 elma ve sık dizilmiş 6 muz. Hangi satırda daha fazla var?
:::

::: check chk:pic-picture
1. @fig:pic-picture içinde kaç çocuk üzüm istiyor?
2. En az çocuk hangi meyveyi istiyor?
3. Üzüm isteyen çocuk sayısı, muz isteyenlerden kaç fazla?
:::
