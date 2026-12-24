---
title: Basamaklı şekiller
source: content/S7-shapes-area-and-volume/05-perimeter/03-perim-l-shapes.md
source_hash: "8ec12a1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok oda ve bahçenin, L harfi gibi bir basamağı vardır. Kenarları yatay ya da düşey gider. Bir plan çoğu zaman kenarların bir kısmını verir, hepsini vermez. Burada eksik kenarları, sonra da çevre uzunluğunu bulacaksınız.

## L şeklinin eksik kenarları

Okulun L biçiminde ikinci bir bahçesi var. @fig:perim-l-shape içindeki (a) resmine bakın. Plan dört kenarı veriyor: alt kenar 10 m, sol kenar 7 m, üst kenar 4 m ve sağ kenar 3 m. Basamağın iki kenarı eksik.

::: figure fig:perim-l-shape {fig=s7-perim-l-shape width=0.85}
L biçiminde bir bahçe. (a) Alt kenar 10 m, sol kenar 7 m, üst kenar 4 m ve sağ kenar 3 m. Basamağın iki kenarında soru işareti var. (b) Üstte yatay giden kenarlar, 4 m ve 6 m, kalın çizilmiştir: birlikte alt kenar kadar uzundurlar. Sağda yukarı giden kenarlar, 3 m ve 4 m, de kalın çizilmiştir: birlikte sol kenar kadar uzundurlar.
:::

Yatay giden kenarlara bakın. Alt kenar bütün bahçe boyunca gider, 10 m. Üstte iki kenar yatay gider: 4 m'lik üst kenar ve basamağın kenarı. Birlikte onlar da bütün bahçe boyunca gider. Demek ki basamağın kenarı $10 - 4 = 6$ m'dir.

Şimdi yukarı giden kenarlara bakın. Sol kenar bütün bahçe boyunca yukarı gider, 7 m. Sağda iki kenar yukarı gider: 3 m'lik sağ kenar ve basamağın kenarı. Birlikte onlar da bütün bahçe boyunca yukarı gider. Demek ki basamağın kenarı $7 - 3 = 4$ m'dir.

::: example ex:perim-l-garden (L biçimli bahçe)
Artık altı kenarın hepsi biliniyor: 10 m, 3 m, 6 m, 4 m, 4 m ve 7 m. Çevresinde dolaşın ve toplayın: $10 + 3 + 6 + 4 + 4 + 7 = 34$ m. L biçimli bahçenin çevresindeki çit 34 m uzunluğundadır.
:::

::: pitfall pit:perim-wrong-side (Doğru kenarları çıkarın)
Canan, basamağın yatay kenarını $7 - 4 = 3$ m diye buluyor. Ama 7 m yukarı giden sol kenardır, basamak kenarı ise yatay gider. Bir kenarı yalnızca aynı yönde giden kenarlarla karşılaştırın: yatay kenarları yatay kenarlarla, düşey kenarları düşey kenarlarla. @fig:perim-l-shape içindeki (b) resminde olduğu gibi onları iki renge boyayın.
:::

## Merdiven hilesi

@fig:perim-l-shape içindeki (b) resmine yeniden bakın. Üstteki kalın kenarların toplamı 10 m'dir, yani alt kenar kadar. Sağdaki kalın kenarların toplamı 7 m'dir, yani sol kenar kadar. Bu yüzden L biçimli bahçenin çevre uzunluğu $2 \times (10 + 7) = 34$ m'dir. Bu, 10 m'ye 7 m'lik bir dikdörtgenin çevre uzunluğudur. Eksik kenarlara hiç gerek kalmadı!

Bu, bir merdivenin yaptığı gibi soldan sağa doğru inen basamaklı her şekilde işe yarar. @fig:perim-push üç basamaklı bir şekli gösteriyor.

::: figure fig:perim-push {fig=s7-perim-push width=0.85}
(a) Sağ üst köşesinde üç basamak bulunan ve 6 cm'ye 5 cm'lik kesikli çizgili bir dikdörtgenin içinde duran şekil. Oklar, yatay her kenarı yukarıya, düşey her kenarı sağa doğru iter. (b) İtilen kenarlar 6 cm'ye 5 cm'lik dikdörtgenin tamamını oluşturur.
:::

::: proposition prop:perim-staircase (Merdiven hilesi)
Bir dikdörtgen alın ve bir köşesinden basamaklar kesin, öyle ki basamakların kenarları yatay ya da düşey gitsin. O zaman geriye kalan şeklin çevre uzunluğu dikdörtgeninkiyle aynıdır.
:::

::: proof (Neden işe yarar)
@fig:perim-push içindeki (a) resmine bakın. Üstte yatay giden her kenarı dümdüz yukarı, dikdörtgenin üst kenarına doğru itin. Her biri uzunluğunu korur. İtilen kenarlar üst üste binmez ve birlikte dikdörtgenin üst kenarının tamamını kaplar, çünkü her basamak bir öncekinin bittiği yerde başlar. Aynı biçimde, sağda yukarı giden her kenarı dümdüz sağa doğru itin. Birlikte dikdörtgenin sağ kenarının tamamını kaplarlar. Alt kenar ve sol kenar yerinden oynamaz. Böylece şeklin kenarları, itildikten sonra tam olarak dikdörtgenin dört kenarıdır. İtmek bir uzunluğu değiştirmez, bu yüzden şeklin çevre uzunluğu dikdörtgeninkine eşittir.
:::

::: example ex:perim-stairs (Üç basamaklı bir şekil)
@fig:perim-push içindeki şekil, basamakları bir köşede olmak üzere 6 cm'ye 5 cm'lik bir dikdörtgenin içine sığar. @prop:perim-staircase gereğince çevre uzunluğu $2 \times (6 + 5) = 22$ cm'dir. Sekiz kenarı toplayarak kontrol edebilirsiniz: $6 + 2 + 2 + 1 + 1 + 2 + 3 + 5 = 22$ cm.
:::

## Bir kenarın ortasından kesmek

Merdiven hilesi için basamakların bir köşede olması gerekir. Bir kenarın ortasından bir parça keserseniz çevre uzunluğu artar. @fig:perim-notch, 6 cm'ye 4 cm'lik iki kart gösteriyor. Her karttan 2 cm'lik bir kare kesilmiştir.

::: figure fig:perim-notch {fig=s7-perim-notch width=0.75}
Her biri 6 cm'ye 4 cm olan ve 2 cm'lik bir karesi kesilmiş iki kart. (a) Kare bir köşeden çıkmıştır. (b) Kare üst kenarın ortasından çıkmıştır. Boşluğun iki kalın kenarı yenidir.
:::

::: example ex:perim-two-cuts (Köşeden kesik ve ortadan kesik)
@fig:perim-notch içindeki (a) resminde kare bir köşeden çıkmıştır. Bu, tek basamaklı bir şekildir, bu yüzden çevre uzunluğu hâlâ $2 \times (6 + 4) = 20$ cm'dir. @fig:perim-notch içindeki (b) resminde kare üstün ortasından çıkmıştır. Üst kenar yine üç parçada 6 cm yatay gider: 2 cm, boşluğun tabanında 2 cm ve 2 cm. Ama yol artık boşluğun içine iner ve oradan yeniden çıkar. 2 cm'lik bu iki kenar yenidir. Böylece çevre uzunluğu $20 + 2 + 2 = 24$ cm'dir.
:::

::: pitfall pit:perim-notch (Basamaklı her şekil değil)
Kim, merdiven hilesini köşeleri dik olan her şekil için kullanıyor. Ama bir kenarın ortasındaki boşluk yolun içeri girip yeniden çıkmasına yol açar ve hile bu fazladan kenarları kaçırır. Bu yüzden önce şekli kontrol edin. Bir kalemi şeklin üzerinden herhangi bir yükseklikte yatay, herhangi bir yerde düşey tutun. Kalem şekli her zaman tek parçada kesiyorsa basamaklar dikdörtgenin köşelerindedir ve ispattaki itme her köşede işler. @fig:perim-notch içindeki (b) resminde, üste yakın tutulan yatay bir kalem kartı iki parçada keser, bu yüzden bütün kenarları toplayın.
:::

::: check chk:perim-l-shapes
1. Bir L şeklinin alt kenarı 12 m, sol kenarı 8 m, üst kenarı 5 m ve sağ kenarı 3 m. İki eksik kenarı ve çevre uzunluğunu bulun.
2. Bir şeklin basamakları bir köşededir ve 9 cm'ye 4 cm'lik bir dikdörtgenin içine sığar. Çevre uzunluğu kaçtır?
3. 10 cm'ye 6 cm'lik bir kartın alt kenarının ortasından 3 cm'lik bir kare kesiliyor, öyle ki boşluk karta 3 cm girsin. Kartın çevre uzunluğu şimdi kaçtır?
:::
