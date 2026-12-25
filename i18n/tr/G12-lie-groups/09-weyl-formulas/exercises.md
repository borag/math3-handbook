---
title: "Alıştırmalar"
source: content/G12-lie-groups/09-weyl-formulas/exercises.md
source_hash: "3595a1f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:wint-so3-means {level=1}
@eq:wint-class formülünü $SO(3)$ için yazın. $\operatorname{tr} g$, $(\operatorname{tr} g)^2$ ve $(\operatorname{tr} g)^3$'ün ortalamalarını hesaplayın. Bunlar neyi sayar?
:::

::: exercise exr:wint-torus {level=1}
$G$ bir simit ise @thm:wint-character-formula, @thm:wint-highest-weight ve @cor:wint-dimension ne söyler?
:::

::: exercise exr:wint-su3-dimensions {level=1}
$SU(3)$ için $V(3, 0)$, $V(2, 1)$ ve $V(2, 2)$'nin boyutlarını bulun.
:::

::: exercise exr:wint-dominant-lists {level=1}
$SO(3)$, $SO(4)$ ve $U(2)$ için $X^*(T)$'deki baskın ağırlıkları ve boyutları listeleyin.
:::

::: exercise exr:wint-fourth-moment {level=2}
Her $n \ge 1$ için $|\operatorname{tr} g|^4$'ün $U(n)$ üzerindeki ortalamasını hesaplayın. @eq:wint-un-dimension ile, $n \ge 2$ için $S^2\mathbb{C}^n$ ve $\Lambda^2\mathbb{C}^n$'nin indirgenemez olduğunu gösterin.
:::

::: exercise exr:wint-angle-densities {level=2}
$Sp(1)$, $SO(3)$ ve $SO(4)$'ün rastgele bir elemanının açılarının yoğunluğunu bulun.
:::

::: exercise exr:wint-eight-eight {level=2}
$SU(3)$ için $V(1, 1) \otimes V(1, 1)$'i @alg:wint-tensor ile elle parçalarına ayırın.
:::

::: exercise exr:wint-powers {level=2}
$\Lambda^k\mathbb{C}^n$ ve $S^k\mathbb{C}^n$'nin $U(n)$ altındaki ağırlıklarını bulun ve ikisinin de indirgenemez olduğunu gösterin. $S^k\mathbb{C}^n$'nin desenlerini sayın.
:::

::: exercise exr:wint-sp2 {level=2}
@ex:wint-dimensions örneğindeki, $Sp(2)$ için boyut formülünü ispatlayın. Boyutu $4$, $5$, $10$, $14$ ve $16$ olan temsiller bulun.
:::

::: exercise exr:wint-so5-so4 {level=2}
$SO(5)$'in boyutu $5$ ve $10$ olan temsillerini $SO(4)$'e kısıtlayın.
:::

::: exercise exr:wint-zero-weight {level=2}
$SU(3)$ için $0$ ağırlığının $V(a, b)$'deki katlılığını bulun. Desenleri sayın.
:::

::: exercise exr:wint-quotient-group {level=3}
$Z$, $G$'nin merkezinin sonlu bir alt grubu olsun. $G/Z$'nin indirgenemez temsillerinin, $Z$ üzerinde $e^\lambda = 1$ olan $V(\lambda)$'lar olduğunu gösterin. Hangi $V(a, b)$'ler $SU(3)/Z(SU(3))$'ün temsilleridir?
:::

::: exercise exr:wint-cartan-product {level=3}
1. $V(\lambda) \otimes V(\mu)$'nün $V(\lambda + \mu)$'yü tam olarak bir kez içerdiğini ve öteki bütün $V(\nu)$ parçalarının $\nu < \lambda + \mu$'yü sağladığını gösterin.
2. $V(\lambda) \otimes V(\mu)$ aşikâr temsili ne zaman ve kaç kez içerir?
:::

::: exercise exr:wint-multiplicity {level=3}
$V(\nu)$'nün $V(\lambda) \otimes V(\mu)$'de tam olarak şu kadar kez geçtiğini gösterin:
$$ n_\nu = \sum_{w \in W} \det(w) \, \dim V(\lambda)_{w(\nu + \rho) - (\mu + \rho)} $$
$V(\lambda)$'nın bütün $\kappa$ ağırlıkları için $\mu + \kappa$ baskın ise $n_\nu = \dim V(\lambda)_{\nu - \mu}$ olduğunu çıkarın.
:::

::: exercise exr:wint-permutations {level=4 source=rains1998}
Rains [@rains1998], $M_k(n)$'nin, $1, \dots, k$'nin, $n$'den uzun artan alt dizisi olmayan permütasyonlarının sayısı olduğunu ispatladı. Şu durumları ispatlayın.

1. $k \le n$ için $M_k(n) = k!$'dir. Bölüntülerin formal toplamları için $U$, olanaklı bütün yollarla bir parçaya $1$ eklesin, $D$ ise $1$ çıkarsın. $DU - UD = 1$ olduğunu gösterin.
2. $M_{n+1}(n) = (n + 1)! - 1$'dir.
3. $M_k(2)$, $\frac{1}{k + 1}\binom{2k}{k}$ Catalan sayısıdır.
:::

::: exercise exr:wint-power-traces {level=4 source=diaconisshahshahani1994}
$j \ge 1$ ve $U(n)$ üzerinde $p_j(g) = \operatorname{tr} g^j$ olsun.

1. $p_jA_\rho = \sum_{i=1}^n A_{\rho + j\theta_i}$ olduğunu gösterin ve $|p_j|^2$'nin ortalamasının $\min(j, n)$ olduğunu çıkarın.
2. $j \ne k$ için $p_j\overline{p_k}$'nin ortalamasının $0$ olduğunu gösterin.
3. $Z$, gerçek ve sanal kısımları bağımsız, her birinin ortalaması $0$ ve varyansı $\frac12$ olan karmaşık bir normal değişken olsun. $n \ge k$ ise $|\operatorname{tr} g|^{2k}$ ile $|Z|^{2k}$'nin ortalamalarının aynı olduğunu gösterin.

Diaconis ve Shahshahani [@diaconisshahshahani1994], $n \to \infty$ için $p_1, p_2, \dots$ izlerinin bağımsız hâle geldiğini ve $p_j$'nin dağılımının $\sqrt j\,Z$'ninkine dönüştüğünü ispatladı.
:::

::: exercise exr:wint-count {level=2 compute=true}
$SU(3)$'ün kaç indirgenemez temsilinin boyutu en çok $1000$'dir?
:::

::: exercise exr:wint-even {level=1 lean=true}
Bütün $a$ ve $b$ doğal sayıları için $(a + 1)(b + 1)(a + b + 2)$'nin çift sayı olduğunu Lean'de gösterin. Demek ki @eq:wint-su3-dimension bir tam sayıdır.

```lean
import Mathlib.Algebra.Group.Nat.Even

example (a b : ℕ) : Even ((a + 1) * (b + 1) * (a + b + 2)) := by
  sorry
```
:::

::: lean exr:wint-even
:::
