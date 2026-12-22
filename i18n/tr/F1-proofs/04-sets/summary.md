---
title: Özet
source: content/F1-proofs/04-sets/summary.md
source_hash: "1cfa4563"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Küme, nesnelerden oluşan bir topluluktur; bu nesnelere kümenin elemanları denir. $x \in A$, $x$'in $A$'nın bir elemanı olduğunu söyler (@def:set). Bir kümeyi elemanlarının listesiyle ya da $\{x \in A \mid P(x)\}$ gibi bir özellikle veririz. $\varnothing$ boş kümesinin hiç elemanı yoktur.
- $A$'nın her elemanı $B$'de olduğunda $A \subseteq B$ yazılır (@def:subset). Bunu ispatlamak için $A$'dan keyfî bir $x \in A$ alın ve $x \in B$ olduğunu gösterin. $A$'nın $B$'nin dışında kalan tek bir elemanı bunu çürütür. Boş küme her kümenin alt kümesidir.
- İki küme aynı elemanlara sahipse eşittir. Bu yüzden ancak ve ancak $A \subseteq B$ ve $B \subseteq A$ ise $A = B$ olur (@prop:extensionality). Sıra ve tekrar bir kümeyi değiştirmez.
- $A \cup B$ birleşimi, $A \cap B$ kesişimi ve $A \setminus B$ farkı sırasıyla “veya”, “ve” ve “ve değil” ile örtüşür. $A^{c}$ tümleyeni, bir evrensel küme $U$ için $U \setminus A$ kümesidir. Venn şemaları bunları bölgeler olarak çizer.
- Kümelerin yasaları mantığın yasalarından gelir: değişme, birleşme ve dağılma yasaları (@prop:distributive-sets) ile De Morgan yasaları (@thm:de-morgan-sets). Bunları eleman izleyerek ya da bir iki yönlü koşullu önerme zinciriyle ispatlarız. Yanlış bir yasayı bir karşı örnek çürütür.
- $(A_i)_{i \in I}$ ailesinin birleşimi en az bir $A_i$'de bulunan elemanları, kesişimi ise bütün $A_i$'lerin elemanlarını içerir. Aralıklar için $\bigcup_{n \geq 2} (\tfrac1n, 1] = (0, 1]$ ve $\bigcap_{n \geq 1} (0, \tfrac1n) = \varnothing$ olur.
- $\mathcal{P}(A)$ kuvvet kümesi, $A$'nın alt kümelerinin kümesidir; $n$ elemanlı bir kümenin $2^n$ alt kümesi vardır. $A \times B$ Kartezyen çarpımı, $(a, b)$ sıralı ikililerinin kümesidir ve $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ olur.
- Her özellik bir küme vermez: elemanları tam olarak $x \notin x$ olan $x$ kümeleri olan bir küme yoktur (@thm:russell). $\{x \in A \mid P(x)\}$ kümesini yalnızca elimizde olan bir $A$ kümesinin içinde kurarız, Zermelo'nun aksiyomlarında olduğu gibi. Ya da Lean'in yaptığı gibi her nesneye bir tip veririz.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\in$ | elemanıdır; $x \in A$ örneğindeki gibi | @sec:sets-and-elements |
| $\notin$ | elemanı değildir; $x \notin A$ örneğindeki gibi | @sec:sets-and-elements |
| $\{x \in A \mid P(x)\}$ | $A$'nın $P$ özelliğine sahip $x$ elemanlarının kümesi | @sec:sets-and-elements |
| $\varnothing$ | boş küme, hiç elemanı olmayan küme | @sec:sets-and-elements |
| $\lvert A \rvert$ | sonlu bir $A$ kümesinin eleman sayısı | @sec:sets-and-elements |
| $\subseteq$ | alt kümesidir; $A$'nın her elemanı $B$'de olduğunda $A \subseteq B$ | @sec:subsets-and-equality |
| $\subsetneq$ | öz alt kümesidir; $A \subsetneq B$ örneğindeki gibi | @sec:subsets-and-equality |
| $A \cup B$ | $A$ ile $B$'nin birleşimi | @sec:set-operations |
| $A \cap B$ | $A$ ile $B$'nin kesişimi | @sec:set-operations |
| $A \setminus B$ | $A$ ile $B$'nin farkı, $A$'nın $B$'de olmayan elemanları | @sec:set-operations |
| $A^{c}$ | $A$'nın evrensel kümedeki tümleyeni | @sec:set-operations |
| $\bigcup_{i} A_i$ | indisli bir küme ailesinin birleşimi | @sec:indexed-families |
| $\bigcap_{i} A_i$ | indisli bir küme ailesinin kesişimi | @sec:indexed-families |
| $\mathcal{P}(A)$ | $A$'nın kuvvet kümesi, alt kümelerinin kümesi | @sec:power-sets-and-products |
| $A \times B$ | $A$ ile $B$'nin Kartezyen çarpımı, sıralı ikililerin kümesi | @sec:power-sets-and-products |
