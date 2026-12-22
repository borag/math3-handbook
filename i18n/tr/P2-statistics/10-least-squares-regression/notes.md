---
title: Notlar
source: content/P2-statistics/10-least-squares-regression/notes.md
source_hash: "a54bafce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Adrien-Marie Legendre, en küçük kareler yöntemini 1805'te, kuyruklu yıldızların yörüngeleri üzerine yazdığı bir kitabın dokuz sayfalık ekinde yayımladı [@legendre1805]. Aritmetik ortalamanın ve ağırlık merkezinin yöntemin özel hâlleri olduğunu belirtti. Carl Friedrich Gauss 1809'da yönteme olasılıksal bir gerekçe verdi ve yöntemi 1795'ten beri kullandığını söyledi. Bu söz, önceliğe ilişkin bir tartışma başlattı [@gauss1809; @stigler1981]. Stephen Stigler'in tarihi, yöntemin ve karşılanışının hikâyesini anlatır [@stigler1986].

Francis Galton, 205 orta ebeveynin 928 yetişkin çocuğunun boylarında regresyon etkisini buldu: “yavrunun boy sapması, ortalama olarak, orta ebeveyninin boy sapmasının üçte ikisidir” [@galton1886]. Bunu ortalamaya doğru gerileme olarak adlandırdı ve regresyon sözcüğü yöntemle birlikte kaldı.

@sec:ols-diagnostics içindeki tanılar 1970'lerden gelir. Francis Anscombe, bir uyumun çizilmesi gerektiğini göstermek için dört veri kümesini 1973'te yayımladı [@anscombe1973]. R. Dennis Cook, her noktanın en küçük kareler kestirimine katkısını güven elipsoitlerine dayanarak ölçen uzaklığını 1977'de tanıttı [@cook1977]. David Hoaglin ve Roy Welsch 1978'de şapka matrisini inceledi ve adını John Tukey'e atfetti [@hoaglin1978].

Arthur Hoerl ve Robert Kennard, ridge regresyonunu 1970'te önerdi: $X^{\mathsf T}X$ matrisinin köşegenine küçük pozitif nicelikler eklenir [@hoerl1970]. Bu niceliği, kestirimlerin $\lambda$'ya göre çizildiği ve ridge izi dedikleri bir grafikle seçtiler. Mervyn Stone, çapraz doğrulamayı 1974'te hem bir öngörücü seçmenin hem de onu değerlendirmenin yolu olarak anlattı [@stone1974]. Alston Householder, yansımalarla üçgenleştirmeyi 1958'de tanıttı [@householder1958]. Gene Golub bunu 1965'te en küçük kareler problemlerini normal denklemler olmadan çözmek için kullandı [@golub1965b].

## Buradan nereye

Bölüm 11, varyans analizini gösterge sütunları üzerinde bir regresyon olarak yazar ve iç içe iki modeli bir $F$ testiyle karşılaştırır. Bölüm 12, $\hat{\boldsymbol{\beta}}$ kestiricisinin en iyi doğrusal yansız kestirici olduğunu ispatlar, korelasyonlu hatalar için genelleştirilmiş en küçük kareleri geliştirir ve doğrusal bir hipotezin $F$ testini Cochran teoreminden türetir. Uyumlarını bu bölümün paketiyle hesaplar. Sütun sayısının satır sayısından fazla olduğu, en küçük karelerin başarısız olduğu ve ridge gibi cezaların gerektiği regresyon, yüksek boyutlu istatistiğe aittir.

## Başka kitaplar

Freedman, Pisani ve Purves (2007), serpilme grafiklerini ve regresyon doğrularını, öngörü ve nedenle ilgili birçok uyarıyla birlikte okur [@freedman2007]. Golub ve Van Loan (2013) ile Trefethen ve Bau (1997), QR'yi, tekil değer ayrışımını ve en küçük kareler problemlerinin koşullanmasını ele alır [@golubvanloan2013; @trefethenbau1997]. Efron ve Hastie (2016), ridge regresyonunu ve çapraz doğrulamayı modern hesaplamanın çerçevesine yerleştirir [@efron2016]. Wasserman (2004), bu bölümün konularını tek bir bölümde işler [@wasserman2004].

## Lean

@thm:ols-estimator-formula ispatı, ortogonal izdüşümün bir alt uzaya olan uzaklığı en küçük yaptığını kullanır. Mathlib bunu `Submodule.norm_eq_iInf_iff_real_inner_eq_zero` olarak, $\operatorname{rank}(X^{\mathsf T}X) = \operatorname{rank} X$ rank koşulunu ise `Matrix.rank_transpose_mul_self` olarak ifade eder. @prop:ols-hat-properties için $H^2 = H$, `IsIdempotentElem` yüklemidir ve iz adımı `Matrix.trace_mul_comm` ile yapılır. Mathlib, iki gerçek rastgele değişkenin kovaryansını `ProbabilityTheory.covariance` olarak tanımlar. @thm:ols-moments teoreminin matris biçimi, elemanlar üzerinde bir sarmalayıcı gerektirir. `Math3/P2/Ch10LeastSquares.lean` adlı bir Lean modülü bunları ispatlayabilir; ayrıca Mathlib'de karşılığı olmayan @thm:ols-normal-inference, @thm:ols-loocv-shortcut ve @thm:ols-ridge-mse teoremlerini de ispatlayabilir.
