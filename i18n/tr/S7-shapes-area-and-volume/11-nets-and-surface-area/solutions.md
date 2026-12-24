---
title: Çözümler
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/solutions.md
source_hash: "7f44f52b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: answer chk:nets-parts
1. Üçgen prizmanın 5 yüzü, 6 köşesi ve 9 ayrıtı vardır. Kontrol: $5 + 6 - 9 = 2$.
2. Burada $n = 5$. Prizmanın $5 + 2 = 7$ yüzü, $2 \times 5 = 10$ köşesi ve $3 \times 5 = 15$ ayrıtı vardır.
3. Piramidin 8 üçgeni ve tabanı vardır, bu yüzden $8 + 1 = 9$ yüzü vardır.
4. $6 + 8 - 14 = 0$ ve Euler formülü sonucun 2 olması gerektiğini söyler. Demek ki Kim yanlış saymıştır. Bir kutunun 12 ayrıtı vardır.
:::

::: answer chk:nets-cube
1. Evet, katlanır. @fig:nets-eleven içindeki ilk satırın ilk açınımıdır. Satırın birinci ve üçüncü karesi üçlü bir sıradadır, bu yüzden @prop:nets-opposite uyarınca üçüncü kare birinci karenin karşısına gelir.
2. Hayır. Altı karelik bir sırada beş kare yan yana dizilidir, bu yüzden @prop:nets-not-net uyarınca katlanmaz. Birinci ve beşinci kare aynı yüzü oluşturur.
3. Küpün açınımında her yüz için bir tane olmak üzere 6 kare vardır. İki karenin birleştiği 5 iç kenar vardır.
:::

::: answer chk:nets-boxes
1. 5 cm × 3 cm boyutunda iki yüz (üst ve alt), 5 cm × 2 cm boyutunda iki yüz (ön ve arka) ve 3 cm × 2 cm boyutunda iki yüz (yan yüzler) vardır.
2. 3 dikdörtgen vardır. Hepsi 10 cm uzunluğundadır ve genişlikleri 3 cm, 4 cm ve 5 cm'dir.
3. Tabanın her kenarında bir tane olmak üzere 5 üçgen vardır.
4. Etiketin uzunluğu çemberin uzunluğu kadardır: $2 \times 3.14 \times 4 = 25.12$ cm.
:::

::: answer chk:nets-surface
1. $6 \times 5 \times 5 = 150\ \text{cm}^2$.
2. $2 \times (10 \times 5 + 10 \times 4 + 5 \times 4) = 2 \times (50 + 40 + 20) = 220\ \text{cm}^2$.
3. Taban $4 \times 4 = 16\ \text{cm}^2$'dir. Her üçgen $4 \times 3 \div 2 = 6\ \text{cm}^2$'dir. Yüzey alanı $16 + 4 \times 6 = 40\ \text{cm}^2$'dir.
4. Her yüz $150 \div 6 = 25\ \text{cm}^2$'dir. $5 \times 5 = 25$ olduğundan her ayrıt 5 cm'dir.
:::

::: answer chk:nets-wrap
1. Taban $10 \times 10 = 100\ \text{cm}^2$'dir ve dört yan yüzün her biri $10 \times 6 = 60\ \text{cm}^2$'dir. Kartonun alanı $100 + 4 \times 60 = 340\ \text{cm}^2$'dir.
2. @prop:nets-tower uyarınca $4 \times 5 + 2 = 22\ \text{cm}^2$.
3. Kutuların boyutları 8 × 1 × 1, 4 × 2 × 1 ve 2 × 2 × 2'dir. Yüzey alanları $34$, $28$ ve $24\ \text{cm}^2$'dir. En küçük yüzey alanı 2 × 2 × 2 boyutlu küptedir.
:::

::: solution exr:nets-count
(a) $n = 10$: $10 + 2 = 12$ yüz, $20$ köşe ve $30$ ayrıt. Kontrol: $12 + 20 - 30 = 2$. (b) $n = 6$: $6 + 1 = 7$ yüz, $7$ köşe ve $12$ ayrıt. Kontrol: $7 + 7 - 12 = 2$.
:::

::: solution exr:nets-which-fold
P, R ve S küp olarak katlanır. Q katlanmaz: dörtlü sırası küpün çevresini dolanır ve sıranın üstündeki iki kare de üst yüzü oluşturmak için katlanır, bu yüzden üst üste biner. T'de bir nokta çevresinde dört kare vardır, bu yüzden @prop:nets-not-net uyarınca katlanmaz. U'da ortadaki kareyi taban kabul edin. Sol alttaki ve sağ alttaki kareler sola ve sağa katlanır. Sağ üstteki kare arka yüzden asılıdır ve o da sağa katlanır. Bu yüzden U katlanmaz.
:::

::: solution exr:nets-cube-area
(a) $6 \times 2 \times 2 = 24\ \text{cm}^2$. (b) $6 \times 4 \times 4 = 96\ \text{cm}^2$. (c) $6 \times 10 \times 10 = 600\ \text{cm}^2$.
:::

::: solution exr:nets-box-area
(a) $2 \times (40 + 24 + 15) = 158\ \text{cm}^2$. (b) $2 \times (100 + 20 + 20) = 280\ \text{cm}^2$. (c) $2 \times (5 + 10 + 8) = 46\ \text{m}^2$.
:::

::: solution exr:nets-opposite
A, B ve C üçlü bir sıradadır, bu yüzden A, C'nin karşısındadır. B, C ve D üçlü bir sıradadır, bu yüzden B, D'nin karşısındadır. Son iki harf E ve F bir çift olmalıdır, bu yüzden E, F'nin karşısındadır.
:::

::: solution exr:nets-solids-area
(a) İki uç yüzün her biri $4 \times 3 \div 2 = 6\ \text{cm}^2$'dir. Üç dikdörtgenin uzunluğu 10 cm'dir ve genişlikleri toplamı $3 + 4 + 5 = 12$ cm'dir, bu yüzden alanları $10 \times 12 = 120\ \text{cm}^2$ eder. Yüzey alanı $2 \times 6 + 120 = 132\ \text{cm}^2$'dir. (b) Taban $10 \times 10 = 100\ \text{cm}^2$'dir. Her üçgen $10 \times 12 \div 2 = 60\ \text{cm}^2$'dir. Yüzey alanı $100 + 4 \times 60 = 340\ \text{cm}^2$'dir. (c) Her L şekli $6 \times 4 - 3 \times 2 = 18\ \text{cm}^2$'dir. L'nin kenarları toplamı $6 + 2 + 3 + 2 + 3 + 4 = 20$ cm'dir, bu yüzden prizmanın çevresindeki dikdörtgenlerin alanı $20 \times 2 = 40\ \text{cm}^2$ eder. Yüzey alanı $2 \times 18 + 40 = 76\ \text{cm}^2$'dir.
:::

::: solution exr:nets-pyramid-parts
Tabanın $n$ kenarı vardır ve her kenarda bir üçgen bulunur. Bu yüzden $n$ üçgen ve taban olmak üzere $n + 1$ yüz vardır. Tabanın $n$ köşesi vardır ve tepede bir köşe daha vardır, yani $n + 1$ köşe vardır. Tabanın $n$ ayrıtı vardır ve tabanın her köşesinden tepeye bir ayrıt daha gider, yani $n + n = 2 \times n$ ayrıt vardır.
:::

::: solution exr:nets-missing
(a) Her yüz $96 \div 6 = 16\ \text{cm}^2$'dir ve $4 \times 4 = 16$ olduğundan her ayrıt 4 cm'dir. (b) Üst ve alt yüzler $2 \times 5 \times 4 = 40\ \text{cm}^2$ eder. Diğer dört yüz $112 - 40 = 72\ \text{cm}^2$ eder. Bu yüzler kutunun çevresini dolanır, bu çevre $5 + 4 + 5 + 4 = 18$ cm'dir, bu yüzden yükseklik $72 \div 18 = 4$ cm'dir.
:::

::: solution exr:nets-card
(a) $6 \times 20 \times 20 = 2400\ \text{cm}^2$. (b) Evet. Levha $80 \times 60 = 4800\ \text{cm}^2$'dir ve bu yeterinden fazladır. @fig:nets-eleven içindeki ilk satırın her açınımı 4 kare uzunluğunda ve 3 kare yüksekliğindedir, bu yüzden 80 cm × 60 cm'lik bir dikdörtgene sığar.
:::

::: solution exr:nets-tank
Taban $2 \times 1.5 = 3\ \text{m}^2$'dir. İki uzun yan yüz $2 \times 2 \times 1 = 4\ \text{m}^2$, iki kısa yan yüz $2 \times 1.5 \times 1 = 3\ \text{m}^2$'dir. Kapak olmadığı için Eren $3 + 4 + 3 = 10\ \text{m}^2$ boyar.
:::

::: solution exr:nets-l-cubes
Dört küpün $4 \times 6 = 24$ karesi vardır. Küpler 3 yerde birbirine değer ve her yer 2 kareyi gizler. Dışta $24 - 6 = 18$ kare vardır, bu yüzden yüzey alanı $18\ \text{cm}^2$'dir.
:::

::: solution exr:nets-double
Küçük küpün yüzey alanı $6 \times 2 \times 2 = 24\ \text{cm}^2$, büyük küpün yüzey alanı $6 \times 4 \times 4 = 96\ \text{cm}^2$'dir. Bu, 4 katıdır. Büyük küpün her yüzünün uzunluğu da genişliği de 2 katıdır, bu yüzden alanı $2 \times 2 = 4$ katıdır. Altı yüzün hepsi aynı biçimde büyür.
:::

::: hint exr:nets-24
Kutuları kenarlarına göre sıralayın: 1 × 1 × 24, 1 × 2 × 12 ve devamı. Üç kenarın çarpımı 24 olmalıdır.
:::

::: solution exr:nets-24
Kutular 1 × 1 × 24 ($98\ \text{cm}^2$), 1 × 2 × 12 ($76\ \text{cm}^2$) ve 1 × 3 × 8 ($70\ \text{cm}^2$) boyutundadır. Diğerleri 1 × 4 × 6 ($68\ \text{cm}^2$), 2 × 2 × 6 ($56\ \text{cm}^2$) ve 2 × 3 × 4 ($52\ \text{cm}^2$) boyutundadır. En küçük yüzey alanı 2 × 3 × 4 boyutlu kutudadır, en büyüğü ise 1 × 1 × 24 boyutlu sıradadır.
:::

::: hint exr:nets-painted-4
@ex:nets-painted örneğindeki gibi büyük küpün köşelerine, ayrıtlarına, yüzlerine ve içine bakın. Her ayrıtın ortasında artık 2 küçük küp vardır.
:::

::: solution exr:nets-painted-4
Köşelerdeki 8 küpün 3 yüzü boyalıdır. 12 ayrıtın her birinin ortasında 2 küp vardır ve bunların 2 yüzü boyalıdır: $12 \times 2 = 24$. 6 yüzün her birinin ortasında $2 \times 2 = 4$ küp vardır ve bunların 1 yüzü boyalıdır: $6 \times 4 = 24$. İçeride hiç boyası olmayan, $2 \times 2 \times 2 = 8$ küpten oluşan bir küp vardır. Kontrol: $8 + 24 + 24 + 8 = 64$.
:::

::: hint exr:nets-seven-cuts
Küpün her ayrıtı ya kesilir ya da açınımda bir birleşim olarak kalır. Altı karelik bir açınımda kaç birleşim vardır?
:::

::: solution exr:nets-seven-cuts
Açınımın karelerini birer birer masaya koyun. Her yeni kare, masadaki karelere bir kenar boyunca birleşir. İki kenar boyunca birleşseydi kareler bir döngü oluştururdu ve yalnızca altı karede döngü, bir nokta çevresinde dört kare demektir. @prop:nets-not-net uyarınca bu bir açınımda olamaz. Bu yüzden ilk kareden sonraki 5 kare 5 birleşim verir. Küpün diğer $12 - 5 = 7$ ayrıtının her biri kesilmelidir.
:::
