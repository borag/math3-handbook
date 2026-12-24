---
title: "Notlar"
source: content/N12-spectral-theory/09-min-max/notes.md
source_hash: "897b8606"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Rayleigh bir telin en düşük frekansını bir deneme biçiminin frekansıyla üstten sınırladı ve kısıtların frekansları yükselttiğine, eklenen kütlenin ise düşürdüğüne dikkat çekti [@rayleigh1877]. Ritz sonlu sayıda fonksiyonun en iyi bileşimini aldı; bu, @sec:mmax-ritz kısmının yöntemidir [@ritz1909]. Fischer gerçek bir kuadratik form için min-maks formülünü 1905'te ifade etti [@fischer1905]. Weyl 1912'de Laplasyen için asimptotik yasayı ispatladı [@weyl1912] ve Courant 1920'de, @thm:mmax-bracketing teoreminin arkasındaki bölge karşılaştırmasıyla, min-maks ilkesini diferansiyel operatörlerin aracı yaptı [@courant1920]. Temple 1928'de @thm:mmax-temple içindeki alt sınırı buldu [@temple1928] ve Kato 1949'da aynı türden iki yanlı sınırlar verdi [@kato1949]. Sayma lemması adını Glazman'dan alır. Simon 1976'da zayıf çekici kuyuların bir ve iki boyutta bağladığını ispatladı ve enerjinin baş terimini buldu [@simon1976].

## Buradan nereye

Bölüm 10, @thm:mmax-coulomb-infinite teoreminin arkasındaki hidrojen özdeğerlerini bulur. Bölüm 11, sınırlı bir bölgenin Dirichlet Laplasyeni için Weyl yasasını @thm:mmax-bracketing teoreminin kıskacıyla ispatlar. N11, Bölüm 8, kompakt rezolvent durumundan başlar. C3 cildi özdeğerleri Lanczos yöntemiyle hesaplar; bu yöntemin değerleri, @prop:mmax-ritz önermesinin Krylov alt uzayları üzerindeki Ritz değerleridir.

## Başka kitaplar

[@reedsimon1978, Kısım XIII.1 ve XIII.15], alttan sınırlı operatörler için min-maks ilkesini ve Weyl yasası için Dirichlet-Neumann kıskacını ispatlar. [@teschl2014, Kısım 4.4] min-maks teoremini aynı çerçevede ispatlar. [@liebloss2001, Bölüm 11 ve 12], varyasyon ilkesini, Schrödinger operatörlerinin özdeğerlerini ve hidrojen atomunu işler ve [@franklaptevweidl2022, Bölüm 1] Lieb-Thirring eşitsizlikleri üzerine incelemesine varyasyon ilkesinden ve sayma fonksiyonundan başlar.

Mathlib'de `ContinuousLinearMap.rayleighQuotient` Rayleigh bölümü, onun uç değerlerindeki özvektörler, `IsSelfAdjoint.hasEigenvector_of_isMaxOn`, ve sonlu boyutta `LinearMap.IsSymmetric.hasEigenvalue_iSup_of_finiteDimensional` ve `LinearMap.IsSymmetric.hasEigenvalue_iInf_of_finiteDimensional` önermeleri vardır. Alttan sınırlı bir operatörün $k$ numaralı özdeğeri için bir min-maks formülü, bir sayma fonksiyonu ve bir Temple sınırı yoktur [@mathlib2026]. @exr:mmax-lean-top, simetrik bir dönüşümün en büyük Rayleigh bölümünün bir özdeğer olduğunu ispatlar.
