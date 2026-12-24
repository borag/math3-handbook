---
title: Özet
source: content/F3-set-theory/08-cofinality-konig/summary.md
source_hash: "20e142d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $\alpha$ ordinalinin bir alt kümesi, $\alpha$ içinde onun tamamının üstünde kalan hiçbir eleman yoksa kofinaldir (@def:cof-cofinal). $\operatorname{cf} \alpha$ kofinalitesi, kofinal alt kümelerin sıra tiplerinin en küçüğüdür (@def:cof-cofinality). Bu bir kardinaldir ve $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$ olur (@prop:cof-cof-cof).
- $\varepsilon_0$'ın altında kofinalite $0$, $1$ ya da $\omega$'dır ve @alg:cof-ordinal onu normal biçimden elde edilen bir kofinal diziyle hesaplar.
- Bir sonsuz kardinal kendi kofinalitesine eşitse düzenlidir, değilse tekildir (@def:cof-regular, @def:cof-singular). Seçim aksiyomuyla her ardıl kardinal düzenlidir (@thm:cof-successor-regular). Bir limit $\alpha$ için $\operatorname{cf} \aleph_\alpha = \operatorname{cf} \alpha$ olur, bu yüzden $\aleph_\omega$ tekildir (@prop:cof-aleph-omega).
- König teoremi: her $i$ için $\kappa_i < \lambda_i$ ise $\sum_i \kappa_i < \prod_i \lambda_i$ olur (@thm:cof-konig). İspat bir köşegen yöntemidir ve @alg:cof-konig-finite sonlu bir aile için köşegen noktasını hesaplar. Cantor teoremi özel bir durumdur (@prop:cof-cantor-special).
- Her sonsuz $\kappa$ için $\kappa < \kappa^{\operatorname{cf} \kappa}$ (@thm:cof-power-cof) ve $\operatorname{cf} 2^\kappa > \kappa$ (@cor:cof-cof-power) olur. Dolayısıyla $2^{\aleph_0} \ne \aleph_\omega$ (@cor:cof-continuum-not-aleph-omega).
- $\mathsf{CH}$, $2^{\aleph_0} = \aleph_1$ der. $\mathsf{GCH}$ ise her sonsuz $\kappa$ için $2^\kappa = \kappa^+$ der (@def:cof-ch, @def:cof-gch). ZFC tutarlıysa ZFC, $\mathsf{CH}$'yi ne ispatlar ne de çürütür. Easton teoremi gereğince, düzenli $\kappa$ için $2^\kappa$, $\operatorname{cf} 2^\kappa > \kappa$ koşulunu sağlayan azalmayan herhangi bir fonksiyon olabilir (@rem:cof-easton).
- Bir güçlü limit kardinal, kendisinden küçük her $\lambda$ için $2^\lambda$ değerinin üstündedir (@def:cof-strong-limit). $\mathsf{GCH}$ altında $\kappa^\lambda$ değeri $\kappa$, $\kappa^+$ ya da $\lambda^+$ olur ve hangisi olduğunu $\operatorname{cf} \kappa$ belirler (@prop:cof-gch-powers). Hausdorff formülü $\aleph_{\alpha + 1}^{\aleph_\beta} = \aleph_{\alpha + 1} \cdot \aleph_\alpha^{\aleph_\beta}$ ZFC içinde geçerlidir (@thm:cof-hausdorff).
- Mathlib içinde `Ordinal.cof`, `Cardinal.IsRegular`, `isRegular_succ`, `sum_lt_prod` ve `lt_power_cof_ord` bu bölümün sonuçlarını ifade eder ve $2^{\aleph_0} \ne \aleph_\omega$ sonucu beş satır tutar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{cf} \alpha$ | $\alpha$'nın kofinalitesi | @sec:cof-cofinality |
| $\mathsf{CH}$ | süreklilik hipotezi | @sec:cof-continuum |
| $\mathsf{GCH}$ | genelleştirilmiş süreklilik hipotezi | @sec:cof-continuum |
