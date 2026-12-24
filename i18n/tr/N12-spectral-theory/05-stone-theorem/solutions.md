---
title: "Çözümler"
source: content/N12-spectral-theory/05-stone-theorem/solutions.md
source_hash: "64e45a3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ston-opening
1. @eq:ston-free-gaussian gereğince $|U(t) u (0)|^2 = (1 + 16\pi^2 t^2)^{-1/2}$'dir; bu, $t = 0$'da $1$'dir. Değer $1 + 16\pi^2 t^2 = 4$ iken, yani $t = \sqrt3 / 4\pi \approx 0.138$'de $\frac12$ olur.
2. $e^{-tH} u$'nun dönüşümü $e^{-\pi (1 + 4\pi t) \xi^2}$'dir, dolayısıyla Plancherel teoremi gereğince $\lVert e^{-tH} u \rVert^2 = \int e^{-2\pi (1 + 4\pi t) \xi^2} \, d\xi = (2 + 8\pi t)^{-1/2}$'dir; $\lVert u \rVert^2$ ise $2^{-1/2}$'dir. Demek ki $t > 0$ için $\lVert e^{-tH} u \rVert = (1 + 4\pi t)^{-1/4} \lVert u \rVert < \lVert u \rVert$'dir ve $e^{-tH}$ bir izometri değildir.
:::

::: answer chk:ston-calculus
1. İki fonksiyon da süreklidir, dolayısıyla @prop:ston-spectral-mapping, $[0, \infty)$'un görüntülerinin kapanışlarını verir: $\sigma(e^{-A})$, $(0, 1]$'in kapanışı olan $[0, 1]$'dir ve $\sigma(A^{1/2}) = [0, \infty)$'dur.
2. Spektrum kapalıdır ve $[0, \infty)$ içindedir, dolayısıyla $a$ vardır. 1. madde gereğince $\lVert e^{-A} \rVert = \lVert e^{-\lambda} \rVert_{E, \infty}$'dur. $\mathbb{R} \setminus \sigma(A)$, $E$-sıfır (@prop:spub-spectrum-support) ve $\sigma(A)$ üzerinde $e^{-\lambda} \le e^{-a}$ olduğundan norm en çok $e^{-a}$'dır. $\varepsilon > 0$ için, $a$, $E$'nin $\sigma(A)$ desteğinde olduğundan $E((a - \varepsilon, a + \varepsilon)) \ne 0$'dır ve orada $e^{-\lambda} > e^{-a - \varepsilon}$'dur, dolayısıyla norm en az $e^{-a - \varepsilon}$'dur.
:::

::: answer chk:ston-groups
1. $\lVert (A - \lambda) x \rVert^2 = \int |s - \lambda|^2 \, d\mu_x(s) = 0$'dır, dolayısıyla $\mu_x$, $\{ \lambda \}$ üzerinde yaşar ve $\lVert x - E(\{ \lambda \}) x \rVert^2 = \mu_x(\mathbb{R} \setminus \{ \lambda \}) = 0$'dır. Demek ki $x = E(\{ \lambda \}) x$'tir ve @prop:spub-integral önermesinin 3. maddesi $e^{itA} x = (e^{its} \chi_{\{\lambda\}})(A) x = e^{it\lambda} E(\{ \lambda \}) x = e^{it\lambda} x$ verir.
2. Her $x$ için $(e^{iat} x - x)/t \to i a x$'tir, dolayısıyla üreteç, tanım kümesi $\mathcal{H}$ olan $a I$'dır.
:::

::: answer chk:ston-stone
1. $(V(t) x - x)/t = c \, (U(ct) x - x)/(ct)$'dir. $c \ne 0$ olduğundan $ct \to 0$, ancak ve ancak $t \to 0$ ise geçerlidir, dolayısıyla sol tarafın limiti ancak ve ancak $x \in D(A)$ ise vardır ve bu limit $c \, i A x = i (cA) x$'tir.
2. İntegral $(1 - e^{-(1 - i\lambda) T})/(1 - i\lambda)$'dır. $1/(1 - i\lambda)$'dan farkı, modülü $e^{-T}/\sqrt{1 + \lambda^2}$ olan $e^{-(1 - i\lambda) T}/(1 - i\lambda)$'dır.
:::

::: answer chk:ston-cores
1. $\langle f, D f \rangle = -i \int f (x f' + \frac12 f) \, dx$'tir. Bir kısmi integrasyon $\int x f f' \, dx = \frac12 \int x (f^2)' \, dx = -\frac12 \int f^2 \, dx$ verir, dolayısıyla integral $0$'dır.
2. $f$'nin desteği $a > 0$ olan $[a, b]$ içindeyse, $U(\theta) f$ pürüzsüzdür ve desteği $[e^{-\theta} a, e^{-\theta} b] \subset (0, \infty)$ içindedir. $f(x + s)$ ötelemesinin desteği $[a - s, b - s]$ içindedir; bu aralık $s > a$ için $(-\infty, 0)$ ile kesişir, dolayısıyla $f \ne 0$ iken öteleme alt uzayda değildir.
:::

::: answer chk:ston-rage
1. $\mu_x = \frac13 (\delta_{2\pi} + \delta_{6\pi} + \delta_{10\pi})$'dir, dolayısıyla limit $3 \cdot \frac19 = \frac13$'tür.
2. $K = I$ için zaman ortalaması her $T$ için $\lVert x \rVert^2$'dir. Sonsuz boyutta $I$ kompakt değildir; sonlu boyutta ise her spektral ölçü atomların sonlu bir toplamıdır, dolayısıyla $\mathcal{H}_c = \{ 0 \}$'dır. İki durumun hiçbirinde teorem $K = I$ ve $x \ne 0$ için uygulanamaz.
:::

::: answer chk:ston-trotter
1. Köşegen matrisler değişmelidir ve $e^{itA/n}$, $e^{itB/n}$, elemanları $e^{ita_j/n}$, $e^{itb_j/n}$ olan köşegen matrislerdir. Çarpımlarının elemanları $e^{it(a_j + b_j)/n}$'dir ve $n$-inci kuvvetinin elemanları $e^{it(a_j + b_j)}$'dir; bunlar $e^{it(A + B)}$'nin elemanlarıdır.
2. $\tau^3$ mertebesindeki terimler dışında $e^{i\tau A} e^{i\tau B} = (1 + i\tau A - \frac{\tau^2}{2} A^2)(1 + i\tau B - \frac{\tau^2}{2} B^2) = 1 + i\tau (A + B) - \frac{\tau^2}{2} (A^2 + 2AB + B^2)$ ve $e^{i\tau(A + B)} = 1 + i\tau (A + B) - \frac{\tau^2}{2} (A^2 + AB + BA + B^2)$'dir. Fark $-\frac{\tau^2}{2} (AB - BA)$'dır. $M = \lVert A \rVert + \lVert B \rVert$ ile, iki taraftan herhangi birinin ihmal edilen terimleri normda en çok $\sum_{k \ge 3} (|\tau| M)^k / k! \le (|\tau| M)^3 e^{|\tau| M}$'dir.
:::

::: answer chk:ston-computing
1. $\frac1N \sum_j e^{2\pi i j (k - l)/N} = \delta_{kl}$ olduğundan $F_{jk} = e^{-2\pi i jk/N}/\sqrt N$ matrisinin sütunları ortonormaldir, dolayısıyla matris üniterdir. Dönüşüm $\sqrt N F$'dir ve $N$'ye bölünen ters dönüşüm $F^* / \sqrt N$'dir, dolayısıyla bir bölünmüş adım $F$, $F^*$ ve elemanlarının modülü $1$ olan köşegen matrislerin bir çarpımıdır. Demek ki üniterdir ve $h \sum_j |u_j|^2$'yi korur.
2. Ortalama $\frac14 + \frac14 + 2 \cdot \frac14 \operatorname{sinc}(T\delta) = \frac12 + \frac{\sin(T\delta)}{2T\delta}$'dır. Limiti $\frac12$'dir ve $T \ge 50/\delta$ için fark en çok $1/(2T\delta) \le \frac{1}{100}$'dür.
:::

::: solution exr:ston-multiplication-generator
$|e^{itg}| = 1$ olduğundan $U(t)$, tersi $U(-t)$ olan bir izometridir, dolayısıyla üniterdir ve noktasal olarak $U(s) U(t) = U(s + t)$'dir. $\lVert U(t) u - u \rVert^2 = \int |e^{itg} - 1|^2 |u|^2 \, d\mu$'dür; burada integrali alınan fonksiyon $0$'a yakınsar ve en çok $4 |u|^2$'dir, dolayısıyla baskın yakınsaklık $0$'da süreklilik verir; bu da yeter.

$A$ üreteç olsun. $g u \in L^2$ ise noktasal olarak $(e^{itg} - 1)/t \to i g$'dir ve $|e^{iy} - 1| \le |y|$ olduğundan $|(e^{itg} - 1)/t| \le |g|$'dir. Demek ki $|(e^{itg} - 1) u / t - i g u|^2 \le 4 |g u|^2$'dir ve baskın yakınsaklık $(U(t) u - u)/t \to i g u$ verir. Demek ki $M_g \subset A$'dır. Tersine $u \in D(A)$ olsun; o zaman $L^2$'de $(U(t) u - u)/t \to w$'dir. Bir $t_k \to 0$ dizisi için bir alt dizi hemen her yerde $w$'ye yakınsar. Noktasal olarak oranlar $i g u$'ya yakınsar, dolayısıyla hemen her yerde $w = i g u$'dur. O zaman $g u = -i w \in L^2$ ve $A u = g u$'dur. Demek ki $A = M_g$'dir.
:::

::: solution exr:ston-weyl-relations
@ex:spub-multiplication-pvm gereğince $e^{itQ}$, $e^{itx}$ ile çarpmadır. @ex:ston-translations gereğince $(e^{isP} u)(x) = u(x + s)$'dir. O zaman şu geçerlidir:
$$ (e^{isP} e^{itQ} u)(x) = e^{it(x + s)} u(x + s) = e^{ist} (e^{itQ} e^{isP} u)(x) . $$
$u \in \mathcal{S}(\mathbb{R})$ olsun. Her $t$ için $e^{itQ} u \in \mathcal{S} \subset D(P)$'dir ve @prop:ston-exp önermesinin 2. maddesiyle bağıntının $s$'ye göre $s = 0$'da türevini almak $i P e^{itQ} u = it e^{itQ} u + e^{itQ} i P u$, yani şunu verir:
$$ P \, \frac{e^{itQ} u - u}{t} = e^{itQ} u + \frac{e^{itQ} P u - P u}{t} . $$
$t \to 0$ iken soldaki oran @exr:ston-multiplication-generator gereğince $i Q u$'ya yakınsar ve $P u \in \mathcal{S} \subset D(Q)$ olduğundan sağ taraf $u + i Q P u$'ya yakınsar. $P$ kapalı olduğundan $i Q u \in D(P)$ ve $i P Q u = u + i Q P u$'dur. $-i$ ile çarpmak $(P Q - Q P) u = -i u$ verir.
:::

::: solution exr:ston-oscillator-period
@prop:plch-hermite-transform ve ondan önceki metin gereğince $e_n$, $H_n(-y) = (-1)^n H_n(y)$ olmak üzere $H_n(\sqrt{2\pi} x) e^{-\pi x^2}$'nin bir katıdır, dolayısıyla $\Pi e_n = (-1)^n e_n$'dir. @prop:spub-oscillator gereğince $e^{-it\bar H} e_n = e^{-2\pi i t (2n + 1)} e_n$'dir. $t = \frac14$'te çarpan $e^{-i\pi/2} e^{-i\pi n} = -i (-1)^n$'dir, dolayısıyla $e^{-i\bar H/4}$ ve $-i\Pi$, $e_n$ tabanı üzerinde çakışır. İkisi de sınırlıdır, dolayısıyla eşittirler. $t = \frac12$'de çarpan $e^{-i\pi(2n + 1)} = -1$'dir, dolayısıyla $e^{-i\bar H/2} = -I$'dır ve kare almak $e^{-i\bar H} = I$ verir. Demek ki grubun periyodu $1$'dir ve $e^{-i(t + 1/2)\bar H} = -e^{-it\bar H}$'dir. Son olarak $e^{-i\bar H/4} u = -i \Pi u = -i e^{-\pi(x + a)^2}$'dir: çeyrek periyot sonra Gauss fonksiyonu ayna noktasındadır.
:::

::: solution exr:ston-dilation-unitary
$y = e^\theta x$ ile $dy = e^{n\theta} dx$'tir, dolayısıyla $\int |e^{n\theta/2} f(e^\theta x)|^2 \, dx = \int |f(y)|^2 \, dy$'dir ve $U(\theta)$ bir izometridir. Sonra $(U(\theta) U(\varphi) f)(x) = e^{n\theta/2} e^{n\varphi/2} f(e^\varphi e^\theta x) = (U(\theta + \varphi) f)(x)$'tir. $U(0) = I$ olduğundan $U(-\theta)$, $U(\theta)$'nın iki yanlı tersidir, dolayısıyla $U(\theta)$ örten ve üniterdir. Gauss fonksiyonu için şu geçerlidir:
$$ \langle g, U(\theta) g \rangle = e^{n\theta/2} \int e^{-\pi (1 + e^{2\theta}) |x|^2} \, dx = e^{n\theta/2} (1 + e^{2\theta})^{-n/2} , $$
ve $\lVert g \rVert^2 = 2^{-n/2}$'dir, dolayısıyla oran $(2 e^\theta / (1 + e^{2\theta}))^{n/2} = (\cosh \theta)^{-n/2}$'dir.
:::

::: solution exr:ston-exp-multiplication
$W$, $(X, \mu)$ ve $g$, @thm:spub-multiplication-form teoremindeki gibi olsun. O zaman $W^{-1} e^{itA} W = M_{e^{itg}}$ ve $W^{-1} D(A) = D(M_g)$'dir. Üniter bir $W$, güçlü sürekliliği, grup yasasını, üniterliği ve oranların limitlerini bir uzaydan ötekine taşır: $(e^{itA} x - x)/t = W (M_{e^{itg}} W^{-1} x - W^{-1} x)/t$'dir ve bu, ancak ve ancak içerideki oran yakınsıyorsa yakınsar. Demek ki $A$ için 1. ve 2. maddeler, $M_g$ için 1. ve 2. maddelerdir; bunlar da @exr:ston-multiplication-generator alıştırmasıdır. 3. madde için $|e^{itg} g u| = |g u|$'dur, dolayısıyla $M_{e^{itg}}$, $D(M_g)$'yi kendi üzerine örten olarak götürür ve orada, noktasal olarak, $M_g$ ile değişmelidir. Geri eşlemek $U(t) D(A) = D(A)$ ve $A U(t) x = U(t) A x$ verir. O zaman $(U(t + h) x - U(t) x)/h = U(t) (U(h) x - x)/h \to U(t) i A x = i A U(t) x$'tir.
:::

::: solution exr:ston-spectral-mapping
$\Omega_\varepsilon = \{ \lambda : |f(\lambda) - z| < \varepsilon \}$ olsun. $z$, $E$-esas görüntüde değilse bir $\varepsilon > 0$ için $E(\Omega_\varepsilon) = 0$'dır. $\Omega_\varepsilon$'un dışında $h = (f - z)^{-1}$ ve üzerinde $h = 0$ olsun. O zaman $|h| \le 1/\varepsilon$'dur, dolayısıyla $h(A)$ sınırlıdır ve $E$-sıfır $\Omega_\varepsilon$ kümesinin dışında $(f - z) h = 1$'dir. @prop:spub-integral önermesinin 3. maddesi gereğince, $f(A) - z = (f - z)(A)$ kullanılarak, $(f(A) - z) h(A) = ((f - z) h)(A) = I$ ve $h(A) (f(A) - z) \subset I$ elde edilir. Demek ki $f(A) - z$'nin sınırlı bir $h(A)$ tersi vardır ve $z \notin \sigma(f(A))$'dır.

$z$, $E$-esas görüntüdeyse $\varepsilon > 0$ olsun ve $E(\Omega_\varepsilon)$'un görüntüsünde bir $x$ birim vektörü alın. O zaman $\mu_x$, $|f| < |z| + \varepsilon$ olan $\Omega_\varepsilon$ üzerinde yaşar, dolayısıyla $x \in D(f(A))$ ve $\lVert (f(A) - z) x \rVert^2 = \int_{\Omega_\varepsilon} |f - z|^2 \, d\mu_x \le \varepsilon^2$'dir. Sınırlı bir $R$ tersi, her $\varepsilon$ için $1 = \lVert R (f(A) - z) x \rVert \le \lVert R \rVert \varepsilon$ verirdi; bu olanaksızdır. Demek ki $z \in \sigma(f(A))$'dır.

$f$ sürekli olsun. $\lambda_0 \in \sigma(A) = \operatorname{supp} E$ (@prop:spub-spectrum-support) ile $z = f(\lambda_0)$ ise $\Omega_\varepsilon$, $\lambda_0$'ı içeren açık bir kümedir, dolayısıyla $E(\Omega_\varepsilon) \ne 0$'dır. Demek ki $f(\sigma(A))$ esas görüntünün içindedir; esas görüntü ise kapalıdır, çünkü tümleyeni tanım gereğince açıktır. Tersine, $z$, $f(\sigma(A))$'nın kapanışında değilse bir $\varepsilon > 0$ için $\sigma(A)$ üzerinde $|f - z| \ge \varepsilon$'dur, dolayısıyla $\Omega_\varepsilon \subset \mathbb{R} \setminus \sigma(A)$, $E$-sıfırdır.

$L^2(\mathbb{R})$ üzerinde $A = M_x$ için $E(\mathbb{Q})$, $\chi_{\mathbb{Q}}$ ile çarpmadır; bu da $\mathbb{Q}$ sıfır ölçülü bir küme olduğundan $0$'dır. Demek ki $E$-sıfır bir kümenin dışında $\chi_{\mathbb{Q}} = 0$'dır, $\chi_{\mathbb{Q}}(A) = 0$'dır ve, $\chi_{\mathbb{Q}}$, $\sigma(A) = \mathbb{R}$ üzerinde $0$ ve $1$ değerlerini aldığı hâlde, $\sigma(\chi_{\mathbb{Q}}(A)) = \{ 0 \}$'dır.
:::

::: solution exr:ston-fractional
$\lambda > 0$ için $u = t\lambda$ değişken değiştirmesi $\int_0^\infty (1 - e^{-t\lambda}) t^{-1-s} \, dt = \lambda^s \int_0^\infty (1 - e^{-u}) u^{-1-s} \, du$ verir. $(1 - e^{-u}) u^{-s}/s$ sınır terimleri $0$'da ve $\infty$'da $0$'a yakınsamak üzere, bir kısmi integrasyon son integrali $\frac1s \int_0^\infty e^{-u} u^{-s} \, du = \Gamma(1 - s)/s$'ye dönüştürür. $\lambda = 0$ için @eq:ston-subordination eşitliğinin iki tarafı da $0$'dır.

$\lambda \ge 0$ için $0 \le 1 - e^{-t\lambda} \le \min(1, t\lambda)$ olduğundan @eq:spub-unbounded-norm, $\lVert x - e^{-tA} x \rVert \le \min(\lVert x \rVert, t \lVert A x \rVert)$ verir. $t \mapsto e^{-tA} x$ dönüşümü @prop:ston-calculus-rules önermesinin 3. maddesi gereğince süreklidir ve integrali alınan fonksiyonun normu $0$'ın yakınında en çok $\lVert A x \rVert t^{-s}$, $\infty$'un yakınında en çok $\lVert x \rVert t^{-1-s}$'dir, dolayısıyla integral normda yakınsar.

$0 < a < b$ ve $h_{a, b}(\lambda) = \int_a^b (1 - e^{-t\lambda}) t^{-1-s} \, dt$ olsun; bu, $[0, \infty)$ üzerinde sınırlı bir fonksiyondur. Bir $\sum_k (x - e^{-t_k A} x) t_k^{-1-s} \Delta t_k$ Riemann toplamı, $r(\lambda) = \sum_k (1 - e^{-t_k \lambda}) t_k^{-1-s} \Delta t_k$ fonksiyonu için $r(A) x$'tir. Bu fonksiyonlar $\sum_k t_k^{-1-s} \Delta t_k$ ile, ince bölüntüler için düzgün olarak, sınırlıdır ve noktasal olarak $h_{a, b}$'ye yakınsar; dolayısıyla @prop:ston-calculus-rules önermesinin 3. maddesi gereğince Riemann toplamları $h_{a, b}(A) x$'e yakınsar. Demek ki $[a, b]$ üzerindeki integral $h_{a, b}(A) x$'tir. $a \to 0$ ve $b \to \infty$ iken $h_{a, b}(\lambda)$, @eq:ston-subordination gereğince artarak $\Gamma(1 - s) \lambda^s / s$'ye yakınsar ve $x \in D(A)$ için $L^2(\mu_x)$'te olan $1 + \lambda$ ile $\lambda^s \le 1 + \lambda$'dır. @prop:ston-calculus-rules önermesinin 3. maddesi, $F = \Gamma(1 - s)(1 + \lambda)/s$ ile, $h_{a, b}(A) x \to \frac{\Gamma(1 - s)}{s} A^s x$ verir; bu da @eq:ston-fractional eşitliğidir.

$A = -\Delta$ için, $m(\lambda) = \lambda^s$ ile @prop:ston-multiplier, $|\xi|^{2s} \hat u \in L^2$ olan $u$'ların tanım kümesi üzerinde $(4\pi^2 |\xi|^2)^s = (2\pi |\xi|)^{2s}$ çarpanını verir. $r \ge 0$ ve $p > 0$ için $(1 + r)^p \ge \max(1, r^p) \ge \frac12 (1 + r^p)$ olduğundan $(1 + |\xi|^2)^{2s}$, $\frac12 (1 + |\xi|^{4s})$ ile $2^{2s} (1 + |\xi|^{4s})$ arasındadır; bu tanım kümesi $H^{2s}(\mathbb{R}^n)$'dir.
:::

::: solution exr:ston-weak-continuity
$U(t)$ bir izometri olduğundan $\lVert U(t) x - x \rVert^2 = \lVert U(t) x \rVert^2 + \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, U(t) x \rangle = 2 \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, U(t) x \rangle$'tir. $t \to 0$ iken $\langle x, U(t) x \rangle \to \langle x, x \rangle$'tir, dolayısıyla sağ taraf $0$'a yakınsar ve $0$'daki süreklilik her yerde süreklilik verir.

Büzülmeler için özdeşlik $\lVert T x - x \rVert^2 \le 2 \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, T x \rangle$ eşitsizliğine dönüşür, dolayısıyla $0$'daki zayıf süreklilik yine $T(t) x \to x$ verir. Büzülmelerden oluşan bir $T(t)$, $t \ge 0$, yarı grubu için bu, $[0, \infty)$ üzerinde süreklilik verir, çünkü $0 < h \le t$ için $\lVert T(t + h) x - T(t) x \rVert \le \lVert T(h) x - x \rVert$ ve $\lVert T(t - h) x - T(t) x \rVert \le \lVert x - T(h) x \rVert$'tir. Büzülmelerden oluşan bir grup kendiliğinden üniterdir: $T(t)$'nin ve tersi $T(-t)$'nin normu en çok $1$'dir, dolayısıyla $T(t)$ tersinir bir izometridir.
:::

::: solution exr:ston-ac-decay
$y = x \in \mathcal{H}_{ac}$ olsun. O zaman $\mu_x \ll \lambda$'dır ve @thm:radn-radon-nikodym, $0 \le \rho \in L^1(\mathbb{R})$ ile $\mu_x = \rho \, d\lambda$ verir. @eq:ston-return gereğince $\langle x, e^{-itA} x \rangle = \int e^{-it\lambda} \rho(\lambda) \, d\lambda = \hat \rho(t/2\pi)$'dir; bu, @thm:ftr-riemann-lebesgue gereğince $|t| \to \infty$ iken $0$'a yakınsar. $y \in \mathcal{H}_{ac}$ için, @thm:ston-rage teoreminin ispatındaki kutuplama özdeşliği $\langle y, e^{-itA} x \rangle$'i, $v_k = x + i^k y \in \mathcal{H}_{ac}$ ile $\frac14 \sum_k i^k \langle v_k, e^{-itA} v_k \rangle$ olarak yazar ve her terim $0$'a yakınsar. Genel $y$ için $e^{-itA} x \in \mathcal{H}_{ac}$'dir, dolayısıyla $P_{ac}$, $\mathcal{H}_{ac}$ üzerine izdüşüm olmak üzere $\langle y, e^{-itA} x \rangle = \langle P_{ac} y, e^{-itA} x \rangle \to 0$'dır.

$u = 2^{1/4} e^{-\pi x^2}$ için $|\hat u|^2 = \sqrt2 e^{-2\pi \xi^2}$'dir ve $e^{-itH}$'nin çarpanı $e^{-4\pi^2 i t \xi^2}$'dir, dolayısıyla $\langle u, e^{-itH} u \rangle = \sqrt2 \int e^{-\pi (2 + 4\pi i t) \xi^2} \, d\xi = (1 + 2\pi i t)^{-1/2}$'dir. Modülü $(1 + 4\pi^2 t^2)^{-1/4} \sim |2\pi t|^{-1/2}$'dir.
:::

::: solution exr:ston-half-line
$\int_t^\infty |u(x - t)|^2 \, dx = \lVert u \rVert^2$'dir, dolayısıyla $S(t)$ bir izometridir; görüntüsü $(0, t)$ üzerinde $0$ olan fonksiyonların içindedir, dolayısıyla $t > 0$ için örten değildir. Yarı grup yasası noktasal olarak geçerlidir. $u \in C_c(0, \infty)$ için, destekler $t$'ye bağlı olmayan sınırlı bir kümede kalarak, $S(t) u \to u$ düzgün, dolayısıyla $L^2$'de geçerlidir; $S(t)$'ler izometri olduğundan bu bütün $u$'lara genişler ve $t > 0$'da süreklilik @exr:ston-weak-continuity alıştırmasındaki gibi çıkar. $\langle v, S(t) u \rangle = \int_t^\infty \overline{v(x)} u(x - t) \, dx = \int_0^\infty \overline{v(y + t)} u(y) \, dy$ eşitliğinden $(S(t)^* v)(x) = v(x + t)$ çıkar.

$u \in D(B)$ için, $u(0) = 0$ olduğundan $u$'nun $0$ ile $\tilde u$ genişlemesi $H^1(\mathbb{R})$'dedir ve $S(t) u$, $\tilde u(\cdot - t)$'nin kısıtlamasıdır. @ex:ston-translations gereğince $L^2(\mathbb{R})$'de $(\tilde u(\cdot - t) - \tilde u)/t \to -\tilde u'$ olur ve kısıtlama $(S(t) u - u)/t \to -u'$ verir. $B$'nin grafik normu $H^1$ normudur ve $|u(0)|^2 = -\int_0^\infty (|u|^2)' \, dx$ eşitliğinden $|u(0)|^2 \le 2 \lVert u \rVert \lVert u' \rVert$'dür, dolayısıyla $D(B)$, $H^1(0, \infty)$'da kapalıdır ve $B$ kapalıdır. $u(0) = v(0) = 0$ ile bir kısmi integrasyon $B$'nin simetrik olduğunu gösterir. $\langle v, B u \rangle = \langle w, u \rangle$'yu $u \in C_c^\infty(0, \infty)$ ile test etmek, $v \in D(B^*)$'ın zayıf türevinin $i w$ olduğunu gösterir, dolayısıyla $H^1(0, \infty)$'un tamamı üzerinde, hiçbir sınır koşulu olmadan, $B^* = -i \frac{d}{dx}$'tir. O zaman $\ker(B^* - i)$, $e^{-x}$ tarafından gerilir, $\ker(B^* + i)$ ise $e^x \notin L^2$ tarafından gerilirdi, dolayısıyla $(n_+, n_-) = (1, 0)$'dır. Bir üniter grup $t \ge 0$ için $U(t) = S(t)$ eşitliğini sağlasaydı $S(t)$ üniter olurdu; oysa değildir.

$T$, $B \subset T$ olan öz-eşlenik bir operatör olsun. $n_- = 0$ olduğundan $\operatorname{ran}(B - i)$ yoğundur; $B$ kapalı ve $\lVert (B - i) u \rVert \ge \lVert u \rVert$ olduğundan kapalıdır da. Demek ki $\operatorname{ran}(B - i) = L^2(0, \infty)$'dur. $x \in D(T)$ için $(B - i) y = (T - i) x$ olan bir $y \in D(B)$ seçin. O zaman $(T - i)(x - y) = 0$'dır ve $T - i$ birebirdir, dolayısıyla $x = y$'dir. Buradan $T = B$ çıkar. Ama $\operatorname{ran}(B + i) = K_+^\perp \ne L^2(0, \infty)$'dur, dolayısıyla $B$ öz-eşlenik değildir; bu bir çelişkidir.
:::

::: solution exr:ston-rage-pp
$A x = \lambda x$ ise @chk:ston-groups gereğince $\mu_x = \lVert x \rVert^2 \delta_\lambda$'dır, dolayısıyla özvektörler kapalı $\mathcal{H}_{pp}$ alt uzayındadır ve kapalı germeleri de oradadır. Tersine $x \in \mathcal{H}_{pp}$ olsun; o zaman $\mu_x$, sayılabilir bir $\{ \lambda_k \}$ kümesi üzerinde yaşar. O zaman $\lVert x - \sum_{k \le m} E(\{ \lambda_k \}) x \rVert^2 = \mu_x(\mathbb{R} \setminus \{ \lambda_1, \dots, \lambda_m \}) \to 0$'dır ve her $E(\{ \lambda_k \}) x$, @prop:spub-integral önermesinin 3. maddesi gereğince, özdeğeri $\lambda_k$ olan bir özvektördür. Bunlar ortogonaldir, dolayısıyla ortonormal özvektörlerle $x = \sum_k c_k \varphi_k$'dir.

O zaman $e^{-itA} x = \sum_k c_k e^{-it\lambda_k} \varphi_k$, $K = \{ \sum_k a_k \varphi_k : |a_k| = |c_k| \}$ kümesindedir. $K$ kapalıdır: $\sum_k a_k^{(j)} \varphi_k \to v$ ise katsayılar yakınsar ve $v \in K$'dir. $K$ tümüyle sınırlıdır: $\varepsilon > 0$ verildiğinde $\sum_{k > m} |c_k|^2 \le \varepsilon^2$ olan bir $m$ seçin; $\sum_{k \le m} a_k \varphi_k$ vektörleri $m$ boyutlu bir uzayda, sonlu sayıda $\varepsilon$-yuvarla örtülen kompakt bir küme oluşturur ve $K$'nin her noktası bunların merkezlerinden birine en çok $2\varepsilon$ uzaklıktadır. Demek ki $K$ kompakttır ve yörüngenin kapanışı kompakttır.

$A = H$, $f_R(v) = \lVert \chi_{\{|x| > R\}} v \rVert$ ve $K'$, yörüngenin kapanışı olsun. Her $f_R$ süreklidir, $R$ arttıkça $f_R$ azalır ve baskın yakınsaklık gereğince her $v$ için $f_R(v) \to 0$'dır. Kompakt $K'$ kümesi üzerinde Dini teoremi gereğince $\sup_{K'} f_R \to 0$'dır; bu da iddiadır.
:::

::: solution exr:ston-oscillator-core
$\Phi_k$'ler $\mathcal{S}(\mathbb{R}^n)$'dedir ve bir boyutlu $H e_m = 2\pi(2m + 1) e_m$ denklemleri gereğince $H_n \Phi_k = \sum_j (-\partial_j^2 + 4\pi^2 x_j^2) \Phi_k = 2\pi (2|k| + n) \Phi_k$'dir. $\lambda_k = 2\pi(2|k| + n)$ olsun. $u \in \mathcal{S}(\mathbb{R}^n)$ için kısmi integrasyon $\langle \Phi_k, H_n u \rangle = \lambda_k \langle \Phi_k, u \rangle$ verir, dolayısıyla $\sum_k \lambda_k^2 |\langle \Phi_k, u \rangle|^2 = \lVert H_n u \rVert^2 < \infty$'dur. Demek ki $u \in D(\bar H_n)$ ve $\bar H_n u = H_n u$'dur ve $\bar H_n$, $H_n$'yi genişletir.

$\Phi_k$'lerin $D_0$ germesi yoğundur, $D(\bar H_n)$'nin içindedir ve $e^{-it\bar H_n}$ her $\Phi_k$'yi $e^{-it\lambda_k}$ ile çarpar, dolayısıyla $D_0$ değişmezdir. @thm:ston-core gereğince, $t$ yerine $-t$ konarak, $D_0$, $\bar H_n$ için bir öz tanım kümesidir. $D_0 \subset \mathcal{S} \subset D(\bar H_n)$ olduğundan $H_n$'nin kapanışı, $\bar H_n$'nin $D_0$'a kısıtlamasının kapanışını, yani $\bar H_n$'yi içerir ve kapalı $\bar H_n$ operatörünün içindedir. Demek ki $\mathcal{S}$ bir öz tanım kümesidir ve $\bar H_n$, $H_n$'nin kapanışıdır.

Genleşmeler $\mathcal{S}$'yi kendi üzerine örten olarak götürür ve @prop:ston-dilation gereğince, $V = |x|^2$ ve $\beta = -2$ ile, $\mathcal{S}$ üzerinde $U(\theta) H_n U(\theta)^{-1} = e^{-2\theta} (-\Delta) + 4\pi^2 e^{2\theta} |x|^2$'dir. $e^{2\theta} = 1/2\pi$ için bu, $2\pi (-\Delta + |x|^2)$'dir. Demek ki $\mathcal{S}$ üzerinde $-\Delta + |x|^2$, $\frac{1}{2\pi} U(\theta) H_n U(\theta)^{-1}$'dir; kapanışı, öz-eşlenik olan ve $\mathcal{S}$'nin bir öz tanım kümesi olduğu $\frac{1}{2\pi} U(\theta) \bar H_n U(\theta)^{-1}$ operatörüdür ve $U(\theta) \Phi_k$ özvektörlerinin özdeğerleri $\lambda_k / 2\pi = 2|k| + n$'dir.
:::

::: solution exr:ston-euler-rate
$a = n \log(1 + \frac sn)$ ve $b = s$ olsun; o zaman $0 \le b - a \le \frac{s^2}{2n}$'dir ve $\delta_n$'deki fark $e^{-a} - e^{-b} \in [0, e^{-a} (b - a)]$'dır. $s \le \sqrt n$ için $a \ge s - \frac{s^2}{2n} \ge s - \frac12$'dir, dolayısıyla $s^2 e^{-s} \le 4 e^{-2}$ olduğundan fark en çok $e^{1/2} \frac{s^2 e^{-s}}{2n} \le \frac{2 e^{-3/2}}{n} < \frac1n$'dir. $s \ge \sqrt n$ için fark en çok $(1 + \frac sn)^{-n} \le (1 + \frac{1}{\sqrt n})^{-n}$'dir ve $n \log(1 + \frac{1}{\sqrt n}) \ge \sqrt n - \frac12$'dir. Son olarak $e^{1/2 - \sqrt n} \le \frac1n$, $r = \sqrt n \ge 1$ için $r - \frac12 \ge 2 \log r$ demektir; $r - \frac12 - 2 \log r$ fonksiyonunun minimumu $r = 2$'deki $\frac32 - 2 \log 2 > 0$'dır. Demek ki $\delta_n \le \frac1n$'dir ve @prop:ston-euler operatör sınırını verir.

$s$'yi sabit tutalım; $a = s - \frac{s^2}{2n} + O(n^{-2})$'dir, dolayısıyla $n (e^{-a} - e^{-s}) \to \frac{s^2}{2} e^{-s}$ olur; bunun maksimumu $s = 2$'deki $2 e^{-2}$'dir. Demek ki $\liminf n \delta_n \ge 2 e^{-2}$'dir. $s \le n^{1/3}$ için $n (e^{-a} - e^{-b}) \le e^{s^2/2n} \frac{s^2}{2} e^{-s} \le e^{n^{-1/3}/2} \, 2 e^{-2}$'dir ve $s \ge n^{1/3}$ için en çok $n (1 + n^{-2/3})^{-n} \le n e^{-n^{1/3} + n^{-1/3}/2} \to 0$'dır. Demek ki $\limsup n \delta_n \le 2 e^{-2}$'dir.
:::

::: solution exr:ston-strang-order
Üç serinin $S(\tau)$ çarpımı, $\tau^3$ mertebesindeki terimler dışında, $1 + i\tau (A + B) + (i\tau)^2 c_2$'dir; burada $c_2$ şudur:
$$ c_2 = \frac{A^2}{8} + \frac{B^2}{2} + \frac{A^2}{8} + \frac{A B}{2} + \frac{A^2}{4} + \frac{B A}{2} = \frac{(A + B)^2}{2} , $$
bu da $V(\tau)$'da $(i\tau)^2$'nin katsayısıdır. $M = \lVert A \rVert + \lVert B \rVert$ ile, $S(\tau)$ ve $V(\tau)$'nun her birinde derecesi en az $3$ olan terimlerin normu en çok $\sum_{k \ge 3} (|\tau| M)^k / k! \le (|\tau| M)^3 e^{|\tau| M}$'dir, dolayısıyla $\lVert S(\tau) - V(\tau) \rVert \le 2 (|\tau| M)^3 e^{|\tau| M}$'dir. @thm:ston-trotter teoreminin ispatının 2. adımındaki teleskopik toplam, üniter çarpanlarla, $|t| \le 1$ için $\lVert S(t/n)^n - V(t) \rVert \le n \lVert S(t/n) - V(t/n) \rVert \le 2 M^3 e^M |t|^3 / n^2$ verir.

$S(-\tau) = e^{-i\tau A/2} e^{-i\tau B} e^{-i\tau A/2}$, çarpanlar ortadan başlayarak birbirini götürdüğünden, $S(\tau)$'nun tersidir. Küçük $|\tau|$ için $\lVert S(\tau) - I \rVert < 1$'dir ve logaritmanın kuvvet serisiyle tanımlanan $L(\tau) = \log S(\tau)$, $e^{L(\tau)} = S(\tau)$ olan, $\tau$'nun analitik bir fonksiyonudur. $I$'ya yakın bir operatörün tersinin logaritması, logaritmasının eksi işaretlisidir, dolayısıyla $L(-\tau) = -L(\tau)$'dur ve $L$'nin kuvvet serisinde yalnızca derecesi tek sayı olan terimler vardır: $L(\tau) = i\tau (A + B) + \tau^3 L_3 + \tau^5 L_5 + \dots$. Demek ki $S(\tau) = e^{i\tau (A + B) + \tau^3 L_3 + O(\tau^5)}$'tir ve üs içinde $\tau^2$ ya da $\tau^4$ mertebesinde terim yoktur.
:::

::: solution exr:ston-stone-announcement
1. $\varphi_x$ süreklidir ve $U(t_k - t_j) = U(t_j)^* U(t_k)$ olduğundan $\sum_{j, k} \overline{c_j} c_k \varphi_x(t_k - t_j) = \lVert \sum_k c_k U(t_k) x \rVert^2 \ge 0$'dır. Bochner teoremi $\mu_x$'i verir ve $\mu_x(\mathbb{R}) = \varphi_x(0) = \lVert x \rVert^2$'dir.
2. $\mu_{y, x} = \frac14 \sum_k i^k \mu_{x + i^k y}$ olsun. @thm:ston-rage teoreminin ispatındaki kutuplama özdeşliği gereğince $\langle y, U(t) x \rangle = \int e^{it\lambda} \, d\mu_{y, x}$'tir. Sonlu karmaşık bir ölçü dönüşümüyle belirlenir: $\overline \nu$'nün dönüşümü $\overline{\hat\nu(-t)}$'dir, dolayısıyla $\nu$'nün dönüşümü sıfırsa gerçek ve sanal kısımlarının dönüşümü de sıfırdır; dönüşümü sıfır olan gerçek bir $\nu^+ - \nu^-$ ölçüsü için ise, Bochner teoremindeki teklik gereğince, $\nu^+ = \nu^-$'dir. Demek ki $\mu_{y, x}$, $(y, x)$'e göre yarı çift doğrusaldır ve $|\mu_{y, x}(\Omega)| \le \frac14 \sum_k \lVert x + i^k y \rVert^2 = \lVert x \rVert^2 + \lVert y \rVert^2$'dir. $x$, $y$ yerine $s x$, $y/s$ koymak $|\mu_{y, x}(\Omega)| \le 2 \lVert x \rVert \lVert y \rVert$ verir, dolayısıyla $E(\Omega)$ sınırlıdır. $\langle x, U(t) y \rangle = \overline{\langle y, U(-t) x \rangle}$ eşitliğinden ve teklikten $\mu_{x, y} = \overline{\mu_{y, x}}$ çıkar, dolayısıyla $E(\Omega)$ öz-eşleniktir.
3. $\langle y, U(t) U(s) x \rangle = \langle y, U(t + s) x \rangle = \int e^{it\lambda} e^{is\lambda} \, d\mu_{y, x}$'tir, dolayısıyla $\mu_{y, U(s) x} = e^{is\lambda} \mu_{y, x}$'tir. Aynı biçimde $\mu_{U(-s) y, x} = \overline{\mu_{x, U(-s) y}} = e^{is\lambda} \mu_{y, x}$'tir, dolayısıyla $\langle y, E(\Omega) U(s) x \rangle = \langle y, U(s) E(\Omega) x \rangle$'tir. O zaman $\langle y, U(t) E(\Omega') x \rangle = \langle y, E(\Omega') U(t) x \rangle = \int_{\Omega'} e^{it\lambda} \, d\mu_{y, x}$'tir, dolayısıyla $\mu_{y, E(\Omega') x} = \chi_{\Omega'} \mu_{y, x}$'tir ve $\Omega$'daki değeri almak $E(\Omega) E(\Omega') = E(\Omega \cap \Omega')$ verir. Demek ki her $E(\Omega)$ bir ortogonal izdüşümdür, $E(\mathbb{R}) = U(0) = I$'dır ve sayılabilir toplamsallık zayıf olarak, dolayısıyla ayrık kümelerin $E(\Omega_k)$ ortogonal izdüşümleri için güçlü olarak geçerlidir.
4. $A$, @prop:spub-integral gereğince öz-eşleniktir ve $\langle y, e^{itA} x \rangle = \int e^{it\lambda} \, d\mu_{y, x} = \langle y, U(t) x \rangle$'tir, dolayısıyla $U(t) = e^{itA}$'dır.

Bu yol yalnızca $t \mapsto \langle x, U(t) x \rangle$'in sürekliliğini, Bochner teoreminde, kullanır ve $E$'yi $A$'dan önce bulur. @thm:ston-stone teoreminin ispatı ise güçlü sürekliliği, $D(A)$'yı yoğun yapan ve @eq:ston-resolvent-laplace içindeki rezolventi veren $x_\varphi$ vektör integrallerini kurmak için kullanır ve önce $A$'yı bulur. İkinci ispatın elle yaptığı analiz, Bochner teoreminde gizlidir.
:::

::: solution exr:ston-ruelle
Var olduğunda, $\lVert \chi_R e^{-itH} v \rVert^2$'nin zaman ortalamasının limiti için $M_R(v)$ yazın ve $N_R(v) = \sup_t \lVert (1 - \chi_R) e^{-itH} v \rVert$ olsun.

$x \in \mathcal{H}_c \cap D(H)$ olsun. $P_c$, $H$ ile değişmeli olduğundan $(H + i) x \in \mathcal{H}_c$'dir ve $\chi_R e^{-itH} x = \chi_R (H + i)^{-1} e^{-itH} (H + i) x$'tir, dolayısıyla kompakt $K = \chi_R (H + i)^{-1}$ ile @thm:ston-rage, $M_R(x) = 0$ verir. $P_c D(H) = \mathcal{H}_c \cap D(H)$ kümesi $\mathcal{H}_c$'de yoğundur. $x \in \mathcal{H}_c$ ve bu kümede $\lVert x - x' \rVert \le \varepsilon$ olan bir $x'$ için $\lVert \chi_R e^{-itH} x \rVert^2 \le 2 \lVert \chi_R e^{-itH} x' \rVert^2 + 2\varepsilon^2$'dir, dolayısıyla ortalamanın üst limiti en çok $2\varepsilon^2$'dir ve $M_R(x) = 0$'dır. $x \in \mathcal{H}_{pp}$ için @exr:ston-rage-pp, $N_R(x) \to 0$ verir; onun ispatı $\chi_R (H + i)^{-1}$'in kompaktlığını kullanmaz.

Şimdi $x = x_{pp} + x_c$ ve her $R$ için $M_R(x) = 0$ olsun. O zaman $\lVert a + b \rVert^2 \le 2 \lVert a \rVert^2 + 2 \lVert b \rVert^2$ gereğince $x_{pp} = x - x_c$'nin zaman ortalamaları $0$'a yakınsar. $N_R(x_{pp}) \le \frac12 \lVert x_{pp} \rVert$ olan bir $R$ seçin. O zaman bütün $t$'ler için $\lVert \chi_R e^{-itH} x_{pp} \rVert \ge \lVert x_{pp} \rVert - \lVert (1 - \chi_R) e^{-itH} x_{pp} \rVert \ge \frac12 \lVert x_{pp} \rVert$'dir, dolayısıyla zaman ortalaması en az $\frac14 \lVert x_{pp} \rVert^2$'dir. Buradan $x_{pp} = 0$ ve $x \in \mathcal{H}_c$ çıkar.

Son olarak $N_R(x) \to 0$ olsun. $N_R(x_{pp}) \to 0$ olduğundan $N_R(x_c) \le N_R(x) + N_R(x_{pp}) \to 0$ da geçerlidir. $N_R(x_c) \le \frac12 \lVert x_c \rVert$ olan bir $R$ seçin. Önceki gibi, bütün $t$'ler için $\lVert \chi_R e^{-itH} x_c \rVert \ge \frac12 \lVert x_c \rVert$'dir, oysa $M_R(x_c) = 0$'dır. Demek ki $x_c = P_c x = 0$ ve $x \in \mathcal{H}_{pp}$'dir.
:::

::: solution exr:ston-harmonic-split
`examples/N12/stone` paketindeki `TestHarmonic` testi bu hesabı yapar. $t = \frac14$'te ayrık normdaki göreli hatalar Lie adımı ve Strang adımı için şunlardır:

| $n$ | Lie | Strang |
|---|---|---|
| $50$ | $2.095 \cdot 10^{-3}$ | $2.093 \cdot 10^{-3}$ |
| $100$ | $5.234 \cdot 10^{-4}$ | $5.232 \cdot 10^{-4}$ |
| $200$ | $1.308 \cdot 10^{-4}$ | $1.308 \cdot 10^{-4}$ |
| $400$ | $3.270 \cdot 10^{-5}$ | $3.270 \cdot 10^{-5}$ |
| $800$ | $8.176 \cdot 10^{-6}$ | $8.176 \cdot 10^{-6}$ |

Adım sayısı her iki katına çıktığında iki hata da $4.00$'e bölünür, dolayısıyla iki adımın da mertebesi $2$'dir. $t = \frac18$'de, referansa göre, $n = 50, 100, 200, 400$ için Lie hataları $5.798 \cdot 10^{-2}$, $2.893 \cdot 10^{-2}$, $1.445 \cdot 10^{-2}$, $7.221 \cdot 10^{-3}$ ve Strang hataları $3.520 \cdot 10^{-4}$, $8.799 \cdot 10^{-5}$, $2.200 \cdot 10^{-5}$, $5.498 \cdot 10^{-6}$'dır: oranlar $2.00$ ve $4.00$'tür, dolayısıyla orada Lie adımının mertebesi $1$, Strang adımının mertebesi $2$'dir. Strang adımının mertebesi $2$ olduğundan, $25\,600$ adımlı referansın kesin çözüme uzaklığı en çok yaklaşık $10^{-9}$'dur.

@eq:ston-lie-strang gereğince Lie çarpımı, $P = e^{-i\tau V/2}$ ile $P^{-1} S^n P$'dir ve birinci mertebeden hatası $\frac{i\tau}{2} [V, e^{-itH}]$'dir. $t = \frac14$'te @exr:ston-oscillator-period gereğince $e^{-itH} = -i\Pi$'dir ve $V = 4\pi^2 x^2$ çift fonksiyondur, dolayısıyla $V$, $\Pi$ ile değişmelidir ve bu terim $0$'dır. $t = \frac18$'de özdeğerler $e^{-i\bar H/8} e_n = e^{-i\pi/4} (-i)^n e_n$ verir, dolayısıyla @prop:plch-hermite-transform gereğince $e^{-i\bar H/8} = e^{-i\pi/4} \mathcal{F}$'dir; bu ise $V$ ile değişmeli değildir. Oradaki kesin çözüm $e^{-i\pi/4} e^{-\pi x^2 - 2\pi i x}$, yani $u(0)$'ın dönüşümüdür ve komütatör terimi $\tau$ büyüklüğündedir.
:::

::: solution exr:ston-exp-unitary
`selfAdjoint.expUnitary`, bir C*-cebirinin öz-eşlenik kısmının bir $a$ elemanını, üniter grubun bir elemanı olarak $\exp(i a)$'ya gönderir; `Commute.expUnitary_add` ise değişmeli $a$ ve $b$ için $e^{i(a + b)} = e^{ia} e^{ib}$ yasasıdır. Bir Hilbert uzayı üzerindeki sınırlı operatörler Mathlib'de bir C*-cebiri oluşturur. Grup yasası için, ikisi de $a$'nın katı olduğundan $s a$ ve $t a$ değişmelidir.

```lean
import Mathlib

open Complex NormedSpace

/-- For a bounded self-adjoint operator `a` on a complex Hilbert space, `exp (i a)` is unitary. -/
example {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H] [CompleteSpace H]
    (a : H →L[ℂ] H) (ha : IsSelfAdjoint a) :
    exp (I • a) ∈ unitary (H →L[ℂ] H) :=
  (selfAdjoint.expUnitary ⟨a, ha⟩).prop

/-- The group law `U(s + t) = U(s) U(t)` for `U(t) = exp (i t a)`, with `t a` self-adjoint. -/
example {H : Type*} [NormedAddCommGroup H] [InnerProductSpace ℂ H] [CompleteSpace H]
    (a : H →L[ℂ] H) (ha : IsSelfAdjoint a) (s t : ℝ) :
    selfAdjoint.expUnitary ((s + t) • (⟨a, ha⟩ : selfAdjoint (H →L[ℂ] H))) =
      selfAdjoint.expUnitary (s • (⟨a, ha⟩ : selfAdjoint (H →L[ℂ] H))) *
        selfAdjoint.expUnitary (t • (⟨a, ha⟩ : selfAdjoint (H →L[ℂ] H))) := by
  rw [add_smul]
  exact Commute.expUnitary_add (((Commute.refl a).smul_left s).smul_right t)
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
