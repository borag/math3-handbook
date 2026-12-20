---
title: "Riemann integrali neden yetmez"
source: content/N6-measure/01-riemann-not-enough/index.md
source_hash: "1cb0772f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grafiğin altındaki alanı toplamanın iki yolu vardır. @fig:riem-opening, $[0, 1]$ üzerindeki aynı fonksiyon için ikisini de gösteriyor. Riemann tanım kümesini kısa parçalara böler ve her parçanın üstüne bir çubuk koyar. Lebesgue görüntü kümesini ince katmanlara böler ve her katman için grafiğin o katmana ulaştığı $x$ kümesinin ne kadar büyük olduğunu sorar. Sağdaki panelde $0.6 \le f < 0.8$ olan küme bile üç aralığın birleşimidir. Daha az uysal bir fonksiyon için bu küme, hiçbir aralık listesinin anlatamadığı bir küme olabilir. Katmanları toplamak için bu tür kümelerin büyüklüğünü bilmemiz gerekir. Bu cilt, bu büyüklük kavramını ve onunla birlikte gelen integrali kurar.

::: figure fig:riem-opening {fig=n6-riem-opening width=0.95}
$[0, 1]$ üzerinde $f(x) = \frac12 + \frac14 \sin 2\pi x + 0.17 \sin(6\pi x + \frac12)$ fonksiyonu. Solda: Riemann tanım kümesini on parçaya böler ve her parçanın üstüne, sol ucundaki $f$ değeri kadar yüksek bir çubuk koyar. Sağda: Lebesgue görüntü kümesini $0.2$, $0.4$, $0.6$ ve $0.8$ düzeylerinde keser. Her katmanda boyalı dikdörtgenler, $f$'nin katmanın üstüne ulaştığı kümenin üzerinde durur. Eksendeki kalın işaretler $\{0.6 \le f < 0.8\}$ kümesidir, yani üç aralıktır.
:::

N1'deki Riemann integrali limitlerde zayıftır. N3 limitleri bir aralık üzerinde onardı ama yalnızca aralıkları ölçer.

Bu bölüm, Riemann integralinin yitirdiği limitlerle başlar (@sec:riem-limits, @sec:riem-n3). Görüntü kümesini dilimlemek (@sec:riem-slicing), $\mathbb{R}$'nin bütün alt kümelerinin uzunluğu için bir istek listesine götürür (@sec:riem-length). Vitali kümesi (@sec:riem-vitali) ve Banach ile Tarski'nin paradoksu (@sec:riem-paradoxes) bu listenin karşılanamayacağını gösterir. Çıkış yolu yalnızca bazı kümeleri ölçmektir ve @sec:riem-plan, Lebesgue'in türev alma teoremine giden yolu çizer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Riemann integrallenebilir fonksiyonların, Riemann integrallenebilir olmayan limitlerini vermek;
- sayılabilir bir gerçek sayı kümesinin sıfır ölçülü olduğunu ispatlamak;
- düzey kümelerinin büyüklüklerinden bir Lebesgue toplamı hesaplamak;
- $\mathbb{R}$'nin bütün alt kümeleri üzerinde bir uzunluk için istek listesini yazmak;
- bir Vitali kümesi kurmak ve bütün alt kümeler üzerinde istek listesini karşılayan hiçbir uzunluğun olmadığını ispatlamak;
- Banach-Tarski paradoksunu ifade etmek ve arkasındaki serbest grubu çizmek.

## Ön koşullar

N1'den Riemann integralini (@def:riemann-integrable, @thm:riemann-criterion), Dirichlet fonksiyonunu (@prop:ri-dirichlet) ve düzgün bir limitin integralini (@thm:uniform-limit-integral) bilmeniz gerekir. N3'ten sıfır ölçülü kümeleri (@def:leb-measure-zero, @prop:leb-countable-union, @thm:leb-interval-not-null), Lebesgue ölçütünü (@thm:leb-criterion), şişman Cantor kümesini (@prop:leb-fat-cantor), $d_1$ uzaklığını ve onun tam olmayışını (@eq:leb-d1, @prop:leb-l1-not-complete) ve Riesz integralini (@def:leb-integral) bilmeniz gerekir. F1'den sayılabilir kümeleri (@def:countable, @thm:rationals-countable) ve denklik sınıflarını, F3'ten seçim aksiyomunu (@def:zfc-choice) bilmeniz gerekir.
