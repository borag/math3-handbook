---
title: Özet
source: content/D12-algorithms/04-data-structures/summary.md
source_hash: "900526c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Soyut veri tipi işlemleri ve etkilerini belirler, veri yapısı ise onlara maliyet verir. Sözlüğün Search, Insert ve Delete işlemleri vardır (@def:dst-dictionary), öncelik kuyruğunun ise Insert, Min, ExtractMin ve DecreaseKey işlemleri vardır (@def:dst-priority-queue).
- Konumlar için bir dizi tutan ikili en küçük yığın, DecreaseKey ve Insert işlemlerini en çok $\lfloor \log_2 n \rfloor$ karşılaştırmayla, ExtractMin işlemini ise en çok $2 \lfloor \log_2 n \rfloor$ karşılaştırmayla yapar (@alg:dst-decrease-key, @prop:dst-heap-ops). Bu durumda Dijkstra algoritması $O((n + m) \log n)$ adımda, bir Fibonacci yığınıyla ise $O(m + n \log n)$ adımda çalışır. Binom yığınları $O(\log n)$ adımda birleşir (@prop:dst-binomial-union).
- İkili arama ağacı her işlemi, $h$ yükseklik olmak üzere $O(h)$ adımda yapar (@def:dst-bst, @alg:dst-bst-delete) ve ağacın sıralı gezintisi anahtarları sırayla listeler (@prop:dst-inorder). Rastgele bir ekleme sırası $2(1 + 1/n)H_n - 4 = 2 \ln n + O(1)$ ortalama derinliği verir (@prop:dst-random-bst-depth), sıralı anahtarlar ise bir yol verir.
- Döndürmeler sıralı gezinti dizisini korur (@prop:dst-rotation). Yüksekliği $h$ olan bir AVL ağacı en az $F_{h+3} - 1$ düğüm içerir, dolayısıyla $h < 1.45 \log_2(n + 2)$ olur (@def:dst-avl, @thm:dst-avl-height). Bir ekleme en çok iki döndürme yapar (@alg:dst-avl-insert).
- Bir kırmızı-siyah ağaç en çok $2 \log_2(n + 1)$ yüksekliğe sahiptir (@def:dst-red-black, @thm:dst-red-black-height). Bir 2-3-4 ağacını kodlar ve B-ağaçları bu ağaçları bellek bloklarına genelleştirir.
- Zincirleme kullanan ve evrensel bir aileden seçilen fonksiyona sahip bir özet tablosunda ortalama zincir uzunluğu, tabloda olmayan anahtarlar için en çok $\alpha$, tabloda olan anahtarlar için en çok $1 + \alpha$ olur (@def:dst-universal-family, @thm:dst-chaining, @alg:dst-chain-table). $((ax + b) \bmod p) \bmod m$ ailesi evrenseldir (@thm:dst-universal).
- Açık adresleme anahtarları gözlerin içinde tutar ve silmeyi işaretlerle yapar (@alg:dst-linear-probing). Düzgün özetleme altında başarısız bir arama beklenen değer olarak en çok $1/(1 - \alpha)$ yoklama yapar (@thm:dst-open-addressing), doğrusal yoklama ise yaklaşık $\frac12 (1 + 1/(1 - \alpha)^2)$ yoklama yapar.
- Lean'de `Std.HashMap` ve `Std.TreeMap`, `Std.HashMap.getElem?_insert` gibi lemmalarla birlikte gelen sözlüklerdir. Batteries ikili yığınları ve binom yığınlarını içerir, AVL ağaçlarının $N(h) + 1 = F_{h+3}$ Fibonacci sınırı ise `Nat.fib_add_two` ile ispatlanır.
