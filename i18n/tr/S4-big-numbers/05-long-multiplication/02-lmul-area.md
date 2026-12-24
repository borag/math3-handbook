---
title: İki basamaklı iki sayı
source: content/S4-big-numbers/05-long-multiplication/02-lmul-area.md
source_hash: "911c19be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi iki sayı da iki basamaklı. Kim, kareli kâğıda 24'e 15 karelik bir dikdörtgen çiziyor. İçinde kaç kare var? Cevap $24 \times 15$, ama 15 çarpım tablolarında yok. Bu yüzden Kim dikdörtgeni sayması kolay parçalara ayırıyor.

## Dikdörtgeni dört parçaya ayırma

Kim, 24 karelik kenarı 20 ve 4 diye, 15 karelik kenarı da 10 ve 5 diye ayırıyor. Kesme çizgilerini karelerin çizgileri boyunca çiziyor, @fig:s4-lmul-rect içindeki resimde olduğu gibi. Artık dikdörtgenin dört parçası var ve her parça kolay.

::: figure fig:s4-lmul-rect {fig=s4-lmul-rect width=0.85}
24'e 15 karelik bir dikdörtgen. Yatay olarak 20 kareden sonra, aşağı doğru 10 kareden sonra kesilmiş. Dört parçada 200, 40, 100 ve 20 kare var.
:::

- Büyük parça 20'ye 10. İçinde $20 \times 10 = 200$ kare var.
- Sağdaki parça 4'e 10. İçinde $4 \times 10 = 40$ kare var.
- Alttaki parça 20'ye 5. İçinde $20 \times 5 = 100$ kare var.
- Küçük parça 4'e 5. İçinde $4 \times 5 = 20$ kare var.

Dikdörtgenin her karesi bir parçanın içindedir ve yalnızca bir parçanın içindedir. Bu yüzden $24 \times 15 = 200 + 40 + 100 + 20 = 360$.

200, 40, 100 ve 20 sayılarının her biri bir **kısmi çarpım**dır: birinci sayının bir parçasıyla ikinci sayının bir parçasının çarpımı. Bütün çarpım, kısmi çarpımların toplamıdır.

$20 \times 10$'u bulmak için Bölüm 4'ü kullanın: 2 onluk çarpı 1 onluk 2 yüzlüktür. Aynı biçimde $40 \times 20 = 800$, çünkü $4 \times 2 = 8$ ve onluk çarpı onluk yüzlük verir.

## Kareleri çizmeden ızgara yapma

Her kareyi çizmenize gerek yok. Dört parçalı bir ızgara yeterlidir ve parçaların büyüklüğünün doğru olması gerekmez. $46 \times 25$ için 46'yı 40 ve 6 diye, 25'i 20 ve 5 diye ayırın. Her kısmi çarpımı kendi parçasına yazın, @fig:s4-lmul-four-parts içindeki resimde olduğu gibi.

::: figure fig:s4-lmul-four-parts {fig=s4-lmul-four-parts width=0.85}
$46 \times 25$ için ızgara. Parçalar gerçek büyüklüklerinde çizilmemiştir. Dört kısmi çarpım 800, 120, 200 ve 30'dur ve toplamları 1150'dir.
:::

Böylece $46 \times 25 = 800 + 120 + 200 + 30 = 1150$. Bu, salonun zeminindeki karo sayısıdır ve Kim'in cevabı doğruydu.

::: proposition prop:lmul-four-parts (Dört kısmi çarpım)
İki basamaklı iki sayıyı çarpmak için her sayıyı onluklarına ve birliklerine ayırın. Birinci sayının her parçasını ikinci sayının her parçasıyla çarpın. Bu, dört kısmi çarpım verir. Çarpım, bunların toplamıdır.
:::

::: proof (Neden işe yarar)
Çarpımı karelerden oluşan bir dikdörtgen olarak düşünün, @fig:s4-lmul-rect içindeki gibi. İki kesme çizgisi karelerin çizgileri boyunca gider, bu yüzden dört küçük dikdörtgen oluşur. Her küçük dikdörtgendeki kare sayısı bir kısmi çarpımdır. Büyük dikdörtgenin her karesi bir küçük dikdörtgenin içindedir ve yalnızca birinin içindedir. Bu yüzden dört kısmi çarpımın toplamı, bütün karelerin sayısıdır.
:::

::: example ex:lmul-32x13 (Sandalye sıraları)
Bir salonda her sırada 32 sandalye olan 13 sıra var. Kaç sandalye var? 32'yi 30 ve 2 diye, 13'ü 10 ve 3 diye ayırın. Kısmi çarpımlar $30 \times 10 = 300$, $2 \times 10 = 20$, $30 \times 3 = 90$ ve $2 \times 3 = 6$'dır. Böylece $32 \times 13 = 300 + 20 + 90 + 6 = 416$ sandalye vardır.
:::

::: example ex:lmul-add-rows (Satır satır toplama)
Kısmi çarpımları istediğiniz sırayla toplayabilirsiniz. Çoğu zaman önce ızgaranın her satırındaki iki parçayı toplamak işe yarar. @fig:s4-lmul-four-parts içindeki resimde üst satırda $800 + 120 = 920$ var, bu da $46 \times 20$'dir. Alt satırda $200 + 30 = 230$ var, bu da $46 \times 5$'tir. Sonra $920 + 230 = 1150$. Bu iki satırı aklınızda tutun. Sonraki kısım bunları alt alta yazar.
:::

::: pitfall pit:lmul-two-parts (İki parça değil, dört parça)
Canan $24 \times 15$'i şöyle buluyor: “$20 \times 10 = 200$ ve $4 \times 5 = 20$, yani cevap 220.” Onluklarla onlukları, birliklerle birlikleri çarptı. Ama @fig:s4-lmul-rect içindeki resme bakın: yalnızca büyük parçayı ve küçük parçayı saydı. Diğer iki parça, 40 ve 100, eksik. Onlarla birlikte cevap 360 olur.
:::

::: check chk:lmul-area
1. $23 \times 16$ için bir ızgara çizin. Dört kısmi çarpımı yazın ve çarpımı bulun.
2. $35 \times 12$'yi bir ızgarayla bulun.
3. Canan $31 \times 22 = 600 + 2 = 602$ yazıyor. Hangi kısmi çarpımları unuttu? Doğru cevabı bulun.
:::
