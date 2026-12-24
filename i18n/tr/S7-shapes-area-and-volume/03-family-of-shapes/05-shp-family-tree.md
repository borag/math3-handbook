---
title: Soy ağacı
source: content/S7-shapes-area-and-volume/03-family-of-shapes/05-shp-family-tree.md
source_hash: "d133031d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren, Canan'ın uçurtmasının uzatılmış bir kare olduğunu söylediğinde haklı değildi. Ama çok da yanılmıyordu: kare bir deltoittir! Bu kısımda bir şeklin nasıl birçok ailenin üyesi olabildiğini göreceksiniz. Bir şeklin karşılıklı köşelerini birleştiren doğru parçalarını da çizeceksiniz.

## Tek şekil, çok aile

Bu bölümdeki her tanım “en az” der ya da bir şekilde bulunması gerekenleri sıralar. Bir şekilde bulunmaması gerekenleri asla söylemez. Bu yüzden gerekenden fazlası olan bir şekil de aileye aittir. Karenin dört dik açısı var, bu yüzden kare bir dikdörtgendir. Karenin dört kenarı eşit, bu yüzden kare bir eşkenar dörtgendir. @fig:shp-family-tree dörtgenlerin bütün ailelerini tek bir resimde gösteriyor.

::: figure fig:shp-family-tree {fig=s7-shp-family-tree width=0.95}
Dörtgenlerin soy ağacı. Her ok bir aileden onun içindeki daha küçük bir aileye gider.
:::

Okları tersine okuyun: sivri uçtaki aileden başlayın, okun çıktığı aileye doğru “her ... bir ...dir” deyin. Paralelkenardan dikdörtgene giden ok şunu söyler: her dikdörtgen bir paralelkenardır. Kareden başlayarak okları geriye doğru izlerseniz ağacın bütün ailelerini dolaşırsınız. Yani kare bir dikdörtgen, bir eşkenar dörtgen, bir paralelkenar, bir deltoit, bir yamuk ve bir dörtgendir.

::: proposition prop:shp-square-family (Kare bir dikdörtgen ve bir eşkenar dörtgendir)
Her kare bir dikdörtgendir ve her kare bir eşkenar dörtgendir.
:::

::: proof (Neden işe yarar)
Karenin dört dik açısı vardır ve bir dikdörtgen için dört dik açı gerekir. Yani kare bir dikdörtgendir. Karenin dört kenarı eşittir ve bir eşkenar dörtgen için dört eşit kenar gerekir. Yani kare bir eşkenar dörtgendir.
:::

::: proposition prop:shp-rect-para (Dikdörtgen bir paralelkenardır)
Her dikdörtgen bir paralelkenardır.
:::

::: proof (Neden işe yarar)
AB altta olacak biçimde bir ABCD dikdörtgeni alın. DA ve BC kenarlarının ikisi de AB ile dik açıyla kesişir, yani ikisi de AB'ye diktir. Bir doğruya dik olan iki doğru aynı yönü gösterir; Bölüm 1'de bir gönyeyi cetvel boyunca kaydırdığınızda olduğu gibi. Yani DA ve BC paraleldir. Aynı biçimde AB ve DC de BC'ye diktir, bu yüzden paraleldir. İki çift paralel kenar bir paralelkenar oluşturur.
:::

::: proposition prop:shp-rhombus-para (Eşkenar dörtgen bir paralelkenar ve bir deltoittir)
Her eşkenar dörtgen bir paralelkenardır ve her eşkenar dörtgen bir deltoittir.
:::

::: proof (Neden işe yarar)
Bir ABCD eşkenar dörtgeni alın. Dört kenarı eşittir; yani AB ve BC iki eşit komşu kenardır, CD ve DA da öyle. Demek ki bu bir deltoittir. Şimdi AC doğru parçasını çizin. ABC üçgeninin BA ve BC adlı iki eşit kenarı vardır, bu yüzden BAC ve BCA açıları @prop:shp-iso-base gereği eşittir. ABC ve ADC üçgenlerinin üç kenarı da aynıdır, bu yüzden biri ötekinin üzerine oturur ve BCA açısı DCA açısına eşittir. Böylece BAC açısı DCA açısına eşit olur. Bu iki açı, AB, AC ve DC ile bir Z oluşturur. Bir Z'nin açıları eşitse üst ve alt çizgileri paraleldir, yani AB ve DC paraleldir. Aynı biçimde AD ve BC de paraleldir.
:::

Öbür okların nedenleri kısadır. Bir paralelkenarın iki çift paralel kenarı vardır, yani en az bir çifti vardır: bu bir yamuktur. Bir yamuğun ve bir deltoidin dört kenarı vardır, bu yüzden dörtgendirler.

::: pitfall pit:shp-backwards (Oklar tek yöne gider)
Her kare bir dikdörtgendir. Ama her dikdörtgen bir kare değildir: bir kitabın sayfasının dört dik açısı vardır ama kenarlarının hepsi eşit değildir. Aynı biçimde her eşkenar dörtgen bir deltoittir ama Canan'ın uçurtması bir eşkenar dörtgen değildir. Ağacın bir oku asla geri gitmez.
:::

## Köşegenler

Bir çokgenin komşu olmayan iki köşesini birleştiren doğru parçasına **köşegen** denir. Bir dörtgenin iki köşegeni vardır. Canan'ın uçurtmasının çapraz iki çubuğu köşegenleri boyunca uzanır. @fig:shp-diagonals beş dörtgenin köşegenlerini gösteriyor.

::: figure fig:shp-diagonals {fig=s7-shp-diagonals width=0.9}
Beş dörtgenin kesikli çizgiyle gösterilen köşegenleri. Çizgiler eşit yarımları, küçük bir kare ise köşegenlerin kesiştiği yerdeki dik açıyı gösterir.
:::

Şekildeki köşegenleri ölçün ya da kendi şekillerinizi çizip ölçün. Şu bilgileri bulursunuz.

- Bir paralelkenarda her köşegen ötekini iki eşit yarıma böler.
- Bir dikdörtgende iki köşegen de eşittir. Yani dört yarım eşittir.
- Bir eşkenar dörtgende köşegenler dik açıyla kesişir.
- Bir deltoitte köşegenler dik açıyla kesişir ve bir köşegen ötekini ortadan böler.
- Kare hem bir dikdörtgen hem bir eşkenar dörtgendir, bu yüzden köşegenleri bu özelliklerin hepsini taşır.

Soy ağacı burada işimizi kolaylaştırır. Her paralelkenar için geçerli bir bilgi, her dikdörtgen, her eşkenar dörtgen ve her kare için de geçerlidir, çünkü hepsi paralelkenardır.

Daha çok kenarlı bir çokgenin daha çok köşegeni vardır. Her köşeden, yanındaki iki köşe dışında bütün öbür köşelere bir köşegen gider. Yani $n$ köşeli bir çokgenin her köşesinden $n - 3$ köşegen çıkar. @fig:shp-count-diagonals üç çokgenin bütün köşegenlerini gösteriyor.

::: figure fig:shp-count-diagonals {fig=s7-shp-count-diagonals width=0.65}
Bir dörtgenin, bir beşgenin ve bir altıgenin bütün köşegenleri.
:::

::: example ex:shp-count-diagonals (Bir altıgenin köşegenlerini sayın)
Bir altıgenin 6 köşesi vardır. Her köşeden $6 - 3 = 3$ köşegen çıkar, bu yüzden $6 \times 3 = 18$ sayarız. Ama her köşegeni iki kez, her uçtan bir kez saydık. Yani bir altıgenin $18 \div 2 = 9$ köşegeni vardır. Aynı biçimde bir beşgenin $5 \times 2 \div 2 = 5$ köşegeni vardır ve bir sekizgenin $8 \times 5 \div 2 = 20$ köşegeni vardır.
:::

## Oyun: Şekli tahmin etme

Bu oyun iki ya da daha fazla oyuncu içindir. @fig:shp-game içindeki altı kartı kartona kopyalayın ve kesin.

::: figure fig:shp-game {fig=s7-shp-game width=0.85}
Oyunun altı kartı: bir kare, bir dikdörtgen, bir eşkenar dörtgen, bir paralelkenar, bir yamuk ve bir deltoit.
:::

1. Bir oyuncu gizlice bir kart alır.
2. Öbür oyuncular kenarlar, açılar ya da köşegenler hakkında sorular sorar. Cevap evet ya da hayır olmalıdır. “Bu bir kare mi?” sorusuna izin verilmez.
3. Her cevaptan sonra oyuncular uymayan kartları ters çevirir.
4. Tek kart kalınca oyuncular onun adını söyler. Soruları sayın, sonra sıradaki oyuncu bir kart alsın. Bir kartı en az soruyla bulan oyuncu kazanır.

Kim bir kart alır. Eren sorar: “Dik açısı var mı?” “Hayır.” “İki çift paralel kenarı var mı?” “Evet.” “Bütün kenarları eşit mi?” “Hayır.” “Bu paralelkenar, S kartı!” Eren'e üç soru yetti.

::: check chk:shp-family
1. Her eşkenar dörtgen bir kare midir? Her kare bir eşkenar dörtgen midir?
2. Bir dikdörtgen ağacın hangi ailelerine aittir?
3. 7 kenarlı bir çokgenin kaç köşegeni vardır?
:::
