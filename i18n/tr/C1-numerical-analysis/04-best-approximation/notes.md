---
title: Notlar
source: content/C1-numerical-analysis/04-best-approximation/notes.md
source_hash: "6d43af7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

P. L. Chebyshev, en iyi düzgün yaklaşım problemini 1854'te, buhar makinelerinin mafsal mekanizmaları üzerine yaptığı bir çalışmada ortaya attı [@chebyshev1854]. Bugün adını taşıyan polinomları, en küçük büyüklüğe sahip monik polinomlar olarak buldu ve işaret değişimi özelliğini ifade etti. Eşit salınım teoreminin tam ispatları daha sonra geldi: P. Kirchberger 1902'de, É. Borel 1905'te ispat verdi. C.-J. de la Vallée Poussin, @prop:bap-de-la-vallee-poussin içindeki alt sınırı verdi. A. Haar 1918'de, bir alt uzay için en iyi düzgün yaklaşımları tek yapan koşulu buldu [@haar1918].

A.-M. Legendre polinomlarını 1785'te, küremsi cisimlerin çekimi üzerine yaptığı bir çalışmada tanıttı. D. Hilbert, @def:bap-hilbert içindeki matrisi 1894'te, Legendre polinomları üzerine yazdığı bir makalede inceledi [@hilbert1894]. E. Remez değiş tokuş algoritmasını 1934'te yayımladı [@remez1934]. S. Bernstein 1914'te $n E_n(\lvert x \rvert)$ ifadesinin $0.2802$ civarında bir sabite yakınsadığını ispatladı ve onun elipsleri @thm:bap-analytic-decay içindeki hızları betimler. C. Clenshaw toplama yöntemini 1955'te verdi [@clenshaw1955]. O sırada Chebyshev katsayı tabloları, National Physical Laboratory'nin başlıca aracıydı.

## Buradan nereye

Bölüm 5, @eq:bap-coeff-sum içindeki Chebyshev katsayılarını hızlı Fourier dönüşümüyle hesaplar. Bölüm 6, Legendre polinomlarının sıfırlarını Gauss kuadratürünün düğümleri olarak, Chebyshev serisini de Clenshaw-Curtis kuadratürünün temeli olarak kullanır. Bölüm 8, eşlenik gradyan yönteminin hızını sınırlamak için @thm:bap-chebyshev-minimal içindeki en küçüklük özelliğini kullanır. Bölüm 9, bir Chebyshev serisinin köklerini “meslektaş matrisi”nin (colleague matrix) özdeğerleri olarak bulur.

## Başka kitaplar

Trefethen [@trefethen2019], Chebyshev serilerini, katsayıların azalmasını, en iyi yaklaşımı ve Remez algoritmasını programlarla birlikte kısa bölümlerde ele alır; @sec:bap-series ve @sec:bap-near-best onun anlatımını izler. Süli ve Mayers [@suli2003], maksimum normunda ve 2-normunda en iyi yaklaşımın klasik teorisini, ortogonal polinomlar ve tam ispatlarla verir.
