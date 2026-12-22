---
title: Notlar
source: content/D1-discrete-mathematics/11-trees/notes.md
source_hash: "a7ba0902"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kirchhoff, 1847'de bir elektrik şebekesinin kapsayan ağaçlarını bir determinantla saydı [@kirchhoff1847]. Bu, ağaç sözcüğünün bu anlamda kullanılmasından önceydi. Cayley, 1857'de ağaçları diferansiyel operatörler üzerine bir çalışmada sayarken onlara ad verdi. Daha sonra ağaçlarla kimyasal molekülleri saydı. 1889'da $n$ etiketli köşe üzerinde $n^{n-2}$ ağaç bulunduğunu ileri sürdü [@cayley1889]. Borchardt bu sayıyı 1860'ta determinantlarla bulmuştu [@borchardt1860] ve Cayley onun makalesine atıf yapar. Kodlarla ispat, 1918'de Prüfer'e aittir [@pruefer1918].

En küçük kapsayan ağaç için ilk algoritma, güney Moravya için bir elektrik şebekesi planlayan Borůvka'ya aittir ve 1926 tarihlidir [@boruvka1926]. Jarník, tek bir ağacı büyüten algoritmayı 1930'da, Borůvka'ya mektup olarak yazılmış bir makalede anlattı [@jarnik1930]. Kruskal algoritmasını 1956'da verdi [@kruskal1956]. Prim ise 1957'de telefon şebekeleri için Jarník'in algoritmasını yeniden buldu [@prim1957]. Galler ve Fischer, birleştir-bul yapısının ormanını 1964'te anlattı [@galler1964]. Tarjan 1975'te, $n$ eleman üzerinde $m$ işlem için büyüklüğe göre birleştirmenin yol sıkıştırma ile birlikte $m \, \alpha(n)$ ile orantılı zaman aldığını ispatladı [@tarjan1975]. Schrijver, en küçük kapsayan ağacın ilk tarihçesini kaynaklardan alıntılarla anlatır [@schrijver2005].

## Buradan nereye

Bölüm 12, iki tür ayrıt arasında dönüşümlü giden yollarla eşlemeleri bulur ve araması ağaçlar büyütür. Bölüm 13 çizgeleri boyar ve bir ağaç için yalnızca iki renk yeter. Bu bölümdeki köklü ağaçlar, algoritmalara ayrılmış sonraki bir ciltteki ikili arama ağaçları ve yığınlardır. En küçük kapsayan ağaç orada en kısa yollar ve ağ akışlarıyla birlikte yeniden karşımıza çıkar. Matris-ağaç teoremi, çizgeleri matrislerinin özdeğerleri üzerinden inceleyen cebirsel çizge teorisine aittir. Rastgele ağaçlar ve izomorfizma farkıyla ağaç sayısı, analitik kombinatoriğin konularıdır.

## Başka kitaplar

[@west2001, Kısım 2.1-2.3] ağaçların betimlemelerini, Prüfer kodlarını, matris-ağaç teoremini ve Kruskal ile Prim algoritmalarını çok sayıda alıştırmayla ele alır. [@bondy2008, Bölüm 4] ağaçları ve kapsayan ağaçları özenle işler. [@diestel2017, Kısım 1.5] kısa ve yoğundur. [@lovasz2003, Bölüm 8 ve 9] ağaçları birkaç yolla sayar ve açgözlü algoritmaları tartışır.
