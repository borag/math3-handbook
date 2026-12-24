---
title: Hangi sayılar buna yuvarlanır?
source: content/S4-big-numbers/03-rounding-big-numbers/05-rnd4-range.md
source_hash: "eb23d822"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gazete “yaklaşık $25\,000$ kişi” diyor. Kaç kişi gelmiş olabilir? Birçok sayı $25\,000$'e yuvarlanır.

## 4400'e yuvarlanan sayılar

En yakın yüzlüğe yuvarlandığında hangi doğal sayılar 4400 olur? @fig:s4-rnd4-range içindeki resme bakın.

::: figure fig:s4-rnd4-range {fig=s4-rnd4-range width=1}
Renkli banttaki sayılar, 4350'den 4449'a kadar, 4400'e yuvarlanır. 4349 aşağı yuvarlanıp 4300 olur, 4450 ise yukarı yuvarlanıp 4500 olur.
:::

Bunların en küçüğü soldaki orta nokta, 4350'dir, çünkü ortadaki sayı yukarı yuvarlanır. 4349 bu orta noktadan önce gelir, bu yüzden 4300'e yuvarlanır. En büyüğü 4449'dur. Sonraki sayı olan 4450 sağdaki orta noktadır ve yukarı yuvarlanıp 4500 olur. Yani 4400'e yuvarlanan sayılar 4350, 4351 diye başlar ve 4449'a kadar gider. Bunlar 100 sayıdır.

::: proposition prop:rnd4-range (Bir sayıya yuvarlanan sayılar)
En yakın onluğa, yüzlüğe, binliğe ve benzerlerine yuvarlayın ve o basamağın yarısına yarım adım deyin. Bir doğal sayı, $R$ eksi yarım adıma eşit ya da ondan büyükse ve $R$ artı yarım adımdan küçükse $R$ sayısına yuvarlanır.
:::

En yakın yüzlük için yarım adım 50'dir. Bu yüzden 4400'e yuvarlanan sayılar, @fig:s4-rnd4-range içinde görüldüğü gibi, $4400 - 50 = 4350$'den başlar ve $4400 + 50 = 4450$'den bir önceki sayıya kadar gider.

::: proof (Neden işe yarar)
$R$'nin solundaki orta nokta $R$ eksi yarım adımdır ve ortadaki sayı yukarı yuvarlandığı için $R$'ye yuvarlanır. Oradan $R$'ye kadar olan sayılar $R$'ye daha yakındır. $R$'nin sağındaki orta nokta $R$ artı yarım adımdır ve $R$'yi geçip yukarı yuvarlanır. Bu yüzden $R$'ye yuvarlanan sayılar $R$ eksi yarım adımda başlar ve $R$ artı yarım adımdan bir önce biter.
:::

::: example ex:rnd4-match (Kaç kişi geldi?)
Bir maça, en yakın binliğe yuvarlanınca, $25\,000$ kişi geldi. Gelen kişi sayısı en az kaç olabilir? En çok kaç olabilir?

*Cevap.* En yakın binlik için yarım adım 500'dür. En küçük sayı $25\,000 - 500 = 24\,500$'dür. En büyük sayı $25\,000 + 500 = 25\,500$'den bir eksiktir, yani $25\,499$'dur. Panodaki $24\,873$ kişi bu aralıktadır.
:::

## Haberlerde yuvarlanmış sayılar

Haberler ve kitaplar çoğu zaman yuvarlanmış sayılar verir. @fig:s4-rnd4-news bunlardan üçünü kesin sayılarıyla gösteriyor.

::: figure fig:s4-rnd4-news {fig=s4-rnd4-news width=1}
Üç yuvarlanmış sayı ve kesin sayılar: $24\,873$ için yaklaşık $25\,000$ kişi, $3\,040\,500$ için yaklaşık 3 milyon kişi ve 1187 m için yaklaşık 1200 m.
:::

Yuvarlanmış bir sayı okurken şunu sorun: hangi basamağa yuvarlanmış? “Yaklaşık 3 milyon” en yakın milyona yuvarlanmıştır. Bu yüzden şehirde $2\,500\,000$ kişiden $3\,499\,999$ kişiye kadar insan vardır. “Yaklaşık 1200 m” en yakın yüzlüğe yuvarlanmıştır, bu yüzden köprü 1150 m ile 1249 m arasında bir uzunluktadır.

::: pitfall pit:rnd4-exact (Yuvarlanmış sayı kesin değildir)
Canan “yaklaşık $25\,000$ kişi” diye okuyor ve $25\,000$ kişinin geldiğini söylüyor. Oysa “yaklaşık” sözü sayının yuvarlandığını söyler. Panoya göre $24\,873$ kişi geldi. Yuvarlanmış bir sayı, kesin sayının hangi sayılar olabileceğini söyler, kesin sayıyı söylemez.
:::

## Oyun: Hedefe yuvarlama

İki oyuncu için bir oyun. Üzerinde 0'dan 9'a kadar rakamlar yazılı on kart ve kâğıt gerekir.

1. Birlikte bir hedef seçin, örneğin en yakın binliğe göre 5000.
2. Kartları karıştırın. Her oyuncu dört kart alır ve @fig:s4-rnd4-game içindeki gibi bunlarla dört basamaklı bir sayı yapar.
3. Sayınız hedefe yuvarlanıyorsa bir puan alırsınız. Sayınız ayrıca öbür oyuncunun sayısından hedefe daha yakınsa bir puan daha alırsınız.
4. Kartları geri koyun ve yeniden oynayın. 10 puana ilk ulaşan oyuncu kazanır.

::: figure fig:s4-rnd4-game {fig=s4-rnd4-game width=1}
(a) 4, 9, 5 ve 1 kartları ve en yakın binliğe göre 5000 hedefi. (b) 4500'den 5499'a kadar olan sayılar 5000'e yuvarlanır. Kartlarla yapılabilen en iyi sayı 4951'dir ve hedefe yalnızca 49 uzaklıktadır.
:::

@fig:s4-rnd4-game içindeki kartlarla 4951, 5149 ve 5194'ün hepsi 5000'e yuvarlanır, ama hedefe en yakın olan 4951'dir.

::: check chk:rnd4-range
1. En yakın binliğe yuvarlandığında 7000 olan en küçük doğal sayı hangisidir? En büyüğü hangisidir?
2. En yakın onluğa yuvarlandığında bir sayı 80 oluyor. Bu sayı 84 olabilir mi? 85 olabilir mi?
3. Bir tabela, bir patikanın en yakın yüzlüğe yuvarlandığında yaklaşık 300 m uzunluğunda olduğunu söylüyor. Patika 349 m uzunluğunda olabilir mi? 350 m uzunluğunda olabilir mi?
:::
