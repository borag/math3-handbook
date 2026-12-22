---
title: "Notlar"
source: content/A7-commutative-algebra/03-noetherian-artinian/notes.md
source_hash: "23eaa591"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Noether'in 1921 tarihli makalesi, artan zincir koşulunu idealler teorisinin temeline koydu [@noether1921]. Artin 1927'de sonlu boyutlu cebirler teorisini iki zincir koşulunu da sağlayan halkalara taşıdı. Akizuki 1935'te, azalan zincir koşulunu sağlayan, $1$ elemanlı değişmeli bir halkanın artan zincir koşulunu da sağladığını ispatladı [@akizuki1935]. 1939'da sol idealler için Hopkins ve 1940'ta sağ idealler için Levitzki, aynısını değişmeli olması gerekmeyen halkalarda ispatladı [@hopkins1939; @levitzki1940]. Cohen 1950'de, bir halkanın Noether halkası olup olmadığını asalların belirlediğini gösterdi [@cohen1950]. Makalesi ayrıca, her $I \neq 0$ ideali için $A/I$'nın Artin halkası olduğu $A$ halkalarını inceler. @thm:nart-akizuki için @eq:nart-chain zinciriyle verilen ispat, Atiyah ve Macdonald'ı izler [@atiyahmacdonald1969, Bölüm 6 ve 8].

## Buradan nereye

Bölüm 4, bu bölümün $(x^2, xy)$ ve $(x^2, xy, y^3)$ ideallerini primer parçalara ayırır ve radikali maksimal olan bir idealin primer olduğu ortaya çıkar. Bölüm 7, Krull esas ideal teoremini bir yerel Artin halkasının uzunluğuyla ispatlar. Bölüm 9, $A/\mathfrak{q}^n$'nin uzunluğunu $n$'nin bir fonksiyonu olarak inceler; @exr:nart-powers bunu bir polinom halkası için hesaplar. Oradaki dereceli halkalar bir Artin halkası üzerinde üretilir. Bölüm 11, @fig:nart-fat-points içindeki $\mathfrak{m}/\mathfrak{m}^2$ uzayını bir yerel halkanın kotanjant uzayı olarak ele alır.

Mathlib'de [@mathlib2026] bu halkalar `IsNoetherianRing` ve `IsArtinianRing`'dir. @prop:nart-stability önermesinin 3. maddesi, bölüm halkalarıyla birlikte `Polynomial.isNoetherianRing` ve `MvPolynomial.isNoetherianRing`'dir, 2. maddesi ise `IsLocalization.isNoetherianRing`'dir. Noether tümevarımı `IsNoetherian.induction`'dır. @thm:nart-cohen `IsNoetherianRing.of_prime`, @prop:nart-principal-primes ise `IsPrincipalIdealRing.of_prime`'dır. @prop:nart-primes-maximal `IsArtinianRing.isMaximal_of_isPrime` örneğidir (instance) ve nilpotent radikal `IsArtinianRing.isNilpotent_jacobson`'dır. @thm:nart-akizuki `isArtinianRing_iff_isNoetherianRing_krullDimLE_zero`'dur. @thm:nart-structure için `IsArtinianRing.equivPi`, indirgenmiş Artin halkalarını, yani cisimlerin çarpımlarını ele alır ve `MaximalSpectrum.toPiLocalizationEquiv` genel durumda yerelleştirmelerin çarpımını verir. Uzunluk `Module.length`'tir ve @prop:nart-finite-algebra `IsArtinianRing.of_finite`'ten başlar. @cor:nart-discrete için kütüphanede `PrimeSpectrum.discreteTopology_iff_finite_and_krullDimLE_zero` vardır. Minimal asalların sonluluğu `minimalPrimes.finite_of_isNoetherianRing`'dir.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 6-8] zincir koşullarını, Noether halkalarını ve yapı teoremiyle birlikte Artin halkalarını ele alır. [@eisenbud1995, Kısım 2.4], Artin halkaları için yapı teoremiyle birlikte sonlu uzunluklu halkaları ve modülleri ele alır. [@matsumura1986] Akizuki teoremini ve Cohen teoremini birlikte ele alır.
