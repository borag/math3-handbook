---
title: Noktalar, doğru parçaları, doğrular ve ışınlar
source: content/S7-shapes-area-and-volume/01-points-lines-angles/01-pla-points-and-lines.md
source_hash: "008ce948"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitaptaki her şekil noktalardan ve düz yollardan oluşur. Bu kısımda bu parçaların adlarını, onları nasıl çizeceğinizi ve harflerle nasıl adlandıracağınızı öğreneceksiniz.

## Noktalar

Bir **nokta** bir yeri belirtir. Uzunluğu da genişliği de yoktur. Bize nerede olduğunu söyler, başka bir şey söylemez. Kâğıt üzerinde bir noktayı küçük bir benekle gösteririz ve ona ad olarak bir büyük harf veririz. @fig:pla-opening içindeki yıldızlar A, B, C ve D noktalarını gösteriyor.

## Doğru parçaları

Kim'in @fig:pla-opening içindeki yolları yıldızlarda biter. İki nokta arasındaki düz yola **doğru parçası** denir. Bu iki nokta doğru parçasının uçlarıdır. Bir doğru parçasını iki ucuyla adlandırırız, bu yüzden A'dan B'ye giden yol AB doğru parçasıdır. Aynı yol BA doğru parçası da olur.

Bir doğru parçasının [[length|uzunluğu]] vardır. Onu S2, Bölüm 9'daki gibi bir cetvelle ölçersiniz: 0 işaretini bir uca koyun ve öbür uçtaki işareti okuyun. Bir [[triangle|üçgenin]] ve bir [[square|karenin]] kenarları doğru parçalarıdır.

## Doğrular ve ışınlar

@fig:pla-opening içindeki denizin kıyısı bitmez. Matematikte **doğru**, iki yönde de sonsuza kadar giden düz bir yoldur. Uçları yoktur, bu yüzden uzunluğu da yoktur. Bir doğrunun yalnızca bir parçasını çizebiliriz. Bu yüzden bir parça çizer ve her uca bir ok başı koyarız. Ok başları şunu söyler: “Bu devam ediyor.” Bir doğruyu üzerindeki iki noktayla adlandırırız, bu yüzden C ve D'den geçen doğru CD doğrusudur.

Deniz fenerinin ışık huzmesi bu ikisinin arasındadır. Lambadan başlar ve bir yönde devam eder. Bir noktadan başlayıp yalnız bir yönde sonsuza kadar giden düz yola **ışın** denir. Onu tek bir ok başıyla çizeriz. Bir ışını başlangıç noktasıyla ve üzerindeki bir noktayla adlandırırız ve başlangıç noktasını önce yazarız. @fig:pla-three-kinds üç çeşit düz yolu gösteriyor.

::: figure fig:pla-three-kinds {fig=s7-pla-three-kinds width=0.85}
(a) AB doğru parçası iki ucunda da biter. (b) CD doğrusu iki noktanın ötesine de devam eder. (c) EF ışını E'den başlar ve F'nin ötesine devam eder.
:::

::: pitfall pit:pla-ray-order (Işının başlangıcı önce gelir)
AB doğru parçası ile BA doğru parçası aynı yoldur. Ama EF ışını ile FE ışını aynı değildir. EF ışını E'den başlar, F'den geçer ve devam eder. FE ışını F'den başlar, E'den geçer ve öbür yönde devam eder. Bu yüzden bir ışını adlandırırken başlangıç noktasını önce yazın.
:::

::: example ex:pla-name-paths (Yolları adlandırın)
@fig:pla-opening içinde Kim dört doğru parçası çiziyor: AB, BC, CD ve DA. Huzme bir ışındır: lambadan başlar. Lambaya L, huzme üzerindeki bir yıldıza S derseniz huzme LS ışınıdır. Denizin kıyısı bir doğrudur, çünkü iki yönde de devam eder.
:::

## İki nokta, bir doğru

Bir sayfada iki nokta işaretleyin ve bunlardan geçen bir doğru çizin. Şimdi aynı iki noktadan geçen ikinci bir doğru çizmeyi deneyin. Çizemezsiniz: o, birincinin üzerine biner. İki noktadan tek bir doğru geçer.

Bu yüzden bir usta, düz bir duvarı işaretlemek için yalnızca iki kazığa ve gergin bir ipe ihtiyaç duyar.

## Kaç doğru parçası var?

Kim dört yıldızı birleştiriyor. Her yıldızı öbür yıldızların her biriyle birleştirebilir. Kaç doğru parçası olur? @fig:pla-count-segments cevabı 2, 3, 4 ve 5 nokta için gösteriyor.

::: figure fig:pla-count-segments {fig=s7-pla-count-segments width=0.8}
Her nokta çifti bir doğru parçasıyla birleştirilmiş. Noktaların herhangi üçü aynı doğru üzerinde değil.
:::

Doğru parçalarını resim olmadan da sayabiliriz.

::: proposition prop:pla-count-segments (Doğru parçalarını saymak)
Herhangi üçü aynı doğru üzerinde olmayan bazı noktalar alın ve her nokta çiftini bir doğru parçasıyla birleştirin. $n$ nokta olduğunda $n \times (n - 1) \div 2$ doğru parçası vardır.
:::

::: proof (Neden işe yarar)
Noktalardan birinde durun. Bu nokta öbür noktaların her biriyle birleştirilmiştir, bu yüzden orada $n - 1$ doğru parçası başlar. $n$ nokta var, bu yüzden her noktadaki doğru parçalarını sayarsak $n \times (n - 1)$ doğru parçası ucu sayarız. Ama her doğru parçasının iki ucu vardır, bu yüzden her doğru parçasını iki kez sayarız. Böylece doğru parçalarının sayısı $n \times (n - 1)$'in yarısıdır, yani $n \times (n - 1) \div 2$'dir.
:::

Kim'in 4 yıldızı için kural $4 \times 3 \div 2 = 6$ doğru parçası verir. Bunlar uçurtmanın 4 kenarı olan AB, BC, CD ve DA ile 2 tane daha, AC ve BD'dir. 5 nokta için kural, @fig:pla-count-segments içindeki gibi $5 \times 4 \div 2 = 10$ verir.

::: check chk:pla-points
1. 6 cm uzunluğunda bir PQ doğru parçası çizin. Sonra QP ışınını çizin. Ok başı hangi yöne bakıyor?
2. Bir doğru, bir doğru parçasından daha uzun mudur? Nedenini söyleyin.
3. Bir gölün yakınında altı kasaba var ve bunların herhangi üçü aynı doğru üzerinde değil. Her kasaba çiftini bir yol birleştiriyor. Kaç yol var?
:::
