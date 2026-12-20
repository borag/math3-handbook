---
title: Çevrenizdeki simetri
source: content/S7-shapes-area-and-volume/04-folding-and-turning/05-symm-world.md
source_hash: "7b2dee35"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simetri yalnızca kitaplarda değildir. Bitkiler, hayvanlar, kar taneleri ve insanların yaptığı şeyler simetriyle doludur. Bu kısımda dünyada her iki simetri türünü de arayacak ve bunların birlikte nasıl çalıştığını göreceksiniz.

## Yapraklar, çiçekler ve kar taneleri

@fig:symm-world içindeki resme bakın. Bir yaprağın ortasından aşağı inen bir damar vardır. Damar bir simetri doğrusuna yakındır, bu yüzden yaprak simetriktir. Yaprağın dönme simetrisi yoktur: sapından tek bir yöne doğru büyür.

::: figure fig:symm-world {fig=s7-symm-world width=1.0}
(a) Tek simetri doğrusu olan bir yaprak. (b) Beş taç yapraklı bir çiçek: 5 simetri doğrusu ve mertebesi 5 olan dönme simetrisi. (c) Altı kollu bir kar tanesi: 6 simetri doğrusu ve mertebesi 6 olan dönme simetrisi.
:::

Birçok çiçeğin taç yaprakları birbirinin aynıdır ve merkezin çevresine eşit aralıklarla dizilir. Resimdeki çiçeğin 5 taç yaprağı var. Her taç yapraktan geçen birer tane olmak üzere 5 simetri doğrusu vardır. Ayrıca en küçük dönüşü $72^\circ$ olan, 5. dereceden bir dönme simetrisi vardır. Bir kar tanesi, birbirinin aynı altı kol çıkarır ve her kol simetriktir. Kar tanesinin 6 simetri doğrusu ve mertebesi 6 olan dönme simetrisi vardır. Kar taneleri çok çeşitli biçimlerde olur ama hemen hepsinin altı kolu vardır.

Gerçek yapraklar ve çiçekler kusursuz değildir. Bir taç yaprak öbüründen biraz daha uzun olabilir. Bir çiçeğin 5 simetri doğrusu olduğunu söylediğimizde, onun 5 doğrusu olan bir şekle yakın olduğunu kastederiz.

## İki doğru bir dönüş verir

Çiçeğin, kar tanesinin ve düzgün çokgenlerin hem simetri doğruları hem de dönme simetrisi vardır. Bu bir rastlantı mıdır? Bir dikdörtgene bakın. Birbirine dik iki simetri doğrusu vardır. Ayrıca yarım dönüşle dönme simetrisi vardır. H ve X harfleri de böyledir: birbirine dik iki doğru ve bir yarım dönüş.

::: proposition prop:symm-two-lines (İki doğru bir yarım dönüş verir)
Bir şeklin birbirine dik iki simetri doğrusu varsa, o şeklin dönme simetrisi vardır. Doğruların kesiştiği nokta etrafında yapılan bir yarım dönüş, şekli kendi üzerine getirir.
:::

::: proof (Neden işe yarar)
Şekli kareli kâğıda koyun. Simetri doğrularından biri aşağı yukarı, öbürü yatay gitsin. Şeklin herhangi bir noktasını alın, örneğin kesişme noktasının 3 kare sağında ve 2 kare yukarısındaki nokta. Aşağı yukarı doğru boyunca katlayın: nokta 3 kare solda ve 2 kare yukarıdaki noktaya gider. Bu nokta hâlâ şeklin bir noktasıdır. Şimdi yatay doğru boyunca katlayın: nokta 3 kare solda ve 2 kare aşağıdaki noktaya gider. Kesişme noktası etrafındaki bir yarım dönüş, ilk noktayı tam olarak buraya götürür. Aynı şey şeklin her noktası için olur. İki katlama da şekli kendi üzerine getirir, bu yüzden yarım dönüş de şekli kendi üzerine getirir.
:::

Tersi doğru değildir. Bir şeklin yarım dönüşle dönme simetrisi olup hiç simetri doğrusu olmayabilir. S, N ve Z harfleri, paralelkenar ve rüzgâr gülü bunun örnekleridir.

## İnsanların yaptığı tasarımlar

İnsanlar dengeli görünen şeyler yapmak için simetriden yararlanır. Bir araba jantında çoğunlukla 5 tane kol bulunur ve mertebesi 5 olan dönme simetrisi vardır. Bir kilisedeki pencerenin merkez çevresinde 8 ya da 12 parçası olabilir. Zemin karoları, halılar ve spor kulüplerinin rozetlerinde sıklıkla simetri doğruları bulunur. Bazı tasarımlarda yalnızca dönme simetrisi vardır, bu yüzden dönüyormuş gibi görünürler. Birbirini kovalayan üç kollu birçok logo böyledir.

::: example ex:symm-design (Bir tasarım yapın)
Kim, dönme simetrisinin mertebesi 4 olan ama simetri doğrusu olmayan bir rozet istiyor. Bir parça aydınger kâğıdının merkezine yakın bir yere kanca biçiminde bir şekil çiziyor. Aydınger kâğıdını merkez etrafında bir çeyrek dönüş kadar döndürüyor ve kancayı yeniden çiziyor. Bunu iki kez daha yapıyor. Dört kanca rozetini oluşturuyor. Rozetin simetri doğrusu yoktur, çünkü kancanın kendisi simetrik değildir ve kancaların hepsi aynı yöne doğru döner.
:::

::: check chk:symm-world
1. Bir araba jantına ya da bir bisiklet tekerleğine bakın. Kaç kolu var? Dönme simetrisinin mertebesi kaçtır?
2. Bir çiçeğin birbirinin aynı 6 taç yaprağı var. Kaç simetri doğrusu vardır? En küçük dönüşü nedir?
3. Bir şeklin yatay bir simetri doğrusu ve aşağı yukarı bir simetri doğrusu var. Bir örnek çizin. Hangi yarım dönüş onu kendi üzerine getirir?
:::
