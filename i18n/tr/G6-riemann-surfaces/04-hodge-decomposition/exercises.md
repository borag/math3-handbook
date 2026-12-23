---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/04-hodge-decomposition/exercises.md
source_hash: "6235cba3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hodg-torus-forms {level=1}
$X = \mathbb{C}/\Lambda$, alanı $A$ olan bir simit ve $a, b \in \mathbb{C}$ olmak üzere $\omega = a \, dx + b \, dy$ olsun.

1. $dx$ ve $dy$'nin $X$ üzerinde harmonik diferansiyeller olduğunu @def:hodg-harmonic-differential tanımından gösterin.
2. $\omega^{1, 0}$, $\omega^{0, 1}$ ve $\| \omega \|^2$'yi bulun.
:::

::: exercise exr:hodg-star-harmonic {level=1}
$\omega$, bir $X$ Riemann yüzeyi üzerinde harmonik bir diferansiyel olsun.

1. $\star \omega$'nın harmonik olduğunu @def:hodg-harmonic-differential tanımından gösterin.
2. $\star \omega = - i \omega$'nın ancak ve ancak $\omega \in \Omega(X)$ ise sağlandığını gösterin.
:::

::: exercise exr:hodg-exact-coexact {level=1}
1. $f$ ve $g$, kompakt bir Riemann yüzeyi üzerinde pürüzsüz fonksiyonlar olsun. $df$ ve $\star dg$'nin ortogonal olduğunu gösterin.
2. $f = x$ ve $g = y$ için $\mathbb{D}$ üzerinde $\langle df, \star dg \rangle$'yi hesaplayın. Bu, @prop:hodg-orthogonal ile neden çelişmez?
:::

::: exercise exr:hodg-l-cover {level=2}
$X_{a, b}$, @ex:hodg-l-shape örneğindeki yüzey olsun.

1. $X_{a, b}$ üzerinde $\| dz \|^2$'yi bulun.
2. $a$ ve $b$ pozitif tam sayılar olsun. $z \mapsto z + \mathbb{Z} + i \mathbb{Z}$'nin holomorf bir $f \colon X_{a, b} \to \mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ dönüşümü tanımladığını gösterin. Derecesini ve dallanma noktalarını bulun ve Riemann-Hurwitz formülünü kontrol edin.
3. Bu $a$ ve $b$ için $X_{a, b}$ üzerinde sabit olmayan bir meromorf fonksiyon bulun.
:::

::: exercise exr:hodg-split {level=2}
$\omega$, bir $X$ Riemann yüzeyi üzerinde gerçek bir harmonik diferansiyel olsun.

1. $\alpha = \omega + i \star \omega$'nın, $\operatorname{Re} \alpha = \omega$ olan biricik holomorf diferansiyel olduğunu gösterin.
2. $u$, bir $D$ diski üzerinde gerçek harmonik bir fonksiyon ve $\omega = du$ olsun. Madde 1'i kullanarak $D$ üzerinde gerçek kısmı $u$ olan holomorf bir fonksiyon bulun.
:::

::: exercise exr:hodg-parallelogram {level=2}
1. $\mathbb{C}$ üzerindeki bir iç çarpım uzayında @eq:hodg-parallelogram paralelkenar yasasını ispatlayın.
2. $\mathbb{R}^2$ üzerindeki $\max(|x|, |y|)$ normunun bu yasayı sağlamadığını ve bu normda $(0, 1)$ noktasının $y = 0$ doğrusu üzerinde birden çok en yakın noktası olduğunu gösterin.
:::

::: exercise exr:hodg-sphere {level=2}
$\mathbb{P}^1$ üzerindeki harmonik bir diferansiyelin $0$ olduğunu, $\Omega(\mathbb{P}^1) = 0$'ı kullanmadan gösterin. Buradan $\Omega(\mathbb{P}^1) = 0$ sonucunu çıkarın.
:::

::: exercise exr:hodg-zero-periods {level=2}
$X$ kompakt bir Riemann yüzeyi ve $\alpha \in \Omega(X)$ olsun.

1. $\alpha$'nın bütün periyotları $0$ ise $\alpha = 0$ olduğunu gösterin.
2. $\alpha$'nın bütün periyotlarının gerçek kısımları $0$ ise $\alpha = 0$ olduğunu gösterin.
:::

::: exercise exr:hodg-torus-parts {level=2}
$\mathbb{C}/(\mathbb{Z} + i \mathbb{Z})$ kare simidi üzerinde $\omega = \cos(2 \pi (x + y)) \, dx$ olsun. @thm:hodg-decomposition teoreminin $\omega = h + df + \star dg$ ayrışmasını bulun ve $\| \omega \|^2$ formülünü kontrol edin.
:::

::: exercise exr:hodg-disc {level=2}
1. $n \ge 0$ olmak üzere $z^n \, dz$ formlarının $L^2(\mathbb{D})$ içinde ortogonal olduğunu ve $\| z^n \, dz \|^2 = 2 \pi / (n + 1)$ olduğunu gösterin. Buradan $\mathcal{H}(\mathbb{D})$'nin boyutunun sonsuz olduğu sonucunu çıkarın.
2. $\mathcal{H}(\mathbb{C}) = 0$ olduğunu gösterin. Holomorf bir $f$ için $|f(w)|$'yi, $w$ merkezli büyük bir disk üzerindeki ortalamasıyla sınırlayın.
:::

::: exercise exr:hodg-convex {level=3}
$V$, $\mathbb{R}$ ya da $\mathbb{C}$ üzerinde bir tam iç çarpım uzayı, $C \subseteq V$ kapalı, dışbükey ve boş olmayan bir küme ve $x \in V$ olsun.

1. $C$'nin $x$'e en yakın tek bir $k$ noktası olduğunu gösterin.
2. Bütün $c \in C$ için $\operatorname{Re} \langle x - k, c - k \rangle \le 0$ olduğunu ve $k$'nin, $C$'nin bu özelliği taşıyan biricik noktası olduğunu gösterin.
3. Buradan @thm:hodg-projection teoremini çıkarın.
:::

::: exercise exr:hodg-weyl-functions {level=3}
$U \subseteq \mathbb{C}$ açık ve $V$, $C^\infty_c(U)$'nun $\langle f, g \rangle = \int_U f \bar g \, dA$ iç çarpımına göre tamlaması olsun. $\xi \in V$, bütün $f \in C^\infty_c(U)$ için $\langle \xi, \Delta f \rangle = 0$ olan bir eleman olsun. $U$ üzerinde, $\langle \xi, \varphi \rangle = \int_U u \bar\varphi \, dA$ eşitliğini bütün $\varphi \in C^\infty_c(U)$ için sağlayan harmonik bir $u$ fonksiyonu bulunduğunu gösterin.
:::

::: exercise exr:hodg-real-dimension {level=3}
$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi olsun.

1. @prop:hodg-closed-split ve @exr:hodg-split ile $\dim_{\mathbb{R}} \Omega(X) = 2g$ olduğunu gösterin. Bu, $\dim_{\mathbb{C}} \Omega(X) = g$ olduğunun ikinci bir ispatıdır.
2. $c_1, \dots, c_{2g}$, $H_1(X, \mathbb{Z})$'nin bir tabanı ve $r_1, \dots, r_{2g}$ gerçek sayılar olsun. $\operatorname{Re} \int_{c_j} \alpha = r_j$ eşitliğini bütün $j$'ler için sağlayan tek bir $\alpha \in \Omega(X)$ bulunduğunu gösterin.
:::

::: exercise exr:hodg-genus-zero {level=3}
$X$, cinsi $0$ olan kompakt bir Riemann yüzeyi ve $p \in X$ olsun.

1. @thm:hodg-functions-exist teoremini değil, @thm:hodg-singularities teoremini kullanarak $X$ üzerinde, $p$'de basit bir kutbu olan ve başka kutbu olmayan meromorf bir fonksiyon bulun.
2. Buradan $X$'in $\mathbb{P}^1$'e biholomorf olduğu sonucunu çıkarın.
:::

::: exercise exr:hodg-weyl1940 {level=4 source=weyl1940}
Weyl, $\mathbb{R}^3$'ün açık kümeleri üzerindeki vektör alanlarıyla çalıştı. $G \subseteq \mathbb{R}^3$ açık olsun ve $V$, $G$ içinde kompakt destekli pürüzsüz gerçek vektör alanlarının, $\langle \xi, \eta \rangle = \int_G \xi \cdot \eta$ ile, tamlaması olsun. $G$ içinde kompakt destekli pürüzsüz $f$ ve $v$ için $E$, $\nabla f$ gradyanlarının kapanışı ve $S$, $\nabla \times v$ rotasyonellerinin kapanışı olsun.

1. Ortogonal kapalı alt uzaylarla $V = E \oplus S \oplus H$ olduğunu gösterin.
2. $H$'nin her elemanının $G$ üzerinde diverjansı $0$ ve rotasyoneli $0$ olan pürüzsüz bir alan olduğunu gösterin. $\mathbb{R}^3$'teki yuvarlar üzerinde harmonik fonksiyonlar için ortalama değer teoremini doğru kabul edin.
3. $G = \mathbb{R}^3$ için $H = 0$ olduğunu gösterin.
:::

::: exercise exr:hodg-hilbert1900 {level=4 source=hilbert1900}
Hilbert varlığı, enerjileri infimuma giden bir diziyi izleyerek ispatladı.

1. $[0, 1]$ üzerinde $f(0) = a$ ve $f(1) = b$ olan $C^1$ sınıfından fonksiyonlar arasında $f_n$, $\int_0^1 f_n'(x)^2 \, dx$ enerjileri infimuma giden bir dizi olsun. @eq:hodg-parallelogram ile $(f_n)$'nin düzgün yakınsadığını gösterin ve limiti bulun.
2. @ex:hodg-weierstrass örneğindeki $\varphi_\varepsilon$ fonksiyonlarının $\varepsilon \to 0$ iken düzgün yakınsamadığını gösterin.
3. $\bar{\mathbb{D}}$ üzerinde, çember üzerinde $u = 0$ ve $u(0) = 1$ olan sürekli, parçalı pürüzsüz $u$ fonksiyonlarını ele alın. $u_\varepsilon = \min(1, \log |z| / \log \varepsilon)$ ile, enerjinin infimumunun $0$ olduğunu ve ona ulaşılmadığını gösterin.
:::

::: exercise exr:hodg-compute-dirichlet {level=2 compute=true}
Birim kare üzerinde $u = e^x \cos y$ olsun. Bir kenarında $n = 4, 8, 16, 32$ kare bulunan ızgaralar üzerinde $u$'nun sınır değerleriyle, Go paketi `harmonic`'i ya da @alg:hodg-relax algoritmasına göre kendi yazacağınız bir programı kullanın.

1. $10^{-13}$ toleransı için bir ızgara noktasındaki en büyük hatayı ve tarama sayısını bildirin.
2. $n$ iki katına çıkarıldığında bunlar hangi çarpanlarla değişir?
3. $x^2 - y^2$'nin sınır değerlerinin her ızgara üzerinde neden tam olarak fonksiyonun kendisini verdiğini açıklayın.
:::

::: exercise exr:hodg-lean-projection {level=2 lean=true}
Tam bir gerçek $V$ iç çarpım uzayının kapalı bir $K$ alt uzayı için $K + K^\perp = V$ olduğunu, Lean'de `Submodule.sup_orthogonal_of_hasOrthogonalProjection` ile ispatlayın.

```lean
import Mathlib.Analysis.InnerProductSpace.Projection.Submodule

example {V : Type*} [NormedAddCommGroup V] [InnerProductSpace ℝ V] [CompleteSpace V]
    (K : Submodule ℝ V) (hK : IsClosed (K : Set V)) : K ⊔ Kᗮ = ⊤ := by
  sorry
```
:::
