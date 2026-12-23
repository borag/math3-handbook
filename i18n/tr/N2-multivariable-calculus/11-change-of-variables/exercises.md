---
title: Alıştırmalar
source: content/N2-multivariable-calculus/11-change-of-variables/exercises.md
source_hash: "d3ab1946"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cov-polar-practice {level=1}
Kutupsal koordinatlarda hesaplayın.

1. $\iint_E \frac{dA}{x^2 + y^2}$, burada $E$, $1 \le x^2 + y^2 \le 4$ halkasıdır.
2. Birim disk $D$ üzerinde $\iint_D \sqrt{x^2 + y^2} \, dA$.
3. $\int_0^1 \int_0^{\sqrt{1 - x^2}} (x^2 + y^2)^{3/2} \, dy \, dx$. Önce bölgeyi çizin.
:::

::: exercise exr:cov-space-practice {level=1}
Silindirik ya da küresel koordinatlarda hesaplayın.

1. $z = x^2 + y^2$ paraboloidi ile $z = 4$ düzlemi arasında kalan cismin hacmi.
2. Orijin merkezli, yarıçapı 2 olan $B$ yuvarı üzerinde $\iiint_B (x^2 + y^2 + z^2) \, dV$.
3. Birim yuvarın üst yarısı $H$ üzerinde $\iiint_H z \, dV$ ve bundan yola çıkarak $H$'nin kütle merkezi.
:::

::: exercise exr:cov-linear-practice {level=1}
$T$, köşeleri $(0, 0)$, $(2, 1)$, $(3, 3)$ ve $(1, 2)$ olan paralelkenar olsun. $T$'yi birim karenin bir matris altındaki görüntüsü olarak yazın ve $\iint_T (x + y) \, dA$ integralini hesaplayın.
:::

::: exercise exr:cov-jacobian-practice {level=1}
Her dönüşümün Jacobi determinantını hesaplayın.

1. $\mathbb{R}^2$ üzerinde $(u, v) \mapsto (u + v, u - v)$.
2. $(r, \theta) \mapsto (a r \cos\theta, b r \sin\theta)$, burada $a, b > 0$.
3. $\mathbb{R}^2$ üzerinde $(u, v) \mapsto (e^u \cos v, e^u \sin v)$. Jacobi determinantı hiçbir yerde 0 değildir. Dönüşüm $\mathbb{R}^2$ üzerinde birebir midir? $\mathbb{R} \times (-\pi, \pi)$ şeridi üzerinde birebir midir?
:::

::: exercise exr:cov-triangle {level=2}
$T$, $x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeni olsun. $u = x - y$, $v = x + y$ yeni değişkenleriyle $\iint_T e^{(x - y)/(x + y)} \, dA$ integralini hesaplayın. İntegrand orijinde tanımlı değildir ama sınırlıdır. Önce $T$'nin $x + y \ge \delta$ olan kısmı üzerinde integral alın ve $\delta \to 0$ yapın.
:::

::: exercise exr:cov-rotated-square {level=2}
$R$, köşeleri $(\pi, 0)$, $(2\pi, \pi)$, $(\pi, 2\pi)$ ve $(0, \pi)$ olan kare olsun. $u = x - y$ ve $v = x + y$ yeni değişkenleriyle $\iint_R (x - y)^2 \sin^2(x + y) \, dA$ integralini hesaplayın.
:::

::: exercise exr:cov-ellipsoid {level=2}
$a, b, c > 0$ olsun.

1. $(r, \theta) \mapsto (ar\cos\theta, \, br\sin\theta)$ dönüşümünü kullanarak $x^2/a^2 + y^2/b^2 \le 1$ elipsinin alanını hesaplayın ve @ex:cov-ellipse ile karşılaştırın.
2. Birim yuvardan $x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$ elipsoidi üzerine bir dönüşüm bulun ve hacmini hesaplayın.
3. $A$, simetrik pozitif tanımlı bir $2 \times 2$ matris olsun. $\mathbf{x} \cdot A\mathbf{x} \le 1$ elipsinin alanının $\pi / \sqrt{\det A}$ olduğunu gösterin.
:::

::: exercise exr:cov-ball-mass {level=2}
Bir gezegen, yarıçapı $R$ olan bir yuvardır. Yoğunluğu merkezden yüzeye doğru $\delta(\rho) = \delta_0 (1 - \rho/R)$ olarak azalır.

1. $m$ kütlesini bulun.
2. Merkezden geçen bir eksene göre $I$ eylemsizlik momentini bulun ve $I = k m R^2$ biçiminde yazın. $k$'yi sabit yoğunluk için bulunan $\frac25$ değeriyle karşılaştırın ve farkı açıklayın.
3. Yoğunluğu sabit olan $x^2 + y^2 + z^2 \le R^2$, $z \ge 0$ dolu yarım yuvarının kütle merkezini bulun.
:::

::: exercise exr:cov-half-disc {level=2}
$H$, $x^2 + y^2 \le R^2$, $y \ge 0$ yarım diski olsun.

1. $H$'nin (sabit yoğunlukla) kütle merkezinin $(0, \frac{4R}{3\pi})$ olduğunu kutupsal koordinatlarda gösterin.
2. $H$'yi $x$ ekseni etrafında döndürün. Böylece yarıçapı $R$ olan yuvarı tarar. Yuvarın hacminin $2\pi \bar y A$ olduğunu kontrol edin. Burada $A$, $H$'nin alanı, $\bar y$ ise kütle merkezinin yüksekliğidir.
3. $D$, $y \ge 0$ yarı düzleminde kompakt ve Jordan ölçülebilir bir küme olsun. $S$, $D$'nin $x$ ekseni etrafında dönerken taradığı cisim olsun. $x$ ekseni etrafında silindirik koordinatlar kullanarak $v(S) = 2\pi \bar y \, v(D)$ olduğunu ispatlayın. Bu, Pappus teoremidir.
:::

::: exercise exr:cov-ball-recursion {level=3}
Bu alıştırma, $\mathbb{R}^n$ içindeki birim yuvarın $\omega_n$ hacmini iki yolla daha bulur.

1. Yuvarı $x_n = t$ hiperdüzlemleriyle kesin. $\omega_n = \omega_{n-1} W_n$ olduğunu gösterin. Burada $W_n = \int_{-1}^1 (1 - t^2)^{(n-1)/2} \, dt$.
2. $t = \sin s$ ile ve N1'deki $\int_0^{\pi/2} \cos^k s \, ds$ integralleriyle $W_n$'yi hesaplayın ve $n \le 5$ için @thm:volume-ball sonucunu kontrol edin.
3. $\Gamma(x + 1) = x \, \Gamma(x)$ ve $\Gamma(\frac12) = \sqrt\pi$ ile, @eq:cov-ball-recursion bağıntısından tümevarımla $\omega_n = \pi^{n/2} / \Gamma\big( \frac{n}{2} + 1 \big)$ olduğunu ispatlayın.
4. $g \colon [0, \infty) \to [0, \infty)$ sürekli olsun ve yeterince hızlı azalsın. $\int_{\mathbb{R}^n} g(\lVert \mathbf{x} \rVert) \, d\mathbf{x} = n\omega_n \int_0^\infty g(r) \, r^{n-1} \, dr$ formülünü kabul edin. Bu formül, $r$ yarıçapındaki kabuğun alanının $n \omega_n r^{n-1}$ olduğunu söyler (@rem:cov-sphere-area). Formülü $g(r) = e^{-r^2}$ ve @eq:cov-gauss-standard ile birlikte kullanarak $\omega_n$'yi üçüncü kez bulun.
:::

::: exercise exr:cov-gaussian-matrix {level=3}
1. $\iint_{\mathbb{R}^2} e^{-(2x^2 + 2xy + 5y^2)} \, dA$ integralini hesaplayın.
2. $A$ simetrik pozitif tanımlı, $\mathbf{b}$ de $\mathbb{R}^n$ içinde bir vektör olsun. Tam kareye tamamlayarak şunu gösterin:
$$ \int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x} + \mathbf{b} \cdot \mathbf{x}} \, d\mathbf{x} = \frac{\pi^{n/2}}{\sqrt{\det A}} \, e^{\mathbf{b} \cdot A^{-1}\mathbf{b} / 4} . $$
3. $\mathbf{X}$, @sec:cov-gaussian içindeki normal yoğunluğa sahip olsun; ortalaması $\mathbf{0}$, kovaryans matrisi $\Sigma$ olsun. $\varphi$ yoğunluk olmak üzere $\mathbf{t} \mapsto \int e^{\mathbf{t} \cdot \mathbf{x}} \varphi(\mathbf{x}) \, d\mathbf{x}$ fonksiyonunun $e^{\mathbf{t} \cdot \Sigma \mathbf{t} / 2}$ olduğunu gösterin.
:::

::: exercise exr:cov-improper {level=3}
1. $\iint_{\mathbb{R}^2} \frac{dA}{(1 + x^2 + y^2)^p}$ integralinin ancak ve ancak $p > 1$ ise sonlu olduğunu gösterin ve o zaman değerini bulun.
2. $\iiint_{\mathbb{R}^3} \frac{dV}{(1 + x^2 + y^2 + z^2)^p}$ integrali hangi $p$ için sonludur?
3. $E$, $x \ge 1$, $0 \le y \le x$ sınırsız bölgesi olsun. $\iint_E (x^2 + y^2)^{-p} \, dA$ hangi $p$ için sonludur? Kutupsal koordinatları kullanın ve bir daire dilimi üzerindeki integralle karşılaştırın.
:::

::: exercise exr:cov-ball-monte-carlo {level=2 compute=true}
$\mathbb{R}^n$ içindeki birim yuvarın $\omega_n$ hacmini Monte Carlo ile tahmin edin: $[-1, 1]^n$ küpünde düzgün dağılmış $N$ nokta seçin ve $\lVert \mathbf{x} \rVert \le 1$ olan noktaların oranını $2^n$ ile çarpın. `examples/N2/cubature` içindeki `MonteCarlo` fonksiyonunu, yuvarda 1, başka yerde 0 olan fonksiyonla kullanın.

1. $n = 2, 4, 6, 8, 10, 12$ ve $N = 10^6$ için tahmini, standart hatasını, @thm:volume-ball ile bulunan kesin değeri ve bağıl hatayı bir tabloda gösterin.
2. Bağıl standart hatanın $n$ ile neden büyüdüğünü, yuvarın küpte doldurduğu $p = \omega_n / 2^n$ oranıyla açıklayın. 20 boyutta $\%10$ bağıl hata için kaç noktaya ihtiyacınız olur?
:::

::: exercise exr:cov-disc-lean {level=2 lean=true}
Mathlib'de `polarCoord`, `ℝ × ℝ` üzerinde kısmi bir homeomorfizma olarak kutupsal dönüşümdür. `integral_comp_polarCoord_symm` ise bütün düzlem üzerindeki Lebesgue integrali için @thm:polar-integral teoremidir: `∫ p in polarCoord.target, p.1 • f (polarCoord.symm p) = ∫ p, f p`. Hedef `Set.Ioi 0 ×ˢ Set.Ioo (-π) π` kümesidir. `{p | p.1 ^ 2 + p.2 ^ 2 < 1}` kümesinde 1, başka yerde 0 olan fonksiyonun `ℝ × ℝ` üzerindeki integralinin `π` olduğunu Lean'de ispatlayın. Mathlib'de `ℝ × ℝ` üzerindeki normun maksimum normu olduğuna dikkat edin. Bu yüzden oradaki 1 yarıçaplı yuvar bir karedir ve diski denklemiyle yazmalıyız.
:::

::: lean exr:cov-disc-lean
:::

::: exercise exr:cov-full-proof {level=4 source=schwartz1954}
Bu alıştırma @thm:change-of-variables ispatını tamamlar. Jacobi determinantlı formül, 1841'de Jacobi'ye kadar uzanır [@jacobi1841]. @sec:cov-theorem içinde izlenen, küçük küplerle ve ters dönüşümle yapılan ispat, Schwartz'ın 1954'te yayımladığı ispata yakındır [@schwartz1954].

1. $D$ kompakt ve Jordan ölçülebilir olsun, $h$ de $D$ üzerinde sürekli olsun ve $D$ dışında 0 ile genişletilmiş olsun. Kenarı $s$ olan küplerden oluşan bir ızgara için $S_s$, ızgaranın $D$ ile kesişen $C$ küpleri üzerinde $(\sup_C h) \, v(C)$ toplamı olsun. $s \to 0$ iken $S_s \to \int_D h$ olduğunu ispatlayın. $D$'nin içindeki küpleri ve $\partial D$ ile kesişen küpleri ayrı ayrı ele alın.
2. Bir $\boldsymbol{\Phi} \colon U \to V$ difeomorfizması ve kompakt bir $D \subseteq U$ kümesi için $\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(\partial D)$ olduğunu ispatlayın.
3. Bir $C$ küpü ile onun bir $T$ matrisi altındaki görüntüsü için her $\mathbf{p}$ vektöründe $v\big( \mathbf{p} + T(C) \big) = |\det T| \, v(C)$ olduğunu ispatlayın. Kaydırmanın bir hacmi neden değiştirmediğini açıklayın.
4. 1 ile 3 arasındaki maddelerin sonuçlarını, @lem:cov-near-parallelogram ve @cor:cov-boundary ile birlikte kullanarak @thm:change-of-variables ispatını tam olarak yazın.
5. $D = [-1, 1]^2$ üzerinde $\boldsymbol{\Phi}(u, v) = (u^3, v)$ olsun. Bu dönüşüm $C^1$ sınıfındandır ve birebirdir, ama Jacobi determinantı $D$ içindeki $u = 0$ doğrusunda 0'dır. Bu yüzden @thm:change-of-variables uygulanmaz. $f = 1$ için @eq:cov-formula eşitliğinin yine de geçerli olduğunu kontrol edin ve $D$'yi ikiye keserek @cor:cov-boundary sonucunun bunu her sürekli $f$ için nasıl verdiğini açıklayın.
:::

## Konuşalım

- Tek değişkende değişken değiştirme kuralı, işaretiyle birlikte $\varphi'(t)$ çarpanını taşır. Değişken değiştirme teoremi ise işaretsiz $|\det J_{\boldsymbol{\Phi}}|$ taşır. İşaretin neden kaybolduğunu bir arkadaşınıza açıklayın.
- $(u, v) \mapsto (e^u \cos v, e^u \sin v)$ dönüşümünün Jacobi determinantı hiçbir yerde 0 değildir ama dönüşüm birebir değildir. Teoremin hangi varsayımını bozar? Bunu yok sayarsanız formülde ne ters gider?
- $\mathbb{R}^{20}$ içindeki birim yuvar, çevresindeki küpün on milyonda birinden azını doldurur. Bunun, 20 parametrelik bir uzayı rastgele noktalarla tarayan bir bilgisayar için ne anlama geldiğini konuşun.
- $dA = r \, dr \, d\theta$ ifadesindeki $r$ çarpanını, yalnızca Kartezyen koordinatları bilen birine, bir kutupsal dikdörtgen çizerek öğretin.
- Küçük proje: bir elipsin alanını, bir yuvarın hacmini ve bir disk üzerinde $e^{-x^2 - y^2}$ integralini Monte Carlo ile hesaplayan bir program yazın. Sonuçları bu bölümdeki kesin değerlerin yanında gösterin.
