---
title: "Notlar"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/notes.md
source_hash: "ff047840"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Johann Bernoulli bir yüzeyin iki noktası arasındaki en kısa çizgiyi sordu ve genç Euler bir diferansiyel denklemle cevap verdi. Bir jeodeziğin eski adı en kısa çizgidir ve Gauss 1828'de bu adı kullandı. İncelemesinin 15\. maddesinde, bir noktadan çıkan eşit uzunluktaki en kısa çizgilerin uçlarının, bütün bu çizgilere normal olan bir eğri oluşturduğunu ispatlar [@gauss1827]. Bu, bir yüzey için @thm:rgeo-gauss-lemma teoremidir. İki ispat verir. Birincisi bizimki gibi bir hesaptır, ikincisi ise hesap gerektirmez: başlangıçta aralarında sonsuz küçük bir açı olan en kısa çizgiler arasındaki iki yolun uzunluklarını karşılaştırır.

Jacobi, Königsberg'de dinamik üzerine dersler verdi ve Clebsch dersleri onun ölümünden sonra yayıma hazırladı [@jacobi1866]. Ders 6, $180^\circ$'den uzun bir büyük çemberin artık bir en kısa çizgi olmadığını söyler. Öbür yüzeyler üzerinde sınırı, bir noktadan çıkan en kısa çizgilerin zarfından bulur. Ders 28, üç eksenli bir elipsoit üzerinde kuvvetsiz hareket eden bir noktayı ele alır. Jacobi bu noktanın yolunu, her biri bir değişkenli olan iki integralle bulur. Problemin o zamana kadar çözülemez sanıldığını yazar (@exr:rgeo-ellipsoid-jacobi).

Whitehead 1932'de her noktanın küçük dışbükey komşulukları olduğunu ispatladı [@whitehead1932]. Bir koneksiyonun yollarıyla çalıştı, dolayısıyla teoremi bir metriğe ihtiyaç duymaz.

## Buradan nereye

Bölüm 5 jeodezik ailelerinin türevini, onlarla birlikte de üstel dönüşümün $0$'dan uzaktaki türevini alır. Bölüm 6, jeodeziklerin ne zaman bütün zamanlar için tanımlı olduğunu ve bir en kısa jeodeziğin ne zaman var olduğunu sorar. Bölüm 7 enerjinin ikinci türevine ve bir jeodeziğin en kısa olmaktan çıktığı noktaya bakar. Bölüm 11, @exr:rgeo-point-symmetry alıştırmasındaki izometrilerden başlar. Kısım 3.6'nın iyi örtüleri, G4'ün ve [@bott1982] kaynağının gösterdiği gibi, bir manifoldun diferansiyel formlarını topolojisine bağlar.

## Başka kitaplar

[@lee2018, Bölüm 5 ve 6] aynı sırayı izler: önce üstel dönüşüm, sonra uzaklık. [@docarmo1992, Bölüm 3] kısadır ve dışbükey komşulukları içerir. [@milnor1963] jeodezikleri, enerjinin bir yollar uzayı üzerindeki kritik noktaları olarak ele alır. [@petersen2016, Bölüm 5] jeodezikleri uzaklıkla birlikte ele alır.

Mathlib'de manifoldlar üzerinde integral eğrilerinin varlığı ve tekliği `exists_isMIntegralCurveAt_of_contMDiffAt` ve `isMIntegralCurveOn_Ioo_eqOn_of_contMDiff` adlarıyla vardır [@mathlib2026]. Bu, @thm:rgeo-geodesic-flow için ana araçtır. Bir Riemann metriğinde bir yolun uzunluğu da vardır. Jeodezikler ve bir metriğin üstel dönüşümü ise henüz yoktur.
