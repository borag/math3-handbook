---
title: "Notlar"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/notes.md
source_hash: "bf27d07d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Karakterler, Dedekind'in grup determinantından doğdu; bu determinant, onun 1896'da Frobenius'a yazdığı mektupların [@hawkins1971] ve @exr:chor-group-determinant alıştırmasının konusudur. Aynı yıl Frobenius, sonlu bir grubun karakterlerini, @prop:chor-class-sums önermesindeki gibi, sınıf toplamlarının çarpımlarının $a_{CDE}$ sabitleri yoluyla tanımladı ve ortogonallik bağıntılarını ispatladı [@frobenius1896b]. Karakterleri matrislerin izleri olarak ancak daha sonra yorumladı. Molien 1893'te, $\mathbb{C}$ üzerinde yarı basit bir cebirin matris cebirlerinin bir çarpımı olduğunu bulmuştu [@molien1893]. $\mathbb{C}[G]$'ye uygulandığında bu, @thm:chor-basis teoreminin sayımını verir. Schur 1905'te @thm:chor-orthogonality teoreminin ortalama almayı ve kendi lemmasını kullanan ispatını verdi [@schur1905]. Burnside'ın kitabının 1911 tarihli ikinci baskısı [@burnside1911] karakterleri sonlu gruplar için bir araç yaptı.

## Buradan nereye

Bölüm 4 küçük grupların karakter tablolarını bu bölümün sonuçlarından kurar ve $A_5$'in tablosunu @prop:chor-virtual-irreducible ile tamamlar. Bölüm 5 karakterleri alt gruplardan indükler ve Frobenius karşılıklılığını @def:chor-inner-product tanımındaki iç çarpımla ispatlar. Bölüm 7, @def:chor-central-character tanımındaki $\omega_\chi(z_C)$ değerlerinin cebirsel tam sayılar olduğunu gösterir ve bundan $\chi(1)$'in $|G|$'yi böldüğünü çıkarır. Bölüm 11, karakteristik $|G|$'yi böldüğünde teorinin ne kadarının geçersiz olduğunu gösterir.

Mathlib'de [@mathlib2026] bir temsilin karakteri `Representation.character`, sonlu boyutlu temsiller kategorisi için ise `FDRep.character` fonksiyonudur. @prop:chor-basic; `Representation.char_one`, `Representation.char_conj` ve `Representation.char_mul_comm` lemmalarıdır. @prop:chor-constructions; `Representation.char_tensor`, `Representation.char_dual` ve `Representation.char_linHom` lemmalarıdır. @thm:chor-orthogonality; `Representation.char_orthonormal` ve `FDRep.char_orthonormal` teoremleridir. @prop:chor-hom-dim, `Representation.card_inv_mul_sum_char_mul_char_eq_finrank` teoremidir; indirgenemez durum için `FDRep.finrank_hom_simple_simple` vardır ve $\dim V^G$ formülü `FDRep.average_char_eq_finrank_invariants` teoremidir. @thm:chor-irreducibility, `FDRep.simple_iff_char_is_norm_one` teoremidir. @thm:chor-basis, @thm:chor-central-idempotents ve @thm:chor-fourier-inversion bu biçimde henüz Mathlib'de yoktur.

## Başka kitaplar

[@serre1977, Bölüm 2] ortogonallik bağıntılarını, taban teoremini ve düzenli temsilin ayrışımını kısa ve açık bir yolla ispatlar; izotipik bileşenlerin üzerine izdüşümler Kısım 2.6'dadır. [@fultonharris1991, Ders 2] karakterleri, aralarında $S_4$ ile simetrik ve dış karelerin de bulunduğu birçok örnekle geliştirir. [@jamesliebeck2001, Bölüm 13-16] karakterleri, iç çarpımları ve düzenli karakteri yavaş yavaş, çözülmüş birçok hesapla ele alır. [@isaacs1976, Bölüm 2] $\mathbb{C}$ üzerindeki teoriyi, sınıf toplamları ve merkezî idempotentlerle, grup cebirinden kurar.
