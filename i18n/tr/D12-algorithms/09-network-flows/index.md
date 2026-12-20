---
title: Ağ akışları ve en büyük akış en küçük kesim teoremi
source: content/D12-algorithms/09-network-flows/index.md
source_hash: "857f494f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Petrol borularda akar, arabalar yollarda ilerler, trenler de demiryolu hatlarında yük taşır. Her boru, yol ya da hat saatte en çok belirli bir miktar taşır. Bir yerden başka bir yere saatte ne kadar taşınabilir? @fig:flw-opening bu türden küçük bir ağı gösteriyor. $s$ kaynağı $t$ kuyusuna saatte 13 birim gönderiyor ve her yay en çok kapasitesi kadar taşıyor. $s$ daha fazla gönderebilir mi?

::: figure fig:flw-opening {fig=d12-flw-opening width=0.95}
$s$ kaynağı, $t$ kuyusu ve altı başka köşesi olan bir ağ. Her yayın etiketi akış/kapasite biçimindedir ve akışın değeri 13'tür. Gölgeli $s, a, b, d$ köşeleri bir kesimin bir tarafını oluşturur. Bu taraftan çıkan, vurgu renginde gösterilen $ac$, $dc$ ve $df$ yaylarının üçü de doludur ve kapasitelerinin toplamı $4 + 3 + 6 = 13$'tür.
:::

$s$'den $t$'ye giden her birim, $\{s, a, b, d\}$ gölgeli kümesinden vurgu renginde gösterilen üç yaydan biriyle çıkmak zorundadır. Bu yayların kapasiteleri toplamı 13 eder, bu yüzden hiçbir akışın değeri 13'ü aşamaz. Şekildeki akış 13'e ulaşıyor, yani en iyisidir. Bir akışın en büyük değeri, bir kesimin, yani kaynağı kuyudan ayıran bir yay kümesinin en küçük kapasitesine eşittir. Bir akış alt sınırı, bir kesim üst sınırı belgeler ve ikisi buluştuğunda ikisi de optimaldir.

Ford ve Fulkerson yöntemi, bir akışı artık ağın yolları boyunca iyileştirir ve ispatından en büyük akış en küçük kesim teoremi çıkar. Edmonds ve Karp algoritması en kısa yolları seçer ve polinom zamanda çalışır. Ardından eşlemeler, ayrık yollar, talepler ve proje seçimi akışlara indirgenir.

`examples/D12/flow` Go paketi bölümdeki bütün algoritmaları içerir. Testleri, küçük rastgele ağlarda her akışın değerini, bütün kesimleri tarayan bir aramanın bulduğu en küçük kesimle karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- akışları, değerlerini ve $s$-$t$ kesimlerini tanımlamak ve her akışın değerinin en çok her kesimin kapasitesi kadar olduğunu ispatlamak;
- bir akışın artık ağını kurmak, bir yol boyunca artırmak ve Ford-Fulkerson yöntemini elle çalıştırmak;
- en büyük akış en küçük kesim teoremini ve tam değerlilik teoremini ispatlamak ve son artık ağdan bir en küçük kesimi okumak;
- Edmonds-Karp algoritmasının en çok $nm$ artırma yaptığını ispatlamak ve Dinitz algoritmasını anlatmak;
- bir iki parçalı çizgede en büyük eşlemeyi bir akışla bulmak ve Kőnig ve Hall teoremlerini en büyük akış en küçük kesim teoremiyle ispatlamak;
- yay ayrık yolları, talepli dolaşımları, proje seçimini ve bir takımın elenmesini akışlara ve kesimlere indirgemek.

## Ön koşullar

D1'den [[matching|eşlemeleri]] (@def:matching), [[vertex-cover|köşe örtülerini]] (@def:vertex-cover), [[bipartite-graph|iki parçalı çizgeleri]], Hall ve Kőnig teoremlerini (@thm:hall, @thm:konig) ve uzaklıklarıyla birlikte [[breadth-first-search|genişlik öncelikli aramayı]] (@alg:bfs, @thm:bfs-distance) bilmeniz gerekir. Bölüm 6'dan yönlü çizgeleri ve yay listelerini (@def:gra-digraph) bilmeniz gerekir.
