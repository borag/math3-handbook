---
title: Özet
source: content/F13-proof-theory/04-gentzen/summary.md
source_hash: "1bec71d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Tümevarım kuralı kesme elemesini durdurur, çünkü sonucu bir değişkenden söz eder, öncülleri ise etmez. Değişken bir sayıysa tümevarım sonlu sayıda kesmeye dönüşür (@sec:gent-opening).
- $\mathsf{PA}(X)$ teorisinde keyfî bir sayı kümesi için bir $X$ sembolü vardır. Teori, $X$'siz yeni bir formül ispatlamaz (@prop:gent-substitution). $\mathrm{TI}_\sqsubset(X)$ cümlesi $\sqsubset$'nin iyi temelli olduğunu söyler (@prop:gent-ti-truth).
- Sonsuz dallı hesapta tümevarımın yerini ω-kuralı alır (@def:gent-omega-rule). Yükseklikler ordinaldir. $X$'siz cümleler için yükseklik hiçbir şey söylemez, çünkü doğru olan her birinin sonlu bir yüksekliği vardır (@thm:gent-omega-complete).
- $\mathsf{PA}(X)$'in her teoreminin, yüksekliği bir $\omega + m$ ve kesme rankı sonlu olan sonsuz dallı bir türetimi vardır (@thm:gent-embedding).
- Kesme elemesinin bir adımı kesme rankını bir azaltır ve yüksekliği $\alpha$'dan $2^\alpha$'ya çıkarır (@thm:gent-cut-elimination). Demek ki her teoremin, yüksekliği $\varepsilon_0$'ın altında olan kesmesiz bir türetimi vardır (@cor:gent-below-epsilon).
- Yüksekliği $\alpha$ olan kesmesiz bir türetim, bir sıralamada yalnızca $2^\alpha$'nın altındaki yerlere ulaşır (@thm:gent-boundedness). Demek ki $\mathsf{PA}(X)$'in ispatladığı iyi sıralamalar $\varepsilon_0$'dan kısadır (@thm:gent-ordinal).
- Gentzen sıçraması sayesinde, daha karmaşık bir formül için $\alpha$'ya kadar tümevarım, basit bir formül için $\omega^\alpha$'ya kadar tümevarım verir (@lem:gent-jump). Demek ki $\mathsf{PA}$ her koda kadar sonlu ötesi tümevarımı ispatlar (@thm:gent-lower) ve ordinali $\varepsilon_0$'dır (@cor:gent-ordinal-of-pa).
- Sonsuz dallı türetimlerin sonlu adları vardır. İlkel özyinelemeli bir fonksiyon bir adın son kuralını ve parçalarını hesaplar ve parçaların ordinalleri daha küçüktür (@thm:gent-names).
- $\mathsf{PRA}$, $0 = 1$'in $\mathsf{PA}$ içindeki bir ispatının sonsuza kadar azalan bir kod dizisi vereceğini ispatlar. Demek ki tek bir iniş ilkesi $\mathrm{Con}_{\mathsf{PA}}$'yı gerektirir (@thm:gent-consistency) ve $\mathsf{PA}$, tutarlıysa bu ilkeyi ispatlamaz (@cor:gent-not-provable).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{L}_A(X)$, $\mathsf{PA}(X)$ | $X$ küme değişkenli aritmetik | @sec:gent-pax |
| $(\mathbb{N}, M)$ | $X(n)$'nin $n \in M$ anlamına geldiği doğal sayılar | @sec:gent-pax |
| $\mathrm{Prog}_\sqsubset(X)$, $\mathrm{TI}_\sqsubset(X)$ | $X$, $\sqsubset$ için ilerleyicidir; $\sqsubset$ boyunca sonlu ötesi tümevarım | @sec:gent-pax |
| $\prec_\alpha$ | $\alpha$'nın altındaki kodların sıralaması | @sec:gent-pax |
| $\vdash^{\alpha}_{\rho} \Gamma$ | $\Gamma$'nın, yüksekliği en çok $\alpha$ ve kesme rankı en çok $\rho$ olan bir türetimi vardır | @sec:gent-omega-rule |
| $2_k$ | $k$ tane ikiden oluşan kule; $2_k(\alpha)$'nın tepesinde $\alpha$ vardır | @sec:gent-elimination |
| $\lvert n \rvert$ | $n$'nin bir sıralamadaki yeri | @sec:gent-boundedness |
| $M_\gamma$ | yeri $\gamma$'nın altında olan sayıların kümesi | @sec:gent-boundedness |
| $A'(\xi)$ | $A$'nın Gentzen sıçraması | @sec:gent-jump |
| $h[n]$ | $h$ adının $n$ numaralı parçası | @sec:gent-names |
| $\operatorname{End}(h)$ | $h$ adının son sekuenti | @sec:gent-names |
| $o(h)$ | $h$ adının ordinali | @sec:gent-names |
| $c(h)$ | $h$ adının kesme rankı için bir sınır | @sec:gent-names |
| $\mathsf{I}_C^k(h)$ | $C$'nin $k$ parçası için terslenmeden sonraki ad | @sec:gent-names |
| $\mathsf{R}_C(h_0, h_1)$ | $C$ üzerindeki bir kesmenin indirgenmesinden sonraki ad | @sec:gent-names |
| $\mathsf{E} h$ | kesmelerin bir kez elenmesinden sonraki ad | @sec:gent-names |
