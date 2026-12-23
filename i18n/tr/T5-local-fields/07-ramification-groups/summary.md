---
title: "Özet"
source: content/T5-local-fields/07-ramification-groups/summary.md
source_hash: "5dd7ac45"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L/K$'nin kalan sınıfı cismi genişlemesi ayrılabilir ise bir $x$ elemanı için $\mathcal{O}_L = \mathcal{O}_K[x]$'tir (@thm:lrmg-monogenic). Demek ki tek bir eleman bütün otomorfizmaları ölçer.
- $G_i$, $\mathcal{O}_L/\Pi^{i + 1}$ üzerinde aşikâr olan otomorfizmalardan oluşur. $G/G_0$, kalan sınıfı cismi genişlemesinin grubudur ve bir $H$ alt grubu için $H_i = H \cap G_i$'dir (@prop:lrmg-lower).
- $G_0/G_1$, $\ell^\times$'in bir alt grubuna, $i \geq 1$ için $G_i/G_{i + 1}$ ise $\ell$'nin bir alt grubuna izomorftur (@thm:lrmg-quotients). Demek ki $G_1$, $G_0$'ın biricik Sylow $p$-alt grubudur ve bir yerel cisim üzerindeki her sonlu Galois grubu çözülebilirdir (@cor:lrmg-solvable).
- $G_u$'nun bir $G/H$ bölüm grubundaki görüntüsünün numarası $\varphi_{L/M}(u)$'dur (@thm:lrmg-herbrand). Kulelerde Herbrand fonksiyonları bileşke alınarak birleşir (@prop:lrmg-tower).
- Üst numaralamada gruplar, numara değişmeden bölüm gruplarına geçer (@thm:lrmg-upper); bu, sonsuz genişlemeler için de böyledir (@cor:lrmg-infinite). Değişmeli gruplar için üst sıçramalar tam sayıdır. Bu, ispatsız ifade edilen Hasse ve Arf teoremidir (@thm:lrmg-hasse-arf).
- $\mathbb{Q}_p(\zeta_{p^n})$ için, $v \geq 0$ olmak üzere $G^v$ grubu, $m$, $\geq v$ olan en küçük tam sayı olmak üzere $a \equiv 1 \pmod{p^m}$ olanlardan oluşur (@prop:lrmg-cyclotomic).
- Yerel cisimlerin, derecesi bir $r$ asalı olan devirli bir genişlemesi için norm grubunun indeksi $r$'dir (@thm:lrmg-norm-index). Norm, birimlerin sıçrama dışındaki her düzeyinde birebir ve örtendir (@lem:lrmg-norm-filtration).
- Bir $g(x)$ Eisenstein polinomu için $g(\Pi x + \Pi)$'nin Newton çokgeni bütün sıçramaları gösterir (@prop:lrmg-ramification-polygon, @alg:lrmg-breaks).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $i_G(\sigma)$ | $y \in \mathcal{O}_L$ için $\sigma(y) - y$'nin en küçük değerlemesi | @sec:lrmg-lower |
| $G_u$ | alt numaralamadaki dallanma grubu | @sec:lrmg-lower |
| $\theta_i$ | $G_i/G_{i + 1}$ üzerindeki $\sigma \mapsto \frac{\sigma(\Pi)}\Pi$ dönüşümü | @sec:lrmg-quotients |
| $\varphi_{L/K}$ | Herbrand fonksiyonu | @sec:lrmg-herbrand |
| $\psi_{L/K}$ | Herbrand fonksiyonunun tersi | @sec:lrmg-herbrand |
| $G^v$ | üst numaralamadaki dallanma grubu | @sec:lrmg-upper |
| $N_m$ | birimlerin $m$ düzeyindeki norm | @sec:lrmg-norm-index |

## Ana örnekler

| Genişleme | $G_0, G_1, \dots$'in mertebeleri | alt sıçramalar | üst sıçramalar |
| --- | --- | --- | --- |
| $\mathbb{Q}_2$ üzerinde $\mathbb{Q}_2(\sqrt3)$ cismi | $2, 2, 1$ | $1$ | $1$ |
| $\mathbb{Q}_2$ üzerinde $\mathbb{Q}_2(\sqrt2)$ cismi | $2, 2, 2, 1$ | $2$ | $2$ |
| $\mathbb{Q}_2$ üzerinde $\mathbb{Q}_2(\zeta_8)$ cismi | $4, 4, 2, 2, 1$ | $1, 3$ | $1, 2$ |
| $\mathbb{Q}_3$ üzerinde $\mathbb{Q}_3(\zeta_9)$ cismi | $6, 3, 3, 1$ | $0, 2$ | $0, 1$ |
| $\mathbb{Q}_3$ üzerinde $\mathbb{Q}_3(\sqrt[3]2, \zeta_3)$ cismi | $6, 3, 1$ | $0, 1$ | $0, \frac12$ |
| $\mathbb{Q}_3$ üzerinde $\mathbb{Q}_3(\sqrt[3]3, \zeta_3)$ cismi | $6, 3, 3, 3, 1$ | $0, 3$ | $0, \frac32$ |
