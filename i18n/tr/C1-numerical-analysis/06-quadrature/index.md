---
title: Sayısal türev alma ve kuadratür
source: content/C1-numerical-analysis/06-quadrature/index.md
source_hash: "ad279bec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Türev bir limittir, integral de bir limittir ve bir bilgisayar bir fonksiyonu yalnızca sonlu sayıda noktada hesaplayabilir. Bu bölüm iki limiti sonlu formüllere çevirir ve bu formüllerin ne kadar doğru olduğunu sorar. @fig:qdr-opening ilk sürprizi gösterir. İleri fark $(f(x + h) - f(x))/h$, $h$ küçüldükçe $f'(x)$'e yaklaşır, ama yalnızca $h \approx 10^{-8}$ değerine kadar. Bunun altında hata yeniden büyür, çünkü $f$'nin birbirine yakın iki değeri çıkarılır ve Bölüm 1'deki yuvarlama hataları $h$'ye bölünür.

::: figure fig:qdr-opening {fig=c1-qdr-opening width=0.95}
Çift duyarlıkta, $e^{x}$ fonksiyonunun $x = 1$ noktasındaki türevi için üç yaklaşımın hatası, $h$ adımına karşı. İleri fark (siyah) $h = 10^{-8}$ civarında en iyi sonucu verir ve hatası $10^{-8}$ civarındadır. Merkezi fark (kesikli çizgi) $h = 10^{-5}$ civarında en iyidir ve hatası $10^{-10}$ civarındadır. Daha küçük $h$ için iki hata da $u/h$ gibi büyür. Karmaşık adımda (vurgu rengi) çıkarma yoktur: hatası $h^{2}$ gibi azalır, yuvarlama düzeyine ulaşır ve orada kalır. Tam 0 olan hatalar $10^{-16}$ düzeyinde çizilmiştir.
:::

İntegral alma daha iyi davranır: ağırlıklar pozitif olduğunda değerlerin ağırlıklı toplamında birbirine yakın sayıların çıkarılması yoktur. Burada sorular, noktaların nasıl yerleştirileceği ve ağırlıkların nasıl seçileceğidir. Eşit aralıklı noktalar Newton-Cotes formüllerini verir. Bu formüller, Bölüm 3'teki eşit aralıklı interpolasyon polinomları gibi yüksek mertebelerde başarısız olur. Serbest noktalar Gauss kuadratürünü, Chebyshev noktaları ise Clenshaw-Curtis kuadratürünü verir. Uyarlamalı yöntemler değerleri integrandın ihtiyaç duyduğu yerlerde harcar.

Programlar `examples/C1/quad/` içindedir ve her şekil, sayılarını kontrol eden `figs/C1/` içindeki bir program tarafından çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu fark formüllerini türetmek, adımı seçmek ve karmaşık adımı kullanmak;
- interpolasyona dayalı bir kuralın ağırlıklarını ve kesinlik derecesini bulmak ve yüksek mertebeli Newton-Cotes kurallarının neden kararsız olduğunu açıklamak;
- bir kuralın hatasını Peano çekirdeği ile yazmak ve yamuk ile Simpson kurallarının kesin sabitlerini bulmak;
- Euler-Maclaurin formülünü ispatlamak ve onunla Romberg yöntemini ve periyodik fonksiyonlar için yamuk kuralını açıklamak;
- Gauss kurallarını kurmak, kesinliklerini, pozitifliklerini, hata formüllerini ve yakınsamalarını ispatlamak ve onları Jacobi matrisinden hesaplamak;
- Clenshaw-Curtis kurallarını FFT ile hesaplamak ve Gauss kurallarıyla karşılaştırmak;
- bir uyarlamalı Simpson programı yazmak ve onu yenen integralleri tanımak.

## Ön koşullar

N1'den [[trapezoidal-rule|yamuk kuralı]] ve [[simpson-rule|Simpson kuralı]] ile bunların hatalarını (@thm:trapezoidal-error, @thm:simpson-error), [[richardson-extrapolation|Richardson ekstrapolasyonu]] ve [[romberg-method|Romberg yöntemi]] (@alg:romberg) ile [[taylor-remainder|kalan]] terimli Taylor teoremini (@thm:taylor-lagrange) bilmeniz gerekir. Bölüm 1, [[unit-roundoff|birim yuvarlama]] $u$'yu (@def:flp-unit-roundoff) ve [[catastrophic-cancellation|sadeleşme]]yi verir. Bölüm 3, interpolasyonun hatasını (@thm:itp-error) ve [[hermite-interpolation|Hermite interpolasyonu]]nu (@thm:itp-hermite) verir. Bölüm 4, [[orthogonal-polynomial|ortogonal polinomlar]]ı (@def:bap-orthogonal-polynomials), onların [[three-term-recurrence|üç terimli indirgeme bağıntısı]]nı (@thm:bap-three-term) ve Chebyshev katsayılarını (@eq:bap-coeff-sum) verir. Bölüm 5, [[discrete-cosine-transform|ayrık kosinüs dönüşümü]]nü (@def:tgi-dct) ve periyodik fonksiyonlar için yamuk kuralını (@prop:tgi-trapezoid-periodic) verir.
