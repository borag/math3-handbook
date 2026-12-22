---
title: "Notlar"
source: content/F6-category-theory/09-abelian-categories/notes.md
source_hash: "7f9fc1cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Mac Lane, alt gruplar ile bölüm gruplarının yerlerini değiştiren bir düalite aradı. 1950'de, bu bölümün aksiyomlarının erken bir biçimi olan Abel ikili kategorilerini (abelian bicategories) tanımladı [@maclane1950]. Buchsbaum 1955'te, aksiyomları bugünkü Abel kategorisininkilere yakın olan tam kategorileri (exact categories) tanımladı [@buchsbaum1955].

Grothendieck, 1957 tarihli Tôhoku makalesinde Abel kategorisi adını verdi [@grothendieck1957]. Sonsuz toplamlar üzerine, @exr:abc-grothendieck içindeki AB3'ten AB5'e kadar olan aksiyomları sıraladı. AB5'i sağlayan ve bir üreteci olan bir kategorinin yeterince injektif nesnesi olduğunu, dolayısıyla bir uzay üzerindeki değişmeli grup demetlerinin türetilmiş funktörleri olduğunu ispatladı.

Tam gömme teoremi 1964'te, Mitchell'in bir makalesinde [@mitchell1964] ve Freyd'in kitabında [@freyd1964] yer aldı. Teorem, modül teorisinin eleman takiplerini her küçük Abel kategorisi için ispatlara dönüştürdü.

## Buradan nereye

Bölüm 12, bir uzay üzerindeki değişmeli grup demetlerinin bir Abel kategorisi oluşturduğunu ispatlar; orada koçekirdek, ön demetlerin koçekirdeği değildir. @sec:abc-embedding kısmının sonundaki bağlantının anlattığı gibi A6 cildi, modüller için beş lemmasını ve yılan lemmasını ispatlar ve tensör çarpımlarını, projektif modülleri ve injektif modülleri kurar. A10 cildi bu temeller üzerine türetilmiş funktörleri ve kohomolojiyi kurar.

`abelian` paketi tam sayı matrislerinin çekirdeklerini ve koçekirdeklerini, A4'ün Smith normal biçimiyle, @alg:abc-kernel ile bulur. Sonlu değişmeli grupların bir dizisinin tamlığını @alg:abc-exact ile kontrol eder ve yılan lemmasının bağlantı dönüşümünü @alg:abc-snake ile kurar. Testleri beş lemmasını rastgele diyagramlar üzerinde ve yılan lemmasının altı terimli dizisini kontrol eder.

## Mathlib

Mathlib'de [@mathlib2026] bir sıfır nesnesi `Limits.HasZeroObject`, sıfır morfizmaları `Limits.HasZeroMorphisms`, ön toplamsal bir kategori `Preadditive`'dir. @prop:abc-mono-kernel, `Preadditive.mono_iff_cancel_zero`'dur. Biçarpımlar, `HasBinaryBiproducts` ve `HasFiniteBiproducts` sınıflarıyla `Limits.biprod`'dur ve bir toplamsal funktör `Functor.Additive`'dir. Çekirdekler ve koçekirdekler `Limits.kernel` ve `Limits.cokernel`'dir.

`Abelian` sınıfı `Preadditive`'i sonlu çarpımlar, çekirdekler ve koçekirdeklerle genişletir ve her monomorfizmanın bir çekirdek, her epimorfizmanın bir koçekirdek olmasını ister. Koimge ve görüntü `Abelian.coimage` ve `Abelian.image`'dır ve @thm:abc-coimage-image, `Abelian.coimageIsoImage`'ı verir. `ModuleCat R` kategorileri ve bir Abel kategorisine giden funktör kategorileri, Abel kategorisi örnekleridir.

Soldan tam bir funktör, `Limits.PreservesFiniteLimits` özelliği olan bir funktördür; sağdan tam bir funktör, `Limits.PreservesFiniteColimits` özelliği olan bir funktördür. Tam diziler `ShortComplex.Exact` ve `ShortComplex.ShortExact`'tır. Dört lemması `Abelian.mono_of_epi_of_mono_of_mono` ve `Abelian.epi_of_epi_of_epi_of_mono` içindedir ve @thm:abc-five, `Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`'dur. Yılan lemması, `SnakeInput.δ` dönüşümüyle `ShortComplex.SnakeInput`'tur. @thm:abc-freyd-mitchell içindeki gömme `CategoryTheory.Abelian.freyd_mitchell`, gömme funktörü `Abelian.FreydMitchell.functor`'dur.

## Başka kitaplar

[@maclane1998, Bölüm VIII] toplamsal kategorileri ve Abel kategorilerini ele alır ve diyagram lemmalarını ispatlar. [@freyd1964] Abel kategorilerini aksiyomlardan geliştirir ve gömme teoremini ispatlar.
