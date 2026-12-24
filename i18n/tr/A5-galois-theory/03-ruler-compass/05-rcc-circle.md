---
title: Daireyi kareleştirmek
source: content/A5-galois-theory/03-ruler-compass/05-rcc-circle.md
source_hash: "7570d5bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yarıçapı 1 olan bir dairenin alanı $\pi$'dir. Alanı aynı olan bir karenin kenarı $\sqrt\pi$'dir. Dolayısıyla daire ancak ve ancak $\sqrt\pi$ çizilebilir ise kareleştirilebilir.

## Lindemann teoremi

$\sqrt\pi$ çizilebilir olsaydı, @prop:rcc-field gereğince karesi $\pi$ de çizilebilir olurdu. @thm:rcc-wantzel gereğince $\pi$ o zaman $\mathbb{Q}$ üzerinde cebirsel olurdu. 1882'de Ferdinand von Lindemann bunun doğru olmadığını ispatladı [@lindemann1882].

::: proposition prop:rcc-squaring (Daire kareleştirilemez) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
$\pi$ sayısı $\mathbb{Q}$ üzerinde aşkındır (Lindemann, @thm:cns-lindemann). Bu yüzden $\sqrt\pi$ çizilebilir değildir ve daire cetvel ve pergelle kareleştirilemez.
:::

::: proof
İkinci cümle, yukarıdaki akıl yürütmeyle birinciden çıkar. Birincisi Lindemann teoremidir. Onu ispatlamıyoruz; ispatı analiz kullanır.
:::

Wantzel'in yöntemi problemi $\pi$ sayısı hakkında bir önermeye indirger ve cebir bu önermeyi ispatlayamaz. Lindemann'ın ispatı daha fazlasını gösterir: $0$'dan farklı her cebirsel $\alpha$ için $e^\alpha$ aşkındır. $e^{i\pi} = -1$ cebirsel olduğundan $i\pi$ cebirsel değildir, $\pi$ da değildir.

## Çoğu sayı çizilebilir değildir

Gerçek sayıların çoğunun çizilebilir olmadığını görmek, böyle bir sayı bulmaktan daha kolaydır. Bir çizim, sonlu bir adım listesidir ve her adım sonlu sayıda doğru, çember ve kesişim noktası arasından seçim yapar. Bu yüzden sayılabilir sonsuzlukta çizim vardır ve sayılabilir sonsuzlukta çizilebilir sayı vardır. Gerçek sayılar ise sayılamaz. Bölüm 11, adını vermeden aşkın sayıların var olduğunu göstermek için aynı sayımı kullanır. İki sayım da $\pi$ hakkında bir şey söylemez. Lindemann teoreminin gerekli olmasının nedeni budur.

::: example ex:rcc-355-113 (İyi bir yaklaşım)
$\frac{355}{113} = 3.14159292\ldots$ kesri, $\pi = 3.14159265\ldots$ sayısından $3 \cdot 10^{-7}$'den daha az farklıdır. Kenarı $\sqrt{355/113}$ olan bir kare çizilebilir ve alanı birim dairenin alanından on milyonda birden daha az farklıdır. @pit:rcc-approximate anlamında bu, daireyi kareleştirmek değildir.
:::

::: check chk:rcc-circle
1. Daire kareleştirilebilseydi, uzunluğu $\pi$ olan bir doğru parçasının çizilebileceğini gösterin.
2. $\pi + \sqrt 2$ sayısı çizilebilir mi? $\pi^2$ çizilebilir mi?
3. Çizilebilir sayılar sayılabilirdir. $\mathbb{Q}$ üzerinde derecesi 2 olan cebirsel sayılar sayılabilir mi?
:::
