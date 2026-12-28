---
title: Notlar
source: content/C7-combinatorial-optimization/04-flows-cuts/notes.md
source_hash: "e13d2325"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ford ve Fulkerson en büyük akış ve en küçük kesim teoremini 1956'da ispatladı [@ford1956]. Akışları, kullanımlarıyla ve maliyetlerle birlikte, 1962 tarihli kitaplarında ele aldılar [@ford1962]. Gomory ve Hu kesimlerin ağacını 1961'de buldu [@gomoryhu1961], Hu iki malı 1963'te ele aldı [@hu1963]. Edmonds ve Karp 1972'de artırıcı yollar için polinom sınırlar verdi [@edmonds1972]. İtme ve yeniden etiketleme yöntemi Goldberg ve Tarjan'ındır [@goldberg1988], ortalaması en küçük olan döngülerin seçimi de öyle [@goldbergtarjan1989]. Rastgele daraltma Karger'den gelir [@karger1993]. En büyük bitişiklik sırasını Stoer ve Wagner kullanır [@stoerwagner1997].

## Buradan nereye

Atama problemi Bölüm 5'te geri gelir ve orada eşlemelerle çözülür. Bölüm 6, bir tarafındaki köşe sayısı tek sayı olan en küçük kesimlere gerek duyar ve onları bir Gomory-Hu ağacında bulur. @lem:fcut-cut-submodular eşitsizlikleri, Bölüm 9'daki alt modüler fonksiyonların örnek aldığı modeldir. Bölüm 12'de bir program, gezgin satıcı probleminin eksik eşitsizliklerini bir global en küçük kesimle bulur.

Parçalarının büyüklüğüne göre küçük olan bir kesim için ne söylenebilir? Böyle *en seyrek kesimler* ve bunların bulunmadığı çizgeler, yani genişletici çizgeler, sözde rastgelelik ve spektral çizge teorisi ciltlerinin konusudur.

## Başka kitaplar

[@schrijver2003, Bölüm 10-12 ve 15] akışları, maliyetleri ve bütün çiftler için en küçük kesimleri uzun tarihsel notlarla ele alır. [@kortevygen2018, Bölüm 8 ve 9] daha kısadır. [@ahuja1993] içinde uygulamadan birçok model vardır.

Mathlib'de çizgeler ve yönlü çizgeler vardır [@mathlib2026]. Orada akışları, kapasiteli kesimleri ya da bu bölümün teoremlerini bulamadık.
