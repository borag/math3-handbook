---
title: "Özet"
source: content/G12-lie-groups/01-lie-groups-and-algebras/summary.md
source_hash: "3f485620"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sabit duran iki eksen çevresinde küçük bir $t$ açısıyla yapılan dört dönme, yaklaşık $t^2$ açısıyla bir dönme verir (@prop:gliea-four-turns). Parantez bu etkidir.
- $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{H}$ üzerinde bir formun grupları matris Lie gruplarıdır. Bunların boyutlarını ve Lie cebirlerini ortak bir ispat bulur (@prop:gliea-classical-dimensions).
- Kuaterniyonik bir matris, $J$ ile değişmeli olan karmaşık bir matristir (@prop:gliea-quaternionic).
- $G_0$ açık ve kapalı normal bir alt gruptur ve yan kümeleri bileşenlerdir. Bağlantılı bir grubun ayrık bir normal alt grubu merkezîdir (@prop:gliea-components).
- $U(n)$, $SU(n)$, $SO(n)$, $Sp(n)$ ve $SL(n)$ bağlantılıdır (@prop:gliea-connected).
- Bir homomorfizmanın rankı sabittir. Çekirdeği, Lie cebiri $\ker dF_e$ olan bir Lie grubudur (@prop:gliea-constant-rank). Topolojinin sayılabilir bir tabanı varsa birebir örten bir homomorfizma bir izomorfizmadır (@cor:gliea-bijective).
- $N \rtimes H$'nin Lie cebiri, $\mathfrak{h}$'nin türetmelerle etki ettiği $\mathfrak{n} \oplus \mathfrak{h}$'dir (@prop:gliea-semidirect-algebra).
- $\operatorname{Ad}$'nin türevi $\operatorname{ad}$'dir ve $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$'tir (@thm:gliea-ad).
- Bağlantılı bir grup için $\ker \operatorname{Ad} = Z(G)$'dir ve $G$, ancak ve ancak $\mathfrak{g}$ değişmeli ise değişmelidir (@cor:gliea-center).
- $\mathfrak{su}(2)$ ve $\mathfrak{sl}(2, \mathbb{R})$, $\mathfrak{sl}(2, \mathbb{C})$'nin gerçek formlarıdır ve izomorf değildir (@prop:gliea-two-real-forms). Bağlantılı kompakt karmaşık bir Lie grubu değişmelidir (@prop:gliea-compact-complex).
- Verilen formların grubunun Lie cebiri bir sıfır uzayıdır (@alg:gliea-lie-algebra).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R_x(t)$, $R_y(t)$ | $x$ ve $y$ eksenleri çevresinde $t$ açısıyla dönmeler | @sec:gliea-opening |
| $J$ | $\mathbb{C}^{2n}$'nin, $j$ ile sağdan çarpmadan gelen dönüşümü | @sec:gliea-classical |
| $Sp(n)$ | kuaterniyonik matrislerin kompakt simplektik grubu | @sec:gliea-classical |
| $Sp(2n, \mathbb{R})$, $Sp(2n, \mathbb{C})$ | alterne $J_n$ formunun simplektik grupları | @sec:gliea-classical |
| $J_n$ | blokları $0, I$ ve $-I, 0$ olan matris | @sec:gliea-classical |
| $I_{p,q}$ | $p$ elemanı $1$, $q$ elemanı $-1$ olan köşegen matris | @sec:gliea-classical |
| $O(p, q)$, $U(p, q)$ | $I_{p,q}$ formunun grupları | @sec:gliea-classical |
| $G_0$ | $G$'nin birim bileşeni | @sec:gliea-components |
| $Z(G)$ | $G$'nin merkezi | @sec:gliea-components |
| $N \rtimes H$ | yarı direkt çarpım | @sec:gliea-semidirect |
| $E(n)$ | $\mathbb{R}^n$'nin izometrilerinin grubu | @sec:gliea-semidirect |
| $\mathbb{R}^{1,3}$ | $I_{1,3}$ formuyla $\mathbb{R}^4$, önce zaman | @sec:gliea-semidirect |
| $\mathrm{Heis}$ | Heisenberg grubu | @sec:gliea-semidirect |
| $C_g$ | $h \mapsto ghg^{-1}$ eşlemesi | @sec:gliea-adjoint |
| $\operatorname{Ad}(g)$ | $C_g$ eşlemesinin $e$'deki türevi, matrisler için $X \mapsto gXg^{-1}$ | @sec:gliea-adjoint |
| $\operatorname{ad} X$ | $Y \mapsto [X, Y]$ dönüşümü | @sec:gliea-adjoint |
| $\mathfrak{z}(\mathfrak{g})$ | $\mathfrak{g}$'nin merkezi | @sec:gliea-adjoint |
| $\mathfrak{g}_{\mathbb{C}}$ | $\mathfrak{g}$'nin karmaşıklaştırması | @sec:gliea-complex |
| $\kappa$ | Killing formu | @sec:gliea-complex |
