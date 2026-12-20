---
title: Alıştırmalar
source: content/N6-measure/11-change-of-variables-rn/exercises.md
source_hash: "b3296b61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cvar-three-matrices {level=1}
$[0, 1]^2$ karesinin $\begin{pmatrix} 3 & 1 \\ 1 & 2 \end{pmatrix}$, $\begin{pmatrix} 1 & 2 \\ 2 & 4 \end{pmatrix}$ ve $\begin{pmatrix} 0 & 2 \\ -3 & 0 \end{pmatrix}$ matrisleri altındaki görüntüsünün alanını bulun.
:::

::: exercise exr:cvar-image-ball {level=1}
$T : \mathbb{R}^3 \to \mathbb{R}^3$ doğrusal dönüşüm olsun ve $\det T = -2$ olsun. $m(T(B(0, 1)))$ ve $m(T^{-1}(B(0, 1)))$ değerlerini bulun.
:::

::: exercise exr:cvar-ellipsoid {level=2}
$a, b, c > 0$ olmak üzere $\{ x^2 / a^2 + y^2 / b^2 + z^2 / c^2 \le 1 \}$ elipsoidinin hacmini bulun.
:::

::: exercise exr:cvar-power-ball3 {level=2}
$|x|^{-a}$ fonksiyonu, $\mathbb{R}^3$ içindeki birim yuvar üzerinde hangi $a$ değerleri için integrallenebilirdir? İntegralin değerini bulun.
:::

::: exercise exr:cvar-normal-ratio {level=2}
$X$ ve $Y$ bağımsız ve standart normal olsun. $X / Y$ oranının yoğunluğunu bulun.
:::

::: exercise exr:cvar-cantor-image {level=2}
$c$ Cantor fonksiyonu ve $K$ Cantor kümesi olsun (@prop:ldiff-cantor). $c(K) = [0, 1]$ olduğunu gösterin. Bu sonuç neden @thm:cvar-lipschitz-null ile çelişmez?
:::

::: exercise exr:cvar-gaussian-moments {level=2}
$k \in \mathbb{R}$ olsun. $k > -n$ iken $\int_{\mathbb{R}^n} |x|^k e^{-|x|^2} \, dm(x) = \pi^{n/2} \, \Gamma(\frac{n + k}{2}) / \Gamma(\frac n2)$ olduğunu ve $k \le -n$ iken integralin sonsuz olduğunu gösterin. $n = 3$ ve $k = -1$ için integrali bulun.
:::

::: exercise exr:cvar-lower-dimension {level=2}
$k < n$ olsun ve $\psi : \mathbb{R}^k \to \mathbb{R}^n$ bir $C^1$ dönüşüm olsun. $m(\psi(\mathbb{R}^k)) = 0$ olduğunu gösterin.
:::

::: exercise exr:cvar-compute {level=2 compute=true}
@alg:cvar-image-area algoritmasını uygulayan Go paketi `jacobian` ile $k = 10$, $100$ ve $1000$ için `ImageArea(k)` ve `Quadrature(k)` değerlerini bulun ve bunları $\frac{17}{3}$ ile karşılaştırın.
:::

::: exercise exr:cvar-lean {level=2 lean=true}
Lean ve Mathlib ile $f : \mathbb{R} \to \mathbb{R}$ için $\int f(2x) \, dx = \frac12 \int f(x) \, dx$ eşitliğini ispatlayın. Sonra @thm:cvar-change-of-variables teoreminin ifadesini bulun.
:::

::: exercise exr:cvar-fold {level=3}
$\varphi(x, y) = (x, y^2)$, @ex:cvar-fold örneğindeki katlama olsun ve $E = [0, 1] \times [-1, 1]$ olsun. $m(\varphi(E))$ değerini $\int_E |\det D\varphi| \, dm$ ile karşılaştırın. Sonra $\int_E |\det D\varphi| \, dm = \int_{\mathbb{R}^2} N \, dm$ olduğunu gösterin. Burada $N(u, v)$, $E$ içinde $\varphi$'nin $(u, v)$ noktasına gönderdiği noktaların sayısıdır.
:::

::: exercise exr:cvar-injective {level=3}
$\varphi : U \to \mathbb{R}^n$ bir $C^1$ dönüşüm olsun ve $U$ açık kümesi üzerinde bire bir olsun. $\det D\varphi$ bazı noktalarda sıfır olsa bile @eq:cvar-cov eşitliğinin $\varphi(U)$ üzerinde her ölçülebilir $f \ge 0$ için geçerli olduğunu gösterin.
:::

::: exercise exr:cvar-sphere-uniform {level=3}
$X$'in $\mathbb{R}^n$ üzerindeki yoğunluğu $(2\pi)^{-n/2} e^{-|x|^2/2}$ olsun. $A \subseteq S^{n-1}$ Borel kümeleri için $\mathbb{P}(X / |X| \in A) = \sigma(A) / \sigma(S^{n-1})$ olduğunu ve $|X|$ ile $X / |X|$ değişkenlerinin bağımsız olduğunu gösterin.
:::

::: exercise exr:cvar-sphere-moments {level=3}
$\sigma$ ölçüsünün dönme altında değişmezliğini (@thm:cvar-polar) kullanarak $\int_{S^{n-1}} \xi_i \xi_j \, d\sigma(\xi)$ integralinin $i \ne j$ için $0$, $i = j$ için $\omega_n$ olduğunu gösterin. Sonra $\int_{B(0, 1)} x_1^2 \, dm(x) = \frac{\omega_n}{n + 2}$ olduğunu gösterin ve bunu $n = 1$ ve $n = 2$ için kontrol edin.
:::

::: exercise exr:cvar-jacobi1841 {level=4 source=jacobi1841}
Jacobi, $n$ değişkenli $n$ fonksiyonun kısmi türevlerinin determinantını incelemiştir. Onun çarpım kuralını ispatlayın: $\det D(\varphi \circ \psi)(x) = \det D\varphi(\psi(x)) \det D\psi(x)$. Sonra @eq:cvar-cov eşitliğinin $n = 1$ için geçerli olduğunu varsayın ve yalnızca bir koordinatı değiştiren bir difeomorfizma için, yani $\varphi(x) = (x_1, \dots, x_{n-1}, h(x))$ için, bunu Tonelli teoremiyle ispatlayın.
:::

::: exercise exr:cvar-lax1999 {level=4 source=lax1999}
Lax, sınırlı bir küme dışında birim dönüşüme eşit olan dönüşümler için formülü, $|\det|$ yerine $\det$ ile ispatlamıştır. $\varphi : \mathbb{R} \to \mathbb{R}$ bir $C^1$ dönüşüm olsun ve $|x| \ge R$ için $\varphi(x) = x$ olsun. Sınırlı bir küme dışında $0$ olan her sürekli $f$ için $\int f(\varphi(x)) \varphi'(x) \, dx = \int f(y) \, dy$ olduğunu gösterin. $[-1, 1]$ üzerinde $\varphi(x) = x - 3x(1 - x^2)^2$ ve başka yerlerde $\varphi(x) = x$ için $\varphi(x) = 0$ olan noktaları ve bu noktalarda $\varphi'$ türevinin işaretlerini bulun.
:::
