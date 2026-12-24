---
title: "Özet"
source: content/A7-commutative-algebra/02-localization/summary.md
source_hash: "c99c75b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Herhangi bir halkanın $S^{-1}A$ yerelleştirmesinin elemanları $a/s$ kesirleridir ve bir $u \in S$ için $u(at - bs) = 0$ olduğunda $a/s = b/t$'dir (@def:lclz-localization). $A \to S^{-1}A$ dönüşümünün çekirdeği, bir $s \in S$'nin sıfırladığı elemanların kümesidir ve $S^{-1}A$, içinde $S$'nin elemanlarının tersinir olduğu evrensel halkadır (@thm:lclz-universal).
- Ana durumlar, $A_f \cong A[x]/(fx - 1)$ olan $A_f$ (@prop:lclz-away-quotient) ve bir $\mathfrak{p}$ asalı için $A_{\mathfrak{p}}$'dir. Örneğin $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$'dir (@prop:lclz-z12).
- $S^{-1}A$'nın her ideali bir genişletilmiş idealdir ve $S^{-1}A$'nın asalları $A$'nın $S$ ile kesişmeyen asallarıyla eşleşir (@thm:lclz-prime-correspondence). Dolayısıyla $\operatorname{Spec} A_f$, $D(f)$'dir ve $\operatorname{Spec} A_{\mathfrak{p}}$, $\mathfrak{p}$'nin içindeki asalların kümesidir.
- $A_{\mathfrak{p}}$ halkası, maksimal ideali $\mathfrak{p}A_{\mathfrak{p}}$ olan bir yerel halkadır (@prop:lclz-local) ve $\operatorname{ht}\mathfrak{p} = \dim A_{\mathfrak{p}}$'dir (@prop:lclz-height).
- Modüllerin yerelleştirilmesi tamdır ve sonlu toplamlarla, sonlu kesişimlerle, bölümlerle ve radikallerle değişmelidir (@prop:lclz-operations). Noether halkalarının yerelleştirmeleri Noether halkasıdır (@prop:lclz-noetherian).
- Sıfır olmak, birebirlik, örtenlik, tamlık ve indirgenmiş olmak yerel özelliklerdir (@prop:lclz-exact-local, @prop:lclz-reduced-local). Tamlık bölgesi olmak, Noether halkası olmak ve serbest olmak yerel özellik değildir.
- Sonlu üreteçli bir modül için $\operatorname{Supp} M = V(\operatorname{Ann}(M))$'dir ve bu bir kapalı kümedir (@thm:lclz-support). Destekler tam diziler boyunca birleşir (@prop:lclz-support-exact).
- Her asalın, $A/\mathfrak{p}$'nin kesirler cismi olan bir $k(\mathfrak{p}) = A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ kalan sınıfı cismi vardır. $\operatorname{Spec} B \to \operatorname{Spec} A$'nın $\mathfrak{p}$ üzerindeki lifi, $B \otimes_A k(\mathfrak{p})$'nin spektrumudur (@thm:lclz-fibre).
- Nakayama lemması gereğince $M_{\mathfrak{p}}$, $\dim_{k(\mathfrak{p})} M_{\mathfrak{p}}/\mathfrak{p}M_{\mathfrak{p}}$ üretece ihtiyaç duyar (@prop:lclz-generators). Ancak ve ancak $\operatorname{Fitt}_j(M) \not\subseteq \mathfrak{p}$ ise en çok $j$ üretece ihtiyaç duyar (@prop:lclz-fitting-generators).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S^{-1}A$ | bir $A$ halkasının bir $S$ çarpımsal kümesinde yerelleştirmesi | @sec:lclz-opening |
| $A_f$ | $A$'nın $f$'nin kuvvetlerinde yerelleştirmesi | @sec:lclz-examples |
| $A_{\mathfrak{p}}$ | $A$'nın bir $\mathfrak{p}$ asalının tümleyeninde yerelleştirmesi | @sec:lclz-examples |
| $\operatorname{Supp} M$ | bir $M$ modülünün desteği, $M_{\mathfrak{p}} \ne 0$ olan $\mathfrak{p}$ asalları | @sec:lclz-support |
| $k(\mathfrak{p})$ | bir $\mathfrak{p}$ asalının kalan sınıfı cismi, $A_{\mathfrak{p}}/\mathfrak{p}A_{\mathfrak{p}}$ | @sec:lclz-fibres |
