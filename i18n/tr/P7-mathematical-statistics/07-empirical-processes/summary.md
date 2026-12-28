---
title: Özet
source: content/P7-mathematical-statistics/07-empirical-processes/summary.md
source_hash: "d62d19dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Her $\varepsilon$ için $L_1(P)$'de sonlu sayıda parantez (@thm:dnkc-gc-bracketing) ya da sonlu düzgün örtme sayıları ve integrallenebilir bir zarf (@thm:dnkc-gc-vc) bir düzgün büyük sayılar yasası verir.
- Alt grafiklerin VC boyutu $d$ ise örtme sayıları en çok $(4/\varepsilon)^{7d}$'dir (@prop:dnkc-vc-subgraph).
- Vektörlerin yakınsaması ve asimptotik eş süreklilik, $\ell^\infty(T)$'de zayıf yakınsamayı verir (@thm:dnkc-criterion).
- Düzgün entropi koşulu ve karesi integrallenebilir bir zarf, bir sınıfı Donsker sınıfı yapar (@thm:dnkc-donsker).
- Sürekli bir dağılım için $\sqrt n \, \sup_t \lvert F_n(t) - F(t) \rvert \Rightarrow \sup \lvert B \rvert$ olur ve limitin dağılım fonksiyonu $K$'dir (@thm:dnkc-kolmogorov). Aynı büyüklükteki iki örneklem için dağılım kesindir (@thm:dnkc-two-samples).
- Bir Hadamard türevi, bir limit dağılımını bir dönüşümden geçirir (@thm:dnkc-functional-delta), örneğin kantillere taşır (@thm:dnkc-quantile-process).
- Köşeleri olan bir Lipschitz ölçütü $\sqrt n$ hızını ve normal bir limiti verir (@thm:dnkc-lipschitz). Genel olarak hızı, sürecin küçük yuvarlar üzerindeki büyüklüğü verir (@thm:dnkc-rate). En iyi aralık için hız $n^{1/3}$'tür (@prop:dnkc-cube-root).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lVert z \rVert_{\mathcal{F}}$, $\lVert f \rVert_{Q,2}$ | $\sup_f \lvert z(f) \rvert$, $L_2(Q)$'daki norm | @sec:dnkc-glivenko |
| $N(\mathcal{F}, L_2(Q), \varepsilon)$, $N_{[\,]}(\mathcal{F}, L_1(P), \varepsilon)$ | örtme ve parantezleme sayısı | @sec:dnkc-glivenko |
| $\ell^\infty(T)$, $E^*$, $P^*$ | sınırlı fonksiyonlar, dış beklenen değer ve dış olasılık | @sec:dnkc-weak |
| $G_P$ | $P$-köprüsü, kovaryansı $P f g - P f \, P g$ olan bir Gauss süreci | @sec:dnkc-donsker |
| $J(a)$ | $a$'ya kadar entropi integrali | @sec:dnkc-donsker |
| $K(x)$ | bir $B$ Brown köprüsü için $P(\sup \lvert B \rvert \le x)$ | @sec:dnkc-kolmogorov |
| $\varphi_\theta'$ | Hadamard türevi | @sec:dnkc-functional-delta |
