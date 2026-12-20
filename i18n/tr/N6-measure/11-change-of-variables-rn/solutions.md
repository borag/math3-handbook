---
title: Çözümler
source: content/N6-measure/11-change-of-variables-rn/solutions.md
source_hash: "d63f4ca5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cvar-linear
1. $\det T = 3 \cdot 2 - 0 \cdot 1 = 6$, bu yüzden alan $6\pi$'dir.
2. $T(x, y) = (x + y)(1, 2)$, bu yüzden görüntü bir doğru üzerindedir ve bir doğru sıfır ölçülü bir kümedir. Burada $\det T = 0$'dır.
3. $m(T(E)) = |{-1}| \, m(E) = m(E)$.
:::

::: answer chk:cvar-cubes
1. $D\varphi(x, y) = \begin{pmatrix} 2x & -2y \\ 2y & 2x \end{pmatrix}$, bu yüzden $\det D\varphi(1, 0.5) = 5$ ve paralelkenarın alanı $5 \cdot 0.16 = 0.8$'dir.
2. Hayır, çünkü $|\psi(x) - \psi(0)| / |x| = |x|^{-1/2}$ sınırlı değildir. Ama $\psi$, her $\{ |x| \ge \frac1k \}$ kümesinde Lipschitz'tir ve bu kümeler $\mathbb{R} \setminus \{0\}$ kümesini örter. $\psi(\{0\})$ görüntüsü bir noktadır, bu yüzden o da sıfır ölçülüdür. Dolayısıyla $\psi$ yine de sıfır ölçülü kümeleri sıfır ölçülü kümelere taşır.
3. $\det D\varphi(x, y) = 4x^2 + 4y^2$ ve bu yalnızca $(0, 0)$ noktasında $0$'dır. Bu yüzden tek kritik nokta $(0, 0)$'dır ve tek kritik değer $0 = \varphi(0, 0)$'dır.
:::

::: answer chk:cvar-theorem
1. $\det D\varphi = 2^n$, bu yüzden $\int f \, dm = 2^n \int f(2x) \, dx$ ve $\int f(2x) \, dx = 2^{-n} \int f \, dm$.
2. Sıfır ölçülü bir $E$ kümesinin $\varphi(E)$ görüntüsü, @cor:cvar-c1-measurable gereğince sıfır ölçülüdür.
3. Hayır. Bu bir $C^1$ bire bir örten dönüşümdür ama tersi olan $y^{1/3}$ fonksiyonunun $0$'da türevi yoktur.
:::

::: answer chk:cvar-polar
1. $\int_0^R \int_0^{2\pi} d\theta \, r \, dr = \pi R^2$.
2. Hiçbir $a$ için olmaz: $0$ yakınında $a < n$, sonsuzda ise $a > n$ gerekir.
3. $\xi_n \mapsto -\xi_n$ yansıması $A$'yı alt yarıya taşır ve ekvatorun üzerindeki koni bir hiperdüzlemde yer alır. Bu yüzden $\sigma(A) = \frac{n \omega_n}{2}$.
:::

::: answer chk:cvar-gaussian
1. $\sigma(S^3) = 2\pi^2 / \Gamma(2) = 2\pi^2$.
2. @prop:cvar-gaussian gereğince $\pi^{3/2}$.
3. $q_3(r)$, bir sabit çarpı $r^2 e^{-r^2/2}$ ifadesidir ve türevi bir sabit çarpı $(2r - r^3) e^{-r^2/2}$ ifadesidir. Bu yüzden $q_3$ en büyük değerini $r = \sqrt2$ noktasında alır.
:::

::: answer chk:cvar-link-p1
1. $\varphi(x) = e^x$ fonksiyonu $(0, 1)$ aralığını $(1, e)$ aralığı üzerine gönderir ve $(\varphi^{-1})'(y) = \frac1y$'dir. Bu yüzden $Y$'nin $(1, e)$ üzerindeki yoğunluğu $\frac1y$'dir.
2. $f_{X+Y}(s) = \int_0^1 \mathbf{1}_{(0, 1)}(s - y) \, dy$ ve bu ifade $[0, 1]$ üzerinde $s$, $[1, 2]$ üzerinde $2 - s$, başka yerlerde $0$'dır.
3. $X^2 + Y^2 = -2 \ln U_1 \le 2 \ln 2$ eşitsizliği ancak ve ancak $U_1 \ge \frac12$ ise sağlanır, bu yüzden olasılık $\frac12$'dir.
:::

## Alıştırmalar

::: solution exr:cvar-three-matrices
Determinantlar $3 \cdot 2 - 1 = 5$, $4 - 4 = 0$ ve $0 + 6 = 6$'dır. Bu yüzden @thm:cvar-linear gereğince alanlar $5$, $0$ ve $6$'dır.
:::

::: solution exr:cvar-image-ball
@thm:cvar-linear gereğince $m(T(B(0, 1))) = 2 \omega_3 = \frac{8\pi}{3}$ olur. $\det T^{-1} = -\frac12$ olduğundan $m(T^{-1}(B(0, 1))) = \frac{2\pi}{3}$ olur.
:::

::: solution exr:cvar-ellipsoid
Elipsoit, kapalı birim yuvar $\overline{B}$ ve $T(x, y, z) = (ax, by, cz)$ için $T(\overline{B})$ kümesidir. Küre sıfır ölçülüdür, bu yüzden @thm:cvar-linear gereğince hacim $abc \, \omega_3 = \frac43 \pi abc$'dir.
:::

::: solution exr:cvar-power-ball3
$n = 3$ ve $3 \omega_3 = 4\pi$ ile @prop:cvar-power-integrable gereğince fonksiyon ancak ve ancak $a < 3$ ise integrallenebilirdir ve integral $\frac{4\pi}{3 - a}$ olur.
:::

::: solution exr:cvar-normal-ratio
$\{ y \ne 0 \}$ üzerinde $\varphi(x, y) = (x / y, y)$ olsun. Tersi $(z, y) \mapsto (zy, y)$ ve $|\det D\varphi^{-1}| = |y|$'dir. @prop:cvar-density gereğince $(X / Y, Y)$ çiftinin yoğunluğu $\frac{1}{2\pi} e^{-(z^2 + 1) y^2 / 2} |y|$'dir. $y$ üzerinden integral alın:
$$ f(z) = \frac{2}{2\pi} \int_0^\infty e^{-(1 + z^2) y^2 / 2} \, y \, dy = \frac{1}{\pi (1 + z^2)} , $$
bu Cauchy yoğunluğudur.
:::

::: solution exr:cvar-cantor-image
$c$ sürekli ve artandır, $c(0) = 0$ ve $c(1) = 1$'dir, bu yüzden $c([0, 1]) = [0, 1]$ olur. Bir $x \notin K$ noktası, $a \in K$ olan çıkarılmış bir $(a, b)$ aralığında yer alır ve $c$, $[a, b]$ üzerinde sabittir, bu yüzden $c(x) = c(a)$ olur. Böylece $m(K) = 0$ olmasına rağmen $c(K) = [0, 1]$ olur. Bu, @thm:cvar-lipschitz-null ile çelişmez: $c$'nin Lipschitz olmadığını gösterir.
:::

::: solution exr:cvar-gaussian-moments
Fonksiyon radyaldir, bu yüzden @eq:cvar-radial gereğince integral $n \omega_n \int_0^\infty r^{n - 1 + k} e^{-r^2} \, dr$ olur. $0$ yakınında $e^{-r^2}$ çarpanı $1$'e yakındır, bu yüzden $n - 1 + k \le -1$, yani $k \le -n$ olduğunda integral sonsuzdur. $k > -n$ için @prop:cvar-sphere-area ispatındaki gibi $t = r^2$ koyun. İntegral $\frac12 \Gamma(\frac{n + k}{2})$ olur ve $n \omega_n = 2\pi^{n/2} / \Gamma(\frac n2)$ formülü verir. $n = 3$ ve $k = -1$ için sonuç $\pi^{3/2} \Gamma(1) / \Gamma(\frac32) = \pi^{3/2} / (\frac12 \sqrt\pi) = 2\pi$'dir.
:::

::: solution exr:cvar-lower-dimension
$x \in \mathbb{R}^k$ ve $t \in \mathbb{R}^{n-k}$ için $\Phi(x, t) = \psi(x)$ olsun. $\Phi$, $\mathbb{R}^n$ üzerinde $C^1$'dir ve $\psi(\mathbb{R}^k)$, sıfır ölçülü $\mathbb{R}^k \times \{0\}$ kümesinin görüntüsüdür. Bu yüzden @cor:cvar-c1-measurable gereğince sıfır ölçülüdür.
:::

::: solution exr:cvar-compute
Program şunları verdi:

| $k$ | `ImageArea(k)` | `Quadrature(k)` |
| --- | --- | --- |
| $10$ | $5.850000$ | $5.660000$ |
| $100$ | $5.663700$ | $5.666600$ |
| $1000$ | $5.666625$ | $5.666666$ |

İkisi de $\frac{17}{3} \approx 5.666667$ değerine yakınsar. Orta nokta kuralı, her karede $x^2$ ya da $y^2$ için alanın $\frac{h^2}{12}$ katı kadar eksik kalır, bu yüzden `Quadrature(k)` tam olarak $\frac{17}{3} - \frac{2}{3k^2}$'dir. Sayım yalnızca $\varphi(Q)$'nun sınırıyla kesişen karelerde hata yapar.
:::

::: solution exr:cvar-lean
`MeasureTheory.Measure.integral_comp_mul_left` teoremi $\int g(ax) \, dx = |a^{-1}| \int g$ der. Bunu Lean 4.36.0 ve Mathlib ile kontrol ettik.

```lean
import Mathlib.MeasureTheory.Measure.Haar.NormedSpace
import Mathlib.MeasureTheory.Function.Jacobian

open MeasureTheory

theorem integral_comp_two_mul (f : ℝ → ℝ) :
    ∫ x : ℝ, f (2 * x) = (1 / 2) * ∫ x : ℝ, f x := by
  rw [Measure.integral_comp_mul_left, smul_eq_mul]
  norm_num

#check @MeasureTheory.integral_image_eq_integral_abs_det_fderiv_smul
```

`#check`, ölçülebilir bir `s` kümesi ve `s` üzerinde bire bir olan bir `f` dönüşümü için teoremi yazdırır. Burada `s` içindeki her noktada, `s` içinde `f' x` türevi vardır. Teorem, `g`'nin `f '' s` üzerindeki integralinin, `|(f' x).det| • g (f x)` ifadesinin `s` üzerindeki integraline eşit olduğunu söyler. Türevin sürekli olmasını istemez.
:::

::: solution exr:cvar-fold
$\varphi(E) = [0, 1]^2$ kümesinin ölçüsü $1$'dir ama $\int_E 2|y| \, dm = 2$'dir. $E^+ = [0, 1] \times (0, 1]$ ve $E^- = [0, 1] \times [-1, 0)$ olsun. $\{ y > 0 \}$ açık kümesinde $\varphi$, tersi $(u, v) \mapsto (u, \sqrt v)$ olan ve $\{ v > 0 \}$ kümesi üzerine giden bir $C^1$ difeomorfizmadır. Aynısı $\{ y < 0 \}$ için $-\sqrt v$ ile geçerlidir. @thm:cvar-change-of-variables gereğince $m(\varphi(E^+)) = \int_{E^+} |\det D\varphi| \, dm = 1$ ve aynısı $E^-$ için de geçerlidir. İki görüntü de $[0, 1] \times (0, 1]$'dir. Bu yüzden sıfır ölçülü $\{ v = 0 \}$ doğrusunun dışında $N = \mathbf{1}_{\varphi(E^+)} + \mathbf{1}_{\varphi(E^-)}$ olur ve $\int N \, dm = 2 = \int_E |\det D\varphi| \, dm$. İntegral, $\varphi(E)$'nin her noktasını, $\varphi$ o noktaya kaç kez ulaşıyorsa o kadar sayar.
:::

::: solution exr:cvar-injective
$U' = \{ \det D\varphi \ne 0 \}$ kümesi açıktır. Ters fonksiyon teoremi (@thm:inverse-function) gereğince ve $\varphi$ bire bir olduğundan $\varphi(U')$ açıktır ve $\varphi : U' \to \varphi(U')$ bir $C^1$ difeomorfizmadır. @thm:cvar-sard gereğince $\varphi(U \setminus U')$ sıfır ölçülüdür. Bu yüzden şu eşitlikler geçerlidir:
$$ \int_{\varphi(U)} f \, dm = \int_{\varphi(U')} f \, dm = \int_{U'} (f \circ \varphi) |\det D\varphi| \, dm = \int_U (f \circ \varphi) |\det D\varphi| \, dm . $$
Örneğin $\mathbb{R}$ üzerinde $\varphi(x) = x^3$ için $\varphi'(0) = 0$'dır.
:::

::: solution exr:cvar-sphere-uniform
$I \subseteq (0, \infty)$ ve $A \subseteq S^{n-1}$ Borel kümeleri olsun. @thm:cvar-polar gereğince şu eşitlik geçerlidir:
$$ \mathbb{P}(|X| \in I, \ X / |X| \in A) = (2\pi)^{-n/2} \, \sigma(A) \int_I e^{-r^2/2} r^{n-1} \, dr . $$
Bu, $A$'nın bir fonksiyonu ile $I$'nın bir fonksiyonunun çarpımıdır, bu yüzden $|X|$ ve $X / |X|$ bağımsızdır. $I = (0, \infty)$ alınırsa ifade $c \, \sigma(A)$ olur ve $A = S^{n-1}$ için $c = 1 / \sigma(S^{n-1})$ bulunur.
:::

::: solution exr:cvar-sphere-moments
Uzunlukları koruyan doğrusal bir $R$ için, gösterge fonksiyonu olan $g$'lerde $\int g \circ R \, d\sigma = \int g \, d\sigma$ olur ve bu her integrallenebilir $g$ için de geçerlidir. $i \ne j$ için, $\xi_i$'nin işaretini değiştiren yansıma $\xi_i \xi_j$ ifadesini $-\xi_i \xi_j$ yapar, bu yüzden integral $0$'dır. İki koordinatın yer değiştirmesi, $\xi_i^2$ integrallerinin eşit olduğunu gösterir. Toplamları $\int_{S^{n-1}} |\xi|^2 \, d\sigma = \sigma(S^{n-1}) = n \omega_n$ olduğundan her biri $\omega_n$'dir. @eq:cvar-polar gereğince şunu buluruz:
$$ \int_{B(0, 1)} x_1^2 \, dm = \int_0^1 \Big( \int_{S^{n-1}} r^2 \xi_1^2 \, d\sigma \Big) r^{n-1} \, dr = \omega_n \int_0^1 r^{n+1} \, dr = \frac{\omega_n}{n + 2} . $$
$n = 1$ için bu $\frac23 = \int_{-1}^1 x^2 \, dx$'tir ve $n = 2$ için $\frac{\pi}{4} = \int_0^1 \int_0^{2\pi} r^2 \cos^2\theta \, d\theta \, r \, dr$'dir.
:::

::: solution exr:cvar-jacobi1841
Zincir kuralı gereğince $D(\varphi \circ \psi)(x) = D\varphi(\psi(x)) \, D\psi(x)$ ve bir çarpımın determinantı determinantların çarpımıdır (@thm:det-product).

$x' \in \mathbb{R}^{n-1}$ olmak üzere $\varphi(x', t) = (x', h(x', t))$ için $\det D\varphi = \partial_t h$'dir. $x'$'yi sabitleyin. $\varphi$ bir difeomorfizma olduğundan $t \mapsto h(x', t)$ dönüşümü, $U_{x'}$ kesitini $V_{x'}$ kesiti üzerine götüren bir $C^1$ difeomorfizmadır. $n = 1$ durumu gereğince şu eşitlik geçerlidir:
$$ \int_{V_{x'}} f(x', y) \, dy = \int_{U_{x'}} f(x', h(x', t)) \, |\partial_t h(x', t)| \, dt . $$
$x'$ üzerinden integral alın ve her iki tarafta Tonelli teoremini kullanın.
:::

::: solution exr:cvar-lax1999
$F(t) = \int_{-\infty}^t f$ olsun ve $f$, $[-S, S]$ dışında $0$ olacak şekilde $S \ge R$ alın. O zaman $(F \circ \varphi)' = (f \circ \varphi) \varphi'$ ve $|x| > S$ için $f(\varphi(x)) = f(x) = 0$'dır. Bu yüzden şu eşitlikler geçerlidir:
$$ \int f(\varphi(x)) \varphi'(x) \, dx = F(\varphi(S)) - F(\varphi(-S)) = F(S) - F(-S) = \int f(y) \, dy . $$
Verilen $\varphi$ için $\varphi'(\pm 1) = 1$'dir, bu yüzden $\varphi$, $C^1$'dir. $\varphi(x) = 0$ olması $x = 0$ noktasında ve $3(1 - x^2)^2 = 1$ olan $x = \pm \sqrt{1 - 1/\sqrt{3}} \approx \pm 0.650$ noktalarında gerçekleşir. Orada $\varphi'(0) = -2$ ve $\varphi' = 4\sqrt{3} - 4 \approx 2.93$'tür. $+$, $-$, $+$ işaretleri toplamda $1$ eder. $\varphi'$ yerine $|\varphi'|$ alınırsa, $0$ yakınındaki her değer $3$ kez sayılırdı. Demek ki $|\det|$ ile yazılan formül bire bir bir dönüşüm ister, $\det$ ile yazılan formül istemez.
:::
