---
title: "Notlar"
source: content/G13-schemes/05-properties-of-morphisms/notes.md
source_hash: "95d8f46e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Chevalley görüntüler üzerine teoremi 1955 ve 1956'nın cebirsel geometri seminerinde ispatladı [@chevalley1955, Exposé 7]. Aynı exposé'de, onun anlamındaki bir şemanın normalleştirmesi ve inşa edilebilir bir kümenin özelleşme altında kararlı olduğunda kapalı olduğu notu vardır. Zariski'nin birasyonel karşılıklar üzerine makalesi [@zariski1943], @thm:mph-zariski teoreminin adının kaynağıdır. Grothendieck, sonlu sunumlu morfizmalarla genel biçimleri verdi: görüntüler üzerine teorem [@grothendieck1964, Teorem 1.8.4], yayma ve ana teorem [@grothendieck1966, Kısım 8]. Ax, @exr:mph-ax alıştırmasının sonlu kümelerle ispatını buldu [@ax1969].

## Buradan nereye

Bölüm 6 ayrılmış ve has sözcüklerini ekler ve kapalı bir kümenin görüntüsünün her taban değişiminden sonra ne zaman kapalı olduğunu yanıtlar. Bölüm 8 afin morfizmaları cebir demetleriyle betimler. Bölüm 11 yaymaya ve liflerin bir özelliğinin sağlandığı noktalara geri döner ve düz bir morfizmanın lif boyutunu ele alır. Bu bölümün arkasındaki cebir A7'dedir: tam genişlemeler Bölüm 5'te, bir cisim üzerinde normalleştirme Bölüm 6'da, liflerin boyutu Bölüm 7'de. Bu sonuçların varyeteler için biçimleri G7'nin Bölüm 4 ve 12'sindedir.

Mathlib'de [@mathlib2026] özellikler, hepsi aynı ad alanında olmak üzere, `AlgebraicGeometry.IsAffineHom`, `QuasiCompact`, `LocallyOfFiniteType`, `LocallyOfFinitePresentation`, `IsFinite`, `IsIntegralHom` ve `LocallyQuasiFinite`'tir. Chevalley teoremi, sonlu sunumlu morfizmalar için, `AlgebraicGeometry.Scheme.Hom.isConstructible_image`'dır. `Normalization.lean` dosyasında göreli normalleştirme, `Scheme.Hom.normalization`, vardır. $\operatorname{Spec} L \to X$ için bu, @thm:mph-normalization teoreminin $X'$ şemasıdır. `ZariskisMainTheorem.lean` içindeki ana teorem onu kullanır: ayrılmış bir kuazi sonlu $X \to Y$ morfizması, $Y$'nin $X$'teki normalleştirmesine giden bir açık daldırma ile onun ardından gelen bir tam morfizmanın bileşkesidir. Normal şemalar için bir sınıf bulmadık.

## Başka kitaplar

Hartshorne'da bu bölümün özelliklerinin çoğu Bölüm II, Kısım 3'tedir ve bunların birçoğu alıştırma olarak verilir [@hartshorne1977]. Görtz ve Wedhorn sonluluk koşullarını ve Chevalley teoremini Bölüm 10'da, afin, sonlu ve kuazi sonlu morfizmaları Bölüm 12'de ele alır [@gortzwedhorn2010]. Vakil'de morfizma sınıfları üzerine, birçok resmi olan bir bölüm vardır ve Vakil, Chevalley teoremini erken ispatlar [@vakil2025]. Stacks Project ifadeleri, gerekmeyen koşullar olmadan toplar [@stacksproject2026].
