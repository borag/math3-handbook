---
title: "Bonnet-Myers teoremi"
source: content/G8-riemannian-geometry/07-second-variation/06-svar-bonnet-myers.md
source_hash: "a75eae19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çap

Bağlantılı bir $M$'nin *çapı* $\operatorname{diam} M = \sup_{p, q} d(p, q)$'dur.

::: theorem thm:svar-bonnet-myers (Bonnet ve Myers)
$M$, boyutu $n \ge 2$ olan tam ve bağlantılı bir Riemann manifoldu olsun ve $k > 0$ şu koşulu sağlayan bir sayı olsun:
$$ \operatorname{Ric}(v, v) \ge (n - 1) k \, |v|^2 \qquad \text{şu vektörlerin her biri için: } v \in TM . $$ {#eq:svar-ric-bound}
O zaman $M$ kompakttır ve $\operatorname{diam} M \le \dfrac{\pi}{\sqrt{k}}$'dir.
:::

Bu, **Bonnet-Myers teoremi**dir (Bonnet-Myers theorem).

::: proof
*Plan: bir en kısa jeodeziği $n - 1$ ortogonal yönde itin. İkinci varyasyonların toplamı Ricci eğriliğini içerir.*

$L = d(p, q) > 0$ olan $p, q \in M$ alın. @thm:hori-hopf-rinow gereğince $p$'den $q$'ya giden ve bir en kısa eğri olan birim hızlı bir $\gamma \colon [0, L] \to M$ jeodeziği vardır. $E_2, \dots, E_n$, $\gamma$ boyunca, her $t$ için $\gamma'(t)^\perp$'nin bir ortonormal tabanını oluşturan paralel alanlar olsun. $V_i(t) = \sin\frac{\pi t}{L} E_i(t)$ alanları iki uçta da $0$'dır (@fig:svar-field). @eq:rcur-averages gereğince $\sum_i K(E_i, \gamma') = \operatorname{Ric}(\gamma', \gamma')$'dür. Dolayısıyla
$$ \begin{aligned} \sum_{i=2}^{n} I(V_i, V_i) &= \int_0^L \Big( (n - 1) \frac{\pi^2}{L^2} \cos^2\frac{\pi t}{L} - \operatorname{Ric}(\gamma', \gamma') \sin^2\frac{\pi t}{L} \Big) dt \\ &\le (n - 1) \frac{L}{2} \Big( \frac{\pi^2}{L^2} - k \Big) . \end{aligned} $$ {#eq:svar-myers-sum}
$\gamma$ en kısa olduğundan @cor:svar-minimum gereğince her $I(V_i, V_i) \ge 0$'dır. Dolayısıyla $\frac{\pi^2}{L^2} \ge k$, yani $L \le \frac{\pi}{\sqrt{k}}$'dir. Bu, bütün $p$ ve $q$'lar için geçerlidir. Demek ki $M$ sınırlıdır ve @thm:hori-hopf-rinow gereğince kompakttır.
:::

::: figure fig:svar-field {fig=g8-svar-field width=0.95}
Uzunluğu $L$ olan bir jeodezik boyunca, bir $E$ paralel birim alanı için $V = \sin\frac{\pi t}{L} E(t)$ alanı. Kesikli çizgi, küçük bir $s$ için $\exp(sV)$ eğrisidir.
:::

Sınır, $M$'nin tamamı için aynı pozitif sayı olmalıdır: $\operatorname{Ric} > 0$ koşulu yetmez (@sec:svar-sharp). İspat, sınırı yalnızca en kısa jeodezikler boyunca kullanır (@exr:svar-myers-ricci).

## Temel grup

::: corollary cor:svar-finite-group (Sonlu temel grup)
@thm:svar-bonnet-myers teoreminin varsayımları altında $\pi_1(M)$ temel grubu sonludur.
:::

::: proof
$\pi \colon \tilde{M} \to M$, $\pi$'yi bir yerel izometri yapan metrikle (@prop:rmet-covering-metric) evrensel örtü (@thm:covr-universal) olsun. @cor:hori-covering-complete gereğince $\tilde{M}$ tamdır. Bir yerel izometri $\operatorname{Ric}$'i korur, dolayısıyla $\tilde{M}$, @eq:svar-ric-bound koşulunu sağlar. Teorem gereğince $\tilde{M}$ kompakttır. $\pi$'nin bir nokta üzerindeki lifi $\tilde{M}$'de kapalı ve ayrıktır, dolayısıyla sonludur. @thm:covr-deck-group gereğince $\pi_1(M)$ güverte dönüşümleri grubuna izomorftur ve böyle bir dönüşümü, lifin tek bir noktasının görüntüsü belirler. Demek ki $\pi_1(M)$ sonludur.
:::

::: corollary cor:svar-betti (Birinci Betti sayısı)
$M$, boyutu $n \ge 2$ olan, bütün $v \ne 0$ için $\operatorname{Ric}(v, v) > 0$ olan kompakt ve bağlantılı bir Riemann manifoldu olsun. O zaman $\pi_1(M)$ sonludur ve $b_1(M) = 0$'dır.
:::

::: proof
$TM$'nin birim vektörleri kompakt bir küme oluşturur. Dolayısıyla $\operatorname{Ric}$'in onun üzerinde pozitif bir minimumu vardır; buna $(n - 1)k$ diyelim. @cor:svar-finite-group gereğince $\pi_1(M)$ sonludur. Sonlu bir gruptan $\mathbb{R}$'ye bir homomorfizma $0$'dır. Dolayısıyla @prop:coh-h1-hom gereğince $H^1(M; \mathbb{R}) \cong \operatorname{Hom}(\pi_1(M), \mathbb{R}) = 0$'dır ve @thm:drc-de-rham gereğince bu grup birinci de Rham kohomoloji grubudur.
:::

::: example ex:svar-no-metric (Ricci eğriliği pozitif olan bir metriği bulunmayan manifoldlar)
$\pi_1(S^1 \times S^{n-1})$, $n \ge 2$, ve $\pi_1(T^n) = \mathbb{Z}^n$ grupları sonsuzdur (@prop:fgrp-product). Demek ki bu kompakt manifoldların $\operatorname{Ric} > 0$ olan bir metriği yoktur. Herhangi bir kompakt ve bağlantılı $N$ ile $S^1 \times N$ için de aynısı geçerlidir. Bir yüzey için $\operatorname{Ric} = Kg$'dir. Demek ki $K > 0$ olan kompakt ve bağlantılı bir yüzeyin temel grubu sonludur ve yüzeylerin listesi gereğince (G5'in ispatsız ifade ettiği @thm:cw-rado; ayrıca @thm:cw-classification ve @prop:cw-surface-groups) bu yüzey $S^2$ ya da $\mathbb{R}P^2$'dir.
:::

Bölüm 12, $b_1(M) = 0$ olduğunu diferansiyel formlarla ispatlar ve $\operatorname{Ric} \ge 0$ durumunu da ele alır.

::: check chk:svar-bonnet-myers
1. Boyutu $4$ olan tam ve bağlantılı bir manifoldda birim vektörler üzerinde $\operatorname{Ric} \ge 12$'dir. Çapı için bir üst sınır verin.
2. $n \ge 2$'ye neden ihtiyacımız var?
3. $S^2 \times \mathbb{R}$ için $\operatorname{Ric} \ge 0$'dır ve bu manifold kompakt değildir. Hangi varsayım sağlanmaz?
:::
