---
title: Dairedeki kareleri saymak
source: content/S7-shapes-area-and-volume/09-area-of-a-circle/01-disc-counting.md
source_hash: "814a4c5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alan bulmanın en eski yolu kareleri saymaktır. Daire, dikdörtgenden daha zordur, çünkü kenarı birçok kareyi parçalara böler.

## Kareleri sayın

@fig:disc-grid içindeki gibi, 1 cm'lik karelerin üzerine yarıçapı 5 cm olan bir daire çizin. Pergelin ucunu bir karenin köşesine koyun. O zaman bazı kareler tamamen dairenin içinde kalır, bazı kareleri ise dairenin kenarı keser.

::: figure fig:disc-grid {fig=s7-disc-grid width=0.6}
1 cm'lik karelerin üzerinde yarıçapı 5 cm olan bir daire. İçeride 60 tam kare, yarıdan fazlası içeride olan 20 kesilmiş kare ve yarıdan azı içeride olan 8 kesilmiş kare var.
:::

Önce koyu kareleri sayın. Bunlar tamamen dairenin içinde kalan karelerdir. Bunlardan 60 tane vardır, dairenin her çeyreğinde 15 tane. Demek ki dairenin alanı $60\ \text{cm}^2$'den fazladır.

Şimdi kenarın kestiği kareleri sayın. Bunlardan 28 tane vardır, her çeyrekte 7 tane. Hepsini toplarsanız $60 + 28 = 88$ elde edersiniz. Daire bu kesilmiş karelerin hepsini kaplamaz, bu yüzden alanı $88\ \text{cm}^2$'den azdır.

Alan 60 ile 88 santimetrekare arasındadır. Daha yakına gitmek için her kesilmiş kareye bakın. Karenin yarıdan fazlası dairenin içindeyse onu tam kare sayın. Yarıdan azı içindeyse saymayın. @fig:disc-grid içinde yarıdan fazlası içeride olan 20 kesilmiş kare vardır ve bunlar açık renklidir. Alan yaklaşık $60 + 20 = 80\ \text{cm}^2$ olur.

::: example ex:disc-count-quarter (Bir çeyreği sayın)
Dairenin tamamını saymanız gerekmez. Dairenin merkezinden geçen ve kare çizgilerinin üzerinde olan iki simetri doğrusu vardır, bu yüzden dört çeyreği birbirinin aynısıdır. Bir çeyreği sayın ve 4 ile çarpın. @fig:disc-grid içindeki sağ üst çeyrekte 15 tam kare ve 5 açık renkli kare vardır. Bu yine $4 \times (15 + 5) = 80$ kare verir.
:::

Saydığımız her karenin küçük bir parçası dairenin dışında olabilir, saymadığımız her karenin de küçük bir parçası içinde olabilir. Bu yüzden 80 yalnızca bir tahmindir.

## Daireyi iki karenin arasına alın

@fig:disc-bounds içindeki gibi, dairenin içine bir kare, çevresine de bir kare koyun. Dairenin alanı iki karenin alanı arasındadır.

::: figure fig:disc-bounds {fig=s7-disc-bounds width=0.65}
(a) Yarıçapı 5 cm olan bir dairenin içindeki kare. Karenin dört köşesi çember üzerindedir. Kesikli çizgiler onu 4 üçgene böler. (b) Aynı dairenin çevresindeki kare.
:::

Dıştaki karenin kenarları çap kadar uzundur: $2 \times 5 = 10$ cm. Alanı $10 \times 10 = 100\ \text{cm}^2$'dir. İçteki kare dönmüş durumdadır, bu yüzden alanını bulmak daha zordur. Ama kesikli çizgiler onu 4 üçgene böler. Her üçgenin tabanı 5 cm, yüksekliği 5 cm olduğundan alanı $5 \times 5 \div 2 = 12.5\ \text{cm}^2$'dir (Bölüm 7). 4 üçgen $4 \times 12.5 = 50\ \text{cm}^2$ eder. Demek ki dairenin alanı 50 ile 100 santimetrekare arasındadır. Sayarak bulduğumuz 80 de bu ikisinin arasındadır.

Aynı şey her daire için işe yarar. Kenarı yarıçap kadar olan kareye yarıçap karesi deriz. Alanı $r \times r$'dir.

::: proposition prop:disc-trap (İki karenin arasındaki daire)
Yarıçapı $r$ olan bir dairenin alanı 2 yarıçap karesinden fazla, 4 yarıçap karesinden azdır:
$$2 \times r \times r < \text{dairenin alanı} < 4 \times r \times r.$$
:::

::: proof (Neden işe yarar)
Birbirine dik iki çap çizin. Bunların dört ucu çember üzerindedir ve dairenin içindeki bir karenin köşeleridir. Çaplar bu kareyi 4 üçgene böler. İki çap dik kesiştiği için her üçgenin tabanı $r$, yüksekliği $r$'dir. Bu yüzden her üçgenin alanı $r \times r \div 2$'dir ve içteki karenin alanı $4 \times r \times r \div 2 = 2 \times r \times r$ olur. Daire bu kareyi ve daha fazlasını kaplar, bu yüzden alanı $2 \times r \times r$'den fazladır. Dıştaki karenin kenarları $2 \times r$ olduğundan alanı $2 \times r \times 2 \times r = 4 \times r \times r$'dir. Bu kare daireyi ve dört köşesini de kaplar, bu yüzden dairenin alanı $4 \times r \times r$'den azdır.
:::

## Kaç yarıçap karesi?

Dairenin çevresindeki kare, @fig:disc-radius-squares içindeki (a) resminde olduğu gibi 4 yarıçap karesinden oluşur. Daire çoğunu kaplar ama 4 köşeyi kaplamaz. Daire kaç yarıçap karesi kaplar?

::: figure fig:disc-radius-squares {fig=s7-disc-radius-squares width=0.85}
(a) Bir dairenin çevresindeki kare 4 yarıçap karesinden oluşur. Gri köşeler dairenin dışındadır. (b) Daire yaklaşık 3.14 yarıçap karesi kaplar: 3 tam kare ve dördüncüden ince bir şerit.
:::

Yarıçapı 5 cm olan daire için yarıçap karesi $5 \times 5 = 25\ \text{cm}^2$'dir. Sayım yaklaşık $80\ \text{cm}^2$ verdi ve $80 \div 25 = 3.2$'dir. Demek ki daire 3 yarıçap karesinden biraz fazlasını kaplar. Aynı karelerin üzerine daha büyük bir daire çizerseniz sayım daha da yaklaşır. Yarıçapı 10 cm olan bir daire, yarıdan fazlası kuralıyla 316 kare kaplar. Yarıçap karesi $100\ \text{cm}^2$'dir, bu yüzden daire yaklaşık $316 \div 100 = 3.16$ yarıçap karesi kaplar.

Bölüm 8'de çemberin uzunluğunun çapın $\pi$ katı olduğunu buldunuz ve $\pi$ yaklaşık 3.14'tür. Kısım 2'de buradaki sayının da aynı $\pi$ olduğunu göreceksiniz.

::: check chk:disc-count
1. 1 cm'lik karelerin üzerindeki bir daire 45 tam kare kaplıyor. 24 kesilmiş kare var ve bunların 12'sinin yarıdan fazlası içeride. Dairenin alanını tahmin edin.
2. Bir dairenin yarıçapı 4 cm. Alanı hangi iki alanın arasındadır?
3. Canan, yarıçapı 6 cm olan bir dairenin alanının $150\ \text{cm}^2$ olduğunu söylüyor. @prop:disc-trap ile Canan'ın yanıldığını gösterin.
:::
