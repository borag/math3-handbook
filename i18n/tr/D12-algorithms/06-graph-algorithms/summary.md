---
title: Özet
source: content/D12-algorithms/06-graph-algorithms/summary.md
source_hash: "f8969915"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yönlü bir çizge, çıkış komşularının listeleriyle $O(n + m)$ yer kullanılarak saklanır ve ters çizgesi $O(n + m)$ adımda kurulur (@def:gra-digraph). Genişlik öncelikli arama, bir köşenin ulaştığı köşeleri bulur.
- Derinlik öncelikli arama her köşeye bir $[d(u), f(u)]$ aralığı verir (@def:gra-dfs-times). Aralıklar iç içedir ya da ayrıktır (@lem:gra-parenthesis). $v$, ancak ve ancak $d(u)$ anında onları bağlayan beyaz bir yol varsa $u$'nun torunu olur (@thm:gra-white-path). Yaylar ağaç, geri, ileri ve çapraz yaylar olarak ayrılır. Çizgede ancak ve ancak bir geri yay varsa döngü vardır (@prop:gra-back-arc).
- Döngüsüz bir çizgenin topolojik bir sırası vardır ve bitiş zamanlarının azalan sırası bunlardan biridir (@def:gra-topological, @thm:gra-topological-sort). Kahn algoritması kaynakları kaldırır ve tıkandığında bir döngü bildirir (@alg:gra-kahn, @prop:gra-kahn). Topolojik bir sıra boyunca, $s$'den başlayan yolların sayısı hesaplanır ve en küçük ile en büyük ağırlıklar $O(n + m)$ adımda bulunur (@alg:gra-dag-paths).
- Karşılıklı ulaşılabilirlik bir denklik bağıntısıdır. Sınıfları güçlü bileşenlerdir ve bileşen çizgesi döngüsüzdür (@def:gra-strong-component, @prop:gra-component-graph). Kosaraju-Sharir algoritması bunları $G$ üzerinde bir arama ve $G^R$ üzerinde bir arama ile bulur (@alg:gra-kosaraju, @thm:gra-kosaraju-sharir). Tarjan algoritması ise tek bir arama ve düşük bağlarla bulur (@alg:gra-tarjan-scc). 2-sağlanabilirliğe çıkarım çizgesinin bileşenleriyle karar verilir.
- Bir $u$ köşesinden $v$ köşesine giden bir yürüyüşün üzerinde negatif bir döngü varsa en kısa yol ağırlığı $\delta(u, v)$, $-\infty$ olur (@def:gra-shortest-weight). Gevşetme her kestirimi en az $\delta$ düzeyinde tutar (@def:gra-relax, @prop:gra-relaxation). Dijkstra algoritması negatif bir yay varsa başarısız olabilir (@pit:gra-dijkstra-negative). Bellman-Ford algoritması $\delta(s, \cdot)$ değerlerini ya da negatif bir döngüyü $O(n(n + m))$ adımda bulur (@alg:gra-bellman-ford, @thm:gra-bellman-ford).
- Floyd-Warshall algoritması $k$. turda $1, \dots, k$ iç köşelerine izin verir ve bütün uzaklıkları $O(n^3)$ adımda bulur (@alg:gra-floyd-warshall, @thm:gra-floyd-warshall). Johnson'ın yeniden ağırlıklandırması olan $w(u, v) + h(u) - h(v)$ en kısa yolları korur ve ağırlıkları negatif olmayan hâle getirir. Böylece ardından Dijkstra algoritması $n$ kez çalıştırılabilir (@prop:gra-johnson, @alg:gra-johnson).
- $x_j - x_i \le b$ biçiminde bir fark kısıtları sisteminin çözümü, ancak ve ancak kısıt çizgesinde negatif döngü yoksa vardır ve bu durumda $x_i = \delta(v_0, v_i)$ bir çözümdür (@prop:gra-difference-constraints).
- Lean'de bir `Digraph` içinde ulaşılabilirlik `Relation.ReflTransGen G.Adj` ile ifade edilir ve karşılıklı ulaşılabilirliğin bir denklik olduğu birkaç satırda ispatlanır. `extend_partialOrder`, topolojik sıralamanın sıra biçimidir.
