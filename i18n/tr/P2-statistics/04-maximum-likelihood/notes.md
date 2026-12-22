---
title: Notlar
source: content/P2-statistics/04-maximum-likelihood/notes.md
source_hash: "eae2f72e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Verileri en olası kılan parametreyi seçme fikri, kendi adından daha eskidir. Stephen Stigler bu fikrin izini Lagrange, Daniel Bernoulli, Euler, Laplace ve Gauss'un çalışmalarında sürer. Bu matematikçiler fikri “her zaman bugün onaylayacağımız yollarla olmasa da” araştırmışlardır [@stigler2007]. R. A. Fisher sayısal yöntemi ilk olarak 1912'de sundu ve en çok olabilirlik yöntemini 1922'de ortaya koydu [@fisher1922; @aldrich1997]. John Aldrich, Fisher'ın o on yıl boyunca yöntem için öne sürdüğü değişen gerekçeleri izler. Ayrıca Fisher'ın yöntemin çevresinde kurduğu kavramları (bunların arasında olabilirlik, yeterlilik, etkinlik ve bilgi vardır) ve terk ettiği yaklaşımları (bunların arasında ters olasılık vardır) ele alır [@aldrich1997].

Fisher, @sec:mle-cramer-rao içindeki sınırı da kendi biçiminde verdi. Stigler, Fisher'ın bilgi eşitsizliğini çıkarışının varyans analizi üzerindeki çalışmasından doğduğunu gösterir. Stigler ayrıca 1930 tarihli, yayımlanmamış bir nitelemeyi de sunar. Fisher bu nitelemede tutarlılık ve etkinlik için koşulları sıralamıştır [@stigler2007]. @thm:mle-cramer-rao biçimindeki sınır, Cauchy-Schwarz eşitsizliğiyle ispatlanmış hâliyle, 1945'te C. R. Rao'ya aittir. Harald Cramér bunu 1946 tarihli kitabında bağımsız olarak buldu. Georges Darmois ve Maurice Fréchet de benzer sonuçlara ulaşmıştı [@rao1945; @cramer1946; @kannan2021].

Abraham Wald, 1949'da en çok olabilirlik kestiricisinin tutarlılığını genel koşullar altında ispatladı [@wald1949]. Solomon Kullback ve Richard Leibler, @sec:mle-consistency içindeki ıraksamayı 1951'de “On information and sufficiency” başlıklı bir makalede inceledi [@kullback1951]. James Reeds 1985'te şunu gösterdi: Cauchy konum modelinde, olabilirliğin global olmayan yerel maksimumlarının sayısı limitte, ortalaması $\frac1\pi$ olan Poisson dağılımına sahiptir [@reeds1985]. Arthur Dempster, Nan Laird ve Donald Rubin 1977'de EM algoritmasına genel biçimini ve adını verdi. Ayrıca adımlarının olabilirliği hiçbir zaman azaltmadığını ispatladılar [@dempster1977].

## Buradan nereye

Bölüm 5, @sec:mle-standard-errors içindeki standart hataları güven aralıklarına dönüştürür. Bölüm 6, olabilirlik oranını test kurmak için kullanır ve profil aralığındaki 1.92 sayısını açıklar. Bölüm 7, olabilirliğe bir önsel dağılım ekler ve Bayes kestiricilerini elde eder. Bu, Fisher'ın geride bıraktığı yoldur. Bölüm 10, regresyon doğrularını en küçük kareler yöntemiyle uydurur; hatalar normal olduğunda bu yöntem en çok olabilirlik yöntemiyle aynıdır. P7, bu bölümün asimptotik teorisini yerel asimptotik normallikle birlikte genel olarak ele alır. P5, Kullback-Leibler ıraksamasını bilgi teorisinin bir parçası olarak inceler.

## Başka kitaplar

Lehmann ve Casella (1998), bu bölümün teorisini çok parametreli sınırlar dahil, tam düzenlilik koşullarıyla verir [@lehmann1998]. Wasserman (2004) bunu iki kısa bölümde işler [@wasserman2004]. Van der Vaart (1998), M-kestiricilerle birlikte tutarlılığı ve asimptotik normalliği genel olarak ispatlar [@vandervaart1998]. Efron ve Hastie (2016), en çok olabilirliği modern hesaplamanın bağlamına yerleştirir [@efron2016]. Stigler'in yöntemin tarihi üzerine makalesi tek başına da güzel bir okumadır [@stigler2007].

## Lean

Mathlib, @def:mle-kl içindeki ıraksamayı ölçüler için `InformationTheory.klDiv` olarak tanımlar ve değerleri $[0, \infty]$ içindedir. Sonlu ölçüler için $\nu(\text{univ}) - \mu(\text{univ})$ düzeltmesini ekler. Bu düzeltme olasılık ölçülerinde 0'dır. @thm:mle-gibbs içindeki negatif olmama, `InformationTheory.integral_llr_add_sub_measure_univ_nonneg` lemmasıdır ve eşitlik durumu `InformationTheory.klDiv_eq_zero_iff` ile verilir. @thm:mle-cramer-rao ispatındaki Cauchy-Schwarz adımı, $p = q = 2$ ile `integral_mul_le_Lp_mul_Lq_of_nonneg` sonucundan çıkar. Mathlib'de henüz olabilirlik, skor ya da Fisher bilgisi yoktur. Bir Lean modülü, yoğunlukları olan parametrik bir ölçü ailesi için @def:mle-likelihood içindeki olabilirliği tanımlayabilir. Ayrıca @thm:mle-information-identity, @thm:mle-cramer-rao, @thm:mle-consistency ve @thm:mle-asymptotic-normal teoremlerini açık düzenlilik koşulları altında ispatlayabilir.
