---
title: Adil oyunlar
source: content/S13-data-and-chance/10-fair-games/01-fair-game.md
source_hash: "9ad381ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai ile Leo iki madenî para atıyor. Paralar aynı yüzü gösterirse Mai bir puan alıyor, farklı yüzleri gösterirse Leo bir puan alıyor. Leo mutlu değil. Üç sonuç görüyor: iki tura, iki yazı ve her birinden bir tane. Bunlardan ikisi Mai'nin işine yarıyor. Oyun Leo için adil mi?

## Eşit kazanma olasılıkları

::: definition def:fair-game (Adil oyun) {lean="none: the school name for a game in which the players have equal probabilities of winning"}
Her oyuncunun kazanma olasılığının aynı olduğu oyuna **adil oyun** denir. Bu olasılıklar eşit değilse oyun adil değildir.
:::

Bir oyun, kimse kazanmadığında berabere de bitebilir. Tanım yalnızca kazanma olasılıklarını karşılaştırır.

İki paranın tablosunda eş olasılıklı dört çıktı vardır: TT, TY, YT ve YY. Mai, TT ve YY ile kazanır. Leo, TY ve YT ile kazanır. Her oyuncu $\tfrac{2}{4} = \tfrac{1}{2}$ olasılıkla kazanır, bu yüzden oyun adildir. Leo'nun üç sonucu eş olasılıklı değildir, çünkü “her birinden bir tane” iki çıktı içerir.

::: proposition prop:fair-half (İki oyuncu ve bir kazanan)
İki oyunculu her oyunun tam olarak bir kazananı olsun. O zaman oyun, ancak ve ancak her oyuncu $\tfrac{1}{2}$ olasılıkla kazanıyorsa adildir.
:::

::: proof
Leo ancak ve ancak Mai kazanmazsa kazanır, bu yüzden “Leo kazanır” olayı “Mai kazanır” olayının tümleyen olayıdır. @sec:prb-not gereğince $P(\text{Leo kazanır}) = 1 - P(\text{Mai kazanır})$ olur. Oyun adilse iki olasılık eşittir. Bu olasılığa $p$ deyin. O zaman $p = 1 - p$ olur, yani $2 \times p = 1$ ve $p = \tfrac{1}{2}$ bulunur. Öte yandan Mai $\tfrac{1}{2}$ olasılıkla kazanıyorsa Leo $1 - \tfrac{1}{2} = \tfrac{1}{2}$ olasılıkla kazanır ve oyun adildir.
:::

::: example ex:fair-sum (Bir örnek: çift ve tek toplamlar)
İki zar atılıyor. Toplam çift olduğunda Mai, tek olduğunda Leo kazanıyor. İki zarın tablosunda her satırda ikinci zar 1'den 6'ya kadar gider, bu yüzden toplamlar sırayla çift ve tek olur. Her satırda 3 çift ve 3 tek toplam vardır. Yani 36 ikilinin 18'i çift toplam verir ve Mai $\tfrac{18}{36} = \tfrac{1}{2}$ olasılıkla kazanır. @prop:fair-half gereğince oyun adildir.
:::

::: example ex:fair-product (Örnek olmayan bir durum: çift ve tek çarpımlar)
Şimdi iki zarın çarpımı çift olduğunda Mai, tek olduğunda Leo kazanıyor. Bir çarpım ancak iki sayı da tek olduğunda tektir. Çarpma kuralına göre böyle $3 \times 3 = 9$ ikili vardır, yani 27 ikili çift çarpım verir. @fig:fair-opening bunu gösteriyor. Mai $\tfrac{27}{36} = \tfrac{3}{4}$ olasılıkla, Leo $\tfrac{1}{4}$ olasılıkla kazanır. Oyun adil değildir.
:::

## Beraberlikli oyunlar

Mai ile Leo, @fig:fair-spin-sums içindeki iki çarkla adil bir oyun arıyor. Her çarkta 1'den 4'e kadar sayıların bulunduğu dört eşit parça vardır.

::: figure fig:fair-spin-sums {fig=s13-fair-spin-sums width=0.9}
Dört eşit parçalı iki çark ve 16 toplamın tablosu. Mai, 6 ya da daha büyük toplamla kazanır (boyalı). Leo, 4 ya da daha küçük toplamla kazanır (beyaz). 5 toplamı beraberliktir (daire içinde).
:::

::: example ex:fair-spinners (Beraberlikli bir oyun)
Her oyuncu bir çarkı çevirir ve iki sayıyı toplarlar. Toplam 6 ya da daha büyükse Mai, 4 ya da daha küçükse Leo kazanır. 5 toplamı beraberliktir. Oyun adil mi?

Adım 1. Çarpma kuralına göre çıktı tablosunda eş olasılıklı $4 \times 4 = 16$ ikili vardır.

Adım 2. Her oyuncunun hücrelerini sayın. 6, 7 ve 8 toplamları $3 + 2 + 1 = 6$ hücreyi, 2, 3 ve 4 toplamları $1 + 2 + 3 = 6$ hücreyi doldurur. 5 toplamı kalan 4 hücreyi doldurur.

Adım 3. Mai ile Leo'nun her biri $\tfrac{6}{16} = \tfrac{3}{8}$ olasılıkla kazanır, bu yüzden oyun adildir. Beraberlik $\tfrac{4}{16} = \tfrac{1}{4}$ olasılıkla gelir.
:::

Burada her oyuncu $\tfrac{1}{2}$ ile değil, $\tfrac{3}{8}$ olasılıkla kazanır. @prop:fair-half uygulanmaz, çünkü bir oyun kazananı olmadan bitebilir. Beraberlik Leo için galibiyet sayılsaydı Leo $\tfrac{10}{16}$ olasılıkla kazanırdı ve oyun adil olmazdı.

::: pitfall pit:fair-kinds (Sonuç türleri çıktı değildir)
Leo iki para için üç tür sonuç saydı, Mai ise iki tür çarpım saydı. Sonuç türleri her zaman eş olasılıklı değildir. Bir oyunun adil olup olmadığına karar vermek için eş olasılıklı çıktıları bir tabloda ya da bir ağaç şemasında yazın ve her oyuncunun çıktılarını sayın.
:::

::: check chk:fair-game
1. Mai ile Leo bir zar atıyor. Mai 1, 2 ya da 3 ile, Leo 4, 5 ya da 6 ile kazanıyor. Oyun adil mi?
2. Mai ile Leo bir zar atıyor. Mai 1 ya da 2 ile, Leo 6 ile kazanıyor, diğer sayılar beraberlik. Oyun adil mi?
3. Üç madenî para atılıyor. Turalar yazılardan çoksa Mai, yazılar turalardan çoksa Leo kazanıyor. Oyun adil mi?
4. İki zar atılıyor. Zarlar aynı sayıyı gösterirse Mai, farklı sayıları gösterirse Leo kazanıyor. Mai'nin kazanma olasılığını bulun. Oyun adil mi?
:::
