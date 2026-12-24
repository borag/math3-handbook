---
title: Üçgenin alanı
source: content/S7-shapes-area-and-volume/07-cut-and-move/03-cutm-triangle.md
source_hash: "7e7182fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgen tek kesimle dikdörtgene dönüşmez. Ama birbirinin aynısı olan iki üçgen bir paralelkenar oluşturur ve paralelkenarın alanını biliyorsunuz. Demek ki üçgen, bir paralelkenarın yarısıdır.

## İki üçgen bir paralelkenar oluşturur

Kâğıttan birbirinin aynısı iki üçgen kesin. Bir kâğıdı ikiye katlayıp iki kat kâğıdı birlikte keserseniz birbirinin üzerine tam oturan iki üçgen elde edersiniz. Birini masaya koyun: bu, @fig:cutm-tri-double içindeki (a) resminde görülen ABC üçgenidir. Tabanı 5 cm, yüksekliği 3 cm'dir. Diğerini yarım dönüş çevirin ve BC kenarına dayayın. İki üçgen, (b) resmindeki gibi bir paralelkenar oluşturur.

::: figure fig:cutm-tri-double {fig=s7-cutm-tri-double width=0.95}
(a) Tabanı 5 cm ve yüksekliği 3 cm olan bir üçgen. (b) Üçgenin, BC'nin orta noktası M çevresinde yarım dönüş çevrilmiş bir kopyası, üçgenle birlikte bir paralelkenar oluşturur.
:::

Paralelkenarın tabanı üçgenin tabanıyla aynıdır, 5 cm. Yüksekliği de üçgenin yüksekliğiyle aynıdır, 3 cm. Alanı $5 \times 3 = 15\ \text{cm}^2$'dir. Paralelkenar birbirinin aynısı iki üçgenden oluşur, bu yüzden her üçgen onun yarısıdır: $15 \div 2 = 7.5\ \text{cm}^2$.

::: proposition prop:cutm-triangle (Üçgenin alanı)
Üçgenin alanı, tabanı çarpı yüksekliğinin 2'ye bölümüdür:
$$\text{alan} = \text{taban} \times \text{yükseklik} \div 2.$$
Yükseklik, tabana ait olmalıdır. Herhangi bir kenarı taban olarak seçebilirsiniz.
:::

::: proof (Neden işe yarar)
Üçgenin bir kopyasını, @fig:cutm-tri-double içindeki gibi, taban olmayan bir kenarın orta noktası çevresinde yarım dönüş çevirin. Yarım dönüş kenarın her ucunu öbür uca götürdüğü için kopya o kenara oturur. Yeni şeklin karşılıklı kenar çiftleri birbirine eşit uzunlukta ve paralel olduğundan şekil bir paralelkenardır. Tabanı üçgenin tabanıdır, yüksekliği de üçgenin yüksekliğidir. @prop:cutm-para gereği alanı taban çarpı yüksekliktir. Paralelkenar alanları eşit iki üçgenden oluşur, bu yüzden bir üçgenin alanı taban çarpı yüksekliğin 2'ye bölümüdür.
:::

## Bir dikdörtgenin yarısı

Kuralı görmenin ikinci bir yolu var. @fig:cutm-tri-right içindeki (a) resminde bir köşegen, 6 cm'ye 4 cm'lik bir dikdörtgeni birbirinin aynısı iki dik üçgene ayırıyor. Her biri dikdörtgenin yarısıdır: $6 \times 4 \div 2 = 12\ \text{cm}^2$. Dik üçgenin tabanı 6 cm, yüksekliği 4 cm'dir.

::: figure fig:cutm-tri-right {fig=s7-cutm-tri-right width=0.95}
(a) Bir dik üçgen, bir dikdörtgenin yarısıdır. (b) Tabanının tamamı dikdörtgenin alt kenarında olan ve üst köşesi üst kenara değen her üçgen, dikdörtgenin yarısıdır.
:::

\(b) resminde üçgenin tabanı dikdörtgenin alt kenarının tamamıdır ve üst köşesi üst kenara değer. Yükseklik dikdörtgeni iki küçük dikdörtgene ayırır. Her birinde üçgen bir yarıyı kaplar (boyalı parça) ve öbür yarıyı boş bırakır (aynı numaralı beyaz parça). Yani üçgen yine dikdörtgenin yarısıdır, $12\ \text{cm}^2$.

## Yükseklik dışarıda olduğunda

Geniş açılı bir üçgende yükseklik üçgenin dışına düşebilir. Kural yine işler. @fig:cutm-tri-obtuse içindeki (a) resmine bakın. AB tabanı 4 cm'dir. C'den inen yükseklik, taban doğrusunu üçgenin dışındaki H noktasında keser ve 3 cm'dir.

::: figure fig:cutm-tri-obtuse {fig=s7-cutm-tri-obtuse width=0.95}
(a) Tabanı 4 cm olan ve 3 cm'lik yüksekliği dışarıda kalan geniş açılı bir ABC üçgeni. (b) ABC üçgeni, büyük AHC dik üçgeninden küçük BHC dik üçgeni çıkarılınca kalan parçadır.
:::

\(b) resminde büyük AHC dik üçgeninin tabanı 7 cm, yüksekliği 3 cm'dir. Alanı $7 \times 3 \div 2 = 10.5\ \text{cm}^2$'dir. Küçük BHC dik üçgeninin tabanı 3 cm, yüksekliği 3 cm'dir, yani alanı $3 \times 3 \div 2 = 4.5\ \text{cm}^2$'dir. Onu çıkarın: $10.5 - 4.5 = 6\ \text{cm}^2$. Kural da aynı sonucu verir: $4 \times 3 \div 2 = 6\ \text{cm}^2$.

::: example ex:cutm-bed-b (B tarhı)
@fig:cutm-opening içindeki B tarhı, tabanı 4 m ve yüksekliği 3 m olan bir üçgendir. Alanı $4 \times 3 \div 2 = 6\ \text{m}^2$'dir. Bu yüzden 6 torba kompost gerekir.
:::

::: example ex:cutm-missing-height (Yüksekliği bulun)
Bir üçgenin alanı $24\ \text{cm}^2$ ve tabanı 8 cm'dir. Yüksekliği kaçtır? Taban çarpı yükseklik alanın iki katıdır, yani $8 \times \text{yükseklik} = 48$ olur ve yükseklik $48 \div 8 = 6$ cm'dir.
:::

## Aynı taban, aynı yükseklik

@fig:cutm-tri-same içindeki resme bakın. Üç üçgenin de tabanı aynıdır: 4 cm. Üst köşeleri, tabana paralel ve tabanın 3 cm üstündeki bir doğru üzerindedir. Bu yüzden hepsinin yüksekliği aynıdır ve her birinin alanı $4 \times 3 \div 2 = 6\ \text{cm}^2$'dir. Üçüncüsü çok yatıktır ve yüksekliği dışarıda kalır ama alanı yine $6\ \text{cm}^2$'dir.

::: figure fig:cutm-tri-same {fig=s7-cutm-tri-same width=0.95}
Tabanı ve yüksekliği aynı olan üç üçgen. Her birinin alanı 6 santimetrekaredir.
:::

::: pitfall pit:cutm-half (2'ye bölmeyi unutmayın)
Canan, B tarhının alanını $4 \times 3 = 12\ \text{m}^2$ diye buluyor. Bu, tarhın iki kopyasından oluşan paralelkenarın alanıdır. Üçgen onun yarısıdır, $6\ \text{m}^2$. Hızlı bir kontrol: tabanı ve yüksekliği üçgeninkiyle aynı olan bir dikdörtgenin içindeki üçgen, dikdörtgenden daha az yer kaplar, bu yüzden alanı daha küçük olmalıdır.
:::

::: check chk:cutm-triangle
1. Tabanı 9 cm ve yüksekliği 4 cm olan üçgenin alanını bulun.
2. Bir dik üçgenin kenarları 6 cm, 8 cm ve 10 cm'dir. Dik açı, 6 cm ve 8 cm'lik kenarların arasındadır. Alanını bulun.
3. @fig:cutm-tri-same içindeki resimde birinci üçgenin üst köşesini noktalı doğru üzerinde 5 cm daha sola kaydırın. Alan şimdi kaçtır?
4. Bir üçgenin alanı $15\ \text{m}^2$ ve yüksekliği 5 m'dir. Tabanını bulun.
:::
