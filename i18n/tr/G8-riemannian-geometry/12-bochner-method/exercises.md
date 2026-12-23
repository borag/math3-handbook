---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/12-bochner-method/exercises.md
source_hash: "fa5effe9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:boch-divergence {level=1}
$\omega$ bir $1$-form ve $X = \omega^\sharp$ olsun. $\delta\omega = -\operatorname{div} X$ olduğunu gösterin ve $\delta\omega$'yı bir haritada yazın.
:::

::: exercise exr:boch-circle-sphere {level=1}
Çarpım metriğiyle $S^1 \times S^2$'nin bütün harmonik $1$-formlarını bulun. Hodge teoremini kullanmayın.
:::

::: exercise exr:boch-sphere-radius {level=1}
$n \ge 2$ olan $S^n(r)$ küresi için $\operatorname{Ric}$'i, @thm:boch-lichnerowicz teoreminin sınırını ve $\lambda_1$'i bulun.
:::

::: exercise exr:boch-flat-killing {level=1}
Bir $\mathbb{R}^n/\Lambda$ düz simidinin bütün Killing alanlarını bulun. Hangi $n$'ler için @prop:boch-killing-number önermesinin sınırına ulaşılır?
:::

::: exercise exr:boch-star {level=2}
$M$ yönlendirilmiş olsun. $\star\Delta_H = \Delta_H\star$ olduğunu göstermek için @eq:boch-star formülünü kullanın. Demek ki harmonik bir formun yıldızı harmoniktir. $\mathcal{H}^k(M)$'lerin boyutları için bundan ne çıkar?
:::

::: exercise exr:boch-product-tori {level=2}
$S$ ve $T$ düz simitler olsun. $S \times T$ üzerindeki her harmonik $k$-formun, $S$ üzerinde harmonik $\alpha$ ve $T$ üzerinde harmonik $\beta$ ile, $\alpha \wedge \beta$ formlarının bir toplamı olduğunu gösterin. $b_k(S \times T)$'yi $S$ ve $T$'nin Betti sayılarıyla yazın.
:::

::: exercise exr:boch-normal {level=2}
@cor:boch-functions sonucunu, $p$'de $g_{ij} = \delta_{ij}$ ve $\partial_l g_{ij} = 0$ olan koordinatlarda, örneğin normal koordinatlarda ispatlayın.
:::

::: exercise exr:boch-bi-invariant {level=2}
$G$, iki yanlı değişmez bir metriği olan kompakt bir Lie grubu olsun. Bütün sol ve sağ ötelemeler bir formu koruyorsa form iki yanlı değişmezdir. Her iki yanlı değişmez formun harmonik olduğunu gösterin. $\nu(x) = x^{-1}$ dönüşümünü kullanın.
:::

::: exercise exr:boch-parallel {level=2}
Herhangi bir Riemann manifoldu üzerinde paralel bir formun harmonik olduğunu gösterin. Bir kez $\mathbb{R}^2$ üzerinde, bir kez de kompakt bir yüzey üzerinde, paralel olmayan harmonik bir $1$-form bulun.
:::

::: exercise exr:boch-low-dimension {level=3}
$M$, $\operatorname{Ric} \ge 0$ olan kompakt ve bağlantılı bir manifold olsun.

1. $n \ge 2$ ve $b_1(M) = n - 1$ olsun. $M$'nin düz olduğunu ve yönlendirilebilir olmadığını gösterin. $n = 2$ için hangi yüzeydir? $n = 3$ için bir örnek verin.
2. $n = 2$ ve $b_1 = 0$ için hangi yüzeyler ortaya çıkar?
3. $n = 3$, $b_1 = 1$ olsun. $F$, $K \ge 0$ olan kompakt ve bağlantılı bir yüzey ve $\varphi$, $F$'nin bir izometrisi olmak üzere, $M$'nin, $\mathbb{R} \times F$'nin bir $(t, x) \mapsto (t + c, \varphi(x))$ dönüşümüne göre bölüm uzayı olduğunu gösterin. Hangi $F$'ler ortaya çıkar? $F$ yuvarlak bir $S^2$ ya da $\mathbb{R}P^2$ ise, difeomorfizma farkıyla, hangi $M$'ler ortaya çıkar?
:::

::: exercise exr:boch-torus-group {level=3}
$M$, $\operatorname{Ric} \le 0$ olan kompakt ve bağlantılı bir manifold olsun. $\operatorname{Iso}(M)$'nin birim bileşeninin, boyutu en çok $n$ olan bir simit olduğunu gösterin.
:::

::: exercise exr:boch-gradient-sum {level=3}
$f$, kompakt ve bağlantılı bir $M$ yüzeyi üzerinde $\lambda > 0$ olan bir özfonksiyon ve $C = |\nabla f|^2 + f^2$ olsun.

1. $S^2$ birim küresinin birinci özfonksiyonları için $C$'nin sabit olduğunu gösterin.
2. $C$'nin sabit olduğunu varsayın. $\nabla f \ne 0$ olan yerde $\operatorname{Hess} f$'yi hesaplayın ve @eq:boch-functions ile, ya $\lambda = 2$ ve $K = 1$ ya da $\lambda = 1$ ve $K = 0$ olduğunu gösterin.
3. $c \ne 1$ olan bir sferoit için $C$'nin sabit olmadığı sonucunu çıkarın.
:::

::: exercise exr:boch-dual-lattice {level=3}
$T = \mathbb{R}^n/\Lambda$ olsun ve $\Lambda^*$, bütün $x \in \Lambda$ için $\langle \xi, x \rangle \in \mathbb{Z}$ olan bütün $\xi$'lerin dual kafesi olsun. $-\Delta$'nın özdeğerlerinin, $\xi \in \Lambda^*$ olmak üzere, $4\pi^2|\xi|^2$ sayıları olduğunu gösterin. Demek ki $\lambda_1 = 4\pi^2 \min_{\xi \ne 0} |\xi|^2$'dir. $n \ge 2$ için, $\operatorname{Ric} \ge 0$ olan ve hacmi $1$ olan bütün $M$'ler için geçerli, $\lambda_1$'in pozitif bir alt sınırının olmadığını gösterin.
:::

::: exercise exr:boch-einstein-three {level=3}
$M$, boyutu $3$ olan, $\operatorname{Ric} = 2g$ olan kompakt bir manifold ve $\omega$, $\delta\omega = 0$ olan bir $1$-form olsun; $X = \omega^\sharp$ olsun.

1. Simetrik bir formun normu bütün indis çiftleri üzerinden toplam olmak üzere, $\frac12 \int_M |\mathcal{L}_X g|^2 \, dV_g = (\Delta_H\omega, \omega) - 2\int_M \operatorname{Ric}(X, X) \, dV_g$ olduğunu gösterin.
2. $\Delta_H\omega = 4\omega$'nın ancak ve ancak $X$ bir Killing alanı ise geçerli olduğu sonucunu çıkarın.
3. $S^3$ birim küresi üzerinde bu formların uzayı ne kadar büyüktür?
:::

::: exercise exr:boch-maximum {level=4 source=bochner1946}
Bochner'in makalesi vektör alanları ve Ricci eğriliği üzerinedir. Burada, kesin bir işaret için, bir integralin yerine bir maksimum kullanan bir ispat var. $M$ kompakt olsun.

1. Her yerde $\operatorname{Ric} > 0$ olsun ve $X$, $\operatorname{div} X = 0$ olan ve $\nabla X$'i simetrik olan bir alan olsun. $|X|^2$'yi bir maksimumda inceleyin ve $X = 0$ olduğunu gösterin.
2. Her yerde $\operatorname{Ric} < 0$ olsun ve $\nabla X$ çarpık simetrik olsun. $X = 0$ olduğunu gösterin.
3. Bu akıl yürütme, @thm:boch-bochner ve @thm:boch-killing teoremlerinin hangi durumlarını vermez? Sonra makaleyi okuyun ve oradaki alanları ve ispatları bunlarla karşılaştırın.
:::

::: exercise exr:boch-lowest {level=4 source=petersenwink2021}
$M$ kompakt ve bağlantılı olsun, $1 \le k \le \frac{n}{2}$ olsun ve $\rho_1 \le \rho_2 \le \dots$, bir noktada $\hat{R}$'nin, katlılıklarıyla sayılan özdeğerleri olsun. Petersen ve Wink'in bir teoremi şudur: her noktada $\rho_1 + \dots + \rho_{n-k} > 0$ ise $b_k(M) = 0$'dır.

1. $|\Xi| = 1$ olan $\Xi \in \Lambda^2 T_pM$ olsun. Her $\omega$ $k$-formu için $|\Xi\omega|^2 \le k|\omega|^2$ olduğunu gösterin. $\Xi = \sum \mu_j \, e_{2j-1} \wedge e_{2j}$ olan bir ortonormal taban kullanın.
2. $\langle \mathcal{R}(\omega), \omega \rangle \ge k(\rho_1 + \dots + \rho_{n-k}) |\omega|^2$ olduğunu gösterin ve teoremi ispatlayın.
3. Teoremi $\mathbb{C}P^2$ üzerinde $k = 1$ ve $k = 2$ için kontrol edin.
:::

::: exercise exr:boch-spheroids {level=2 compute=true}
1. $c = 0.5$, $1$ ve $2$ olan sferoitler için, sonra da $c = 0.9$ ve $1.1$ için $\lambda_1$ ve $nk$'yi hesaplayın. $\lambda_1$'e hangi frekansta ulaşılır?
2. $c = 0.2$, $0.1$ ve $0.05$ için $\lambda_1$'i hesaplayın. Sferoit, iki yüzü olan düz bir diske dönüşür. $3.38996$ ile karşılaştırın; bu sayı, normal türevi sınırda $0$ olan fonksiyonlar için birim diskin en küçük pozitif özdeğeridir.
:::

::: exercise exr:boch-lean {level=2 lean=true}
@prop:boch-shortest önermesinin şu adımını Lean'de ispatlayın: $e$'ye ortogonal olan bir $h$ vektörü $h + e$'den uzun değildir.

```lean
example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] (h e : V)
    (he : inner ℝ h e = 0) : ‖h‖ ≤ ‖h + e‖ := by
  sorry
```
:::
