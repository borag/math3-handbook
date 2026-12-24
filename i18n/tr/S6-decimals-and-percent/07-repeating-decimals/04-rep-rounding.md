---
title: Bitmeyen bir ondalık gösterimi yuvarlamak
source: content/S6-decimals-and-percent/07-repeating-decimals/04-rep-rounding.md
source_hash: "c77bd042"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, 1 m uzunluğundaki kurdeleyi 3 eşit parçaya kesmek istiyor. Her parça $\frac{1}{3}$ m $= 0.\overline{3}$ m uzunluğundadır. Cetvelinde milimetreler var, ama $0.333\ldots$ m yok. Ne yapar?

## Ondalık gösterimi yuvarlayın

Gerçek şeyleri ölçerken ya da paylaştırırken devirli ondalık gösterimi yuvarlamak gerekir. Bölüm 3'te yuvarlamayı öğrendiniz. Yüzde birler basamağına yuvarlamak için noktadan sonraki üçüncü rakama bakın. Bu rakam 5 ya da daha büyükse yukarı yuvarlayın.

Kim yüzde birler basamağına yuvarlıyor: $0.333\ldots$ m $\approx 0.33$ m, yani 33 cm. 33 cm'lik üç parça 99 cm tutar ve 1 cm kurdele artar. Bir kurdele için 1 cm küçük bir miktardır, bu yüzden Kim 33 cm'den memnundur.

::: example ex:rep-round-two-thirds (Üçte ikiyi yuvarlayın)
$\frac{2}{3} = 0.666\ldots$ sayısını yüzde birler basamağına yuvarlayın. Üçüncü rakam 6'dır, yani 5 ya da daha büyüktür, bu yüzden yukarı yuvarlayın: $\frac{2}{3} \approx 0.67$. Onda birler basamağına yuvarlarsak ikinci rakam 6 olduğundan $\frac{2}{3} \approx 0.7$ olur.
:::

::: example ex:rep-share-ten (10 m'yi paylaştırın)
Üç çocuk 10 m ipi paylaşıyor. Her biri $10 \div 3 = 3.333\ldots$ m $= 3.\overline{3}$ m alır. En yakın santimetreye yuvarlarsak bu 3.33 m eder. 3.33 m'lik üç parça 9.99 m tutar ve 0.01 m artar.
:::

## Hesap makinesi ne gösterir

Hesap makinesi de yuvarlar. Ekranında yalnızca birkaç rakama yer vardır. @fig:rep-calculator içindeki resme bakın.

::: figure fig:rep-calculator {fig=s6-rep-calculator width=1}
8 rakamlık yeri olan iki hesap makinesi ekranı. $1 \div 3$ için ekran 0.3333333 gösterir. $2 \div 3$ için 0.6666667 gösterir.
:::

$1 \div 3$ için hesap makinesi yedinci 3'ten sonraki rakamları keser. $2 \div 3$ için son rakamı yukarı yuvarlayarak 7 yapar. İki ekran da kesin değeri göstermez. Ekran rakamlarla dolduğunda şunu düşünün: bu bir devirli ondalık gösterim mi? Emin olmak için bu bölümdeki testi kesre uygulayın.

::: pitfall pit:rep-round-then-multiply (Yuvarlanmış sayı kesin değildir)
Eren, $\frac{1}{3}$ sayısını 0.33 diye yuvarlıyor. Sonra 3 ile çarpıp $0.33 \times 3 = 0.99$ buluyor. Oysa $\frac{1}{3} \times 3 = 1$ eder. Yuvarlanmış 0.33 sayısı $\frac{1}{3}$'den biraz küçüktür, bu yüzden çarpımı da 1'den biraz küçüktür. Hesap yaparken $\frac{1}{3}$ kesrini mümkün olduğunca uzun süre koruyun ve yalnızca en sonda yuvarlayın.
:::

## Oyun: Biter mi, devreder mi?

İki oyunculu bir oyun. 16 kart hazırlayın. Her karta, paydası 2 ile 50 arasında olan bir kesir yazın. @fig:rep-game-cards sekiz kartı gösteriyor.

::: figure fig:rep-game-cards {fig=s6-rep-game-cards width=1}
Oyun için sekiz kesir kartı. Boyalı kartlardaki ondalık gösterimler devreder. Beyaz kartlardaki ondalık gösterimler biter.
:::

1. Kartları yüzü aşağı bakacak biçimde bir deste yapın.
2. Sıra size geldiğinde bir kart çekin. “Biter” ya da “devreder” deyin. Sonra gerekçenizi paydaya uygulanan testle verin. Önce kesri en sade biçime getirmeyi unutmayın.
3. Arkadaşınız bir yazılı bölmeyle ya da hesap makinesiyle kontrol eder.
4. Doğru sözcüğü doğru gerekçeyle söylerseniz 1 puan alırsınız. Ondalık gösterim bitiyorsa ve onu yazarsanız 1 puan daha alırsınız.
5. Her oyuncu 8 tur oynadıktan sonra daha çok puanı olan kazanır.

Oyunu zorlaştırmak için “devreder” diyen oyuncu, ondalık gösterimi çizgiyle de yazsın.

::: check chk:rep-rounding
1. $\frac{1}{6} = 0.1\overline{6}$ sayısını yüzde birler basamağına yuvarlayın.
2. Kim, $\frac{2}{3} \times 3 = 0.67 \times 3 = 2.01$ diyor. Hatası nedir? Kesin cevap kaçtır?
3. Biter mi, devreder mi? $\frac{7}{8}$, $\frac{4}{9}$, $\frac{9}{12}$.
:::
