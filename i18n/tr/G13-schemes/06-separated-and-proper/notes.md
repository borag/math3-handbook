---
title: "Notlar"
source: content/G13-schemes/06-separated-and-proper/notes.md
source_hash: "e0a140c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Zariski, bir cebirsel fonksiyonlar cisminin bütün değerlemelerinin kümesine bir topoloji verdi ve bu uzayın kuazi kompakt olduğunu ispatladı [@zariski1944]. Weil varyeteleri afin parçalardan bir araya getirdi [@weil1946]. Böyle bir varyete bir projektif uzayın içinde bulunmak zorunda değildir. Nagata bunların her birinin bir tam varyetenin açık bir parçası olduğunu ispatladı [@nagata1962b].

Grothendieck yalnızca varyetelerden değil, morfizmalardan söz etti. Ayrılmış morfizmaları *Éléments*'ın birinci parçasında köşegenle tanımladı [@grothendieck1960, Bölüm I, Tanım 5.4.1]. Has morfizmaların tanımı ve iki ölçüt ikinci parçadadır [@grothendieck1961a, Tanım 5.4.1 ve Kısım 7.2 ve 7.3]. Orada Sonuç 7.3.10, tamlık şemaları için bir ölçüttür. $X$'in fonksiyon cisminin bir değerleme halkasının, tabanın bir yerel halkasına baskınsa $X$'in bir yerel halkasına da baskın olmasını ister. Açıklama 7.3.12, klasik cebirsel geometrinin bunu bir has morfizmanın tanımı olarak aldığını söyler.

## Buradan nereye

Bölüm 7, bir taban üzerinde projektif şemaları kurar ve bunların hepsi hastır. Bölüm 9, @prop:vlc-constants önermesinin sabitlerini ve @prop:vlc-graph önermesinin kapalı grafiklerini kullanır. @thm:vlc-extend gereğince $k$ üzerinde has bir normal eğri fonksiyon cismiyle belirlenir (@exr:vlc-curves-isomorphic). Değerleme halkaları ve baskınlık üzerine teorem A7'nin Bölüm 10'undadır. Topolojik yan G1'in Kısım 5.6'sıdır. Bu bölümün varyeteleri G7'nin Kısım 3.5, 12.4 ve 12.5'indedir.

Mathlib'de [@mathlib2026] özellikler `AlgebraicGeometry.IsSeparated`, `UniversallyClosed` ve `IsProper`'dır. Bir değerleme diyagramı bir `ValuativeCommSq`'dur ve `ValuativeCriterion` her diyagramın tam olarak bir kaldırması olduğunu söyler. İki teorem `IsSeparated.eq_valuativeCriterion` ve `IsProper.eq_valuativeCriterion`'dır. @prop:vlc-agree `ext_of_isDominant_of_isSeparated`'dır. @lem:vlc-spread, `spread_out_of_isGermInjective'` teoreminin, @exr:vlc-quasi-finite ise `IsFinite.iff_isProper_and_locallyQuasiFinite` teoreminin özel bir durumudur. @thm:vlc-extend teoremini kütüphanede bulamadık.

## Başka kitaplar

Hartshorne iki ölçütü de Noether şemaları için Bölüm II, Kısım 4'te ispatlar [@hartshorne1977]. Vakil Bölüm 11'de köşegenden başlar ve ölçütler daha sonra, Bölüm 13'te gelir [@vakil2025]. Görtz ve Wedhorn ayrılmış morfizmaları Bölüm 9'da, has olanları Bölüm 12'de, ölçütleri Bölüm 15'te ele alır [@gortzwedhorn2010]. Stacks Project ölçütleri kuazi ayrılmış ve kuazi kompakt morfizmalar için ispatlar [@stacksproject2026].
