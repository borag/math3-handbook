---
title: "Notlar"
source: content/C7-combinatorial-optimization/05-weighted-matchings/notes.md
source_hash: "95941aaf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Macar yöntemi adını 1931 tarihli iki makaleden alır. Kőnig, iki parçalı bir çizgenin en büyük eşlemesinin en küçük köşe örtüsü kadar büyük olduğunu gösterdi [@konig1931] ve Egerváry bunu ağırlıklara genişletti [@egervary1931]. Kuhn 1955'te onların düşüncelerinden bir algoritma yaptı ve ona onların adını verdi [@kuhn1955]. Munkres 1957'de atama ve ulaştırma problemleri için yöntemler verdi [@munkres1957]. Çok sonra, Jacobi'nin aynı problemi on dokuzuncu yüzyılda, diferansiyel denklemlerle ilgili bir soru için çözmüş olduğu ortaya çıktı. Makalesi ölümünden sonra, 1865'te yayımlandı [@jacobi1865]. Ollivier onun yöntemini açıklar ve Macar yöntemiyle karşılaştırır [@ollivier2022].

Edmonds çiçek algoritmasını 1965'te yayımladı [@edmonds1965]. Aynı yıl ağırlıkları ekledi ve bütün eşlemeleri doğrusal eşitsizliklerle betimledi [@edmonds1965a]. Postacı için soruyu Kwan sordu ve bir test verdi: iki kez çizilen ayrıtların bir kümesi, her döngüde uzunluğun en çok yarısına sahipse en iyisidir [@kwan1962]. Bu, @exr:wmat-negative-join alıştırmasının testidir. Edmonds ve Johnson, 1973 tarihli bir makalede problemi eşlemelerle çözdü [@edmondsjohnson1973]. Hadlock 1975'te eşlemeleri düzlemsel çizgelerin kesimleri için kullandı [@hadlock1975]. Jünger ve Pulleyblank 1993'te eşlemeler, ağaçlar ve turlar için geometrik dual çözümleri betimledi [@jungerpulleyblank1993].

Daha hızlı algoritmaların arayışı sürüyor. @sec:wmat-computing içindeki sınırlar hakem incelemesinden geçmiş makalelerdendir. OpenAI şirketinin Eylül 2026 tarihli bir raporu, basit bir çizgenin bir en büyük eşlemesini en az $\frac23$ olasılıkla $(n + m)^{1 + o(1)}$ adımda bulan bir rastgele algoritma iddia ediyor [@openai2026matchtime]. 27 Aralık 2026 itibarıyla hakem incelemesinden geçmiş bir sürümünü bulamadık ve bu kitaptaki hiçbir şey onu kullanmaz.

## Buradan nereye

Bölüm 6, @thm:wmat-edmonds-weighted teoremini ters çevirir ve ondan mükemmel eşlemelerin politopunu okur; $T$-birleşimleri için de aynı türden bir sonuç bulur. Bölüm 10'da çemberler ve hendekler, hızlı ve kesin bir algoritmanın bilinmediği problemler için büyür ve dual çözüm, cevabın en iyisinden ne kadar uzak olduğunu gösterir. Bölüm 12'de bir ağacın derecesi tek sayı olan köşeleri üzerindeki bir en ucuz mükemmel eşleme, bütün şehirlerden geçen kısa bir tur bulmaya yardım eder.

## Başka kitaplar

[@schrijver2003, Bölüm 17] atama problemini, aynı kitabın Bölüm 26'sı Edmonds'ın ağırlıklı algoritmasını, Bölüm 29'u $T$-birleşimlerini ve postacıyı ele alır. [@kortevygen2018, Bölüm 11] içinde ağırlıklı algoritmanın $O(n^3)$ adımlık bir sürümü, [@kortevygen2018, Bölüm 12] içinde $T$-birleşimleri vardır. [@cookcunningham1998, Bölüm 5] de eşlemeler hakkındadır.

Mathlib'de mükemmel eşlemeler `SimpleGraph.Subgraph.IsPerfectMatching`, Tutte teoremi ise `SimpleGraph.tutte` adıyla vardır [@mathlib2026]. Orada maliyetli eşlemeler bulamadık.
