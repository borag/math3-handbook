---
title: Notlar
source: content/C1-numerical-analysis/09-eigenvalue-computation/notes.md
source_hash: "b3e83ef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

C. G. J. Jacobi, 1846'da gezegenler teorisinden gelen simetrik bir matrisin özdeğerlerini düzlem dönmeleriyle hesapladı [@jacobi1846]; bu, bölümdeki yöntemlerin zaman bakımından ilkidir. R. von Mises ve H. Pollaczek-Geiringer, 1929'da denklemler için pratik yöntemlere ayrılmış bir makalede kuvvet yöntemini anlattı [@misespollaczek1929]. Ters yineleme ve Rayleigh bölümü 1940'larda ve 1950'lerde kullanıldı. A. M. Ostrowski, 1957'de başlayan bir makale dizisinde simetrik matrisler için Rayleigh bölümü yinelemesinin kübik yakınsadığını ispatladı [@ostrowski1957]. F. L. Bauer ve C. T. Fike, 1960'ta bozulmuş bir matrisin özdeğerleri için kendi sınırlarını verdi [@bauerfike1960].

A. S. Householder, 1958'de yansımaların bir matrisi nasıl üçgenleştirdiğini gösterdi [@householder1958]. Aynı yansımalar simetrik bir matrisi üç köşegenli biçime indirger. Bundan sonra Sturm sayımı ve ikiye bölme yöntemi özdeğerleri bulur. İngiltere'de J. G. F. Francis [@francis1961; @francis1962] ve Sovyetler Birliği'nde V. N. Kublanovskaya [@kublanovskaya1962], QR algoritmasını 1960 dolaylarında birbirinden bağımsız olarak buldu. QR algoritması, H. Rutishauser'in üçgen çarpanlar kullanan ve başarısız olabilen LR algoritmasının yerini aldı. Francis ayrıca örtük çift kaydırmayı verdi. J. H. Wilkinson bütün bu yöntemleri 1965 tarihli kitabında inceledi [@wilkinson1965]. 1968'de, kendi kaydırmasıyla çalışan QR algoritmasının simetrik bir üç köşegenli matris üzerinde her zaman yakınsadığını ispatladı [@wilkinson1968].

I. J. Good, 1961'de meslektaş matrisini tanıttı [@good1961]. G. H. Golub ve J. H. Welsch, 1969'da Gauss kurallarını özdeğerlerden hesapladı [@golub1969]. A. Edelman ve H. Murakami, 1995'te eşlik matrisi üzerinden bulunan köklerin katsayılara göre geriye doğru kararlı olduğunu gösterdi [@edelmanmurakami1995].

## Buradan nereye

C3 cildi, Sayısal Doğrusal Cebir, özdeğer problemini bütün ayrıntılarıyla ele alır. Örtük QR adımını ispatlar; simetrik üç köşegenli matrisler için böl ve yönet yöntemini ve diğer hızlı yöntemleri, ayrıca Golub ve Kahan yöntemiyle tekil değer ayrışımını verir. Oradaki Lanczos ve Arnoldi yöntemleri, büyük bir seyrek matrisin birkaç özdeğerini Bölüm 8'deki Krylov uzaylarından bulur. Bölüm 12, bir diferansiyel denklem sisteminin katı olup olmadığına karar vermek için Jacobi matrisinin özdeğerlerini kullanır.

## Başka kitaplar

Parlett [@parlett1998], simetrik problem üzerine standart kitaptır. Rayleigh bölümü yinelemesi, QR ve ikiye bölme için tam ispatlar içerir. Wilkinson [@wilkinson1965], bütün klasik yöntemlerin hata analizi için hâlâ temel kaynaktır. Trefethen ve Bau [@trefethenbau1997], Ders 24 ile 31 arasında kısa ve açık bir anlatım sunar. Golub ve Van Loan [@golubvanloan2013] ise algoritmaları maliyetleriyle birlikte verir.
