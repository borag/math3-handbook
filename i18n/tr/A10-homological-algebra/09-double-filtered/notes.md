---
title: "Notlar"
source: content/A10-homological-algebra/09-double-filtered/notes.md
source_hash: "374db3e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leray spektral dizileri 1946'da demetler için buldu [@leray1946]. Cartan ve Eilenberg, filtrelenmiş kompleksler ve çift kompleksler teorisine cebirsel biçimini verdi. Kitaplarında iki filtrasyon ve halka değişimi vardır [@cartaneilenberg1956, Bölüm XV ve XVI]. Godement çift kompleksleri demetlerin kohomolojisi için kullandı [@godement1958].

## Buradan nereye

Bölüm 10, iki diziyi bütün bir kompleksin bir çözülümüne uygular ve iki funktörün bileşkesinin spektral dizisini elde eder. G10'da bir fibrasyon, bir uzayın kozincirlerinin bir filtrasyonunu verir ve G14'te bir açık örtü, Čech kohomolojisinin çift kompleksini verir. @sec:dbcx-fails kısmındaki başarısızlık, Bölüm 13'ün sınırsız komplekslerin özel çözülümleriyle çalışmasının bir nedenidir.

Mathlib'de [@mathlib2026] bir çift kompleksin toplam kompleksi `HomologicalComplex₂.total` olarak ve Abel kategorilerinde spektral nesneler vardır. Orada filtrelenmiş bir kompleks için yakınsama teoremi bulamadık.

## Başka kitaplar {#sec:dbcx-other-books}

Weibel'de [@weibel1994, Kısım 5.4-5.6] aynı teoremler homoloji için vardır; tam filtrasyonlar da vardır. Orada ikinci dizide de filtrasyonu $p$ sayar.
