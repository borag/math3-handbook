---
title: "Özet"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/summary.md
source_hash: "5f500c8a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\alpha$'nın normu ve izi, onun gömmeler altındaki görüntülerinin çarpımı ve toplamıdır; bu, bir kulede de geçerlidir (@prop:nrmd-embeddings). $K$'nin tam sayılarının normu ve izi $\mathbb{Z}$'nin içindedir ve bir tam sayı ancak ve ancak normu $1$ ya da $-1$ ise bir birimdir (@prop:nrmd-units).
- Bir tabanın diskriminantı $\det(\operatorname{Tr}(w_iw_j)) = \det(\sigma_i(w_j))^2$'dir (@prop:nrmd-square). Bir $P$ taban değişikliği onu $\det(P)^2$ ile çarpar (@prop:nrmd-change).
- $K$'nin bütün tam tabanlarının diskriminantı aynıdır ve bu, cismin $d_K$ diskriminantıdır (@def:nrmd-field-discriminant).
- $1, a, \dots, a^{n-1}$ tabanının diskriminantı, $a$'nın $f(x)$ minimal polinomunun diskriminantıdır ve $(-1)^{n(n-1)/2}\operatorname{N}(f'(a))$'ya eşittir (@prop:nrmd-power-basis). $x^n + ax + b$ için bir formül vardır (@prop:nrmd-trinomial).
- $\mathcal{O}_K$ içinde indeksi $m$ olan bir kafesin diskriminantı $m^2d_K$'dir (@thm:nrmd-index). Demek ki diskriminantı karesiz olan, tam sayılardan oluşan bir taban bir tam tabandır (@cor:nrmd-squarefree).
- $p$ indeksi bölüyorsa paydası $p$ olan bir tam sayı eksiktir (@prop:nrmd-test). Onu aramak bir tam taban verir (@alg:nrmd-basis). Polinomun bir Eisenstein polinomu olduğu bir $p$ asalında arama gerekli değildir (@lem:nrmd-eisenstein).
- $\mathbb{Q}(\zeta_p)$'nin tam sayıları $\mathbb{Z}[\zeta_p]$'dir (@ex:nrmd-cyclotomic). $\mathbb{Q}(\sqrt[3]{hk^2})$ için diskriminant $-27h^2k^2$ ya da $-3h^2k^2$'dir ve hangisi olduğunu $hk^2$'nin $9$ modülündeki kalanı belirler (@prop:nrmd-pure-cubic).
- $d_K$'nin işareti $(-1)^{r_2}$'dir (@prop:nrmd-sign) ve $d_K$, $4$ modülünde $0$ ya da $1$'dir (@thm:nrmd-stickelberger).
- $[KL : \mathbb{Q}] = [K : \mathbb{Q}][L : \mathbb{Q}]$ ise ve $d_K$ ile $d_L$ aralarında asal ise iki tam tabanın çarpımları $KL$'nin bir tam tabanıdır (@thm:nrmd-composite).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{N}_{L/K}(\alpha)$ | $\alpha$'nın $L$'den $K$'ye normu | @sec:nrmd-norm |
| $\operatorname{Tr}_{L/K}(\alpha)$ | $\alpha$'nın $L$'den $K$'ye izi | @sec:nrmd-norm |
| $\operatorname{N}(\alpha)$ | $K$'den $\mathbb{Q}$'ya norm | @sec:nrmd-norm |
| $\operatorname{Tr}(\alpha)$ | $K$'den $\mathbb{Q}$'ya iz | @sec:nrmd-norm |
| $\operatorname{disc}(w_1, \dots, w_n)$ | bir tabanın diskriminantı | @sec:nrmd-basis |
| $d_K$ | $K$ sayı cisminin, işaretiyle birlikte diskriminantı | @sec:nrmd-basis |
| $\operatorname{disc} f$ | $f(x)$ polinomunun diskriminantı | @sec:nrmd-polynomial |
| $\operatorname{disc}\mathbb{Z}[a]$ | $1, a, \dots, a^{n-1}$ tabanının diskriminantı | @sec:nrmd-polynomial |
| $[\mathcal{O}_K : \Lambda]$ | bir $\Lambda$ kafesinin $\mathcal{O}_K$ içindeki indeksi | @sec:nrmd-index |
