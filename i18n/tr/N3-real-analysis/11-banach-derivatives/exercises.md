---
title: Alıştırmalar
source: content/N3-real-analysis/11-banach-derivatives/exercises.md
source_hash: "6f3bd033"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bder-linear-bilinear-maps {level=1}
Maksimum normlu $C[0, 1]$ üzerindeki her dönüşümün türevini bulun ve kalanı sınırlayın.

1. $L(f) = \int_0^1 x f(x) \, dx$.
2. $Q(f) = f(0) f(1)$.
3. $C[0, 1] \times C[0, 1]$ üzerinde $P(f, g) = \int_0^1 f g \, dx$.
:::

::: exercise exr:bder-cube-integral {level=1}
$C[0, 1]$ üzerinde $F(f) = \int_0^1 f(x)^3 \, dx$ olsun.

1. $DF(f) h = 3 \int_0^1 f^2 h \, dx$ olduğunu ve kalanın normunun en çok $(3 \lVert f \rVert_\infty + \lVert h \rVert_\infty) \lVert h \rVert_\infty^2$ olduğunu gösterin.
2. $\lVert DF(f) - DF(g) \rVert \le 3 (\lVert f \rVert_\infty + \lVert g \rVert_\infty) \lVert f - g \rVert_\infty$ olduğunu gösterin. Böylece $F$, $C^1$ olur.
3. $DF(f) = 0$ olan $f$ fonksiyonlarını bulun.
:::

::: exercise exr:bder-gateaux-examples {level=1}
1. $(x, y) \ne 0$ için $f(x, y) = x^2 y / (x^4 + y^2)$ ve $f(0) = 0$ olsun. $w \ne 0$ olan $v = (u, w)$ için $\partial_v f(0) = u^2 / w$ olduğunu, $w = 0$ için $\partial_v f(0) = 0$ olduğunu gösterin. $v \mapsto \partial_v f(0)$ doğrusal mıdır? $f$, $0$ noktasında sürekli midir?
2. $\mathbb{R}^2$ üzerinde $f(x) = \lVert x \rVert_\infty = \max(|x_1|, |x_2|)$ olsun. $f$ fonksiyonunun $(1, 0)$ noktasında $h \mapsto h_1$ Gâteaux türevine sahip olduğunu gösterin. $(1, 1)$ noktasında $(f(a + t v) - f(a))/t$ oranının $t \to 0^+$ iken $\max(v_1, v_2)$ değerine, $t \to 0^-$ iken $\min(v_1, v_2)$ değerine yakınsadığını gösterin. $\partial_v f(1, 1)$ hangi yönlerde vardır?
:::

::: exercise exr:bder-chain-examples {level=1}
Zincir kuralını ve @ex:bder-square-integral örneğini kullanarak $C[0, 1]$ üzerindeki şu dönüşümlerin türevini alın.

1. $f \mapsto \sin \big( \int_0^1 f^2 \big)$.
2. $f \mapsto \big( \int_0^1 f \big)^2$.
3. $f \mapsto \int_0^1 e^{f(x)} \, dx$. @prop:bder-superposition önermesini kullanın.
:::

::: exercise exr:bder-square-inverse {level=2}
$X$ bir Banach uzayı olsun ve $L(X, X)$ yerine $L(X)$ yazın.

1. $L(X)$ üzerinde $f(A) = A^2$ için $Df(A) H = AH + HA$ olduğunu gösterin. Bu ne zaman $2AH$ olur?
2. $A \mapsto A^n$ dönüşümünün türevinin $H \mapsto \sum_{k = 0}^{n - 1} A^k H A^{n - 1 - k}$ olduğunu gösterin.
3. $A \, A^{-1} = I$ özdeşliğinin türevini çarpım kuralıyla alın ve @eq:bder-inverse-derivative eşitliğini yeniden bulun. Bu neden $A \mapsto A^{-1}$ dönüşümünün türevlenebilir olduğunu ispatlamaz?
:::

::: exercise exr:bder-gateaux-discontinuous {level=2}
$y = x^2$ ve $x \ne 0$ iken $f(x, y) = 1$, diğer durumlarda $f(x, y) = 0$ olsun.

1. Orijinden geçen her doğrunun $y = x^2$ parabolüyle, orijin dışında en çok bir noktada kesiştiğini gösterin.
2. Her $v$ için $\partial_v f(0) = 0$ olduğunu çıkarın. Böylece $f$, orijinde $0$ Gâteaux türevine sahiptir.
3. $f$ fonksiyonunun orijinde sürekli olmadığını gösterin.
:::

::: exercise exr:bder-mean-value-bound {level=2}
1. Öklid normlu $\mathbb{R}^2$ üzerinde $f(x, y) = \big( \tfrac12 \sin(x + y), \tfrac12 \cos(x - y) \big)$ olsun. $\lVert Df(x, y) \rVert \le 1/\sqrt2$ olduğunu gösterin ve $f$'nin $\mathbb{R}^2$ üzerinde bir büzülme dönüşümü olduğunu çıkarın.
2. $f(t) = (t^2, t^3)$ olsun. $f(1) - f(0) = f'(\xi)$ olacak şekilde bir $\xi \in (0, 1)$ bulunmadığını gösterin ve @thm:bder-mean-value teoremini $[0, 1]$ üzerinde kontrol edin.
3. $Y = X$ olmak üzere, $f \colon U \to Y$ dönüşümü açık ve dışbükey bir $U$ kümesi üzerinde türevlenebilir olsun ve $\lVert Df(x) - I \rVert \le \frac12$ olsun. $\frac12 \lVert x - x' \rVert \le \lVert f(x) - f(x') \rVert \le \frac32 \lVert x - x' \rVert$ olduğunu gösterin.
:::

::: exercise exr:bder-superposition-l1 {level=2}
$C[0, 1]$ uzayına $\lVert h \rVert_1 = \int_0^1 |h|$ normunu verin ve $N(f) = \sin \circ f$ olsun.

1. $N$, $0$ noktasında türevlenebilirse $DN(0) h = h$ olduğunu gösterin. Yönlü türevleri kullanın.
2. $h_n$, $h_n(\tfrac12) = \pi$ olan, $[\tfrac12 - \tfrac1n, \tfrac12]$ ve $[\tfrac12, \tfrac12 + \tfrac1n]$ aralıklarında doğrusal olan ve başka yerde sıfır olan çadır fonksiyonu olsun. $\lVert h_n \rVert_1 = \pi/n$ ve $\lVert \sin \circ h_n - h_n \rVert_1 = (\pi^2 - 4)/(n \pi)$ olduğunu gösterin.
3. $N$ dönüşümünün bu norm için $0$ noktasında türevlenebilir olmadığını çıkarın.
:::

::: exercise exr:bder-strict-needed {level=2}
$x \ne 0$ için $f(x) = x + 2 x^2 \sin(1/x)$ ve $f(0) = 0$ olsun.

1. $f'(0) = 1$ olduğunu gösterin.
2. Büyük $n$ için $x = 1/(2\pi n)$ noktasında $f'(x) < 0$ olduğunu gösterin ve $f$ fonksiyonunun $0$ noktasını içeren hiçbir aralıkta birebir olmadığını çıkarın.
3. $f$ fonksiyonunun $0$ noktasında kesin türevlenebilir olmadığını gösterin. @thm:bder-inverse-function teoreminin hangi varsayımı bozulur?
:::

::: exercise exr:bder-newton-compute {level=2 compute=true}
@sec:bder-newton kısmındaki `newtonbvp` programını kullanın ya da kendi programınızı yazın.

1. $\lambda = 1$ ve $n = 99$ için Newton yöntemini $u = 0$ noktasından başlatarak çalıştırın. Adımların maksimum normlarını ve $\lVert s_{k+1} \rVert / \lVert s_k \rVert^2$ oranlarını yazdırın.
2. $n = 49$ ve $n = 199$ için tekrarlayın ve $u(\tfrac12)$ değerini $0.140539$ kesin değeriyle karşılaştırın. Hata $h$ ile nasıl değişir?
3. $\lambda = 1, 2, 3$ için üst çözümü $c x(1 - x)$ başlangıçlarından bulun ve $u(\tfrac12)$ değerini kaydedin. Hangi $c$ değerleri bu çözüme götürür?
4. Yöntemin $\lambda = 4$ için yakınsamadığını gösterin ve iki çözümün birleştiği $\lambda$ değerini $3.51$ yakınında bulun.
:::

::: exercise exr:bder-lean {level=2 lean=true}
Mathlib'de bir `b : E × F → G` dönüşümü için sınırlı çift doğrusal dönüşüm `IsBoundedBilinearMap 𝕜 b` ile gösterilir ve `p` noktasındaki türevi `h.deriv p` ile verilir. Sınırlı bir çift doğrusal dönüşümün her noktada @eq:bder-bilinear türevine sahip olduğunu Lean'de ifade edin ve ispatlayın, sonra bunu gerçek sayıların çarpımına uygulayın. `IsBoundedBilinearMap.hasFDerivAt` ve `isBoundedBilinearMap_mul` kullanın.
:::

::: lean exr:bder-lean
:::

::: exercise exr:bder-global-inverse {level=3}
$X$ ve $Y$ Banach uzayları olsun, $A \in L(X, Y)$ tersinir olsun ve $\beta = \lVert A^{-1} \rVert$ olsun. $f \colon X \to Y$ bir $C^1$ dönüşüm olsun ve her $x \in X$ için $\lVert Df(x) - A \rVert \le 1/(2\beta)$ olsun.

1. Her $y \in Y$ için $\varphi_y(x) = x + A^{-1}(y - f(x))$ dönüşümünün $X$ üzerinde bir büzülme dönüşümü olduğunu gösterin.
2. $f$'nin $X$'ten $Y$'ye birebir örten olduğunu ve tersi $g$'nin $2\beta$ sabitiyle Lipschitz olduğunu çıkarın.
3. $g$'nin $C^1$ olduğunu gösterin.
4. Sonucu $\mathbb{R}$ üzerinde $f(x) = 2x + \sin x$ fonksiyonuna ve $\{ u \in C^1[0, 1] : u(0) = 0 \}$ kümesinden $C[0, 1]$ uzayına giden $u \mapsto u' + \frac14 \sin u$ dönüşümüne uygulayın.
:::

::: exercise exr:bder-inverse-from-implicit {level=3}
@thm:bder-inverse-function teoreminin ilk kısmını @thm:bder-implicit-function teoreminden türetin. Kapalı fonksiyon teoremini $(f(a), a)$ yakınında $F(y, x) = f(x) - y$ dönüşümüne uygulayın ve verdiği $g$ dönüşümünün $f$'nin bir yerel tersi olduğunu gösterin. Sonra $Dg$ ifadesini @eq:bder-implicit-derivative eşitliğinden bulun.
:::

::: exercise exr:bder-newton-schulz {level=3}
$X$ bir Banach uzayı olsun ve $A \in L(X)$ tersinir olsun.

1. Tersinir operatörler üzerinde $f(B) = B^{-1} - A$ için Newton yönteminin adımının $N(B) = 2B - BAB$ olduğunu gösterin.
2. $B_{k+1} = 2B_k - B_k A B_k$ olsun. $I - A B_{k+1} = (I - A B_k)^2$ olduğunu gösterin.
3. $\lVert I - A B_0 \rVert < 1$ iken $B_k \to A^{-1}$ olduğunu çıkarın ve $\lVert I - A B_k \rVert$ değerini sınırlayın. Bu yöntem neden hiçbir ters kullanmaz?
:::

::: exercise exr:bder-bratu-contraction {level=3}
$K$, @ex:bder-integral-equation örneğindeki operatör olsun, $\lVert K \rVert = 1/8$ olsun ve $C[0, 1]$ üzerinde $T(u) = K(e^u)$ olsun.

1. $u = T(u)$ olan bir $u$ fonksiyonunun $C^2$ olduğunu ve $u(0) = u(1) = 0$ ile $-u'' = e^u$ problemini çözdüğünü gösterin.
2. $E = \{ u : \lVert u \rVert_\infty \le 0.15 \}$ olsun. $T$ dönüşümünün $E$ kümesini $E$ kümesine gönderdiğini ve $E$ üzerinde $e^{0.15}/8 < 0.15$ sabitiyle bir büzülme dönüşümü olduğunu gösterin.
3. Problemin $E$ içinde tek bir çözümü olduğunu çıkarın ve @sec:bder-newton kısmındaki $u(\tfrac12) = 0.1405$ değeriyle karşılaştırın.
4. $u \ge 0$ ve $\lVert u \rVert_\infty \le 0.15$ olan bir $u$ çözümünün $u \ge x(1 - x)/2$ koşulunu da sağladığını gösterin.
:::

::: exercise exr:bder-operator-exp {level=3}
$X$ bir Banach uzayı olsun ve $L(X)$ üzerinde $\exp(A) = \sum_{k \ge 0} A^k / k!$ olsun. $P_k(A) H = \sum_{j = 0}^{k - 1} A^j H A^{k - 1 - j}$ ifadesi, @exr:bder-square-inverse alıştırmasındaki $A \mapsto A^k$ dönüşümünün türevi olsun.

1. Serinin mutlak yakınsak olduğunu ve $\lVert \exp(A) \rVert \le e^{\lVert A \rVert}$ olduğunu gösterin.
2. $a = \lVert A \rVert$ ve $t = \lVert H \rVert$ olsun. $(A + H)^k$ ifadesini açın ve $\lVert (A + H)^k - A^k - P_k(A) H \rVert \le (a + t)^k - a^k - k a^{k - 1} t$ olduğunu gösterin. $\exp$ dönüşümünün türevlenebilir olduğunu, $D\exp(A) = \sum_{k \ge 1} P_k(A)/k!$ olduğunu ve kalanın normunun en çok $e^{a + t} - e^a - t e^a$ olduğunu çıkarın.
3. $\lVert A \rVert, \lVert B \rVert \le R$ için $\lVert P_k(A) - P_k(B) \rVert \le k (k - 1) R^{k - 2} \lVert A - B \rVert$ olduğunu gösterin. $\exp$ dönüşümünün $C^1$ olduğunu çıkarın.
4. Her $B \in V_0$ elemanının $U_0$ içindeki tek bir $A$ için $\exp(A)$ olduğu $U_0 \ni 0$ ve $V_0 \ni I$ açık kümelerinin var olduğunu çıkarın.
5. $AH = HA$ iken $D\exp(A) H = \exp(A) H$ olduğunu gösterin. $D\exp(A) H \ne \exp(A) H$ olan $2 \times 2$ matrisler bulun.
:::

::: exercise exr:bder-lyusternik-graves {level=4 source=graves1950}
$X$ ve $Y$ Banach uzayları olsun, $f \colon U \to Y$ dönüşümü $a$ yakınında $C^1$ olsun ve $Df(a)$ operatörünün $Df(a) R = I$ olan sınırlı bir sağ tersi $R \in L(Y, X)$ bulunsun. $a$ merkezli her yuvarın görüntüsünün $f(a)$ merkezli bir yuvar içerdiğini şöyle gösterin.

1. $\bar B(a, r)$ üzerinde $\lVert Df(x) - Df(a) \rVert \le 1/(2 \lVert R \rVert)$ olacak şekilde $r$ seçin. $f(a)$ yakınındaki $y$ için $x_0 = a$ ve $x_{k+1} = x_k + R(y - f(x_k))$ olsun.
2. $y - f(x_{k+1}) = -\big( f(x_{k+1}) - f(x_k) - Df(a)(x_{k+1} - x_k) \big)$ olduğunu gösterin ve $\lVert y - f(x_{k+1}) \rVert \le \frac12 \lVert y - f(x_k) \rVert$ olduğunu çıkarın.
3. $\lVert y - f(a) \rVert < r / (2 \lVert R \rVert)$ iken $(x_k)$ dizisinin $\bar B(a, r)$ içinde bir Cauchy dizisi olduğunu ve limiti $x$ için $f(x) = y$ olduğunu gösterin.
4. $\mathbb{R}^3$ üzerinde $f(x) = x_1^2 + x_2^2 - x_3$ fonksiyonunun, $0$ merkezli her yuvarı $0$ noktasını içeren bir aralığı kapsayan bir kümeye gönderdiğini gösterin. Oysa $f$, $0$ yakınında birebir değildir.
:::

::: exercise exr:bder-kantorovich {level=4 source=ortega2000}
@thm:bder-kantorovich teoremini ispatlayın. $\gamma = \beta L$, $q(t) = \frac12 \gamma t^2 - t + \eta$ ve $t_0 = 0$, $t_{k+1} = t_k - q(t_k)/q'(t_k)$ olsun.

1. $t_k$ dizisinin, $q$ fonksiyonunun küçük kökü $t^*$ değerine artarak yakınsadığını gösterin.
2. Tümevarımla $\lVert Df(x_k)^{-1} \rVert \le \beta / (1 - \gamma t_k) = -\beta / q'(t_k)$ ve $\lVert x_{k+1} - x_k \rVert \le t_{k+1} - t_k$ olduğunu gösterin. @prop:bder-inverse-operators önermesini ve $\lVert f(x_{k+1}) \rVert \le \frac12 L \lVert x_{k+1} - x_k \rVert^2$ sınırını kullanın. Bu sınır için önce @lem:bder-mean-value-curve lemmasının, gerçek değerli bir $C^1$ fonksiyonu $\psi$ için $\lVert \varphi'(t) \rVert \le \psi'(t)$ koşulunu ve $\lVert \varphi(1) - \varphi(0) \rVert \le \psi(1) - \psi(0)$ sonucunu içeren bir biçimini ispatlayın.
3. $(x_k)$ dizisinin $\bar B(x_0, t^*)$ içinde $f$ fonksiyonunun bir sıfırına yakınsadığını çıkarın.
4. $h = \frac12$ için $t_k$ dizisinin yakınsamasının yalnızca doğrusal olduğunu ve $t^* - t_k = 2^{-k} t^*$ olduğunu gösterin.
:::
