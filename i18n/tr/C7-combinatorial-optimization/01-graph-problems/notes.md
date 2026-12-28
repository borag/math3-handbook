---
title: Notlar
source: content/C7-combinatorial-optimization/01-graph-problems/notes.md
source_hash: "ef65c0ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Sonlu sayıda adayı olan sorular eskidir. Schrijver'in tarihçesi [@schrijver2005], 1832 tarihli, gezgin satıcılar için yazılmış ve Almanya ile İsviçre'de iyi turlar anlatan bir el kitabından alıntı yapar. Psikolog Robert L. Thorndike'ın işlere insan seçimi üzerine 1949 tarihli bir konuşmasından da alıntı yapar. Bir matematikçi ona permütasyonların sayısının sonlu olduğunu, dolayısıyla yalnızca hepsini deneyip en iyisini seçmek gerektiğini söylemişti. Thorndike on kişi ve on iş için üç buçuk milyondan fazla permütasyon saydı.

Jack Edmonds sonlu sayıda adımdan fazlasını istedi. Eşlemeler üzerine 1965 tarihli makalesinde [@edmonds1965] “bir çizgede en çok ayrıtlı bir eşlemeyi bulmak için *iyi* bir algoritmanın varlığını” iddia eder. Cebirsel ve üstel mertebe arasındaki farkın uygulamada, sonlu ile sonlu olmayan arasındaki farktan daha önemli olabileceğini açıklar. Alan Cobham, polinom zamanlı algoritması olan fonksiyonların sınıfını aynı yıl bir makalede betimledi [@cobham1965]. Edmonds 1965 tarihli ikinci bir makalede [@edmonds1965b] iyi bir karakterizasyon ister. Bir sonucu az işle doğrulamak isteyen bir denetçi hayal eder ve iyi bir karakterizasyonun iyi bir algoritma vermek zorunda olmadığını belirtir. Örneği bir matroidin bölüntüsüdür; bu, Bölüm 8'in bir konusudur.

Farkas lemması 1902'dendir [@farkas1902]. Bareiss tam sayılarla yok etmesini 1968'de yayımladı [@bareiss1968]. Kasabaların alt kümeleri üzerindeki tablo Bellman'a [@bellman1962] ve Held ile Karp'a [@held1962] aittir. Karp, en büyük kesimi ve sırt çantası problemini 1972 tarihli listesine koydu [@karp1972]. Ibarra ile Kim 1975'te sırt çantası problemi için hızlı yaklaşım algoritmaları verdi [@ibarrakim1975].

## Buradan nereye

Bölüm 2 olurlu kümeleri vektörler olarak yazar ve doğrusal programlar için @prop:gopt-lp-certificate önermesini kullanır. Rota ve ağ Bölüm 3'te, çiftler Bölüm 5 ve 6'da geri döner. Tur Bölüm 12'nin konusudur. Bölme Bölüm 11'de geri döner; orada matrisli bir gevşetme iyi bir oran verir. Bölüm 10, maliyetli örtüler için gevşetmeler kullanır. Bazı oranların erişim dışında olduğunun ispatı D14'e aittir.

## Başka kitaplar

[@kortevygen2018, Bölüm 1] eksiksiz arama ve çalışma süreleriyle başlar. [@grotschellovaszschrijver1988, Bölüm 1] sayıların büyüklüklerini ve “güçlü polinom zamanlı”nın anlamını daha özenle verir. [@schrijver2003, Bölüm 1-5] konunun kullandığı, çizgeler, karmaşıklık ve çokyüzlüler hakkındaki olguları toplar.

Mathlib'de eşlemeler `SimpleGraph.Subgraph.IsMatching`, en küçük bir köşe örtüsünün büyüklüğü ise `SimpleGraph.vertexCoverNum` adıyla vardır [@mathlib2026].
