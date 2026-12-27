---
title: Notlar
source: content/N20-geometric-measure-theory/03-area-coarea/notes.md
source_hash: "058804d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Schwarz çokyüzlülerini 1880 dolaylarında buldu ve örneği toplu eserlerinde yayımladı [@schwarz1890]. Bu örnek, içe çizilmiş çokyüzlülerin alanlarının yüzeyin alanına yakınsamak zorunda olmadığını gösterir. İntegral, uzunluk ve alan, Lebesgue'in 1902 tarihli tezinin başlığındaki üç sözcüktür [@lebesgue1902].

Cauchy, eğrilerin uzunlukları ve eğri yüzeylerin alanları üzerine bir inceleme yazdı [@cauchy2009]. @sec:arco-cauchy kısmındaki formül onun adını taşır. @sec:arco-eilenberg kısmındaki eşitsizlik Samuel Eilenberg'in adını taşır.

Federer, eğrilik ölçüleri üzerine makalesinde Lipschitz dönüşümleri için koalan formülünü verir [@federer1959]. Bir yıl sonra Fleming ve Rishel, formülü gradyanı bir ölçü olan fonksiyonlar için verdi [@flemingrishel1960]. Weyl, altmanifoldların çevresindeki tüplerin hacimlerini 1939'da hesapladı [@weyl1939b].

## Buradan nereye

Bölüm 4 her iki formülü $\mathbb{R}^n$'den doğrultulabilir kümelere genişletir. Kısım 6.4 sınırlı değişimli fonksiyonlar için koalan formülünü ispatlar. Kısım 8.7 akımları kesmek için dilimleri kullanır.

## Başka kitaplar

[@federer1969] alan formülünü, koalan formülünü ve Eilenberg eşitsizliğini büyük bir genellikle içerir. [@evansgariepy2015] her iki formülü Lipschitz dönüşümleri için ispatlar, [@krantzparks2008] ise ikinci bir ders kitabıdır.

Mathlib kütüphanesi [@mathlib2026], @cor:arco-change sonucunun $m = N$ durumunu, ölçülebilir bir kümenin her noktasında türevi olan birebir bir dönüşüm için içerir. Adı `MeasureTheory.lintegral_image_eq_lintegral_abs_det_fderiv_mul` biçimindedir.
