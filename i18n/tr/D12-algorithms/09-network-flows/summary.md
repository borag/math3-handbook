---
title: Özet
source: content/D12-algorithms/09-network-flows/summary.md
source_hash: "7f88f569"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Akış ağı, kapasiteleri, bir $s$ kaynağı ve bir $t$ kuyusu olan yönlü bir çizgedir (@def:flw-network). Bir akış kapasitelere uyar ve öteki her köşede akışı korur. Değeri, $s$'den çıkan net akıştır (@def:flw-flow).
- Her $s$-$t$ kesiminden geçen net akış, değere eşittir (@def:flw-cut, @lem:flw-cut-flow). Bu yüzden her akış en çok her kesim kadardır ve eşitlik ancak ve ancak ileri yaylar dolu, geri yaylar boş ise sağlanır (@prop:flw-weak-duality).
- Artık ağ, her yayda kalan boşluğu ve iptal edilebilecek akışı kaydeder (@def:flw-residual). Bu ağın bir yolu boyunca artırmak, değeri yolun artık kapasitesi kadar yükseltir (@prop:flw-augment). Ford-Fulkerson yöntemi bunu hiç yol kalmayana kadar yineler (@alg:flw-ford-fulkerson) ve kapasiteler tam sayıysa en çok $|f^*|$ artırmadan sonra durur (@prop:flw-ford-fulkerson-integer).
- Bir akış ancak ve ancak artık ağında artırıcı yol yoksa bir en büyük akıştır ve bir akışın en büyük değeri, bir kesimin en küçük kapasitesine eşittir (@thm:flw-max-flow-min-cut). Son artık ağda yapılan bir arama bir en küçük kesim verir (@alg:flw-min-cut). Kapasiteler tam sayıysa tam değerli bir en büyük akış vardır (@thm:flw-integrality).
- Kötü seçilen yollar dört köşede $2C$ artırma gerektirebilir. Edmonds-Karp algoritması en kısa yolları seçer (@alg:flw-edmonds-karp). Artık ağdaki uzaklıklar hiçbir zaman azalmaz (@lem:flw-distances), bu yüzden algoritma en çok $nm$ artırma yapar ve $O(nm^2)$ adım sürer (@thm:flw-edmonds-karp). Dinitz algoritması en çok $n - 1$ evrenin her birinde bir engelleyici akış gönderir ve $O(n^2 m)$ adım sürer (@alg:flw-dinitz).
- İki parçalı bir çizgenin en büyük bir eşlemesi, birim kapasiteli bir ağda tam değerli bir en büyük akıştır (@thm:flw-bipartite-matching, @alg:flw-bipartite-matching). Bir en küçük kesim Kőnig ve Hall teoremlerini verir (@prop:flw-konig, @prop:flw-hall).
- Yay ayrık yolların en büyük sayısı, bütün yolları kesen yayların en küçük sayısına eşittir (@thm:flw-menger-arcs). Talepli bir dolaşım ancak ve ancak her köşe kümesi kendi talebini alabiliyorsa vardır (@def:flw-circulation, @prop:flw-circulation). Bir en küçük kesim en iyi proje kümesini bulur (@prop:flw-project-selection) ve bir takımın ne zaman elendiğini gösterir.
- Mathlib'de akışlar yoktur. Lean'de `Fin n` üzerindeki bir ağ bir kapasite fonksiyonudur, bir akış aynı tanım kümesi üzerinde bir fonksiyondur ve `Finset.sum` bir kesimden geçen net akışı verir. Hall teoremi `Finset.all_card_le_biUnion_card_iff_exists_injective` teoremidir.
