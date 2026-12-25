---
title: "Bağlantı: dolanım sayıları"
source: content/G5-algebraic-topology/02-fundamental-group/07-fgrp-link-n2.md
source_hash: "b62d95a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N2, kapalı bir eğrinin bir noktanın etrafında kaç kez döndüğünü eğrisel integralle sayar. N5 ve N10, bir eğrinin ya da bir çember dönüşümünün turlarını kendi yollarıyla sayar. Bu kısım, bütün bu sayıların @sec:fgrp-circle kısmındaki derece olduğunu gösterir. Sonraki bölümler bu kısma bağlı değildir.

## Derece dolanım sayısıdır {#sec:fgrp-link-winding link=N2,N5,N10}

N2, kapalı ve parçalı pürüzsüz bir $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^2$ eğrisinin, izi üzerinde olmayan bir $\mathbf{p}$ noktası etrafındaki $w(\boldsymbol{\gamma}, \mathbf{p})$ dolanım sayısını, açı alanının eğrisel integralinin $1/2\pi$ katı olarak tanımlar (@def:winding-number, @eq:li-winding). $\hat{\gamma}(s) = \boldsymbol{\gamma}(a + s(b - a)) - \mathbf{p}$ olsun; bu, $\mathbb{R}^2 \setminus \{ 0 \}$'da bir ilmektir.

::: proposition prop:fgrp-winding-degree (Dolanım sayısı ve derece) {lean="none: the statement uses the winding number of a loop in the plane around a point, which Mathlib does not have"}
$w(\boldsymbol{\gamma}, \mathbf{p}) = \deg \hat{\gamma}$ olur; sağ taraf, $\hat{\gamma}$'nın $0$ etrafındaki derecesidir.
:::

::: proof
@thm:winding-integer ispatı, $r(t) > 0$ olmak üzere $\boldsymbol{\gamma}(t) - \mathbf{p} = r(t)(\cos\theta(t), \sin\theta(t))$ ve $\theta(b) - \theta(a) = 2\pi \, w(\boldsymbol{\gamma}, \mathbf{p})$ koşullarını sağlayan sürekli bir $\theta \colon [a, b] \to \mathbb{R}$ kurar. Demek ki $s \mapsto \theta(a + s(b - a)) / 2\pi$, @sec:fgrp-circle anlamında $\hat{\gamma} / |\hat{\gamma}|$ ilmeğinin bir yükseltmesidir. @def:fgrp-loop-degree gereğince derecesi $(\theta(b) - \theta(a)) / 2\pi = w(\boldsymbol{\gamma}, \mathbf{p})$'dir.
:::

Demek ki derece, dolanım sayısını, eğrisel integralin anlamının olmadığı sürekli kapalı eğrilere genişletir. $w$'nin davranışını da açıklar. $\mathbf{p}$'yi, izden geçmeyen bir $\mathbf{q}(t)$ yolu boyunca hareket ettirin. $\mathbf{p}$ yerine $\mathbf{q}(t)$ konarak elde edilen $\hat{\gamma}$ ilmekleri, $\mathbb{R}^2 \setminus \{ 0 \}$'da ilmekler üzerinden bir homotopi oluşturur. Bu yüzden dereceleri @lem:fgrp-degree-homotopy gereğince aynıdır. Böylece $w(\boldsymbol{\gamma}, \cdot)$, izin tümleyeninin her yol bileşeninde sabittir. @fig:li-winding-number içindeki limaçon için $2$, $1$ ve $0$ değerlerini alır.

N5 sıfırları @def:cint-index tanımındaki $n(\gamma, a) = \frac{1}{2\pi i} \oint_\gamma dz / (z - a)$ indisiyle sayar. $a = 0$ için $z = x + i y$ yazın. O zaman $dz / z = (x \, dx + y \, dy) / (x^2 + y^2) + i (-y \, dx + x \, dy) / (x^2 + y^2)$ olur. Gerçek kısım $\log |z|$'nin gradyanıdır, bu yüzden kapalı bir eğri boyunca integrali $0$'dır; sanal kısım ise açı alanıdır. Demek ki $n(\gamma, 0) = w(\gamma, 0)$ olur. O zaman argüman ilkesi (@thm:argp-argument-principle), @eq:argp-winding biçiminde, $f$'nin $\gamma$ içindeki sıfırlarının sayısından kutuplarının sayısı çıkarılınca $f \circ \gamma$ ilmeğinin $0$ etrafındaki derecesinin elde edildiğini söyler. @cor:fgrp-algebra ispatı bu sayımı bir polinom ve büyük bir çember için, integraller yerine homotopilerle kullanmıştı.

N10 çemberi $\mathbb{S} = \mathbb{R}/\mathbb{Z}$ olarak yazar ve bir $f$ çember dönüşümünün $d$ derecesini, $F(x + 1) = F(x) + d$ olan bir $F$ yükseltmesiyle tanımlar (@def:orb-degree). N10'daki, $p$'nin indüklediği $\mathbb{S} \cong S^1$ homeomorfizması altında $F$'nin $I$'ya kısıtlaması, $s \mapsto f(p(s))$ ilmeğinin bir yükseltmesidir. Demek ki N10'daki derece $F(1) - F(0)$'dır, yani bu ilmeğin derecesidir.

::: example ex:fgrp-cubic (Üçüncü dereceden bir polinomun sıfırlarını saymak)
$g(z) = z^3 + \frac12 z$ ve $\gamma_r(s) = r e^{2\pi i s}$ olsun. $|z| = \frac12$ çemberi üzerinde $|z^3| = \frac18 < \frac14 = |\frac12 z|$ olur. Demek ki $t \in I$ için $g_t(z) = t z^3 + \frac12 z$'nin çember üzerinde sıfırı yoktur ve @cor:fgrp-algebra ispatındaki gibi $\deg(g \circ \gamma_{1/2}) = \deg(\frac12 \gamma_{1/2}) = 1$ olur. $|z| = 1$ çemberi üzerinde $|\frac12 z| = \frac12 < 1 = |z^3|$ olur ve $z^3 + \frac{t}{2} z$ homotopisi $\deg(g \circ \gamma_1) = \deg \omega_3 = 3$ verir. Argüman ilkesi gereğince $g$'nin, katlılıklarıyla sayıldığında, $|z| < \frac12$ diskinde bir sıfırı ve $|z| < 1$ içinde üç sıfırı vardır. Bu, $1 / \sqrt{2} \approx 0.707$ olmak üzere $0$ ve $\pm i / \sqrt{2}$ sıfırlarıyla uyumludur. İki terimin karşılaştırılması Rouché teoreminin (@thm:argp-rouche) düşüncesidir. `TestCubicImage` testi her görüntü eğrisinin $64$ noktasını bir çokgen ilmek olarak alır ve iki algoritma da $1$ ve $3$ derecelerini verir.
:::

::: check chk:fgrp-link-n2
1. $\boldsymbol{\gamma}$ birim çemberin çevresinde iki kez dolansın. $w(\boldsymbol{\gamma}, (\tfrac12, 0))$ ve $w(\boldsymbol{\gamma}, (2, 0))$ kaçtır?
2. $f(z) = z^3$ ve $\gamma$ birim çember olsun. $f \circ \gamma$'nın derecesi kaçtır ve argüman ilkesi ne söyler?
:::
