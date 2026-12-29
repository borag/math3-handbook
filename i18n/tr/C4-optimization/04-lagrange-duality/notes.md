---
title: Notlar
source: content/C4-optimization/04-lagrange-duality/notes.md
source_hash: "8109cc6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. Lagrange mekaniğinde denklemlerin çarpanlarını kullandı [@lagrange1788]; dual problem bunlardan çok daha sonra doğdu. J. von Neumann 1928'de oyunlar için minimaks teoremini ispatladı [@vonneumann1928a]. Doğrusal programların dualitesi ise 1947'de onun G. Dantzig ile yaptığı görüşmelerden çıktı. W. Fenchel 1949'da eşleniği tanımladı ve eşleniğin eşleniğinin kapalı dışbükey bir fonksiyonu geri verdiğini ispatladı [@fenchel1949]. $f + g$ için dualite, onun 1951'de Princeton'da verdiği derslerin notlarındadır [@fenchel1953]. R. T. Rockafellar dışbükey analizi eşlenikler ve optimal değer fonksiyonu üzerine kurdu; kitabı, pertürbasyonları dualleri türetmenin standart yolu hâline getirdi [@rockafellar1970]. E. T. Jaynes 1957'de en büyük entropiyi bir çıkarım kuralı olarak önerdi [@jaynes1957]. B. Boser, I. Guyon ve V. Vapnik 1992'de en geniş şerit için çekirdekleri kullandı. C. Cortes ve V. Vapnik 1995'te yumuşak marjini ekledi [@cortes1995] ve J. Platt bunun duali için çiftler yöntemini verdi [@platt1998].

## Buradan nereye

Bölüm 5 doğrusal programlar için güçlü dualiteyi Slater koşulu olmadan ispatlar ve simpleks yöntemi primal ve dual çözümleri birlikte hesaplar. Bölüm 9, bölüntüleme problemi için en iyi sınırı veren yarı tanımlı bir programın dualini ele alır; iç nokta yöntemleri bir primal ve bir dual yol izler. Bölüm 10, lasso problemini proksimal yöntemlerle çözer ve durmak için dualite boşluğunu bir test olarak kullanır. Ayrıca pürüzsüz dualler üzerinde gradyan yöntemlerini çalıştırır.

## Başka kitaplar

S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 5] pek çok problemin dualini çıkarır ve $\mathcal{G}$ kümesiyle geometrik resmi verir. R. T. Rockafellar [@rockafellar1970, Kesim VI] Lagrange ve Fenchel dualitesini optimal değer fonksiyonundan geliştirir. J.-B. Hiriart-Urruty ve C. Lemaréchal [@hiriarturruty1993] dualiteyi, pürüzsüz olmayan dual fonksiyonlar için yöntemlerle birlikte ele alır.
