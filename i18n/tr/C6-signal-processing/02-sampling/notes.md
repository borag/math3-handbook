---
title: "Notlar"
source: content/C6-signal-processing/02-sampling/notes.md
source_hash: "ce0baa01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Örnekleme serisi birkaç kez bulundu. E. T. Whittaker 1915'te onu, verilen değerlerden pürüzsüz bir fonksiyon geçirmenin bir yolu olarak inceledi [@whittaker1915]. Kotelnikov 1933'te teoremi iletişim için ispatladı [@kotelnikov1933], Shannon'ın 1949 tarihli makalesi de onu mühendislere tanıttı [@shannon1949b].

Bennett 1948'de yuvarlamanın yaptığı hatanın spektrumunu inceledi [@bennett1948]. Landau 1967'de, verilen herhangi bir kümedeki bir spektrum için örnek zamanlarının yoğunluğu üzerine teoremini ispatladı [@landau1967]. Gröchenig'in 1992 tarihli bir makalesi, bant sınırlı bir fonksiyonu düzensiz örneklerden bir iterasyonla, hızı için kestirimlerle birlikte bulur [@grochenig1992]. Daubechies ve DeVore 2003'te, her mertebeden, durumları sınırlı kalan bir sigma-delta dönüştürücüler ailesini betimledi [@daubechiesdevore2003]. @thm:smpl-sigma-delta birinci mertebe durumudur.

## Buradan nereye

Bölüm 3 bir sinyali sonlu sayıda örneğe keser ve o zaman spektrum da bir liste olur. Bölüm 4, bu bölümün yalnızca istediği filtreleri tasarlar. Bölüm 7, @prop:smpl-resampling önermesinin kurallarıyla, filtrelerden, alt örneklemeden ve üst örneklemeden dalgacıklar kurar. Son iki bölüm bandın yerine başka türden bir basitlik koyar.

## Başka kitaplar

[@oppenheimschafer2010, Bölüm 4] örneklemeyi, hız değişikliklerini, yuvarlamayı ve dönüştürücüleri, birçok alıştırmayla, mühendisin tarafından ele alır. [@mallat2009, Bölüm 3] biçem bakımından bu bölüme daha yakındır ve bir örnekleme teoremi bulunan başka uzayları da betimler.

Mathlib'de katlanmanın arkasındaki iki olgu `Real.cos_add_int_mul_two_pi` ve `Real.cos_two_pi_sub` olarak vardır. $\frac{\sin x}{x}$ olan ve $\pi$ çarpanı içermeyen `Real.sinc` fonksiyonu da vardır, dolayısıyla bizim $\operatorname{sinc}(u)$'muz `Real.sinc (π * u)`'dur. @thm:smpl-orthonormal teoreminin arkasındaki sistem orada `orthonormal_fourier`, serisinin yakınsaklığı ise `hasSum_fourier_series_L2` olarak bulunur [@mathlib2026]. Mathlib'de bir örnekleme teoremi bulamadık; @thm:smpl-missing, @thm:smpl-dither ya da @thm:smpl-sigma-delta üzerine de bir şey bulamadık. Bu bölüm için bir Lean modülü `Math3/C6/Ch02Sampling.lean` olurdu.
