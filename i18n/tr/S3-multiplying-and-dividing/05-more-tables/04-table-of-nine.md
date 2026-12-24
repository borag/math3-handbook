---
title: 9'un çarpım tablosu
source: content/S3-multiplying-and-dividing/05-more-tables/04-table-of-nine.md
source_hash: "ae3fbc73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dokuz, ondan bir eksiktir. Yani 9'luk 4 grup, 10'luk 4 grubun her birinden bir nesne çıkarılmış hâlidir. @fig:mt-nines (a) içinde onluk 4 çubuk var ve her çubuğun üstteki karesi beyaz. Çubuklarda $4 \times 10 = 40$ kare var ve bunların 4'ü beyaz. Böylece $4 \times 9 = 40 - 4 = 36$.

::: figure fig:mt-nines {fig=s3-mt-nines width=0.85}
(a) Her çubuğun bir karesi beyaz bırakılmış onluk 4 çubuk: $4 \times 9 = 40 - 4 = 36$. (b) 9'un çarpım tablosu.
:::

::: proposition prop:mt-nines (Dokuzlar, bir grup eksik onluklardır)
Bir sayının 9 ile çarpımı, sayının 10 ile çarpımından sayının kendisinin çıkarılmasıdır. Örneğin $6 \times 9 = 60 - 6 = 54$.
:::

::: proof (Neden işe yarar)
9'luk bir grup, bir nesnesi çıkarılmış 10'luk bir gruptur. Bu yüzden 9'luk 6 grup, her birinden bir nesne, yani toplam 6 nesne çıkarılmış 10'luk 6 gruptur.
:::

@fig:mt-nines (b) içindeki 9'un çarpım tablosuna bakın. Tabloda bir adım aşağı indikçe onlar basamağındaki rakam 1 artar, birler basamağındaki rakam 1 azalır. $10 \times 9$'a kadar olan çarpımlarda iki rakamın toplamı 9'dur: 36'da $3 + 6 = 9$, 54'te $5 + 4 = 9$.

::: example ex:mt-boxes-of-nine (Yumurta kutuları)
Bir kutuda 9 yumurta var. 8 kutuda kaç yumurta vardır? $8 \times 10 = 80$ ve $80 - 8 = 72$. Demek ki 72 yumurta vardır. Rakamları kontrol edin: $7 + 2 = 9$.
:::

::: pitfall pit:mt-take-one (1'i değil, sayıyı çıkarın)
Eren $6 \times 9 = 59$ yazıyor. 60'tan 1 çıkarmış. Oysa 6 grubun her biri bir nesne kaybeder, bu yüzden 6 çıkarın: $60 - 6 = 54$.
:::

## Oyun: Arka arkaya dört

İki oyunculu bir oyun. 4 satır ve 4 sütundan oluşan, çarpımlarla dolu bir tahta ile 3'ten 9'a kadar sayıların yazılı olduğu iki deste kart gerekir. Her oyuncunun bir türden pulları vardır. Her desteden bir kart çevirin ve sayıları çarpın. Çarpım tahtada varsa üzerine bir pul koyun. Bir satırda, bir sütunda ya da bir köşegende arka arkaya dört pulu ilk dizen oyuncu kazanır. @fig:mt-game, oyunun ortasındaki bir tahtayı gösteriyor.

::: figure fig:mt-game {fig=s3-mt-game width=0.6}
Arka arkaya dört: Canan koyu pullarla, Eren beyaz pullarla oynuyor.
:::

::: check chk:mt-nines
1. $3 \times 9$, $7 \times 9$ ve $9 \times 9$ çarpımlarını onluklardan yararlanarak bulun.
2. 46, 9'un çarpım tablosunda var mı? Görmek için rakamlarını toplayın.
3. 9'un çarpım tablosunu $1 \times 9$'dan $10 \times 9$'a kadar söyleyin.
:::
