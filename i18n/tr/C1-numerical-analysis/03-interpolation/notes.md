---
title: Notlar
source: content/C1-numerical-analysis/03-interpolation/notes.md
source_hash: "9e993724"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

I. Newton, tabloların interpolasyonu için bölünmüş farkları kullandı ve @eq:itp-newton biçimi onun adını taşır. E. Waring, Lagrange biçimini 1779'da yayımladı [@waring1779]; J.-L. Lagrange onu 1795 tarihli derslerinde yeniden verdi ve biçim onun adını aldı. C. Hermite, 1878'de değerlerin ve türevlerin interpolasyonunu inceledi. C. Runge, 1901'de $1/(1 + 25 x^2)$ fonksiyonunun eşit aralıklı noktalarda interpolasyonunun ıraksadığını buldu ve yakınsama bölgesini @sec:itp-error içindeki potansiyel argümanıyla belirledi [@runge1901]. G. Faber, 1914'te hiçbir sabit düğüm ailesinin her sürekli fonksiyon için yakınsama vermediğini ispatladı. S. Bernstein ise 1912'de $\lvert x \rvert$ fonksiyonunun eşit aralıklı noktalardaki interpolasyon polinomlarının ıraksadığını göstermişti.

I. Schoenberg, spline'ları 1946'da tabloların düzeltilmesi üzerine yazdığı bir makalede tanıttı [@schoenberg1946]. J. Holladay, en küçük eğrilik özelliğini 1957'de ispatladı [@holladay1957] ve C. de Boor'un kitabı [@deboor2001] B-spline'ları standart araç hâline getirdi. Barisentrik formül eskidir, ama J.-P. Berrut ve L. N. Trefethen 2004'te onun standart hesaplama yöntemi olması gerektiğini gösterdi [@berrut2004] ve N. Higham aynı yıl onun kararlılığını ispatladı [@higham2004].

## Buradan nereye

Bölüm 4, Chebyshev polinomlarının monik polinomlar arasında en küçük büyüklüğe sahip olduğunu ispatlar. Bu, @prop:itp-weights-chebyshev içindeki $2^{1 - n}$ sınırını açıklar. Bölüm 4 ayrıca @fig:itp-convergence içindeki $\rho^{-n}$ hızını ispatlar. Bölüm 5, periyodik fonksiyonları trigonometrik polinomlarla interpole eder ve Chebyshev interpolasyon polinomlarını FFT ile hesaplar. Bölüm 6, interpolasyon polinomunun integralini alır: Newton-Cotes kuralları eşit aralıklı düğümleri, Gauss kuralları ise @eq:itp-hermite-error Hermite hata formülünü kullanır. Bölüm 7, spline'ın üç köşegenli sistemini çözer. Bölüm 11, diferansiyel denklemler için Adams yöntemlerini geçmiş değerlerin interpolasyonundan kurar.

## Başka kitaplar

Trefethen [@trefethen2019], Chebyshev interpolasyonunu, barisentrik formülü, Lebesgue sabitlerini ve potansiyel bakış açısını programlarla birlikte kısa bölümlerde ele alır; @sec:itp-error ve @sec:itp-runge onun anlatımını izler. Süli ve Mayers [@suli2003], interpolasyonun ve spline'ların klasik teorisini tam ispatlarla verir. De Boor [@deboor2001], spline'lar üzerine standart kitaptır.
