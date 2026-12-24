---
title: Çözümler
source: content/N4-ordinary-differential-equations/11-phase-plane/solutions.md
source_hash: "98085492"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:phpl-portraits
1. Denge noktalarında $y = 0$ ve $x(x - 1) = 0$ olur, yani denge noktaları $(0, 0)$ ve $(1, 0)$'dır. Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ -1 + 2x & 0 \end{pmatrix}$'tir. $(1, 0)$ noktasında özdeğerler $\pm 1$'dir, bu bir eyerdir. $(0, 0)$ noktasında özdeğerler $\pm i$'dir. Sistem $V = \frac12 x^2 - \frac13 x^3$ ile korunumludur ve $V''(0) = 1 > 0$ olduğundan @cor:phpl-minimum gereğince $(0, 0)$ bir merkezdir.
2. Hayır. Çözüm $\mathbf{p}$ noktasından iki farklı zamanda geçiyorsa periyodiktir ve ikinci geçişten sonra, birinci geçişin ardından çizdiği yayı yineler. Bu yüzden $\mathbf{p}$ yakınında yörünge, teğeti $\mathbf{f}(\mathbf{p})$ olan tek bir yaydır, kesişen iki yay değildir. Sekiz şekli ancak bir denge noktasından geçerek olur ve o zaman @fig:phpl-potential içindeki gibi üç yörüngeden oluşur.
3. $\mathbf{f}(\frac12, 1) = (1, \frac12 - \frac18 - \frac14) = (1, \frac18)$, yani sağa ve biraz yukarıya doğru.
:::

::: answer chk:phpl-nullclines
1. $x'$ için sıfır eğimli eğri $y = x^2$ parabolüdür, $y'$ için olan $x = 2$ doğrusudur. Bunlar tek denge noktası olan $(2, 4)$ noktasında kesişir.
2. Her iki doğrunun üstünde $x + 2y > 3$ ve $x + y > 2$ olur, dolayısıyla $x' < 0$ ve $y' < 0$ olur: alan aşağıya ve sola doğru bakar.
3. $\mathbf{f}(2, 5) = \mathbf{0}$. $\mathbf{x}(t) \to \mathbf{p}$ ise $\mathbf{x}' = \mathbf{f}(\mathbf{x}) \to \mathbf{f}(\mathbf{p})$ olur ve limiti sıfırdan farklı bir türev $\mathbf{x}$'i sınırsız yapar.
:::

::: answer chk:phpl-conservative
1. $V'(x) = x - x^3$ olduğundan $V(x) = \frac12 x^2 - \frac14 x^4$ olur. Denge noktaları $(0, 0)$ ve $(\pm 1, 0)$'dır. $V''(x) = 1 - 3x^2$ olduğundan @cor:phpl-minimum gereğince $(0, 0)$ bir merkezdir, @thm:phpl-energy gereğince $(\pm 1, 0)$ noktaları özdeğerleri $\pm\sqrt2$ olan eyerlerdir.
2. Kararlı bir odağın yakınındaki bütün yörüngeler ona yakınsar ve $E$ bunların üzerinde sabittir. Bu durumda $E$, $\mathbf{p}$'nin bütün bir komşuluğunda $E(\mathbf{p})$'ye eşit olurdu. O zaman $\partial E / \partial y = y$ bir açık küme üzerinde sıfır olurdu, bu ise yanlıştır. @thm:phpl-energy içindeki simetri ikinci bir neden verir: kararlı odağı kararsız bir odağa çevirirdi.
3. $V(x) = 2x^2 + \frac14 x^4$ için $V''(0) = 4$ olur, dolayısıyla küçük salınımların periyodu $2\pi / \sqrt4 = \pi$'dir.
:::

::: answer chk:phpl-lotka-volterra
1. Burada $a = 3$, $b = 1$, $c = 2$ ve $d = \frac12$ olduğundan $\mathbf{p} = (c/d, a/b) = (4, 3)$ olur. Her çevrim boyunca $y$'nin ortalaması $3$'tür.
2. Bir maksimumda $x' = 0$ olur, yani $y = a/b$ olur. Çevrim üzerinde $y < a/b$ iken $x$ artar, $y > a/b$ iken azalır. Dolayısıyla maksimum, çevrimin $y = a/b$ doğrusu üzerinde ve $\mathbf{p}$'nin sağında kalan noktasıdır.
3. $H(x, y) = \varphi(x) + \psi(y)$ olup $\varphi(x) = d x - c \log x \ge \varphi(c/d)$ ve $y \to 0$ iken $\psi(y) = b y - a \log y \to \infty$ olur. $y(t) \to 0$ olsaydı $H(x(t), y(t)) \to \infty$ olurdu, oysa $H$ çözüm boyunca sabittir.
:::

::: answer chk:phpl-index
1. $\mathbf{f}(\gamma(s)) = (\cos 2\pi s, -\sin 2\pi s)$ vektörünün sürekli açısı $-2\pi s$'dir, dolayısıyla indis $-1$'dir.
2. $0$. İndis $0$ olmasaydı @cor:phpl-index-disc, $D$ içinde $\mathbf{f}$'nin bir sıfırını verirdi.
3. $\gamma$'nın hiçbir noktasında $\mathbf{f}$ ve $\mathbf{g}$ zıt yönlere bakmaz, çünkü o zaman $\mathbf{f} \cdot \mathbf{g} < 0$ olurdu. Bu yüzden @thm:phpl-index-homotopy teoreminin 2. maddesi uygulanır.
:::

::: answer chk:phpl-equilibrium-index
1. $\det \begin{pmatrix} 2 & 1 \\ 1 & -3 \end{pmatrix} = -7 < 0$ olduğundan @prop:phpl-index-types gereğince indis $-1$'dir.
2. Hayır. @thm:phpl-orbit-encloses gereğince bir kapalı yörünge, indisleri toplamı $1$ olan denge noktalarını çevreler, oysa eyerlerin indisleri toplamı $0$, $-1$ ya da $-2$'dir.
3. Her birinin indisi $\pm 1$'dir. İndisi $+1$ olanların sayısı $n_+$, indisi $-1$ olanların sayısı $n_-$ ise $n_+ + n_- = 3$ ve $n_+ - n_- = 1$ olur, dolayısıyla yalnızca biri eyerdir.
:::

::: answer chk:phpl-dulac
1. Hayır. Diverjans $3x^2 + 3y^2$'dir, bu ifade $\ge 0$'dır ve yalnızca $\mathbf{0}$'da sıfır olur. Dolayısıyla $B = 1$ düzlemde bir Dulac fonksiyonudur ve @thm:phpl-dulac uygulanır.
2. $x' = y$, $y' = x$ sistemi, $V(x, y) = -x y$ için $-\nabla V$'dir. $x' = y$, $y' = -x$ sistemi bir gradyan sistemi değildir: $-V_x = y$ ve $-V_y = -x$ olsaydı $V_{xy} = -1$ ve $V_{yx} = 1$ çıkardı. Ayrıca bu sistemin kapalı yörüngeleri vardır, bir gradyan sisteminin ise olamaz.
3. $e = 0$ ile @ex:phpl-dulac-lv her yerde $\operatorname{div}(B\mathbf{f}) = 0$ verir. Diverjans açık kümeler üzerinde sıfır olduğundan $B$ bir Dulac fonksiyonu değildir.
:::

## Alıştırmalar

::: solution exr:phpl-nullclines-three
1. $x'$ için sıfır eğimli eğri $y = x$ doğrusudur, $y'$ için olan $x = \pm 1$ doğru çiftidir. Denge noktaları $(1, 1)$ ve $(-1, -1)$'dir. $y = x$ doğrusunun altında alanda $x' > 0$, üstünde $x' < 0$ olur. $|x| < 1$ şeridinde $y' > 0$, şeridin dışında $y' < 0$ olur. Üç düşey bant ve $y = x$ doğrusu, işaretlerin dört birleşiminin hepsini içeren altı bölge oluşturur.
2. Sıfır eğimli eğriler $y = 0$ ve $y = -x$'tir ve yalnızca $\mathbf{0}$ denge noktasında kesişir. Dört bölgede $(x', y')$ işaretleri şöyledir: $y > 0$, $y > -x$ için $(+, -)$; $y > 0$, $y < -x$ için $(+, +)$; $y < 0$, $y < -x$ için $(-, +)$; $y < 0$, $y > -x$ için $(-, -)$.
3. $x' = 0$ olduğu yerler $x = 0$ ekseni ve $x + y = 1$ doğrusudur, $y' = 0$ olduğu yerler $y = 0$ ekseni ve $x = \frac12$ doğrusudur. Denge noktaları $(0, 0)$, $(1, 0)$ ve $(\frac12, \frac12)$'dir. Açık kadranda $x + y = 1$ doğrusunun altında $x' > 0$, üstünde $x' < 0$ olur; $x > \frac12$ için $y' > 0$, $x < \frac12$ için $y' < 0$ olur.
:::

::: solution exr:phpl-pendulum-energy
1. $\frac{d}{dt}\big( \frac12 y^2 - \cos x \big) = y y' + x' \sin x = -y \sin x + y \sin x = 0$.
2. $E = \frac12 - 1 = -\frac12$. Dönüm noktasında $y = 0$ olduğundan $\cos a = \frac12$ ve $a = \frac{\pi}{3}$ olur.
3. Sarkaç, $x = \pi$'ye $y \ne 0$ ile ulaştığında, yani $E > E(\pi, 0) = 1$ olduğunda tepeden aşar. Bu da $\frac12 y(0)^2 - 1 > 1$, yani $|y(0)| > 2$ demektir. Ayırıcı eğriler, @fig:phpl-opening içinde olduğu gibi $E = 1$ düzeyi üzerindedir.
:::

::: solution exr:phpl-saddle-index
1. $\mathbf{f}(\gamma(s)) = (\cos 2\pi s, -\sin 2\pi s) = (\cos(-2\pi s), \sin(-2\pi s))$. $-2\pi s$ açısı süreklidir ve $-2\pi$ kadar değişir, dolayısıyla indis $-1$'dir.
2. $\mathbf{f}(\gamma(s)) = (\sin 2\pi s, \cos 2\pi s) = (\cos(\frac{\pi}{2} - 2\pi s), \sin(\frac{\pi}{2} - 2\pi s))$. Açı $-2\pi$ kadar değişir, dolayısıyla indis $-1$'dir.
3. $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ve $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ Jacobi matrislerinin ikisinin de determinantı $-1$'dir ve @prop:phpl-index-types $-1$ verir.
:::

::: solution exr:phpl-duffing-hand
1. $V'(x) = x^3 - x$ olduğundan $V(x) = \frac14 x^4 - \frac12 x^2$ olur. Bu, $V(\pm 1) = -\frac14$ ve $V(0) = 0$ tepesi olan çift kuyudur. Denge noktaları, $V''(0) = -1$ olduğundan eyer olan $(0, 0)$ ve $V''(\pm 1) = 2$ olduğundan merkez olan $(\pm 1, 0)$'dır.
2. Enerji $E = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$'tür. $E = 0$ düzeyi $y^2 = x^2 - \frac12 x^4$ sekiz şeklidir. Eyerden ve eyerden çıkıp ona dönen, biri $x > 0$ içinde, biri $x < 0$ içinde olan iki yörüngeden oluşur ve $x$ eksenini $0$ ve $\pm\sqrt2$ noktalarında keser.
3. $-\frac14 < E < 0$ için düzey kümesi, her merkezin çevresinde birer tane olmak üzere iki kapalı eğri içerir: top tek bir kuyuda salınır. $E > 0$ için üç denge noktasını da çevreleyen tek bir kapalı eğridir: top tepenin üzerinden bir kuyudan diğerine yuvarlanır ve geri döner. $E = -\frac14$ düzeyi iki merkezden oluşur.
4. Program aynı resmi gösterir. Sönümle birlikte kapalı yörüngeler açılıp $(\pm 1, 0)$ odaklarında biten spirallere dönüşür ve sekiz şekli, @fig:phpl-duffing içindeki dört ayırıcı eğriye ayrılır.
:::

::: solution exr:phpl-lv-averages
1. Burada $a = 4$, $b = 2$, $c = 3$, $d = 1$ olduğundan $\mathbf{p} = (3, 2)$ ve $H(x, y) = x - 3 \log x + 2 y - 4 \log y$ olur.
2. @thm:phpl-lotka-volterra gereğince ortalamalar her çevrim için $c/d = 3$ ve $a/b = 2$'dir, çünkü ispat yalnızca $\log x$ ve $\log y$'nin bir periyot sonra değerlerine dönmesini kullanır.
3. $\mathbf{p}$'deki Jacobi matrisi $\begin{pmatrix} 4 - 2y & -2x \\ y & x - 3 \end{pmatrix} = \begin{pmatrix} 0 & -6 \\ 2 & 0 \end{pmatrix}$'dir ve özdeğerleri $\pm i\sqrt{12}$'dir. Küçük çevrimlerin periyotları $2\pi / \sqrt{12} = 1.8138$'e yakındır. $(4, 2)$'den geçen çevrimin periyodu, Runge-Kutta ile hesaplandığında $1.8259$'dur.
4. $\frac1T \int_0^T \frac{x'}{x} \, dt = \frac{\log x(T) - \log x(0)}{T} = 0$ ve $\frac{x'}{x} = 4 - 2y$'dir. Dolayısıyla $4 - 2 \cdot \frac1T \int_0^T y \, dt = 0$ olur ve $y$'nin ortalaması $2$'dir.
:::

::: solution exr:phpl-dulac-find
1. $\operatorname{div} \mathbf{f} = \frac{\partial y}{\partial x} + \frac{\partial}{\partial y}(-x - y + x^2 + y^2) = -1 + 2y$. Bu ifade $y = \frac12$ doğrusunda işaret değiştirir, dolayısıyla $B = 1$ düzlemde bir Dulac fonksiyonu değildir.
2. $\operatorname{div}(e^{kx} \mathbf{f}) = k e^{kx} y + e^{kx}(-1 + 2y) = e^{kx}\big( (k + 2) y - 1 \big)$. $k = -2$ için bu, her yerde $-e^{-2x} < 0$ olur.
3. Demek ki $B = e^{-2x}$ düzlemde bir Dulac fonksiyonudur ve @thm:phpl-dulac gereğince kapalı yörünge yoktur. Denge noktaları $(0, 0)$ ve $(1, 0)$'dır. $\begin{pmatrix} 0 & 1 \\ -1 + 2x & -1 + 2y \end{pmatrix}$ Jacobi matrisinin $(0, 0)$ noktasında izi $-1$, determinantı $1$'dir ve özdeğerleri $\frac{-1 \pm i\sqrt3}{2}$'dir, bu kararlı bir odaktır. $(1, 0)$ noktasında determinant $-1$'dir, bu bir eyerdir.
:::

::: solution exr:phpl-small-period
1. $e = \frac12 \omega^2 a^2$ ile @eq:phpl-period $T = 2 \int_{-a}^a \frac{dx}{\omega \sqrt{a^2 - x^2}} = \frac{2}{\omega} \big[ \arcsin \frac{x}{a} \big]_{-a}^{a} = \frac{2\pi}{\omega}$ verir.
2. $e = \frac14 a^4$ ile $2(e - V) = \frac12 (a^4 - x^4)$ olur ve $x = a u$ dönüşümü $T = 2 \int_{-a}^a \frac{\sqrt2 \, dx}{\sqrt{a^4 - x^4}} = \frac{2\sqrt2}{a} \int_{-1}^1 \frac{du}{\sqrt{1 - u^4}} = \frac{4\sqrt2}{a} \int_0^1 \frac{du}{\sqrt{1 - u^4}}$ verir. İntegral $1.3110$'dur, dolayısıyla $T = 7.4163 / a$ olur. Küçük salınımların periyodu sonsuza ıraksar.
3. $V(0) = 0$ alın. O zaman $2V(x) = x^2 q(x)$ olur, burada $q(x) = 2 \int_0^1 (1 - s) V''(s x) \, ds$ fonksiyonu $C^1$ sınıfındadır ve $q(0) = \omega^2$'dir. Böylece $w(x) = x \sqrt{q(x)}$, $0$ yakınında $C^1$ sınıfındadır ve $w'(0) = \omega$, $w^2 = 2V$ olur. $e$ enerjili yörünge $a_- < 0 < a_+$ noktalarında dönsün. $w(x) = \sqrt{2e} \sin\varphi$ dönüşümü $dx = \sqrt{2e} \cos\varphi \, d\varphi / w'(x)$ ve $\sqrt{2e - w^2} = \sqrt{2e} \cos\varphi$ verir, dolayısıyla
$$ T = 2 \int_{-\pi/2}^{\pi/2} \frac{d\varphi}{w'(x(\varphi))} . $$
$a \to 0$ iken $e \to 0$ olur ve $x(\varphi) \to 0$ düzgün yakınsar, dolayısıyla $T \to 2\pi / w'(0) = 2\pi / \omega$ olur. Madde 2'de $V''(0) = 0$ olduğundan varsayım sağlanmaz ve $\infty$ limiti, $\omega = 0$ için $2\pi/\omega$'nın düşündürdüğü değerdir.
:::

::: solution exr:phpl-index-higher
1. Birim çember üzerinde $\bar z^2 = e^{-2 i \varphi}$ olur ve açısı $-2\varphi$, $-4\pi$ kadar değişir. İndis $-2$'dir.
2. $z^n = e^{i n \varphi}$ için indis $n$, $\bar z^n$ için indis $-n$'dir. Dolayısıyla her tam sayı bir denge noktasının indisidir.
3. $\mathbf{f}(\cos\varphi, \sin\varphi) = (\cos^2\varphi, -\sin\varphi)$ vektörünün ilk bileşeni $\ge 0$'dır ve yalnızca $\varphi = \pm\frac{\pi}{2}$ için $(0, \mp 1)$ olur. Dolayısıyla açısı $[-\frac{\pi}{2}, \frac{\pi}{2}]$ içinde kalır ve değişimi $0$'dır. İndis $0$'dır. $\mathbf{0}$ yakınında alan, $y$ ekseninin dışında her yerde sağa ve $x$ eksenine doğru bakar. Solda yörüngeler bir düğümdeki gibi gelir, sağda bir eyerdeki gibi uzaklaşır: nokta bir eyer-düğümdür.
4. $n \ge 2$ için ve madde 3'te $\det D\mathbf{f}(\mathbf{0}) = 0$ olduğundan @prop:phpl-index-types uygulanmaz. $n = 1$ için determinantlar $1$ ve $-1$'dir ve indisler bununla uyuşur.
:::

::: solution exr:phpl-lienard
1. $\operatorname{div} \mathbf{f} = -g(x) < 0$ olduğundan $B = 1$ düzlemde bir Dulac fonksiyonudur ve @thm:phpl-dulac kapalı yörüngeleri dışlar.
2. Tek denge noktası $\mathbf{0}$'dır, dolayısıyla @thm:phpl-orbit-encloses gereğince bir kapalı yörünge onu çevreler. Diverjans $1 - 3y^2$'dir ve $|y| < 1/\sqrt3$ şeridinde pozitiftir. Şerit dışbükeydir, bu yüzden içindeki her basit kapalı eğrinin içi şeridin içinde kalır ve $B = 1$ ile @thm:phpl-dulac, hiçbir kapalı yörüngenin şeritte kalmadığını gösterir.
3. Rayleigh denklemini türetin. $\big( (1 - x'^2) x' \big)' = (1 - 3x'^2) x''$ olduğundan $v = x'$ fonksiyonu $v'' - (1 - 3v^2) v' + v = 0$ denklemini sağlar. $u = \sqrt3 \, v$ ile bu, $u'' - (1 - u^2) u' + u = 0$ olur, yani $\mu = 1$ için van der Pol denklemidir.
:::

::: solution exr:phpl-compute
1. Sönümlü sarkaçta denge noktaları $(k\pi, 0)$'dır. Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ -\cos x & -\frac12 \end{pmatrix}$'tir. $(2k\pi, 0)$ noktasında özdeğerler $-\frac14 \pm 0.9682 i$'dir, bunlar kararlı odaklardır. $((2k + 1)\pi, 0)$ noktasında özdeğerler $0.7808$ ve $-1.2808$'dir, bunlar eyerlerdir ve özvektörleri $(1, 0.7808)$ ve $(1, -1.2808)$'dir.
2. Sıfır eğimli eğriler $x'$ için $y = 0$, $y'$ için $y = -2 \sin x$'tir. $(\pi, 0)$ eyerinin kararsız ayırıcı eğrileri $(0, 0)$ ve $(2\pi, 0)$ odaklarında biter: $\frac12 y^2 - \cos x$ enerjisi bunların üzerinde $1$'den başlar ve azalır, dolayısıyla bir sonraki eyere ulaşamazlar. Kararlı ayırıcı eğriler solda yukarıdan, sağda aşağıdan gelir. Her yörünge, eyerlerin iki komşu kararlı ayırıcı eğrisi arasındaki şeridin odağında biter.
3. `Index`, her odağın çevresindeki $0.5$ yarıçaplı çember için $1$, her eyerin çevresindeki için $-1$ verir.
4. $(\pi, 0)$ noktasının sol üstten gelen kararlı ayırıcı eğrisi $y$ eksenini $y = 3.0885$ noktasında keser. Bunun altında $(0, y_0)$'dan geçen yörüngeler spiral çizerek $(0, 0)$'a yakınsar, üstünde ise $x = \pi$'yi geçip spiral çizerek $(2\pi, 0)$'a yakınsar. Böylece sarkaç, sürtünmesiz durumdaki $y_0 > 2$ koşuluna karşılık, $y_0 > 3.0885$ için tepeden aşar.
:::

::: solution exr:phpl-lean
$H(t) = \frac12 y(t)^2 - \cos x(t)$ yazın. Kuvvet kuralı ilk terimin türevini $2 y(t) \cdot (-\sin x(t)) / 2$ olarak, zincir kuralı $\cos x(t)$'nin türevini $-\sin x(t) \cdot y(t)$ olarak verir. Fark $0$'dır ve bunu `simp` ile `ring` kontrol eder. $\mathbb{R}$ üzerinde her yerde türevi $0$ olan bir fonksiyon sabittir, `is_const_of_deriv_eq_zero`. Dosya Mathlib ile kontrol edildi.

```lean
open Real

theorem pendulum_energy_deriv (x y : ℝ → ℝ) (t : ℝ)
    (hx : HasDerivAt x (y t) t) (hy : HasDerivAt y (-Real.sin (x t)) t) :
    HasDerivAt (fun s => y s ^ 2 / 2 - Real.cos (x s)) 0 t := by
  have h := ((hy.pow 2).div_const 2).sub hx.cos
  convert h using 1
  simp
  ring

theorem pendulum_energy_const (x y : ℝ → ℝ)
    (hx : ∀ t, HasDerivAt x (y t) t) (hy : ∀ t, HasDerivAt y (-Real.sin (x t)) t) (t : ℝ) :
    y t ^ 2 / 2 - Real.cos (x t) = y 0 ^ 2 / 2 - Real.cos (x 0) := by
  have h : ∀ s, HasDerivAt (fun s => y s ^ 2 / 2 - Real.cos (x s)) 0 s :=
    fun s => pendulum_energy_deriv x y s (hx s) (hy s)
  exact is_const_of_deriv_eq_zero (fun s => (h s).differentiableAt) (fun s => (h s).deriv) t 0
```
:::

::: solution exr:phpl-lv-logistic
1. $Q$ içinde $y' = 0$ için $x = c/d$ gerekir, sonra $x' = 0$ için $a - e c/d - b y = 0$ gerekir. Dolayısıyla $\mathbf{p} = (x^*, y^*)$ olur, burada $x^* = c/d$ ve $y^* = \frac{a d - c e}{b d} > 0$.
2. $a = e x^* + b y^*$ ve $c = d x^*$ olduğundan sistem $x' = x\big( -e(x - x^*) - b(y - y^*) \big)$, $y' = d \, y (x - x^*)$ biçimini alır. Böylece şu eşitlik elde edilir:
$$ \frac{d}{dt} H = d \Big( 1 - \frac{x^*}{x} \Big) x' + b \Big( 1 - \frac{y^*}{y} \Big) y' = -d e (x - x^*)^2 - d b (x - x^*)(y - y^*) + b d (y - y^*)(x - x^*) , $$
Bu ifade $-d e (x - x^*)^2$'ye eşittir.
3. $H$, biri $x$'in, biri $y$'nin fonksiyonu olan iki fonksiyonun toplamıdır ve her biri $0$'da ve $\infty$'da sonsuza ıraksar. Dolayısıyla $K = \{ H \le H(x(0), y(0)) \}$ kümesi $Q$'nun kompakt bir alt kümesidir. Madde 2 gereğince $H$ artmaz, dolayısıyla çözüm $t \ge 0$ için $K$ içinde kalır ve @thm:exu-blowup çözümün her $t \ge 0$ için var olduğunu gösterir.
4. $T$ periyotlu bir kapalı yörünge boyunca $0 = H(T) - H(0) = -d e \int_0^T (x - x^*)^2 \, dt$ olur, dolayısıyla $x \equiv x^*$ olur. Sonra $x' = 0$ denkleminden $y \equiv y^*$ çıkar ve yörünge denge noktasıdır, kapalı yörünge değildir.
:::

::: solution exr:phpl-fta
1. $R > 1$ için $|z| = R$ üzerinde $|p(z) - z^n| \le \sum_{k < n} |a_k| R^k \le R^{n-1} \sum_{k < n} |a_k| < R^n = |z^n|$.
2. Madde 1 gereğince $p$ ve $z^n$ alanları çember üzerinde hiçbir zaman zıt yönlere bakmaz, dolayısıyla @thm:phpl-index-homotopy teoreminin 2. maddesi gereğince aynı indise sahiptirler. $(R e^{i\varphi})^n$ vektörünün açısı $n\varphi$ olduğundan $z^n$'nin indisi $n$'dir.
3. $n$ indisi $0$ değildir, dolayısıyla @cor:phpl-index-disc gereğince $p$'nin yarıçapı $R$ olan diskte bir sıfırı vardır.
4. Sıfırlar $\pm i$'dir. Düzlemin bir dönüşümü olarak $z \mapsto p(z)$, $z_0$ noktasında $p'(z_0)$ ile çarpmanın Jacobi matrisine sahiptir ve determinantı $|p'(z_0)|^2 = |2 z_0|^2 = 4 > 0$'dır. Dolayısıyla her iki sıfırın indisi $+1$'dir ve toplamları $2$, büyük çemberin indisi $n = 2$'ye eşittir.
:::

::: solution exr:phpl-orbit-count
1. $\Gamma$'nın periyodu $T$ olsun ve $\gamma(s) = \mathbf{x}(-sT)$ alın. O zaman $\gamma$ saat yönünün tersine döner ve $\mathbf{f}(\gamma(s)) = \mathbf{x}'(-sT) = -\gamma'(s)/T$ olur. Bir eğriyi $-1$ ile çarpmak dolanım sayısını değiştirmez, dolayısıyla $I_{\mathbf{f}}(\gamma)$, $\gamma'$ eğrisinin dolanım sayısıdır ve @lem:phpl-hopf gereğince bu $1$'dir.
2. @thm:phpl-orbit-encloses gereğince içerideki indislerin toplamı $1$'dir ve her biri @prop:phpl-index-types gereğince $\pm 1$'dir. Dolayısıyla $n_+ - n_- = 1$ olur ve $n_+ + n_- = 2 n_- + 1$ tek sayıdır.
3. $(\pm 1, 0)$ merkezlerinin indisi $+1$, $(0, 0)$ eyerinin indisi $-1$'dir. Bir kapalı yörünge ya yalnızca tek bir merkezi ve başka hiçbir şeyi çevreler ya da üç denge noktasının hepsini çevreler. Bunlar, @exr:phpl-duffing-hand içindeki $E < 0$ ve $E > 0$ yörüngeleridir.
4. Denge noktaları $(\pm 1, 0)$'dır. $(1, 0)$ noktasında Jacobi matrisi $\operatorname{diag}(2, -2)$'dir, bu indisi $-1$ olan bir eyerdir. $(-1, 0)$ noktasında $\operatorname{diag}(-2, -2)$'dir, bu indisi $+1$ olan bir düğümdür. Dolayısıyla bir kapalı yörünge $(-1, 0)$'ı çevrelerdi, $(1, 0)$'ı değil. Ama $x = -1$ doğrusunda alan $(0, -2y)$'dir, yani doğru yörüngelerden oluşur ve $(-1, 0)$ çevresindeki bir kapalı yörünge onu kesmek zorunda kalırdı. Demek ki kapalı yörünge yoktur. Doğrudan: $x$ kendi başına $x' = x^2 - 1$ denklemini çözer, dolayısıyla monotondur ve sabit değilse periyodik olamaz.
:::

::: solution exr:phpl-dulac-annulus
1. $\Gamma \subset D$ bir kapalı yörünge olsun. $\lVert \mathbf{x} - \mathbf{c} \rVert \le r_1$ kapalı diski bağlantılıdır ve $\Gamma$ ile kesişmez, dolayısıyla $\Gamma$'nın içinde ya da dışında kalır. $\lVert \mathbf{x} - \mathbf{c} \rVert \ge r_2$ kümesi bağlantılı ve sınırsızdır ve $\Gamma$ ile kesişmez, dolayısıyla dışarıda kalır. Disk de dışarıda olsaydı $\Gamma$'nın içi $D$ içinde kalırdı ve @thm:phpl-dulac ispatı $\Gamma$'nın içinde bir çelişki verirdi. Demek ki disk içeridedir.
2. $\Gamma_1 \ne \Gamma_2$, $D$ içindeki kapalı yörüngeler olsun. Bunlar ayrıktır ve 1. madde gereğince ikisi de deliği çevreler, dolayısıyla $D$ içinde bir halka $A$ sınırlarlar. $A$ üzerinde Green teoremi şunu verir:
$$ \iint_A \operatorname{div}(B\mathbf{f}) \, dx \, dy = \pm \oint_{\Gamma_1} B (f \, dy - g \, dx) \pm \oint_{\Gamma_2} B (f \, dy - g \, dx) . $$
Bir yörünge boyunca $dx = f \, dt$ ve $dy = g \, dt$ olduğundan $f \, dy - g \, dx = 0$ olur ve sağ taraf $0$'dır. Soldaki integrand süreklidir, tek bir işarete sahiptir ve $A$ açık kümesi üzerinde özdeş olarak $0$ değildir, dolayısıyla sol taraf $0$ değildir, bu da bir çelişkidir.
3. $r > 1/\sqrt2$ içindeki bir kapalı yörünge kompakttır, dolayısıyla $1/\sqrt2 < r < r_2$ halkasında kalır. Orada $\operatorname{div} \mathbf{f} = 2 - 4r^2 < 0$ olduğundan $B = 1$ bir Dulac fonksiyonudur ve 2. madde gereğince halkada en çok bir kapalı yörünge vardır. Birim çember bir tanesidir.
:::

::: solution exr:phpl-hopf
1. Köşegenin ve $(0, 1)$'in dışında $F$ süreklidir, çünkü $\gamma$, $[0, 1)$ üzerinde birebirdir ve dolayısıyla $\gamma(t) \ne \gamma(s)$ olur. $(s_0, s_0)$ noktası yakınında $\gamma(t) - \gamma(s) = \int_s^t \gamma'(u) \, du = (t - s)\big( \gamma'(s_0) + o(1) \big)$ olur, dolayısıyla $F(s, t) \to \gamma'(s_0)/\lVert \gamma'(s_0) \rVert$. $(0, 1)$ yakınında periyodu kullanın: $\gamma(t) - \gamma(s) = \gamma(t - 1) - \gamma(s) = (t - 1 - s)\big( \gamma'(0) + o(1) \big)$ ve $t - 1 - s < 0$ olduğundan $F \to -\gamma'(0)/\lVert \gamma'(0) \rVert$.
2. Köşegen üzerinde $F(s, s) = \gamma'(s)/\lVert \gamma'(s) \rVert$ olur ve bunun dolanım sayısı $\gamma'$ ile aynıdır. $\alpha$ köşegen yolu, $\beta$ iki kenar boyunca giden yol olsun. Önce $\alpha$'yı, sonra ters yönde $\beta$'yı izleyin; bu, $T$ içinde kapalı bir $\sigma$ eğrisidir. $\lambda \sigma$, $0 \le \lambda \le 1$ homotopisi $T$ dışbükey kümesi içinde kalır ve sabit $(0, 0)$ eğrisinde biter. @thm:phpl-index-homotopy gereğince $F \circ \sigma$'nın $\mathbf{0}$ etrafındaki dolanım sayısı sabit bir eğrininki gibi $0$'dır. Dolayısıyla $\alpha$ boyunca ve $\beta$ boyunca açı değişimleri eşittir.
3. $F(0, t)$, en alçak nokta $\gamma(0)$'dan $\gamma(t)$'ye giden yöndür, dolayısıyla ikinci koordinatı $\ge 0$'dır. $\gamma'(0)/\lVert \gamma'(0) \rVert = (1, 0)$ ile başlar ve $F(0, 1) = (-1, 0)$ ile biter. Kapalı üst yarı düzlemde kalan bu sürekli açı tam $\pi$ kadar değişir. İkinci kenarda $F(s, 1) = (\gamma(0) - \gamma(s))/\lVert \gamma(0) - \gamma(s) \rVert$ vektörünün ikinci koordinatı $\le 0$'dır ve $(-1, 0)$'dan $F(1, 1) = (1, 0)$'a gider: yine $\pi$ kadar değişim. Toplam $2\pi$'dir, dolayısıyla dolanım sayısı $1$'dir.
4. $\gamma$ saat yönünde dönüyorsa $\tilde\gamma(s) = \gamma(1 - s)$ saat yönünün tersine döner ve dolanım sayısı $1$'dir. $\tilde\gamma'(s) = -\gamma'(1 - s)$, $\gamma'$'nın yönlerini $\pi$ kadar döndürülmüş ve geriye doğru geçtiğinden $\gamma'$'nın dolanım sayısı $-1$'dir.
:::

::: solution exr:phpl-volterra-paper
1. Volterra'nın denklemleri av için $x' = x(a - b y)$, avcılar için $y' = y(-c + d x)$'tir. Burada $a$ avın avcısız büyüme hızı, $c$ avcıların avsız ölüm hızı, $b$ ve $d$ de karşılaşma hızlarıdır.
2. Periyodik çevrim yasası, nüfusların değişimlerinin periyodik olduğunu ve periyodun yalnızca sabitlere ve başlangıç değerlerine bağlı olduğunu söyler. Ortalamaların korunumu yasası, bir periyot üzerindeki ortalamaların başlangıç değerlerinden bağımsız olduğunu söyler. Bunlar, @thm:phpl-lotka-volterra teoreminin ilk önermesi ve @eq:phpl-lv-averages eşitlikleridir.
3. Yeni sistem $x' = x(a - \varepsilon - b y)$, $y' = y(-c - \varepsilon + d x)$'tir, yine @def:phpl-lotka-volterra biçimindedir ve $a$ ile $c$ yerine $a - \varepsilon > 0$ ve $c + \varepsilon$ vardır. @eq:phpl-lv-averages gereğince ortalamalar $(c + \varepsilon)/d$ ve $(a - \varepsilon)/b$'dir.
4. Savaş sırasında $\varepsilon$ daha küçüktü. Madde 3 gereğince avcıların ortalaması arttı ve avın ortalaması azaldı, dolayısıyla D'Ancona'nın bulduğu gibi avcıların tutulan balıklar içindeki payı arttı.
:::

::: solution exr:phpl-lotka-paper
1. Lotka'nın konağı av $x$ rolünü, asalağı avcı $y$ rolünü oynar. $a$ sabiti konakların asalaksız artış hızı, $c$ asalakların konaksız azalış hızıdır. $b$ sabiti asalakların konakları yok etme hızı, $d$ konakların asalakları besleme hızıdır.
2. Değişkenlerin ayrılması $\frac{a - b y}{y} \, dy = \frac{-c + d x}{x} \, dx$ verir. İntegral almak $a \log y - b y = -c \log x + d x + \text{sabit}$ verir, bu da $H(x, y) = \text{sabit}$'tir.
3. $x = c/d + u$ ve $y = a/b + v$ ile doğrusal denklemler $u' = -\frac{b c}{d} v$ ve $v' = \frac{a d}{b} u$ olur. Dolayısıyla $u'' = -a c \, u$ ve periyot $2\pi / \sqrt{a c}$'dir.
4. @ex:phpl-lv-numbers için $a c = 2$ ve $2\pi/\sqrt2 = 4.4429$'dur. $4.4455$ ile $5.3754$ arasındaki periyotlar çevrimin büyüklüğüyle artar, dolayısıyla küçük salınımların periyodu yalnızca küçük çevrimler için limittir.
:::
