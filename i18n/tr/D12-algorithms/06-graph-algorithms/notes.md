---
title: Notlar
source: content/D12-algorithms/06-graph-algorithms/notes.md
source_hash: "b9017669"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

E. F. Moore 1959'da bir labirenti genişlik öncelikli aramayla taradı [@moore1959] ve E. W. Dijkstra aynı yıl kendi algoritmasını yayımladı [@dijkstra1959]. A. Schrijver, tekrarlı gevşetme yöntemini 1956'da L. R. Ford'a, 1958'de R. Bellman'a [@bellman1958] ve Moore'a bağlar [@schrijver2005]. A. B. Kahn 1962'de, kaynakları çıkararak büyük görev ağlarını sıraladı [@kahn1962]. Aynı yıl R. W. Floyd, bütün çiftler için kısa yöntemini yayımladı [@floyd1962] ve S. Warshall, geçişken kapanışın arkasındaki Boole matrisleri teoremini ispatladı [@warshall1962]. R. E. Tarjan 1972'de derinlik öncelikli aramayı genel bir araç hâline getirdi [@tarjan1972] ve güçlü bileşenler ile iki bağlantılı bileşenler için doğrusal algoritmalar verdi. Cormen ve ortak yazarları, iki geçişli algoritmayı onu yayımlamayan S. R. Kosaraju'ya ve M. Sharir'e bağlar [@cormen2022; @sharir1981]. D. B. Johnson 1977'de seyrek çizgeler için yeniden ağırlıklandırmayı verdi [@johnson1977]. B. Aspvall, M. F. Plass ve R. E. Tarjan 1979'da 2-sağlanabilirlik problemini güçlü bileşenlerle çözdü [@aspvall1979]. R. M. Karp 1990'da rastgele bir yönlü çizgenin dev güçlü bileşenini buldu [@karp1990].

## Buradan nereye

Bölüm 8, Bellman-Ford ve Floyd-Warshall algoritmalarını dinamik programlar olarak okur ve döngüsüz bir çizgedeki yollar bunun ilk örneğidir. Bölüm 9, yönlü çizgelerde genişlik öncelikli aramayla artık ağlardaki artırıcı yolları bulur. Bölüm 11, bir çizgenin bütün köşelerinden geçen bir yolu olup olmadığını sorar. En uzun yollar bu soruya götürür. Bölüm 12, 3-SAT'ın NP-tam olduğunu gösterir. 2-SAT için ise bu bölümdeki doğrusal algoritma vardır. D3, yönlü çizgeleri, turnuvaları ve sıralarını derinlemesine ele alır.

## Başka kitaplar

T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 20, 22 ve 23], derinlik öncelikli aramayı, güçlü bileşenleri, tek kaynaklı ve bütün çiftler için en kısa yolları ve fark kısıtlarını aşağı yukarı aynı düzeyde ele alır. D. E. Knuth [@knuth1968, Kısım 2.2.3], her öğenin öncüllerini sayarak bağlı listelerle topolojik sıralamayı verir.
