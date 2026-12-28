---
title: "Alıştırmalar"
source: content/N7-functional-analysis/03-bounded-operators/exercises.md
source_hash: "9dcdb0b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bop-mult-square {level=1}
$g(x) = x^2$ olsun. $L^2[0, 1]$ üzerinde $\lVert M_g \rVert$ değerini bulun ve hiçbir $f \ne 0$ için bu norma ulaşılmadığını gösterin. $f = 1$ ve $f = \sqrt{n} \, \mathbb{1}_{[1 - 1/n, 1]}$ için $\lVert M_g f \rVert / \lVert f \rVert$ oranını bulun.
:::

::: exercise exr:bop-volterra-small {level=1}
$V^2 1$, $V^3 1$ ve $V^2 x$ fonksiyonlarını hesaplayın. $L^2[0, 1]$ içinde $\lVert V^3 1 \rVert$ değerini bulun ve @prop:bop-volterra-powers önermesindeki $\lVert V^3 \rVert \le 1/3!$ sınırıyla karşılaştırın.
:::

::: exercise exr:bop-functional-norm {level=1}
$C[0, 1]$ üzerindeki $u \mapsto u(0) + u(1) - 2 \int_0^1 u(x) \, dx$ fonksiyonelinin ölçüsünü ve normunu bulun. Norma ulaşılır mı? $\lVert u \rVert_\infty = 1$ olan ve $3.9$'un üstünde bir değer veren bir $u$ bulun.
:::

::: exercise exr:bop-matrix-norm {level=1}
$A$'nın satırları $(1, 2)$ ve $(0, 1)$ olsun. Öklid normlu $\mathbb{R}^2$ üzerinde $\lVert A \rVert$ değerini bulun. Sonra $\mathbb{R}^2$ üzerinde maksimum normuyla ve $\lVert \cdot \rVert_1$ normuyla $A$'nın normunu, satır toplamları ve sütun toplamları yoluyla bulun.
:::

::: exercise exr:bop-dual-c {level=2}
$c$, sup normlu yakınsak diziler uzayı ve $\lim x$, $x \in c$ dizisinin limiti olsun.

1. $a = (a_0, a_1, a_2, \ldots) \in \ell^1$ için $f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$ olsun. $\lVert f_a \rVert = \sum_{k \ge 0} |a_k|$ olduğunu gösterin.
2. Her $f \in c^*$'ın tek bir $a$ için $f_a$ olduğunu gösterin. $\mathbf{1} = (1, 1, \ldots)$ olmak üzere, $y \in c_0$ ile $x = (\lim x) \mathbf{1} + y$ yazın.
3. Demek ki $c^* \cong \ell^1 \cong c_0^*$ olur, oysa $c$ ve $c_0$ izometrik değildir (@prop:bsp-c-c0). Bu, bir uzayı dualinden geri elde etmek hakkında ne söyler?
:::

::: exercise exr:bop-resolvent-lambda {level=2}
Tümevarımla, $\sum_{n = 1}^N \lambda^n V^n$ operatörünün $y < x$ üzerindeki çekirdeğinin $\sum_{n = 1}^N \lambda^n (x - y)^{n-1}/(n - 1)!$ olduğunu gösterin. Sonra $f - 2 V f = x$ denklemini @thm:bop-volterra-inverse teoremiyle çözün ve yanıtı $F = V f$ için diferansiyel denklemle kontrol edin.
:::

::: exercise exr:bop-schur-hilbert-kernel {level=2}
$L^2(0, \infty)$ üzerinde $(T f)(x) = \int_0^\infty f(y)/(x + y) \, dy$ olsun. $p(x) = q(x) = x^{-1/2}$ ile Schur testini kullanarak $\lVert T \rVert \le \pi$ olduğunu gösterin. @thm:bop-hilbert-inequality teoreminin ispatındaki $\int_0^\infty y^{-1/2}/(y + c) \, dy = \pi/\sqrt{c}$ integralini kullanın.
:::

::: exercise exr:bop-mult-range {level=2}
$g \in L^\infty[0, 1]$ olsun.

1. $M_g$'nin, ancak ve ancak hemen her yerde $|g| \ge c$ olan bir $c > 0$ varsa tersinir olduğunu ve o zaman $M_g^{-1} = M_{1/g}$ olduğunu gösterin.
2. $M_g$'nin, ancak ve ancak hemen her yerde $g \ne 0$ ise birebir olduğunu ve o zaman görüntü kümesinin yoğun olduğunu gösterin.
3. $g(x) = x - \frac12$ için $M_g$'nin görüntü kümesini betimleyin ve bunun kapalı olmadığını gösterin.
:::

::: exercise exr:bop-weighted-shift {level=2}
$w = (w_1, w_2, \ldots)$ sınırlı bir dizi ve $\ell^2$ üzerinde $T x = (0, w_1 x_1, w_2 x_2, \ldots)$ olsun.

1. $\lVert T \rVert = \sup_k |w_k|$ ve $\lVert T^n \rVert = \sup_k |w_k w_{k+1} \cdots w_{k+n-1}|$ olduğunu gösterin.
2. $w_k = 1/k$ için $\lVert T^n \rVert = 1/n!$ olduğunu ve $I - \lambda T$'nin her gerçek $\lambda$ için tersinir olduğunu gösterin.
3. $w_k = 1/k$ için $(I - \lambda T)^{-1} e_1$ dizisini bulun.
:::

::: exercise exr:bop-unbounded-functional {level=2}
$X$ sonsuz boyutlu bir normlu uzay olsun.

1. $\lVert x_n \rVert = 1$ olan doğrusal bağımsız $x_1, x_2, \ldots$ vektörlerini seçin. Onları $X$'in bir Hamel tabanına genişletin (@thm:fld-basis-exists). $f(x_n) = n$ olan ve tabanın öteki vektörlerinde $f = 0$ olan bir doğrusal $f$ fonksiyoneli tanımlayın. $f$'nin sınırlı olmadığını gösterin.
2. $f$'nin çekirdeğinin kapalı olmadığını gösterin. Bu çekirdeğin $X$ içinde yoğun olduğunu gösterin.
:::

::: exercise exr:bop-k-norm {level=2}
$K \sin(\pi x) = \sin(\pi x)/\pi^2$ olduğunu gösterin. $p = q = \sin(\pi x)$ ile Schur testini kullanarak $\lVert K \rVert = 1/\pi^2$ olduğunu gösterin. @prop:bop-kernel-bound önermesinin $1/\sqrt{90}$ sınırıyla karşılaştırın.
:::

::: exercise exr:bop-hardy {level=3}
$L^2(0, \infty)$ üzerinde $(P f)(x) = \frac1x \int_0^x f(y) \, dy$, yani $f$'nin $[0, x]$ üzerindeki ortalaması olsun.

1. $p(x) = q(x) = x^{-1/2}$ ile Schur testini kullanarak $\lVert P \rVert \le 2$ olduğunu gösterin.
2. $0 < \varepsilon < \frac12$ için, $x \ge 1$ iken $f_\varepsilon(x) = x^{-1/2 - \varepsilon}$ ve $x < 1$ iken $f_\varepsilon(x) = 0$ olsun. $\lVert f_\varepsilon \rVert$ değerini ve $\lVert P f_\varepsilon \rVert$ için bir alt sınır bulun ve $\lVert P \rVert = 2$ olduğunu gösterin.
:::

::: exercise exr:bop-bounded-below-open {level=3}
$X$ ve $Y$ Banach uzayları olsun.

1. $T \in B(X, Y)$, $\lVert T x \rVert \ge c \lVert x \rVert$ koşulunu sağlasın ve $\lVert A - T \rVert < c$ olsun. $A$'nın alttan sınırlı olduğunu gösterin. Demek ki alttan sınırlı operatörler $B(X, Y)$ içinde açık bir küme oluşturur.
2. $\ell^2$ üzerinde $|\lambda| < 1$ olsun. $S - \lambda I$'nin alttan sınırlı olduğunu ve görüntü kümesinin $v = (1, \overline{\lambda}, \overline{\lambda}^2, \ldots)$ vektörüne ortogonal olduğunu gösterin. Demek ki $S - \lambda I$'nin görüntü kümesi kapalıdır ve operatör örten değildir.
3. $|\lambda| > 1$ için $S - \lambda I$'nin tersinir olduğunu gösterin.
:::

::: exercise exr:bop-dual-c0-attain {level=3}
1. $a \in \ell^1$ için, $c_0$'ın birim yuvarında $\varphi_a$'nın normuna, ancak ve ancak yalnızca sonlu sayıda $a_k$ $0$'dan farklı ise ulaşıldığını gösterin.
2. $b \in \ell^\infty$ için, $\ell^1$'in birim yuvarında $\varphi_b$'nin normuna, ancak ve ancak bir $k$ için $|b_k| = \lVert b \rVert_\infty$ ise ulaşıldığını gösterin.
3. $1 < p < \infty$ için, $b \in \ell^q$ olan her $\varphi_b$'nin normuna $\ell^p$'nin birim yuvarında ulaşıldığını gösterin.
:::

::: exercise exr:bop-riesz-1909 {level=4 source=riesz1909}
Riesz'in 1909 tarihli notu [@riesz1909], $C[a, b]$ üzerindeki her sınırlı doğrusal fonksiyoneli, sınırlı değişimli bir $\alpha$ ile $\int_a^b u \, d\alpha$ Stieltjes integrali olarak yazdı. Bu alıştırma $\alpha$'nın ne ölçüde belirlendiğini inceler.

1. $[0, 1]$ üzerinde $\alpha(\frac12) = 1$ ve $x \ne \frac12$ için $\alpha(x) = 0$ olsun. Her $u \in C[0, 1]$ için $\int_0^1 u \, d\alpha = 0$, ama $V_0^1(\alpha) = 2$ olduğunu gösterin.
2. $w$, $[0, 1]$ üzerinde sürekli ve $\alpha(x) = \int_0^x w$ olsun. $\int_0^1 u \, d\alpha = \int_0^1 u w$ olduğunu ve bu fonksiyonelin normunun $V_0^1(\alpha) = \int_0^1 |w|$ olduğunu gösterin.
3. $C[0, 1]$ üzerindeki sınırlı bir $\Lambda$ fonksiyonelinin, $k \ge 0$ için $\Lambda(x^k)$ momentleriyle belirlendiğini gösterin. @ex:bop-variation örneğindeki fonksiyonelin momentlerini bulun.
:::

::: exercise exr:bop-schur-1911 {level=4 source=schur1911}
Schur 1911'de Hilbert eşitsizliğindeki $\pi$ sabitinin en iyisi olduğunu gösterdi [@schur1911]. $\frac12 < s < 1$, $\varepsilon = 2s - 1$ ve $a_k = k^{-s}$ olsun.

1. $\lVert a \rVert_2^2 \le 1 + 1/\varepsilon$ olduğunu gösterin.
2. $\langle H a, a \rangle \ge \int_1^\infty \! \int_1^\infty x^{-s} y^{-s} (x + y)^{-1} \, dy \, dx$ olduğunu gösterin. Her terimi bir birim kare üzerindeki bir integralle karşılaştırın.
3. $y = x t$ koyun ve $I(s) = \int_0^\infty t^{-s}/(1 + t) \, dt$ olmak üzere çift integralin en az $I(s)/\varepsilon - 1/(s (1 - s))$ olduğunu gösterin.
4. $I(\frac12) = \pi$ eşitliğini ve $I$'nın sürekliliğini kullanarak $\lVert H \rVert = \pi$ olduğunu gösterin.
:::

::: exercise exr:bop-compute {level=2 compute=true}
@alg:bop-power algoritmasının paketiyle, $n = 10, 100, 1000$ ve $2000$ için Hilbert matrisinin $n \times n$ $H_n$ kesitinin normunu hesaplayın. $\pi$ ile karşılaştırın ve $\pi - \lVert H_n \rVert$ farkının ne kadar hızlı azaldığını tahmin edin. Sonra $n = 10, 100, 1000$ için $V$ ve $K$'nin @alg:bop-discretize algoritmasıyla elde edilen matrislerinin normlarını hesaplayın ve bunları $2/\pi$ ve $1/\pi^2$ ile karşılaştırın.
:::

::: exercise exr:bop-lean {level=2 lean=true}
Lean'de Mathlib ile `E` ve `F` gerçek normlu uzaylar ve `T : E →L[ℝ] F` olsun. Operatör normunu tanımlayan `‖T x‖ ≤ ‖T‖ * ‖x‖` sınırını ispatlayın. Sonra @def:bop-dual tanımındaki anlamda bir `f : StrongDual ℝ E` fonksiyoneli için aynı `‖f x‖ ≤ ‖f‖ * ‖x‖` sınırını ispatlayın.
:::

::: lean exr:bop-lean
:::
