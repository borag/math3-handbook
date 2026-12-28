---
title: "Öz-eşlenik bir operatörün fonksiyonları"
source: content/N12-spectral-theory/05-stone-theorem/02-ston-calculus.md
source_hash: "4390e158"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$, izdüşüm değerli ölçüsü $E$ ve spektral ölçüleri $\mu_x$ olan öz-eşlenik bir operatör olsun. Bölüm 4, her Borel $f$ için $f(A) = \int f \, dE$'yi tanımlar (@def:spub-functional-calculus) ve cebirsel kurallarını ispatlar (@prop:spub-integral); bunlar sınırlı $f$ için @thm:spbd-borel-calculus teoreminin kurallarıdır. Bu kısım bunlara $f(A)$'nın ne zaman sınırlı olduğunu, fonksiyonların bileşkesinin nasıl alındığını ve $f(A)$'nın limitler altında nasıl davrandığını ekler. $E(N) = 0$ olan bir $N$ kümesine $E$-sıfır küme denir. $\lVert f \rVert_{E, \infty}$, $E$-sıfır bir kümenin dışında $|f| \le C$ olan en küçük $C$'dir ve $\infty$ olabilir. @prop:spub-spectrum-support gereğince $E(\mathbb{R} \setminus \sigma(A)) = 0$ olduğundan $\lVert f \rVert_{E, \infty} \le \sup_{\sigma(A)} |f|$'dir.

::: proposition prop:ston-calculus-rules (Hesabın kuralları)
$f$, $g$ ve $f_n$, $\mathbb{R}$ üzerinde Borel fonksiyonları olsun.

1. $f(A)$, ancak ve ancak $\lVert f \rVert_{E, \infty} < \infty$ ise sınırlıdır. O zaman $D(f(A)) = \mathcal{H}$ ve $\lVert f(A) \rVert = \lVert f \rVert_{E, \infty}$ olur.
2. $f$ gerçek ise $f(A)$ öz-eşleniktir, izdüşüm değerli ölçüsü $\Omega \mapsto E(f^{-1}(\Omega))$'dır ve $g(f(A)) = (g \circ f)(A)$'dır.
3. Noktasal olarak $f_n \to f$ ise ve bir $F$ Borel fonksiyonu için $|f_n| \le F$ ise, her $x \in D(F(A))$ için $f_n(A) x \to f(A) x$ olur. Özel olarak, sınırlı noktasal limitler güçlü limitler verir: $\sup_n \sup_\lambda |f_n(\lambda)| < \infty$ ise güçlü anlamda $f_n(A) \to f(A)$'dır.
:::

::: proof
*Madde 1.* $E$-sıfır bir $N$ kümesinin dışında $|f| \le C$ ise, her $x$ için $\mu_x(N) = 0$ ve $\int |f|^2 \, d\mu_x \le C^2 \lVert x \rVert^2$'dir, dolayısıyla @eq:spub-unbounded-norm gereğince $D(f(A)) = \mathcal{H}$ ve $\lVert f(A) x \rVert \le C \lVert x \rVert$ olur. Tersine, $D(f(A))$ üzerinde $\lVert f(A) x \rVert \le C \lVert x \rVert$ olsun ve $\{ |f| > C \}$ kümesinin $E$-sıfır olmadığını varsayalım. O zaman bir $m$ için $\Omega_m = \{ C < |f| \le m \}$ kümesi de $E$-sıfır değildir. $E(\Omega_m)$'nin görüntüsündeki $x \ne 0$ için $\mu_x$, $\Omega_m$ üzerinde yaşar, dolayısıyla $x \in D(f(A))$ ve $\lVert f(A) x \rVert^2 = \int_{\Omega_m} |f|^2 \, d\mu_x > C^2 \mu_x(\Omega_m) = C^2 \lVert x \rVert^2$ olur; bu bir çelişkidir. Demek ki $E$-sıfır bir kümenin dışında $|f| \le C$'dir ve iki sınır normu verir.

*Madde 2.* $f(A)$, @prop:spub-integral gereğince öz-eşleniktir. @lem:spub-image içinde $\varphi = f$ alalım. O zaman $F = f_* E$, yani $F(\Omega) = E(f^{-1}(\Omega))$, $\mathbb{R}$ üzerinde $\int \lambda \, dF(\lambda) = \int f \, dE = f(A)$ olan izdüşüm değerli bir ölçüdür. @thm:spub-spectral teoremindeki teklik gereğince $F$, $f(A)$'nın ölçüsüdür. Demek ki, yine @lem:spub-image gereğince, aynı tanım kümesiyle $g(f(A)) = \int g \, dF = \int (g \circ f) \, dE = (g \circ f)(A)$'dır.

*Madde 3.* $|f| \le F$ de geçerlidir, dolayısıyla $x \in D(F(A))$ hem $D(f_n(A))$'da hem $D(f(A))$'dadır. @prop:spub-integral önermesinin 4. maddesi ve @eq:spub-unbounded-norm gereğince $\lVert f_n(A) x - f(A) x \rVert^2 = \int |f_n - f|^2 \, d\mu_x$'tir; bu da $4 F^2$ sınırıyla baskın yakınsaklık gereğince $0$'a yakınsar. Sınırlı $f_n$'ler için $F$'yi sabit bir fonksiyon alın.
:::

$f(A)$'nın spektrumu $f$'den ve $E$'den okunur. $f$'nin $E$-esas görüntüsü, her $\varepsilon > 0$ için $E(\{ \lambda : |f(\lambda) - z| < \varepsilon \}) \ne 0$ olan $z \in \mathbb{C}$ sayılarının kümesi olsun. $L^2(X, \mu)$ üzerinde $A = M_g$ için, ki orada $E(\Omega) = M_{\chi_\Omega \circ g}$'dir (@ex:spub-multiplication-pvm), bu küme $f \circ g$'nin esas görüntüsüdür (@def:ubd-essential-range).

::: proposition prop:ston-spectral-mapping (Spektral dönüşüm)
Her Borel $f$ için $\sigma(f(A))$, $f$'nin $E$-esas görüntüsüdür. $f$ sürekli ise $\sigma(f(A))$, $f(\sigma(A))$'nın kapanışıdır.
:::

İspat @exr:ston-spectral-mapping alıştırmasıdır. Kapanış gereklidir: $L^2(\mathbb{R})$ üzerinde $A = M_x$ ve $f = \arctan$ için $f(\sigma(A)) = (-\frac\pi2, \frac\pi2)$'dir, oysa $\sigma(f(A)) = [-\frac\pi2, \frac\pi2]$'dir.

## Isı operatörleri ve Euler şeması

$A \ge 0$ olsun; yani $D(A)$ üzerinde $\langle x, A x \rangle \ge 0$ olsun, buna denk olarak $\sigma(A) \subset [0, \infty)$ olsun (@exr:spub-positive). 1. maddeye göre $t \ge 0$ için $\lVert e^{-tA} \rVert \le 1$'dir. $u' = -A u$ için adımı $t/n$ olan kapalı Euler şeması $u$'nun yerine $(1 + \frac tn A)^{-1} u$'yu koyar; $n$ adım, ne $t$'ye ne de $A$'ya bağlı olan bir hatayla, normda $e^{-tA}$'ya yakınsar.

::: proposition prop:ston-euler (Euler formülü)
$A \ge 0$ olsun. O zaman $t \ge 0$ için $(1 + \frac tn A)^{-1}$ sınırlıdır ve şu geçerlidir:
$$ \sup_{t \ge 0} \lVert ( 1 + \tfrac tn A )^{-n} - e^{-tA} \rVert \le \delta_n = \sup_{s \ge 0} | ( 1 + \tfrac sn )^{-n} - e^{-s} | \to 0 . $$ {#eq:ston-euler}
:::

::: proof
$\lambda \ge 0$ için $r(\lambda) = (1 + \frac tn \lambda)^{-1}$ ve $E$-sıfır olan $(-\infty, 0)$ üzerinde $r = 0$ olsun. O zaman $r(A)$, 1. madde gereğince sınırlıdır ve @prop:spub-integral önermesinin 3. maddesi gereğince $(1 + \frac tn A) r(A) = ((1 + \frac tn \lambda) r)(A) = I$ ve $r(A) (1 + \frac tn A) \subset I$'dır. Demek ki $r(A) = (1 + \frac tn A)^{-1}$'dir ve 1. madde $\lVert r(A)^n - e^{-tA} \rVert \le \sup_{\lambda \ge 0} |r(\lambda)^n - e^{-t\lambda}| \le \delta_n$ verir. Geriye $\delta_n \to 0$ olduğunu göstermek kalır. $\varepsilon > 0$ ve $S = 1/\varepsilon$ olsun. $(1 + \frac sn)^n$, $n$ ile arttığından iki terim de $[0, (1 + s)^{-1}]$ aralığındadır, dolayısıyla $s \ge S$ için $[0, \varepsilon]$ aralığındadır. $s \le S$ için, $y \ge 0$ iken geçerli olan $y - \frac{y^2}{2} \le \log(1 + y) \le y$ eşitsizliğinden $0 \le s - n \log(1 + \frac sn) \le \frac{s^2}{2n}$ elde edilir; $a, b \ge 0$ için ise $|e^{-a} - e^{-b}| \le |a - b|$'dir. Demek ki $\delta_n \le \max(\varepsilon, \frac{S^2}{2n})$'dir ve bu, büyük $n$ için en çok $\varepsilon$'dur.
:::

@exr:ston-euler-rate bunu $\delta_n \le 1/n$ olarak keskinleştirir.

::: example ex:ston-heat-contraction (Büzülme olarak ısı yarı grubu)
$H^2(\mathbb{R}^d)$ üzerinde $H = -\Delta$ ve $t \ge 0$ için $T(t) = e^{-tH}$ olsun; bu, @eq:ston-free-groups içindeki $e^{-4\pi^2 t |\xi|^2}$ çarpanıdır. O zaman $T(t)$ bir büzülmedir, $T(s) T(t) = T(s + t)$'dir, @prop:ston-calculus-rules önermesinin 3. maddesi gereğince $t \to 0$ iken $T(t) u \to u$ olur ve bütün $t \ge 0$ için $\lVert (1 - \frac tn \Delta)^{-n} - T(t) \rVert \le \delta_n$'dir. Boyut $1$ iken $h = t/n$ ile bir $(1 + 4\pi^2 h |\xi|^2)^{-1}$ adımı, pozitif $(2 \sqrt h)^{-1} e^{-|x| / \sqrt h}$ çekirdeğinin dönüşümüdür; her boyutta ise pozitif bir Bessel çekirdeğinin dönüşümüdür. Demek ki her adım fonksiyonların pozitifliğini korur, $T(t)$ limiti de korur.
:::

## Çarpanlar ve kesirli kuvvetler

$-\Delta$ için hesap, tam olarak N8'in $L^2$ üzerindeki, yalnızca $|\xi|$'ye bağlı olan Fourier çarpanlarını verir (@def:fpde-multiplier) ve sınırlılığa Lebesgue ölçüsüyle karar verilebilir.

::: proposition prop:ston-multiplier (Laplasyenin çarpanları)
$m$, $[0, \infty)$ üzerinde bir Borel fonksiyonu olsun. O zaman $\tilde m(\xi) = m(4\pi^2 |\xi|^2)$ ile, $\{ u \in L^2(\mathbb{R}^n) : \tilde m \hat u \in L^2 \}$ tanım kümesi üzerinde $m(-\Delta) = \mathcal{F}^{-1} M_{\tilde m} \mathcal{F}$'dir. Bu operatör, ancak ve ancak $m$, $[0, \infty)$'un Lebesgue ölçüsü sıfır olan bir alt kümesinin dışında sınırlıysa sınırlıdır; o zaman $m(-\Delta) = T_{\tilde m}$ ve $\lVert m(-\Delta) \rVert = \operatorname{ess\,sup} |m|$ olur.
:::

::: proof
Birinci iddia, tanım kümesi @ex:spub-multiplication-pvm örneğinden gelmek üzere, @eq:spub-laplacian-calculus eşitliğidir. @prop:spub-laplacian gereğince $E(\Omega) = 0$, ancak ve ancak $\{ \xi : 4\pi^2 |\xi|^2 \in \Omega \}$ kümesinin Lebesgue ölçüsü $0$ ise geçerlidir. $\lambda = 4\pi^2 r^2$ ile kutupsal koordinatlarda (@thm:cvar-polar) bu kümenin ölçüsü, bir sabit çarpı $\int_{\Omega \cap (0, \infty)} \lambda^{n/2 - 1} \, d\lambda$'dır; bu da ancak ve ancak $\Omega \cap (0, \infty)$'un Lebesgue ölçüsü sıfır ise sıfır olur. Demek ki $E$-sıfır kümeler, Lebesgue ölçüsü sıfır olan kümelerdir, $\lVert m \rVert_{E, \infty} = \operatorname{ess\,sup} |m|$'dir ve @prop:ston-calculus-rules önermesinin 1. maddesi ispatı bitirir.
:::

$p \ne 2$ olan $L^p$ üzerinde sınırlılık zor bir sorudur; onu N13 işler. $A \ge 0$ ve $0 < s < 1$ için, $[0, \infty)$ üzerinde $f(\lambda) = \lambda^s$ olmak üzere $A^s = f(A)$ olsun. Bu operatör öz-eşleniktir, $A^s \ge 0$'dır ve $\lambda^{2s} \le 1 + \lambda^2$ olduğundan $D(A) \subset D(A^s)$'dir. $u = t\lambda$ değişken değiştirmesi ve bir kısmi integrasyon, $\lambda \ge 0$ için şunu verir:
$$ \lambda^s = \frac{s}{\Gamma(1 - s)} \int_0^\infty (1 - e^{-t\lambda}) \, t^{-1-s} \, dt , $$ {#eq:ston-subordination}
çünkü $\int_0^\infty (1 - e^{-u}) u^{-1-s} \, du = \frac1s \int_0^\infty e^{-u} u^{-s} \, du = \Gamma(1 - s)/s$'dir. Bu, tabi kılma formülüdür: $A^s$'yi ısı operatörleri aracılığıyla yazar.

::: proposition prop:ston-fractional (Kesirli kuvvetler)
$A \ge 0$ ve $0 < s < 1$ olsun. $x \in D(A)$ için şu geçerlidir:
$$ A^s x = \frac{s}{\Gamma(1 - s)} \int_0^\infty (x - e^{-tA} x) \, t^{-1-s} \, dt , $$ {#eq:ston-fractional}
burada integral normda yakınsar. $L^2(\mathbb{R}^n)$ üzerinde $A = -\Delta$ için $(-\Delta)^s$, tanım kümesi $H^{2s}(\mathbb{R}^n)$ olan $(2\pi |\xi|)^{2s}$ çarpanıdır (@def:tdis-sobolev).
:::

İspat @exr:ston-fractional alıştırmasıdır. @eq:ston-fractional yalnızca ısı operatörlerini gerektirir; bu yüzden Bölüm 6 onu, Fourier dönüşümünün bulunmadığı bir bölgenin Dirichlet Laplasyeni için kullanır.

::: check chk:ston-calculus
1. $\sigma(A) = [0, \infty)$ olan $A \ge 0$ için $\sigma(e^{-A})$'yı ve $\sigma(A^{1/2})$'yi bulun.
2. $A \ge 0$ ve $a = \min \sigma(A)$ olsun. @prop:ston-calculus-rules önermesinin 1. maddesiyle $\lVert e^{-A} \rVert = e^{-a}$ olduğunu gösterin.
:::
