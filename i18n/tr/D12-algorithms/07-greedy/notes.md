---
title: Notlar
source: content/D12-algorithms/07-greedy/notes.md
source_hash: "cd116c7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

O. Borůvka, en küçük kapsayan ağaçlar için ilk algoritmayı 1926'da, Moravya'daki bir elektrik şebekesi için buldu [@boruvka1926]. V. Jarník, tek bir ağacı büyüten yöntemi 1930'da verdi [@jarnik1930]. J. B. Kruskal ile R. C. Prim kendi algoritmalarını 1956 ve 1957'de yeniden buldular [@kruskal1956; @prim1957]. R. L. Graham ile P. Hell bu tarihi anlatır [@graham1985]. H. Whitney matroidleri 1935'te, vektörlerin bağımsızlığından ve çizgelerin ormanlarından yola çıkarak tanımladı [@whitney1935]. R. Rado 1957'de, bir matroidde ağırlığa göre azalan sırayla seçmenin optimal olduğunu ispatladı [@rado1957]. D. Gale, @exr:grd-gale-paper alıştırmasındaki daha güçlü biçimi 1968'de ispatladı [@gale1968]. J. Edmonds ise karşıtını ve politopun betimlemesini 1971'de ispatladı [@edmonds1971].

C. E. Shannon bilgi teorisini 1948'de kurdu ve sınırları entropi ile ispatladı [@shannon1948]. L. G. Kraft eşitsizliğini 1949'da bir yüksek lisans tezinde ispatladı [@kraft1949]. D. A. Huffman optimal kodları MIT'de öğrenciyken buldu ve 1952'de yayımladı [@huffman1952]. J. R. Jackson 1955'te, önce en erken son teslim zamanı kuralının en büyük gecikmeyi en küçük yaptığını ispatladı [@jackson1955]. W. E. Smith oranlar kuralını 1956'da verdi [@smith1956]. V. Chvátal 1979'da, ağırlıklı açgözlü küme örtüsü için $H_n$ sınırını ispatladı [@chvatal1979]. J. Kleinberg ile É. Tardos iki ispat yöntemini “açgözlü önde kalır” (greedy stays ahead) ve “değiştirme argümanı” (exchange argument) diye adlandırdılar [@kleinberg2006]. D. R. Karger, P. N. Klein ve R. E. Tarjan 1995'te doğrusal beklenen zamanda çalışan rastgele algoritmayı buldular [@karger1995].

## Buradan nereye

Bölüm 8, madenî para problemini ve 0-1 sırt çantası problemini dinamik programlama ile çözer. Bölüm 9, bir akışa yolları birer birer ekler ama önceki seçimleri ters ayrıtlar boyunca geri alır. Bölüm 11, küme örtüsünün ve 0-1 sırt çantası probleminin NP-zor olduğunu gösterir. D13 matroidleri derinlemesine ele alır. C7 Kombinatoryal Optimizasyon ve D25, açgözlü algoritmayı küme örtüsü ve altmodüler fonksiyonlar için bir yaklaşım olarak inceler.

## Başka kitaplar

J. Kleinberg ile É. Tardos [@kleinberg2006, Bölüm 4], aralık çizelgelemeyi, gecikmeyi, Huffman kodlarını ve en küçük kapsayan ağaçları bu bölümdeki iki ispat yöntemiyle ele alır. T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 15 ve 21], açgözlü algoritmaları, Huffman kodlarını ve en küçük kapsayan ağaçları verir. J. Oxley [@oxley2011] matroidler üzerine standart kaynaktır. A. Schrijver [@schrijver2005] ise kapsayan ağaçlar ve başka problemler için açgözlü algoritmanın tarihini anlatır.
