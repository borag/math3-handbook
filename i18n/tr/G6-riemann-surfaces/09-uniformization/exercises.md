---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/09-uniformization/exercises.md
source_hash: "a2828a7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:unfm-automorphisms {level=1}
1. $\mathbb{C}$'nin $T(z) = z + 1$ ile değişmeli olan bütün otomorfizmalarını bulun.
2. $\mathbb{C} \setminus \{ 0 \}$'ın bütün otomorfizmalarını bulun. $z \mapsto e^{2 \pi i z}$ örtü dönüşümünü ve @thm:unfm-quotients teoreminin 3. maddesinin ispatını kullanın.
:::

::: exercise exr:unfm-green-examples {level=1}
1. $a \in \mathbb{D}$, $a \neq 0$ için $G_a(0)$'ı bulun. $t > 0$ olan her $G_a = t$ seviye eğrisinin bir çember olduğunu gösterin.
2. $\mathbb{C} \setminus (- \infty, 0]$'ın $1$ kutuplu Green fonksiyonunu bulun.
:::

::: exercise exr:unfm-curvature-examples {level=1}
Şu metriklerin eğriliğini bulun.

1. Gerçek $a$ için $\mathbb{C} \setminus \{ 0 \}$ üzerinde $|z|^a \, |dz|$.
2. $\mathbb{C}$ üzerinde $e^{|z|^2} \, |dz|$.
3. $z = x + iy$ olmak üzere $|x| < \frac{\pi}{2}$ şeridi üzerinde $\frac{|dz|}{\cos x}$.
:::

::: exercise exr:unfm-classify {level=1}
Şu yüzeylerin her birini hangi model örter?

1. $\mathbb{D} \setminus \{ 0 \}$.
2. $\mathbb{C} \setminus \mathbb{Z}$.
3. $\mathbb{P}^2$'deki pürüzsüz $x^4 + y^4 + z^4 = 0$ düzlem kuartiği.
4. $\mathbb{C}^2$'deki $xy = 1$ eğrisi.
:::

::: exercise exr:unfm-plane-not-disc {level=2}
$\mathbb{C}$ ile $\mathbb{D}$'nin biholomorf olmadığını, tam fonksiyonlar için Liouville teoremini kullanmadan üç yoldan ispatlayın:

1. Green fonksiyonlarıyla;
2. otomorfizmalarla: $\mathbb{C}$'nin sabit noktası olmayan herhangi iki otomorfizmasının değişmeli olduğunu ve bunun $H$ için yanlış olduğunu gösterin;
3. metriklerle: $\mathbb{C}$'nin her otomorfizmasının izometrisi olduğu, $\mathbb{C}$ üzerinde bir konform metrik bulunmadığını gösterin.
:::

::: exercise exr:unfm-smooth-subharmonic {level=2}
1. $u$, $X$ üzerinde her haritada $\Delta u \geq 0$ olan pürüzsüz bir gerçek fonksiyon olsun. $u$'nun alt harmonik olduğunu gösterin. Kapalı bir $B$ koordinat diski için $u - u_B + \varepsilon |z|^2$'ye bakın.
2. $f$, $X$ üzerinde holomorf olsun. Bir haritada $\Delta \log(1 + |f|^2)$'yi hesaplayın.
3. Buradan, kompakt bir Riemann yüzeyi üzerindeki holomorf fonksiyonların sabit olduğu sonucunu yeniden çıkarın.
:::

::: exercise exr:unfm-no-green {level=2}
Şu yüzeylerin Green fonksiyonu olmadığını @thm:unfm-green teoremini kullanmadan gösterin.

1. Kompakt bir Riemann yüzeyi. Minimuma bakın.
2. $\mathbb{C}$ düzlemi. Pozitif bir $h$'yi $\log(R/|z|)$ ile karşılaştırın.
:::

::: exercise exr:unfm-flat-cylinder {level=2}
$X = \mathbb{C} \setminus \{ 0 \}$, örtü dönüşümü $\pi(z) = e^z$ ile alınsın.

1. $X$ üzerinde $\pi^* m = |dz|$ olan $m$ konform metriğini bulun.
2. $|w| = r$ çemberinin uzunluğunu ve $1 < |w| < R$ halkasının alanını bulun. $X$ bu metrikle neye benzer?
3. Madde 1'i $z \mapsto e^{2 \pi i z}$ örtü dönüşümü için yineleyin. Bu, hiperbolik olmayan yüzeyler için @thm:unfm-curvature-metric teoreminin 2. maddesi hakkında ne söyler?
:::

::: exercise exr:unfm-constant-maps {level=2}
1. $X$, $\mathbb{P}^1$'e biholomorf olmayan bir Riemann yüzeyi olsun. Her $\mathbb{P}^1 \to X$ holomorf dönüşümünün sabit olduğunu gösterin.
2. Bir simitten cinsi $g \geq 2$ olan kompakt bir yüzeye giden her holomorf dönüşümün sabit olduğunu gösterin.
:::

::: exercise exr:unfm-hyperbolic-maps {level=2}
1. $f \colon X \to Y$, hiperbolik metrikleriyle alınan hiperbolik yüzeyler arasında holomorf bir dönüşüm olsun. $X$'teki her parçalı pürüzsüz $\gamma$ yolu için $f \circ \gamma$'nın uzunluğunun en çok $\gamma$'nın uzunluğu kadar olduğunu gösterin.
2. $\mathbb{D} \setminus \{ 0 \}$'ın hiperbolik metriğinin $\frac{|dw|}{|w| \log(1/|w|)}$ olduğunu gösterin.
3. $|w| = r$ çemberinin bu metrikteki uzunluğunu ve $r \to 0$ iken limitini bulun.
:::

::: exercise exr:unfm-prove-perron {level=3}
@thm:unfm-perron teoremini ispatlayın. $\mathcal{F}$, $W$ üzerinde zarfı $s$ olan bir Perron ailesi ve $B \subset W$ kapalı bir koordinat diski olsun.

1. $x_0 \in \operatorname{int} B$ için $\mathcal{F}$'de, $\operatorname{int} B$ üzerinde harmonik olan ve $x_0$'daki limiti $s(x_0)$ olan artan bir dizi bulun.
2. $s(x_0) < \infty$ olsun. Dizinin $w$ limitinin $\operatorname{int} B$'nin tamamında $s$ olduğunu gösterin.
3. İspatı tamamlayın.
:::

::: exercise exr:unfm-prove-uniformization {level=3}
$X$, Green fonksiyonları olan basit bağlantılı bir Riemann yüzeyi olsun. $X$'in $\mathbb{D}$'ye biholomorf olduğunu ispatlayın.

1. $|f_p| = e^{-G_p}$ olan $f_p \colon X \to \mathbb{D}$'yi kurun.
2. $p \neq q$ için $G_p(q) = G_q(p)$ olduğunu gösterin.
3. $f_p$'nin birebir olduğunu gösterin ve ispatı tamamlayın.
:::

::: exercise exr:unfm-prove-picard {level=3}
1. @thm:unfm-picard teoremini ispatlayın.
2. $f$, $f \circ f$'nin sabit noktası olmayan bir tam fonksiyon olsun. $b \neq 0$ olmak üzere $f(z) = z + b$ olduğunu gösterin. $h(z) = \frac{f(f(z)) - z}{f(z) - z}$'ye bakın.
:::

::: exercise exr:unfm-curvature-comparison {level=3}
1. $\lambda \, |dz|$, $\mathbb{D}$ üzerinde her noktadaki eğriliği $K \leq -1$ olan bir konform metrik olsun. $\lambda(z) \leq \frac{2}{1 - |z|^2}$ olduğunu gösterin. $r < 1$ için $\lambda$'yı $|z| < r$ üzerinde $\lambda_r(z) = \frac{2r}{r^2 - |z|^2}$ ile, $\lambda/\lambda_r$'nin bir maksimumunda karşılaştırın.
2. $X$ kompakt olsun. $X$'in, sabit eğriliği $-1$ olan en çok bir konform metriği olduğunu gösterin.
:::

::: exercise exr:unfm-exhaustion {level=4 source=koebe1907}
$X$, Green fonksiyonları olan basit bağlantılı $\Omega_1 \subset \Omega_2 \subset \cdots$ açık kümelerinin birleşimi olsun. Koebe, $X$'ten giden dönüşümü, $\Omega_n$ kümelerinden giden dönüşümlerin bir limiti olarak buldu. $p \in \Omega_1$ olsun ve $z$, $z(p) = 0$ olan bir harita olsun.

1. $f_n(p) = 0$ ve $\frac{d f_n}{dz}(p) = 1$ olan $f_n \colon \Omega_n \to \{ |w| < R_n \}$ biholomorf dönüşümlerinin var olduğunu ve $R_1 \leq R_2 \leq \cdots$ olduğunu gösterin.
2. $|\zeta| < R$ üzerinde $F(0) = 0$ ve $F'(0) = 1$ olan birebir bir $F$ holomorf fonksiyonu $|F(\zeta)| \leq \frac{R^2 |\zeta|}{(R - |\zeta|)^2}$'yi sağlar. Bunu ispatlamadan kullanabilirsiniz. $(f_n)$'nin bir alt dizisinin $X$ üzerinde, kompakt kümeler üzerinde düzgün olarak, birebir bir $f$ holomorf fonksiyonuna yakınsadığını gösterin.
3. $X$'in $\mathbb{C}$'ye ya da $\mathbb{D}$'ye biholomorf olduğunu gösterin.
:::

::: exercise exr:unfm-algebraic-functions {level=4 source=poincare1883}
Poincaré'nin 1883 tarihli teoremi, $x$'in çok değerli bir $y$ fonksiyonunu, üçüncü bir değişkenin iki tek değerli fonksiyonuyla yazar. $F(x, y)$, $y$'ye göre derecesi pozitif olan indirgenemez bir polinom olsun ve $X$, onun @thm:brc-algebraic-function teoremindeki yüzeyi olsun.

1. Bir $M$ modelinin ve $M$ üzerinde $F(x(t), y(t)) = 0$ olan $x(t)$, $y(t)$ meromorf fonksiyonlarının var olduğunu gösterin. Bunların, $M$'nin sabit noktasız etki eden bir $\Gamma \cong \pi_1(X)$ otomorfizmalar grubu altında değişmez olduğunu gösterin.
2. $X$'in cinsi $0$ ise ve cinsi $1$ ise $x(t)$ ve $y(t)$ ne tür fonksiyonlardır?
3. $X$'in cinsi $g \geq 2$ olsun ve $x(t)$, $y(t)$, $\mathbb{C}$ üzerinde $F(x(t), y(t)) = 0$ olan meromorf fonksiyonlar olsun. İkisinin de sabit olduğunu gösterin.
:::

::: exercise exr:unfm-compute {level=2 compute=true}
`uniformize` paketinin `Green` fonksiyonunu $10^{-9}$ toleransıyla kullanın.

1. $n = 80$ olsun. $(\frac{1}{2}, 0)$ noktasındaki değeri birim disk için ve karenin tamamı için bulun. Yöntemin hatası farkıyla, ikinci değer neden daha büyük olmalıdır?
2. Izgaranın adımını uzunluk birimi alın; böylece birim diskin yarıçapı $n/2$ olur. $n = 20$, $40$ ve $80$ için, diskin merkezden dört adım uzaktaki değerlerini bulun. $\mathbb{C}$'nin hangi özelliğini görüyorsunuz?
:::

::: exercise exr:unfm-lean {level=2 lean=true}
$\exp$'in $\mathbb{C}$'den $\mathbb{C} \setminus \{ 0 \}$'a bir örtü dönüşümü olduğunu Lean'de gösterin ve liflerini bulun. Birinci ifade Mathlib'dedir.

```lean
import Mathlib.Analysis.Complex.CoveringMap

example : IsCoveringMap
    (fun z : ℂ ↦ (⟨Complex.exp z, z.exp_ne_zero⟩ : {z : ℂ // z ≠ 0})) := by
  sorry

example (z w : ℂ) : Complex.exp z = Complex.exp w ↔
    ∃ n : ℤ, z = w + n * (2 * Real.pi * Complex.I) := by
  sorry
```
:::
