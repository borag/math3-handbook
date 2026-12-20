---
title: Çözümler
source: content/S7-shapes-area-and-volume/04-folding-and-turning/solutions.md
source_hash: "944e980b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:symm-fold
1. Evet. Kısa kenarlar buluştuğunda iki yarı tam olarak üst üste gelir. Uzun kenarları birleştiren katlama ikinci bir simetri doğrusudur.
2. Üst noktadan başlayıp enine çubuğun ortasından dümdüz aşağı katlayın. O zaman iki bacak üst üste gelir.
3. Hayır. L'nin ortasından geçen katlama iki parçasını eşleştirmez: ayak bir yana taşar.
:::

::: answer chk:symm-image
1. Görüntü, doğrunun öbür yanında doğruya 25 mm uzaklıktadır. Bu yüzden noktaya uzaklığı $25 + 25 = 50$ mm, yani 5 cm'dir.
2. Çiziminiz doğruysa ayna, çiziminizle aynı üçgeni gösterir.
3. Noktanın kendisidir. Katlama doğrusu üzerindeki noktalar yerinden oynamaz.
:::

::: answer chk:symm-count
1. 8 doğru. Bunların dördü karşılıklı köşeleri, dördü karşılıklı kenarların orta noktalarını birleştirir (@prop:symm-regular).
2. Köşegenleridir: bir köşeden karşı köşeye giden doğrular.
3. Cevap adınıza göre değişir. Örneğin A, H, I, M, O, T, U, V, W, X ve Y harflerinin dikey bir simetri doğrusu, B, C, D, E, H, I, K, O ve X harflerinin yatay bir simetri doğrusu vardır.
:::

::: answer chk:symm-grid
1. Doğruya sağdan, aynı satırda değer.
2. 1 sağa ve 4 yukarıdır. Katlama iki sayının yerini değiştirir.
3. Büyük L harfinin ayağı sağa bakar. Görüntüsünün ayağı sola bakar.
:::

::: answer chk:symm-turn
1. Mertebe 2, en küçük dönüş $180^\circ$.
2. $360^\circ \div 8 = 45^\circ$ (@prop:symm-order).
3. H, N, S ve Z. T harfi yarım dönüşten sonra baş aşağı olur.
:::

::: answer chk:symm-world
1. Birçok araba tekerleğinin 5 teli vardır, yani mertebe 5'tir. Telleri birbirinin aynı olan 36 telli bir bisiklet tekerleğinin mertebesi 36'dır.
2. 6 simetri doğrusu: 3'ü karşılıklı iki yaprağın içinden, 3'ü yaprakların arasından geçer. En küçük dönüş $360^\circ \div 6 = 60^\circ$'dir.
3. Bir dikdörtgen ya da H harfi. İki doğrunun kesiştiği nokta etrafındaki yarım dönüş, şekli kendi üzerine getirir (@prop:symm-two-lines).
:::

::: solution exr:symm-which-shapes
A, deltoit: 1 doğru, eşit kenarların buluştuğu iki köşeden geçer. B, eşkenar dörtgen: 2 doğru, köşegenleri. C, paralelkenar: doğru yok. D, ok: 1 doğru, ortadan yukarı doğru. E, düzgün sekizgen: 8 doğru (@prop:symm-regular). F, artı işareti: 4 doğru; biri dikey, biri yatay, ikisi köşeden köşeye.
:::

::: solution exr:symm-which-turn
B, eşkenar dörtgen: mertebe 2. C, paralelkenar: mertebe 2. E, düzgün sekizgen: mertebe 8. F, artı işareti: mertebe 4. A deltoitinin ve D okunun dönme simetrisi yoktur: kendi üzerlerine ancak tam dönüşten sonra otururlar.
:::

::: solution exr:symm-complete-grid
Tamamlanmış resimler aşağıdadır. (a) şıkkında, doğruyla arasında $k$ kare bulunan bir kare, doğrunun öbür yanında, aynı satırda, doğruyla arasında $k$ kare bulunan kareye gider. (b) şıkkında 3 sağa ve 2 yukarıdaki kare, 2 sağa ve 3 yukarıdaki kareye gider ve her kare için böyle sürer.

::: figure {fig=s7-symm-practice-answers width=0.6}
@exr:symm-complete-grid alıştırmasının tamamlanmış resimleri. Daha açık renkli kareler görüntülerdir.
:::
:::

::: solution exr:symm-digits
Yatay doğru: 0, 1, 3 ve 8. Dikey doğru: 0 ve 8. Yarım dönüş: 0, 2, 5 ve 8. Yarım dönüş 6'yı 9'a, 9'u 6'ya götürür, yani her biri ötekine dönüşür.
:::

::: solution exr:symm-image-distance
A, görüntüsünden $4 + 4 = 8$ cm uzaktadır. B, görüntüsünden $1.5 + 1.5 = 3$ cm uzaktadır (@prop:symm-point-image).
:::

::: solution exr:symm-smallest-turn
@prop:symm-order gereği en küçük dönüş, $360^\circ$'nin mertebeye bölümüdür: $180^\circ$, $120^\circ$, $90^\circ$, $72^\circ$, $60^\circ$, $40^\circ$ ve $36^\circ$.
:::

::: solution exr:symm-order-from-turn
Mertebe $360 \div 40 = 9$'dur. En küçük dönüşün $70^\circ$ olması mümkün değildir. En küçük dönüş çarpı mertebe $360^\circ$ olmalıdır (@prop:symm-order). Oysa $5 \times 70 = 350$ ve $6 \times 70 = 420$ olduğundan hiçbir doğal sayı uymaz.
:::

::: solution exr:symm-triangle-lines
Kim haklıdır. Bir üçgenin simetri doğrusu bir köşeden geçer ve o köşedeki iki kenarı üst üste getirir. Demek ki bu iki kenarın uzunluğu aynıdır. İki simetri doğrusu iki eşit kenar çifti verir, bu yüzden üç kenar da eşittir. O zaman üçgen eşkenardır ve 2 değil, 3 doğrusu vardır.
:::

::: solution exr:symm-cut-snowflake
4 simetri doğrusu vardır: ilk iki adımdaki iki katlama ve karenin iki köşegeni. Dönme simetrisinin mertebesi 4'tür. Gerçek bir kar tanesinin 6 doğrusu vardır. Birini kesmek için kâğıdı merkez çevresinde $60^\circ$'lik açılarla altı eşit parçaya katlayın.
:::

::: solution exr:symm-make-one
Bir doğru: T şekli, yan yana üç kare ve ortadakinin altında bir kare. İki doğru: tek satırda dört kare. Dönme simetrisi var, doğru yok: S şekli, bir satırda iki kare ve üstteki satırda bir kare sağa kaydırılmış iki kare daha.
:::

::: solution exr:symm-words
Örneğin MOM, WOW, TOOT ve AHA sözcüklerinin dikey bir simetri doğrusu vardır. Her harf simetrik olmalı ve sözcük sağdan da aynı okunmalıdır. BOX, HIDE, CODE, DICE ve ECHO sözcüklerinin yatay bir simetri doğrusu vardır, çünkü harflerinin her birinin yatay bir simetri doğrusu vardır.
:::

::: solution exr:symm-clock
12 simetri doğrusu: 6'sı karşılıklı iki noktadan, 6'sı noktaların tam ortasından geçer. Mertebe 12'dir ve en küçük dönüş $360^\circ \div 12 = 30^\circ$'dir. Bir ibre 12'deyken yalnızca 12 ile 6'dan geçen doğru kalır. Dönme simetrisi yoktur, çünkü tam dönüşten küçük her dönüş ibreyi yerinden oynatır.
:::

::: solution exr:symm-one-line-turn
Simetri doğrusuna $\ell$ deyin. Şekli merkezi etrafında $120^\circ$ döndürün. Şekil kendi üzerine oturur ve $\ell$ doğrusu yeni bir doğruya gider. Yeni doğru, döndürülmüş şeklin, yani aynı şeklin simetri doğrusudur. Aynı biçimde $240^\circ$'lik dönüş üçüncü bir doğru verir. Üç doğru üç farklı yönü gösterir, bu yüzden farklı doğrulardır.
:::

::: solution exr:symm-two-lines-angle
$60^\circ$'de 6 madenî para görürsünüz. $90^\circ$'de 4, $45^\circ$'de 8 madenî para görürsünüz. Kural şudur: açı $360$'ı tam bölüyorsa madenî para sayısı $= 360 \div$ açıdır. Resmin dönme simetrisinin mertebesi de bu sayıdır. Oyuncak bir kaleydoskop bu şekilde çalışır.
:::

::: solution exr:symm-parallel-lines
Hayır. İki doğrunun dikey olduğunu ve aralarında 2 cm bulunduğunu varsayın. Önce sol doğru boyunca, sonra sağ doğru boyunca katlayın. Şeklin her noktası 4 cm sağa gider ve yine şeklin bir noktasıdır. Şimdi şeklin en sağdaki noktasını alın. İki katlamadan sonra 4 cm daha sağdadır ve yine şeklin içindedir. Bu olamaz. Demek ki bir sayfadaki şeklin iki paralel simetri doğrusu olamaz.
:::

::: hint exr:symm-one-line-turn
Döndürülmüş şekil aynı şekildir. Simetri doğrusunu döndürdüğünüzde ona ne olur?
:::

::: hint exr:symm-two-lines-angle
Her ayna madenî paranın ve öbür aynadaki görüntülerinin de bir görüntüsünü yapar. Bir tam dönüşteki madenî paraları sayın.
:::

::: hint exr:symm-parallel-lines
Bir noktayı, her doğru boyunca bir tane olmak üzere iki katlama boyunca izleyin. Ne kadar ve hangi yönde yer değiştirir?
:::
