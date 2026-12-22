---
title: "Özet"
source: content/C8-classical-mechanics/03-variational-principles/summary.md
source_hash: "506b7ee2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $S(q) = \int L(q, q', t) \, dt$'nin birinci varyasyonu $\int (L_q \cdot h + L_v \cdot h') \, dt$'dir (@thm:varp-first-variation). Uçlarda $0$ olan bütün $h$'ler için bu sıfır olduğunda eğri durağandır.
- Durağan eğriler $\frac{d}{dt}L_v = L_q$'nun çözümleridir (@thm:varp-euler-lagrange). $L$, $t$'ye bağlı olmadığında $q' \cdot L_v - L$ sabittir (@prop:varp-beltrami).
- Sikloit, en hızlı iniş grafiğidir ve süresi $\theta_1\sqrt{r/g}$'dir (@prop:varp-brachistochrone). Bir telin süresi @alg:varp-descent-time ile hesaplanır.
- Bir Lagranjiyen sistemin hareketleri, sabit uçlar ve zamanlar için, etkinin durağan eğrileridir (@thm:varp-hamilton-principle). Osilatörün etkisi $T < \pi$ olduğunda en küçüktür, $T > \pi$ olduğunda değildir (@prop:varp-short-minimum). Newton yöntemi, ayrık etkinin durağan noktalarını bulur (@alg:varp-discrete-action).
- $G(q) = c$ kısıtı altında, $q$, $G$ için durağan değilse, denklem $L - \lambda K$'nin denklemidir (@prop:varp-isoperimetric). Yarım çember bir doğrunun üstündeki en büyük alanı çevreler (@prop:varp-semicircle).
- Serbest hareketler, uzunluğun sabit hızla katedilen durağan eğrileridir (@prop:varp-free-motion). Enerjisi $E$ olan hareketler ise, $U < E$ olan yerde, $g_E = 2(E - U)g$ için uzunluğun durağan eğrileridir (@thm:varp-jacobi-metric).
- Sabit uçlar ve sabit enerji için hareketler $\int \sum_i p_i \, dq^i$'yi durağan yapar (@thm:varp-maupertuis). Bu integral $g_E$ için uzunluktur (@cor:varp-maupertuis-jacobi). Süresi en kısa olan ışık kırılma yasasına uyar (@prop:varp-snell).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S$ | bir fonksiyonel, etki | @sec:varp-first-variation, @sec:varp-hamilton |
| $h$, $\delta S(q)[h]$ | bir varyasyon alanı ve birinci varyasyon | @sec:varp-first-variation |
| $I(h)$ | osilatörün ikinci varyasyonu | @sec:varp-hamilton |
| $S_h$ | ayrık etki | @sec:varp-hamilton |
| $\lambda$ | bir kısıtın çarpanı | @sec:varp-constraints |
| $g_E$, $Q_E$ | Jacobi metriği ve tanım kümesi | @sec:varp-geodesics |
| $S_0$ | indirgenmiş etki | @sec:varp-maupertuis |
