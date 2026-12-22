---
title: Notlar
source: content/A6-modules/06-hom-adjunction/notes.md
source_hash: "bf96681a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Frobenius indüklenmiş karakterleri 1898'de tanıttı ve @prop:hadj-frobenius-reciprocity içindeki karşılıklılık yasasını karakterler diliyle ispatladı [@frobenius1898]. 1910'da, verilen bir matrisle değişmeli olan matrislerin uzayının boyutunu, o matrisin elemanter bölenlerinden buldu [@frobenius1910]. Bu, @eq:hadj-commutant ve @exr:hadj-frobenius1910 içindeki sayımdır. Eilenberg ile Mac Lane 1945'te funktörleri ve doğal dönüşümleri tanımladılar. Amaçları, $V \to V^{**}$ dönüşümünün neden doğal olduğunu, $V \cong V^*$ izomorfizmasının ise neden doğal olmadığını söylemekti [@eilenbergmaclane1945]. Örnekleri arasında karakter grupları da vardı. Sonlu bir $A$ grubu için karakter grubu, @exr:hadj-pontryagin içindeki $\operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$ grubudur. Kan 1958'de eşlenik funktörleri tanımladı. İlk örnek, değişmeli grupların tensör çarpımı ile Hom'uydu [@kan1958]. Onun makalesinden sonra @thm:hadj-scalars gibi sonuçlar ve Frobenius karşılıklılığı tek bir fikrin durumları oldu.

## Buradan nereye

Bölüm 7, bu funktörleri tam yapan modülleri inceler: $\operatorname{Hom}(P, -)$ tam ise $P$ projektiftir, $\operatorname{Hom}(-, E)$ tam ise $E$ injektiftir, $- \otimes N$ tam ise $N$ düzdür. Eşleniklik son ikisini birbirine bağlar: $\operatorname{Hom}(N, \mathbb{Q}/\mathbb{Z})$ ancak ve ancak $N$ düz ise injektiftir. A8, sonlu bir grubun karakterlerini alt gruplarının karakterlerinden kurmak için indüklenmiş modülleri ve Frobenius karşılıklılığını kullanır. Homolojik cebirdeki $\operatorname{Ext}$ grupları, $\operatorname{Hom}$'un tam olmaktan ne kadar uzak olduğunu ölçer.

Mathlib'de [@mathlib2026] `Module.Dual R M`, @def:hadj-dual-module içindeki dual modüldür, `Module.Dual.eval` $\mathrm{ev}$ dönüşümüdür ve `Module.evalEquiv`, @prop:hadj-double-dual önermesinin 2. maddesindeki izomorfizmadır. `dualTensorHom`, @thm:hadj-dual-tensor içindeki $\theta$ dönüşümüdür ve `dualTensorHomEquiv`, sonlu üreteçli projektif $M$ için izomorfizmadır. Değişmeli $R$ için `TensorProduct.lift.equiv`, `TensorProduct.curry` ve `TensorProduct.uncurry` @thm:hadj-adjunction teoremini verir. `ModuleCat.extendRestrictScalarsAdj`, değişmeli halkalar için @thm:hadj-scalars teoremidir ve `Rep.indResAdjunction`, @prop:hadj-frobenius-reciprocity önermesidir. `LinearMap.exact_lcomp_of_exact_of_surjective`, @thm:hadj-left-exact teoreminin bir parçasıdır. @thm:hadj-commuting-dimension Mathlib'de yoktur.

## Başka kitaplar

[@dummitfoote2004, Kısım 10.5], Hom'u, soldan tamlığı ve projektif modülleri $\mathbb{Z}$ üzerinde birçok örnekle ele alır. [@lang2002, Bölüm XVI] değişmeli bir halka üzerinde tensör-Hom eşlenikliğini, [@lang2002, Bölüm III] ise dual modülü verir. [@lam1999, Kısım 2 ve 3], ana araç olarak Hom'un tamlığını kullanarak projektif ve injektif modülleri inceler.
