---
title: Dik ve paralel doğrular
source: content/S7-shapes-area-and-volume/01-points-lines-angles/04-pla-perpendicular-parallel.md
source_hash: "43e200c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayfadaki iki doğru kesişebilir ya da yan yana uzanıp hiç kesişmeyebilir. Bu kısımda iki özel doğru çiftinin adlarını ve bu doğruları nasıl çizeceğinizi öğreneceksiniz.

## Dik açıyla kesişen doğrular

İki doğru kesiştiğinde, kesiştikleri noktanın çevresinde dört açı oluşturur. İki doğru dik açıyla kesişiyorsa bu doğrular **dik**tir. Bir sayfanın komşu iki kenarı birbirine diktir. Bir yol tabelasındaki artı işaretinin çizgileri de diktir. Kareli kâğıtta yatay ve düşey giden çizgiler de öyledir.

::: proposition prop:pla-one-right-four (Bir dik açı dört dik açı verir)
İki doğru kesiştiğinde dört açıdan biri dik açıysa, diğer üç açı da dik açıdır.
:::

::: proof (Neden işe yarar)
Kesişen iki doğru alın ve kesişme noktasının çevresindeki dört açıya sırayla 1, 2, 3 ve 4 deyin. 1. ve 2. açılar doğrulardan biri boyunca yan yana durur, bu yüzden birlikte bir doğru açı oluşturur. Doğru açı iki dik açıdır (@prop:pla-four-right). O hâlde 1. açı dik açıysa 2. açı doğru açının diğer yarısıdır ve o da dik açıdır. 2. ve 3. açılar öbür doğru boyunca yan yana durur, bu yüzden aynı biçimde 3. açı dik açıdır. Aynı biçimde 4. açı da dik açıdır.
:::

Bu yüzden iki doğrunun dik olup olmadığını denemek için dört açıdan birini kâğıt gönyenizle kontrol edin.

## Hiç kesişmeyen doğrular

Bir demir yolunun rayları yan yana uzanır. Hiç kesişmezler ve aralarındaki uzaklık her yerde aynı kalır. Birbirine yaklaşsalardı tren raydan çıkardı. Düz bir sayfadaki iki doğru, ne kadar uzatırsak uzatalım hiç buluşmuyorsa **paralel**dir. Paralel doğrular arasındaki uzaklık, doğrular boyunca her yerde aynıdır. @fig:pla-meet-or-not farkı gösteriyor.

::: figure fig:pla-meet-or-not {fig=s7-pla-meet-or-not width=0.9}
Üç doğru çifti. Paralel doğrular arasındaki iki kesik çizgili aralık aynı uzunluktadır. Paralel olmayan doğrular, daha uzun çizdiğimizde kesişir.
:::

Defter kâğıdındaki çizgiler paraleldir. Bir kapının üst kenarı ile alt kenarı da paraleldir. Uzun, düz bir yolun iki yanı da öyledir.

::: pitfall pit:pla-not-meet-yet (Sayfada kesişmiyorlar)
Canan birbirine değmeyen iki kısa doğru parçası çiziyor. “Bunlar paralel,” diyor. Ama @fig:pla-meet-or-not içindeki (c) resminde olduğu gibi daha uzun çizerseniz kesişirler. Doğrular ancak ne kadar uzatırsak uzatalım hiç kesişmiyorsa paraleldir. Bu yüzden aralarındaki uzaklığa bakın. Bir yönde küçülüyorsa doğrular paralel değildir.
:::

## Gönye ile çizin

Gönyenin bir köşesinde dik açı vardır. Bir doğruya dik bir doğru çizmek için dik açının bir kenarını doğrunun üzerine koyun ve öbür kenar boyunca çizin.

Paralel doğrular çizmek için @fig:pla-draw-parallel içindeki gibi cetveli ve gönyeyi birlikte kullanın. Cetveli sabit tutun. Gönyeyi cetvele dayayın ve uzun kenarı boyunca bir doğru çizin. Sonra gönyeyi çevirmeden cetvel boyunca kaydırın ve aynı kenar boyunca ikinci bir doğru çizin.

::: figure fig:pla-draw-parallel {fig=s7-pla-draw-parallel width=0.7}
Gönye, cetvel boyunca kesik çizgili yerden boyalı yere kayar. Uzun kenarı boyunca çizilen doğrular paraleldir.
:::

Gönye kayarken dönmez. Bu yüzden uzun kenarı iki yerde de aynı yönü gösterir ve iki doğru aynı yöne gider. Aynı yöne giden iki doğru birbirine yaklaşmaz, bu yüzden hiç kesişmez.

## Kareli kâğıttaki doğrular

Kareli kâğıt paralel ve dik doğrularla doludur. Çizgileri yatay ve düşey gider, bu yüzden her yatay çizgi diğer her yatay çizgiye paraleldir ve her düşey çizgiye diktir. Eğik doğrular da paralel ya da dik olabilir. @fig:pla-grid-lines kareli kâğıt üzerinde altı doğruyu gösteriyor.

::: figure fig:pla-grid-lines {fig=s7-pla-grid-lines width=0.8}
Kareli kâğıt üzerinde a'dan f'ye altı doğru.
:::

::: example ex:pla-grid-slopes (Kareleri sayın)
d doğrusu 4 kare sağa ve 2 kare yukarı gider. Yani her kare yukarı için 2 kare sağa gider. e doğrusu da aynısını yapar. İki doğru aynı yöne gider, bu yüzden d ile e paraleldir. f doğrusu her 2 kare aşağı için 1 kare sağa gider. f'nin d ile kesiştiği yerdeki açıyı kâğıt gönyenizle kontrol edin: dik açıdır. Demek ki f ile d diktir.
:::

::: check chk:pla-lines
1. @fig:pla-grid-lines içindeki resme bakın. Hangi doğrular a doğrusuna paraleldir? Hangi doğru a doğrusuna diktir?
2. f doğrusu sayfada e doğrusuna ulaşmıyor. f doğrusunu yukarı ve sola doğru daha uzun çizin. O da e doğrusuna dik mi? Nedenini söyleyin.
3. Bir kitabın kapağında iki paralel doğru ile birbirine dik iki doğru bulun ve söyleyin.
:::
