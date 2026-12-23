---
title: "Özet"
source: content/G12-lie-groups/08-maximal-tori/summary.md
source_hash: "cf37e41c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Her dönme, $SO(m)$'de bir $R(\theta_1, \dots, \theta_n)$ matrisine eşleniktir (@prop:mtor-angles).
- $t$'nin kuvvetleri, ancak ve ancak $1, x_1, \dots, x_r$ $\mathbb{Q}$ üzerinde bağımsız ise simitte yoğundur (@thm:mtor-kronecker).
- Maksimal simitler maksimal değişmeli alt cebirlere aittir (@prop:mtor-maximal). $W = N(T)/T$ sonludur (@prop:mtor-weyl-finite).
- $G$ kompakt ve bağlantılı olsun. $q(gT, t) = gtg^{-1}$ dönüşümünün derecesi $|W|$'dir. Demek ki her eleman bir maksimal simidin içindedir, bütün maksimal simitler eşleniktir (@thm:mtor-conjugacy) ve $\exp$ örtendir.
- Bir simidin merkezleyeni bağlantılıdır (@thm:mtor-centralizer). $T$'nin eşlenik elemanları $W$ ile eşleniktir (@prop:mtor-conjugate-in-t) ve $T/W$, sınıfların uzayıdır.
- Her $\alpha$ kökü bir $\varphi_\alpha \colon SU(2) \to G$ homomorfizması, bir $\alpha^\vee$ eş kökü ve bir $s_\alpha \in W$ yansıması verir (@thm:mtor-su2-root).
- $W$'yi yansımalar üretir ve $|W|$, odaların sayısıdır (@thm:mtor-weyl-roots). Klasik grupların tablosu @prop:mtor-classical önermesindedir.
- Tekil elemanlar, koboyutu en az $3$ olan bir küme oluşturur (@prop:mtor-singular-codimension).
- Rastgele bir $X$ için $\operatorname{ad} X$'in sıfır uzayı maksimal değişmeli bir alt cebirdir (@prop:mtor-random).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R(\theta_1, \dots, \theta_n)$ | koordinat düzlemlerinde açıları $\theta_j$ olan dönme | @sec:mtor-opening |
| $T$, $\mathfrak{t}$ | bir maksimal simit ve Lie cebiri | @sec:mtor-tori |
| $X_*(T)$, $X^*(T)$ | eş karakterlerin ve tam ağırlıkların kafesleri | @sec:mtor-tori |
| $e^\lambda$ | $\lambda$ ağırlığının $T \to U(1)$ homomorfizması | @sec:mtor-tori |
| $N(T)$, $W$ | $T$'nin normalleyeni ve $N(T)/T$ Weyl grubu | @sec:mtor-weyl-group |
| $q$ | $(gT, t) \mapsto gtg^{-1}$ dönüşümü | @sec:mtor-conjugacy |
| $Z_G(S)$ | $S$'nin $G$'deki merkezleyeni | @sec:mtor-centralizers |
| $\Phi$, $\mathfrak{g}_\alpha$ | kökler ve $\alpha$'nın kök uzayı | @sec:mtor-roots |
| $\alpha^\vee$, $s_\alpha$ | $\alpha$'nın eş kökü ve yansıması | @sec:mtor-roots |
| $\varphi_\alpha$, $n_\alpha$ | $\alpha$'nın $SU(2) \to G$ homomorfizması ve $J$'nin görüntüsü | @sec:mtor-roots |
| $U_\alpha$, $K_\alpha$ | $e^\alpha$'nın $T$'deki çekirdeği ve onun birim bileşeninin merkezleyeni | @sec:mtor-classical |
