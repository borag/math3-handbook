---
title: Toplamı 10 olan sayılar
source: content/S1-numbers-to-100/04-make-ten/03-pairs-that-make-ten.md
source_hash: "bb4d1241"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On özel bir sayıdır. On parmağımız var ve onluk çerçevenin on yeri var. Bu kitabın ilerleyen bölümlerinde, şeyleri çabuk saymak için onarlı gruplara ayıracağız. Bu yüzden onu iki parçaya ayırmanın bütün yollarını bilmek iyidir. Toplamları 10 olan iki sayı birbirini 10'a tamamlar. Bir sayının yanına 10 edecek kadar eklemeye **10'a tamamlama** denir.

@fig:ten-towers içindeki kulelere bakın. Her kulede 10 küp var. Koyu küpler bir parçadır, açık küpler öbür parçadır. Soldan sağa gidildikçe her kulede bir koyu küp eksilir ve bir açık küp artar.

::: figure fig:ten-towers {fig=s1-ten-towers width=0.75}
10 küpten oluşan on bir kule. Kulenin altındaki sayı koyu küplerini, üstündeki sayı açık küplerini gösterir.
:::

::: proposition prop:ten-pairs (Toplamı 10 olan sayılar)
Toplamı 10 olan sayılar 10 ve 0, 9 ve 1, 8 ve 2, 7 ve 3, 6 ve 4, 5 ve 5 ile bunların ters sıradaki hâlleridir. İki sayıyla 10'u oluşturmanın başka yolu yoktur.
:::

::: proof (Neden işe yarar)
@fig:ten-towers içinde koyu parça, 10'dan 0'a kadar her sayıyı bir kez alır. Her koyu küp sayısı için açık küpler kulenin geri kalanıdır, bu yüzden öbür parça için yalnızca bir sayı vardır. 5 ve 5'ten sağa doğru olan kuleler, soldaki kulelerle aynı çiftleri ters sırada gösterir.
:::

Onluk çerçeve toplamı 10 olan sayıları iyi gösterir. Bir onluk çerçeveye birkaç koyu pul koyun. Boş yerlerin sayısı onu 10'a tamamlar. @fig:ten-frame-pairs böyle beş çerçeve gösteriyor. Boş yerlere beyaz pullar konmuştur.

::: figure fig:ten-frame-pairs {fig=s1-ten-frame-pairs width=0.98}
Beş onluk çerçeve. Her çerçevede koyu pullar ile beyaz pullar birlikte 10 eder.
:::

::: example ex:partner-of-seven (7'nin eşi)
7 ile birlikte on eden sayı kaçtır? Bir onluk çerçeveye 7 pul koyun: dolu bir üst sıra ve 2 pul daha. Üç yer boş kalır. Demek ki 7 ve 3, 10 eder.
:::

## Oyun: On eden çiftler

İki oyunculu bir oyun. 0'dan 10'a kadar sayılarla on bir kart yapın, bir de 5 yazılı bir kart daha yapın. Böylece her kartın bir eşi olur. Her karta noktalar da çizin.

1. Kartları karıştırın ve @fig:memory-cards içindeki gibi yüzü aşağı olacak şekilde sıralar hâlinde koyun.
2. İki kart çevirin. Kartlar on ediyorsa onları alın ve yeniden oynayın.
3. Kartlar on etmiyorsa onları yüzü aşağı olacak şekilde geri koyun. Sıra diğer oyuncuya geçer.
4. Bütün kartlar bitince daha çok kartı olan oyuncu kazanır.

::: figure fig:memory-cards {fig=s1-memory-cards width=0.65}
“On eden çiftler” oyununda bir tur. Oyuncu 3 ve 7'yi çevirdi. On ediyorlar mı?
:::

::: check chk:pairs-that-make-ten
1. 6 ile birlikte on eden sayı kaçtır?
2. 1 ile birlikte on eden sayı kaçtır?
3. 4 ile 5'in toplamı 10 mudur?
:::
