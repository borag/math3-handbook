---
title: Notlar
source: content/D12-algorithms/05-union-find/notes.md
source_hash: "419301d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

B. A. Galler ve M. J. Fischer, 1964'te bir derleyicinin tek bir değişken olarak ele alması gereken adlar için bir denklik bağıntısının sınıflarını ağaçlar olarak tuttu [@galler1964]. J. E. Hopcroft ve J. D. Ullman, 1973'te $O(m \log^{*} n)$ sınırını ispatladı [@hopcroft1973b]. R. E. Tarjan, 1975'te $\alpha$ ile verilen sınırı ispatladı [@tarjan1975] ve 1979'da geniş bir işaretçi algoritmaları sınıfının daha iyisini yapamayacağını gösterdi [@tarjan1979]. Tarjan ve J. van Leeuwen, 1984'te yol yarılamayı, yol bölmeyi ve daha pek çok başka varyantı analiz etti [@tarjan1984]. M. L. Fredman ve M. E. Saks, 1989'da hücre sorgusu modelinde alt sınırı ispatladı [@fredman1989]. R. Seidel ve M. Sharir, 2005'te yukarıdan aşağıya analizi verdi [@seidel2005].

W. Ackermann, fonksiyonunu 1928'de, Hilbert'in gerçek sayıları kurma yöntemi üzerine bir makalede yayımladı [@ackermann1928]. J. B. Kruskal, en küçük kapsayan ağaçlar için algoritmasını 1956'da yayımladı [@kruskal1956]. A. V. Aho, J. E. Hopcroft ve J. D. Ullman, 1976'da en küçük ortak ataları inceledi [@aho1976]. S. R. Broadbent ve J. M. Hammersley, 1957'de perkolasyonu tanıttı [@broadbent1957] ve M. E. J. Newman ile R. M. Ziff, 2000'de eşiğini birleştir-bul ile hesapladı [@newman2000].

## Buradan nereye

Bölüm 6, 7 ve 9, `unionfind` paketini içe aktarır. Bölüm 7 onu Kruskal algoritması ve Borůvka algoritması için kullanır. F5, ilkel özyinelemeyi ele alır ve Ackermann fonksiyonunun hesaplanabilir ama ilkel özyinelemeli olmadığını ispatlar.

## Başka kitaplar

T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 19] ayrık küme ormanlarını ele alır ve $\alpha(n)$ ile verilen sınır için yaptıkları ispat, @sec:dsu-alpha kısmındaki ispattır. D. E. Knuth [@knuth1997, Kısım 2.3.3] denklik bağıntıları için Galler ile Fischer'in algoritmasını ele alır.
