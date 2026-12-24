---
title: Çit ve tarla
source: content/S7-shapes-area-and-volume/06-area-of-rectangles/05-arect-perimeter-and-area.md
source_hash: "018bbc64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in ailesinin bir tavşan bahçesi için 20 m çiti var. Bahçe, kenarları tam metre olan bir dikdörtgen olmalı. Kim soruyor: “Şeklin önemi var mı? Çit her zaman 20 m.” Bu kısımda, bir şeklin çevresinin uzunluğu ile alanının farklı şeyler olduğunu göreceksiniz.

## Aynı çit, farklı alanlar

Bir şeklin çevresini baştan sona dolaşan uzunluğa [[perimeter|çevre uzunluğu]] denir. Dikdörtgende bu, uzunluk artı genişlik artı uzunluk artı genişliktir. Uzunlukla genişliğin toplamı 10 m olduğunda 20 m'lik çit bir dikdörtgeni çevreler. @fig:arect-same-perimeter içindeki resim, Kim'in yapabileceği bütün dikdörtgenleri gösteriyor.

::: figure fig:arect-same-perimeter {fig=s7-arect-same-perimeter width=0.95}
Her birinin çevre uzunluğu 20 cm olan beş dikdörtgen. Kim'in tavşan bahçesi için her santimetreyi 1 m olarak okuyun. Her dikdörtgenin altında alanı yazılıdır.
:::

Her bahçe için çit aynıdır ama alanlar $9\ \text{m}^2$ ile $25\ \text{m}^2$ arasında değişir. 9 m'ye 1 m olan uzun ve ince bahçenin alanı yalnızca $9\ \text{m}^2$'dir. 5 m'ye 5 m olan kare bahçenin alanı $25\ \text{m}^2$'dir, yani neredeyse üç katıdır. Demek ki tavşanlar için şekil önemlidir.

::: proposition prop:arect-square-wins (Kare kazanır)
Çevre uzunluğu aynı olan bütün dikdörtgenler arasında en büyük alan karenindir.
:::

::: proof (Neden işe yarar)
Kare olmayan bir dikdörtgen alın, örneğin @fig:arect-square-wins içindeki (a) resminde görülen 7 m'ye 3 m'lik dikdörtgeni. Çevre uzunluğu aynı olan karenin kenarı, iki kenarın tam ortasındadır, burada 5 m'dir. Dikdörtgen bu kareden 2 m daha uzun ve 2 m daha dardır. Uçtaki 2 m'ye 3 m'lik şeridi kesin. (b) resmindeki gibi onu çevirin ve kalan kısmın üstüne koyun. Parçalar artık 2'ye 2'lik bir köşe dışında 5'e 5'lik kareyi doldurur. Yani dikdörtgenin alanı, karenin alanından küçük bir karenin alanı çıkarılarak bulunur: $21 = 25 - 4$. Aynı kesim kare olmayan her dikdörtgen için işe yarar, bu yüzden alanı her zaman karenin alanından küçüktür.
:::

::: figure fig:arect-square-wins {fig=s7-arect-square-wins width=0.75}
(a) 7'ye 3'lük bir dikdörtgen ve ucunda 2'ye 3'lük bir şerit. (b) Şerit çevrilip üste taşınmıştır: parçalar, 2'ye 2'lik bir köşe dışında 5'e 5'lik bir kareyi doldurur.
:::

## Aynı alan, farklı çitler

Şimdi @fig:arect-area-24 içindeki alanı $24\ \text{cm}^2$ olan dikdörtgenlere dönelim. Hepsinin alanı aynıdır. Çevre uzunlukları şunlardır:

- 24'e 1: $24 + 1 + 24 + 1 = 50$ cm;
- 12'ye 2: $12 + 2 + 12 + 2 = 28$ cm;
- 8'e 3: $8 + 3 + 8 + 3 = 22$ cm;
- 6'ya 4: $6 + 4 + 6 + 4 = 20$ cm.

Uzun ve ince şerit için en uzun çit gerekir, kareye en yakın dikdörtgen için ise en kısa çit. Yani alanı aynı olan iki şeklin çevre uzunlukları farklı olabilir, çevre uzunluğu aynı olan iki şeklin alanları da farklı olabilir. Alan ve çevre uzunluğu farklı şeyleri ölçer: alan içerideki kareleri sayar, çevre uzunluğu ise kenarı ölçer.

::: pitfall pit:arect-mix (Alan, çevre uzunluğu değildir)
Eren şöyle diyor: “Dikdörtgenimin çevre uzunluğu Canan'ınkinden büyük, o hâlde alanı da daha büyük.” Bu her zaman doğru değildir. @fig:arect-game içindeki resimde Canan'ın 6'ya 1'lik dikdörtgeninin çevre uzunluğu daha büyüktür (14) ama alanı daha küçüktür (6). Birimlere de dikkat edin: çevre uzunluğu bir uzunluktur, cm ya da m cinsindendir. Alan ise $\text{cm}^2$ ya da $\text{m}^2$ gibi kare birimlerle ölçülür.
:::

::: example ex:arect-same-numbers (Aynı sayı, farklı şeyler)
@fig:arect-practice içindeki C şekline bakın. Alanı $24\ \text{cm}^2$, çevre uzunluğu 24 cm'dir. İki sayı aynıdır ama aynı şey değildir. Şeklin kenarlarını milimetre cinsinden yazın: alan $2400\ \text{mm}^2$, çevre uzunluğu 240 mm olur.
:::

## Oyun: Alan mı, çit mi?

İki oyunculu bir oyun. İki zar, bir madenî para, kareli kâğıt ve her oyuncu için bir kurşun kalem gerekir. Her turda her oyuncu iki zarı atar ve kareli kâğıda kenarları bu iki sayı olan bir dikdörtgen çizer. Sonra oyunculardan biri parayı atar. Tura gelirse alanı daha büyük olan oyuncu turu kazanır. Yazı gelirse çevre uzunluğu daha büyük olan oyuncu kazanır. İki sayı eşitse tur berabere biter. 10 tur oynayın. @fig:arect-game içindeki resim bir turu gösteriyor. Para tura gelirse Eren, alanı 9 olan dikdörtgeniyle kazanır. Yazı gelirse Canan, çiti 14 olan dikdörtgeniyle kazanır.

::: figure fig:arect-game {fig=s7-arect-game width=0.75}
Oyunun bir turu: Canan 6 ve 1 atıyor, Eren 3 ve 3 atıyor.
:::

Birkaç turdan sonra konuşun. Hangi atışlar alan için iyidir? Hangileri çit için iyidir? Bir dikdörtgen ikisinde de kazanabilir mi?

::: check chk:arect-perimeter-area
1. 8 m'ye 2 m'lik bir dikdörtgenin ve 4 m'ye 4 m'lik bir karenin alanını ve çevre uzunluğunu bulun. Ne fark ediyorsunuz?
2. Bir dikdörtgenin çevre uzunluğu 16 cm, kenarları tam santimetredir. Böyle dikdörtgenlerden hangisinin alanı en büyüktür?
3. Alanı $12\ \text{cm}^2$ olan ve çevre uzunlukları farklı olan iki dikdörtgen çizin.
:::
