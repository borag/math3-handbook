---
title: Notlar
source: content/F14-monoidal-categories/01-monoidal-categories/notes.md
source_hash: "04a39fd4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Mac Lane, birleşmeli çarpımı olan kategorileri 1963'te beşgenle ve birim için daha uzun bir denklem listesiyle tanımladı [@maclane1963natural]. Bir yıl sonra Kelly, listenin bir kısmının geri kalanından çıktığını gösterdi [@kelly1964]. Eilenberg ve Kelly, monoidal funktörlerin ve dönüşümlerin tanımlarını kapalı kategoriler üzerine makalelerinde verdi [@eilenbergkelly1966].

İki çarpımlı argüman, Eckmann ve Hilton'ın genel kategorilerde çarpması olan nesneler üzerine bir makalesinde yer alır [@eckmannhilton1962]. Akıllarında topolojiden örnekler vardı (@exr:mnct-topological-group). Kelly, yapısı olan kategoriler arasındaki eşlenik funktörleri 1974'te inceledi [@kelly1974]. @thm:mnct-adjoint, monoidal kategoriler durumudur.

@eq:mnct-cocycle denklemi monoidal kategorilerden daha eskidir. Eilenberg ve Mac Lane onu grupların kohomolojisi üzerine çalışmalarında yazdı [@eilenbergmaclane1947]. Bir koçevrimle birlikte dereceli uzaylar, Etingof, Gelaki, Nikshych ve Ostrik'in kitabında standart bir örnektir [@etingof2015, Bölüm 2].

## Buradan nereye

Bölüm 2, $\alpha$, $\lambda$ ve $\rho$ dönüşümlerinden oluşan her formel diyagramın değişmeli olduğunu ve her monoidal kategorinin katı bir monoidal kategoriye denk olduğunu ispatlar. Bölüm 3 morfizmaları resimler olarak çizer. Bölüm 5'te, bir koçevrimle birlikte dereceli uzaylardan hangilerinin bir örgüsü olduğunu sorarız. Bölüm 10, bir grubu $\operatorname{Rep}_K(G)$ kategorisinden, bu kategoriden $\mathsf{Vect}_K$ kategorisine giden unutkan funktörle birlikte, geri elde eder.

A10'da grupların kohomolojisi üzerine bir bölüm vardır ve bu bölüm, devirli gruplar için bu grupları bütün derecelerde hesaplar. $3$ derecesinde sonuç @exr:mnct-cyclic-classes ile uyuşur.

## Mathlib

Mathlib'de [@mathlib2026] bir monoidal kategori, `MonoidalCategory` sınıfının bir örneğidir. Birim nesne `𝟙_ C`, birleştirici `α_ X Y Z`, birim dönüşümleri ise `λ_ X` ve `ρ_ X` ile gösterilir. `unitors_equal` lemması @eq:mnct-kelly-unit eşitliğidir.

Bir `F` funktörü üzerindeki yapılar `F.LaxMonoidal`, `F.OplaxMonoidal` ve `F.Monoidal` sınıflarıdır; `NatTrans.IsMonoidal` ise bir dönüşümün monoidal olduğunu söyler. Bir eşleniklik için `Adjunction.rightAdjointLaxMonoidal`, @thm:mnct-adjoint teoreminin 1. maddesindeki gibi, sağ eşlenik üzerindeki gevşek yapıyı verir. @prop:mnct-transport önermesindeki taşımanın bir denklik için olanı `Monoidal.transport` ile verilir. @thm:mnct-eckmann-hilton teoreminin argümanı `EckmannHilton` ad alanındadır.

## Başka kitaplar

[@maclane1998, Bölüm VII] monoidal kategorileri tanıtır ve tutarlılık teoremini ispatlar. Orada $\alpha$ öbür yönde, $a \otimes (b \otimes c)$ nesnesinden $(a \otimes b) \otimes c$ nesnesine gider. [@etingof2015, Bölüm 2] monoidal kategorileri, funktörleri ve dönüşümleri ele alır; dereceli uzaylar ve koçevrimler ana örneklerden biridir. O kitapta birimin tanımı farklıdır: birim, bir $1 \otimes 1 \to 1$ izomorfizmasıyla birlikte öyle bir $1$ nesnesidir ki $1 \otimes -$ ve $- \otimes 1$ funktörleri denkliktir.
