---
title: Olası durumları sayın
source: content/S8-patterns-rules-and-data/10-likely-or-unlikely/02-chc-count.md
source_hash: "7121c264"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zar atılınca 6 olası durum vardır ve her yüz, öbür yüzler kadar olasıdır. Bu 6 durumun eş olasılıklı olduğunu söyleriz. Zar 6 durumun 1'inde 6 gösterir, bu yüzden Kim'in kazanma olasılığı 6'da 1'dir. Zar 6 durumun 5'inde 1, 2, 3, 4 ya da 5 gösterir, bu yüzden Eren'in olasılığı 6'da 5'tir.

::: proposition prop:chc-count (Olası durumları sayın)
Bütün olası durumlar eş olasılıklı ise bir olayın olasılığı, olayın gerçekleştiği durumların sayısının bütün olası durumların sayısına bölümüdür.
:::

::: proof (Neden işe yarar)
Zarı birçok kez atarsanız her yüz, öbür yüzler kadar sık gelir. Bu yüzden her yüz yaklaşık 6 atışın 1'inde gelir. Kim 1 yüzle kazanır, bu yüzden yaklaşık 6 atışın 1'ini kazanır. Eren 5 yüzle kazanır, bu yüzden yaklaşık 6 atışın 5'ini kazanır.
:::

Bir olasılığı kesir olarak yazabiliriz: 6'da 1, $\frac{1}{6}$'dir ve 6'da 5, $\frac{5}{6}$'tir. İmkânsız bir olay hiçbir durumda gerçekleşmez, bu yüzden olasılığı 0'dır. Kesin bir olay bütün durumlarda gerçekleşir, bu yüzden olasılığı 1'dir. @fig:chc-line içindeki olasılık çizgisinde B, $\frac{1}{6}$ noktasında, D ise $\frac{5}{6}$ noktasındadır.

Her oyuncunun kazanma olasılığı aynıysa oyun adildir. Kim'in oyunu adil değildir. Bir zarla oynanan adil bir oyun şöyledir: Kim 1, 2 ya da 3 gelince kazanır, Eren 4, 5 ya da 6 gelince kazanır. İkisinin de olasılığı 6'da 3'tür, yani $\frac{1}{2}$'dir.

Eşit parçalı bir çark da aynı biçimde çalışır. Her parça bir olası durumdur. @fig:chc-spinners üç çark gösteriyor.

::: figure fig:chc-spinners {fig=s8-chc-spinners width=0.9}
Eşit parçalı üç çark. (a) Mavi gelme olasılığı 2'de 1'dir. (b) 4'te 1'dir. (c) 6'da 2'dir, yani $\frac{1}{3}$'dir.
:::

::: example ex:chc-even (Çift sayı)
Bir zar atılınca çift sayı gelme olasılığı nedir? Çift sayılar 2, 4 ve 6'dır: 6 durumun 3'ü. Bu yüzden olasılık 6'da 3'tür, yani $\frac{3}{6} = \frac{1}{2}$'dir: yarı yarıya.
:::

::: pitfall pit:chc-unequal (Eşit olmayan parçalar)
@fig:chc-unequal içindeki çarkta 3 parça var ve bunlardan biri mavi. Eren, mavi gelme olasılığının 3'te 1 olduğunu söylüyor. Ama parçalar eş olasılıklı değil: mavi parça dairenin yarısıdır. Mavi gelme olasılığı 2'de 1'dir. Durumları yalnızca eş olasılıklı olduklarında sayın.
:::

::: figure fig:chc-unequal {fig=s8-chc-unequal width=0.45}
Parçaları eşit olmayan bir çark. Mavi dairenin yarısıdır, kırmızı ve turuncu dörtte birer parçadır.
:::

::: check chk:chc-count
1. Bir zar atılınca 4'ten büyük bir sayı gelme olasılığı nedir?
2. Bir çarkta 5 eşit parça var: 2'si kırmızı, 3'ü mavi. Kırmızı gelme olasılığı nedir?
3. Canan, zar 1 ya da 2 gösterirse kazanıyor. Tom, zar 5 ya da 6 gösterirse kazanıyor. 3 ya da 4 gelirse kimse kazanmıyor. Oyun adil mi?
:::
