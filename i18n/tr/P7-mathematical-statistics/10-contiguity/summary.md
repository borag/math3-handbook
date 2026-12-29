---
title: Özet
source: content/P7-mathematical-statistics/10-contiguity/summary.md
source_hash: "633cffa2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $P_n(A_n) \to 0$ olması $Q_n(A_n) \to 0$ olmasını gerektiriyorsa $Q_n$, $P_n$'ye bitişiktir (@def:cgla-contiguous). Yakın dağılımlardan gelen örneklemlerin birbirinden ayrılıp ayrılmadığını $n H^2$ sayısı belirler (@prop:cgla-products).
- Le Cam'ın birinci lemması: bitişiklik, ancak ve ancak $dQ_n/dP_n$'nin $P_n$ altındaki her limit dağılımının ortalaması $1$ ise sağlanır (@thm:cgla-first-lemma). Logaritmanın bir $N(\mu, \sigma^2)$ limiti için bu, $\mu = -\frac12 \sigma^2$ demektir (@cor:cgla-log-normal).
- Le Cam'ın üçüncü lemması, $Q_n$ altındaki limit dağılımını $P_n$ altındaki ortak limit dağılımından verir (@thm:cgla-third-lemma). Normal durumda ortalama, oranın logaritmasıyla kovaryans kadar kayar (@cor:cgla-shift).
- $\sqrt{p_\theta}$'nın $L^2$'deki bir türevi yerel asimptotik normalliği verir (@thm:cgla-lan).
- Bir testin eğimi, hipotezin yakınındaki gücünü (@thm:cgla-slope) ve örneklem büyüklüğünü (@lem:cgla-sample-sizes) verir. Bu, işaret testinin ve Wilcoxon testlerinin etkinliklerini verir (@thm:cgla-wilcoxon).
- Ki-kare istatistiklerinin merkezî olmayan bir limit dağılımı vardır (@prop:cgla-noncentral).
- Bir istatistiğin bütün yerel alternatifler altındaki limit dağılımları, $N(h, I^{-1})$'den tek bir gözlem için tek bir rastgeleleştirilmiş kuralın dağılımlarıdır (@thm:cgla-representation).
- Tek yönlü bir hipotez için, $\theta_0$ yakınında $\alpha$ düzeyini koruyan hiçbir testin limit gücü tek yönlü Wald testininkinden büyük değildir (@thm:cgla-power-bound).
- Bir düzgün dağılımın ucunda hız $n$'dir ve limit deneyi üsteldir (@prop:cgla-uniform).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $z_\alpha$ | $\Phi^{-1}(1 - \alpha)$ | @sec:cgla-opening |
| $s_{\theta_0}$ | karesel ortalamada türev | @sec:cgla-dqm |
| $\Delta_n$ | $n^{-1/2} \sum_i s(X_i)$ | @sec:cgla-lan |
| $L_h$ | $\theta_0 + h/\sqrt n$ altındaki limit dağılımı | @sec:cgla-representation |
| $\kappa(x, \cdot)$ | rastgeleleştirilmiş bir kuralın çekirdeği | @sec:cgla-representation |
