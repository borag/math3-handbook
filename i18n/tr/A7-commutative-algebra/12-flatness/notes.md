---
title: "Notlar"
source: content/A7-commutative-algebra/12-flatness/notes.md
source_hash: "2efa9a8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Serre'in 1956 tarihli makalesi düz modülleri, $\mathbb{C}$ üzerindeki bir cebirsel varyetenin yerel halkalarını yakınsak kuvvet serileri halkalarıyla karşılaştırmak için tanımlar [@serre1956]. Serre düzlüğü idealler üzerinde test etti. Bir ekte, bir yerel Noether halkası ile tamlamasının, düz çift dediği şeyi, yani bizim sadık düz homomorfizmamızı oluşturduğunu ispatladı. Grothendieck'in *Éléments de géométrie algébrique* eseri düzlüğü modüller için ve şemaların dönüşümleri için ele alır. @exr:flt-local-criterion içindeki yerel ölçüt üçüncü kesimin hazırlık bölümündedir [@grothendieck1961, Bölüm 0, Kısım 10.2]. Dördüncü kesimde düz morfizmalar için aşağı inme ve boyut formülü vardır [@grothendieck1965, Kısım 2.3 ve Kısım 6.1]. Lazard'ın 1969 tarihli makalesi, düz modüllerin tam olarak sonlu üreteçli serbest modüllerin direkt limitleri olduğunu ispatlar [@lazard1969].

## Buradan nereye

Homolojik cebir üzerine olan A10 kitabı, bir modülün düz olmaktan ne kadar uzak olduğunu ölçen $\operatorname{Tor}$ modüllerini tanımlar. G13'teki şemalar düz ve sadık düz dönüşümleri, aşağı inmeyi ve @thm:flt-hilbert-polynomial teoremini kullanır.

Mathlib'de [@mathlib2026] düz bir modül `Module.Flat`, düz bir halka homomorfizması `RingHom.Flat`'tir. Serbest ve projektif modüller `Module.Flat.of_free` ve `Module.Flat.of_projective` gereğince düzdür. @thm:flt-ideal-criterion sonlu üreteçli idealler için `Module.Flat.iff_rTensor_injective`, bütün idealler için `Module.Flat.iff_rTensor_injective'`, öbür taraf için `Module.Flat.iff_lTensor_injective`'dir. Karakter modülünden geçen adım `Module.Flat.iff_characterModule_baer` ya da `Module.Flat.iff_characterModule_injective`'dir. @prop:flt-dedekind `IsDedekindDomain.flat_iff_torsion_eq_bot`'tur ve @prop:flt-pid `Module.Flat.flat_iff_torsion_eq_bot_of_isBezout`'tan çıkar. Aşikâr bir bağıntı `Module.IsTrivialRelation`, @thm:flt-equational ise `Module.Flat.iff_forall_isTrivialRelation`'dır. @exr:flt-equational alıştırmasının 2. maddesi `Module.Flat.exists_factorization_of_finitePresentation`'dır. @prop:flt-local, `Module.Flat.of_isLocalizedModule` ile birlikte `Module.flat_of_isLocalized_maximal`'dır ve bir yerelleştirme `IsLocalization.flat` gereğince düzdür. @thm:flt-local-free, buradaki gibi sonlu üreteçli modüller için, `Module.free_of_flat_of_isLocalRing`'dir. @prop:flt-projective içinde `Module.Flat.projective_of_finitePresentation` düzden projektife, `Module.projective_of_localization_maximal` ise maksimal ideallerden $A$'ya geçer. @prop:flt-base-change `Module.Flat.baseChange` ve `Module.Flat.trans`'tır.

Sadık düz bir modül `Module.FaithfullyFlat`'tir; testleri `Module.FaithfullyFlat.iff_flat_and_proper_ideal`, `Module.FaithfullyFlat.iff_flat_and_rTensor_faithful` ve `Module.FaithfullyFlat.lTensor_reflects_exact`'tır. @thm:flt-faithful, karşıtı `Module.FaithfullyFlat.of_comap_surjective` ile birlikte, `PrimeSpectrum.comap_surjective_of_faithfullyFlat`'tir. @cor:flt-local-faithful `Module.FaithfullyFlat.of_flat_of_isLocalHom`, @eq:flt-contract ise `Ideal.comap_map_eq_self_of_faithfullyFlat`'tir. @thm:flt-going-down `Algebra.HasGoingDown.of_flat`'tir. Boyut formülü, aşağı inme özelliği olan her homomorfizma için @eq:flt-height biçiminde, `Ideal.height_eq_height_add_of_liesOver_of_hasGoingDown`'dır. @prop:flt-completion önermesinin 1. maddesi `AdicCompletion.flat_of_isNoetherian`'dır.

## Başka kitaplar

[@matsumura1980] kitabının ikinci bölümü düzlük üzerinedir. [@matsumura1986] kitabında “Flatness revisited” adlı bir bölüm vardır. Yerel ölçüt, [@eisenbud1995] kitabının “Flat Families” bölümünde de vardır. Geometri için, [@mumford1999, Kısım III.10] düz ve pürüzsüz morfizmalar, [@hartshorne1977, Kısım III.9] ise, @thm:flt-hilbert-polynomial ile birlikte, düz morfizmalar üzerinedir.
