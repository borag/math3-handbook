---
title: Notlar
source: content/P7-mathematical-statistics/12-convolution-theorem/notes.md
source_hash: "3b258dcb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Joseph Hodges örneğini 1951'de buldu. Le Cam onu 1953'te yayımladı ve bir kestiricinin yalnızca, Lebesgue ölçüsü $0$ olan bir küme üzerinde süper etkin olabileceğini gösterdi [@lecam1953; @stigler2007; @vandervaart1997]. Hájek evrişim teoremini 1970'te ispatladı [@hajek1970]. Hemen hemen aynı zamanda Inagaki, daha güçlü koşullar altında benzer bir sonuç buldu [@inagaki1970]. Hájek aynı yıl yerel asimptotik minimaks sınırı üzerine bir konuşma yaptı; bu konuşma 1972'de basıldı [@hajek1972; @beran1995]. Le Cam, evrişim teoreminin deney limitlerinden gelen başka bir ispatını verdi [@lecam1972]. Anderson lemması 1955 tarihlidir [@anderson1955]. İntegraller için eşitsizlik, adını Prékopa'nın [@prekopa1971] ve Leindler'in [@leindler1972] makalelerinden alır.

## Buradan nereye

P16, bilinmeyen bir fonksiyonun parametre olduğu modelleri işler. Prékopa ve Leindler'in eşitsizliğinin yeri dışbükey geometridir (N20).

## Başka bir kitap

Van der Vaart [@vandervaart1998] iki teoremi de, yarı parametrik modelleri de işler.

## Lean

Mathlib'de doğru üzerindeki iki normal dağılımın evrişimi, `ProbabilityTheory.gaussianReal_conv_gaussianReal`, vardır [@mathlib2026]. Bu bölümün lemmaları ve ana teoremleri orada yoktur.
