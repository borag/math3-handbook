---
title: Çözümler
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/solutions.md
source_hash: "3bca9a12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:exu-ivp
1. $x_1 = y$ ve $x_2 = y'$ alınırsa $x_1' = x_2$ ve $x_2' = tx_1 - x_2^3$ olur. Böylece $\mathbf{f}(t, \mathbf{x}) = (x_2, \, tx_1 - x_2^3)$ ve $D_{\mathbf{x}}\mathbf{f} = \begin{bmatrix} 0 & 1 \\ t & -3x_2^2 \end{bmatrix}$ olur.
2. $\mathbb{R}^2$ üzerinde değil: $t \ne 0$ için $x \to 0$ iken $|f(t, x) - f(t, 0)|/|x| = |t|/\sqrt{|x|} \to \infty$ olur ve $(t, 0)$ noktasının her komşuluğu böyle $t$ değerleri içerir. $x > 0$ açık kümesinde fonksiyon $C^1$ sınıfındandır, bu yüzden orada @prop:exu-c1-lipschitz gereğince yerel Lipschitz'tir.
3. $\partial f/\partial x = t\cos(tx)$ ifadesi şeritte $|t\cos(tx)| \le 2$ koşulunu sağlar, bu yüzden ortalama değer teoremiyle $L = 2$ olur.
:::

::: answer chk:exu-local
1. $|t| \le 2$, $|y| \le r$ kutusunda sınır $M = 1 + r^2$ olur, bu yüzden $h = \min(2, r/(1 + r^2))$ bulunur. $r = 1$ için $h = 1/2$ olur. $r/(1 + r^2)$ fonksiyonunun en büyük değeri $r = 1$ noktasında $1/2$'dir, bu yüzden en büyük $h$ değerini $r = 1$ verir. Gerçek çözüm olan $\tan t$, $(-\pi/2, \pi/2)$ aralığında yaşar.
2. @lem:exu-uniqueness için yalnızca iki fonksiyonun da $U$ içinde @eq:exu-system denklemini çözmesi ve bir zamanda aynı değeri almaları yeterlidir. Yuvar yalnızca çözümü kurmak için kullanılır, çözümü başkalarıyla karşılaştırmak için değil.
3. $3y^{2/3}$ fonksiyonu $y = 0$ yakınında $y$'ye göre yerel Lipschitz değildir: $y \to 0$ iken $|f(y) - f(0)|/|y| = 3|y|^{-1/3} \to \infty$ olur.
:::

::: answer chk:exu-maximal
1. $(-1, \infty)$ üzerinde $y = 1/(1 + t)$. $t$ sağdan $-1$'e yaklaşırken $y \to \infty$ olur.
2. $\mathbf{z}$, $(t_1, \mathbf{x}(t_1))$ noktasından geçen maksimal çözüm olsun. $\mathbf{x}$ bu noktadan geçen bir çözüm olduğu için @thm:exu-maximal gereğince $\mathbf{x}$, $\mathbf{z}$'nin bir kısıtlamasıdır. Özellikle $t_0$, $\mathbf{z}$'nin aralığındadır ve $\mathbf{z}(t_0) = \mathbf{x}_0$ olur. Dolayısıyla $\mathbf{z}$, $t_0$ noktasındaki problemin bir çözümüdür ve $\mathbf{x}$'in bir kısıtlamasıdır. Yani ikisi eşittir.
3. $\omega_+$ aralıkta olsaydı $(\omega_+, \mathbf{x}(\omega_+)) \in U$ olurdu ve @thm:exu-picard-lindelof, bu noktadan geçen ve $\omega_+$ çevresindeki bir aralıkta tanımlı bir çözüm verirdi. @lem:exu-gluing gereğince bu çözüm $\mathbf{x}$'i $\omega_+$'nın ötesine uzatır ve bu, maksimallikle çelişir.
:::

::: answer chk:exu-blowup
1. Evet. Sağ taraf $C^1$ sınıfındandır ve $|x\cos x + \sin t| \le 1 + |x|$ olur, bu yüzden @prop:exu-linear-growth, $a = b = 1$ ile uygulanır.
2. Değişkenlerine ayırma $-1/(2y^2) = t - 1/2$ verir, yani $(-\infty, 1/2)$ üzerinde $y = 1/\sqrt{1 - 2t}$ olur ve $t \to 1/2$ iken $y \to \infty$ olur.
3. $\omega_+ = \infty$. $\omega_+$ sonlu olsaydı @cor:exu-blowup-strip, $t \to \omega_+$ iken $\lVert \mathbf{x}(t) \rVert \to \infty$ sonucunu verirdi.
:::

::: answer chk:exu-peano
1. $y = 0$ ve $y = t|t|/4$. İkincisi için $y' = |t|/2 = \sqrt{|y|}$ olur. $t \le 0$ için $0$'a, $t > 0$ için $t^2/4$'e eşit olan fonksiyon üçüncü bir çözümdür.
2. Evet, $\int_0^1 dr/r^2 = \infty$ olur. Ama $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le \lVert \mathbf{x} - \mathbf{y} \rVert^2$ koşulu $\mathbf{f}(t, \cdot)$ fonksiyonunun türevini her noktada sıfır yapar, bu yüzden bir şeritte $\mathbf{f}$ yalnızca $t$'ye bağlıdır. $r^2$ modülü yeni bir şey vermez.
3. $(0, 1)$ noktasından geçen çözüm $(t + 1)^3$'tür ve $t > -1$ için pozitiftir. $y > 0$ yarı düzleminde sağ taraf yerel Lipschitz'tir, bu yüzden zamanda ileri doğru çözüm tektir ve yöntemler onu izler. Çözümler yalnızca $y = 0$'a değdikleri yerde ayrılır. Bu çözüm $y = 0$'a $t = -1$ anında, yani geçmişte değer.
:::

::: answer chk:exu-flow
1. $J(\xi) = (-\pi/2 - \arctan \xi, \, \pi/2 - \arctan \xi)$ üzerinde $\varphi_t(\xi) = \tan(t + \arctan \xi)$. $s \in J(\xi)$ için $s + \arctan \xi$ sayısı $(-\pi/2, \pi/2)$ içindedir, bu yüzden $\arctan \varphi_s(\xi) = s + \arctan \xi$ ve $\varphi_t(\varphi_s(\xi)) = \tan(t + s + \arctan \xi) = \varphi_{t + s}(\xi)$ olur.
2. $\mathbf{x}(0) = \mathbf{y}(5)$ ise $t \mapsto \mathbf{y}(t + 5)$, otonom sistemin $0$ anında $\mathbf{x}$ ile aynı değeri alan bir çözümüdür. Teklik gereğince $\mathbf{y}(t) = \mathbf{x}(t - 5)$ olur: ikinci çözüm, birincinin $5$ kadar geciktirilmişidir ve ikisinin yörüngesi aynıdır.
3. Denge noktaları $0$ ve $1$'dir. Yörüngeler $\{0\}$, $\{1\}$, $(-\infty, 0)$, $(0, 1)$ ve $(1, \infty)$'dur. Bir aralık ancak ve ancak yörüngelerin bir birleşimi ise, yani sonlu uçlarının her biri $0$ ya da $1$ ise değişmezdir: örneğin $(0, 1)$, $[0, 1]$, $(0, \infty)$ ve $\mathbb{R}$.
:::

::: answer chk:exu-time-change
1. $\nabla H \cdot \mathbf{f} = 2x \cdot (-y(1 + x^2)) + 2y \cdot x(1 + x^2) = 0$. Alan, $(-y, x)$ dönmesinin $g = 1 + x^2 > 0$ ile çarpımıdır, bu yüzden @prop:exu-time-change gereğince yörüngeler dönmenin yörüngeleridir: orijin ve onun çevresindeki, saat yönünün tersine dolaşılan çemberler.
2. $x' = 1$ denkleminin çözümleri $\mathbb{R}$ üzerinde $\xi + t$'dir. $x' = e^x$ denkleminin çözümleri $x = -\log(e^{-\xi} - t)$'dir ve $t = e^{-\xi}$ anında patlar. İki sistemin de tek yörüngesi $\mathbb{R}$'dir.
3. $u > 0$ için $u - \log u \ge 1$ olur ve eşitlik yalnızca $u = 1$ için geçerlidir. Bu yüzden $H(x, y) \ge 2$ olur ve eşitlik yalnızca $x = y = 1$ için geçerlidir.
:::

## Alıştırmalar

::: solution exr:exu-quadratic-t
$c = 0$ için çözüm $\mathbb{R}$ üzerinde $y = 0$'dır. $c \ne 0$ için değişkenlerine ayırma $-1/y = t^2 - 1/c$ verir, yani $y = c/(1 - ct^2)$ olur. $c < 0$ için $1 + |c|t^2$ paydası pozitiftir ve çözüm $\mathbb{R}$ üzerinde yaşar. $c > 0$ için maksimal aralık $(-1/\sqrt{c}, 1/\sqrt{c})$'dir ve iki uçta da $y \to \infty$ olur. Yani çözüm ancak ve ancak $c \le 0$ ise $\mathbb{R}$ üzerinde vardır.
:::

::: solution exr:exu-abs-lipschitz
Üçgen eşitsizliğiyle $||y| - |z|| \le |y - z|$ olur, bu $L = 1$ ile bir Lipschitz koşuludur. $c > 0$ için $ce^t$ fonksiyonu pozitiftir ve $y' = y = |y|$ denklemini çözer. $c < 0$ için $ce^{-t}$ fonksiyonu negatiftir ve $y' = -y = |y|$ denklemini çözer. $c = 0$ için çözüm $0$'dır. @thm:exu-maximal gereğince çözümler yalnızca bunlardır ve $\mathbb{R}$ üzerinde yaşarlar.
:::

::: solution exr:exu-flow-scalar
$x' = x$ için: $\varphi_t(\xi) = e^t\xi$ ve $\varphi_t(\varphi_s(\xi)) = e^te^s\xi = \varphi_{t + s}(\xi)$. Denge noktası $0$'dır ve yörüngeler $\{0\}$, $(0, \infty)$ ve $(-\infty, 0)$'dır.

$x' = -x + 1$ için: $\varphi_t(\xi) = 1 + (\xi - 1)e^{-t}$ ve $\varphi_t(\varphi_s(\xi)) = 1 + (\xi - 1)e^{-s}e^{-t} = \varphi_{t + s}(\xi)$. Denge noktası $1$'dir ve yörüngeler $\{1\}$, $(1, \infty)$ ve $(-\infty, 1)$'dir.
:::

::: solution exr:exu-tan-interval
Maksimal çözüm $(t_0 - \pi/2 - \arctan y_0, \, t_0 + \pi/2 - \arctan y_0)$ üzerinde $y = \tan(t - t_0 + \arctan y_0)$ fonksiyonudur ve bu aralığın uzunluğu $\pi$'dir. $(t_0, 0)$ çevresindeki $|y| \le r$ kutusu için $M = 1 + r^2$ ve $h \le r/(1 + r^2) \le 1/2$ olur, eşitlik $r = 1$ ve $a \ge 1/2$ için geçerlidir. Yani teorem uzunluğu $1$ olan bir aralık verir, gerçek uzunluk ise $\pi$'dir.
:::

::: solution exr:exu-t2-y2
$y$, $(\omega_-, \omega_+)$ üzerinde maksimal bir çözüm olsun ve $\omega_+ > 1$ olsun. $t \ge 1$ için $y' = t^2 + y^2 \ge 1 + y^2$ olur, bu yüzden $[1, \omega_+)$ üzerinde $(\arctan y)' = y'/(1 + y^2) \ge 1$ olur. O zaman $\arctan y(t) \ge \arctan y(1) + t - 1 > -\pi/2 + t - 1$ olur ve $\arctan y(t) < \pi/2$ olduğundan her $t \in [1, \omega_+)$ için $t < 1 + \pi$ bulunur. Yani $\omega_+ \le 1 + \pi$ olur. $t \le -1$ için aynı sınır $\arctan y(t) \le \arctan y(-1) + t + 1 < \pi/2 + t + 1$ verir ve $\arctan y(t) > -\pi/2$ ile $t > -1 - \pi$ olur. Yani $\omega_- \ge -1 - \pi$ olur ve maksimal aralık $(-1 - \pi, 1 + \pi)$ içinde kalır. Özellikle hiçbir çözüm $\mathbb{R}$ üzerinde yaşamaz.
:::

::: solution exr:exu-sin-global
Sağ taraf $C^1$ sınıfındandır, dolayısıyla yerel Lipschitz'tir ve $|\sin x + t| \le 1 + |t|$ olur. $a(t) = 1 + |t|$ ve $b = 0$ ile @prop:exu-linear-growth gereğince her maksimal çözüm $\mathbb{R}$ üzerinde yaşar. İki çözüm bir $\tau$ anında buluşsaydı @lem:exu-uniqueness onları $\mathbb{R}$ üzerinde eşit yapardı, yani $0$ anında aynı değeri alırlardı. Aynısı $a(t) = 1 + |t|^3$ ile $\sin(x^2) + t^3$ için de geçerlidir.
:::

::: solution exr:exu-flow-matrix
@thm:lsys-exp-solution gereğince $t \mapsto e^{tA}\boldsymbol{\xi}$, $0$ anında $\boldsymbol{\xi}$ değerini alan çözümdür ve $\mathbb{R}$ üzerinde tanımlıdır. Yani $J(\boldsymbol{\xi}) = \mathbb{R}$ ve $\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$ olur. Şimdi @eq:exu-group, her $\boldsymbol{\xi}$ için $e^{tA}e^{sA}\boldsymbol{\xi} = e^{(t + s)A}\boldsymbol{\xi}$ olduğunu söyler, dolayısıyla $e^{tA}e^{sA} = e^{(t + s)A}$ olur.

@thm:exu-flow ispatı yalnızca $t \mapsto e^{tA}\boldsymbol{\xi}$ fonksiyonunun $\mathbf{x}' = A\mathbf{x}$ denklemini $0$ anında $\boldsymbol{\xi}$ değeriyle çözdüğünü ve @lem:exu-uniqueness lemmasındaki tekliği kullanır. Yani üstelin türevini, $\frac{d}{dt}e^{tA} = Ae^{tA}$, kullanır ve üstel hakkında başka bir şey kullanmaz. Bölüm 2'deki @prop:lsys-exp-derivative ispatı @eq:lsys-group eşitliğini kullandı, bu yüzden o ispatla argüman bir döngüye girer. Türev, A1'deki gibi (@thm:linear-ode) serinin terim terim türevi alınarak bulunursa bu ikinci bir ispattır.
:::

::: solution exr:exu-log-lipschitz
1. $d = |y - z|$ olsun. $f$ tek fonksiyon olduğundan, yani $f(-y) = -f(y)$ olduğundan, $0 \le z < y \le e^{-2}$ almak yeterlidir. $z = 0$ ise $|f(y) - f(z)| = d\log(1/d)$ olur. $z > 0$ ise $0 < s \le e^{-2}$ için $f'(s) = \log(1/s) - 1$ değeri $(0, \log(1/s)]$ aralığındadır, bu yüzden şu olur:
$$ |f(y) - f(z)| \le \int_z^y \log(1/s) \, ds \le \int_0^d \log(1/s) \, ds = d\log(1/d) + d , $$
çünkü $\log(1/s)$ azalandır ve $[z, y]$ aralığının uzunluğu $d$'dir. $d \le e^{-2}$ olduğundan $\log(1/d) \ge 2$ olur ve sınır en çok $2d\log(1/d)$'dir. $y > 0 > z$ ise $|y|, |z| \le d \le 2e^{-2} < e^{-1}$ olur. $u\log(1/u)$ fonksiyonu $(0, e^{-1})$ üzerinde artandır, bu yüzden $|f(y) - f(z)| \le |f(y)| + |f(z)| \le 2d\log(1/d)$ olur. Her durumda $3d\log(1/d)$ sınırı geçerlidir.
2. $0 < r \le e^{-1}$ için $\omega(r) = 3r\log(1/r)$, $\omega(0) = 0$ ve $r > e^{-1}$ için $\omega(r) = 3e^{-1}$ olsun. Bu fonksiyon sürekli ve artandır ve @def:exu-osgood-condition sonrasındaki hesaptan $\int_0^1 dr/\omega(r) = \infty$ olur. Madde 1 gereğince $f$, $U = \mathbb{R} \times (-e^{-2}, e^{-2})$ üzerinde $\omega$ ile Osgood koşulunu sağlar. $y$, $y(t_1) = 0$ olan bir çözüm olsun. $y = 0$ olduğu zamanların kümesi kapalıdır. Bu kümenin her noktasının yakınında $y$, $(-e^{-2}, e^{-2})$ içinde kalır ve @thm:exu-osgood orada $y = 0$ verir, yani küme aynı zamanda açıktır. Dolayısıyla küme bütün aralıktır.
3. $y > 0$ için $u = \log y$ fonksiyonu $u' = y'/y = -\log y = -u$ denklemini sağlar, yani $u = e^{-t}\log y_0$ ve $y = y_0^{e^{-t}}$ olur. Bu fonksiyon pozitiftir, her $t$ için tanımlıdır ve $t \to \infty$ iken $y_0^0 = 1$'e yakınsar. $y > 0$ yarı düzlemindeki teklik gereğince bu, maksimal çözümdür.
:::

::: solution exr:exu-sqrt-nonunique
$y > 0$ bölgesinde çözümler $t > b$ için $(t - b)^2/4$, $y < 0$ bölgesinde ise $t < a$ için $-(a - t)^2/4$'tür. $y(0) = 0$ için çözümler, her $a \le 0 \le b$ için şunlardır:
$$ y(t) = -\tfrac14 (a - t)^2 \ (t < a) , \qquad 0 \ (a \le t \le b) , \qquad \tfrac14 (t - b)^2 \ (t > b) , $$
ayrıca bir parçanın eksik olduğu $a = -\infty$ ya da $b = \infty$ durumları da vardır. Parçalar $0$ değeri ve $0$ türeviyle birleşir.

$y(0) = -1$ için $-(a - t)^2/4 = -1$ formülü $t = 0$ anında $a = 2$ verir. $y < 0$ yarı düzleminde sağ taraf yerel Lipschitz'tir. $z(0) = -1$ olan bir $z$ çözümü artandır, bu yüzden $t < 0$ için $-1$'in altında kalır. İleri doğru, $T$, $[0, t]$ üzerinde $z < 0$ olan $t \le 2$ zamanlarının supremumu olsun. $[0, T)$ üzerinde teklik gereğince $z = -(2 - t)^2/4$ olur ve $T < 2$ ise $z(T) = -(2 - T)^2/4 < 0$ olur, bu $T$'nin seçimiyle çelişir. Yani $(-\infty, 2)$ üzerindeki çözüm tektir. $t = 2$ anında $0$'a ulaşır ve herhangi bir $b \ge 2$ anına kadar $0$'da kalıp sonra $(t - b)^2/4$'ü izleyebilir. Bu, $\mathbb{R}$ üzerinde sonsuz sayıda çözüm verir.
:::

::: solution exr:exu-hard-spring
Sistem $x' = y$, $y' = -x - x^3$ biçimindedir. O zaman $\nabla H \cdot \mathbf{f} = (x + x^3)y + y(-x - x^3) = 0$ olur. $H \ge \frac12 (x^2 + y^2)$ olduğundan her düzey kümesi sınırlıdır ve bir noktanın ters görüntüsü olarak kapalıdır. Yani her çözüm kompakt bir kümede kalır ve @cor:exu-blowup-strip gereğince her $t$ için vardır. Büyüme koşulu sağlanmaz: $\lVert \mathbf{f}(x, 0) \rVert = |x + x^3|$ ifadesi $a + b|x|$ ile sınırlanamaz. İlk integral, @prop:exu-linear-growth önermesinin yapamadığını yapar.
:::

::: solution exr:exu-blowup-compute
$w = 1/y$ ile $w' = -y'/y^2 = -(y^2 - t)/y^2 = -1 + tw^2$ olur. Bir program, $|y|$ değeri $1$'i geçene kadar sabit adımla $y$ için çözer, sonra $1/y$ değerinden başlayarak $w$ için çözer. Patlama zamanı $w$'nin sıfırıdır ve program bunu, $w$'nin işaret değiştirdiği iki adım arasında doğrusal interpolasyonla bulur. $10^{-4}$ adımıyla sonuçlar şöyledir:

| $y(0)$ | patlama zamanı |
|---|---|
| $1$ | $1.1073$ |
| $0.8$ | $1.6461$ |
| $0.75$ | $2.0917$ |
| $0.73$ | $3.0527$ |

$y(0)$ değeri $0.7290$'a doğru azaldıkça patlama zamanı sınırsız büyür. $0.7290$ değerinden başlayan çözüm, @fig:foe-opening içindeki vurgulu eğridir; bu eğri her zaman $y = \sqrt{t}$'yi izler ve onun altındaki çözümler patlamaz. $10^{-4}$ adımı ile $5 \cdot 10^{-5}$ adımı aynı dört basamağı verir.
:::

::: solution exr:exu-lean
```lean
open Set

theorem exu_unique (f g : ℝ → ℝ) (b : ℝ)
    (hf : ∀ t, HasDerivAt f (f t) t) (hg : ∀ t, HasDerivAt g (g t) t)
    (h0 : f 0 = g 0) : EqOn f g (Icc 0 b) :=
  ODE_solution_unique (v := fun _ y => y) (K := 1)
    (fun _ => LipschitzWith.id)
    (fun t _ => (hf t).continuousAt.continuousWithinAt)
    (fun t _ => (hf t).hasDerivWithinAt)
    (fun t _ => (hg t).continuousAt.continuousWithinAt)
    (fun t _ => (hg t).hasDerivWithinAt)
    h0

example (f : ℝ → ℝ) (b : ℝ) (hf : ∀ t, HasDerivAt f (f t) t) (h1 : f 0 = 1) :
    EqOn f Real.exp (Icc 0 b) :=
  exu_unique f Real.exp b hf (fun t => Real.hasDerivAt_exp t) (by simp [h1])
```
Alan $v(t, y) = y$'dir ve her $t$ için $1$ sabitiyle Lipschitz'tir. Teorem, $[0, b]$ üzerinde süreklilik ve $[0, b)$ içindeki her noktada sağ türev ister, ikisi de $\mathbb{R}$ üzerindeki türevden çıkar. $\exp$ için türev `Real.hasDerivAt_exp` ile verilir ve `simp`, $f(0) = 1$ bilgisinden $f(0) = \exp 0$ eşitliğini ispatlar.
:::

::: solution exr:exu-comparison
1. $y \ge 1$ iken $y' \ge y^2 > 0$ olur, bu yüzden $y$ artar ve $[t_0, \omega_+)$ üzerinde en az $b \ge 1$ kalır. Orada $(-1/y)' = y'/y^2 \ge 1$ olur, yani $0 < 1/y(t) \le 1/b - (t - t_0)$ bulunur. Dolayısıyla her $t \in [t_0, \omega_+)$ için $t - t_0 < 1/b$ olur ve $\omega_+ \le t_0 + 1/b$ elde edilir.
2. Burada $|(\arctan y)'| = |y'|/(1 + y^2) \le 1$ olur, bu yüzden $t \ge t_0$ için $|\arctan y(t)| \le \arctan|b| + (t - t_0)$ olur. $\omega_+ < t_0 + \pi/2 - \arctan|b|$ ise bir $\varepsilon > 0$ için $[t_0, \omega_+)$ üzerinde $|\arctan y| \le \pi/2 - \varepsilon$ olur ve $y$ orada sınırlıdır. Bu, @cor:exu-blowup-strip ile çelişir.
3. Burada $y^2 \le f \le 1 + y^2$ ve $b = 1$ olduğundan $\pi/4 \le \omega_+ \le 1$ olur. Sayısal bir çözüm $\omega_+ \approx 0.7937$ verir.
:::

::: solution exr:exu-bounded-global
1. $\omega_+ < \infty$ olsaydı @cor:exu-blowup-strip, $t \to \omega_+$ iken $\lVert \mathbf{x}(t) \rVert \to \infty$ verirdi, yani $\mathbf{x}$, $[0, \omega_+)$ üzerinde sınırlı olmazdı.
2. $\mathbf{x}'(t) = \mathbf{f}(\mathbf{x}(t)) \to \mathbf{f}(\mathbf{p})$ olur. Bir $c = f_i(\mathbf{p})$ bileşeni $0$ değilse $t \ge T$ için $|x_i'(t)| \ge |c|/2$ olur ve işaret $c$'nin işaretiyle aynıdır. Yani $|x_i(t) - x_i(T)| \ge |c|(t - T)/2 \to \infty$ olur ve $\mathbf{x}$ yakınsamaz.
3. $(\cos t, \sin t)$ çözümüyle $x' = -y$, $y' = x$ sistemi.
:::

::: solution exr:exu-periodic
$\mathbf{y}(t) = \mathbf{x}(t + T)$ fonksiyonu $(\omega_- - T, \omega_+ - T)$ üzerinde maksimal bir çözümdür ve $\mathbf{y}(t_1) = \mathbf{x}(t_2) = \mathbf{x}(t_1)$ olur. @thm:exu-maximal gereğince iki maksimal çözüm eşittir ve aralıkları aynıdır. Yani $\omega_+ - T = \omega_+$ olur, bu da $\omega_+ = \infty$ demektir ve aynı biçimde $\omega_- = -\infty$ olur. Yani $\mathbf{x}$, $\mathbb{R}$ üzerinde yaşar ve $\mathbf{x}(t + T) = \mathbf{x}(t)$ olur. Her $t$, $s \in [t_1, t_2)$ ve $k \in \mathbb{Z}$ için $s + kT$ biçimindedir, bu yüzden yörünge $\mathbf{x}([t_1, t_2])$'dir. $\mathbf{x}(t_1) = \mathbf{x}(t_2)$ olduğundan bu kapalı bir eğridir.

Her $t$ için $\mathbf{x}(t + p) = \mathbf{x}(t)$ olan $p$ periyotları, $\mathbb{R}$'nin bir $P$ alt grubunu oluşturur. $\mathbf{x}$ sürekli olduğu için bu alt grup kapalıdır ve $T$'yi içerir. $p_0$, pozitif elemanlarının infimumu olsun. $p_0 = 0$ ise $P$ istenildiği kadar küçük pozitif elemanlar içerir, bu yüzden yoğundur ve kapalı olduğundan $\mathbb{R}$'dir. O zaman her $t$ için $\mathbf{x}(t) = \mathbf{x}(0)$ olur. $\mathbf{x}$ sabit değilse $p_0 > 0$ olur ve $P$ kapalı olduğundan $p_0 \in P$ olur. Bu, en küçük periyottur.
:::

::: solution exr:exu-sublevel
1. $H(\boldsymbol{\xi}) \le c$ olsun ve $\mathbf{x}$, $\mathbf{x}(0) = \boldsymbol{\xi}$ olan çözüm olsun. O zaman $\frac{d}{dt}H(\mathbf{x}(t)) = \nabla H \cdot \mathbf{f} \le 0$ olur, bu yüzden $t \in [0, \omega_+)$ için $H(\mathbf{x}(t)) \le c$ olur. Yani $\{ H \le c \}$ pozitif değişmezdir. Bu küme kompakttır, dolayısıyla $\mathbf{x}$, $[0, \omega_+)$ üzerinde sınırlıdır ve @cor:exu-blowup-strip, $\omega_+ = \infty$ verir.
2. $\lVert \boldsymbol{\xi} \rVert \le R$ olsun ve bir $t_1 > 0$ için $\lVert \mathbf{x}(t_1) \rVert > R$ olsun. $s$, $[0, t_1]$ içinde $\lVert \mathbf{x}(s) \rVert \le R$ olan son an olsun. O zaman $\lVert \mathbf{x}(s) \rVert = R$ olur ve $(s, t_1]$ üzerinde $\lVert \mathbf{x}(t) \rVert > R$ olur. Ama $r(t) = \lVert \mathbf{x}(t) \rVert^2$ için $r'(s) = 2\mathbf{x}(s) \cdot \mathbf{f}(\mathbf{x}(s)) < 0$ olur, bu yüzden $s$'den biraz büyük $t$ için $r(t) < R^2$ olur. Bu bir çelişkidir.
3. $(x, y) \ne \mathbf{0}$ için $\mathbf{x} \cdot \mathbf{f} = x(-x + y^2) + y(-y - xy) = -x^2 - y^2 < 0$ olur. Madde 2 her yuvarın pozitif değişmez olduğunu verir. $H = x^2 + y^2$ ile madde 1, $t \ge 0$ için global varlığı verir.
:::

::: solution exr:exu-osgood-paper
1. $a, b > 0$ için içbükeylik ve $\omega(0) = 0$ koşulları $\omega(a) \ge \frac{a}{a + b}\omega(a + b)$ ve $\omega(b) \ge \frac{b}{a + b}\omega(a + b)$ verir, dolayısıyla $\omega(a + b) \le \omega(a) + \omega(b)$ olur. $a \ge b$ için bu, $0 \le \omega(a) - \omega(b) \le \omega(a - b)$ verir. $\omega$ artan olduğundan $|f(y) - f(z)| \le \omega(||y| - |z||) \le \omega(|y - z|)$ olur.
2. $y \ge 0$ için $F(y) = \int_0^y dr/\omega(r)$ olsun. Bu fonksiyon sonlu, sürekli ve kesin artandır, $F(0) = 0$ ve $(0, \infty)$ üzerinde $F' = 1/\omega$ olur. $y$, onun $[0, F(\infty))$ üzerindeki tersi olsun ve $t < 0$ için $y = 0$ olsun. O zaman $F(y(t)) = t$ eşitliği $t > 0$ için $y' = \omega(y)$ verir. $t = 0$ noktasında ortalama değer teoremi, bir $c \in (0, t)$ için $y(t)/t = \omega(y(c))$ verir ve bu ifade $0 = \omega(0)$ değerine yakınsar. Yani $y$, $y' = \omega(|y|)$, $y(0) = 0$ problemini çözer ve $t > 0$ için pozitiftir.
3. $\int_0^1 r^{-\alpha} \, dr = \infty$ eşitliği ancak ve ancak $\alpha \ge 1$ ise geçerlidir. $\alpha > 1$ için koşul, Kendinizi sınayın kısmındaki gibi, $\mathbf{f}$'nin $\mathbf{x}$'e göre sabit olmasını zorunlu kılar. Yani kuvvetler arasında yalnızca $\alpha = 1$, yani Lipschitz koşulu, yararlıdır ve $\alpha < 1$ için madde 2 iki çözüm verir.
:::

::: solution exr:exu-lindelof-paper
$|t - t_0| \le h$ üzerinde $\varphi_0 = y_0$ ve $\varphi_{k+1}(t) = y_0 + \int_{t_0}^t f(s, \varphi_k(s)) \, ds$ olsun. $\varphi_k$ dikdörtgende kalıyorsa $|\varphi_{k+1}(t) - y_0| \le M|t - t_0| \le Mh \le b$ olur, yani $\varphi_{k+1}$ de dikdörtgende kalır. $k = 0$ için $|\varphi_1(t) - \varphi_0(t)| \le M|t - t_0|$ olur. Sınır $k$ için geçerliyse şu olur:
$$ |\varphi_{k+2}(t) - \varphi_{k+1}(t)| \le L \left| \int_{t_0}^t \frac{M L^k |s - t_0|^{k+1}}{(k + 1)!} \, ds \right| = \frac{M L^{k+1} |t - t_0|^{k+2}}{(k + 2)!} . $$
$\sum_k M L^k h^{k+1}/(k + 1)! = (M/L)(e^{Lh} - 1)$ serisi yakınsar. M-testi gereğince yinelemeler $[t_0 - h, t_0 + h]$ üzerinde sürekli bir $\varphi$ fonksiyonuna düzgün yakınsar. $|f(s, \varphi_k(s)) - f(s, \varphi(s))| \le L|\varphi_k(s) - \varphi(s)|$ olduğundan integraller de yakınsar ve $\varphi$, integral denklemini bütün aralıkta çözer.

N3'te $K > L$ ile alınan ağırlıklı $\lVert \cdot \rVert_K$ normu, Picard dönüşümünü bütün aralıkta $L/K$ sabitiyle bir büzülme dönüşümü yapar. Faktöriyel aynı işi başka bir yolla yapar: dönüşümün $k$. yinelemesinin Lipschitz sabiti $(Lh)^k/k!$'dir ve bu sabit büyük $k$ için $1$'den küçüktür.
:::
