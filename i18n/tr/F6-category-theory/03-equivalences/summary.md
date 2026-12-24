---
title: Özet
source: content/F6-category-theory/03-equivalences/summary.md
source_hash: "b6a5191b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kategorilerin izomorfizması, $G \circ F = 1$ ve $F \circ G = 1$ olacak şekilde bir $G$ funktörüyle birlikte verilen bir $F$ funktörüdür (@def:eqv-isomorphism). Bu, nesneler üzerinde birebir örten olan ve tam sadık olan bir funktörle aynı şeydir (@prop:eqv-iso-bijective). $\mathsf{Ab}$ ve $\mathsf{Mod}_{\mathbb{Z}}$ kategorileri izomorftur (@prop:eqv-ab-zmod), $\mathrm{Mat}_K$ ve $\mathsf{FinVect}_K$ ise izomorf değildir (@prop:eqv-mat-not-iso).
- Kategorilerin denkliği, eşitlikler yerine $\eta \colon 1 \Rightarrow G \circ F$ ve $\varepsilon \colon F \circ G \Rightarrow 1$ doğal izomorfizmalarını ister (@def:eqv-equivalence). $n$ elemanlı kümelerin grupoidi $\mathsf{B}S_n$ ile denktir (@ex:eqv-bijections), $\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$ olur (@thm:eqv-mat-vect) ve bir ön sıralama, sınıflarının kısmi sıralı kümesiyle denktir (@ex:eqv-preorder). Kategorilerin denkliği yansımalı, simetrik ve geçişkendir (@prop:eqv-inverse, @prop:eqv-compose).
- Bir funktör ancak ve ancak tam sadık ise ve hedefteki her nesne bir görüntüye izomorf ise bir denkliğin parçasıdır (@thm:eqv-criterion). Ters funktör bir seçimle kurulur ve doğal izomorfizma farkıyla tektir.
- İskeletsel bir kategori birbirinden farklı iki izomorf nesne içermez. Bir kategorinin iskeleti, izomorf nesnelerin her sınıfıyla kesişen iskeletsel bir tam alt kategoridir (@def:eqv-skeleton). Her kategori bir iskeletle denktir ve bir kategorinin herhangi iki iskeleti izomorftur (@thm:eqv-skeleton).
- Dual denklik, $\mathcal{C}^{\mathrm{op}} \simeq \mathcal{D}$ biçiminde bir denkliktir (@def:eqv-dual). Dual uzay $\mathsf{FinVect}_K^{\mathrm{op}} \simeq \mathsf{FinVect}_K$ denkliğini verir (@thm:eqv-dual-vect). Ters görüntüyle birlikte kuvvet kümesi $\mathsf{FinSet}^{\mathrm{op}} \simeq \mathsf{FinBool}$ denkliğini verir (@thm:eqv-boolean). Karakter grubu ise sonlu değişmeli grupları kendi kendilerinin duali yapar (@prop:eqv-finite-abelian).
- Bir denklik; izomorfizmaları, monomorfizmaları, epimorfizmaları ve başlangıç ile son nesneleri korur ve yansıtır (@prop:eqv-preserves). Nesne sayısını korumaz. Kategori teorisinde iyi bir kavram, bir denkliğin koruduğu kavramdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{C} \cong \mathcal{D}$ | $\mathcal{C}$ ve $\mathcal{D}$ kategorileri izomorftur | @sec:eqv-isomorphism |
| $\mathcal{C} \simeq \mathcal{D}$ | $\mathcal{C}$ ve $\mathcal{D}$ kategorileri denktir | @sec:eqv-equivalence |
| $\mathsf{FinVect}_K$ | bir $K$ cismi üzerinde sonlu boyutlu vektör uzaylarının ve doğrusal dönüşümlerin kategorisi | @sec:eqv-opening |
| $\mathsf{FinBool}$ | sonlu Boole cebirlerinin ve homomorfizmalarının kategorisi | @sec:eqv-duality |
