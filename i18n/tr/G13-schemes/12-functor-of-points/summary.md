---
title: "Özet"
source: content/G13-schemes/12-functor-of-points/summary.md
source_hash: "a55b1169"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $X$ şeması $T \mapsto X(T)$ funktörüdür ve böyle funktörler arasındaki doğal dönüşümler morfizmalardır. Değerleri halkalarda olan noktalar yeter (@thm:fop-rings), cisimler üzerindeki noktalar ise yetmez (@pit:fop-fields).
- Bir şemanın funktörü bir Zariski demetidir (@prop:fop-sheaf). Temsil edilebilir açık alt funktörlerle bir örtüsü olan bir Zariski demeti bir şemadan gelir (@thm:fop-representable).
- $\mathbb{P}^n$'nin bir $T$-noktası, $\mathcal{O}_T^{n + 1}$'in, doğru demeti olan bir bölüm demetidir. $\operatorname{Gr}(r, n)$'nin bir $T$-noktası, $\mathcal{O}_T^n$'nin, yerel olarak, rankı $r$ olan bir direkt toplam terimi olan bir alt demetidir. Grassmann şeması $\mathbb{Z}$ üzerinde pürüzsüz ve hastır ve göreli boyutu $r(n - r)$'dir (@thm:fop-grassmannian).
- Teğet vektörler $k[\varepsilon]$ üzerindeki noktalardır. Bir şema için $\mathfrak{m}/\mathfrak{m}^2$'nin dualini (@prop:fop-tangent), Grassmann şeması için ise $\operatorname{Hom}_k(W, V/W)$ uzayını oluştururlar (@prop:fop-tangent-grassmannian).
- Bir grup şemasının her $T$ için bir $G(T)$ grubu vardır (@def:fop-group-scheme). $p$ karakteristiğinde $\mu_p$ ve $\alpha_p$ şemalarının yalnız bir noktası vardır ve bunlar pürüzsüz değildir. $0$ karakteristiğinde bu olmaz (@thm:fop-cartier).
- Bir doğru üzerinde $n$ noktanın aileleri, derecesi $n$ olan monik polinomlardır (@prop:fop-points-on-line). Projektif şemaların kapalı alt şemalarının bir Hilbert şeması vardır (@thm:fop-hilbert). $T \mapsto \operatorname{Pic}(X_T)$ funktörü bir demet değildir (@prop:fop-pic).
- Bir ince modül uzayı bir evrensel aile taşır. Nesnelerin otomorfizmaları onun varlığını engelleyebilir (@ex:fop-no-moduli).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $h_X$ | $T \mapsto X(T)$ funktörü | @sec:fop-yoneda |
| $\operatorname{Gr}(r, n)$ | $\mathbb{Z}$ üzerindeki Grassmann şeması | @sec:fop-grassmannian |
| $p_I$ | $I$ indis kümesinin Plücker koordinatı | @sec:fop-grassmannian |
| $\mathbb{P}(\mathcal{E})$ | $\mathcal{E}$'nin tersinir bölüm demetlerinin projektif lif demeti | @sec:fop-grassmannian |
| $T_xF$ | $F$ funktörünün $x \in F(k)$'deki teğet uzayı | @sec:fop-tangent |
| $\mathbb{G}_a$, $\mathbb{G}_m$ | toplamsal ve çarpımsal grup şeması | @sec:fop-groups |
| $\operatorname{GL}_n$ | tersinir matrislerin grup şeması | @sec:fop-groups |
| $\mu_n$ | $n$. dereceden birim kökler şeması | @sec:fop-groups |
| $\alpha_p$ | $p = 0$ iken $\mathbb{G}_a$'nın Frobenius dönüşümünün çekirdeği | @sec:fop-groups |
| $\operatorname{Hilb}^P$ | Hilbert şemasının, polinomu $P$ olan parçası | @sec:fop-moduli |
