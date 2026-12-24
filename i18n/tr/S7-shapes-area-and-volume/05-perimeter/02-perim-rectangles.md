---
title: Dikdörtgenler ve kareler
source: content/S7-shapes-area-and-volume/05-perimeter/02-perim-rectangles.md
source_hash: "3350abb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çevremizdeki birçok şekil dikdörtgendir: bir sayfa, bir kapı, bir masa, bir futbol sahası. Bir dikdörtgenin çevre uzunluğunu dört kenarını toplayarak bulabilirsiniz. Ama bir dikdörtgenin yalnızca iki farklı uzunluğu vardır, bu yüzden daha kısa bir yol var.

## Yarısı gidiş, yarısı dönüş

@fig:perim-half-way içindeki [[rectangle|dikdörtgene]] bakın. Bu dikdörtgen 8 cm uzunluğunda ve 5 cm genişliğindedir.

::: figure fig:perim-half-way {fig=s7-perim-half-way width=0.62}
Uzunluğu 8 cm, genişliği 5 cm olan bir dikdörtgen. Alt kenar ve sağ kenar kalındır: bir noktadan öbürüne giderler, 8 + 5 = 13 cm. Üst kenar ve sol kenar kesik çizgilidir: geri dönerler, onlar da 8 + 5 = 13 cm. İşaretler eşit kenar çiftlerini gösterir.
:::

Bir dikdörtgende karşılıklı kenarların uzunluğu aynıdır. Kâğıttan bir dikdörtgen kesin ve onu ikiye katlayın, öyle ki sol kenar sağ kenarın üstüne gelsin. İki kenar uç uca çakışır. Sonra öbür yöne katlayın, öyle ki üst kenar alt kenarın üstüne gelsin. Onlar da çakışır. Demek ki üst kenar alt kenar kadar, sol kenar da sağ kenar kadar uzundur.

Şimdi sol alt köşeden sağ üst köşeye yürüyün: alt kenar boyunca, sonra sağ kenar boyunca yukarı. Bu, çevrenin yarısıdır ve $8 + 5 = 13$ cm eder. Üst kenar boyunca ve sol kenar boyunca aşağı dönüş yolu da aynı iki uzunluktan oluşur, yani o da 13 cm'dir. Bütün yol $2 \times 13 = 26$ cm'dir.

::: proposition prop:perim-rectangle (Dikdörtgenin çevre uzunluğu)
Bir dikdörtgenin çevre uzunluğu, uzunluğu ile genişliğinin toplamının iki katıdır:

$$\text{çevre uzunluğu} = 2 \times (\text{uzunluk} + \text{genişlik}).$$
:::

::: proof (Neden işe yarar)
Karşılıklı kenarlar eşit olduğu için bir dikdörtgenin dört kenarı sırayla uzunluk, genişlik, yine uzunluk ve yine genişliktir. Bu yüzden çevre uzunluğu uzunluk + genişlik + uzunluk + genişliktir. İlk iki kenar uzunluk + genişliğin bir kopyasıdır, son iki kenar ikinci kopyasıdır. Uzunluk + genişliğin iki kopyası $2 \times (\text{uzunluk} + \text{genişlik})$ eder. @fig:perim-half-way içinde kalın yarı bir kopyadır, kesik çizgili yarı ikinci kopyadır.
:::

Kural “önce toplayın, sonra iki katını alın” der. Parantez, toplamayı önce yapmanızı söyler. İsterseniz önce her kenarın iki katını alıp sonuçları da toplayabilirsiniz: $2 \times 8 + 2 \times 5 = 16 + 10 = 26$ cm. İki yol da aynı çevre uzunluğunu verir, çünkü ikisi de her kenarı bir kez sayar.

::: example ex:perim-card (Bir kart)
Bir doğum günü kartı 15 cm uzunluğunda ve 10 cm genişliğindedir. Çevre uzunluğu $2 \times (15 + 10) = 2 \times 25 = 50$ cm'dir.
:::

::: pitfall pit:perim-no-brackets (İki kenarın da iki katını alın)
Eren, 8 cm'ye 5 cm olan dikdörtgenin çevre uzunluğunu bulmak istiyor. $2 \times 8 + 5 = 21$ cm yazıyor. Uzunluğun iki katını aldı ama genişliğin iki katını almadı, bu yüzden 5 cm'lik bir kenar eksik kaldı. Toplamın etrafına parantez koyun: $2 \times (8 + 5) = 26$ cm.
:::

## Kareler ve kenarları eşit öbür şekiller

[[square|Kare]], uzunluğu ile genişliği aynı olan bir dikdörtgendir. Bu yüzden karenin dört kenarı da eşittir ve çevre uzunluğu kenarın dört katıdır.

::: proposition prop:perim-square (Karenin çevre uzunluğu)
Bir karenin çevre uzunluğu kenarının dört katıdır: $\text{çevre uzunluğu} = 4 \times \text{kenar}$.
:::

::: proof (Neden işe yarar)
Kare, uzunluk = genişlik = kenar olan bir dikdörtgendir. @prop:perim-rectangle uyarınca çevre uzunluğu $2 \times (\text{kenar} + \text{kenar}) = 2 \times 2 \times \text{kenar} = 4 \times \text{kenar}$ olur.
:::

Aynı fikir, bütün kenarları eşit olan her şekil için geçerlidir. Bir [[regular-polygon|düzgün çokgenin]] bütün kenarları eşittir, bu yüzden çevre uzunluğu kenar sayısı çarpı bir kenarın uzunluğudur. @fig:perim-regular bunlardan üçünü gösteriyor.

::: figure fig:perim-regular {fig=s7-perim-regular width=0.9}
Bütün kenarları eşit olan üç şekil. Her kenarda bir işaret vardır, bu da kenarların aynı uzunlukta olduğunu gösterir. (a) Kenarları 7 cm olan bir kare. (b) Kenarları 5 cm olan bir eşkenar üçgen. (c) Kenarları 3 cm olan bir düzgün altıgen.
:::

::: example ex:perim-equal-sides (Kenarları sayın, sonra çarpın)
Karenin 7 cm'lik 4 kenarı vardır: $4 \times 7 = 28$ cm. Eşkenar üçgenin 5 cm'lik 3 kenarı vardır: $3 \times 5 = 15$ cm. Düzgün altıgenin 3 cm'lik 6 kenarı vardır: $6 \times 3 = 18$ cm.
:::

::: check chk:perim-rectangles
1. Uzunluğu 9 cm, genişliği 4 cm olan bir dikdörtgenin çevre uzunluğunu bulun.
2. Kenarları 12 m olan bir karenin çevre uzunluğunu bulun.
3. Kenarları 2.5 cm olan bir düzgün sekizgenin çevre uzunluğu kaçtır?
4. Kim, 6 m'ye 3 m olan bir dikdörtgenin çevre uzunluğunu $6 + 3 = 9$ m diye yazıyor. Neyi unuttu?
:::
