---
title: Özet
source: content/F3-set-theory/10-cumulative-hierarchy/summary.md
source_hash: "b401b46d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Aşamalar $V_0 = \emptyset$, $V_{\alpha + 1} = \mathcal{P}(V_\alpha)$ ve $V_\lambda = \bigcup_{\alpha < \lambda} V_\alpha$ ile tanımlanır (@def:cum-stage). Her aşama geçişkendir ve aşamalar büyür (@prop:cum-stage-transitive). Sonlu aşamaların $0, 1, 2, 4, 16, 65536$ elemanı vardır ve $V_\omega$, kalıtsal sonlu kümelerin sayılabilir kümesidir (@prop:cum-stage-sizes).
- $\operatorname{TC}(x)$ geçişken kapanışı, $x$'i kapsayan en küçük geçişken kümedir (@def:cum-transitive-closure). Bununla temel aksiyomu her kümeyi bir aşamaya yerleştirir (@thm:cum-foundation-hierarchy).
- $x$'in rankı, $x \subseteq V_\alpha$ olan en küçük $\alpha$'dır (@def:cum-rank). Elemanların rankı daha küçüktür, $\operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$ olur ve $\operatorname{rank}(\alpha) = \alpha$ olur (@prop:cum-rank-properties).
- Temel aksiyomu $\in$-tümevarımını (@thm:cum-epsilon-induction) ve $\in$-özyinelemesini verir. Rank ve geçişken kapanış birer $\in$-özyinelemesidir.
- Günlük matematiğin nesneleri düşük aşamalarda yaşar: $\omega \in V_{\omega + 1}$ ve $\mathbb{R} \in V_{\omega + 6}$. $\lambda > \omega$ olan bir limit için $V_\lambda$, değiştirme aksiyom şeması olmayan ZFC'nin bir modelidir. $V_{\omega + \omega}$ ise değiştirme aksiyom şemasını sağlamaz (@prop:cum-zermelo-model).
- Erişilemez kardinal, sayılamaz, düzenli ve güçlü limit olan bir kardinaldir (@def:cum-inaccessible). $\kappa$ erişilemez ise $V_\kappa$ ZFC'nin bir modelidir (@thm:cum-inaccessible-model). Bu yüzden ZFC tutarlıysa, ZFC $\kappa$'nın var olduğunu ispatlayamaz.
- Her sonlu formül listesi, $\alpha$'sı istenildiği kadar büyük olan $V_\alpha$ aşamaları tarafından yansıtılır (@def:cum-reflects, @thm:cum-reflection). Bu yüzden ZFC tutarlıysa, sonlu bir aksiyom kümesine sahip değildir (@cor:cum-not-finite).
- `examples/F3/hfset` programları, kodlanmış kümelerin aşamalarını, rank değerlerini ve geçişken kapanışlarını hesaplar (@alg:cum-stage, @alg:cum-rank, @alg:cum-transitive-closure).
