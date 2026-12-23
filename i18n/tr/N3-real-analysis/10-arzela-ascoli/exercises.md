---
title: Alıştırmalar
source: content/N3-real-analysis/10-arzela-ascoli/exercises.md
source_hash: "909f211b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:asc-equicontinuous-or-not {level=1}
Her ailenin hangi noktalarda eş sürekli olduğuna ve düzgün eş sürekli olup olmadığına karar verin.

1. $n \ge 1$ için $[0, \tfrac12]$ üzerinde $f_n(x) = x^n$ fonksiyonları.
2. $n \ge 1$ için $[0, \pi]$ üzerinde $f_n(x) = \sin(nx)$ fonksiyonları. $f_n$'nin $x$, $x \pm \frac{\pi}{2n}$ ve $x \pm \frac{\pi}{n}$ noktalarındaki değerlerini kullanın.
3. $n \ge 1$ için $\mathbb{R}$ üzerinde $f_n(x) = \arctan(nx)$ fonksiyonları.
:::

::: exercise exr:asc-lipschitz-bound {level=1}
1. $c \ge 1$ için $[0, \infty)$ üzerinde $f_c(x) = \sqrt{x + c}$ fonksiyonlarının ortak bir Lipschitz sabiti olduğunu gösterin ve en küçüğünü bulun.
2. $u, v \ge 0$ için $|\sqrt{u} - \sqrt{v}| \le \sqrt{|u - v|}$ olduğunu gösterin. Buradan, $c > 0$ için $[0, 1]$ üzerinde $\sqrt{x + c}$ fonksiyonlarının ortak bir Lipschitz sabiti olmamasına rağmen düzgün eş sürekli bir aile oluşturduğunu çıkarın.
3. $|a_k| \le 1$ olan $[0, 1]$ üzerindeki bütün $p(x) = \sum_{k = 0}^{d} a_k x^k$ polinomları için bir Lipschitz sabiti bulun.
:::

::: exercise exr:asc-sin-nx {level=1}
1. $n, m \ge 1$ ve $n \ne m$ olan tam sayılar için $\int_0^{2\pi} (\sin nx - \sin mx)^2 \, dx = 2\pi$ olduğunu gösterin.
2. Buradan, $n \ne m$ için $[0, 2\pi]$ üzerinde $\lVert \sin nx - \sin mx \rVert_\infty \ge 1$ olduğunu ve $(\sin nx)$ dizisinin hiçbir alt dizisinin düzgün yakınsamadığını çıkarın.
3. $\{ \sin nx : n \ge 1 \}$ kümesinin $C[0, 2\pi]$ içinde kapalı ve sınırlı olduğunu ama kompakt olmadığını gösterin.
:::

::: exercise exr:asc-convergent-equicontinuous {level=2}
1. $K$ kompakt bir metrik uzay olsun ve $C(K)$ içinde $f_n$ dizisi $f$'ye düzgün yakınsasın. $\{ f_n : n \ge 1 \}$ kümesinin düzgün eş sürekli olduğunu doğrudan gösterin. $n \ge N$ için $\lVert f_n - f \rVert_\infty < \varepsilon/3$ olacak şekilde bir $N$ alın ve $f_1, \dots, f_{N-1}$ ile $f$'yi ayrı ayrı ele alın.
2. @thm:asc-arzela-ascoli ile ve $\{ f \} \cup \{ f_n : n \ge 1 \}$ kümesini kullanarak ikinci bir ispat verin.
3. $[0, 1]$ üzerinde $f_n(x) = \max(0, 1 - n|x - \tfrac1n|)$ fonksiyonlarının her noktada $0$'a yakınsadığını ama düzgün yakınsamadığını ve $0$'da eş sürekli olmadığını gösterin.
:::

::: exercise exr:asc-unit-ball {level=2}
$B$, $C[0, 1]$ uzayının kapalı birim yuvarı olsun.

1. $f_n$, $[\frac{1}{n+1}, \frac1n]$ üzerinde yüksekliği $1$ olan çadır fonksiyonu olsun ve bu aralığın dışında sıfır olsun. $n \ne m$ için $\lVert f_n - f_m \rVert_\infty = 1$ olduğunu gösterin. $B$'nin kompakt olmadığı sonucuna varın.
2. $B$'nin $0$'da eş sürekli olmadığını gösterin ve eş sürekli olduğu noktaları bulun.
3. $f(0) = 0$ ve $|f(x) - f(y)| \le |x - y|$ koşullarını sağlayan $f \in B$ fonksiyonlarının kümesinin kompakt olduğunu gösterin.
:::

::: exercise exr:asc-sqrt-solutions {level=2}
$y \colon \mathbb{R} \to \mathbb{R}$, $y(0) = 0$ olmak üzere $y' = \sqrt{|y|}$ denkleminin bir çözümü olsun.

1. $s \le t$ için $y(s) \le y(t)$ olduğunu ve $Z = \{ t : y(t) = 0 \}$ kümesinin $0$'ı içeren kapalı bir aralık olduğunu gösterin.
2. $y > 0$ olan bir aralıkta $(2\sqrt{y})' = 1$ olduğunu gösterin. $y < 0$ olan bir aralıkta $(2\sqrt{-y})' = -1$ olduğunu gösterin.
3. Buradan, $y$'nin @eq:asc-sqrt-solutions ile verilen fonksiyonlardan biri olduğunu çıkarın. Burada $c_1 = -\infty$ ya da $c_2 = +\infty$ olmasına izin verilir.
:::

::: exercise exr:asc-euler-compute {level=2 compute=true}
`examples/N3/peano` paketini ya da kendi programınızı kullanın.

1. $[0, 2]$ üzerinde $y(0) = 10^{-k}$ ve $k = 2, 4, 6, 8, 10, 12$ olmak üzere $y' = \sqrt{|y|}$ için, $l = 0, 4, 11$ için $m = 10 \cdot 2^l$ adımlı Euler çokgenlerini hesaplayın. Uç değerleri, çözümün $(1 + 10^{-k/2})^2$ uç değeriyle karşılaştırın.
2. Sabit bir $m$ için uç değerler $k$ büyüdükçe azalır. Bunu çokgenin ilk adımlarından açıklayın.
3. $k \to \infty$ iken $y(0) = 10^{-k}$ başlangıç koşullu çözümlerin limiti, $y' = \sqrt{|y|}$, $y(0) = 0$ probleminin hangi çözümüdür?
:::

::: exercise exr:asc-pointwise-uniform {level=2}
$K$ kompakt bir metrik uzay olsun ve $(f_n)$, $C(K)$ içinde eş sürekli bir dizi olsun.

1. $K$'nin her noktasında $f_n \to f$ olsun. $f$'nin sürekli olduğunu doğrudan tanımdan gösterin.
2. @lem:asc-dense-convergence içindeki eş süreklilik varsayımının atılamayacağını, @exr:asc-convergent-equicontinuous alıştırmasındaki çadır fonksiyonlarıyla gösterin.
3. $\mathbb{R}$ üzerinde $f_n(x) = \arctan(x - n)$ fonksiyonlarının düzgün eş sürekli bir dizi oluşturduğunu, bu dizinin her noktada yakınsadığını ama $\mathbb{R}$ üzerinde düzgün yakınsamadığını gösterin.
4. $(f_n)$ her noktada sınırlı olsun ve düzgün yakınsayan her alt dizinin limiti aynı $f$ olsun. $f_n$ dizisinin $K$ üzerinde $f$'ye düzgün yakınsadığını gösterin.
:::

::: exercise exr:asc-lean {level=2 lean=true}
Lean'de Mathlib ile, $F \colon \iota \to (\beta \to \alpha)$ ailesi `UniformEquicontinuous F` sağlandığında düzgün eş süreklidir.

1. Ortak bir $K$ Lipschitz sabiti olan $\mathbb{R} \to \mathbb{R}$ fonksiyonlarından oluşan bir ailenin düzgün eş sürekli olduğunu ifade edin ve ispatlayın. `LipschitzWith.uniformEquicontinuous` teoremini kullanın.
2. Bunu, `Real.lipschitzWith_sin` ile, $n \mapsto \sin$ sabit ailesine uygulayın.
3. `BoundedContinuousFunction.arzela_ascoli` ifadesini bulun ve hipotezlerini @thm:asc-arzela-ascoli hipotezleriyle karşılaştırın.
:::

::: lean exr:asc-lean
:::

::: exercise exr:asc-total-boundedness {level=3}
Bu alıştırma, sınırlı ve eş sürekli bir $A \subseteq C(K)$ kümesinin tümüyle sınırlı olduğunun ikinci bir ispatını verir. $f \in A$ için $|f| \le C$ olsun ve $\varepsilon > 0$ olsun.

1. $\varepsilon$ için $\delta$ sayısını @thm:asc-uniform-equicontinuity teoreminden, $K$'nin sonlu bir $\delta$-ağı olan $\{ d_1, \dots, d_p \}$ kümesini de alın. Her $f \in A$ fonksiyonuna $j_i = \lfloor f(d_i)/\varepsilon \rfloor$ tam sayılarını karşılık getirin. Yalnızca sonlu sayıda $(j_1, \dots, j_p)$ demetinin ortaya çıktığını gösterin.
2. $A$'nın aynı demete sahip iki fonksiyonunun uzaklığının $3\varepsilon$'dan küçük olduğunu gösterin.
3. $A$'nın tümüyle sınırlı olduğu ve göreli kompakt olduğu sonucuna varın.
:::

::: exercise exr:asc-tonelli {level=3}
$f$, $R$, $M$ ve $h$, @thm:asc-peano içindeki gibi olsun. $m \ge 1$ için $\tau = h/m$ alın ve $J = [a, a + h]$ üzerinde $y_m$'yi $t \le a + \tau$ için $y_m(t) = y_0$ olarak ve şu eşitlikle tanımlayın:
$$ y_m(t) = y_0 + \int_a^{t - \tau} f(s, y_m(s)) \, ds \qquad (a + \tau \le t \le a + h) . $$

1. Bunun, $y_m$'yi $[a + j\tau, a + (j + 1)\tau]$ aralıklarında adım adım tanımladığını, $|y_m(t) - y_0| \le M (t - a)$ olduğunu ve eğimlerin en çok $M$ olduğunu gösterin.
2. $(y_m)$'nin bir alt dizisinin $J$ üzerinde, $y' = f(t, y)$, $y(a) = y_0$ probleminin bir çözümüne düzgün yakınsadığını gösterin.
3. $y' = \sqrt{|y|}$, $y(0) = 0$ için her $y_m$'nin $0$ olduğunu gösterin. Limit hangi çözümdür?
:::

::: exercise exr:asc-volterra-compact {level=3}
$C[0, 1]$ üzerinde $(Vf)(x) = \int_0^x f(t) \, dt$ olsun.

1. $V$'nin kapalı birim yuvarı, Lipschitz sabiti $1$ olan ve $0$'da değeri $0$ olan fonksiyonlardan oluşan bir kümeye gönderdiğini gösterin. $V$'nin kompakt olduğu sonucuna varın.
2. $\lVert V^n \rVert = 1/n!$ olduğunu gösterin.
3. $V$'nin sonlu ranklı olmadığını ve $V$'nin operatör normunda sonlu ranklı operatörlerin limiti olduğunu gösterin. $L_m g$, $g$ ile $j/m$ noktalarında çakışan çokgen olsun ve $L_m V$ ile $V$'yi karşılaştırın.
:::

::: exercise exr:asc-lp-compact {level=3}
$1 \le p < \infty$ olsun.

1. $A \subseteq \ell^p$ sınırlı olsun ve her $\varepsilon > 0$ için, $\sum_{n > N} |x_n|^p < \varepsilon^p$ eşitsizliğini bütün $x \in A$ için birden sağlayan bir $N$ bulunsun. $A$'nın tümüyle sınırlı olduğunu gösterin. $A$'nın göreli kompakt olduğu sonucuna varın.
2. Karşıtını gösterin: göreli kompakt bir $A \subseteq \ell^p$ kümesi bu özelliğe sahiptir.
3. $\sum_n n x_n^2 \le 1$ koşulunu sağlayan $x \in \ell^2$ elemanlarının kümesinin $\ell^2$ içinde kompakt olup olmadığına karar verin.
:::

::: exercise exr:asc-no-inverse {level=3}
@fig:asc-integral-operator içindeki gibi, $T$, $C[0, 1]$ üzerinde $k(x, y) = \min(x, y) - xy$ çekirdekli integral operatörü olsun.

1. $u = Tf$ fonksiyonunun iki kez türevlenebilir olduğunu, $-u'' = f$ ve $u(0) = u(1) = 0$ sağladığını gösterin. Buradan $T$'nin birebir olduğunu çıkarın.
2. $f_n(x) = \sin(n \pi x)$ için $T f_n$'yi hesaplayın.
3. $g = Tf$ olsun. $\lVert g_n - g \rVert_\infty \to 0$ iken $\lVert (f + f_n) - f \rVert_\infty = 1$ olacak şekilde $g_n = T(f + f_n)$ fonksiyonlarını bulun. $T$'nin görüntü kümesi üzerinde $Tf = g$ denklemini çözen hiçbir sınırlı $g \mapsto f$ dönüşümünün olmadığını açıklayın.
:::

::: exercise exr:asc-peano-rn {level=4 source=teschl2012}
$f \colon R \to \mathbb{R}^n$, $R = [a, a + \alpha] \times \overline{B}(y_0, r)$ üzerinde sürekli olsun. Burada $\overline{B}(y_0, r)$, $\mathbb{R}^n$ içindeki kapalı yuvardır ve $R$ üzerinde $|f| \le M$ olsun.

1. Euler çokgenlerini @eq:asc-euler-step içindeki gibi $\mathbb{R}^n$ değerli olarak tanımlayın ve $h = \min(\alpha, r/M)$ için $t \le a + h$ iken yuvarın içinde kaldıklarını gösterin.
2. $y' = f(t, y)$, $y(a) = y_0$ probleminin $[a, a + h]$ üzerinde bir çözümü olduğunu ispatlayın. @thm:asc-arzela-ascoli teoremini $\mathbb{R}^n$ değerleriyle kullanın.
3. $f$, $[a, b] \times \mathbb{R}^n$ üzerinde sürekli ve sınırlı olsun. Bir çözümün $[a, b]$ aralığının tamamında var olduğunu gösterin.
:::

::: exercise exr:asc-compact-range {level=4 source=dieudonne1960}
$X$ ve $Y$ kompakt metrik uzaylar olsun ve $C(X, Y)$, $d(f, g) = \max_x d_Y(f(x), g(x))$ uzaklığıyla $X \to Y$ sürekli dönüşümlerinin kümesi olsun.

1. $C(X, Y)$'nin tam bir metrik uzay olduğunu gösterin.
2. Bir $A \subseteq C(X, Y)$ kümesinin ancak ve ancak eş sürekli ise göreli kompakt olduğunu gösterin. Köşegen yöntemini uyarlayın: kompakt $Y$ uzayındaki bir dizinin yakınsak bir alt dizisi vardır.
3. $|f(x) - f(y)| \le |x - y|$ koşulunu sağlayan $f \colon [0, 1] \to [0, 1]$ dönüşümlerinin kümesinin kompakt olduğunu ve bu küme üzerindeki sürekli bir fonksiyonun en büyük değerini aldığını gösterin.
:::
