---
title: Özet
source: content/C7-combinatorial-optimization/07-total-unimodularity/summary.md
source_hash: "cfa7133f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Tam sayılı bir program, bir çokyüzlünün en iyi bir tam sayı noktasını ister (@def:tuni-integer-program). Sınırlı bir çokyüzlü üzerinde bu, tam sayı zarfı üzerinde bir doğrusal programdır (@prop:tuni-integer-hull). 0/1 programları bile NP-tamdır (@prop:tuni-binary-np-complete).
- Bütün kare alt matrislerinin determinantı $0$, $1$ ya da $-1$ ise bir matris tümüyle unimodülerdir (@def:tuni-tu). Tam sayılı bir matris için bu, ancak ve ancak $\{x \ge 0 : Ax \le b\}$ bütün tam sayılı $b$'ler için tam sayılıysa böyledir (@thm:tuni-hoffman-kruskal).
- Bu, ancak ve ancak her satır kümesinin iki renkle iyi bir boyaması varsa da böyledir (@thm:tuni-ghouila-houri).
- Ağ matrisleri tümüyle unimodülerdir (@thm:tuni-network). Yönlü çizgelerin geliş matrislerini ve aralık matrislerini içerirler. En büyük akış en küçük kesim teoremi ile Kőnig ve Dilworth teoremleri buradan çıkar (@cor:tuni-minmax).
- Satırların ağırlıklı bir toplamı, aşağı yuvarlanınca geçerli bir kesmedir (@def:tuni-chvatal-gomory). Bir tur eşleme politopunu verir (@prop:tuni-blossom-cut). Tablo ihlal edilen bir kesme gösterir (@prop:tuni-gomory).
- Fazla ağır bir öğeler kümesi bir örtü eşitsizliği verir (@prop:tuni-cover-inequality) ve yükseltme onu bir fasete dönüştürür (@prop:tuni-lifting).
- Zor koşullar için fiyatlar bir üst sınır verir. En iyisi, kolay kümenin örtüsü üzerindeki maksimumdur, dolayısıyla hiçbir zaman doğrusal gevşetmeden kötü değildir (@thm:tuni-geoffrion).
- Dal ve kesme yöntemi, kesmeleri bir arama ağacıyla birleştirir (@alg:tuni-branch-and-cut).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{lp}$ | tam sayılı bir programın doğrusal gevşetmesinin değeri | @sec:tuni-integer-program |
| $P_I$ | bir $P$ çokyüzlüsünün tam sayı zarfı | @sec:tuni-integer-program |
| $N_B$ | her köşe için bir satırı ve $B$'deki her yay için bir sütunu olan matris | @sec:tuni-network |
| $P'$ | bir $P$ çokyüzlüsünün, Chvátal-Gomory kesmeleriyle verilen birinci kapanışı | @sec:tuni-chvatal-gomory |
| $K_J$ | bir sırt çantasının, $J$ dışında sıfırları olan 0/1 noktaları | @sec:tuni-valid |
| $L(\lambda)$ | $\lambda$ fiyatlarıyla Lagrange gevşetmesinin değeri | @sec:tuni-lagrangian |
