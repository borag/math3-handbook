---
title: Notlar
source: content/F9-forcing/03-choice-gch-in-l/notes.md
source_hash: "0d83415f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kurt Gödel, AC'nin ve GCH'nin tutarlılığını 1938'de duyurdu [@godel1938], 1940 tarihli kitabı ise tam ispatları içerir [@godel1940]. Ronald Jensen $\mathbf{L}$'yi çok daha yakından inceledi. [@jensen1972] makalesi elmas ilkesini ve $\mathbf{L}$ içindeki Suslin ağacını içerir.

Michail Suslin'in sorusu, Fundamenta Mathematicae'nin ilk cildindeki Problem 3'tür [@suslin1920]. Đuro Kurepa, dallanmış kümeler üzerine çalışmasında bu soruyu ağaçlar hakkında bir soruya dönüştürdü [@kurepa1935]. Bu çalışma Nachman Aronszajn'ın ağacını da içerir. Stanley Tennenbaum [@tennenbaum1968] ve Thomas Jech [@jech1967], ZFC'nin bir Suslin doğrusunun varlığını çürütmediğini zorlama ile gösterdi. Robert Solovay ve Tennenbaum, ZFC'nin bunu ispatlamadığını gösterdi [@solovaytennenbaum1971].

## Buradan nereye

Bölüm 6 ve 8 sık sık GCH'nin bir modelinden başlar ve @thm:gchl-consistency bunu hiçbir bedel olmadan verir. Kısım 7.6, Suslin ağaçlarını kısmi sıralı kümeler olarak kullanır, Kısım 9.4 ve 9.7 ise bu ağaçların bulunmadığı bir model verir. Bölüm 10, yoğunlaşma lemmasını ölçülebilir kardinaller için kullanır. Kısım 11.6, $\mathbf{L}$'nin gerçek sayılarını ve onların iyi sıralamasını ele alır.

## Başka kitaplar

[@kunen2011, Kısım II.6, III.5 ve III.7] ve [@jech2003, Bölüm 9, 13 ve 15] kitapları bu bölümün bütün konularını işler. [@devlin1984] kitabı ilk sayfasından son sayfasına kadar $\mathbf{L}$ hakkındadır.

Mathlib'de club kümeleri `IsClub`, durağan kümeler `IsStationary` olarak, $\mathfrak{c}$ ve $\aleph_1$ kardinalleri de `Cardinal.continuum` ve `Cardinal.aleph 1` olarak vardır [@mathlib2026]. GCH orada tek satırda ifade edilebilir. $\mathbf{L}$ sınıfı ve Suslin ağaçları henüz orada yoktur.
