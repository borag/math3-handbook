---
title: Notlar
source: content/N20-geometric-measure-theory/05-densities-marstrand/notes.md
source_hash: "cc3d031d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Besicovitch 1928'de, sonlu uzunluklu olan ve yoğunluğu hemen her yerde $1$ olan bir düzlem kümesinin doğrultulabilir olduğunu ispatladı [@besicovitch1928a; @besicovitch1938]. Marstrand 1954'te başka boyutlardaki düzlem kümelerini ele aldı; izdüşümler üzerine teorem de aynı makalededir [@marstrand1954]. $\mathbb{R}^n$ içinde bir yoğunluğun tam sayı olan bir boyut gerektirdiğini söyleyen teorem, onun 1964 tarihli makalesindedir [@marstrand1964]. Preiss 1987'de teğet ölçüleri tanıttı ve @thm:mdns-preiss ile verilen sonucu ispatladı [@preiss1987]. Kowalski ve Preiss'ın sınıflandırması da aynı yıldandır [@kowalskipreiss1987].

Frostman lemması, onun potansiyeller ve kapasiteler üzerine 1935 tarihli çalışmasından gelir [@frostman1935]. Kaufman 1968'de izdüşüm teoreminin kısa ispatını verdi [@kaufman1968].

## Buradan nereye

Teğet ölçüler bu ciltte akımların, varifoldların ve minimal yüzeylerin teğet konileri olarak geri döner. Orada monoton bir oran, yoğunluğun her noktada var olmasını sağlar.

## Başka kitaplar

[@mattila1995] yoğunlukları, teğet ölçüleri, enerjileri ve izdüşümleri tam ispatlarıyla içerir. [@delellis2008], Preiss teoremi üzerine bir derstir. [@mattila2015] enerjiler, izdüşümler ve Kakeya kümeleri için Fourier dönüşümünü kullanır. [@falconer2014] fraktallar üzerine bir ilk kitaptır.

Mathlib [@mathlib2026], Hausdorff ölçüsünü ve @exr:mdns-lean alıştırmasının kullandığı `MeasureTheory.Measure.le_hausdorffMeasure` karşılaştırmasını içerir.
