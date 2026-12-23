---
title: "Bochner sıfırlanma teoremi"
source: content/G8-riemannian-geometry/12-bochner-method/04-boch-bochner.md
source_hash: "95079f17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

::: theorem thm:boch-bochner (Bochner)
$M$, boyutu $n$ olan, $\operatorname{Ric} \ge 0$ olan, yani bütün $v$'ler için $\operatorname{Ric}(v, v) \ge 0$ olan kompakt ve bağlantılı bir Riemann manifoldu olsun.

1. Her harmonik $1$-form paraleldir. Dolayısıyla $\dim \mathcal{H}^1(M) \le n$ ve $b_1(M) \le n$'dir.
2. $M$'nin bir noktasında bütün $v \ne 0$'lar için $\operatorname{Ric}(v, v) > 0$ ise $\mathcal{H}^1(M) = 0$ ve $b_1(M) = 0$'dır.
3. $b_1(M) = n$, ancak ve ancak $M$ bir düz simide izometrikse geçerlidir.
:::

Madde 2, **Bochner sıfırlanma teoremi**dir (Bochner's vanishing theorem). $\mathcal{H}^1$ üzerine ifadeler eksiksiz olarak ispatlanır. $b_1$ üzerine olanlar $b_1 = \dim \mathcal{H}^1$ eşitliğini, dolayısıyla @thm:boch-hodge teoreminin ispatsız ifade edilen kısmını kullanır.

::: proof
1. $\omega$ harmonik olsun. @eq:boch-formula eşitliğinin integralini alın. Sol taraf $0$ verir, dolayısıyla
$$ \int_M |\nabla\omega|^2 \, dV_g + \int_M \operatorname{Ric}(\omega^\sharp, \omega^\sharp) \, dV_g = 0 . $$ {#eq:boch-integral}
İki integrant da $\ge 0$'dır, dolayısıyla ikisi de $0$'dır ve $\nabla\omega = 0$'dır. Bağlantılı bir $M$ üzerinde paralel bir form, tek bir noktadaki değerinden bilinir. Demek ki $\omega \mapsto \omega_p$, $\mathcal{H}^1(M)$ üzerinde birebirdir ve $\dim \mathcal{H}^1(M) \le \dim T_p^*M = n$'dir.

2. $p$ o nokta olsun. İkinci integrant $p$'de $0$'dır, dolayısıyla $\omega^\sharp_p = 0$'dır. Paralel bir formun uzunluğu sabittir. Demek ki $\omega = 0$'dır.

3. Bir düz simit üzerinde $b_1 = n$'dir (@ex:boch-torus). Tersine $b_1(M) = n$ olsun. O zaman $n$ tane bağımsız paralel $1$-form vardır. Bunlar her noktada bağımsızdır. Sabit katsayılı bir değişimden sonra bir noktada, dolayısıyla her yerde ortonormaldirler. Demek ki $\omega_i$ formları ve $\omega_i^\sharp$ alanları paralel ortonormal çatılardır ve $R = 0$'dır. $n = 1$ için manifold bir çemberdir. $n \ge 2$ için $k = 0$ olan bir uzay formudur ve @thm:scc-killing-hopf gereğince yerel izometri olan bir $F \colon \mathbb{R}^n \to M$ örtüsü vardır ve $M$, $\mathbb{R}^n/\Gamma$'ya izometriktir. $F^*\omega_i$ formları $\mathbb{R}^n$ üzerinde paraleldir, dolayısıyla katsayıları sabittir. $\gamma(x) = Ax + b$ olan $\gamma \in \Gamma$ için $F \circ \gamma = F$'dir ve dolayısıyla
$$ F^*\omega_i = \gamma^*F^*\omega_i = (F^*\omega_i) \circ A . $$ {#eq:boch-deck}
$n$ tane $F^*\omega_i$ formu bir taban olduğundan $A = 1$'dir. Demek ki $\Gamma$ ötelemelerden oluşur. @thm:scc-bieberbach gereğince bir kafestir ve $M$ bir düz simittir.
:::

Bunu Kısım 7.6 ile karşılaştırın. Her yerde $\operatorname{Ric} > 0$ ise @cor:svar-finite-group daha fazlasını verir: $\pi_1(M)$ sonludur ve $b_1 = 0$, Hodge teoremi olmadan çıkar. Yeni durumlar, $\operatorname{Ric} \ge 0$ ve yalnızca tek bir noktada $\operatorname{Ric} > 0$ durumlarıdır. Orada düzgün bir $k > 0$ sınırı yoktur. @fig:boch-bochner sekiz durumu gösterir.

::: figure fig:boch-bochner {fig=g8-boch-bochner width=1.0}
Sekiz kompakt manifoldun birinci Betti sayısı ve iyi bilinen bir metrikte $\operatorname{Ric}$'in işareti. Sütunlar, geçerli olduğu yerde, @thm:boch-bochner teoreminin $n$ sınırını gösterir. $K$ Klein şişesi, $HW$ Hantzsche-Wendt manifoldu, $\Sigma_2$ cinsi $2$ olan yüzey ve $N$, @ex:boch-nil örneğindeki nilmanifolddur. $dx$, $dy$ ve $\theta$ ortonormal alınırsa $N$ üzerinde $\operatorname{Ric}$'in özdeğerleri $-\frac12$, $-\frac12$ ve $\frac12$'dir.
:::

::: example ex:boch-list (Sekiz manifold)
- $S^3$ ve $\mathbb{R}P^2$ için $\operatorname{Ric} > 0$ ve $b_1 = 0$'dır.
- $S^1 \times S^2$ için $\operatorname{Ric} \ge 0$ ve $b_1 = 1$'dir. Çemberin $d\theta$ formu paraleldir. $\operatorname{Ric}$, madde 2'nin gerektirdiği gibi, her noktada onun yönünde $0$'dır.
- Kompakt düz manifoldlar için $0 \le b_1 \le n$'dir: $T^2$ için $2$, Klein şişesi için $1$ (@exr:drc-klein), Hantzsche-Wendt manifoldu için $0$'dır (@prop:scc-hantzsche-wendt). Demek ki $b_1 = 0$, bir yerde $\operatorname{Ric} > 0$ olmasını gerektirmez.
- $K = -1$ olan $\Sigma_2$ için $b_1 = 4 > 2$'dir (@ex:drc-genus). @thm:boch-bochner gereğince $\operatorname{Ric} \ge 0$ olan hiçbir metriği yoktur.
:::

## Paralel formları gerektiren bir manifold

Bazen $b_1 \le n$ doğrudur, ama yine de $\operatorname{Ric} \ge 0$ olan hiçbir metrik yoktur.

::: example ex:boch-nil (Bir nilmanifold)
$N = \Gamma \backslash \mathbb{R}^3$ olsun; burada $\mathbb{R}^3$'ün çarpımı, Heisenberg grubunun $(x, y, z)(x', y', z') = (x + x', y + y', z + z' + xy')$ çarpımıdır ve $\Gamma = \mathbb{Z}^3$'tür. $[0, 1]^3$ küpü her yörüngeyle kesişir, dolayısıyla $N$ kompakttır. Sol değişmez $dx$, $dy$ ve $\theta = dz - x \, dy$ formları $N$ üzerinde tanımlıdır ve $dx \wedge dy \wedge \theta$'nın sıfırı yoktur. Demek ki $N$ yönlendirilebilirdir.

*$b_1(N) = 2$.* $\pi_1(N) = \Gamma$ grubunu, $ab = bac$ ve $c$ merkezde olmak üzere, üç birim vektör $a, b, c$ üretir. Bir $\Gamma \to \mathbb{R}$ homomorfizması $c$ komütatörü üzerinde $0$'dır, $a$ ve $b$ üzerindeki değerleri ise serbesttir. @prop:coh-h1-hom ve @thm:drc-de-rham gereğince $b_1(N) = 2$'dir.

*$\operatorname{Ric} \ge 0$ olan hiçbir metrik yoktur.* $N$'nin böyle bir metriği olduğunu varsayalım. @thm:boch-hodge gereğince iki bağımsız harmonik $\alpha$ ve $\beta$ $1$-formu vardır. @thm:boch-bochner gereğince bunlar paraleldir, dolayısıyla her noktada bağımsızdır. Hacim formu paralel olduğundan yönlendirilmiş bir manifoldun yıldızı $\nabla$ ile değişmelidir. Demek ki $\star(\alpha \wedge \beta)$ paralel bir $1$-formdur ve harmoniktir. $0$ değildir ve $\alpha$ ile $\beta$'ya ortogonaldir. Demek ki $b_1(N) \ge 3$'tür; bu bir çelişkidir.
:::

Aynı akıl yürütme, boyutu $3$ olan kompakt, bağlantılı ve yönlendirilebilir her $M$ için işler: $\operatorname{Ric} \ge 0$ ise $b_1$ sayısı $0$, $1$ ya da $3$'tür. Burada formların paralel olması önemlidir.

::: check chk:boch-bochner
1. $T^3$'ün, $\operatorname{Ric} \ge 0$ olan ve düz olmayan bir metriği var mıdır?
2. $S^1 \times S^2$'nin iki kopyasının bağlantılı toplamı için $b_1 = 2$'dir ve bu manifold yönlendirilebilirdir. $\operatorname{Ric} \ge 0$ olan bir metriği var mıdır?
3. Madde 1, $M = \mathbb{R}^2$ için nerede bozulur?
:::
