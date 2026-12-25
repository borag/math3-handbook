---
title: Özet
source: content/D14-computational-complexity/04-polynomial-hierarchy/summary.md
source_hash: "2b889ffb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kümenin, polinom uzunluktaki kelimeler üzerinde $\exists$ ile başlayan $k$ almaşık niceleyicili ve matrisi $\mathrm{P}$ içinde olan bir betimlemesi varsa, bu küme $\Sigma_k^p$ içindedir (@def:phie-hierarchy). $k \geq 1$ ise ve $\Sigma_k^p \subseteq \Pi_k^p$ ya da $\Pi_k^p \subseteq \Sigma_k^p$ ise $\mathrm{PH} = \Sigma_k^p$ olur (@thm:phie-collapse).
- $k \geq 1$ için $\Sigma_k\mathrm{SAT}$, $\Sigma_k^p$ için tamdır ve $\Pi_k\mathrm{SAT}$, $\Pi_k^p$ için tamdır (@thm:phie-sigma-sat). $\mathrm{PH}$ sınıfının bir tam kümesi varsa hiyerarşi bir düzeyde durur (@cor:phie-complete-collapse).
- $\Sigma_{k+1}^p = \mathrm{NP}^{\Sigma_k^p}$ ve $\Pi_{k+1}^p = \mathrm{coNP}^{\Sigma_k^p}$ eşitlikleri $k \geq 0$ için geçerlidir (@thm:phie-oracle).
- EXACT-INDEPENDENT-SET, $\mathrm{DP}$ için tamdır (@prop:phie-exact-independence). $\mathrm{NP}$'ye sorulan logaritmik sayıda soru, paralel sorulan polinom sayıda soruyla aynı kümelere karar verir (@prop:phie-parallel).
- $T$ zaman kurulabilir, $S(n) \geq \log n$ de alanda kurulabilir olsun. O zaman $\mathrm{ATIME}(T) \subseteq \mathrm{SPACE}(T) \subseteq \mathrm{ATIME}(T^2)$ olur ve $\mathrm{ASPACE}(S)$, $\mathrm{DTIME}(2^{cS})$ sınıflarının birleşimidir (@thm:phie-alternation). Böylece $\mathrm{AP} = \mathrm{PSPACE}$, $\mathrm{AL} = \mathrm{P}$ ve $\mathrm{APSPACE} = \mathrm{EXP}$ olur (@cor:phie-ap).
- Hiçbir $c$ sabiti için bir makine $\mathrm{SAT}$ kümesine $c \, m^{1.2}$ zamanda ve $c \, m^{0.2}$ alanda karar vermez (@thm:phie-fortnow).
- $\mathrm{P}^{\mathrm{TQBF}} = \mathrm{NP}^{\mathrm{TQBF}}$ olur ve karar verilebilir en az bir $B$ kümesi için $\mathrm{P}^B \neq \mathrm{NP}^B$ olur (@thm:phie-baker-gill-solovay). Bu yüzden görelileşen bir ispat, $\mathrm{P} = \mathrm{NP}$ olup olmadığına karar veremez.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\alpha(G)$ | $G$ çizgesinin bağımsızlık sayısı | @sec:phie-opening |
| $\Sigma_k^p$, $\Pi_k^p$ | polinom uzunluktaki kelimeler üzerinde $k$ almaşık niceleyicili ve matrisi $\mathrm{P}$ içinde olan kümeler; ilk niceleyici $\exists$ ise $\Sigma_k^p$, $\forall$ ise $\Pi_k^p$ | @sec:phie-levels |
| $\mathrm{PH}$ | polinom hiyerarşisi, yani $\Sigma_k^p$ sınıflarının birleşimi | @sec:phie-levels |
| $\Sigma_k\mathrm{SAT}$, $\Pi_k\mathrm{SAT}$ | $k$ niceleyici bloklu doğru formüllerin kodları; sırasıyla $\exists$ ile başlayanlar ve $\forall$ ile başlayanlar | @sec:phie-complete |
| $\mathrm{P}^A$, $\mathrm{NP}^A$ | $A$ kâhinli deterministik makinelerin ve $A$ kâhinli nondeterministik makinelerin polinom zamanda karar verdiği kümeler | @sec:phie-oracles |
| $B \leq_T^p A$ | $B$, $A$ kâhinli bir makineyle polinom zamanda $A$'ya indirgenebilir | @sec:phie-oracles |
| $\Delta_{k+1}^p$ | deterministik bir makinenin $\Sigma_k^p$ içindeki bir kâhinle polinom zamanda karar verdiği kümeler | @sec:phie-oracles |
| $\mathrm{DP}$ | $\mathrm{NP}$ içindeki bir küme ile $\mathrm{coNP}$ içindeki bir kümenin kesişimleri | @sec:phie-few-questions |
| $\mathrm{P}^{\mathrm{NP}[\log]}$, $\mathrm{P}_{\parallel}^{\mathrm{NP}}$ | polinom zamanda, $\mathrm{NP}$'ye sorulan $O(\log n)$ soruyla ve $\mathrm{NP}$'ye paralel sorulan sorularla karar verilen kümeler | @sec:phie-few-questions |
| $\mathrm{ATIME}(T)$, $\mathrm{ASPACE}(S)$ | almaşık bir makinenin $O(T)$ zamanda ve $O(S)$ alanda karar verdiği kümeler | @sec:phie-alternation |
| $\mathrm{AP}$, $\mathrm{AL}$, $\mathrm{APSPACE}$ | almaşık polinom zaman, logaritmik alan ve polinom alan | @sec:phie-alternation |
| $L_B$ | $B$'nin $n$ uzunluğunda bir kelime içerdiği $1^n$ kelimeleri | @sec:phie-two-oracles |
