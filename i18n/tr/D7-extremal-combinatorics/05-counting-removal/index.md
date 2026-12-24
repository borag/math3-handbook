---
title: Sayma ve çıkarma lemmaları
source: content/D7-extremal-combinatorics/05-counting-removal/index.md
source_hash: "372df747"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ nokta alın ve bu noktalardan üçlüler seçin; öyle ki hiçbir 6 nokta, seçilen üçlülerden 3'ünü içermesin. Kaç üçlü seçebilirsiniz? 6 noktada 2 üçlü, 9 noktada 6 üçlü seçebilirsiniz. @fig:rmvl-opening, 27 nokta üzerinde 36 üçlüden oluşan bir sistemi gösteriyor; üçlülerin dördü kalın çizgilerle çizilmiştir.

::: figure fig:rmvl-opening {fig=d7-rmvl-opening width=0.8}
27 nokta üzerinde 36 üçlüden oluşan bir sistem. Noktalar üç sütunda durur ve her sütunda 9 modülüne göre 0 ile 8 arasındaki kalanlar bulunur. Her $x$ kalanı ve $\{1, 2, 4, 5\}$ kümesindeki her $a$ için bir üçlü vardır: birinci sütunda $x$, ikincide $x + a$, üçüncüde $x + 2a$. Resim, $x = 0$ olan dört üçlüyü kalın çizgilerle, öbür 32 üçlüyü ince çizgilerle gösterir.
:::

Koşul zayıf görünür, çünkü bir seferde yalnızca 6 noktadan söz eder. Bu yüzden her büyük $n$ için $\frac{n^2}{1000}$ üçlüsü olan bir sistem umulabilir. Böyle bir sistem yoktur. $n$ büyük olduğunda üçlülerin sayısı, $n^2$'nin her sabit parçasından daha küçüktür. Öte yandan bu sayı $n^{1.99}$'dan büyük olabilir. Hiçbir kısa sayım bu tuhaf türden bir üst sınırı ispatlayamaz.

İspat, her ayrıtın tek bir üçgende bulunduğu bir çizgeden geçer. Böyle bir çizgede az sayıda üçgen vardır. Üçgen çıkarma lemması, az sayıda üçgenin az sayıda ayrıt silinerek yok edilebileceğini söyler. Bu, hiçbir şey söylemiyormuş gibi gelir ama derin bir önermedir: “az sayıda üçgen”, $n^3$'ün küçük bir parçası demektir ve bu, bütün ayrıtların sayısından çok daha fazla olabilir. İspat, Bölüm 4'teki Szemerédi düzenlilik lemmasını kullanır.

Bölüm aynı yolla, doğal sayıların yoğun bir kümesinin aritmetik dizi oluşturan üç terim içerdiğini ispatlar. Ayrıca Erdős ve Stone'un teoremini yeniden ispatlar, büyük $n$ için $\operatorname{ex}(n, C_5)$ sayısını kesin olarak bulur ve çok büyük bir çizgeyi sabit sayıda soruyla test eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzenli ikililerde üçgenleri ve herhangi bir sabit çizgenin kopyalarını saymak;
- üçgen çıkarma lemmasını ve her $H$ çizgesi için çıkarma lemmasını ispatlamak;
- üçlü sistemleri, aritmetik dizi içermeyen kümeler ve her ayrıtın tek bir üçgende bulunduğu çizgeler arasında geçiş yapmak;
- ızgaranın yoğun alt kümelerinin köşeler içerdiğini ispatlamak ve bundan Roth teoremini çıkarmak;
- her yasak çizge için kararlılık teoremini ispatlamak;
- bir çizgenin kritik bir ayrıtı olup olmadığına karar vermek ve büyük $n$ için ekstremal sayısını bulmak;
- çizgelerin bir özelliği için sabit sayıda köşeye bakan bir test tasarlamak ve bu testin hata olasılığını bulmak;
- küçük durumlarda aritmetik dizi içermeyen ve köşe içermeyen en büyük kümeleri hesaplamak.

## Ön koşullar

Bölüm 4'ten [[edge-density|ayrıt yoğunluğu]] $d(A, B)$, [[epsilon-regular-pair|düzenli ikililer]] (@def:szrl-regular-pair, @lem:szrl-degrees) ve eşit parçalı [[szemeredi-regularity-lemma|düzenlilik lemması]] (@thm:szrl-equitable) gerekir. Ayrıca [[reduced-graph|indirgenmiş çizge]] (@prop:szrl-cleaning) gerekir. Bölüm 1'den klikler için [[turan-stability-theorem|kararlılık teoremi]] (@thm:tstb-stability) gerekir. Bölüm 2'den şişirmeler (@def:esst-blowup) ve tam $k$-parçalı hiperçizgeler üzerine teorem (@cor:esst-partite-zero) gerekir. D3'ten Turán teoremi (@thm:tur-turan) ve $t_r(n)$ ayrıtıyla birlikte [[turan-graph|Turán çizgesi]] $T_r(n)$ (@prop:tur-edge-count) gerekir. D4'ten sınırlı farklar eşitsizliğini (@thm:expo-bounded-differences) bir yerde kullanırız.

Önceki gibi bütün çizgeler sonludur; ilmek ve katlı ayrıt içermez. Bir çizgenin, üretilmiş olsun ya da olmasın, $H$'ye izomorf bir alt çizgesi yoksa bu çizgeye $H$ içermeyen çizge denir. $H$'nin $G$ içindeki bir *kopyası*, $G$'nin $H$'ye izomorf olan bir alt çizgesidir. $H$'nin köşe ve ayrıt sayıları $v(H)$ ve $e(H)$'dir.
