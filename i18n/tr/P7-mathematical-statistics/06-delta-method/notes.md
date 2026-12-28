---
title: Notlar
source: content/P7-mathematical-statistics/06-delta-method/notes.md
source_hash: "06ec7a48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Samuel Wilks, olabilirlik oranı üzerine teoremini 1938'de yayımladı [@wilks1938]. Öteki iki test, Abraham Wald'ın 1943 tarihli [@wald1943] ve C. R. Rao'nun 1948 tarihli [@rao1948] makalelerindedir. Aynı yıl Wassily Hoeffding $U$-istatistiklerini ele aldı [@hoeffding1948]. Jaroslav Hájek 1968'de rank istatistikleri için izdüşümleri kullandı [@hajek1968]. Herman Chernoff 1954'te sınırdaki hipotezleri inceledi [@chernoff1954]. Bradley Efron 1979'da bootstrap'ı ortaya koydu [@efron1979], Peter Bickel ve David Freedman da birçok durumda tutarlılığını ispatladı [@bickel1981].

## Buradan nereye

Kısım 7.6, delta yöntemini bütün bir dağılım fonksiyonunun fonksiyonlarına genişletir. Kısım 10.7 bu testlerin gücünü karşılaştırır.

## Başka bir kitap

Van der Vaart'ın kitabında [@vandervaart1998] delta yöntemi, $U$-istatistikleri, rank istatistikleri, olabilirlik oranı testleri, ki-kare testleri, kantiller ve bootstrap üzerine bölümler vardır.

## Lean

Mathlib'de dağılımda yakınsaklık `MeasureTheory.TendstoInDistribution`, dönüşüm teoremi `TendstoInDistribution.continuous_comp` ve merkezî limit teoremi `ProbabilityTheory.tendstoInDistribution_inv_sqrt_mul_sum_sub` vardır [@mathlib2026]. Delta yöntemi ve Wilks teoremi orada yoktur.
