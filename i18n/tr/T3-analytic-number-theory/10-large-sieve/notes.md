---
title: "Notlar"
source: content/T3-analytic-number-theory/10-large-sieve/notes.md
source_hash: "7d72a5d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Yu. V. Linnik büyük eleği 1941'de üç sayfalık bir notta yayımladı [@linnik1941]. A. Rényi 1948'de onu, 4'ten başlayarak her çift sayının bir asal ile asal çarpanlarının sayısı sınırlı olan bir sayının toplamı olduğunu göstermek için kullandı [@renyi1948]. E. Bombieri 1965'te karakterler için güçlü bir biçimi, ondan da Bölüm 11'in teoremini ispatladı [@bombieri1965]. H. Davenport ve H. Halberstam eşitsizliği, en küçük uzaklığı verilen keyfî noktalar için ifade etti [@davenporthalberstam1966b]. P. X. Gallagher, Kısım 10.2'nin kısa ispatını buldu [@gallagher1967]. H. L. Montgomery ve R. C. Vaughan keskin biçimleri ispatladı [@montgomeryvaughan1973; @montgomeryvaughan1974].

V. Brun, Eratosthenes kalburunu 1915'te ikiz asallar için kullandı [@brun1915]. E. C. Titchmarsh 1930'da Brun'un yöntemini bir aritmetik dizideki asallar için kullandı [@titchmarsh1930].

## Buradan nereye

Bölüm 11, Bombieri ve Vinogradov teoremi için @thm:anls-bilinear ve @thm:anls-brun-titchmarsh teoremlerini kullanır. Bölüm 12, $\zeta(s)$'nin sıfırları için ortalama değerleri kullanır.

## Başka kitaplar

[@montgomery1978] eşitsizlik, ispatları ve sabitleri üzerine bir derlemedir. [@davenport2000, Bölüm 27] kısadır ve Kısım 10.2-10.5'e yakındır. [@iwanieckowalski2004, Bölüm 7] genel ilkeyi ve karakterlerin yerinde başka birçok aileyi içerir.

Mathlib'de [@mathlib2026], normu aynı olan, bir doğrusal dönüşümün eşlenik operatörü `ContinuousLinearMap.adjoint` vardır. Bu, genel hâliyle @lem:anls-duality lemmasıdır. Orada Selberg eleği de `SelbergSieve` olarak vardır. Büyük elek eşitsizliğini orada bulamadık. Bu bölüm için bir Lean modülü `Math3/T3/Ch10LargeSieve.lean` olurdu. Orada yeni olanlar @thm:anls-additive ve @thm:anls-brun-titchmarsh olurdu.
