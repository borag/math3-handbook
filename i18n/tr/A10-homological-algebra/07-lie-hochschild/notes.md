---
title: "Notlar"
source: content/A10-homological-algebra/07-lie-hochschild/notes.md
source_hash: "67977692"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

J. H. C. Whitehead yarı basit Lie cebirlerindeki denklemleri 1936'da [@whitehead1936] ve 1937'de [@whitehead1937] inceledi. @sec:lieh-whitehead kısmındaki iki lemma onun adını taşır. Chevalley ve Eilenberg, bir Lie cebirinin kohomolojisini 1948'de, Lie gruplarından yola çıkan bir makalede @eq:lieh-ce ile tanımladı [@chevalleyeilenberg1948]. Radikalin ayrılması daha eskidir: E. E. Levi'nin makalesi 1905'ten [@levi1905], Wedderburn'ün cebirler üzerine makalesi 1908'dendir [@wedderburn1908].

Hochschild gruplarını 1945'te tanıttı [@hochschild1945]. Gerstenhaber bunları 1964'te halkaların deformasyonlarına bağladı [@gerstenhaber1964]. Diferansiyel formlar üzerine teorem 1962'dendir [@hochschildkostantrosenberg1962]. Ayrıca [@weibel1999] kaynağına bakın.

## Buradan nereye

Bölüm 10'da bir normal alt grup için bir spektral dizi vardır ve bir Lie cebirinin bir ideali için de aynı biçimde bir spektral dizi vardır. Kompakt bağlantılı bir Lie grubu için, Lie cebirinin gerçek kohomolojisi uzayın kohomolojisidir ve bu, $H^3(\mathfrak{sl}_2, k)$ grubunu açıklar. Varyetelerin ve karmaşık manifoldların deformasyonları da aynı şemayı izler: birinci mertebeden deformasyonlar bir grupta, engeller sıradaki gruptadır. Hochschild homolojisi, devirli homolojinin başlangıcıdır [@loday1998].

Mathlib'de [@mathlib2026] `UniversalEnvelopingAlgebra`, `LieAlgebra.Extension` içinde Lie cebirlerinin genişlemeleri ve cisimler için `Algebra.IsSeparable` olarak ayrılabilir cebirler vardır. `LieModule.Cohomology` düşük dereceli kozincirleri içerir. Hochschild kohomolojisi bulamadık.

## Başka kitaplar {#sec:lieh-other-books}

Weibel'de [@weibel1994, Bölüm 7 ve 9] iki teori de vardır. Jacobson [@jacobson1962], Lie cebirleri üzerine teoremleri açık koçevrimlerle ispatlar. Loday [@loday1998], Hochschild homolojisi için başvuru kaynağıdır. Önce @eq:lieh-ce içindeki işaretleri karşılaştırın.
