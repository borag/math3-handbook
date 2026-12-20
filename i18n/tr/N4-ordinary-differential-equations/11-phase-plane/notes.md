---
title: Notlar
source: content/N4-ordinary-differential-equations/11-phase-plane/notes.md
source_hash: "f23ef53c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Henri Poincaré, bir diferansiyel denklemle tanımlanan eğriler üzerine yazdığı makaleyi 1881'den 1886'ya kadar dört bölüm hâlinde yayımladı [@poincare1881a]. $\frac{dy}{dx} = \frac{Y(x, y)}{X(x, y)}$ denklemini çözmeden, çözümleri hakkında neler söylenebileceğini sordu. Tekil noktaları buldu ve türlerini adlandırdı: eyer (col), düğüm (nœud), odak (foyer) ve merkez (centre). Ayrıca kapalı bir eğrinin indisini, alanın o eğri boyunca yaptığı dönüş sayısı olarak tanımladı. İndisle, integral eğrisi olan bir kapalı eğrinin, indisleri toplamı $1$ olan tekil noktaları çevrelediğini ispatladı. Bu, @thm:phpl-orbit-encloses teoreminin ifadesidir. Makale ayrıca, Bölüm 12'nin konusu olan limit çevrimleri de ortaya koydu.

Ivar Bendixson, Poincaré'nin sorularını 1901 tarihli uzun bir makalede ele aldı [@bendixson1901]. Sonuçları arasında adını taşıyan ölçüt vardır: $\frac{\partial X}{\partial x} + \frac{\partial Y}{\partial y}$ diverjansının tek bir işareti koruduğu bir bölgede kapalı integral eğrisi yoktur. Onun ispatı, burada $B = 1$ için verilen, Green teoremini kullanan ispattır. Henri Dulac, 1937 tarihli kısa bir notta, diverjansı almadan önce alanı bir fonksiyonla çarptı [@dulac1937]. Bu, @thm:phpl-dulac teoremidir. Böyle bir çarpanı aramak bir sanattır ve @ex:phpl-dulac-lv, bir ilk integralin integrasyon çarpanının doğal ilk tahmin olduğunu gösterir.

Alfred Lotka, 1925 tarihli fiziksel biyoloji kitabının sekizinci bölümünde bir konak ile bir asalağı inceledi [@lotka1925]. @def:phpl-lotka-volterra tanımındaki iki denklemi yazdı, integral eğrilerinin kapalı olduğunu buldu ve küçük salınımların periyodunu hesapladı. Vito Volterra aynı denklemlere bağımsız olarak ulaştı. Damadı, biyolog Umberto D'Ancona, balıkçılığın az olduğu Birinci Dünya Savaşı sırasında Adriyatik limanlarının avlarında yırtıcı balıkların payının arttığını bulmuştu. Volterra bunu modelle açıkladı. 1926 tarihli Nature notu üç yasa ortaya koyar [@volterra1926]. Nüfuslar periyodik olarak değişir. Bir periyot üzerindeki ortalamaları başlangıç değerlerine bağlı değildir. Her iki türü sayılarıyla orantılı olarak azaltan balıkçılık, avın ortalamasını yükseltir ve yırtıcıların ortalamasını düşürür. @exr:phpl-volterra-paper bunları adım adım işler.

Dönen teğetler teoremi, @lem:phpl-hopf, bir inanç olarak, ispatından çok daha eskidir. Heinz Hopf onu 1935'te, bir parametre çiftini kiriş doğrultusuna götüren dönüşümle ispatladı [@hopf1935]. Bu, @exr:phpl-hopf ispatıdır.

## Buradan nereye

Bölüm 12 düzlemdeki yörüngelerin limit kümelerini inceler. Poincaré ve Bendixson teoremi, limit kümesinde denge noktası bulunmayan sınırlı bir yarı yörüngenin kapalı bir yörüngeye yakınsadığını söyler. @sec:phpl-nullclines kısmındaki gibi sıfır eğimli eğrilerden kurulan tuzak bölgeleriyle, van der Pol ve Liénard denklemlerinin limit çevrimleri olduğunu ispatlar. Bu bölümdeki indis ve Dulac ölçütü, bu çevrimlerin nerede bulunabileceğini sınırlar. G1 ve G2 ciltleri indisi, bir çemberden bir çembere giden dönüşümün derecesi olarak ele alır. Poincaré-Hopf teoremini ispatlar: kapalı bir yüzey üzerindeki bir vektör alanının indisleri toplamı, yüzeyin Euler karakteristiğine eşittir. G3 cildi dönen teğetler teoremini köşeli eğriler için ispatlar. N10, düzlemdeki akışları ailelerle inceler. Burada, bir odağın kararlılığını yitirip bir limit çevrimin doğduğu Hopf çatallanması ve portrelerin yapısal kararlılığı yer alır.

## Başka kitaplar

[@strogatz2018, Bölüm 6 ve 7], faz düzlemini bu bölümün düzeyinde, birçok modelle işler. Bölüm 6'da sıfır eğimli eğriler, korunumlu ve tersinir sistemler, sarkaç ve bir eğrinin indisi vardır. Bölüm 7'de gradyan sistemleri, Lyapunov fonksiyonları ve Dulac ölçütüyle kapalı yörüngeler dışlanır. [@hirsch2013, Bölüm 9 ve 11], sıfır eğimli eğrileri, gradyan ve Hamilton sistemlerini, sonra da biyolojideki uygulamalar olarak av ve yırtıcı sistemlerini ve rekabet eden türleri verir. [@teschl2012, Bölüm 7], Poincaré ve Bendixson teoreminden önce ekolojiden ve elektrik mühendisliğinden gelen düzlemsel sistemleri işler.

Mathlib'de faz portreleri, bir vektör alanının indisi ve Bendixson ile Dulac ölçütü yoktur. Diverjans teoremi `MeasureTheory.integral_divergence_of_hasFDerivWithinAt_off_countable` kutular üzerinde geçerlidir ve bu, kapalı bir yörüngenin içi için yeterli değildir. @exr:phpl-lean ispatı `HasDerivAt.pow`, `HasDerivAt.cos` ve `is_const_of_deriv_eq_zero` kullanır [@mathlib2026].
