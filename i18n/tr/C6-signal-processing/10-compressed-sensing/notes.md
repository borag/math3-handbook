---
title: "Notlar"
source: content/C6-signal-processing/10-compressed-sensing/notes.md
source_hash: "c37482d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Prony yöntemini 1795'te, gazların ve buharların genleşmesi üzerine bir makalede yayımladı [@prony1795]. Donoho ve Stark 1989'da, seyrek bir sinyalin eksik frekanslardan geri kazanılabileceğini ispatladı [@donohostark1989]. Konu bugünkü biçimini 2005 dolaylarındaki birkaç makalede aldı. Candès, Romberg ve Tao sinyalleri rastgele frekanslardan geri kazandı [@candesrombergtao2006], Candès ve Tao kısıtlı izometri sabitlerini ortaya koydu [@candestao2005], Donoho ise alana adını verdi [@donoho2006]. Cohen, Dahmen ve DeVore sıfır uzayı özelliğini genel olarak inceledi [@cohendahmendevore2009]. @sec:cpsr-stable kısmındaki kısa ispat Candès'in 2008 tarihli notundandır [@candes2008]. Rastgele matrisler için ağlarla yapılan ispat Baraniuk, Davenport, DeVore ve Wakin'dendir [@baraniuk2008]. Achlioptas rastgele işaretler için sınırları 2003'te, rastgele izdüşümler için ispatladı [@achlioptas2003].

Rudelson ve Vershynin Fourier matrisinin rastgele satırlarını inceledi [@rudelsonvershynin2008]. Blumensath ve Davies yinelemeli sert eşiklemeyi çözümledi [@blumensathdavies2009]. Donoho ve Tanner deneylerdeki sınır çizgisini rastgele politopların geometrisiyle karşılaştırdı [@donohotanner2009]. Lustig, Donoho ve Pauly yöntemi manyetik rezonans tarayıcılarına getirdi [@lustig2007].

## Buradan nereye

Sıfır uzayı özelliğinin ve izometri sabitlerinin düşük ranklı matrisler, sıfırdan farklı elemanları bloklar hâlinde gelen vektörler ve çarpımların yalnızca işaretlerini tutan veriler için sürümleri vardır. Bunların hepsinde rastgele bir ölçüm ve dışbükey bir problem birlikte çalışır. Bağlantı kısmı birinci durumu gösterir.

## Başka kitaplar

[@foucartrauhut2013] konuyu tam ispatlarla ele alır. Bölüm 4'ünde sıfır uzayı özelliği, Bölüm 6'sında izometri sabitleri, Bölüm 9'unda rastgele matrisler, Bölüm 10'unda alt sınırlar ve Bölüm 12'sinde rastgele frekanslar vardır.

Mathlib'de araçların bazıları vardır [@mathlib2026]. Ağlar `Metric.IsCover`, bir yuvarın hacmi `EuclideanSpace.volume_ball`'dur. Normal bir değişkenin moment üreten fonksiyonu `ProbabilityTheory.mgf_gaussianReal`'dir. Toplamlar için kuyruk sınırları `ProbabilityTheory.HasSubgaussianMGF.measure_sum_ge_le_of_iIndepFun` içindedir ve `Nat.choose_le_pow_div`, $\binom Ns$ için sınırımızın ilk adımıdır. Mathlib'de sıfır uzayı özelliği ve kısıtlı izometri sabiti bulamadık.
