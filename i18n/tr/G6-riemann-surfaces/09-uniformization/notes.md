---
title: "Notlar"
source: content/G6-riemann-surfaces/09-uniformization/notes.md
source_hash: "70a4e07a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1882'de Klein ve Poincaré, her kompakt Riemann yüzeyinin kürenin, düzlemin ya da diskin bir bölüm uzayı olduğuna ikna oldular. Klein bunun bir biçimini kısa bir notta ifade etti [@klein1882]. İkisi de yüzeyin ve grubun parametrelerinde bir süreklilik yöntemiyle akıl yürüttü ve ikisinin de tam bir ispatı yoktu. 1883'te Poincaré [@poincare1883] daha ileri gitti ve $x$'in herhangi bir çok değerli analitik $y$ fonksiyonunu ele aldı. $x$'i ve $y$'yi üçüncü bir değişkenin tek değerli fonksiyonları olarak yazdı, ama dal noktalarına izin veriliyordu. Bunun için basit bağlantılı bir örtü yüzeyi, onun bir tüketimini ve Green fonksiyonlarını kullandı. Hilbert, 1900 tarihli problemlerinin 22.'sinde tam bir çözüm istedi.

Koebe ve Poincaré ilk tam ispatları 1907'de verdiler. Koebe'nin notu [@koebe1907] mayısta Göttingen'de sunuldu. Bu not, @exr:unfm-exhaustion alıştırmasındaki gibi, yüzeyin basit bağlantılı parçalarından giden dönüşümlerin bir limitini alır. Poincaré'nin makalesi [@poincare1907] kasımda çıktı. Potansiyeli süpürmeyle bulur: bir fonksiyon, birbiri ardına disklerde harmonik yapılır. Bu, bizim Poisson modifikasyonlarımıza ve @alg:unfm-discrete-perron algoritmasına yakındır. Henri Paul de Saint-Gervais grubunun kitabı [@saintgervais2016] bu ispatları ve daha önceki denemeleri baştan sona inceler.

Perron [@perron1923], Dirichlet problemi için yöntemini 1923'te yayımladı. Picard teoremi [@picard1879] 1879 tarihlidir, dolayısıyla uniformizasyon teoreminden daha eskidir.

## Buradan nereye

Bölüm 10, hiperbolik yüzeylerin $\Gamma$ gruplarını inceler. Bunları diskteki çokgenlerden kurar, $2 \pi (2g - 2)$ alanını hesaplar ve Klein kuartiğinin grubunu bulur. G3, Kısım 9.8'in kullandığı Gauss-Bonnet teoremini ispatlar.

İspatımızdaki iki seçim üzerine birer söz söylemeye değer. Green fonksiyonunun varlığına, kompakt destekli, enerjisi küçük fonksiyonlar karar verir; böylece ispatın iki durumu tek bir koşula bağlanır. İkinci durumda basit bağlantılı bölgelerle bir tüketim gerekmez, çünkü Kısım 4.6'nın dipolü bütün yüzey üzerinde vardır.

Mathlib'de [@mathlib2026] örtü dönüşümleri `IsCoveringMap`'i, `Complex.isCoveringMap_exp` örneğini, hiperbolik uzaklık `UpperHalfPlane.cosh_dist`'i, Schwarz lemması `Complex.dist_le_dist_of_mapsTo_ball`'u ve Riemann dönüşüm teoreminin bir ispatının ilk lemmalarını bulduk. Alt harmonik fonksiyonları, bir yüzeyin Green fonksiyonlarını, Picard teoremini ve uniformizasyon teoremini orada bulamadık.

## Başka kitaplar

Donaldson [@donaldson2011] teoremi, $\rho$ integrali $0$ olan bir $2$-form olmak üzere, $\Delta \varphi = \rho$ denklemi için bir varlık teoreminden çıkarır. Varlığı Hilbert uzayı yöntemleriyle ispatlar. [@saintgervais2016] kitabı, aralarında Koebe'nin ve Poincaré'nin ispatları da olan birkaç ispatı, tarihçeleriyle birlikte modern dille verir.
