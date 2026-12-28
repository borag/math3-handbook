---
title: "Doğrusal programları yuvarlama ve primal-dual yöntemi"
source: content/C7-combinatorial-optimization/10-lp-rounding/index.md
source_hash: "fc161970"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kasaba itfaiye istasyonlarını planlıyor. Yedi mahallesi ve bir istasyonun kurulabileceği yedi yeri var ve her mahalle için, ona yakın bir istasyon gerekiyor. Bir doğrusal program en ucuz cevabı hemen bulur: buraya bir istasyonun üçte ikisini, şuraya üçte birini, başka üç yere de yarımşar istasyon kurun. Bunu kimse kuramaz. @fig:lpro-opening bu tuhaf cevabı gerçek bir planın yanında gösterir.

::: figure fig:lpro-opening {fig=c7-lpro-opening width=0.98}
a'dan g'ye yedi mahalle ve bir itfaiye istasyonu için 1'den 7'ye yedi yer. Bir çizgi, o yerdeki bir istasyonun mahalleye yakın olduğunu söyler. (a) Doğrusal programın en iyi çözümü. Bir dairenin dolu parçası istasyonun parçasıdır ve parçaların toplamı $\frac{19}{6}$'dır. (b) 1, 2, 5 ve 6 numaralı yerlerde dört istasyonu olan en iyi bir gerçek plan.
:::

Tuhaf cevap iki bakımdan yararlıdır. $\frac{19}{6}$ değeri bir sınırdır: her gerçek plan en az dört istasyon gerektirir. Parçalar da nereye kurulacağına dair bir ipucudur. Parçası büyük olan bir yer büyük olasılıkla iyi bir yerdir. Bu yüzden kesirleri hesaplarız, sonra onları tam sayılara çeviririz. Bu bölümün sorusu bunun neye mal olduğudur. Buradaki problemler için, örneği görmeden önce bir bedel ispatlayabiliriz: sınırın en çok iki katı, en çok üç katı ya da en çok bir logaritma katı.

İkinci bir yol vardır ve o, programı hiç çözmez. Her doğrusal programın bir duali vardır ve dualin her olurlu çözümü de bir sınırdır. Bu yüzden bir dual çözümü, bir dizi depodaki su gibi büyütürüz. Bir depo dolduğunda ona ait olan şeyi satın alırız. Sonunda elimizde gerçek bir plan ve bir sınır olur. Bu, primal-dual yöntemidir.

En kısa yollar dışında bu bölümün bütün problemleri NP-zordur. İyi bir çözümü, iyi olduğunun ispatıyla birlikte ararız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir örtme problemini doğrusal program olarak yazmak ve değerini bir sınır olarak kullanmak;
- kesirli bir çözümü yuvarlamak ve oranı, ağırlıklar varken de, ispatlamak;
- küme örtüsü için açgözlü algoritmanın, sınırın en çok bir harmonik sayı katını ödediğini göstermek;
- kesirleri olasılık olarak kullanmak ve sonra paranın yerine bir hesap koymak;
- dual değişkenleri büyütmek, bedeli ödenen şeyi satın almak ve gerekmeyeni çıkarmak;
- Steiner ormanları için algoritmayı küçük bir çizgede elle çalıştırmak;
- bir metrikte depolar için 3 oranıyla yer seçmek;
- makinelerdeki işleri planlamak için bir programın az kesirli bir köşesini kullanmak.

## Ön koşullar

Bölüm 1'den bir yaklaşım algoritmasının oranı (@def:gopt-ratio) ve gevşetmeler (@def:gopt-relaxation) gerekir. Bölüm 2'den doğrusal programların bütün biçimlerdeki dualitesi (@prop:pldy-duality) ve tamamlayıcı gevşeklik (@prop:pldy-slackness), Bölüm 3'ten de bir saatle büyüyen kesim düşüncesi (@prop:spst-cut-gap) gerekir. C4'ten çokyüzlülerin [[extreme-point|uç noktaları]] (@def:cvxs-extreme-point) gerekir; bunlara köşe deriz. D12'den [[np-hard|NP-zor]] problemler, küme örtüsü için açgözlü algoritma (@sec:grd-failures) ve Dijkstra algoritması (@alg:dijkstra) gerekir. D1'den ormanlardaki ayrıtların sayımı (@prop:tree-forest-edges) ve Hall teoremi (@thm:hall) gerekir. Kısım 10.4, sonlu kümeler üzerinde [[expected-value|beklenen değeri]] ve [[conditional-expectation|koşullu beklenen değerleri]] kullanır.
