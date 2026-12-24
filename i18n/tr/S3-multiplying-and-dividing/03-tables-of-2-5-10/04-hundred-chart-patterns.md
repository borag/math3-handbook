---
title: Yüzlük tablodaki örüntüler
source: content/S3-multiplying-and-dividing/03-tables-of-2-5-10/04-hundred-chart-patterns.md
source_hash: "80494f74"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çarpım tablosunun sayılarını yüzlük tabloda boyayın, bir örüntü görürsünüz. @fig:tab-chart üç tabloyu gösteriyor. (a) içinde ikiler kareleri birer atlayarak doldurur. (b) içinde beşler iki sütun oluşturur: 5'in altında ve 10'un altında. (c) içinde onlar sağ uçta tek bir sütun oluşturur.

::: figure fig:tab-chart {fig=s3-tab-chart width=1}
1'den 100'e kadar yüzlük tabloda çarpım tabloları: (a) ikişer ritmik sayma; (b) beşer ritmik sayma; (c) onar ritmik sayma.
:::

::: proposition prop:tab-last-digits (Son rakama bakınca anlaşılır)
10'un tablosundaki çarpımlar 0 ile biter. 5'in tablosundakiler 0 ya da 5 ile biter. 2'nin tablosundakiler 0, 2, 4, 6 ya da 8 ile biter.
:::

::: proof (Neden işe yarar)
Yüzlük tablonun her satırında 10 kare vardır. Bu yüzden 10'luk bir adım tabloda dümdüz aşağı iner ve birler basamağı hep 0 kalır. 5'lik bir adım yarım satır gider, bu yüzden birler basamağı 5, 0, 5, 0 diye gider. 2'lik bir adım bir kareyi atlar, bu yüzden birler basamağı 2, 4, 6, 8, 0 diye tekrar tekrar gider.
:::

::: example ex:tab-is-it-five (5'in tablosunda mı?)
45, 5'in tablosunda mı? 5 ile bittiği için evet: 45'e kadar beşer ritmik sayarsanız 9 adım atarsınız, yani $9 \times 5 = 45$. 52, 5'in tablosunda mı? 2 ile bittiği için hayır.
:::

::: pitfall pit:tab-first-digit (Son rakama bakın)
Eren şöyle diyor: “27, 2 ile başlıyor, bu yüzden 2'nin tablosunda.” Ama ilk rakam bunu söylemez. Son rakama bakın: 27, 7 ile biter, bu yüzden ikişer ritmik sayarken onu atlarsınız: 24, 26, 28.
:::

## Oyun: Tablo bingosu

İki ya da daha fazla oyuncu için bir oyun. Her oyuncu 3 satır ve 3 sütunluk bir kart çizer ve içine 2, 5 ve 10'un tablolarından 9 farklı sayı yazar. İki zar atın. İlk zar adım sayısıdır. İkinci zar tabloyu seçer: 1 ya da 2 gelirse 2, 3 ya da 4 gelirse 5, 5 ya da 6 gelirse 10. Çarpımı söyleyin. Kartında o sayı olan oyuncu sayının üstünü çizer. Önce tam bir satırı dolduran oyuncu kazanır. @fig:tab-game bir kartı ve bir atışı gösteriyor.

::: figure fig:tab-game {fig=s3-tab-game width=1}
Tablo bingosu: (a) 3 ve 5 atışı $3 \times 10 = 30$ demektir; (b) Canan'ın kartı, 30 çizilmiş.
:::

::: check chk:tab-patterns
1. Şu sayılardan hangileri 10'un tablosunda: 40, 45, 100?
2. Şu sayılardan hangileri 5'in tablosunda: 15, 22, 35?
3. 18, 2'nin tablosunda mı? Kaç adım olduğunu görmek için ikişer ritmik sayın.
:::
