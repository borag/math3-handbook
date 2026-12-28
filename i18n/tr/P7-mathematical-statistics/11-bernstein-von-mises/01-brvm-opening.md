---
title: İki istatistikçi ve bir para
source: content/P7-mathematical-statistics/11-bernstein-von-mises/01-brvm-opening.md
source_hash: "cba27216"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bilinmeyen tura olasılığı $\theta$ olan bir para, $n$ atışta $\%30$ tura gösteriyor. Ayşe düzgün önseli alır ve sonsal dağılımı $\operatorname{Beta}(0.3n + 1, 0.7n + 1)$ olur (@thm:conj-beta-binomial). Bob, en çok olabilirlik kestiricisinin $N(0.3, 0.21/n)$ normal dağılımını kullanır. Ayşe için $\theta$ rastgeledir, Bob için veri rastgeledir. $n = 100$ için Ayşe'nin $0.025$ ve $0.975$ kantilleri arasındaki aralığı $(0.219, 0.396)$, Bob'un aralığı $(0.210, 0.390)$'dır.

İki dağılımın farkını, @eq:pexp-total-variation içindeki $d_{TV}(P, Q) = \sup_A \lvert P(A) - Q(A) \rvert$ toplam varyasyon uzaklığıyla ölçeriz. Bu, $\lvert p - q \rvert$'nin integralinin yarısıdır.

| $n$ | $10$ | $100$ | $1000$ | $10\,000$ |
| --- | --- | --- | --- | --- |
| düzgün önsel | $0.0843$ | $0.0243$ | $0.0074$ | $0.0023$ |
| önsel $\operatorname{Beta}(20, 5)$ | $0.8890$ | $0.7365$ | $0.3237$ | $0.1071$ |

Birinci satırda veri on katına çıkınca uzaklık yaklaşık $\sqrt{10}$'da birine iner (@fig:brvm-coin). İkinci satır, paranın turayı kayırdığından emin olan Carl'a aittir.

Bu her önsel ve her model için olur mu? Kısım 11.4 bunu ikisi üzerindeki koşullar altında ispatlar ve Kısım 11.5, o zaman Ayşe'nin hangi ifadelerinin Bob için doğru olduğunu söyler.

::: check chk:brvm-opening
1. Ayşe ve Bob $1000$ atıştan sonra $\theta \le 0.25$ olayına birer olasılık veriyor. İki olasılık birbirinden en çok ne kadar uzak olabilir?
2. “$\theta$, $0.95$ olasılıkla $(0.210, 0.390)$ içindedir” cümlesi hangi kişi için $\theta$ hakkında bir ifadedir?
:::
