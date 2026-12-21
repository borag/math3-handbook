---
title: İç nokta yöntemleri
source: content/C4-optimization/09-interior-point/index.md
source_hash: "2ff7b1ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'teki simpleks yöntemi, @eq:lpsx-diet diyet problemini olurlu bölgenin ayrıtları boyunca, köşeden köşeye yürüyerek çözer. Her pivot ucuzdur, ama Dantzig kuralıyla pivot sayısı problemin büyüklüğüyle birlikte üstel olarak artabilir (@prop:lpsx-klee-minty). Bu bölüm aynı problemi içeriden çözer. Bu bölümdeki bir yöntem, olurlu bile olmayan $x = (1, 1)$ noktasından başlar ve $6$ Newton adımından sonra dualite boşluğu $10^{-8}$'in altına iner (`TestDiet`). @fig:ipm-opening içindeki resim iki yolu gösterir.

::: figure fig:ipm-opening {fig=c4-ipm-opening width=1}
Diyet probleminin optimal köşesi $(1, 2)$'ye giden iki yol. Renkli bölge olurlu diyetleri içerir. Kesikli ok, simpleks yönteminin $(6, 0)$ köşesinden $(\frac32, \frac32)$ üzerinden geçen bir çalıştırmasıdır. Vurgulu eğri, sonsuzdan $(1, 2)$'ye inen @sec:ipm-path-following kısmındaki merkezî yoldur. Siyah noktalar, @sec:ipm-primal-dual kısmındaki primal-dual yöntemin $x_0 = (1, 1)$ noktasından başlayan yinelemeleridir: ikinci nokta $(0.963, 1.940)$'tır ve sonraki noktalar $(1, 2)$'nin üzerine oturur.
:::

Fikir, sert bir kısıtı yumuşak bir kısıtla değiştirmektir. Bir ceza, bir kısıtın her ihlali için bir bedel ister; bir engel ise sınıra yaklaşmak için bir bedel ister. İkisi de kısıtlı bir problemi, Bölüm 8'deki Newton yönteminin çözdüğü, kısıtsız ve pürüzsüz problemlerden oluşan bir aileye dönüştürür. Bir parametre büyüdükçe pürüzsüz problemlerin çözümleri, bir eğri boyunca kısıtlı problemin çözümüne doğru ilerler. Asıl beceri, bu eğriyi az sayıda Newton adımıyla izlemektir.

@sec:ipm-penalty kısmı, kısıtların ihlalinin karesini amaç fonksiyonuna ekler. @sec:ipm-augmented kısmı bir çarpan terimi ekler ve böylece büyük bir ceza ihtiyacını ortadan kaldırır. @sec:ipm-barrier kısmı eşitsizlikleri logaritmik bir engelle değiştirir ve noktaları kendi boşluklarının sertifikasını taşıyan merkezî yolu tanımlar. @sec:ipm-self-concordance kısmı, bir engel üzerindeki Newton yönteminin adım sayısı için koordinatlara bağlı olmayan bir sınırın bulunduğu fonksiyon sınıfını verir. @sec:ipm-path-following kısmı, bir doğrusal programın merkezî yolunu, $\sqrt n$ gibi artan bir adım sayısıyla izler. @sec:ipm-primal-dual kısmı bunu Mehrotra'nın pratik yöntemine dönüştürür. @sec:ipm-conic kısmı yöntemleri ikinci mertebeden koni programlarına ve yarı tanımlı programlara genişletir. Bölümün sonundaki Bağlantı kısmı, her adımın doğrusal sistemine bakar; bu sistemi C3 çözer.

Programlar `examples/C4/interior/` içindedir ve Bölüm 8'deki `examples/C4/newton/` ile Bölüm 5'teki `examples/C4/simplex/` programlarını yeniden kullanır. Her resim, sayılarını kontrol eden `figs/C4/` içindeki bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- eşitlik kısıtlı bir problemi karesel ceza yöntemiyle ve çarpanlar yöntemiyle çözmek ve ikincisinin neden büyük bir ceza gerektirmediğini açıklamak;
- bir eşitsizlikler kümesinin logaritmik engelini yazmak, merkezî yolun noktalarını hesaplamak ve her noktanın boşluğunu $m/t$ ile sınırlamak;
- bir fonksiyonu öz-uyumluluk için test etmek ve bunu her merkezleme adımındaki Newton adımlarını sınırlamak için kullanmak;
- doğrusal programlar için kısa adım yönteminin $O(\sqrt n \log(\mu_0/\varepsilon))$ sınırını ifade etmek ve ispatlamak;
- Mehrotra'nın öngörücü-düzeltici yöntemini, olurlu olmayan bir noktadan başlayarak da çalıştırmak;
- bir problemi ikinci mertebeden koni programı ya da yarı tanımlı program olarak yazmak ve dualini oluşturmak;
- bir adımın Newton sistemini normal denklemlerle ve bir Cholesky ayrışımıyla çözmek.

## Ön koşullar

Bölüm 3'ü bilmeniz gerekir: @eq:kkt-lagrange-function Lagrange fonksiyonuyla birlikte @eq:kkt-conditions KKT koşulları ve Slater koşulu (@def:kkt-slater). Bölüm 4'ü bilmeniz gerekir: dual fonksiyon (@def:ldual-dual-function) ve zayıf dualite (@thm:ldual-weak). Bölüm 5'i bilmeniz gerekir: @eq:lpsx-standard standart biçimi, @eq:lpsx-dual dualini ve @eq:lpsx-gap boşluğu. Bölüm 8'i bilmeniz gerekir: sönümlü Newton (@alg:qnwt-damped-newton) ve Newton azalması (@def:qnwt-decrement). A1'den [[cholesky-factorization|Cholesky ayrışımı]] (@def:cholesky-factorization), A2'den ise Courant-Fischer teoremi (@thm:man-courant-fischer) ve pozitif yarı tanımlı matrislerin karekökleri (@thm:spec-square-root) gerekir.
