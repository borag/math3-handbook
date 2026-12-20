---
title: Özet
source: content/D12-algorithms/08-dynamic-programming/summary.md
source_hash: "c0f0185c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Dinamik programlama her alt problemi bir kez çözer ve yanıtını saklar. Bunu ya bellekleme ile yukarıdan aşağıya ya da bir tabloyla aşağıdan yukarıya yapar. Alt problemler ve bağımlılıkları döngüsüz bir çizge oluşturur. Maliyet, alt problemlerin her birinin işinin toplamıdır (@def:dyp-subproblem-graph, @prop:dyp-memo-cost).
- Bitiş zamanına göre sıralanmış ağırlıklı aralıklar $\mathrm{OPT}(j) = \max(\mathrm{OPT}(j-1), v_j + \mathrm{OPT}(p(j)))$ indirgeme bağıntısını verir. Bu bağıntı $O(n \log n)$ adımda çözülür (@prop:dyp-weighted-intervals, @alg:dyp-weighted-intervals).
- En uzun artan alt dizi, düz tablosuyla $O(n^2)$ adım, en küçük sonların tablosuyla, yani sabır sıralamasının üst kartlarıyla $O(n \log n)$ adım alır (@alg:dyp-lis, @prop:dyp-lis-patience).
- En uzun ortak alt dizi ve düzenleme uzaklığı, önek çiftleri üzerinde bir tabloyu $O(mn)$ adımda doldurur (@def:dyp-lcs, @thm:dyp-lcs, @alg:dyp-lcs, @def:dyp-edit-distance, @thm:dyp-edit-distance, @alg:dyp-edit-distance). Hirschberg yöntemi zamanı korur ve doğrusal bellek kullanır.
- Sırt çantası tablosu $O(nW)$ adım alır ve alt küme toplamı doğruluk değerlerinden oluşan bir tablodur. Bu sınırlar sözde polinomdur, girdinin bit sayısına göre polinom değildir (@def:dyp-knapsack, @thm:dyp-knapsack, @alg:dyp-knapsack, @def:dyp-pseudo-polynomial).
- Matris zincirleri ve optimal ikili arama ağaçları alt problem olarak aralıkları kullanır ve $O(n^3)$ adım alır. Sıraların sayısı bir Catalan sayısıdır (@prop:dyp-matrix-chain, @alg:dyp-matrix-chain, @thm:dyp-optimal-bst, @alg:dyp-optimal-bst). Knuth'un monoton kökleri $O(n^2)$ verir.
- Bir ağaçta her köşe için iki değer, en büyük bir bağımsız kümeyi $O(n)$ adımda verir (@prop:dyp-tree-independent). Alt kümeler ve son şehirler üzerindeki gezgin satıcı tablosu $O(2^n n^2)$ adım alır, tur sayısı ise $(n-1)!$'dir (@thm:dyp-held-karp, @alg:dyp-held-karp).
- Bellman-Ford ve Floyd-Warshall, ek parametresi alt problem çizgesinin döngülerini kesen dinamik programlardır. En kısa yolların alt yolları da en kısadır (@prop:dyp-optimality), ama bu ilke en uzun basit yollar için geçersizdir.
- Lean'de `Nat.fib`, `Nat.choose` ve `catalan` indirgeme bağıntılarıyla birlikte gelir. Çiftleri aktaran bir fonksiyon Fibonacci sayılarını doğrusal zamanda hesaplar ve `Nat.fib` fonksiyonuna eşit olduğu da ispatlanır.
