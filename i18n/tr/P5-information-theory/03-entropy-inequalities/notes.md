---
title: Notlar
source: content/P5-information-theory/03-entropy-inequalities/notes.md
source_hash: "31177dc0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Lynn Loomis ve Hassler Whitney, bir cisim ile gölgeleri arasındaki eşitsizliği 1949'da ispatladı [@loomiswhitney1949]. @sec:shea-han kısmındaki eşitsizlik adını Te Sun Han'dan ve onun 1978 tarihli makalesinden alır [@han1978]. James Shearer'ın eşitsizliği 1986'da, Fan Chung, Ronald Graham ve Peter Frankl ile yazdığı, kesişimleri üzerinde koşullar bulunan küme aileleri hakkındaki bir makalede ortaya çıktı [@chung1986]. @exr:shea-triangle-families oradandır.

Ehud Friedgut ve Jeff Kahn 1998'de, $m$ ayrıtlı bir çizgede bir çizgenin kopyalarının en büyük sayısını sabit bir çarpan farkıyla buldu [@friedgutkahn1998]. Üst sınırı ilk olarak Noga Alon 1981'de ispatlamıştı [@galvin2014, Kısım 4]. Kahn'ın bağımsız kümeler için sınırı 2001'den [@kahn2001], Zhao'nun bütün düzenli çizgeler için teoremi 2010'dandır [@zhao2010].

Lev Brègman, teoremini 1973'te, Henryk Minc'in 1963'te öne sürdüğü sanıya uygun olarak ispatladı. Jaikumar Radhakrishnan entropili ispatı 1997'de verdi [@radhakrishnan1997].

Imre Ruzsa 2009'da kümelerin toplamlarını entropilerle karşılaştırdı [@ruzsa2009], Terence Tao da 2010'da entropi için bir toplamlar teorisi geliştirdi [@tao2010]. Ruzsa, @exr:shea-three-sums alıştırmasındaki eşitsizliği ispatladı ve Katalin Gyarmati ve Máté Matolcsi ile birlikte onu daha çok kümenin toplamlarına genişletti [@gyarmati2010]. Timothy Gowers, Ben Green, Freddie Manners ve Terence Tao, bitler için Marton sanısını bu dilde ispatladı [@gowers2025].

Zhen Zhang ve Raymond Yeung 1998'de, dört değişken için Shannon'ınkilerden çıkmayan ilk eşitsizliği yayımladı [@zhangyeung1998]. Bugün bunlardan çok daha fazlası bilinmektedir [@dougherty2011].

## Buradan nereye

D8, toplamların entropisini daha ileri götürecektir. D4'ün, toplamları neredeyse aynı olan birçok boyamaya ihtiyacı vardır, D7 ise küme ailelerini bir birleşimin entropisiyle sınırlar. Bilgisayar biliminde, her ayrıt için bir tabloyla, @thm:shea-friedgut-kahn sınırı, @ex:shea-tables içindeki gibi, tabloların birleştirilmesinden çıkan tablonun büyüklüğünü sınırlar. Bu ciltte sonraki bölümler dosyalara ve kanallara döner. Bölüm 10'da yoğunluğu olan değişkenlerin toplamları için eşitsizlikler vardır.

## Başka kitaplar

Yury Polyanskiy ve Yihong Wu, Han ve Shearer eşitsizliklerini kombinatorikteki kullanımlarıyla birlikte ele alır [@polyanskiywu2025, Bölüm 1 ve 8]. Thomas Cover ve Joy Thomas'ın kitabında alt kümeler üzerinden ortalamalar, eşitsizlikler üzerine bir bölümdedir [@coverthomas2006, Bölüm 17]. David Galvin'in ders notları yalnızca entropi ve sayma üzerinedir; Friedgut ile Kahn'ın alt sınırını ve Brègman teoremini ispatlar [@galvin2014]. Noga Alon ve Joel Spencer'ın olasılıksal yöntem üzerine kitabında da entropi üzerine bir kısım vardır [@alon2016].

## Lean

Mathlib'de basit çizgelerin homomorfizmaları ve etiketli kopyaları, düzenli çizgeler ve bir matrisin permanentı vardır [@mathlib2026]. Han ve Shearer eşitsizlikleri, Kahn ve Brègman sınırları ve toplamların entropisi orada bulunamadı. @exr:shea-lean-projections, üç izdüşüm durumunu entropi olmadan ispatlar.
