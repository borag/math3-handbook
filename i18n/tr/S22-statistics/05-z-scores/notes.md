---
title: "Notlar"
source: content/S22-statistics/05-z-scores/notes.md
source_hash: "7abadbcb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün sözcükleri on dokuzuncu yüzyılın sonlarından gelir. O dönemde Francis Galton ve başkaları çok sayıda insanı ölçüyordu. 1879'da Donald McAlister, ortalamayla birlikte bir hata eğrisini dört eşit parçaya bölen iki değer için “higher quartile” ve “lower quartile” adlarını önerdi. Bu iki değerin, hatalar teorisindeki “olası hatalar” ile örtüştüğünü belirtti [@miller2026q]. Normal eğri için olası hata $0.6745\sigma$ değeridir. Bu, @sec:zsc-percentiles kısmında bulduğumuz, ortalamadan bir çeyreğe olan uzaklıktır. Galton, 1882 tarihli bir raporda üst ve alt çeyrekten söz etti [@miller2026q]. 1885'te insanları ölçtüğü laboratuvarı hakkındaki bir raporda ortanca değere “the 50th per-centile” (50. yüzdelik) adını verdi [@miller2026p].

Kutu grafiği ve sınırları, John Tukey'in 1977 tarihli keşfedici veri analizi kitabından gelir [@tukey1977]. Tukey, sınırların ötesindeki değerleri hata olarak değil, yeniden bakılması gereken değerler olarak işaretledi. @prop:zsc-normal-box, bunun normal bir liste için neden iyi bir kural olduğunu gösterir: bu kural 1000 değerin yalnızca yaklaşık 7'sini işaretler.

## Buradan nereye

Bölüm 6, iki listenin z puanlarını değer değer çarpar ve ortalamasını alır. Sonuç korelasyon katsayısıdır. Bölüm 8, bir örneklem ortalamasını standart hatasıyla bir z puanına çevirir. Bölüm 9 ve 10, güven aralıkları ve testler için $z_{97.5} = 1.96$ ve $z_{95} = 1.645$ yüzdeliklerini kullanır. P1'de bir listenin yüzdelikleri, bir dağılımın kantillerine dönüşür.

## Başka kitaplar

Freedman, Pisani ve Purves [@freedman2007], “standart birimlerle” çalışır ve verilerin yüzdeleri ile yüzdelikleri için normal eğriyi kullanır. Kitapta gerçek anketlerden alınmış çok sayıda alıştırma vardır. Diez, Çetinkaya-Rundel ve Barr [@diez2019], Kısım 4.1'de normal dağılımın z puanlarını ve yüzdeliklerini gerçek verilerle verir. Tukey [@tukey1977], kutu grafiklerini elle çizer ve bir listenin biçimini görmenin birçok yolunu gösterir.
