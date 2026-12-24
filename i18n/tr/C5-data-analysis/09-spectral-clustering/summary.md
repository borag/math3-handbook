---
title: "Özet"
source: content/C5-data-analysis/09-spectral-clustering/summary.md
source_hash: "e311b687"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir benzerlik çizgesi, köşegeni sıfır olan simetrik bir $W \ge 0$ matrisidir. $\varepsilon$-komşuluk, $k$-en yakın komşu ve Gauss çizgeleri onu veriden kurar (@def:spc-similarity-graph, @alg:spc-graph). Sonraki adımların neyi görebileceğine çizge karar verir.
- $L = D - W$ Laplasyeninin, $L_{\mathrm{sym}}$ normalleştirilmiş Laplasyeninin ve $L_{\mathrm{rw}}$ rastgele yürüyüş Laplasyeninin kuadratik formu, $g = D^{-1/2} f$ değişken değişimi farkıyla, aynıdır (@def:spc-normalized-laplacian, @prop:spc-quadratic-forms). Son ikisinin özdeğerleri aynıdır (@thm:spc-laplacians). 0'ın katlılığı bileşenlerin sayısıdır.
- $L_{\mathrm{sym}}$'nin özdeğerleri $[0, 2]$, $L$'ninkiler $[0, 2 d_{\max}]$ içindedir (@prop:spc-spectrum-range).
- Oran kesimi ve normalleştirilmiş kesim dengesiz ayrımları cezalandırır (@def:spc-ratio-cut, @def:spc-normalized-cut). Gevşetmelerini $L$'nin ve $L_{\mathrm{rw}}$'nin ikinci özvektörü çözer (@thm:spc-ratio-cut-relaxation, @thm:spc-ncut-relaxation).
- Spektral kümeleme her köşeyi, $L_{\mathrm{sym}}$'nin $k$ özvektörünün, uzunluğu 1'e ölçeklenmiş bir satırına götürür ve orada k-ortalamaları çalıştırır (@def:spc-embedding, @alg:spc-njw). Bir çizgenin bileşenlerini kesin olarak bulur (@thm:spc-ideal).
- İdeal durumun yakınında özvektörler, Davis ve Kahan gereğince, kanonik açıların sinüsüyle ölçüldüğünde en çok $\lVert E \rVert / \delta$ kadar hareket eder (@thm:spc-perturbation).
- İletkenlik $\lambda_2 / 2 \le \varphi(G) \le \sqrt{2 \lambda_2}$'yi sağlar ve ikinci özvektörün tarama kesimi, iletkenliği en çok $\sqrt{2 \lambda_2}$ olan bir küme bulur (@def:spc-conductance, @thm:spc-cheeger, @alg:spc-sweep).
- Lanczos yöntemi, büyük ve seyrek bir çizgenin az sayıdaki özvektörünü, $L_{\mathrm{sym}}$ ile birkaç yüz çarpım maliyetiyle verir.

## Semboller

| Sembol | Anlam | Kısım |
| ------ | ------ | --- |
| $W$ | bir benzerlik çizgesinin $w_{ij}$ ağırlıklarının matrisi | @sec:spc-graphs |
| $d_i$ | $i$ köşesinin derecesi, $i$'deki ağırlıkların toplamı | @sec:spc-graphs |
| $D$ | derecelerin köşegen matrisi | @sec:spc-graphs |
| $\operatorname{vol} A$ | bir $A$ köşe kümesinin hacmi, köşelerinin derecelerinin toplamı | @sec:spc-graphs |
| $w(A, B)$ | $i$ $A$'da ve $j$ $B$'de olmak üzere $w_{ij}$ ağırlıklarının toplamı | @sec:spc-graphs |
| $L_{\mathrm{sym}}$ | $D^{-1/2} L D^{-1/2}$ normalleştirilmiş Laplasyeni | @sec:spc-laplacians |
| $L_{\mathrm{rw}}$ | $D^{-1} L$ rastgele yürüyüş Laplasyeni | @sec:spc-laplacians |
| $\lambda_j$ | bir Laplasyenin, en küçüğünden başlayarak numaralanan özdeğerleri | @sec:spc-laplacians |
| $R(g)$ | $g^{\mathsf T} L g / g^{\mathsf T} D g$ Rayleigh bölümü | @sec:spc-laplacians |
| $\operatorname{RatioCut}(A_1, \dots, A_k)$ | oran kesimi, $w(A_j, \bar A_j) / \lvert A_j \rvert$'lerin toplamı | @sec:spc-cuts |
| $\operatorname{Ncut}(A_1, \dots, A_k)$ | normalleştirilmiş kesim, $w(A_j, \bar A_j) / \operatorname{vol} A_j$'lerin toplamı | @sec:spc-cuts |
| $t_i$ | $i$ köşesinin spektral gömmedeki noktası | @sec:spc-algorithm |
| $E$ | gruplar arasındaki ağırlıkların Laplasyeni | @sec:spc-perturbation |
| $\delta$ | $\lambda_{k + 1}(L_0) - \lambda_k(L)$ boşluğu | @sec:spc-perturbation |
| $\varphi(S)$ | bir $S$ köşe kümesinin iletkenliği | @sec:spc-cheeger |
| $\varphi(G)$ | bir çizgenin iletkenliği, bir kümenin en küçük iletkenliği | @sec:spc-cheeger |
