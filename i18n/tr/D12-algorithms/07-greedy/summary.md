---
title: Özet
source: content/D12-algorithms/07-greedy/summary.md
source_hash: "3c55b25c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Açgözlü algoritma, yerel bir kurala göre her seferinde bir seçim yapar ve onu asla geri almaz. İspatı, ilk seçimin güvenli olduğunu ve geri kalanın aynı türden daha küçük bir problem olduğunu gösterir.
- En erken bitiş zamanı kuralı, ayrık aralıkların en büyük kümesini $O(n \log n)$ adımda bulur (@alg:grd-interval-scheduling). İspat, açgözlü kümenin hep önde kaldığını gösterir: onun $r$'inci aralığı önce biter (@thm:grd-interval-scheduling).
- Başlangıç zamanına göre sıralanmış aralıklar ve oda yığını, tam olarak derinlik kadar oda gerektirir (@alg:grd-interval-partitioning, @prop:grd-interval-partitioning).
- Bir değiştirme argümanı, optimal bir çözümü, onu kötüleştirmeyen yer değiştirmelerle açgözlü çözüme dönüştürür. Önce en erken son teslim zamanı kuralı en büyük gecikmeyi en küçük yapar (@def:grd-lateness, @alg:grd-edf, @thm:grd-lateness) ve $p_j / w_j$ oranına göre Smith kuralı $\sum_j w_j C_j$ değerini en küçük yapar (@prop:grd-smith).
- Bir önek kodu ikili bir ağaçtır ve uzunlukları $\sum_i 2^{-\ell_i} \le 1$ Kraft eşitsizliğini sağlar. Bu eşitsizlik aynı zamanda yeterlidir (@def:grd-prefix-code, @prop:grd-kraft). Huffman algoritması, en hafif iki ağacı bir yığınla birleştirir ve $O(n \log n)$ adımda çalışır (@alg:grd-huffman). En seyrek iki harf, bir optimal ağaçta kardeştir (@lem:grd-siblings), bu yüzden kod optimaldir (@thm:grd-huffman) ve $H \le L < H + 1$ olur.
- Bir en küçük kapsayan ağaç kesim özelliğini ve döngü özelliğini sağlar (@prop:grd-cycle-property). Ağırlıklar farklıysa ağaç tektir (@prop:grd-mst-unique). Borůvka algoritması her bileşenin dışarı çıkan en hafif ayrıtını aynı anda ekler. En çok $\log_2 n$ evre ve $O(m \log n)$ adım gerektirir (@alg:grd-boruvka, @thm:grd-boruvka).
- Bir matroid, değiştirme aksiyomunu sağlayan bir bağımsızlık sistemidir (@def:grd-matroid). Ormanlar çizgesel matroidi oluşturur (@def:grd-graphic-matroid, @prop:grd-graphic-is-matroid) ve bütün tabanlar aynı büyüklüktedir, bu büyüklüğe rank denir (@def:grd-matroid-base). Açgözlü algoritma ancak ve ancak sistem bir matroid ise her ağırlık için en büyük ağırlıklı bir bağımsız küme bulur (@alg:grd-matroid-greedy, @thm:grd-rado-edmonds).
- Açgözlü algoritma $1, 3, 4$ madenî paraları için, 0-1 sırt çantası için ve küme örtüsü için başarısız olur; küme örtüsünde sonucu optimalin en çok $H_n$ katıdır. Kesirli sırt çantası için ise optimaldir (@prop:grd-fractional-knapsack).
- Lean'de `Matroid`, `Matroid.Indep` ve `Matroid.IsBase` aksiyomları verir, `IndepMatroid.ofFinset` ise düzgün matroidi bağımsız kümelerinden kurar.
