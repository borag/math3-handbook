---
title: "Notlar"
source: content/C7-combinatorial-optimization/06-matching-polytope/notes.md
source_hash: "c2d91f17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Birkhoff, çift stokastik matrisler üzerine teoremi 1946'da yayımladı [@birkhoff1946]. Von Neumann ona, atama problemine denk olan bir oyun üzerine 1953 tarihli bir makalede ulaştı [@vonneumann1953]. Edmonds 1965'te bütün çizgelerin eşlemelerini, ispatı algoritması olmak üzere, doğrusal eşitsizliklerle betimledi [@edmonds1965a]. Edmonds ve Johnson 1973'te $T$-birleşimlerini ve postacıyı ele aldı [@edmondsjohnson1973].

Pulleyblank ve Edmonds 1974'te hangi eşitsizliklerin faset olduğunu buldu [@pulleyblankedmonds1974]. Cunningham ve Marsh 1978'de dual programın tam sayılı optimal çözümleri olduğunu ispatladı [@cunninghammarsh1978]. Padberg ve Rao 1982'de en küçük tek kesimi buldu [@padbergrao1982]. Ayırma üzerine genel teorem 1981 tarihlidir [@grotschellovaszschrijver1981].

Yannakakis 1991'de genişletilmiş formülasyonları negatif olmayan çarpanlara ayırmalarla ilişkilendirdi ve polinom büyüklüğünde hiçbir *simetrik* doğrusal programın eşlemeleri ya da turları betimlemediğini gösterdi [@yannakakis1991]. “Simetrik” sözcüğünü turlar için Fiorini ve ortak yazarları [@fiorini2015], eşlemeler için Rothvoss [@rothvoss2017] kaldırdı. Yalıtma lemması Mulmuley, Vazirani ve Vazirani'nin 1987 tarihli makalesindendir [@mulmuley1987].

Yarı tanımlı bir program, negatif özdeğeri olmayan simetrik bir matris arar ve doğrusal bir programdan daha geneldir. Mükemmel eşleme politopu, küçük bir yarı tanımlı programın gölgesi olabilir mi? OpenAI şirketinin 5 Ekim 2026 tarihli bir ön baskısı bunun olanaksız olduğunu iddia ediyor [@openai2026matchpsd]. Bir $c' > 0$ ve yeterince büyük her çift $n$ için, $\operatorname{PM}(K_n)$'nin bu türden her kesin betimlemesinin büyüklüğünün en az $2^{c'n}$ olduğunu söylüyor. 27 Aralık 2026 itibarıyla hakem incelemesinden geçmiş bir sürümünü bulamadık ve bu kitaptaki hiçbir şey bu iddiayı kullanmaz.

## Buradan nereye

Bölüm 7'de bütün çiçek eşitsizlikleri, köşelerin eşitsizliklerinden bir yuvarlama turuyla ortaya çıkar. Bölüm 12, bir turun uzunluğunu sınırlamak için mükemmel eşleme politopunu ve $T$-birleşimi çokyüzlüsünü kullanır.

## Başka kitaplar

[@schrijver2003] iki parçalı durumu Bölüm 18'de, eşleme politoplarını Bölüm 25'te, algoritmayı Bölüm 26'da, ayrıt örtülerini Bölüm 27'de ve $T$-birleşimlerini Bölüm 29'da ele alır. [@kortevygen2018] kitabında politoplar Bölüm 11'dedir, Bölüm 12'de Padberg ve Rao teoremiyle birlikte $T$-birleşimleri vardır. Lovász ve Plummer'ın kitabında Bölüm 7'de eşlemeler ve doğrusal programlar, Bölüm 8'de determinantlar, Bölüm 9'da algoritmalar vardır [@lovaszplummer1986].

Mathlib'de Birkhoff teoremi `doublyStochastic_eq_convexHull_permMatrix`, köşeler de `extremePoints_doublyStochastic` adıyla vardır [@mathlib2026]. Bulabildiğimiz kadarıyla genel bir çizgenin eşleme politopu orada yoktur.
