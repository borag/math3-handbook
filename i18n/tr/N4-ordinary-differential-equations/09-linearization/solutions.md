---
title: Çözümler
source: content/N4-ordinary-differential-equations/09-linearization/solutions.md
source_hash: "79ab2537"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lzn-equilibria
1. Denge noktaları $y = 0$ ve $x - x^3 = 0$ denklemlerini çözer. Bunlar $(0, 0)$, $(1, 0)$ ve $(-1, 0)$ noktalarıdır.
2. $E' = x_2 x_2' + \sin x_1 \, x_1' = x_2 (-\sin x_1) + \sin x_1 \, x_2 = 0$.
3. $\rho = 0.2 / 0.5 = 0.4$ olmak üzere $I' = \beta I (S - \rho)$ olur. Yani $S > 0.4$ olduğu sürece $I$ büyür.
:::

::: answer chk:lzn-linearization
1. $(\sin x + y, x y - y)$ fonksiyonunun Jacobi matrisi $\begin{pmatrix} \cos x & 1 \\ y & x - 1 \end{pmatrix}$ matrisidir ve orijinde $\begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$ olur. Doğrusallaştırma $y_1' = y_1 + y_2$, $y_2' = -y_2$ sistemidir ve bir eyerdir.
2. $(0, 0)$ noktasında matris $\begin{pmatrix} 0 & 1 \\ -1 & -3 \end{pmatrix}$ olur ve $T = -3$, $D = 1$, $T^2 - 4D = 5 > 0$ değerlerini verir. Kararlı bir düğümdür.
3. $A = \operatorname{diag}(-1, 1)$ olduğundan $D\varphi_t(\mathbf{0}) = e^{tA} = \operatorname{diag}(e^{-t}, e^t)$.
:::

::: answer chk:lzn-attracting
1. Evet. Orijindeki Jacobi matrisi $\operatorname{diag}(-1, -2)$ olduğundan $\alpha = -1$ ve teorem her $\mu < 1$ hızını verir.
2. $e^{tA}(0, 1) = (4t e^{-t}, e^{-t})$ vektörünün uzunluğunun karesi $g(t) = (16 t^2 + 1) e^{-2t}$ olur. $g'(t) = -2 e^{-2t} (16 t^2 - 16 t + 1)$ ifadesinden, $t \ge 0$ için maksimum $t = \frac12 + \frac{\sqrt3}{4} \approx 0.933$ noktasındadır ve orada uzunluk $1.520$ olur.
3. $(1, 1)$ noktasındaki Jacobi matrisi $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ matrisidir ve özdeğerleri $\pm i$ olur. Bunların gerçek kısımları negatif değil, $0$'dır.
:::

::: answer chk:lzn-hartman-grobman
1. $(2k\pi, 0)$ noktasında özdeğerler $\pm i$ olduğundan bu noktalar hiperbolik değildir. $((2k + 1)\pi, 0)$ noktasında özdeğerler $\pm 1$ olur ve bu eyerler hiperboliktir.
2. İlk çift için evet: @prop:lzn-one-dimension ispatı $f(x) = -x^3$ için de çalışır, çünkü $T(x) = \frac{1}{2x^2} - \frac{1}{2\delta^2}$ ifadesi $x \to 0$ iken yine sonsuza ıraksar. İkinci çift için hayır: bir eşleniklik, denge noktasına yakınsayan çözümleri denge noktasına yakınsayan çözümlere götürür ve $x' = x$ için $0$ dışında böyle çözüm yoktur.
3. Özdeğerler $3$ (özvektörü $(1, 1)$) ve $-1$ (özvektörü $(1, -1)$) olur. Yani $E^u$, $(1, 1)$ noktasından geçen doğru, $E^s$ ise $(1, -1)$ noktasından geçen doğrudur.
:::

::: answer chk:lzn-stable-manifold
1. Her çözüm $\mathbf{0}$'a yakınsar, yani $W^s(\mathbf{0}) = \mathbb{R}^2$. $\mathbf{0}$ dışındaki her çözüm $t \to -\infty$ iken sınırsızdır, yani $W^u(\mathbf{0}) = \{ \mathbf{0} \}$.
2. @sec:lzn-hartman-grobman kısmındaki çözüm formülüne göre tam olarak $y_0 = -x_0^2/3$ olanlar.
3. $\mathbf{f}$'nin kararlı manifoldu, $-\mathbf{f}$'nin kararsız manifoldudur. $\mathbf{f}$ için ileri zamanda, kararlı manifoldun yakınındaki çözümler ondan uzaklaşır, bu yüzden küçük bir hata büyür. $-\mathbf{f}$ için ileri zamanda ise ona doğru hareket ederler, bu yüzden hata küçük kalır.
:::

::: answer chk:lzn-nonhyperbolic
1. Evet. $V' = 2x(-y - x^3) + 2y(x - y^3) = -2(x^4 + y^4) \le -(x^2 + y^2)^2$ olduğundan $V' \le -V^2$ ve $V(t) \le V_0 / (1 + V_0 t) \to 0$. Doğrusallaştırma bir merkezdir ve karar vermez.
2. $t = 1/(2 \varepsilon r_0^2) = \frac12$ anında.
3. Örneğin $x' = -x^3$, $y' = -y$.
:::

::: answer chk:lzn-bifurcations
1. $r < 0$ için $(\pm\sqrt{-r}, 0)$ olmak üzere iki denge noktası vardır ve Jacobi matrisleri $\operatorname{diag}(\pm 2\sqrt{-r}, -1)$ olur: $(\sqrt{-r}, 0)$ bir eyer, $(-\sqrt{-r}, 0)$ kararlı bir düğümdür. $r = 0$ için tek denge noktası $\mathbf{0}$'dır ve hiperbolik değildir. $r > 0$ için hiç yoktur.
2. Yarıçap $\sqrt{0.25} = 0.5$ ve periyot $2\pi$'dir, çünkü $\theta' = 1$.
3. Denge noktası hiperbolik kalır ve @thm:lzn-hartman-grobman gereğince onun yakınındaki akış, doğrusal kararlı bir odağa eşleniktir. Denge noktasının yakınındaki bir periyodik yörünge, doğrusal odağın bir periyodik yörüngesine gider ve doğrusal odakta böyle bir yörünge yoktur.
:::

## Alıştırmalar

::: solution exr:lzn-jacobians
1. Denge noktaları $(0, 0)$ ve $(\pm 1, 0)$ noktalarıdır ve Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & 0 \end{pmatrix}$ olur. $(0, 0)$ noktasında özdeğerler $\pm 1$'dir, bir eyerdir. $(\pm 1, 0)$ noktalarında matris $\begin{pmatrix} 0 & 1 \\ -2 & 0 \end{pmatrix}$ olur, özdeğerleri $\pm i\sqrt2$'dir ve bir merkezdir.
2. $x = 0$ ise $y = 0$. $x \ne 0$ ise $y = 2 - x$ ve $y(x - 1) = 0$ olur, bu da $(2, 0)$ ve $(1, 1)$ noktalarını verir. Jacobi matrisi $\begin{pmatrix} 2 - 2x - y & -x \\ y & x - 1 \end{pmatrix}$ matrisidir. $(0, 0)$ noktasında $\operatorname{diag}(2, -1)$ olur, bir eyerdir. $(2, 0)$ noktasında $\begin{pmatrix} -2 & -2 \\ 0 & 1 \end{pmatrix}$ olur, özdeğerleri $-2$ ve $1$'dir, bir eyerdir. $(1, 1)$ noktasında $\begin{pmatrix} -1 & -1 \\ 1 & 0 \end{pmatrix}$ olur, özdeğerleri $(-1 \pm i\sqrt3)/2$'dir, kararlı bir odaktır.
3. Denge noktalarında $y = x$ ve $x = x^2$ olduğundan bunlar $(0, 0)$ ve $(1, 1)$ noktalarıdır. Jacobi matrisi $\begin{pmatrix} -2x & 1 \\ 1 & -1 \end{pmatrix}$ matrisidir. $(0, 0)$ noktasında $D = -1$ ve özdeğerler $(-1 \pm \sqrt5)/2$'dir, bir eyerdir. $(1, 1)$ noktasında $T = -3$, $D = 1$ ve özdeğerler $(-3 \pm \sqrt5)/2$'dir, kararlı bir düğümdür.
:::

::: solution exr:lzn-damped-pendulum
$(k\pi, 0)$ noktasındaki Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ -\cos k\pi & -c \end{pmatrix}$ matrisidir. Tek $k$ için matris $\begin{pmatrix} 0 & 1 \\ 1 & -c \end{pmatrix}$ olur ve $D = -1$ olduğundan her $c \ge 0$ için bir eyerdir, yani hiperboliktir. Çift $k$ için matris $\begin{pmatrix} 0 & 1 \\ -1 & -c \end{pmatrix}$ olur ve $T = -c$, $D = 1$, $T^2 - 4D = c^2 - 4$ değerlerini verir. $c = 0$ için bir merkezdir, hiperbolik değildir. $0 < c < 2$ için kararlı bir odak, $c = 2$ için $-1$ çift özdeğerli kararlı dejenere bir düğüm, $c > 2$ için kararlı bir düğümdür; bunlar hiperboliktir.
:::

::: solution exr:lzn-hyperbolic
1. $\mathbf{0}$ noktasındaki Jacobi matrisi $\operatorname{diag}(-1, -2)$ matrisidir. Hiperboliktir ve orijin kararlı bir düğüme eşleniktir; yakındaki bütün çözümleri çeker.
2. Matris $\begin{pmatrix} 0 & 1 \\ 0 & -1 \end{pmatrix}$ matrisidir ve özdeğerleri $0$ ile $-1$'dir. Hiperbolik değildir.
3. $(1, 1)$ noktasındaki matris $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ matrisidir ve özdeğerleri $\pm i$'dir. Hiperbolik değildir.
4. Matris $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ matrisidir, $D = -1$ olduğundan özdeğerleri $(1 \pm \sqrt5)/2$ olan bir eyerdir. Hiperboliktir: $\mathbf{0}$ yakınında akış doğrusal bir eyere eşleniktir ve @thm:lzn-stable-manifold, $\mathbf{0}$'dan geçen bir kararlı ve bir kararsız eğri verir.
:::

::: solution exr:lzn-lotka-volterra
1. Denge noktaları $(0, 0)$ ve $(c/d, a/b)$ noktalarıdır. Jacobi matrisi $\begin{pmatrix} a - b y & -b x \\ d y & -c + d x \end{pmatrix}$ matrisidir. $(0, 0)$ noktasında $\operatorname{diag}(a, -c)$ olur, bir eyerdir. $(c/d, a/b)$ noktasında $\begin{pmatrix} 0 & -bc/d \\ ad/b & 0 \end{pmatrix}$ olur.
2. İkinci matrisin izi $0$, determinantı $ac > 0$ olduğundan özdeğerleri $\pm i\sqrt{ac}$'dir.
3. $H' = \big( d - \frac{c}{x} \big) x (a - by) + \big( b - \frac{a}{y} \big) y (-c + dx) = (dx - c)(a - by) + (by - a)(dx - c) = 0$.
:::

::: solution exr:lzn-competition-rates
1. Jacobi matrisi $\begin{pmatrix} 1 - 2x - ay & -ax \\ -by & 1 - bx - 2y \end{pmatrix}$ matrisidir. $(0, 0)$ noktasında birim matristir, kararsız bir düğümdür. $(1, 0)$ noktasında $\begin{pmatrix} -1 & -a \\ 0 & 1 - b \end{pmatrix}$ olur; $b > 1$ için kararlı bir düğüm, $b < 1$ için bir eyerdir. $(0, 1)$ noktasında $\begin{pmatrix} 1 - a & 0 \\ -b & -1 \end{pmatrix}$ olur; $a > 1$ için kararlı bir düğüm, $a < 1$ için bir eyerdir.
2. İç bölgedeki bir denge noktası $x + ay = 1$, $bx + y = 1$ denklemlerini çözer, yani $x^* = (1 - a)/(1 - ab)$ ve $y^* = (1 - b)/(1 - ab)$. İkisi de ancak ve ancak $1 - a$ ve $1 - b$ sayıları $1 - ab$ ile aynı işaretliyse pozitiftir.
3. $1 - x^* - a y^* = 0$ ve $1 - b x^* - y^* = 0$ olduğundan matris $\begin{pmatrix} -x^* & -a x^* \\ -b y^* & -y^* \end{pmatrix}$ olur; izi $-(x^* + y^*)$, determinantı $x^* y^* (1 - ab)$'dir.
4. $a = b = \frac12$ için $(x^*, y^*) = (\frac23, \frac23)$ olur, $T = -\frac43$, $D = \frac13$ ve $T^2 - 4D = \frac49 > 0$: kararlı bir düğümdür, yani türler birlikte yaşayabilir. $a = b = 2$ için $(x^*, y^*) = (\frac13, \frac13)$ olur ve $D = -\frac13$: bir eyerdir. O zaman $(1, 0)$ ve $(0, 1)$ kararlı düğümlerdir ve @fig:lzn-competition içindeki gibi türlerden biri yok olur.
:::

::: solution exr:lzn-sir-threshold
1. @ex:lzn-sir içindeki gibi, $C = I_0 + S_0 - \rho \ln S_0$ olmak üzere $I + S - \rho \ln S = C$. $S$ azaldığı ve $I' = \beta I (S - \rho)$ olduğu için $I$, $S = \rho$ olduğunda en büyüktür; yani $I_{\max} = C - \rho + \rho \ln \rho$.
2. $S$ azalır ve pozitiftir, dolayısıyla bir $S_\infty \ge 0$ limiti vardır. $R = 1 - S - I$ artar ve sınırlıdır, dolayısıyla $I$'nın da bir limiti vardır ve $R' = \gamma I$ integrallenebilir olduğundan $I(t) \to 0$. $S_\infty$ sıfır olsaydı $-\rho \ln S \to \infty$ olurdu ve bu, $I \ge 0$ ile $I + S - \rho \ln S = C$ eşitliğiyle çelişirdi. Yani $S_\infty > 0$ ve ilk integral $S_\infty - \rho \ln S_\infty = C$ verir.
3. Burada $\rho = 0.4$ ve $C = 1 - 0.4 \ln 0.99 = 1.00402$. O zaman $I_{\max} = C - 0.4 + 0.4 \ln 0.4 = 0.2375$. $s - 0.4 \ln s - C$ üzerinde $s = 0.05$'ten başlayan Newton yöntemi $S_\infty = 0.1059$ verir.
:::

::: solution exr:lzn-stable-manifold
1. $x = x_0 e^t$ ve $y' = -y + x_0^2 e^{2t}$ denkleminden $y = \big( y_0 - \frac{x_0^2}{3} \big) e^{-t} + \frac{x_0^2}{3} e^{2t}$ bulunur.
2. Çözüm, $t \to \infty$ iken ancak ve ancak $x_0 = 0$ ise $\mathbf{0}$'a yakınsar: kararlı küme $y$ eksenidir. $t \to -\infty$ iken ancak ve ancak $y_0 = x_0^2/3$ ise $\mathbf{0}$'a yakınsar: kararsız küme $y = x^2/3$ parabolüdür. $\operatorname{diag}(1, -1)$ matrisinin özvektör doğruları eksenlerdir. $y$ ekseni $E^s$'nin kendisidir ve parabol, $\mathbf{0}$ noktasında $x$ eksenine, yani $E^u$'ya teğettir.
3. $v = y + c x^2$ ile $v' = -y + x^2 + 2c x^2$ olur ve bu, $c = -\frac13$ için $-v = -y - c x^2$ eşitliğine dönüşür. Yani $\mathbf{h}(x, y) = (x, y - x^2/3)$.
:::

::: solution exr:lzn-hopf-polar
1. $w = r^{-2}$ için $w' = -2 r^{-3} r' = -2\mu w + 2$ olur, yani $w = \frac1\mu + \big( r_0^{-2} - \frac1\mu \big) e^{-2\mu t}$ ve
$$ r(t)^2 = \frac{\mu}{1 + (\mu / r_0^2 - 1) e^{-2\mu t}} \to \mu . $$
2. $r = \sqrt{-\mu}$ çemberi bir periyodik yörüngedir. $r' = r(\mu + r^2)$ olduğundan $r$, $r < \sqrt{-\mu}$ için azalır ve $r > \sqrt{-\mu}$ için artar. İçeride, @thm:foe-phase-line gereğince $r \to 0$ olur. Dışarıda $w = r^{-2}$ için $w' = -2\mu w - 2$ olur ve $w$ sonlu zamanda $0$'a ulaşır, yani $r$ patlar.
3. $\mu > 0$ için her $r > 0$ değerinde $r' > 0$ olur ve $\mathbf{0}$ dışındaki her çözüm sonlu zamanda patlar. $\mathbf{0}$ yakınında periyodik yörünge yoktur ve yakındaki çözümler uzaklaşır.
:::

::: solution exr:lzn-saddle-node
1. $y = y_0 e^{-t}$ ve $x = x_0 / (1 + x_0 t)$.
2. $x_0 \ge 0$ için çözüm her $t \ge 0$ için vardır ve $\mathbf{0}$'a yakınsar. $x_0 < 0$ için $t = 1/|x_0|$ anında $-\infty$'a ulaşır. Yani kararlı küme, $x \ge 0$ kapalı yarı düzlemidir ve küçük $x_0 < 0$ için $(x_0, 0)$ noktalarının çözümleri sınırsızdır.
3. Bütün yörüngeler $x$ eksenine yaklaşır. Sağda $\mathbf{0}$'a doğru, solda ondan uzağa hareket ederler. $r > 0$ için $(\sqrt r, 0)$ düğümü sağdan çeker ve $(-\sqrt r, 0)$ eyeri ayırır; $r < 0$ için her çözüm sola doğru hareket eder.
:::

::: solution exr:lzn-flow-derivative
$\varphi_t(x_0, y_0) = \big( x_0 e^{-t}, (y_0 + \frac{x_0^2}{3}) e^t - \frac{x_0^2}{3} e^{-2t} \big)$ ifadesinden
$$ D\varphi_t(x_0, y_0) = \begin{pmatrix} e^{-t} & 0 \\ \frac{2x_0}{3} (e^t - e^{-2t}) & e^t \end{pmatrix} . $$
$x_0 = 0$ için bu $\operatorname{diag}(e^{-t}, e^t) = e^{tA}$ olur. $(1, 0)$ noktasında çözüm için $x(t) = e^{-t}$ olur ve $D\mathbf{f}(\varphi_t(1, 0)) = \begin{pmatrix} -1 & 0 \\ 2e^{-t} & 1 \end{pmatrix}$ olur. $X$'in köşegen elemanları $X_{11}' = -X_{11}$ ve $X_{22}' = X_{22}$ denklemlerini çözer. $c(t) = \frac23 (e^t - e^{-2t})$ elemanı $c' = 2e^{-t} X_{11} + c = 2e^{-2t} + c$ denklemini çözmelidir: gerçekten $c' = \frac23 e^t + \frac43 e^{-2t} = 2e^{-2t} + c$ ve $c(0) = 0$.
:::

::: solution exr:lzn-compute
1. Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ 1 & -0.1 \end{pmatrix}$ matrisidir ve özdeğerleri $\lambda_{u,s} = (-0.1 \pm \sqrt{4.01})/2$, yani $\lambda_u = 0.951249$ ve $\lambda_s = -1.051249$'dur. $(1, \lambda)$ özvektörlerinin normalleştirilmiş hâli $\mathbf{v}_u = (0.72455, 0.68923)$ ve $\mathbf{v}_s = (0.68923, -0.72455)$'tir.
2. $\varepsilon = 10^{-6}$ ve $h = 0.001$ ile kol, ilk en büyük $x = 1.3688$ değerine ulaşır ve orada $H = -0.0592$ olur, sonra geri dönerek en küçük $x = 0.4730$ değerine gelir ve $(1, 0)$ çukuruna spiral çizerek girer. $H' = -0.1 y^2$ olduğundan $H$ değeri bu kol boyunca azalır.
3. Kol, $y = 0$ eksenini önce $x = -1.4631$, sonra $x = 1.5784$, sonra $x = -1.7007$ noktasında keser. Geriye doğru zamanda her iki çukurun çevresinde dışa doğru spiral çizer.
4. $\delta = 0$ için hesaplanan kol eyere geri döner ve en büyük $x$ değeri $\sqrt2 = 1.41421$ ile uyuşur. Paketin testleri bunu $10^{-4}$ hassasiyetle, kol boyunca $H = 0$ olduğunu da $10^{-9}$ hassasiyetle kontrol eder.
:::

::: solution exr:lzn-lean
İlk teorem türevi parçalardan kurar: birinci bileşen için `hasFDerivAt_snd`, ikinci bileşen için `Real.hasDerivAt_sin` ve `hasFDerivAt_fst` ile zincir kuralı `HasDerivAt.comp_hasFDerivAt`; burada $\cos 0 = 1$ çarpanı ortadan kaldırır. `HasFDerivAt.prodMk` iki bileşeni bir araya getirir. İkinci teorem `fderiv` ifadesini `HasFDerivAt.fderiv` ve `simp` ile hesaplar. Dosya Mathlib ile kontrol edildi.

```lean
open ContinuousLinearMap

/-- The pendulum field (x1, x2) ↦ (x2, -sin x1) has at the origin the derivative
(y1, y2) ↦ (y2, -y1), the linear field with matrix [[0, 1], [-1, 0]]. -/
theorem pendulum_hasFDerivAt :
    HasFDerivAt (fun p : ℝ × ℝ => (p.2, -Real.sin p.1))
      ((snd ℝ ℝ ℝ).prod (-(fst ℝ ℝ ℝ))) ((0 : ℝ), (0 : ℝ)) := by
  have h1 : HasFDerivAt (fun p : ℝ × ℝ => Real.sin p.1)
      (Real.cos ((0 : ℝ), (0 : ℝ)).1 • fst ℝ ℝ ℝ) ((0 : ℝ), (0 : ℝ)) :=
    (Real.hasDerivAt_sin _).comp_hasFDerivAt _ hasFDerivAt_fst
  simp only [Real.cos_zero, one_smul] at h1
  exact HasFDerivAt.prodMk hasFDerivAt_snd h1.neg

theorem pendulum_jacobian (y : ℝ × ℝ) :
    fderiv ℝ (fun p : ℝ × ℝ => (p.2, -Real.sin p.1)) ((0 : ℝ), (0 : ℝ)) y = (y.2, -y.1) := by
  rw [pendulum_hasFDerivAt.fderiv]
  simp
```
:::

::: solution exr:lzn-quadratic-form
1. $\varepsilon = -\alpha/2$ ile @lem:lzn-adapted ve normların denkliği gereğince $|e^{tA}| \le C e^{\alpha t / 2}$ olur ve aynısı $e^{tA^\mathsf{T}} = (e^{tA})^\mathsf{T}$ için de geçerlidir. Yani integrant $C^2 e^{\alpha t}$ ile sınırlıdır ve integral yakınsar. $P$ simetriktir ve $\mathbf{y} \ne \mathbf{0}$ için $\mathbf{y}^\mathsf{T} P \mathbf{y} = \int_0^\infty |e^{tA}\mathbf{y}|^2 \, dt > 0$. Son olarak
$$ A^\mathsf{T} P + P A = \int_0^\infty \frac{d}{dt} \big( e^{tA^\mathsf{T}} e^{tA} \big) dt = \Big[ e^{tA^\mathsf{T}} e^{tA} \Big]_0^\infty = -I . $$
2. $\frac{d}{dt} V = \mathbf{y}^\mathsf{T}(A^\mathsf{T} P + PA)\mathbf{y} + 2 \mathbf{y}^\mathsf{T} P \mathbf{r}(\mathbf{y}) \le -|\mathbf{y}|^2 + 2 \lVert P \rVert \, |\mathbf{y}| \, |\mathbf{r}(\mathbf{y})|$ olur ve bu, $|\mathbf{r}(\mathbf{y})| \le |\mathbf{y}| / (4 \lVert P \rVert)$ olan yerlerde en çok $-\frac12 |\mathbf{y}|^2$ eder. $p_1, p_2 > 0$, $P$'nin uç özdeğerleri olmak üzere $p_1 |\mathbf{y}|^2 \le V \le p_2 |\mathbf{y}|^2$ olduğundan $V' \le -V/(2p_2)$ çıkar, yani çözüm bölgede kaldığı sürece $V(t) \le e^{-t/(2p_2)} V(0)$. @thm:lzn-attracting içindeki ilk çıkış argümanı, bölgenin içindeki bir $V$ düzey kümesine uygulanır ve $\mu = 1/(4 p_2)$ ile $C = \sqrt{p_2/p_1}$ için teoremi verir.
3. $P = \begin{pmatrix} a & b \\ b & c \end{pmatrix}$ ile $A^\mathsf{T} P + PA = \begin{pmatrix} -2a & 4a - 2b \\ 4a - 2b & 8b - 2c \end{pmatrix} = -I$ eşitliği $a = \frac12$, $b = 1$, $c = \frac92$ verir. Determinantı $\frac54 > 0$'dır.
:::

::: solution exr:lzn-unstable-not-stable
$E_+$, gerçek kısmı pozitif olan özdeğerlerin genelleştirilmiş özuzaylarının toplamı, $E_-$ ise diğerlerinin toplamı olsun; bunlar $A$ altında değişmez gerçek alt uzaylardır ve $\mathbb{R}^n = E_+ \oplus E_-$ (@thm:jor-decomposition). $\beta > 0$ en küçük pozitif gerçek kısım olsun. @lem:lzn-adapted, $E_+$ üzerinde $-A$'ya ve $E_-$ üzerinde $A$'ya uygulandığında, $E_+$ üzerinde $(A\mathbf{u}, \mathbf{u})_* \ge \frac34 \beta |\mathbf{u}|_*^2$ ve $E_-$ üzerinde $(A\mathbf{v}, \mathbf{v})_* \le \frac14 \beta |\mathbf{v}|_*^2$ olan iç çarpımlar verir. $\mathbb{R}^n$ üzerinde $|\mathbf{u} + \mathbf{v}|_*^2 = |\mathbf{u}|_*^2 + |\mathbf{v}|_*^2$ eşitliğini kullanın. $\mathbf{y} = \mathbf{x} - \mathbf{p} = \mathbf{u} + \mathbf{v}$ yazın ve $|\mathbf{y}|_* \le \delta$ için $\mathbf{r}(\mathbf{y})$'nin bileşenlerinin $|\cdot|_* \le \frac{\beta}{8} |\mathbf{y}|_*$ olacağı şekilde $\delta$ seçin. $V = |\mathbf{u}|_*^2 - |\mathbf{v}|_*^2$ için
$$ V' \ge \tfrac32 \beta |\mathbf{u}|_*^2 - \tfrac12 \beta |\mathbf{v}|_*^2 - \tfrac{\beta}{2} |\mathbf{y}|_*^2 = \beta |\mathbf{u}|_*^2 - \beta |\mathbf{v}|_*^2 = \beta V $$
olur ve bu, $|\mathbf{y}|_* \le \delta$ olduğu sürece geçerlidir. İstenildiği kadar küçük bir $\mathbf{y}_0 \in E_+$ başlangıcı alın. O zaman başlangıçta $V > 0$ olur ve $|\mathbf{y}|_* \le \delta$ olduğu sürece $V(t) \ge e^{\beta t} V(0)$. Orada $V \le |\mathbf{y}|_*^2 \le \delta^2$ olduğundan çözüm $|\mathbf{y}|_* \le \delta$ kümesini terk etmek zorundadır.
:::

::: solution exr:lzn-sinks-conjugate
1. $J = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ olmak üzere $B = -I + 4J$ ve $-I$, $J$ ile değişmelidir. Yani $e^{tB} = e^{-t} e^{4tJ} = e^{-t} R(4t)$.
2. $|\mathbf{h}(\mathbf{y})| = |\mathbf{y}|$ olduğundan $\mathbf{h}$, $\mathbf{0}$'da süreklidir ve başka her yerde de süreklidir. Tersi $\mathbf{z} \mapsto R(4 \ln |\mathbf{z}|)\mathbf{z}$ dönüşümüdür ve o da süreklidir. Ayrıca $\mathbf{h}(e^{-t}\mathbf{y}) = R(-4\ln|\mathbf{y}| + 4t) e^{-t} \mathbf{y} = e^{-t} R(4t) \mathbf{h}(\mathbf{y})$.
3. $\mathbf{h}$, $\mathbf{0}$'da türevlenebilir olsaydı $\mathbf{h}(s\mathbf{e}_1)/s$, $s \to 0^+$ iken yakınsardı. Ama $\mathbf{h}(s\mathbf{e}_1)/s = R(-4 \ln s)\mathbf{e}_1$ birim çemberin etrafında sonsuz kez döner.
:::

::: solution exr:lzn-unstable-manifold
1. $y = y_0 e^t$ ve $x = \big( x_0 - \frac{y_0^2}{3} \big) e^{-t} + \frac{y_0^2}{3} e^{2t}$. $t \to -\infty$ iken çözüm ancak ve ancak $x_0 = y_0^2/3$ ise $\mathbf{0}$'a yakınsar: kararsız küme $x = y^2/3$ eğrisidir. $t \to \infty$ iken ancak ve ancak $y_0 = 0$ ise $\mathbf{0}$'a yakınsar: kararlı küme $x$ eksenidir.
2. Zamanı tersine çevirmek $x' = x - y^2$, $y' = -y$ verir ve $X = y$, $Y = x$ adları $X' = -X$, $Y' = Y - X^2$ verir. Bu, $\lambda = \mu = 1$, $g = 0$ ve $h = -X^2$ için @eq:lzn-planar-saddle denklemidir. $h$ fonksiyonu global olarak Lipschitz değildir, bu yüzden önerme, $4r \le \frac14$ olan $|\mathbf{z}| \le r$ karesi üzerinde $h \circ \boldsymbol{\pi}$ kesmesine ihtiyaç duyar; orada $h$'nin Lipschitz sabiti $2r$'dir. $\psi$ için formül $\psi(\xi) = \int_0^\infty e^{-s} \xi^2 e^{-2s} \, ds = \xi^2/3$ verir.
3. $\mathbf{h}(x, y) = (x - y^2/3, y)$: $u = x - y^2/3$ ile $u' = -x + y^2 - \frac23 y^2 = -u$.
:::

::: solution exr:lzn-hartman-paper
1. Lemma, $A$'nın tersinir olmasını ve modülü $1$ olan özdeğeri bulunmamasını, $\mathbf{F}$'nin de sınırlı, sürekli ve küçük sabitli Lipschitz olmasını ister. $\lambda$, $A$'nın bir özdeğeriyse $e^\lambda$, $e^A$'nın bir özdeğeridir (@thm:jor-decomposition, $A$'yı üçgen bloklara koyar) ve $\operatorname{Re}\lambda \ne 0$ iken $|e^\lambda| = e^{\operatorname{Re} \lambda} \ne 1$.
2. $\mathbf{r}$ yerine, küçük bir yuvara radyal izdüşümle $\mathbf{r} \circ \boldsymbol{\pi}$ alın. Yeni alan, $A$'nınkine yakın bir sabitle global olarak Lipschitz'tir ve onun $1$ zamanlı dönüşümü $e^A \mathbf{x} + \mathbf{F}(\mathbf{x})$ olur; burada sabitlerin değişimiyle $\mathbf{F}(\mathbf{x}) = \int_0^1 e^{(1 - s)A} \mathbf{r}(\boldsymbol{\pi}(\varphi_s(\mathbf{x}))) \, ds$. $\mathbf{F}$ sınırlıdır ve yuvar küçükse Lipschitz sabiti, @thm:cmap-dependence gereğince küçüktür.
3. $\mathbf{g}(u) = e^{-uA} \mathbf{h}(\varphi_u(\mathbf{x}))$ olmak üzere $\mathbf{H}(\varphi_t(\mathbf{x})) = \int_0^1 e^{-sA} \mathbf{h}(\varphi_{s + t}(\mathbf{x})) \, ds = e^{tA} \int_t^{t + 1} \mathbf{g}(u) \, du$. $\mathbf{h}(\varphi_{u + 1}(\mathbf{x})) = e^A \mathbf{h}(\varphi_u(\mathbf{x}))$ olduğundan $\mathbf{g}$'nin periyodu $1$'dir ve $[t, t + 1]$ üzerindeki integral, $[0, 1]$ üzerindeki integrale, yani $\mathbf{H}(\mathbf{x})$'e eşittir. $\mathbf{h} = I + \mathbf{u}$ ve $\mathbf{u}$ sınırlıysa $\mathbf{H} = I + \mathbf{U}$ olur; burada $\mathbf{U}(\mathbf{x}) = \int_0^1 e^{-sA} \big( \varphi_s(\mathbf{x}) - e^{sA}\mathbf{x} + \mathbf{u}(\varphi_s(\mathbf{x})) \big) ds$ sınırlıdır, çünkü sabitlerin değişimiyle $0 \le s \le 1$ için $\varphi_s(\mathbf{x}) - e^{sA}\mathbf{x}$ sınırlıdır. $\mathbf{H}$, $1$ zamanlı dönüşümleri de eşlenik kılar, yani teklik gereğince $\mathbf{H} = \mathbf{h}$.
4. Hayır. $\mathbf{0}$'da türevlenebilir ve türevi $M$ tersinir olan bir $\mathbf{h}$ eşlenikliği olsaydı, $\mathbf{h}(e^{-t}\mathbf{y}) = e^{tB}\mathbf{h}(\mathbf{y})$ eşitliğinin $\mathbf{y} = \mathbf{0}$ noktasında türevi $M e^{-t} = e^{tB} M$ verirdi. O zaman $e^{tB} = e^{-t} I$ olurdu ve bu yanlıştır. Yani doğrusallaştırmanın özdeğerleri, pürüzsüz eşleniklik için değişmezdir ve bir düğümü bir odakla ancak topolojik eşleniklik özdeşleştirebilir.
:::

::: solution exr:lzn-kermack-paper
1. Sabit hızlarla denklemleri $\frac{dx}{dt} = -\kappa x y$, $\frac{dy}{dt} = \kappa x y - l y$ ve $\frac{dz}{dt} = l y$ olur. Bunlar, kesirler yerine sayılar için @eq:lzn-sir denklemleridir ve $\beta$ değeri $\kappa$ ile nüfusun çarpımına eşittir, $\gamma = l$ olur. Eşik yoğunluğu $l / \kappa$'dır ve $\rho = \gamma/\beta$'ya karşılık gelir.
2. $I_0 \to 0$ için denklem $S_\infty - \rho \ln S_\infty = S_0 - \rho \ln S_0$ olur. $S = \rho(1 + u)$ yazın. O zaman $S - \rho \ln S = \rho \big( 1 + u - \ln(1 + u) \big) - \rho \ln \rho = \rho \big( 1 + \frac{u^2}{2} - \frac{u^3}{3} + \dots \big) - \rho\ln\rho$. İkinci mertebeye kadar bu, $u$'nun çift fonksiyonudur, dolayısıyla $u_\infty \approx -u_0$ olur; yani küçük $n$ için $S_0 = \rho + n$ iken $S_\infty \approx \rho - n$.
3. $\int_0^\infty 890 \operatorname{sech}^2(0.2 t - 3.4) \, dt = \frac{890}{0.2} \big[ \tanh(0.2t - 3.4) \big]_0^\infty = 4450 (1 + \tanh 3.4) \approx 8890$.
:::
