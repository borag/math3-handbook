---
title: Özet
source: content/F14-monoidal-categories/09-representation-categories/summary.md
source_hash: "9eb2c3aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathsf{Mod}_A$ üzerindeki, vektör uzaylarının tensör çarpımının üstünde duran monoidal yapılar, $A$ üzerindeki bicebir yapılarıdır (@thm:rphf-bialgebra). Antipot sonlu boyutlu modüllerin sol duallerini, antipodun tersi ise sağ duallerini verir (@prop:rphf-dual).
- Sonlu bir grubun temsilleri $K^G$ üzerindeki komodüllerdir ve $G$-dereceli uzaylar $K[G]$ üzerindeki komodüllerdir (@ex:rphf-comodules). Sonlu boyutlu bir $C$ üzerindeki komodüller $C^*$ üzerindeki modüllerdir (@prop:rphf-dual-modules).
- Bir cisim üzerindeki her komodül ve her kocebir, sonlu boyutlu olanların bir birleşimidir (@thm:rphf-finiteness).
- Temsil halkası, tabanıyla birlikte, karakter tablosuyla aynı bilgidir (@prop:rphf-character-ring). $S_3$ için bu halkada $V^2 = 1 + s + V$'dir.
- Takas, $V \otimes V$'nin değişmezleri üzerinde $\nu(\chi)$ iziyle etki eder (@prop:rphf-indicator). Bu iz $D_4$'ün düzlemi için $1$, $Q_8$'in düzlemi için $-1$'dir, dolayısıyla iki simetrik monoidal kategori denk değildir (@cor:rphf-d4-q8).
- Her Hopf modülü $M^{\mathrm{co}} \otimes H$'dir (@thm:rphf-hopf-modules). Dolayısıyla sonlu boyutlu bir Hopf cebirinin, bir çarpan farkıyla sıfırdan farklı tek bir sol integrali, birebir örten bir antipodu ve bir Frobenius formu vardır (@thm:rphf-integrals).
- Sonlu boyutlu bir Hopf cebiri, ancak ve ancak bir $t$ sol integrali için $\varepsilon(t) \neq 0$ ise yarı basittir (@thm:rphf-maschke).
- $\mathsf{Mod}_A$ üzerindeki örgüler evrensel R-matrisleridir (@thm:rphf-braidings) ve her biri Yang-Baxter denkleminin bir çözümüdür (@cor:rphf-yang-baxter). $K[\mathbb{Z}/2]$ üzerindeki bir tanesi süper vektör uzaylarını verir (@prop:rphf-super).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathsf{Mod}_A$ | sol $A$-modüllerinin kategorisi | @sec:rphf-modules |
| $\rho$ | $\rho(v) = \sum v_0 \otimes v_1$ olmak üzere, bir sağ komodülün koetkisi | @sec:rphf-comodules |
| $c_{ij}$ | bir komodülün matris katsayıları | @sec:rphf-comodules |
| $R(G)$ | temsil halkası | @sec:rphf-fusion |
| $N_{ij}^l$ | $V_l$'nin $V_i \otimes V_j$ içindeki katlılığı | @sec:rphf-fusion |
| $\nu(\chi)$ | Frobenius-Schur göstergesi | @sec:rphf-indicators |
| $M^{\mathrm{co}}$ | bir Hopf modülünün kodeğişmezleri | @sec:rphf-integrals |
| $t$, $\lambda$ | $H$'nin ve $H^*$'ın sol integralleri | @sec:rphf-integrals |
| $R$, $R_{12}$, $R_{13}$, $R_{23}$, $R_{21}$ | bir evrensel R-matrisi ve onun $A^{\otimes 3}$ ve $A^{\otimes 2}$ içindeki kopyaları | @sec:rphf-r-matrices |
| $\Delta^{\mathrm{op}}$ | karşıt koçarpım | @sec:rphf-r-matrices |
