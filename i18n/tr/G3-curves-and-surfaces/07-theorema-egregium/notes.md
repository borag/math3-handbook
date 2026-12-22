---
title: Notlar
source: content/G3-curves-and-surfaces/07-theorema-egregium/notes.md
source_hash: "53b46a9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss'un 1827 tarihli Disquisitiones adlı eseri bu bölümün teoremini içerir [@gauss1827]. 11. maddede eğrilik ölçüsünü $E$, $F$, $G$ ve bunların birinci ve ikinci türevleriyle yazar (@exr:egr-gauss1827). 12. maddede formülün yalnızca çizgi elemanının ifadesine ihtiyaç duyduğunu, noktaların uzaydaki koordinatlarına ihtiyaç duymadığını belirtir. Bir yüzey bir başka yüzey üzerine açılırsa karşılıklı elemanların uzunlukları aynı olur, bu yüzden $E$, $F$, $G$ aynı kalır. Kendi sözleri şöyledir: “Formula itaque art. praec. sponte perducit ad egregium Theorema.” Yani önceki maddenin formülü kendiliğinden çok seçkin bir teoreme götürür. Latince teoremi şöyledir: “Si superficies curva in quamcunque aliam superficiem explicatur, mensura curvaturae in singulis punctis invariata manet”. Türkçesi şudur: eğri bir yüzey herhangi bir başka yüzey üzerine açılırsa, eğrilik ölçüsü her noktada aynı kalır. Ayrıca her sonlu parçanın integral eğriliğinin de aynı kaldığını ve geometricilerin incelediği tek durum olan düzlem üzerine açılabilen yüzeylerin bunun özel bir hâli olduğunu ekler.

Francesco Brioschi, @eq:egr-brioschi determinant biçimini 1852'de Barnaba Tortolini'ye yazdığı kısa bir mektupta buldu [@brioschi1852]. Determinantlar üzerinde çalışıyordu ve iki determinantın çarpımı kuralının Gauss'un ifadesini doğrudan verdiğini gördü (@exr:egr-brioschi1852). Christoffel sembolleri adını, onları 1869'da herhangi bir sayıda değişkenli kuadratik formlar için tanıtan Elwin Christoffel'den alır.

Codazzi ve Mainardi denklemlerinin üç bulucusu vardır. Karl Peterson onları 1853'te Dorpat'taki tezinde buldu ve tez onlarca yıl bilinmedi. Gaspare Mainardi onları 1856'da yayımladı [@mainardi1856]. Delfino Codazzi onları, Paris Akademisi'nin 1860 ödülü için sorduğu uygulanabilir yüzeyler sorusuna verdiği cevapta kullandı ve 1868'de tam bir türetimle bastı [@codazzi1868]. Bu makalenin sonunda Ossian Bonnet'nin denklemleri ortogonal koordinatlar için geometrik bir ispatla 1863'te yayımladığını belirtir (@exr:egr-codazzi1868). Bonnet'nin uygulanabilir yüzeyler üzerine makalesi 1865 ve 1867'de iki parça hâlinde çıktı [@bonnet1867]. Bu makalede Gauss ve Codazzi-Mainardi denklemlerini sağlayan iki formun, yüzeyi uzaydaki konumu farkıyla belirlediğini ispatladı (@exr:egr-bonnet1867).

Ferdinand Minding 1839'da, verilen iki yüzeyin birbirine bükülüp bükülemeyeceğine nasıl karar verilebileceğini sordu [@minding1839]. Karşılıklı noktalarda eğriliğin eşit olması, Theorema Egregium gereğince gereklidir. @prop:egr-same-k-not-isometric bunun yeterli olmadığını gösterir ve Bölüm 12, sabit eğrilikli yüzeyler için Minding'in cevabını ispatlar. Riemann, @sec:egr-intrinsic içindeki içsel bakış açısını, geometrinin hipotezleri üzerine 1854 tarihli dersinde herhangi bir sayıda boyuta taşıdı.

## Buradan nereye

Bölüm 8, Christoffel sembollerini jeodezik denkleminde kullanır. Bu semboller içseldir, bu yüzden jeodezikler de içseldir ve Bölüm 8, $K = 0$ olan her yüzeyin yerel olarak düzleme izometrik olduğunu ispatlar. Bölüm 9 ve 10, Gauss-Bonnet teoreminde $K$'yi bölgeler ve kompakt yüzeyler üzerinde integre eder. $\iint K\,dA$ içsel olduğundan, onun ölçtüğü Euler karakteristiği de içseldir. Bölüm 11, minimal yüzeylerle izotermal koordinatlarda çalışır; orada @eq:egr-isothermal onların eğriliğini verir. Bölüm 12, sabit eğrilikli kompakt bir yüzeyin küre olduğunu ispatlamak için Codazzi-Mainardi denklemlerini, $\theta_{uv} = \sin\theta$ denklemini $K = -1$ olan yüzeylere dönüştürmek için de Bonnet teoremini kullanır. G8'de Gauss eğriliği, bir Riemann manifoldunun Riemann eğrilik tensörü olur. Gauss denklemi o zaman bir alt manifoldun eğriliğini çevresindeki uzayın eğriliğiyle karşılaştırır ve Codazzi denklemi ikinci formun nasıl değiştiğini anlatır.

## Başka kitaplar

[@docarmo2016, Kısım 4-3], Christoffel sembollerini, Gauss denklemini ve Codazzi-Mainardi denklemlerini türetir ve Theorema Egregium'u ispatlar. Bölüm 4'ün eki, varlık kısmıyla birlikte Bonnet teoremini ispatlar. [@pressley2010, Bölüm 10], Gauss ve Codazzi-Mainardi denklemlerini ve Theorema Egregium'u ispatlar ve sabit Gauss eğrilikli yüzeyleri ele alır. Mathlib, $3 \times 3$ bir determinantın açılımını `Matrix.det_fin_three` olarak ve çarpım kuralını `Matrix.det_mul` olarak içerir; Brioschi'nin kullandığı kural budur [@mathlib2026]. Theorema Egregium'u ifade etmez.
