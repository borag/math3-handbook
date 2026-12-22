---
title: "Notlar"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/notes.md
source_hash: "68fc0c31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Krull, esas ideal teoremini 1928'de, asal ideal zincirleri üzerine bir makalede ispatladı [@krull1928b]. İspatı, @sec:kpit-principal kısmındaki ispat gibi, sembolik kuvvetleri kullanıyordu. On yıl sonra yerel halkaları Stellenringe adıyla tanıttı ve boyutlarını inceledi [@krull1938]. Beachy ve Weakley, @exr:kpit-krull-argument alıştırmasındaki gibi, Noether halkası olmayabilen halkalarda Krull'un argümanını izler [@beachyweakley1984]. @sec:kpit-examples kısmındaki sonsuz boyutlu Noether halkası Nagata'nındır [@nagata1962].

## Buradan nereye

Bölüm 9, bir yerel Noether halkasının boyutunun, bir tanım idealinin üreteçlerinin en az sayısı olduğunu ispatlar. @thm:kpit-converse teoreminin 2. maddesindeki elemanlara bir parametre sistemi der. Bölüm 11, @eq:kpit-embedding-bound içinde eşitliğin geçerli olduğu yerel halkaları, yani düzenli yerel halkaları inceler. Bölüm 12, düz dönüşümler için @prop:kpit-fibre-dimension içindeki eşitliği ispatlar.

Mathlib'de [@mathlib2026] bir idealin yüksekliği, değerleri `ℕ∞` içinde olan `Ideal.height`'tır. Bir asalın yüksekliği de aynı fonksiyondur, çünkü bir asalın kendi yüksekliğinin tanımı gizlidir (private). `Ideal.finiteHeight_of_isNoetherianRing` bir Noether halkasında sonlu yükseklikleri verir. @prop:kpit-avoidance, @exr:kpit-avoidance alıştırmasındaki daha güçlü biçimiyle, `Ideal.subset_union_prime`'dır. @thm:kpit-principal, `Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes`, @exr:kpit-nonzerodivisor ise `Ideal.height_span_singleton_eq_one_of_mem_nonZeroDivisors`'tır. @thm:kpit-height, `Ideal.height_le_card_of_mem_minimalPrimes_span_finset`'tir; `Submodule.spanFinrank` üreteç sayısı için `Ideal.height_le_spanFinrank` ve `Ideal.height_le_spanRank` da vardır. @cor:kpit-local-finite, `IsLocalRing.maximalIdeal_height_eq_ringKrullDim` ile birlikte `ringKrullDim_le_spanFinrank_maximalIdeal`'dır. @exr:kpit-converse-ideals alıştırmasının $i = n$ durumu `Ideal.exists_spanRank_eq_and_height_eq`'tir. @thm:kpit-polynomial, `Polynomial.ringKrullDim_of_isNoetherianRing`'dir ve cisim olmayan bir esas ideal bölgesinin boyutu, `IsPrincipalIdealRing.ringKrullDim_eq_one` gereğince $1$'dir. @prop:kpit-fibre-dimension eşitsizliği `Ideal.height_le_height_add_of_liesOver`, aşağı inme altındaki eşitlik ise `Ideal.height_eq_height_add_of_liesOver_of_hasGoingDown`'dır. @prop:kpit-ufd, `UniqueFactorizationMonoid.iff_forall_isPrincipal_of_height_eq_one`'dır. Mathlib'de @prop:kpit-height-dim önermesinin idealler için bir ifadesini bulamadık.

## Başka kitaplar

[@atiyahmacdonald1969] teoremi, yerel Noether halkalarının boyut teorisinin bir parçası olarak ele alır. [@eisenbud1995] kitabında esas ideal teoremi ve parametre sistemleri üzerine bir bölüm vardır. [@matsumura1986] kitabında boyut teorisi üzerine bir bölüm vardır.
