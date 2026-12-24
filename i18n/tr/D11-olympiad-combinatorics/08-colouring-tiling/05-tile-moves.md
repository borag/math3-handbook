---
title: Hareketler için boyamalar
source: content/D11-olympiad-combinatorics/08-colouring-tiling/05-tile-moves.md
source_hash: "c47ec93f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir boyama, hareket eden bir taşı da izler. Her hamle renkleri bilinen bir biçimde değiştiriyorsa, renkler Bölüm 2 anlamında sürecin bir değişmezini verir. Bu kısımda boyamaları bir solitaire oyunu için ve at için kullanıyoruz.

## IMO 1993 solitaire oyunu

1993'te İstanbul'da düzenlenen 34. Uluslararası Matematik Olimpiyatı'nın 3. problemi, sonsuz bir satranç tahtasında oynanan bir oyundur [@imo1993]. Başlangıçta $n^2$ taş, $n \times n$ boyutlu bir hücre bloğunu doldurur ve her hücrede bir taş bulunur. Bir hamle bir sıçramadır: bir taş, bir satırda ya da bir sütunda komşu bir taşın üzerinden, hemen ardındaki boş hücreye sıçrar. Üzerinden sıçranan taş kaldırılır. Hangi $n$ değerleri için oyun tahtada tek bir taşla bitebilir?

::: proposition prop:tile-solitaire (IMO 1993, Problem 3)
Oyun, tahtada tek bir taşla ancak ve ancak $n$ sayısı 3'e bölünmüyorsa bitebilir.
:::

İspat iki parçadan oluşur: bir boyama, 3'e bölünen $n$ değerlerinin işe yaramadığını gösterir; bir yapı ise öteki $n$ değerlerinin işe yaradığını gösterir.

::: proof
@fig:tile-solitaire içinde solda olduğu gibi, $(x, y)$ hücresini $(x + y) \bmod 3$ rengine boyayın. 0, 1 ve 2 renkli hücrelerdeki taş sayılarına $a_0$, $a_1$ ve $a_2$ diyelim. Bir sıçrama, bir satırın ya da bir sütunun ardışık üç hücresini kullanır. Bu hücrelerin $x + y$ toplamları ardışık üç tam sayıdır, bu yüzden üç hücre üç farklı renktedir. Sıçrama iki hücredeki taşları kaldırır ve üçüncü hücreye bir taş koyar. Böylece $a_0, a_1, a_2$ sayılarından ikisi 1 azalır, biri 1 artar. Üç sayının her biri paritesini değiştirir, bu yüzden $a_0 - a_1$ ve $a_1 - a_2$ farklarının pariteleri aynı kalır.

$n = 3m$ olsun. Bloğun her satırında ardışık $n$ hücre vardır ve her renkten $m$ hücre bulunur. Bu yüzden başlangıçta $a_0 = a_1 = a_2 = 3m^2$ olur ve $a_0 - a_1$ ile $a_1 - a_2$ çifttir. Geriye tek taş kaldığında sayılar bir sırayla 1, 0 ve 0 olur ve iki farktan en az biri tek sayıdır. Bu yüzden hiçbir sıçrama dizisi başlangıçtan tek bir taşa götürmez.

Şimdi $n$ sayısı 3'e bölünmesin. Yapı, üç sıçramadan oluşan ve @fig:tile-solitaire içinde sağda gösterilen bir hamle kullanır. Bir sütunda $(x, y)$, $(x, y - 1)$ ve $(x, y - 2)$ hücrelerinde üç taş, $(x - 1, y)$ hücresinde dördüncü bir taş bulunsun ve $(x + 1, y)$ hücresi boş olsun. $(x - 1, y)$ hücresindeki taş $(x + 1, y)$ hücresine sıçrar. $(x, y - 2)$ hücresindeki taş $(x, y)$ hücresine sıçrar. $(x + 1, y)$ hücresindeki taş $(x - 1, y)$ hücresine geri sıçrar. Sütundaki üç taş gitmiştir, dördüncü taş yerine dönmüştür ve başka hiçbir hücre değişmemiştir. Aynı hamle, tahtanın herhangi bir döndürülmesinden ya da yansıtılmasından sonra da işe yarar.

Bloğun sütunları 0'dan $w - 1$'e, satırları 0'dan $h - 1$'e kadar olsun; $w \ge 2$ ve $h \ge 4$ olsun ve $t = h - 1$ en üst satır olsun. En üstteki üç satırı boşaltırız. $x = w - 1, w - 2, \dots, 2$ için sırayla, yukarıdaki hamle $x$ sütununun $t$, $t - 1$, $t - 2$ satırlarındaki taşları kaldırır ve dördüncü taş $(x - 1, t)$ hücresindedir. $(x + 1, t)$ hücresi boştur, çünkü onun sütunu ya zaten boşaltılmıştır ya da bloğun dışındadır. En üstteki üç satırda, 0 ve 1 numaralı sütunlarda altı taş kalır. $(0, t - 3)$ hücresindeki taş bunları altı sıçramayla kaldırır: $(0, t)$ hücresinden $(2, t)$ hücresine, $(0, t - 1)$ hücresinden $(2, t - 1)$ hücresine, $(0, t - 3)$ hücresinden $(0, t - 1)$ hücresine, $(2, t)$ hücresinden $(2, t - 2)$ hücresine, $(2, t - 2)$ hücresinden $(0, t - 2)$ hücresine ve $(0, t - 1)$ hücresinden $(0, t - 3)$ hücresine. Bunlar, taşın $(0, t - 3)$ hücresine geri dönmesiyle ve bloğun $h - 3$ satıra inmesiyle biter.

$n \ge 5$ ile başlayın. $n \times n$ bloğunun en üstteki üç satırını, $w = n$ ve $h = n$ alarak boşaltın. Sonra şekli bir köşegene göre yansıtın ve sağdaki üç sütunu aynı biçimde boşaltın; yükseklik olarak $n$ sütun, genişlik olarak $n - 3 \ge 2$ satır alın. Geriye $(n - 3) \times (n - 3)$ boyutlu bir blok kalır. Kenar 1, 2 ya da 4 olana kadar tekrarlayın; 3, $n$ sayısını bölmediği için kenar hiçbir zaman 3 olmaz. Kenar 1 ise oyun bitmiştir. Kenar 2 ise, yani $(0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$ hücrelerinin bloğunda, $(0, 0)$ hücresinden $(2, 0)$ hücresine, $(0, 1)$ hücresinden $(2, 1)$ hücresine ve $(2, 1)$ hücresinden $(2, -1)$ hücresine sıçramalar tek bir taş bırakır. Kenar 4 ise, yani $0 \le x, y \le 3$ olan $(x, y)$ hücrelerinin bloğunda, aşağıdaki tablodaki on beş sıçrama $(3, 3)$ hücresinde tek bir taş bırakır.
:::

Kenarı 4 olan blok için bu on beş sıçramayı bir bilgisayar taraması buldu. Her girdi, sıçrayan taşın başladığı hücreyi ve indiği hücreyi verir; sıçramalar tablonun satırları boyunca sürer.

| Sıçramalar | 1. | 2. | 3. | 4. | 5. |
| --- | --- | --- | --- | --- | --- |
| 1-5 | $(0, 1) \to (0, -1)$ | $(0, 2) \to (0, 4)$ | $(1, 1) \to (1, -1)$ | $(0, -1) \to (2, -1)$ | $(1, 2) \to (1, 4)$ |
| 6-10 | $(0, 4) \to (2, 4)$ | $(2, 0) \to (4, 0)$ | $(3, 2) \to (3, 0)$ | $(3, 3) \to (1, 3)$ | $(2, 1) \to (2, 3)$ |
| 11-15 | $(2, 4) \to (2, 2)$ | $(4, 0) \to (2, 0)$ | $(2, -1) \to (2, 1)$ | $(2, 1) \to (2, 3)$ | $(1, 3) \to (3, 3)$ |

::: figure fig:tile-solitaire {fig=d11-tile-solitaire}
IMO 1993 solitaire oyunu. Solda: her hücrenin $(x + y) \bmod 3$ rengiyle $6 \times 6$ boyutlu blok; her renkten 12 hücre var. Sağa doğru bir sıçrama, 0, 1 ve 2 renklerinde 11, 11 ve 13 taş bırakır ve üç paritenin hepsi değişir. Sağda: üç sıçrama, bir sütundaki üç taşı, başladığı yerde biten dördüncü bir taşın yardımıyla kaldırır.
:::

@fig:tile-solitaire şeklini çizen program, 3'e bölünmeyen her $n \le 20$ için yapının tamamını uygular, her sıçramanın geçerli olduğunu kontrol eder ve geriye bir taşın kaldığını kontrol eder. İspatın boyama kısmı, iki renk yerine üç renkle yapılan, Bölüm 2'deki olağan parite argümanıdır. Çoğu zaman olduğu gibi işin büyük kısmı yapıdır: değişmez hangi $n$ değerlerinin işe yaramayacağını söyler ve ötekilerin işe yaradığını ancak bir yapı gösterir.

## Dört satırlı bir tahtada at

At, bir yönde iki hücre, öteki yönde bir hücre gider. Bir tahtanın kapalı at turu, her hücreyi at hamleleriyle bir kez ziyaret eder ve bir hamle daha yaparak başladığı yere döner. Satranç tahtası boyamasında bir at hamlesi $x + y$ değerini 1 ya da 3 değiştirir, bu yüzden rengi hep değiştirir. Dolayısıyla bir boyama tek bir koşul verir. Sonraki ispat iki boyamayı birlikte kullanır.

::: proposition prop:tile-knight (Dört satırda kapalı tur yoktur)
Hiçbir $n \ge 1$ için $4 \times n$ boyutlu tahtanın kapalı bir at turu yoktur.
:::

::: proof
Kapalı bir turun var olduğunu varsayın. 0 ve 3 numaralı satırların hücrelerine dış hücre, 1 ve 2 numaralı satırların hücrelerine iç hücre deyin; @fig:tile-knight içinde sağda olduğu gibi. Dış satırdaki bir at 1 ya da 2 satır gider, bu yüzden bir iç satıra iner. Böylece turda her dış hücreyi bir iç hücre izler. Tur $2n$ dış ve $2n$ iç hücre ziyaret eder. $2n$ dış hücrenin her birini bir iç hücre izler ve farklı dış hücreleri farklı hücreler izler, bu yüzden izleyenler $2n$ iç hücrenin hepsidir. Demek ki hiçbir iç hücreyi başka bir iç hücre izlemez ve kapalı turda dış ve iç hücreler dönüşümlü olarak gelir.

Satranç tahtası renkleri de tur boyunca dönüşümlüdür. Dolayısıyla tur boyunca dış hücreler tam olarak tek bir rengin hücreleridir. Ama $n \ge 2$ olduğunda 0 numaralı satır her iki renkten hücre içerir; $n = 1$ için ise hiç at hamlesi yoktur. Bu çelişki önermeyi ispatlar.
:::

::: figure fig:tile-knight {fig=d11-tile-knight}
$4 \times 6$ boyutlu tahtanın iki boyaması. Solda: satranç tahtası boyaması; $(2, 1)$ hücresinden yapılan altı at hamlesinin hepsi rengi değiştirir. Sağda: 0 ve 3 numaralı dış satırlar gölgeli; $(1, 0)$ hücresinden yapılan üç at hamlesinin hepsi bir iç satırda biter.
:::

İki boyamadan hiçbiri, ötekisi olmadan önermeyi ispatlamaz: satranç tahtası boyaması her renkten $2n$ hücreli bir tura izin verir ve dış satırlar hücrelerin tam yarısını içerir. Çelişki, ikisinin karşılaştırılmasından doğar. İki boyama fikri @ex:tile-monomino içinde de görülmüştü.

::: check chk:tile-moves
1. Solitaire oyununun $4 \times 4$ boyutlu bloğunda $a_0$, $a_1$ ve $a_2$ değerlerini bulun. Bunlar sonda tek bir taşı engelliyor mu?
2. Kenarı 2 olan blok için sıçramaları uygulayın ve her sıçramadan sonra tahtayı çizin.
3. @prop:tile-knight ispatı, 0 ve 4 numaralı satırların dış satır olduğu beş satırlı bir tahta için neden işe yaramaz?
:::
