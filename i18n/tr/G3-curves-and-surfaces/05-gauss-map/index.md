---
title: "Gauss dönüşümü ve ikinci temel form"
source: content/G3-curves-and-surfaces/05-gauss-map/index.md
source_hash: "b46c82a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci temel form, bir yüzey üzerindeki karıncaya nasıl ölçüm yapacağını söyler ama yüzeyin uzayda nasıl durduğunu söylemez. Bir düzlem ile bir silindirin birinci formu aynıdır, oysa biri düzdür, öbürü eğridir. Fark normallerde görünür. Düzlemde hepsi paraleldir, silindirde ise etrafında yürüdükçe dönerler. @fig:gmap-opening içindeki resim bir tepenin normallerini orijine taşır. Orada normallerin uçları birim kürenin bir bölgesini çizer.

::: figure fig:gmap-opening {fig=g3-gmap-opening width=1.0}
Solda: yuvarlak bir tepe, iki çemberin noktalarındaki birim normalleri ve en dik eğimin çemberi (kesikli çizgi). Sağda: Gauss dönüşümü her noktayı, normalinin birim küre üzerindeki ucuna gönderir. Görüntü bir kalottur ve en dik eğimin çemberi, dönüşümün geri kıvrıldığı kenara gider.
:::

Yüzeyden küreye giden bu dönüşüm Gauss dönüşümüdür. Bir noktadaki diferansiyeli, işareti değiştirilince, şekil operatörüdür: teğet düzlemin öz-eşlenik bir doğrusal dönüşümü. Onun kuadratik formu da ikinci temel formdur. İkinci form, yüzey üzerindeki her eğrinin normal eğriliğini yalnızca teğetinden verir; bu, Meusnier teoremidir. Sonra doğrusal cebirin spektral teoremi ortogonal doğrultularda iki asli eğrilik verir ve Euler formülü diğer bütün normal eğrilikleri bunlardan verir. Bu parçalardan eğrilik çizgileri ve asimptotik eğriler, göbek noktaları, dört çeşit nokta ve Dupin göstergesi çıkar. Son kısım hepsini bir haritada ve bilgisayarla hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yüzeyin Gauss dönüşümünü hesaplamak ve görüntüsünü anlatmak, diferansiyelinin her teğet düzlemi kendi içine gönderdiğini göstermek;
- şekil operatörünün öz-eşlenik olduğunu ispatlamak ve ikinci temel formun $e$, $f$, $g$ katsayılarını bir haritada hesaplamak;
- yüzey üzerindeki bir eğrinin normal eğriliğini bulmak, Meusnier teoremini ispatlamak ve kullanmak;
- bir noktadaki asli eğrilikleri ve asli doğrultuları bulmak, Euler formülünü ispatlamak ve göbek noktalarını tanımak;
- bir eğrinin eğrilik çizgisi ya da asimptotik eğri olup olmadığına karar vermek, noktaları eliptik, hiperbolik, parabolik ya da düzlemsel diye sınıflandırmak ve Dupin göstergesini çizmek;
- Weingarten denklemlerini türetmek, dönel yüzeylerin ve simidin asli eğriliklerini hesaplamak ve bunları herhangi bir harita için bilgisayarla hesaplamak.

## Ön koşullar

Bölüm 3'teki regüler yüzeyleri bilmeniz gerekir: teğet düzlem (@def:rsf-tangent-plane), bir dönüşümün diferansiyeli (@def:rsf-differential), birim normal alanlar ve yönlendirme (@def:rsf-orientable). Ayrıca Bölüm 4'teki birinci temel formu ve $M$ matrisini (@eq:ffm-matrix) bilmeniz gerekir. N2'den bir eğrinin [[curvature|eğriliği]] ile [[osculating-circle|oskülatör çemberini]], [[hessian-matrix|Hesse matrisini]] ve ikinci mertebeden Taylor formülünü (@thm:taylor-second-order-rn), ayrıca Bölüm 1'deki gibi [[frenet-frame|Frenet çatısını]] bilmeniz gerekir. A1'den [[quadratic-form|kuadratik formlar]], [[symmetric-matrix|simetrik matrisler]] için [[spectral-decomposition|spektral teorem]] (@thm:spectral-real) ve [[rayleigh-quotient|Rayleigh bölümü]] (@thm:rayleigh) gerekir. A2'den [[self-adjoint-operator|öz-eşlenik operatörler]] (@def:cip-self-adjoint) gerekir.
