---
title: "Alıştırmalar"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/exercises.md
source_hash: "1425d7d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rgeo-cone {level=1}
$\mathbb{R}^3$'te tepesi çıkarılmış bir koni, iki kenarı yapıştırılmış, açısı $\beta < 2\pi$ olan düz bir dilimdir.

1. Tepeye çarpmayan jeodezikleri betimleyin. Dilimin böyle bir jeodeziğin geçtiği kısmının açısının toplamda $\pi$ olduğunu gösterin.
2. $\beta = 200^\circ$, $90^\circ$ ve $50^\circ$ için jeodezik kendisini kaç kez keser?
:::

::: exercise exr:rgeo-half-circle {level=1}
Yarı düzlemin $(0, 1)$'den $(1, 1)$'e giden jeodeziğini ve uzunluğunu bulun.
:::

::: exercise exr:rgeo-parallels {level=1}
$dr^2 + f(r)^2 d\theta^2$ metriği için hangi $r = \text{sabit}$ çemberleri jeodeziktir? $f = 2 + \cos r$ olan simit ve $f = \sqrt{1 + r^2}$ olan katenoit için bunları listeleyin.
:::

::: exercise exr:rgeo-product {level=1}
Bir $M \times N$ çarpımının jeodeziklerinin, $M$'nin bir jeodeziği ile $N$'nin bir jeodeziğinden oluşan ikililer olduğunu gösterin. $S^2 \times \mathbb{R}$'nin jeodezikleri nelerdir? Bunların hangileri kapalıdır?
:::

::: exercise exr:rgeo-cylinder {level=2}
1. $\mathbb{R}^3$'teki $x^2 + y^2 = \rho^2$ silindirinin injektiflik yarıçapının $\pi\rho$ olduğunu gösterin.
2. $M = \mathbb{R} \times S^1$, $dr^2 + e^{-2r} d\theta^2$ metriğiyle verilsin. Bütün jeodeziklerin bütün zamanlar için tanımlı olduğunu ve $\operatorname{inj}(r, \theta) \le \pi e^{-r}$ olduğunu gösterin. Dolayısıyla $\operatorname{inj}(M) = 0$'dır.

2 için ipucu: $\theta \mapsto -\theta$ yansıması $(r, 0)$'ı ve $(r, \pi)$'yi sabit bırakır.
:::

::: exercise exr:rgeo-reparametrize {level=2}
$c \colon I \to M$, her yerde $c' \ne 0$ olan bir eğri olsun.

1. Bir $\gamma$ jeodeziği ve $\tau' > 0$ olan bir $\tau$ fonksiyonu için $c = \gamma \circ \tau$ olmasının, ancak ve ancak $I$ üzerindeki bir $\lambda$ fonksiyonu için $D_t c' = \lambda c'$ ise doğru olduğunu gösterin.
2. Yarı düzlemdeki $c(t) = (\cos t, \sin t)$, $0 < t < \pi$ yarım çemberi için $\lambda$'yı bulun.
:::

::: exercise exr:rgeo-parallel-gradient {level=2}
$f$, bağlantılı bir $M$ üzerinde gradyanı paralel olan pürüzsüz bir fonksiyon olsun.

1. Her $\gamma$ jeodeziği için $f(\gamma(t)) = f(\gamma(0)) + t \, df(\gamma'(0))$ olduğunu gösterin.
2. $f$ sabit olmasın. $f$'nin her seviye kümesinin tamamen jeodezik bir altmanifold olduğunu gösterin.
3. $M$ kompakt ise $f$'nin sabit olduğunu gösterin.
:::

::: exercise exr:rgeo-nearest {level=2}
$S \subset M$ gömülü bir altmanifold ve $p \notin S$ olsun. $q \in S$'nin $p$'ye en yakın bir nokta olduğunu ve $d(p, q) < \operatorname{inj}(p)$ olduğunu varsayalım.

1. $p$'den $q$'ya giden en kısa jeodeziğin $q$'da $S$'ye ortogonal olduğunu gösterin.
2. $y = x^2$ parabolünün $(0, 1)$'e en yakın bütün noktalarını ve $(0, 1)$'den çıkıp parabolü dik açıyla kesen bütün doğruları bulun.
:::

::: exercise exr:rgeo-one-parameter {level=2}
@prop:rgeo-lie-group önermesini, $\nabla$ için hiçbir formül kullanmadan ikinci kez ispatlayın.

1. $X$, $|X|$ uzunluğu sabit olan bir Killing alanı olsun. $X$'in integral eğrilerinin jeodezik olduğunu gösterin.
2. İki yanlı değişmez bir metriği olan $G$ üzerinde sol değişmez bir alanın böyle bir alan olduğunu gösterin.
:::

::: exercise exr:rgeo-affine {level=3}
$\varphi \colon M \to N$, bağlantılı manifoldların, $M$'nin Levi-Civita koneksiyonunu $N$'ninkine götüren bir difeomorfizması olsun: $d\varphi(\nabla_X Y) = \nabla_{d\varphi X} (d\varphi Y)$. $d\varphi_p$'nin bir $p$ noktasında iç çarpımı koruduğunu varsayalım. $\varphi$'nin bir izometri olduğunu ispatlayın. Son koşulun sağlanmadığı ve $\varphi$'nin izometri olmadığı bir örnek verin.
:::

::: exercise exr:rgeo-isometry-groups {level=3}
Bütün izometrileri bulmak için @thm:rgeo-isometry-rigidity teoremini kullanın.

1. $\mathbb{R}^n$'nin her izometrisi, $A \in \mathrm{O}(n)$ olmak üzere $x \mapsto Ax + b$'dir.
2. $S^n$'nin her izometrisi, $\mathrm{O}(n + 1)$'in bir elemanının kısıtlamasıdır.
3. $\mathbb{H}^n$'nin her izometrisi, $\mathbb{R}^{n,1}$'in Lorentz formunu ve $\mathbb{H}^n$ kanadını koruyan bir doğrusal dönüşümünün kısıtlamasıdır.
:::

::: exercise exr:rgeo-point-symmetry {level=3}
$p$, $S^n$'nin ya da $\mathbb{CP}^n$'nin bir noktası olsun.

1. $s_p(p) = p$ olan ve $p$'deki türevi $-1$ olan bir $s_p$ izometrisi bulun. Neden yalnız bir tane vardır?
2. $s_p$'nin sabit noktalarını ve bunların bileşenlerinin boyutlarını bulun.
3. Bağlantılı bir $M$'nin her noktasında böyle bir izometrisi olduğunu varsayalım. $\mathcal{E} = TM$ olduğunu gösterin: her jeodezik bütün zamanlar için tanımlıdır.
:::

::: exercise exr:rgeo-euler {level=3}
$E_1, E_2, E_3$, $\mathrm{SO}(3)$ üzerinde $[E_1, E_2] = E_3$, $[E_2, E_3] = E_1$ ve $[E_3, E_1] = E_2$ olan sol değişmez alanlar olsun. $I_1, I_2, I_3 > 0$ sayıları için, bu alanların $|E_i|^2 = I_i$ ile ortogonal olduğu metriği alın. Bir $\gamma$ eğrisi boyunca $\gamma' = \sum_i \omega_i(t) E_i$ olsun.

1. Sol değişmez $X$ ve $Y$ için $\langle \nabla_X X, Y \rangle = \langle [Y, X], X \rangle$ olduğunu gösterin.
2. $\gamma$'nın ancak ve ancak şu denklemler sağlanıyorsa bir jeodezik olduğunu gösterin:
$$ I_1 \omega_1' = (I_2 - I_3) \, \omega_2 \omega_3 , \qquad I_2 \omega_2' = (I_3 - I_1) \, \omega_3 \omega_1 , \qquad I_3 \omega_3' = (I_1 - I_2) \, \omega_1 \omega_2 . $$
Bunlar, dışarıdan bir tork olmadan dönen bir katı cisim için Euler denklemleridir. $I_i$ sayıları onun eylemsizlik momentleridir.
3. $\sum I_i \omega_i^2$ ve $\sum I_i^2 \omega_i^2$'nin sabit olduğunu gösterin. Üç $I_i$ sayısı birbirinden farklıysa $\exp(tX)$ hangi $X$'ler için bir jeodeziktir?
:::

::: exercise exr:rgeo-distance {level=3}
$d$ uzaklığı metriği belirler.

1. $c$, $c(0) = p$ ve $c'(0) = v$ olan bir eğri olsun. Normal koordinatlarda, $t \to 0$ iken $d(p, c(t))/|t| \to |v|$ olduğunu gösterin.
2. $f(q) = \frac12 d(p, q)^2$'nin $p$'nin yakınında pürüzsüz olduğunu ve $p$'deki $\operatorname{Hess} f$'nin $T_pM$'nin iç çarpımı olduğunu gösterin.
:::

::: exercise exr:rgeo-ellipsoid-jacobi {level=4 source=jacobi1866}
Jacobi teoremi [@jacobi1866]: bir elipsoidin jeodezikleri integrallerle bulunabilir. $a > b > c > 0$ olsun. $\frac{x^2}{a} + \frac{y^2}{b} + \frac{z^2}{c} = 1$ elipsoidi üzerinde, şu eşitliklerle verilen $u \in (b, a)$ ve $v \in (c, b)$ koordinatlarını kullanın:
$$ x^2 = \frac{a (a - u)(a - v)}{(a - b)(a - c)} , \qquad y^2 = \frac{b (u - b)(b - v)}{(a - b)(b - c)} , \qquad z^2 = \frac{c (u - c)(v - c)}{(a - c)(b - c)} . $$

1. Metriğin $(u - v)\big( A(u) \, du^2 + B(v) \, dv^2 \big)$ olduğunu gösterin; burada
$$ A(u) = \frac{u}{4 (a - u)(u - b)(u - c)} , \qquad B(v) = \frac{v}{4 (a - v)(b - v)(v - c)} . $$
2. $\gamma$, $u > v$ olan böyle bir metriğin birim hızlı bir jeodeziği olsun. $\kappa = u - (u - v)^2 A \, u'^2$'nin sabit olduğunu ve $\kappa = v + (u - v)^2 B \, v'^2$ olduğunu gösterin.
3. $\gamma$ boyunca, $u' \ne 0$ ve $v' \ne 0$ olan yerde, $\sqrt{A/(u - \kappa)} \, du = \pm \sqrt{B/(\kappa - v)} \, dv$ olduğunu gösterin. Demek ki değişkenler ayrılır.
:::

::: exercise exr:rgeo-all-closed {level=4 source=besse1978}
Yuvarlak olmayan ve yalnızca kapalı jeodezikleri olan bir küre [@besse1978]. $h \colon [-1, 1] \to (-1, 1)$ pürüzsüz olsun, tek fonksiyon olsun ve $h(1) = 0$ olsun. $S^2$ üzerinde, $0 < r < \pi$ ile, şunu alın:
$$ g = (1 + h(\cos r))^2 dr^2 + \sin^2 r \, d\theta^2 . $$

1. $g$'nin $S^2$ üzerinde pürüzsüz bir metriğe genişlediğini gösterin.
2. $c = \sin^2 r \, \theta'$'nün bir jeodezik boyunca sabit olduğunu gösterin. $1$ hızında $0 < |c| < 1$ olsun. $r$ hangi değerler arasında inip çıkar?
3. $r$'nin bir minimumu ile bir sonraki maksimumu arasında $\theta$'nın değişimini ve uzunluğu hesaplayın. Bütün jeodeziklerin kapalı ve $2\pi$ uzunluğunda olduğu sonucunu çıkarın.
4. $h(x) = \frac12 (x - x^3)$ için ekvatordaki ve bir kutuptaki Gauss eğriliğini hesaplayın.
:::

::: exercise exr:rgeo-twenty-pairs {level=2 compute=true}
Yarı eksenleri $1$, $1.5$ ve $2$ olan, üçüncü ekseni kutuplardan geçen elipsoidi alın. $i = 1, \dots, 20$ için $\{t\}$, $t$'nin kesir kısmı olsun ve koordinatları şunlar olan noktaları alın:
$$ p = \Big( \frac{\pi}{3} \big( 1 + \{i \sqrt2 + \tfrac12\} \big) , \, 2\pi \{i \sqrt3 + \tfrac12\} \Big) , \qquad q = \Big( \frac{\pi}{3} \big( 1 + \{i \sqrt5 + \tfrac12\} \big) , \, \theta(p) + \pi \{i \sqrt7 + \tfrac12\} \Big) . $$
Pakette `Ellipsoid`, `Shoot` ve `Shortest` vardır.

1. $p$'den $q$'ya, atışın on ilk yönle verdiği en kısa jeodeziği bulun. $q$'yu $\theta - 2\pi$ ile de kullanın. Neden?
2. Program $d(p, q)$ hakkında neyi ispatlar, neyi ispatlamaz?
:::

::: exercise exr:rgeo-lean {level=2 lean=true}
$\mathbb{R}^n$'de $v$ bir eğrinin hız vektörü, $a$ ise ivmesi olsun. Lean'de ispatlayın: her $t$ için $a(t)$, $v(t)$'ye ortogonal ise $|v|$ sabittir.

```lean
example {n : ℕ} (v a : ℝ → EuclideanSpace ℝ (Fin n)) (hv : ∀ t, HasDerivAt v (a t) t)
    (h : ∀ t, inner ℝ (v t) (a t) = 0) (t : ℝ) : ‖v t‖ = ‖v 0‖ := by
  sorry
```
:::
