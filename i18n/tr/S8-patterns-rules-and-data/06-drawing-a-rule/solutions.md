---
title: Çözümler
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/solutions.md
source_hash: "0656863d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:drw-table-to-points
1. $(1, 3)$, $(2, 5)$, $(3, 7)$ ve $(4, 9)$.
2. $15 \div 5 = 3$ kare yukarı.
3. $(1, 2)$, $(2, 4)$, $(3, 6)$ ve $(4, 8)$ noktaları ile orijin. Bunlar orijinden geçen bir doğru üzerinde durur.
:::

::: answer chk:drw-in-a-line
1. Noktalar $(0, 1)$, $(1, 3)$, $(2, 5)$, $(3, 7)$ ve $(4, 9)$'dur. Her basamak 2 birim yüksekliğindedir.
2. $(0, 3)$ noktasında, çünkü 0 için çıktı 3'tür.
3. Hayır. Çıktılar önce 3, sonra 4, sonra 5 artıyor. Basamakların hepsi aynı değil, bu yüzden noktalar kıvrılır.
:::

::: answer chk:drw-read
1. 9 ve 17. Kontrol edin: $2 \times 3 + 3 = 9$ ve $2 \times 7 + 3 = 17$.
2. 5 km'lik bir yolculuk: $13 - 3 = 10$ ve $10 \div 2 = 5$.
3. 0 km'lik bir yolculuk bile 3 lira tutar, çünkü açılış ücreti vardır. Bu yüzden doğru, düşey ekseni 0'da değil, 3'te keser.
:::

::: answer chk:drw-two-rules
1. Yalnızca 1 km için: B 4 lira, A 6 lira tutar. 2 km için ikisi de 7 lira tutar, ondan sonra A daha ucuzdur.
2. $(4, 8)$ noktasında kesişirler: $2 \times 4 = 8$ ve $4 + 4 = 8$.
3. Evet, 1 km için: C 4 lira, A 6 lira tutar. 2 km için C 8 lira, A 7 lira tutar ve ondan sonra A daha ucuz kalır.
:::

::: answer chk:drw-join
1. (a) Ayrı bırakın: yarım bilet yoktur. (b) Birleştirin: küvette her an belli bir miktar su vardır. (c) Ayrı bırakın: yarım köpek yoktur.
2. 4 saat sonra, çünkü $20 - 2 \times 4 = 12$. 10 saat sonra tamamen yanmıştır, çünkü $2 \times 10 = 20$.
3. $(0, 3)$ noktasından $(4, 15)$ noktasına doğru 4 birim sağa gidince 12 birim yükselir, bu yüzden her basamak 3'tür. Kural “$\times 3$, sonra $+ 3$”tür.
:::

::: solution exr:drw-points
$(0, 0)$, $(1, 3)$, $(2, 6)$, $(3, 9)$ ve $(4, 12)$.
:::

::: solution exr:drw-read-practice
Girdi 2 için 8, girdi 5 için 17.
:::

::: solution exr:drw-scale
Her aralık 10'u göstersin: çıktıların hepsi 10'un katıdır ve 5 kareye sığar.
:::

::: solution exr:drw-stair
Her basamak 5 birim yüksekliğindedir. Doğru, düşey ekseni $(0, 2)$ noktasında keser.
:::

::: solution exr:drw-plot-rule
Çıktılar 3, 5, 7, 9, 11 ve 13'tür. Basamakların hepsi 2 birim yüksekliğindedir, bu yüzden noktalar bir doğru üzerindedir.
:::

::: solution exr:drw-find-rule
Doğru, düşey ekseni 2'de keser ve her basamak 3 birim yüksekliğindedir. Kural “$\times 3$, sonra $+ 2$”dir. Kontrol edin: $(1, 5)$ ve $(4, 14)$ doğru üzerindedir ve $3 + 2 = 5$, $12 + 2 = 14$.
:::

::: solution exr:drw-which-line
$P$ (2, 4, 6, 8, 10) bir doğru üzerindedir: basamaklarının hepsi 2'dir ve kural “$\times 2$”dir. $R$ (4, 7, 10, 13, 16) bir doğru üzerindedir: basamaklarının hepsi 3'tür ve kural “$\times 3$, sonra $+ 1$”dir. $Q$ (1, 2, 4, 7, 11) değildir: basamakları 1, 2, 3 ve 4'tür.
:::

::: solution exr:drw-backwards
7 km'lik bir yolculuk. Kontrol edin: $2 \times 7 + 3 = 17$.
:::

::: solution exr:drw-cross
$(3, 12)$ noktasında kesişirler. Girdi 5 için $4n$ 20, $2n + 6$ ise 16 verir, bu yüzden $4n$ daha fazla verir.
:::

::: solution exr:drw-join-or-not
(a) Birleştirin: bitkinin her an, haftaların arasında da bir boyu vardır. (b) Ayrı bırakın: yarım bisiklet yoktur. (c) Ayrı bırakın: para, ekleme gününde 2 lira artar ve arada büyümez.
:::

::: solution exr:drw-down
Tablo 12, 10, 8, 6, 4, 2 ve 0 bardaktır. Doğru sağa doğru iner, her gün için 2. Noktaları ayrı bırakın: tablo her günün sonundaki bardak sayısını verir ve Eren'in günün hangi anında içtiğini bilmiyoruz.
:::

::: solution exr:drw-phone
A tarifesi $n + 10$, B tarifesi $3n$'dir. Doğrular $(5, 15)$ noktasında kesişir. B tarifesi 0, 1, 2, 3 ve 4 film için daha ucuzdur.
:::

::: solution exr:drw-through-two
$(1, 6)$ noktasından $(3, 12)$ noktasına doğru 2 birim sağa ve 6 birim yukarı gidilir, bu yüzden her basamak 3 birim yüksekliğindedir. O zaman $1 \times 3 = 3$ ve çıktı 6'dır, yani 3 ekleyin. Kural “$\times 3$, sonra $+ 3$”tür. Doğru, düşey ekseni $(0, 3)$ noktasında keser.
:::

::: solution exr:drw-same-start
Üç doğru da düşey ekseni $(0, 2)$ noktasında keser. Basamakları 1, 2 ve 3 birim yüksekliğindedir, bu yüzden $3n + 2$ en diktir ve $n + 2$ en az diktir.
:::

::: solution exr:drw-parallel
Üç doğrunun basamakları aynıdır, 2 birim yüksekliğindedir, bu yüzden aynı eğikliktedir. Her girdide $2n + 3$, $2n$'nin 3 üstündedir ve $2n + 6$, $2n + 3$'ün 3 üstündedir. Aralar hiç değişmez, bu yüzden doğrular hiç kesişmez.
:::

::: solution exr:drw-triangles
Hayır. Basamaklar 2, 3, 4 ve 5 birim yüksekliğindedir: büyürler, bu yüzden noktalar yukarı doğru kıvrılır.
:::
