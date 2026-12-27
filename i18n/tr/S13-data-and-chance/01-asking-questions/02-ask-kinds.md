---
title: Sözcükler ve sayılar
source: content/S13-data-and-chance/01-asking-questions/02-ask-kinds.md
source_hash: "7487b9d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, sınıfındaki altı öğrenci hakkında @fig:ask-kinds içindeki tabloyu hazırlıyor. Her öğrenci için ulaşım şeklini, okula kadar geçen dakikayı, kardeş sayısını, doğum ayını ve ayakkabı numarasını yazıyor. Bazı cevaplar sözcüktür, örneğin “otobüs” ya da “mayıs”. Diğerleri sayıdır. Mai dakikaların aritmetik ortalamasını bulabilir ama ulaşım şekillerinin aritmetik ortalamasını bulamaz. “Yürümek” ile “otobüs”ün aritmetik ortalaması nedir? Verinin türü, veriyle neler yapabileceğimizi belirler.

::: figure fig:ask-kinds {fig=s13-ask-kinds width=1}
Altı öğrenci hakkında veriler. Her satır bir öğrenciyi, her sütun bir soruyu gösterir. Boyalı iki sütun, yani ulaşım şekli ve doğum ayı, kategorik veri içerir. Diğer sütunlar nicel veri içerir.
:::

## İki tür veri

::: definition def:ask-kinds (Kategorik veri ve nicel veri) {lean="none: the school names for data whose values are names of groups and for data whose values are counts or measurements"}
Her veri değeri, grubun üyesini renk, ay ya da ulaşım şekli gibi birkaç kategoriden birine yerleştiriyorsa bu veriye **kategorik veri** denir. Her veri değeri, evcil hayvan sayısı, süre ya da uzunluk gibi bir şeyi sayan ya da ölçen bir sayıysa bu veriye **nicel veri** denir.
:::

Mai'nin tablosunda ulaşım şekli ve doğum ayı kategorik veridir. Okula kadar geçen dakika, kardeş sayısı ve ayakkabı numarası nicel veridir. Öğrencilerin adları bir soruya ait veri değildir. Yalnızca satırları birbirinden ayırır.

Nicel verilerle hesap yapabiliriz. Dakikaları toplayabilir, aritmetik ortalamalarını bulabilir ya da Leo'nun yolunun Mai'ninkinden 13 dakika uzun sürdüğünü söyleyebiliriz. Kategorik verilerle yalnızca sayabiliriz. Altı öğrenciden ikisinin otobüsle geldiğini ve bu tabloda “yürümek”in “otobüs” kadar yaygın olduğunu söyleyebiliriz. İki ulaşım şeklini toplayamayız.

Nicel veriler iki biçimde gelir. Bir öğrencinin kardeş sayısı gibi bir sayım her zaman bir doğal sayıdır. Süre ya da uzunluk gibi bir ölçüm, bir aralıktaki herhangi bir sayı olabilir ve onu dakika ya da santimetre gibi seçtiğimiz bir birime yuvarlarız.

::: example ex:ask-sort-data (Verileri ayırmak)
Her veri kümesinin kategorik mi nicel mi olduğunu söyleyin.

1. Bir sınıftaki her öğrencinin en sevdiği meyve.
2. Bir kutudaki her elmanın gram cinsinden kütlesi.
3. Bir futbol sezonundaki her maçın gol sayısı.
4. Bir otoparktaki her arabanın rengi.

1 ve 4'ün verileri kategorik veridir, çünkü her değer bir grubun adıdır. 2 ve 3'ün verileri nicel veridir. Kütleler ölçümdür, goller ise sayımdır.
:::

::: example ex:ask-numbers-names (Örnek olmayan bir durum: ad olan sayılar)
Bir futbol takımının her oyuncusunun formasında 7 ya da 10 gibi bir numara vardır. Bu numaralar rakamlarla yazılsa da kategorik veridir. Numara oyuncuya ad verir, hiçbir şeyi saymaz ya da ölçmez. Bir takımın forma numaralarının aritmetik ortalaması hiçbir şey ifade etmez: iki takımın oyuncuları aynı, numaraları farklı olabilir. Telefon numaraları, otobüs hatları ve kapı numaraları da bu türden adlardır.
:::

## Türü seçmek

Aynı soru, soruş biçimimize göre iki türden birinde veri verebilir. “Okula nasıl gidiyorsunuz?” kategorik veri verir. “Okula kaç dakikada gidiyorsunuz?” nicel veri verir. Bazen nicel verileri bilerek kategorilere çeviririz, örneğin “10 dakikadan az”, “10 ile 19 dakika arası” ve “20 dakika ya da daha fazla”. Bölüm 2'de bunu bir histogram çizmek için yaparız.

::: example ex:ask-plan-kind (Hangi tür veri ve bununla ne yapabiliriz?)
Sam, sınıfındaki her öğrenciye üç soru soruyor: “Hangi ayda doğdunuz?”, “Geçen ay kaç kitap okudunuz?” ve “Boyunuz santimetre cinsinden kaç?”. Her sorunun hangi tür veri verdiğini ve Sam'in verilerle yapabileceği bir şeyi söyleyin.

Adım 1. Doğum ayı kategorik veridir. Sam her ayda doğan öğrencileri sayabilir ve en yaygın ayı bulabilir.

Adım 2. Kitap sayısı nicel veridir ve bir sayımdır. Sam toplam kitap sayısını ve öğrenci başına aritmetik ortalamayı bulabilir.

Adım 3. Boy nicel veridir ve bir ölçümdür. Sam en uzun ve en kısa öğrenciyi, bir de boyları arasındaki farkı bulabilir.
:::

::: pitfall pit:ask-mean-of-names (Kategorilerin aritmetik ortalaması)
Minh, arkadaşlarının doğum aylarını sayı olarak yazıyor: ocak 1, şubat 2 ve böyle devam ediyor. Arkadaşları ocak, şubat ve aralık aylarında doğmuş, bu yüzden 1, 2 ve 12 sayılarını elde ediyor ve aritmetik ortalamayı 5 buluyor. Şöyle diyor: “Ortalama olarak arkadaşlarım mayısta doğmuş.” Oysa hiçbir arkadaşı mayısa yakın doğmadı ve aralık, ocağın yanındadır. 1 ile 12 arasındaki sayılar yalnızca ayları adlandırır, bu yüzden sayıların aritmetik ortalaması bize hiçbir şey söylemez. Kategorik verileri sayın, onlarla hesap yapmayın.
:::

::: check chk:ask-kinds
1. Bir öğrencinin ayakkabı numarası kategorik mi nicel mi? Ayakkabıların markası kategorik mi nicel mi?
2. Evcil hayvanlar hakkında, kategorik veri veren bir istatistiksel soru ve nicel veri veren bir istatistiksel soru söyleyin.
3. Leo, sınıfındaki öğrencilerin kapı numaralarını toplayıp öğrenci sayısına bölüyor. Cevabı neden hiçbir şey ifade etmiyor?
4. “Her öğrencinin bindiği otobüsün numarası” kategorik mi nicel mi?
:::
