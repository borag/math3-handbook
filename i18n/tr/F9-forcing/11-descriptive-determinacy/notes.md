---
title: Notlar
source: content/F9-forcing/11-descriptive-determinacy/notes.md
source_hash: "73e995b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Henri Lebesgue 1905'te bir Borel kümesinin izdüşümünün bir Borel kümesi olduğunu kullandı ve bunu aşikâr bir olgu saydı [@lebesgue1905]. On yıl sonra, Moskova'da Nikolai Lusin'in öğrencisi olan Mikhail Suslin hatayı buldu. 1917 tarihli kısa makalesinde analitik kümeleri tanımladı ve kendisi ve tümleyeni analitik olan bir kümenin Borel olduğunu ispatsız olarak ifade etti [@suslin1917]. Lusin bu kümelerin düzenliliğini aynı ciltte duyurdu [@lusin1917]. Suslin 1919'da öldü. 1925'te Lusin ve Wacław Sierpiński projektif kümeleri tanıttı ve kısa süre sonra daha ileri gitmek mümkün olmadı. Kısım 11.6 bunun nedenini açıklar: Kurt Gödel 1938'de $\mathbf{L}$ içinde ölçülebilir olmayan basit bir küme bulunduğunu gördü. Mutlaklık teoremi Joseph Shoenfield'a aittir [@shoenfield1961]. Richard Mansfield $\boldsymbol{\Sigma}^1_2$ kümeleri için bir mükemmel küme teoremi ispatladı [@mansfield1970].

Stanisław Mazur, Kısım 11.8'deki oyunu İkinci Dünya Savaşı'ndan önce icat etti, Stefan Banach da oyun hakkındaki teoremi buldu. Genel bir biçimin yayımlanmış ilk ispatı John Oxtoby'ye aittir [@oxtoby1957]. David Gale ve Frank Stewart 1953'te açık oyunlar hakkındaki teoremi ispatladı ve oyunların hepsinin belirlenmiş olmadığını gösterdi [@galestewart1953]. Morton Davis $\boldsymbol{\Sigma}^0_3$ oyunlarını çözdü ve mükemmel küme oyununu yazıya döktü [@mortondavis1964]. Jan Mycielski ve Hugo Steinhaus 1962'de belirlenmişlik aksiyomunu önerdi [@mycielskisteinhaus1962]. Ölçülebilir kardinal 1970'te Donald Martin'in teoremiyle konuya girdi [@martin1970] ve Martin beş yıl sonra Borel belirlenmişliğini onu kullanmadan ispatladı [@martin1975].

## Buradan nereye

F17 cildi gerçek sayıların tanımlanabilir kümelerini, F16 cildi ise Kısım 11.9'daki büyük kardinalleri inceler. Kısım 11.5'teki mutlaklık, kümeler teorisinin zorlama kullanan her dalında bir araçtır.

## Başka kitaplar

[@kechris1995] kitabı Borel kümeleri, analitik kümeler ve bunların oyunları üzerine standart metindir. [@moschovakis2009] kitabı projektif kümelere ve belirlenmişliğe kadar ilerler ve tarihçeyi ayrıntılı olarak anlatır. Büyük kardinallerden belirlenmişliğe giden yol için bkz. [@kanamori2003, Bölüm 6]. Daha kısa anlatımlar için bkz. [@jech2003, Bölüm 11, 25 ve 33]. Ölçü ve kategori [@oxtoby1980] içinde yan yana durur.

Mathlib'de analitik kümeler `MeasureTheory.AnalyticSet`, Lusin'in ayırma teoremi `MeasureTheory.AnalyticSet.measurablySeparable`, Suslin teoremi de `MeasureTheory.AnalyticSet.measurableSet_of_compl` adıyla bulunur [@mathlib2026]. Baire özelliğine sahip bir küme orada bir `BaireMeasurableSet` olarak geçer. Mükemmel küme teoremi orada kapalı kümeler için vardır. Sven Manthe, Borel belirlenmişliğinin ispatını Lean'de biçimselleştirdi [@manthe2026].
