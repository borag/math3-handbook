---
title: "Bir liste yapın"
source: content/S21-counting-and-probability/01-multiplication-principle/01-mpr-lists.md
source_hash: "0f0bbd27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kuralla saymadan önce bir listeyle sayarız. Liste, neyi saydığımızı gösterir ve bir kuralı küçük bir durumda denememizi sağlar. Ama bir liste yalnızca eksiksizse ve tekrar içermiyorsa işe yarar. Sabit bir sıradaki liste ikisini de sağlar.

## Sıralı listeler

Mai'nin üç kartı var, kartlarda 1, 2 ve 3 rakamları yazılı. İki kartı yan yana koyarak iki basamaklı bir sayı yapıyor. Hangi sayıları yapabilir?

21, 13, 32, 12, 31 gibi rastgele sıradaki bir listeyi kontrol etmek zordur. Bir sayı eksik mi? Bir sayıyı iki kez mi yazdık? Bunun yerine listeyi sıraya koyun. Önce 1 ile başlayan sayıları, sonra 2 ile başlayanları, sonra 3 ile başlayanları alın:
$$ 12, \ 13, \qquad 21, \ 23, \qquad 31, \ 32. $$
Her grupta 2 sayı vardır, çünkü ilk karttan sonra iki kart kalır. Şimdi ilk listede 23'ün eksik olduğunu ve toplam 6 sayı bulunduğunu görüyoruz.

Bu sıra, sözlük sırasıdır. Önce ilk sembolleri karşılaştırırız, ikinci sembolleri ise yalnızca ilkleri eşit olduğunda karşılaştırırız. Sözlük sırasındaki bir liste yapısını gösterir: burada 2 sayılık 3 grup vardır.

::: example ex:mpr-outfits (Gömlekler ve pantolonlar)
Leo'nun 4 gömleği var: beyaz, mavi, yeşil ve kırmızı. Ayrıca 3 pantolonu var: siyah, gri ve kahverengi. Bir kıyafet, bir gömlek ile bir pantolondur. Bir tablo kıyafetleri listeler: her gömlek için bir satır, her pantolon için bir sütun vardır:

| | siyah | gri | kahverengi |
| --- | --- | --- | --- |
| beyaz | beyaz, siyah | beyaz, gri | beyaz, kahverengi |
| mavi | mavi, siyah | mavi, gri | mavi, kahverengi |
| yeşil | yeşil, siyah | yeşil, gri | yeşil, kahverengi |
| kırmızı | kırmızı, siyah | kırmızı, gri | kırmızı, kahverengi |

Her kıyafet tek bir hücrededir ve her hücre bir kıyafettir. Tabloda 3 hücrelik 4 satır vardır, yani 12 kıyafet vardır.
:::

## Ağaçlar

Bir tabloda iki seçime yer vardır. Üç ya da daha fazla seçim için S13'te olduğu gibi bir ağaç çizeriz. Ağacın her düzeyi bir seçimdir ve kökten bir yaprağa giden her yol bir çıktıdır. @fig:mpr-opening içindeki yemekler, üç düzeyli bir ağaçtır.

Ağaç, sonraki seçimler öncekilere bağlı olduğunda da işe yarar. Mai'nin sayılarında ikinci kart, birinci karta bağlıdır. 1'den sonra dallar 2 ve 3'tür, 2'den sonra 1 ve 3'tür, 3'ten sonra 1 ve 2'dir. Dalların adları değişir ama sayıları her zaman 2'dir.

::: example ex:mpr-games (Üç oyunluk bir maç)
Anna ve Berk, biri iki oyun kazanana kadar oyun oynuyor. Hiçbir oyun berabere bitmiyor. Maç hangi sonuçlarla bitebilir?

Anna bir oyunu kazandığında A, Berk kazandığında B yazın. AA ya da BB olduktan sonra maç biter. AB ya da BA olduktan sonra üçüncü bir oyun oynanır. Ağaç şu listeyi verir:
$$ \text{AA}, \ \text{ABA}, \ \text{ABB}, \ \text{BAA}, \ \text{BAB}, \ \text{BB}. $$
6 sonuç vardır. Burada ağacın her yerinde aynı sayıda dal yoktur, bu yüzden sayım basit bir çarpım değildir. Güvenli yol listedir.
:::

::: pitfall pit:mpr-random-list (Sırası olmayan bir liste)
Tom, 1, 2, 3 ve 4 rakamlarından iki farklı rakamlı sayıları listeliyor: “12, 21, 34, 43, 13, 31, 24, 42, 14, 41.” 10 sayı buluyor. 23 ve 32'yi unutmuş. Sözlük sırasında liste, her ilk rakam için bir tane olmak üzere 4 gruptan oluşur ve her grupta 3 sayı vardır. Yani 12 sayı vardır ve bir grupta eksik kalan sayı kolayca görülür.
:::

::: check chk:mpr-lists
1. 5, 6, 7 ve 8 rakamlarından iki farklı rakamlı bütün sayıları sözlük sırasıyla listeleyin. Kaç tane var?
2. Bir madenî para üç kez atılıyor. TYT gibi sonuçları, T, Y'den önce gelecek şekilde sözlük sırasıyla listeleyin.
3. @ex:mpr-games örneğinde maç, bir oyuncu üç oyun kazandığında bitsin. Tam üç oyundan sonra biten kaç sonuç vardır?
:::
