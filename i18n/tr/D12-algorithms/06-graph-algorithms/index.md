---
title: 'Çizge algoritmaları: güçlü bileşenler, topolojik sıra ve en kısa yollar'
source: content/D12-algorithms/06-graph-algorithms/index.md
source_hash: "c6bc8b29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cildin her bölümü daha önceki bazı bölümlerden yararlanır. @fig:gra-opening on iki bölümü yönlü bir çizgenin köşeleri olarak çiziyor. $j$ numaralı bölüm $i$ numaralı bölümden yararlanıyorsa $i$'den $j$'ye bir yay vardır. Bir okur bölümleri, her yayın ileri doğru gittiği bir sırayla okumalıdır. $1, 2, \dots, 12$ sırası böyle sıralardan biridir ama tek değildir. Çizgenin 24 yayı ve 7200 iyi sırası vardır ve bir program bunlardan birini çizgenin büyüklüğü ile orantılı sürede bulur. Yayların en uzun zinciri olan $1, 2, 4, 6, 8, 11, 12$ yedi bölümden oluşur, bu yüzden hiçbir plan Bölüm 12'yi altı başka bölümden önce okuyamaz.

::: figure fig:gra-opening {fig=d12-gra-opening width=0.95}
Bu cildin on iki bölümü, Kahn algoritmasının (@alg:gra-kahn) verdiği $1, 2, 3, 4, 10, 5, 6, 7, 8, 9, 11, 12$ sırasıyla. $i$'den $j$'ye giden bir yay, $j$ numaralı bölümün $i$ numaralı bölümden yararlandığı anlamına gelir ve her yay soldan sağa gider. $1, 2, 4, 6, 8, 11, 12$ en uzun zincirinin yayları vurgu renginde gösterilmiştir.
:::

Bu bölüm yönlü çizgeleri ele alır. Her yayın bir yönü vardır ve bir yol bu yönleri izlemelidir. Derinlik öncelikli arama her köşeye iki zaman verir ve bu zamanlar bölümün ihtiyaç duyduğu bilginin çoğunu taşır. Çizgede döngü olup olmadığına bu zamanlar karar verir, bu zamanlar her yayın ileri gittiği bir sıra verir ve iki arama, güçlü bileşenleri, yani birbirine ulaşan köşelerin sınıflarını bulur. Sonra yaylara, negatif de olabilen ağırlıklar verilir. Bellman ve Ford'un algoritması, bir köşeden başlayan en kısa yolları $O(n(n + m))$ adımda bulur ve negatif ağırlıklı döngüleri saptar. Floyd ve Warshall'ın algoritması bütün en kısa yolları $O(n^3)$ adımda bulur, Johnson'ın yöntemi ise aynı işi Dijkstra algoritmasını $n$ kez çalıştırarak yapar. Son olarak $x_j - x_i \le b$ biçimindeki eşitsizlik sistemleri en kısa yollara dönüşür.

`examples/D12/graphs` Go paketi, ağırlıklı yay listeleri olan bir `Digraph` tipini ve bölümün bütün algoritmalarını içerir. Bölüm 9, 11 ve 12 onu kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yönlü bir çizgeyi yay listeleriyle saklamak ve bir köşenin ulaştığı köşeleri genişlik öncelikli aramayla bulmak;
- bir derinlik öncelikli aramanın keşif ve bitiş zamanlarını vermek, parantez lemmasını ve beyaz yol teoremini ispatlamak ve yayları sınıflandırmak;
- yönlü bir çizgede döngü olup olmadığına karar vermek ve köşelerinin, her yayın ileri gittiği bir sırasını bitiş zamanlarıyla ya da Kahn algoritmasıyla bulmak;
- döngüsüz bir çizgenin yollarını saymak ve en uzun yollarını $O(n + m)$ adımda bulmak;
- güçlü bileşenleri Kosaraju-Sharir algoritmasıyla bulmak ve doğruluğunu ispatlamak, Tarjan algoritmasını çalıştırmak ve bunlarla 2-sağlanabilirliğe karar vermek;
- negatif yayları olan bir çizgede bir köşeden başlayan en kısa yolları Bellman-Ford algoritmasıyla bulmak ve negatif ağırlıklı bir döngüyü saptamak;
- bütün en kısa yolları Floyd-Warshall algoritmasıyla ya da Johnson'ın yeniden ağırlıklandırmasıyla, geçişken kapanışı da Warshall algoritmasıyla bulmak;
- bir fark kısıtları sistemini çözmek ya da çözümünün olmadığını göstermek.

## Ön koşullar

D1'den [[walk|yürüyüşler]] ve yollar (@def:walk, @def:path, @prop:walk-contains-path), [[adjacency-list|komşuluk listeleri]], genişlik öncelikli arama (@alg:bfs, @thm:bfs-distance), derinlik öncelikli arama (@alg:dfs, @prop:conn-dfs-ancestor) ve Dijkstra algoritması (@alg:dijkstra, @thm:dijkstra-correct) gerekir. F1'den [[equivalence-relation|denklik bağıntıları]] (@def:equivalence-relation) ve [[partial-order|kısmi sıralamalar]] gerekir. Bölüm 1'den kelime RAM (@def:amz-word-ram) ve döngü değişmezleri (@sec:amz-invariants), Bölüm 4'ten de DecreaseKey işlemli ikili yığın (@alg:dst-decrease-key, @prop:dst-heap-ops) gerekir.
