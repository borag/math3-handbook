---
title: "Notlar"
source: content/A7-commutative-algebra/04-primary-decomposition/notes.md
source_hash: "baff9dd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lasker 1905'te, katsayıları karmaşık sayılar ya da tam sayılar olan bir polinom halkasının her idealinin primer ideallerin sonlu bir kesişimi olduğunu ispatladı [@lasker1905]. Macaulay'nin 1916 tarihli kitabı bu ayrışımları, modüler sistemler dediği polinom idealleri için inceledi [@macaulay1916]. Kitap, Lasker'in, $r$ polinomun ürettiği, rankı $r$ olan bir idealin karışmamış olduğunu söyleyen teoreminin yeni bir ispatını verdi; bu, @exr:pdec-macaulay alıştırmasının konusudur. Noether'in 1921 tarihli makalesi teoriyi polinomlardan kurtardı [@noether1921]. Artan zincir koşulundan indirgenemez ideallere ayrışımı türetti ve indirgenemez ideallerin primer olduğunu gösterdi. Makalesi ayrıca en kısa bir ayrışımın radikallerinin ve yalıtılmış bileşenlerinin biricik olduğunu ispatlar.

## Buradan nereye

Bölüm 7, Krull esas ideal teoremini @def:pdec-symbolic-power tanımındaki sembolik kuvvetlerle ve Bölüm 3'ün uzunluklarıyla ispatlar. Bölüm 13, ideallerin kesişimlerini Gröbner tabanlarıyla hesaplar; genel ayrıştırma algoritmaları bu adımın üzerine kurulur. @sec:prsp-irreducible kısmındaki minimal asallar burada yalıtılmış asallar olarak, @sec:lclz-support kısmındaki destekler ise ilişkili asalların kapanışları olarak yeniden ortaya çıkar.

Mathlib'de [@mathlib2026] primer bir ideal, `Ideal.isPrimary_iff` ile birlikte `Ideal.IsPrimary`'dir ve radikali `Ideal.isPrime_radical` gereğince asaldır. İki ideal için @lem:pdec-intersection `Ideal.IsPrimary.inf`, @prop:pdec-maximal-radical ise `Ideal.isPrimary_of_isMaximal_radical`'dır. Primer bir alt modül `Submodule.IsPrimary`'dir ve indirgenemez bir alt modül `InfIrred` koşulunu sağlar. @prop:pdec-irreducible-primary önermesinin 2. maddesi `InfIrred.isPrimary`'dir, 1. maddesi ise `exists_infIrred_decomposition`'dan çıkar. Ayrışımların varlığı, Noether modülleri için `Submodule.isLasker` ile birlikte `IsLasker`'dir ve `Submodule.IsLasker.exists_isMinimalPrimaryDecomposition` bunları `Submodule.IsMinimalPrimaryDecomposition` anlamında minimal yapar. @thm:pdec-first-uniqueness, @cor:pdec-modules biçimiyle, `Submodule.IsMinimalPrimaryDecomposition.image_radical_eq_associated_primes`'tır. Kütüphanede, @exr:pdec-second-uniqueness alıştırmasının yalıtılmış kümeler için olan biçimi `Submodule.IsMinimalPrimaryDecomposition.comap_localized₀_eq_iInf` olarak vardır. İlişkili asallar, `associatedPrimes.nonempty` ve `associatedPrimes.finite` ile birlikte `IsAssociatedPrime` ve `associatedPrimes`'tır. Orada $\mathfrak{p}$, bir $\operatorname{Ann}(x)$ sıfırlayanının radikalidir. Bir Noether halkası üzerinde bu, `isAssociatedPrime_iff` gereğince @def:pdec-associated-prime tanımındaki kavramdır. @thm:pdec-zero-divisors `biUnion_associatedPrimes_eq_zero_divisors`'tır ve @prop:pdec-ass-exact önermesinin 1. maddesi, `associatedPrimes.subset_union_of_exact` ile birlikte `associatedPrimes.subset_of_injective`'dir. @prop:pdec-ass-decomposition önermesinin bir durumu `associatedPrimes.eq_singleton_of_isPrimary`'dir. @thm:pdec-ass-supp için `Ideal.IsMinimalPrimaryDecomposition.minimalPrimes_subset_image_radical`, idealler için kapsamalardan birini verir.

## Başka kitaplar

[@atiyahmacdonald1969, Bölüm 4] primer ayrışımı ve iki teklik teoremini zincir koşulları olmadan ele alır, [@atiyahmacdonald1969, Bölüm 7] ise Noether durumunu ekler. [@eisenbud1995] kitabının “Associated Primes and Primary Decomposition” bölümü ilişkili asallardan başlar ve baştan sona modüllerle çalışır. [@matsumura1986] ilişkili asalları ve modüllerin primer ayrışımını birkaç sayfada ele alır.
