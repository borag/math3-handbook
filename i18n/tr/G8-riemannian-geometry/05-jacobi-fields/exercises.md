---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/05-jacobi-fields/exercises.md
source_hash: "b2c22979"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:jac-euclidean {level=1}
$\mathbb{R}^n$'nin bir doğrusu boyunca bütün Jacobi alanlarını ve bunların her biri için bir doğru ailesi bulun.
:::

::: exercise exr:jac-equator {level=1}
Yarı eksenleri $1, 1, 2$ olan sferoidin ekvatoru boyunca ilk eşlenik noktayı bulun. $1, 1, c$ sferoidi üzerinde bu nokta hangi $c$ için yarım turdan sonra gelir?
:::

::: exercise exr:jac-tangential {level=1}
$f(t)\gamma'(t)$'nin ancak ve ancak $f$ doğrusal ise bir Jacobi alanı olduğunu gösterin. Bu alanların hangileri iki noktada sıfır olur?
:::

::: exercise exr:jac-product-conjugate {level=1}
$S^2 \times \mathbb{R}$'nin birim hızlı jeodezikleri boyunca bütün eşlenik noktaları katlılıklarıyla bulun.
:::

::: exercise exr:jac-wronskian {level=2}
@lem:jac-wronskian lemmasını ispatlayın. $J$ ve $V$ aynı noktada sıfır oluyorsa lemma ne söyler?
:::

::: exercise exr:jac-two-zeros {level=2}
$\gamma$'nın iki noktasında sıfır olan bir Jacobi alanının her noktada $\gamma'$'ye ortogonal olduğunu gösterin.
:::

::: exercise exr:jac-sphere-determinant {level=2}
$S^n$ üzerinde $d(\exp_p)_v$'nin determinantını ortonormal tabanlarda hesaplayın. Nerede $0$'dır?
:::

::: exercise exr:jac-conjugate-symmetric {level=2}
$q$, $\gamma$ boyunca $p$'ye eşlenik olsun. $p$'nin, ters yönde geçilen jeodezik boyunca $q$'ya aynı katlılıkla eşlenik olduğunu gösterin.
:::

::: exercise exr:jac-revolution {level=2}
$\gamma$, $dr^2 + f(r)^2 d\theta^2$ metriğinin birim hızlı bir jeodeziği olsun ve $\psi$, $\partial_r$'den $\gamma'$'ye olan açı olsun.

1. $\gamma$ boyunca $\partial_\theta$ Jacobi alanını, $\gamma'$ boyunca olan bileşenine ve $\gamma'$'ye ortogonal bileşenine ayırın.
2. $t_1 < t_2$ ile $r'(t_1) = r'(t_2) = 0$ olsun ve $\gamma$ bir $r = \text{sabit}$ çemberi olmasın. $\gamma(t_1)$ ile $\gamma(t_2)$'nin eşlenik olduğunu gösterin.
:::

::: exercise exr:jac-boundary-values {level=3}
$\gamma \colon [0, b] \to M$, uçları eşlenik olmayan bir jeodezik olsun. $u \in T_{\gamma(0)}M$ ve $w \in T_{\gamma(b)}M$ için $J(0) = u$ ve $J(b) = w$ olan tek bir Jacobi alanı olduğunu gösterin. $b = \pi$ olan bir büyük çember üzerinde ne bozulur?
:::

::: exercise exr:jac-cpn-ball {level=3}
$\mathbb{C}P^n$'de $r \le \frac{\pi}{2}$ yarıçaplı bir yuvarın hacminin $\frac{\pi^n}{n!} \sin^{2n} r$ olduğunu gösterin. $r = \frac{\pi}{2}$ için @ex:rmet-cpn-volume ile karşılaştırın.
:::

::: exercise exr:jac-linear-growth {level=3}
Bir $\gamma$ jeodeziğinin hiçbir noktasının yakınında düz olmayan, ama üzerinde $\gamma$ boyunca $J(0) = 0$ olan bütün Jacobi alanlarının $|J(t)| = t \, |J'(0)|$ eşitliğini sağladığı, $K \le 0$ olan bir yüzey bulun. ($dx^2 + f(x)^2 dy^2$'yi deneyin.)
:::

::: exercise exr:jac-biinvariant {level=3}
$G$, iki yanlı değişmez bir metriği olan kompakt bir Lie grubu olsun ve $\gamma(t) = \exp(tX)$ olsun; burada $X$, uzunluğu $1$ olan sol değişmez bir alandır.

1. Sol değişmez bir çatıda $R_\gamma = -\frac{1}{4} (\operatorname{ad} X)^2$ olduğunu ve bu matrisin paralel bir çatıda da sabit olduğunu gösterin.
2. $\gamma$ boyunca $e$'nin eşlenik noktalarını $\operatorname{ad} X$'in özdeğerlerinden bulun. Hangi katlılıklar ortaya çıkabilir?
3. Sonucu $S^3$ üzerinde kontrol edin.
:::

::: exercise exr:jac-hypersurface-focal {level=3}
$S \subset \mathbb{R}^n$, $p$'deki birim normali $\nu$ olan bir hiperyüzey olsun ve $\kappa$, $S_\nu$'nün en büyük özdeğeri olsun.

1. $t > 0$ olan $p + t\nu$ üzerindeki ilk odak noktasının, $\kappa > 0$ ise $t = \frac{1}{\kappa}$'da olduğunu, $\kappa \le 0$ ise hiç odak noktası olmadığını gösterin.
2. $\kappa > 0$ ve $t > 0$ ile $q = p + t\nu$ olsun. $t < \frac{1}{\kappa}$ için $p$'nin, $S$ üzerinde $q$'ya uzaklığın kesin bir yerel minimumu olduğunu, $t > \frac{1}{\kappa}$ için ise yerel minimum olmadığını gösterin.
:::

::: exercise exr:jac-four-cusps {level=4 source=itohkiyohara2004}
$E$, üç yarı ekseni farklı olan bir elipsoit ve $p \in E$, göbek noktası olmayan bir nokta olsun. O zaman $p$'nin eşlenik noktalar kümesinin tam olarak dört sivri noktası vardır [@itohkiyohara2004]. Burada $\rho(\alpha)$, @eq:jac-envelope içindeki uzunluktur.

1. $p$ bir eksenin ucu olsun. $\rho' = 0$ olan dört yönü $E$'nin yansımalarıyla bulun.
2. Üç eksen için ve elipsoitlerin başka beş noktası için sivri noktaları programla sayın.
3. $p$ bir göbek noktasına gittiğinde $\rho$'ya ne olur?
:::

::: exercise exr:jac-analytic {level=4 source=ambrose1956}
$M$ ve $M'$, bütün jeodezikleri bütün zamanlar için tanımlı olan, aynı boyutlu, bağlantılı gerçek analitik Riemann manifoldları olsun. $\varphi$, bağlantılı bir $U \subseteq M$ açık kümesinden $M'$'nün bir açık kümesine bir izometri olsun. Analitik bir metriğin $\exp$'inin analitik olduğunu kullanabilirsiniz.

1. $M$ basit bağlantılı olsun. $\varphi$'nin bir $\Phi \colon M \to M'$ yerel izometrisine genişlediğini gösterin. (Bir eğri boyunca, sabit yarıçaplı yuvarlar üzerinde @eq:jac-cartan-map dönüşümleriyle devam ettirin.)
2. $M'$ de basit bağlantılı olsun. $\Phi$'nin bir izometri olduğunu gösterin. $M'$ üzerindeki koşul olmadan bu doğru mudur?
3. 1\. maddenin pürüzsüz metrikler için yanlış olduğunu gösterin. Ambrose analitikliğin yerine neyi varsayar [@ambrose1956]?
:::

::: exercise exr:jac-hundred {level=2 compute=true}
Yarı eksenleri $1$, $1.2$ ve $1.5$ olan elipsoit üzerinde $100$ nokta ve her birinde bir yön seçin. İlk eşlenik noktaya kadar olan uzunluğu `First` ile hesaplayın. En küçük, en büyük ve ortalama uzunluğu bildirin ve bunları $K$'nin uç değerleri için $\pi/\sqrt{K}$ ile karşılaştırın.
:::

::: exercise exr:jac-lean {level=2 lean=true}
$f'' = -kf$ ve $g'' = -kg$ ise $f'g - fg'$'nün türevinin $0$ olduğunu Lean'de ispatlayın. Bu, bir yüzey üzerinde @lem:jac-wronskian lemmasıdır.

```lean
example (k f g f' g' : ℝ → ℝ) (hf : ∀ t, HasDerivAt f (f' t) t)
    (hf' : ∀ t, HasDerivAt f' (-k t * f t) t) (hg : ∀ t, HasDerivAt g (g' t) t)
    (hg' : ∀ t, HasDerivAt g' (-k t * g t) t) (t : ℝ) :
    HasDerivAt (fun s => f' s * g s - f s * g' s) 0 t := by
  sorry
```
:::
