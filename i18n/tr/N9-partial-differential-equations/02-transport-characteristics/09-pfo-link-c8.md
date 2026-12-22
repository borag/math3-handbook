---
title: "Bağlantı: Faz uzayında hacim"
source: content/N9-partial-differential-equations/02-transport-characteristics/09-pfo-link-c8.md
source_hash: "f8972deb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Faz uzayında hacim {#sec:pfo-c8-link link=C8}

Bu isteğe bağlı kısım, bölümü C8 Klasik Mekanik'e bağlar. Kitabın geri kalanı ona bağlı değildir.

$H(q, p)$, $\mathbb{R}^n \times \mathbb{R}^n$ üzerinde $C^3$ sınıfından bir fonksiyon, konumları $q$ ve momentumları $p$ olan bir mekanik sistemin enerjisi olsun. Hamilton denklemleri şunlardır:
$$ q_i' = \frac{\partial H}{\partial p_i} , \qquad p_i' = -\frac{\partial H}{\partial q_i} \qquad (1 \le i \le n) . $$
Bunlar, faz uzayı denen, bütün $(q, p)$ ikililerinin $\mathbb{R}^{2n}$ uzayı üzerindeki $b = (H_p, -H_q)$ alanının akışının denklemleridir. $b$ alanı $C^2$ sınıfındandır ve ikinci türevlerin simetrisi (@thm:schwarz) gereğince şu elde edilir:
$$ \operatorname{div} b = \sum_{i=1}^n \Big( \frac{\partial^2 H}{\partial q_i \partial p_i} - \frac{\partial^2 H}{\partial p_i \partial q_i} \Big) = 0 . $$
Bütün çözümlerin her zaman için var olduğunu varsayın. O zaman @eq:pfo-jacobian gereğince $J_t = 1$'dir ve $\rho_0 = 1$ ile @prop:pfo-continuity, akışın faz uzayının her ölçülebilir kümesinin hacmini koruduğunu söyler. Bu, mekaniğin Liouville teoremidir.

Şimdi sistemin, başlangıç durumları $C^1$ sınıfından bir $\rho_0(q, p)$ yoğunluğuyla dağılmış birçok kopyasını alın. $t$ anındaki yoğunluk şunu çözer:
$$ \rho_t + H_p \cdot \nabla_q \rho - H_q \cdot \nabla_p \rho = 0 , $$ {#eq:pfo-liouville}
$\operatorname{div} b = 0$ olduğundan bu, hem süreklilik denklemi hem de taşıma denklemidir. Demek ki yoğunluk her yol boyunca sabittir: bir kopyayla birlikte hareket eden bir gözlemci, ötekilerin yoğunluğunu hep aynı görür.

$H = \frac12 (p^2 + q^2)$ osilatörü için akış düzlemin dönmesidir ve kümeler biçimlerini korur. $H = \frac12 p^2 - \cos q$ sarkacı için açısal hız, @ex:pfo-shear örneğindeki kaymada olduğu gibi, enerjiye bağlıdır. Başlangıç durumlarından oluşan küçük bir disk, alanı her zaman aynı kalan uzun ve ince bir spiral hâlinde uzar. C8 böyle sistemleri inceler. Onun Hamilton mekaniği bölümü Liouville teoremini ispatlar ve sonuçlarını çıkarır.
