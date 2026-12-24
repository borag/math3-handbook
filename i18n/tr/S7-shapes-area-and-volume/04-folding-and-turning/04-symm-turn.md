---
title: Dönme simetrisi
source: content/S7-shapes-area-and-volume/04-folding-and-turning/04-symm-turn.md
source_hash: "4776523f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren kâğıttan bir rüzgâr gülü yapıyor. Onu merkezinden bir çubuğa iğneliyor ve üflüyor. Rüzgâr gülü dönüyor. “Durunca eskisiyle aynı görünüyor,” diyor. “Ama gerçekten aynı mı?” Bu kısımda dönüşlerin simetrisiyle tanışacaksınız.

## Kendi üzerine dönen bir şekil

@fig:symm-pinwheel içindeki resme bakın. Eren bir kanadın üzerine bir nokta koyuyor. İğne etrafında çeyrek dönüşten sonra nokta yeni bir kanadın üzerinde olur. Ama rüzgâr gülü bir bütün olarak eskisiyle aynı yerde durur. Nokta olmasa hareket ettiğini anlayamazsınız.

::: figure fig:symm-pinwheel {fig=s7-symm-pinwheel width=0.85}
(a) Bir kanadı işaretli bir rüzgâr gülü. (b) Çeyrek dönüşten sonra işaretli kanat üstte durur. Rüzgâr gülü aynı görünür.
:::

Bir noktanın etrafında, [[full-turn|tam dönüşten]] küçük bir dönüş, şekli tam olarak kendi üzerine getiriyorsa, şeklin **dönme simetrisi** vardır. Bu nokta dönüşün merkezidir. Rüzgâr gülünün çeyrek dönüşle dönme simetrisi vardır. Onu katlamayı deneyin: hiçbir katlama yarılarını çakıştırmaz. Demek ki bir şeklin dönme simetrisi olup simetri doğrusu olmayabilir.

## Aydınger kâğıdı denemesi

Şeklin üzerine bir aydınger kâğıdı koyun ve şeklin üzerinden geçerek onu kopyalayın. Kâğıdı iğne gibi tutmak için merkezden bir kurşun kalem ucuyla bastırın. Aydınger kâğıdını yavaşça döndürün. Çizim şekille her yeniden çakıştığında durun ve dönüşü not edin. @fig:symm-turn-test bu denemeyi bir paralelkenar için gösteriyor.

::: figure fig:symm-turn-test {fig=s7-symm-turn-test width=0.95}
Aydınger kâğıdı denemesi. (a) Çizim paralelkenarın üzerinde duruyor. (b) Çeyrek dönüşten sonra çakışmıyor. (c) Yarım dönüşten sonra yeniden çakışıyor.
:::

Paralelkenar yarım dönüşten sonra kendisiyle çakışır, yani dönme simetrisi vardır. İkinci bir yarım dönüşten sonra yine çakışır. Bu bir tam dönüş eder ve çizim başladığı yere geri gelir. Paralelkenar bir tam dönüşte kendisiyle 2 kez çakışır.

## Dönme simetrisinin mertebesi

Bir tam dönüşte bir şeklin kendisiyle kaç kez çakıştığını sayın. Tam dönüşün sonunu da bu kezlerden biri olarak sayın. Bu sayıya dönme simetrisinin mertebesi deriz. Paralelkenarı kendisiyle çakıştıran dönüşler $180^\circ$ ve $360^\circ$'dir, bu yüzden mertebesi 2'dir. Mertebesi 1 olan bir şekil yalnızca tam dönüşün sonunda kendisiyle çakışır. Onun dönme simetrisi yoktur.

@fig:symm-turn-orders içindeki resme bakın. Her şekil için, onu kendisiyle çakıştıran en küçük dönüşü ve mertebesini yazın.

::: figure fig:symm-turn-orders {fig=s7-symm-turn-orders width=1.0}
Dönme simetrisinin mertebesi ve en küçük dönüşüyle dört şekil. Çarkın boyalı kolu, bir kolun nereye gittiğini gösterir.
:::

| şekil | en küçük dönüş | mertebe | en küçük dönüş $\times$ mertebe |
|---|---|---|---|
| S harfi | $180^\circ$ | 2 | $360^\circ$ |
| çark | $120^\circ$ | 3 | $360^\circ$ |
| kare | $90^\circ$ | 4 | $360^\circ$ |
| düzgün altıgen | $60^\circ$ | 6 | $360^\circ$ |

Son sütun her zaman $360^\circ$'dir, yani bir tam dönüştür. Bu bir rastlantı değildir.

::: proposition prop:symm-order (En küçük dönüş ve mertebe)
Dönme simetrisi olan bir şekilde, şekli kendisiyle çakıştıran en küçük dönüş çarpı mertebe $360^\circ$'dir. Yani en küçük dönüş, $360^\circ$'nin mertebeye bölümüdür.
:::

::: proof (Neden işe yarar)
Şekli kendisiyle çakıştıran dönüşlere uygun dönüş diyelim. En küçük uygun dönüşe $s$ deyin. Bir dönüş uygunsa, onun art arda iki kez uygulanışı da uygundur. Bu yüzden $s$, $2 \times s$, $3 \times s$ ve böyle devam eden dönüşlerin hepsi uygundur. Bu listede olmayan uygun bir $t$ dönüşü var mı? O zaman $t$, bunlardan ikisinin arasındadır, örneğin $2 \times s$ ile $3 \times s$ arasında. $t$ kadar döndürün, sonra $2 \times s$ kadar geri döndürün. İki hareket de şekli kendi üzerine getirir, bu yüzden sonuç da uygundur. Ama sonuç, $s$'den küçük olan $t - 2 \times s$ kadar bir dönüştür. Bu olamaz, çünkü $s$ en küçük uygun dönüştür. Demek ki uygun dönüşler tam olarak $s$, $2 \times s$, $3 \times s$ ve böyle devam edenlerdir. $360^\circ$'lik tam dönüş uygundur, yani bunlardan biridir. $n \times s$ ise şekil bir tam dönüşte kendisiyle $n$ kez çakışır ve mertebe $n$'dir.
:::

::: example ex:symm-star (Bir yıldızın mertebesi)
Bir yıldızın birbirinin aynısı 5 ucu var. En küçük dönüşü nedir? Mertebesi 5'tir, çünkü 5 uçtan her biri üste gelebilir. @prop:symm-order gereğince en küçük dönüş $360^\circ \div 5 = 72^\circ$'dir. Aydınger kâğıdıyla kontrol edin.
:::

::: pitfall pit:symm-two-kinds (İki tür simetri)
Kim, “İkizkenar üçgen simetriktir, yani dönme simetrisi de vardır,” diyor. Onu aydınger kâğıdına kopyalayın ve kopyayı döndürün. Tam dönüşe kadar çakışmaz, yani mertebesi 1'dir. Ayna simetrisi ile dönme simetrisi iki ayrı şeydir. Rüzgâr gülünün dönme simetrisi vardır ama simetri doğrusu yoktur. İkizkenar üçgenin simetri doğrusu vardır ama dönme simetrisi yoktur. Karenin ikisi de vardır.
:::

::: check chk:symm-turn
1. Kare olmayan bir dikdörtgenin dönme simetrisinin mertebesi nedir? En küçük dönüşü nedir?
2. Bir şeklin mertebesi 8'dir. En küçük dönüşü nedir?
3. H, N, S, T ve Z büyük harflerinden hangileri yarım dönüşten sonra kendisiyle çakışır?
:::
