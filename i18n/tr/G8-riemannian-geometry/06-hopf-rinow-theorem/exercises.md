---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/exercises.md
source_hash: "f6b0e24d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hori-ball {level=1}
$B$, $\mathbb{R}^n$'nin metriğiyle $\mathbb{R}^n$'nin açık birim yuvarı olsun. $B$ tam mıdır? @thm:hori-hopf-rinow teoremindeki (b), (c) ve (d) koşullarının nasıl bozulduğunu birer örnekle gösterin.
:::

::: exercise exr:hori-closed-subset {level=1}
$N \subset \mathbb{R}^2$, indüklenen metrikle, $y = \sin(1/x)$, $x > 0$'ın grafiği olsun. $N$'nin tam olduğunu ve $\mathbb{R}^2$'de kapalı olmadığını gösterin.
:::

::: exercise exr:hori-lattice {level=1}
$\Lambda \subset \mathbb{R}^2$, $(1, 0)$ ve $(\frac12, 1)$ vektörlerinin kafesi olsun. $\mathbb{R}^2/\Lambda$'nın bu iki vektörün ve toplamlarının sınıflarındaki en kısa ilmeklerinin uzunluklarını bulun. Aşikâr sınıfta olmayan bir ilmeğin en küçük uzunluğu nedir?
:::

::: exercise exr:hori-two-planes {level=1}
$\mathbb{R}^2$ üzerinde, hiçbir ikisi izometrik olmayan sonsuz sayıda tam metrik bulun.
:::

::: exercise exr:hori-bounded-distance {level=2}
Tam ve bağlantılı bir manifoldun ancak ve ancak uzaklığı sınırlıysa kompakt olduğunu gösterin.
:::

::: exercise exr:hori-divergent {level=2}
@prop:hori-divergent önermesini ispatlayın.
:::

::: exercise exr:hori-product {level=2}
Boş olmayan iki Riemann manifoldunun çarpımının ancak ve ancak iki çarpan da tamsa tam olduğunu gösterin.
:::

::: exercise exr:hori-larger {level=2}
$g$ ve $g'$, $M$ üzerinde, bütün $v \in TM$ için $g(v, v) \ge g'(v, v)$ olan metrikler olsun. $g'$ tamsa $g$'nin de tam olduğunu gösterin.
:::

::: exercise exr:hori-killing {level=2}
$X$, tam bir $M$ manifoldu üzerinde bir Killing alanı olsun. $|X|$'in her integral eğrisi boyunca sabit olduğunu ve $X$'in akışının bütün zamanlar için tanımlı olduğunu gösterin.
:::

::: exercise exr:hori-isotropic {level=3}
$M$ bağlantılı ve izotrop bir Riemann manifoldu olsun (@def:rmet-homogeneous). $M$'nin tam olduğunu, sonra da homojen olduğunu gösterin. (Bir izometri, bir jeodeziği noktalarından birinde ters çevirebilir.)
:::

::: exercise exr:hori-no-conjugate {level=3}
$M$ tam ve basit bağlantılı olsun. $p \in M$, $p$'den çıkan hiçbir jeodezik boyunca eşlenik noktası olmayan bir nokta olsun (@def:jac-conjugate). $\exp_p \colon T_pM \to M$'nin bir difeomorfizma olduğunu ve $p$'den çıkan birim hızlı her jeodeziğin bir ışın olduğunu gösterin. (@thm:jac-conjugate-critical teoremini ve $T_pM$ üzerindeki $\exp_p^* g$ metriğini kullanın.)
:::

::: exercise exr:hori-line {level=3}
$M$ tam ve bağlantılı, $K \subset M$ kompakt olsun. $M \setminus K$'nin sınırlı olmayan iki farklı $U$ ve $V$ bileşeni olduğunu varsayın. $M$'nin bir jeodezik doğru içerdiğini gösterin.
:::

::: exercise exr:hori-deck {level=3}
$M$ kompakt ve bağlantılı bir Riemann manifoldu, $\pi \colon \tilde{M} \to M$, $\pi$'yi bir yerel izometri yapan metrikle onun evrensel örtüsü ve $\tau \ne 1$ bir güverte dönüşümü olsun.

1. $\tilde{M}$ üzerindeki $z \mapsto d(z, \tau(z))$ fonksiyonunun bir en küçük $\ell$ değeri olduğunu ve $\ell > 0$ olduğunu gösterin.
2. $z$, değerin $\ell$ olduğu bir nokta olsun ve $\gamma$, $\gamma(0) = z$ ve $\gamma(\ell) = \tau(z)$ olan birim hızlı bir en kısa jeodezik olsun. Bütün $t$'ler için $\tau(\gamma(t)) = \gamma(t + \ell)$ olduğunu gösterin.
:::

::: exercise exr:hori-unit-balls {level=3}
Tam olmayan ve $1$ yarıçaplı her kapalı yuvarı kompakt olan bağlantılı bir Riemann manifoldu var mıdır?
:::

::: exercise exr:hori-every-metric {level=4 source=nomizuozeki1961}
(Nomizu ve Ozeki [@nomizuozeki1961].) $M$ bağlantılı bir manifold olsun. Şunların denk olduğunu gösterin: (i) $M$ kompakttır; (ii) $M$ üzerindeki her Riemann metriği tamdır; (iii) $M$ üzerindeki her Riemann metriğinin uzaklığı sınırlıdır.
:::

::: exercise exr:hori-ambrose {level=4 source=ambrose1956}
1. $D \subset \mathbb{R}^2$, $0$ çevresindeki $1$ yarıçaplı açık disk olsun ve $F \colon D \to \mathbb{R}^2/\mathbb{Z}^2$ izdüşüm olsun. $F$'nin bir yerel izometri ve örten olduğunu gösterin. $(0, 0)$'ın ve $(\frac12, \frac12)$'nin görüntüleri üzerinde kaç nokta vardır? $F$ bir örtü dönüşümü müdür?
2. $M$ tam olsun ve boş olmasın, $N$ bağlantılı olsun ve $\dim M = \dim N$ olsun. $F \colon M \to N$, bütün $v \in TM$ için $|dF v| \ge |v|$ olan pürüzsüz bir dönüşüm olsun. $N$'nin tam olduğunu ve $F$'nin $N$ üzerine bir örtü dönüşümü olduğunu gösterin.
:::

::: exercise exr:hori-bump {level=2 compute=true}
@ex:hori-bump içindeki, tümseği olan simidi alın. Paket, metriğini `Bump(0.5)` olarak içerir.

1. $(1, 0)$, $(0, 1)$ ve $(1, 1)$ sınıflarının en kısa ilmeklerini `Shortest` ile, $m = 6$ başlangıç ve $n = 12$ noktayla hesaplayın.
2. $g$'nin simetrileri gereğince başka hangi sınıfların en kısa uzunluğu $(1, 1)$'inkiyle aynıdır?
3. Herhangi bir $H$ yüksekliğindeki bir tümsek için $(1, 1)$ sınıfının en kısa uzunluğunun en çok $2$ olduğunu programsız gösterin.
:::

::: exercise exr:hori-lean {level=2 lean=true}
$X$, her kapalı yuvarı kompakt olan bir metrik uzay olsun. Her kapalı ve sınırlı kümenin kompakt olduğunu ve $X$'in tam olduğunu Lean'de ispatlayın.

```lean
example {X : Type*} [MetricSpace X]
    (h : ∀ (x : X) (r : ℝ), IsCompact (Metric.closedBall x r)) :
    (∀ s : Set X, IsClosed s → Bornology.IsBounded s → IsCompact s) ∧ CompleteSpace X := by
  sorry
```
:::
