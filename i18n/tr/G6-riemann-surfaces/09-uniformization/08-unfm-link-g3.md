---
title: "Bağlantı: Gauss-Bonnet"
source: content/G6-riemann-surfaces/09-uniformization/08-unfm-link-g3.md
source_hash: "75ab878e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım G3'ün okurları içindir. Cildin geri kalanı onu kullanmaz.

## Eğriliğin işareti {#sec:unfm-link-g3-gauss-bonnet link=G3}

G3, bir Riemann metriği olan yüzeylerde eğriliği ölçer. $\lambda^2 (dx^2 + dy^2)$ metriğinin Gauss eğriliği @eq:unfm-curvature ile verilir. Bu, @thm:egr-isothermal teoreminin formülüdür; orada $\lambda$, bizim $\lambda$'mızın karesinin yerini tutar. $m_H$ ile $H$ yarı düzlemi, @def:ccs-hyperbolic-plane tanımının hiperbolik düzlemidir ve @prop:unfm-hyperbolic-metric içindeki $-1$ eğriliği @thm:ccs-hyperbolic-curvature içindekidir.

$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi olsun ve $m$, $X$ üzerinde sabit $K$ eğrilikli ve $A > 0$ alanlı bir konform metrik olsun. G3, global Gauss-Bonnet teoremini (@thm:ggb-gauss-bonnet) $\mathbb{R}^3$'teki kompakt yönlendirilmiş yüzeyler için ifade eder. Kısım 1.9'da söylediğimiz gibi, aynı formül soyut bir kompakt yönlendirilmiş yüzey üzerindeki bir metrik için de geçerlidir. $m$ için şunu verir:
$$ K A = \int_X K \, dA = 2 \pi \chi(X) = 2 \pi (2 - 2g) . $$ {#eq:unfm-gauss-bonnet}
Demek ki $K$'nin işareti $\chi(X)$'in işaretidir: küre için pozitif, simitler için $0$ ve $g \geq 2$ için negatif. Bu, @thm:unfm-curvature-metric ve @prop:unfm-list ile uyuşur. $K = -1$ için $A = 2 \pi (2g - 2)$ elde ederiz. Demek ki hiperbolik metriğin alanı, grup için bir çokgenimiz olmadan önce bilinir. $y^2 = x^5 - 1$ için $4 \pi$, Klein kuartiği için $8 \pi$'dir.

Kompakt olmayan bir yüzey için @eq:unfm-gauss-bonnet bozulabilir. Diskte $\chi = 1$ ve eğrilik $-1$'dir, düzlemde $\chi = 1$ ve eğrilik $0$'dır. Alanları sonsuzdur.
