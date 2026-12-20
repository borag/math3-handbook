---
title: Özet
source: content/D12-algorithms/12-cook-levin/summary.md
source_hash: "04094b91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- CNF-SAT, konjonktif normal biçimdeki bir formülün onu sağlayan bir atamasının olup olmadığını sorar. Problem NP içindedir ve birim yayılımlı geri izleme ona karar verir. Bu yöntem en kötü durumda üstel zaman alır (@def:ckl-cnf-sat, @prop:ckl-sat-in-np, @alg:ckl-dpll).
- Bir çalışmanın tablosu, konfigürasyonlarını satır satır listeler. Üç hücrelik pencereler ve onların altındaki hücre, her satırı bir üstteki satırdan belirler (@def:ckl-tableau, @def:ckl-window, @lem:ckl-windows).
- Cook-Levin teoremi: CNF-SAT NP-tamdır. İspattaki formülün, tablonun her hücresi ve her simgesi için bir değişkeni vardır. Hücreler, başlangıç, hareketler ve kabul için $O(T^2)$ tümcesi vardır (@thm:ckl-cook-levin).
- Uzun tümceler yeni değişkenlerle zincirlere bölünür, bu yüzden 3-SAT NP-tamdır. 2-SAT doğrusal zamanda çözülür (@def:ckl-three-sat, @thm:ckl-three-sat, @prop:ckl-two-sat).
- Düzenek, bir değişken ya da bir tümce için bir örneğin parçasıdır. Her tümce için bir üçgen ve zıt literaller arasındaki ayrıtlar, 3-SAT problemini bağımsız küme problemine, dolayısıyla klik ve köşe örtüsü problemlerine indirger (@prop:ckl-independent-set, @cor:ckl-clique-cover).
- Palet, literal çiftleri ve “veya” düzenekleri, 3-SAT problemini 3-COLOURING problemine indirger. İki renk kolaydır, üç ya da daha çok renk NP-tamdır (@lem:ckl-or-gadget, @thm:ckl-colouring).
- Değişkenler için satırlar ve tümceler için sapmalar, 3-SAT problemini yönlü Hamilton döngüsü problemine indirger. Düğümleri üçe bölmek yönleri kaldırır ve gezgin satıcı problemi bundan çıkar (@lem:ckl-detour, @thm:ckl-hamiltonian, @prop:ckl-undirected, @cor:ckl-tsp).
- 10 tabanındaki basamaklar, 3-SAT problemini alt küme toplamı problemine, sonra da sırt çantası ve parçalama problemlerine indirger. Sayılar üsteldir, bu yüzden bu durum sözde polinom tabloyla çelişmez (@thm:ckl-subset-sum, @cor:ckl-knapsack-partition).
- Karp'ın 21 problemi ve Garey ile Johnson'ın kataloğu, indirgemeler için olağan kaynaklardır. NP-zor bir problem için üstel zamanlı kesin algoritmalar, özel durumlar, yaklaşık çözümler ya da sezgisel yöntemler gerekir. Rastgele 3-SAT en zor hâline 4.27 oranı civarında ulaşır.
- Lean'de bir CNF formülü bir tümce listesidir, küçük formüllerin sağlanabilirliği `decide` ile kontrol edilir ve Mathlib çizgelerin bağımsız kümelerini ve boyamalarını ifade eder.
