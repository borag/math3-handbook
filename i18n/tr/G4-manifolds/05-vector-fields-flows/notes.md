---
title: Notlar
source: content/G4-manifolds/05-vector-fields-flows/notes.md
source_hash: "8681d63d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Parantez, manifolddan daha eskidir. Jacobi 1840 dolaylarında birinci mertebeden kısmi diferansiyel denklem sistemleri üzerinde çalıştı ve iki doğrusal operatörün $A(B(f)) - B(A(f))$ bileşimini oluşturdu. Bu bileşimde ikinci türevler birbirini götürür. Aynı makalede, bugün onun adını taşıyan üç Poisson parantezi için olan özdeşliği ispatladı. Makale, onun ölümünden sonra Clebsch'in yayına hazırlamasıyla çıktı [@jacobi1862] (@exr:vff-jacobi).

Lie bu operatörleri geometriye dönüştürdü. $Xf = \sum_i \xi_i \, \partial f/\partial x_i$ biçimindeki sonsuz küçük dönüşüm bir vektör alanıdır, onun tek parametreli grubu akıştır ve bir alan ailesi, parantez altında kapalıysa bir grup üretir. Lie ve Engel teorisi *Theorie der Transformationsgruppen* adlı üç ciltte ortaya koydu. İlk cilt 1888 tarihlidir [@lie1888] (@exr:vff-lie). @thm:vff-commuting-flows içindeki değişmeli akışlar ve @prop:vff-rotation-brackets içindeki dönme parantezleri onların ilk örnekleri arasındadır.

Poincaré, düzlemdeki ve yüzeylerdeki bir alanın eğrilerini formülleri için değil, biçimleri için inceledi. Diferansiyel denklemlerle tanımlanan eğriler üzerine makalesinin üçüncü bölümünde, bir yüzey üzerindeki alanın tekil noktalarını türlerine göre saydı. @sec:vff-link-g3 içinde hatırlanan, cinsle olan bağıntıyı buldu [@poincare1885]. Genel teoremi Hopf 1927'de ispatladı [@hopf1927]. @prop:vff-kronecker içindeki Kronecker akışları adını Kronecker'in, bir irrasyonel sayının katlarının mod $1$ yoğun olduğuna ilişkin 1884 tarihli teoreminden alır.

## Buradan sonrası

Bölüm 6, $TM$'yi bir vektör demeti, bir vektör alanını da onun bir kesiti olarak ele alır. $n$ alanın her noktada bir taban olup olamayacağını sorar, @exr:vff-s3-frame içindeki $S^3$ örneğinde olduğu gibi. Bölüm 7, tensörlerin Lie türevini @eq:vff-lie-derivative formülüyle tanımlar. Bölüm 10, çift boyutlu bir küre üzerindeki her alanın bir sıfırı olduğunu ispatlar. Bölüm 11 Frobenius teoremini ispatlar: parantez altında kapalı bir alan ailesi, bir altmanifold ailesine teğettir. Böylece @thm:vff-flow-box tek alandan birkaç alana genişletilmiş olur. Bölüm 12, bir Lie grubunun sol değişmez alanlarını bulur. Bu alanların parantezi Lie cebiridir ve @prop:vff-rotation-brackets içindeki parantezler $SO(3)$'ün parantezleridir. N10, akışların uzun zamanlı davranışını inceler ve başlangıç noktası olarak @sec:vff-canonical içindeki tekil noktaları alır.

## Başka kitaplar

[@lee2013, Bölüm 8 ve Bölüm 9] bu bölüme en yakın kaynaktır: vektör alanları, parantez, integral eğrileri, akışlar, akış kutusu ve değişmeli akışlar. Pürüzsüz bağımlılığın ispatı Ek D'dedir. [@tu2011, Bölüm 14] vektör alanlarını türetmeler olarak ve parantezi daha az önkoşulla ele alır, integral eğrilerinin ve yerel akışların daha çok örneğini çözer.

Mathlib, manifoldlar üzerindeki integral eğrilerini `IsMIntegralCurve γ v` ve yerel biçimi `IsMIntegralCurveAt` ile tanımlar [@mathlib2026]. Sınırı olmayan bir manifold üzerinde pürüzsüz bir alan için yerel varlık `exists_isMIntegralCurveAt_of_contMDiffAt_boundaryless`, teklik `isMIntegralCurve_eq_of_contMDiff` ile verilir. `exists_isMIntegralCurve_of_isMIntegralCurveOn` ise düzgün bir süreden bütün $\mathbb{R}$ üzerinde bir eğri kurar, bu @thm:vff-compact-complete ispatının fikridir. Normlu bir uzayda parantez `VectorField.lieBracket`, bir manifoldda `VectorField.mlieBracket` ile verilir. Bununla birlikte `mlieBracket_swap` ve Jacobi özdeşliği `leibniz_identity_mlieBracket_apply` vardır. Bir alanın bir dönüşümle geri çekmesi `VectorField.mpullback` ile verilir. Mathlib'de bir manifold üzerinde vektör alanının akışı ve akış kutusu teoremi henüz yoktur.
