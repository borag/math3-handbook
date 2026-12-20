---
title: König teoreminin sonuçları
source: content/F3-set-theory/08-cofinality-konig/04-cof-konig-corollaries.md
source_hash: "e9b7e790"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tekil bir kardinal, kendi büyüklüğünden daha az sayıda parçanın birleşimidir ve her parça bütünden küçüktür. König teoremi bunu kuvvetler için bir eşitsizliğe dönüştürür. @fig:cof-konig-pieces, $\aleph_\omega$ kardinalinin parçalarını gösteriyor.

::: figure fig:cof-konig-pieces {fig=f3-cof-konig-pieces width=0.75}
$\aleph_\omega$ kardinali, $n < \omega$ için $A_n = \omega_n$ parçalarının birleşimi olarak. $\omega$ tane parça vardır ve her parçanın büyüklüğü $\aleph_n < \aleph_\omega$ olur. Genişlikler yalnızca parçaların sırasını gösterir, büyüklüklerini göstermez.
:::

::: theorem thm:cof-power-cof (Bir kardinal, üssü kofinalitesi olan kuvvetinden küçüktür)
Her sonsuz $\kappa$ kardinali için $\kappa < \kappa^{\operatorname{cf} \kappa}$.
:::

::: proof
$\theta = \operatorname{cf} \kappa$ olsun ve $f : \theta \to \kappa$ kofinal olsun. $\kappa$ ordinali bir limittir, bu yüzden her $\beta < \kappa$ bir $f(\xi)$'nin altında kalır ve $\kappa = \bigcup_{\xi < \theta} f(\xi)$ olur. Her $\beta < \kappa$ elemanını $(\xi, \beta)$ ikilisine gönderin. Burada $\xi$, $\beta < f(\xi)$ olan en küçük indistir. Bu, $\kappa$'dan $f(\xi)$ kümelerinin ayrık birleşimine bire bir bir dönüşümdür. Böylece
$$\kappa \le \sum_{\xi < \theta} |f(\xi)| < \prod_{\xi < \theta} \kappa = \kappa^\theta.$$
Kesin eşitsizlik König teoremidir, çünkü her $\xi$ için $|f(\xi)| < \kappa$ olur.
:::

::: lean thm:cof-power-cof
:::

Düzenli bir $\kappa$ için teorem $\kappa < \kappa^\kappa = 2^\kappa$ der ve bu Cantor teoremidir. Tekil bir $\kappa$ için ise yenidir: örneğin $\aleph_\omega < \aleph_\omega^{\aleph_0}$.

::: corollary cor:cof-cof-power (Bir kuvvetin kofinalitesi)
$\kappa$ sonsuz bir kardinal olsun ve $\lambda \ge 2$ olsun. O zaman $\operatorname{cf} \lambda^\kappa > \kappa$ olur. Özel olarak $\operatorname{cf} 2^\kappa > \kappa$.
:::

::: proof
$\mu = \lambda^\kappa$ olsun. O zaman $\mu \ge 2^\kappa > \kappa$ olur, yani $\mu$ sonsuzdur. $\operatorname{cf} \mu \le \kappa$ olduğunu varsayın. O zaman @thm:cof-power-cof, @prop:crd-power-laws ve @thm:crd-hessenberg şunu verir:
$$\mu < \mu^{\operatorname{cf} \mu} \le \mu^\kappa = (\lambda^\kappa)^\kappa = \lambda^{\kappa \cdot \kappa} = \lambda^\kappa = \mu.$$
Bu yanlıştır, bu yüzden $\operatorname{cf} \mu > \kappa$ olur.
:::

::: lean cor:cof-cof-power
:::

::: corollary cor:cof-continuum-not-aleph-omega (Süreklilik alef omega değildir)
$2^{\aleph_0} \ne \aleph_\omega$.
:::

::: proof
@cor:cof-cof-power gereğince $\operatorname{cf} 2^{\aleph_0} > \aleph_0$ olur. @prop:cof-aleph-omega gereğince $\operatorname{cf} \aleph_\omega = \aleph_0$ olur.
:::

::: lean cor:cof-continuum-not-aleph-omega
:::

Aynı ispat, $2^{\aleph_0}$ sayısının kofinalitesi $\omega$ olan hiçbir $\alpha$ limiti için $\aleph_\alpha$ olmadığını gösterir. $\omega \cdot 2$ ve $\omega^2$ bunun örnekleridir (@exr:cof-continuum-values). Cantor teoremi $\aleph_0$'ı eler. Kısım 8.5, ZFC'nin başka hiçbir alefi elemediğini söyler.

::: check chk:cof-corollaries
1. $2^{\aleph_1} \ne \aleph_{\omega_1}$ olduğunu gösterin.
2. König teoremi $2^{\aleph_0} = \aleph_{\omega_1}$ eşitliğini eler mi?
3. $\aleph_\omega < \aleph_\omega^{\aleph_0}$ eşitsizliğini hangi sonuç verir?
:::
