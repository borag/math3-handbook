---
title: Notlar
source: content/A6-modules/10-semisimple-modules/notes.md
source_hash: "64b3740a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Maschke 1899'da, karmaşık katsayılı doğrusal dönüşümlerden oluşan sonlu bir grubun bir alt uzayı sabit bıraktığında bir tümleyeni de sabit bıraktığını ispatladı [@maschke1899]. 1898 tarihli makalesi bunun özel bir hâlini ispatlamıştı [@maschke1898]. Schur 1905'te sonlu grupların karakterleri için yeni bir temel verdi [@schur1905]. Bunun ilk adımı, matrisler için ifade edilen @thm:ssm-schur lemmasıdır: iki indirgenemez temsili birbirine bağlayan bir matris $0$'dır ya da tersinirdir.

Wedderburn 1908'de herhangi bir cisim üzerindeki sonlu boyutlu cebirleri inceledi [@wedderburn1908]. Nilpotent ideali olmayan bir cebirin, bölme cebirleri üzerindeki matris cebirlerinin bir çarpımı olduğunu ispatladı. Bu, cebirler için @prop:ssm-matrix-ring önermesinin karşıtıdır. Noether 1929'da teoriyi modüller diliyle yeniden kurdu [@noether1929]. Bir temsil, grup cebiri üzerinde bir modül oldu ve tam indirgenebilirlik, @thm:ssm-equivalent teoremindeki yarı basitlik oldu.

## Buradan nereye

Bölüm 11, Artin-Wedderburn teoremini ispatlar: yarı basit bir halka, bölme halkaları üzerindeki matris halkalarının sonlu bir çarpımıdır. Bölüm 12, bir halkanın yarı basitlikten ne kadar uzak olduğunu ölçen Jacobson radikalini tanıtır. A8, Maschke teoremini her sonlu grup için ispatlar ve $\mathbb{C}$ üzerindeki temsilleri karakterlerin yardımıyla ayrıştırır. Sonra @prop:ssm-schur-closed önermesi, karakterlerin ortogonalliğinin ispatındaki ana adımdır.

Mathlib'de [@mathlib2026] `IsSimpleModule`, @def:ssm-simple-module tanımıdır. `IsSemisimpleModule` ise tümleyenler biçiminde, yani @thm:ssm-equivalent teoreminin 3. maddesindeki biçimde, @def:ssm-semisimple-module tanımıdır. `sSup_simples_eq_top_iff_isSemisimpleModule`, 1. maddeyle denkliktir. `isSemisimpleModule_of_isSemisimpleModule_submodule` ise yarı basit alt modüllerin toplamının yarı basit olduğunu gösterir. `LinearMap.bijective_or_eq_zero` ve `LinearMap.bijective_of_ne_zero`, @thm:ssm-schur lemmasıdır ve `Module.End.instDivisionRing` örneği $\operatorname{End}_R(S)$'i bir bölme halkası yapar. `Module.End.IsSemisimple`, polinom halkası üzerinde yarı basit bir modül olarak tanımlanan yarı basit bir operatördür. `Module.End.IsSemisimple.minpoly_squarefree` ve `Module.End.isSemisimple_of_squarefree_aeval_eq_zero`, @thm:ssm-operator teoreminin iki yönünü verir. `isotypicComponent`, @def:ssm-isotypic tanımıdır. `IsSemisimpleRing`, @def:ssm-semisimple-ring tanımıdır. `IsSemisimpleRing.isSemisimpleModule` ve `Module.projective_of_isSemisimpleRing`, @thm:ssm-ring-modules teoreminin 2. ve 3. maddelerini verir. `MonoidAlgebra.Submodule.exists_isCompl` ise Maschke teoremidir. `Mathlib/RepresentationTheory/Maschke.lean` dosyası ayrıca `[NeZero (Nat.card G : k)]` koşulu altında `IsSemisimpleModule k[G] V` ve `IsSemisimpleRing k[G]` örneklerini verir. Bunlar, @thm:ssm-cyclic-group teoreminin 1. maddesinin “ise” yarısını ve 2. maddesini verir. Yalnızca 1. maddenin karşıtı ile 3. maddedeki $\mathbb{Q}$ üzerindeki ayrışım yenidir.

## Başka kitaplar

[@lam2001], yarı basit modülleri ve halkaları Schur lemmasıyla birlikte ele alır ve Maschke teoremini Kısım 6'da (6.1) olarak ispatlar. [@andersonfuller1992], yarı basit modülleri, kaideyi ve izotipik bileşenleri ele alır.
