---
title: Notlar
source: content/P7-mathematical-statistics/05-m-estimators/notes.md
source_hash: "1e9a14ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Newcomb'un süreleri 1882'de ölçüldü ve Stigler bunları 1977'de dayanıklı kestirimleri gerçek veri üzerinde karşılaştırmak için kullandı [@stigler1977]. Abraham Wald tutarlılık üzerine teoremini 1949'da ispatladı [@wald1949]. Peter Huber'in 1964 tarihli makalesinde kestirici, komşuluk ve minimaks teoremi vardır [@huber1964]. 1967'de yanlış modellerde en çok olabilirliği ele aldı [@huber1967] ve 1981 tarihli kitabı teoriyi bir araya getirir [@huber1981]. Frank Hampel'in 1971 ve 1974 tarihli makaleleri kırılma noktasını ve etki fonksiyonunu getirdi [@hampel1971; @hampel1974]. Küçük bir $\delta$ ile ortalamalar sorusu daha yenidir: Olivier Catoni'nin makalesi 2012 tarihlidir [@catoni2012].

## Buradan nereye

Bölüm 6, $o_P$ ve $O_P$ hesabını geliştirir. Kısım 7.7 ve 7.8, ne pürüzsüz ne de dışbükey olan ölçütleri ve $1/\sqrt n$'den başka hızları ele alır. Kısım 11.6, bir önselle yanlış modellere döner.

## Başka kitaplar

Van der Vaart'ın kitabının 5. bölümü, daha zayıf koşullarla, bu bölüme en yakın olandır [@vandervaart1998]. Huber'in kitabı dayanıklı kestirimlerin teorisini içerir [@huber1981].

## Lean

Mathlib'de güçlü yasa `ProbabilityTheory.strong_law_ae`, ölçüde yakınsaklık `MeasureTheory.TendstoInMeasure` ve dışbükey fonksiyonların sürekliliği `ConvexOn.continuousOn` vardır [@mathlib2026]. M-kestiriciler, etki fonksiyonları ve kırılma noktaları orada yoktur.
