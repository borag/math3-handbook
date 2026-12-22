---
title: Yarım daireler, çeyrek daireler ve eğri kenarlı şekiller
source: content/S7-shapes-area-and-volume/08-around-a-circle/05-circum-parts-of-circles.md
source_hash: "c9fb9de1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok şeklin, bir çemberin parçası olan eğri bir kenarı vardır. Bir pencerenin tepesi yuvarlak olabilir, bir koşu pistinin iki ucu yuvarlaktır, bir kapı da açılırken çeyrek çember çizer. Bu kısımda böyle şekillerin çevre uzunluğunu bulacaksınız.

## Dairenin yarısı

Bir çap, daireyi iki eşit yarıma ayırır. Çapı düz kenar olan her yarıma **yarım daire** denir. Eğri kenarı çemberin uzunluğunun yarısıdır, yani uzunluğu $\pi \times d \div 2$'dir. Yarım dairenin çevre uzunluğu, eğri kenar ile düz kenarın toplamıdır. @fig:circum-half-quarter içindeki resme bakın.

::: figure fig:circum-half-quarter {fig=s7-circum-half-quarter width=0.9}
(a) Çapı 10 cm olan bir yarım daire. Eğri kenarı yaklaşık 15.7 cm'dir. (b) Yarıçapı 4 cm olan bir çeyrek daire. Eğri kenarı yaklaşık 6.28 cm'dir.
:::

::: example ex:circum-semicircle (Çapı 10 cm olan bir yarım daire)
@fig:circum-half-quarter içindeki (a) resminde tam çemberin uzunluğu yaklaşık $3.14 \times 10 = 31.4$ cm olurdu. Eğri kenar bunun yarısıdır: $31.4 \div 2 = 15.7$ cm. Düz kenar çaptır: 10 cm. Yani yarım dairenin çevre uzunluğu yaklaşık $15.7 + 10 = 25.7$ cm'dir.
:::

## Dairenin dörtte biri

Dik açı yapan iki yarıçap, daireden dörtte birlik bir parça keser. Çeyrek dairenin eğri kenarı çemberin uzunluğunun dörtte biridir. Düz kenarları iki yarıçaptır.

::: example ex:circum-quarter (Yarıçapı 4 cm olan bir çeyrek daire)
@fig:circum-half-quarter içindeki (b) resminde tam çemberin uzunluğu yaklaşık $2 \times 3.14 \times 4 = 25.12$ cm olurdu. Bunun dörtte biri $25.12 \div 4 = 6.28$ cm'dir. İki düz kenar $4 + 4 = 8$ cm eder. Yani çevre uzunluğu yaklaşık $6.28 + 8 = 14.28$ cm'dir.
:::

::: pitfall pit:circum-straight-edge (Düz kenarları unutmayın)
Çapı 10 cm olan bir yarım dairenin eğri kenarı 15.7 cm'dir. Ama “yarım dairenin çevre uzunluğu” şeklin etrafını tam dolanan uzunluğu sorar. Buna düz kenar da girer, bu yüzden cevap 25.7 cm'dir. Kenarı parmağınızla izleyin ve her parçayı yazın.
:::

## Düz ve eğri kenarlı şekiller

@fig:circum-window içindeki resme bakın. Bir pencere, eni 1 m ve yüksekliği 1.5 m olan bir dikdörtgendir ve tepesinde bir yarım daire vardır. Pencereyi tam dolanan çerçevenin uzunluğu ne kadardır?

::: figure fig:circum-window {fig=s7-circum-window width=0.45}
Tepesinde yarım daire olan, eni 1 m bir pencere. Çerçeve yaklaşık 5.57 m uzunluğundadır.
:::

Kenarı izleyin. İki yan kenar 1.5 m'dir, alt kenar 1 m'dir. Üst kısım, çapı 1 m olan bir yarım dairenin eğri kenarıdır, yani yaklaşık $3.14 \times 1 \div 2 = 1.57$ m'dir. Dikdörtgenin üst kenarı pencerenin içinde kalır, bu yüzden çerçevenin parçası değildir. Çerçeve yaklaşık $1.5 + 1.5 + 1 + 1.57 = 5.57$ m uzunluğundadır.

## Bir koşu pisti

Bir koşu pistinin iki düz kısmı ve iki yuvarlak ucu vardır. Her uç bir yarım dairedir, bu yüzden iki uç birlikte bir tam daire oluşturur. @fig:circum-track içindeki resme bakın. 1. kulvarda her düz kısım 85 m uzunluğundadır ve yuvarlak uçların çapı 70 m'dir.

::: figure fig:circum-track {fig=s7-circum-track width=0.85}
Düz kısımları 85 m olan bir pist. 1. kulvarın yuvarlak uçlarının çapı 70 m, 2. kulvarınki 72 m'dir. Kulvarlar gerçekte olduğundan daha geniş çizilmiştir. 2. kulvar, 1. kulvardan ileride başlar.
:::

1\. kulvarın bir turu yaklaşık $85 + 85 + 3.14 \times 70 = 170 + 219.8 = 389.8$ m'dir. 2. kulvar, 1. kulvarın dışındadır ve her yanda 1 m daha dışarıdadır. Yani yuvarlak uçlarının çapı $70 + 2 = 72$ m'dir ve bir turu yaklaşık $170 + 3.14 \times 72 = 170 + 226.08 = 396.08$ m'dir. Bu, 1. kulvardan $396.08 - 389.8 = 6.28$ m fazladır.

Bu yüzden bir yarışta 2. kulvardaki koşucu, 1. kulvardaki koşucudan yaklaşık 6.28 m ileride başlar. Dışa doğru her kulvar çapa 2 m, tura 6.28 m ekler.

## Birçok küçük yarım daire

@fig:circum-arcs içindeki resme bakın. A ile B arası 8 cm'dir. Kim, A'dan B'ye tek bir büyük yarım daire boyunca gider. Lan, AB'yi 2 eşit parçaya böler ve her birinin üzerine bir yarım daire çizer. Ben, AB'yi 4 eşit parçaya böler. Hangi çocuğun yolu en kısadır?

::: figure fig:circum-arcs {fig=s7-circum-arcs width=0.8}
A'dan B'ye, arası 8 cm olan üç yol: çapı 8 cm olan bir yarım daire, çapı 4 cm olan iki yarım daire ve çapı 2 cm olan dört yarım daire. Her yol yaklaşık 12.56 cm uzunluğundadır.
:::

Kim'in yolu yaklaşık $3.14 \times 8 \div 2 = 12.56$ cm'dir. Lan'ın yolu, çapı 4 cm olan iki yarım dairedir: $2 \times 3.14 \times 4 \div 2 = 12.56$ cm. Ben'in yolu, çapı 2 cm olan dört yarım dairedir: $4 \times 3.14 \times 2 \div 2 = 12.56$ cm. Üç yolun uzunluğu da aynıdır.

::: proposition prop:circum-equal-parts (Eşit parçalar üzerindeki yarım daireler)
Bir AB doğru parçasını eşit parçalara bölün ve her parçanın üzerine bir yarım daire çizin. Eğri kenarların uzunlukları toplamı, AB üzerindeki tek bir yarım dairenin uzunluğuna, yani $\pi \times AB \div 2$'ye eşittir.
:::

::: proof (Neden işe yarar)
$n$ eşit parça olsun. Her parçanın uzunluğu $AB \div n$'dir, bu yüzden her küçük yarım dairenin eğri kenarı $\pi \times (AB \div n) \div 2$'dir. Bunlardan $n$ tane vardır ve $n$ çarpı $AB \div n$, $AB$ eder. Böylece hepsi birlikte $\pi \times AB \div 2$ uzunluğundadır, yani büyük yarım daireyle aynıdır.
:::

::: check chk:circum-parts-of-circles
1. Çapı 20 cm olan bir yarım dairenin çevre uzunluğunu bulun.
2. Yarıçapı 2 cm olan bir çeyrek dairenin çevre uzunluğunu bulun.
3. Bir pistin düz kısımları 100 m, yuvarlak uçlarının çapı 60 m'dir. Bir tur kaç metredir?
4. A ile B arası 6 cm'dir. A'dan B'ye 3 eşit yarım daireden oluşan yolun uzunluğu ne kadardır?
:::
