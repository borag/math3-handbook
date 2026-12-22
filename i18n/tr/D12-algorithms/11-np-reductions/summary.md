---
title: Özet
source: content/D12-algorithms/11-np-reductions/summary.md
source_hash: "789875ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Karar problemi ikili dizgilerden oluşan bir kümedir ve kodlama, örnekleri dizgi olarak yazar. Polinom zamanda birbirine dönüşen kodlamalar aynı sınıfları verir ama birli ve ikili sayı gösterimleri vermez (@def:npc-decision-problem, @def:npc-encoding, @def:npc-related, @prop:npc-encodings).
- Turing makinesi her adımda bir şeridin bir hücresini okur ve yazar. Palindromlar için tek şeritli bir makine en kötü durumda $(n + 1)(n + 2)/2$ adım harcar. Kelime RAM ile Turing makinesi birbirini polinom bir kayıpla benzetir (@def:npc-turing-machine, @alg:npc-turing-run, @ex:npc-palindromes).
- P, bir makinenin polinom zamanda karar verdiği problemlerin sınıfıdır. Modele ve polinom ilişkili kodlamalara bağlı değildir (@def:npc-class-p).
- NP, evet örneklerinin polinom uzunlukta sertifikaları olan ve bir doğrulayıcının bunları polinom zamanda kontrol ettiği problemlerin sınıfıdır. CLIQUE, HAM-CYCLE ve SUBSET-SUM problemleri NP içindedir ve $\mathrm{P} \subseteq \mathrm{NP} \subseteq \mathrm{EXP}$ olur (@def:npc-verifier, @def:npc-class-np, @alg:npc-verify-clique, @alg:npc-verify-hamiltonian, @alg:npc-verify-subset-sum, @thm:npc-p-in-np, @thm:npc-np-in-exp).
- Polinom zamanlı indirgeme, bir problemin örneklerini başka bir problemin örneklerine eşler ve cevabı korur. İndirgemeler bileşke altında kapalıdır; P ve NP de indirgemeler altında kapalıdır (@def:npc-reduction, @thm:npc-reduction-transitive, @prop:npc-p-closed).
- Tümleyen çizge bağımsız küme problemini klik problemine indirger, bir kümenin tümleyeni köşe örtüsü problemini bağımsız küme problemine indirger ve yeni bir köşe Hamilton yolu problemini Hamilton döngüsü problemine indirger (@prop:npc-independent-clique, @prop:npc-cover-independent, @prop:npc-path-cycle).
- NP içindeki her problem bir probleme indirgenebiliyorsa o problem NP-zordur; ayrıca NP içindeyse NP-tamdır. P içinde bir NP-tam problem bulunursa $\mathrm{P} = \mathrm{NP}$ olur. CLIQUE için bir karar yöntemi, $n + 1$ çağrıyla bir arama yöntemi verir (@def:npc-complete, @thm:npc-complete-in-p, @alg:npc-search-clique, @thm:npc-search-decision).
- coNP, NP içindeki problemlerin tümleyenlerini içerir. P, $\mathrm{NP} \cap \mathrm{coNP}$ içinde yer alır ve $\mathrm{P} = \mathrm{NP}$ olup olmadığı ile $\mathrm{NP} = \mathrm{coNP}$ olup olmadığı açık sorulardır (@def:npc-class-conp, @fig:npc-landscape).
- Lean'de bir problem, örnekleri üzerinde bir yüklemdir; bir doğrulayıcı, karar verilebilir bir fonksiyondur ve bölümdeki liste, Mathlib'in yığınlı Turing makineleri üzerine polinom zamanlı indirgemeleri tanımlar.
- Pratt sertifikaları asalları NP içine koyar: bir ilkel kök ile $p - 1$ sayısının asal çarpanlara ayrılışı ve bu asal çarpanlar için sertifikalar $O((\log p)^2)$ bit eder.
