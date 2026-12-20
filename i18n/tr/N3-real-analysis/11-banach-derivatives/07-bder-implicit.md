---
title: Kapalı fonksiyon teoremi
source: content/N3-real-analysis/11-banach-derivatives/07-bder-implicit.md
source_hash: "f44b36db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x$ parametresi içeren bir $F(x, y) = 0$ denkleminin çoğu zaman $x$ ile birlikte hareket eden bir $y$ çözümü vardır. Kapalı fonksiyon teoremi, bilinen bir çözümün yakınındaki çözümlerin ne zaman bir $y = g(x)$ $C^1$ dönüşümünün grafiğini oluşturduğunu söyler. Bu kısımda $X$, $Y$ ve $Z$ Banach uzaylarıdır ve $X \times Y$ uzayı $\max(\lVert x \rVert, \lVert y \rVert)$ normuyla bir Banach uzayıdır.

## Kısmi türevler

$W \subseteq X \times Y$ açık olsun ve $F \colon W \to Z$ olsun. $F$'nin $(x, y)$ noktasındaki [kısmi türev]{.idx}leri, $x' \mapsto F(x', y)$ ve $y' \mapsto F(x, y')$ dönüşümlerinin sırasıyla $x$ ve $y$ noktalarındaki türevleridir. Bunları $D_1 F(x, y) \in L(X, Z)$ ve $D_2 F(x, y) \in L(Y, Z)$ diye yazarız. $F$, $(x, y)$ noktasında türevlenebilirse, $h \mapsto (x + h, y)$ ve $k \mapsto (x, y + k)$ dönüşümleriyle zincir kuralı şunu verir:
$$ DF(x, y)(h, k) = D_1 F(x, y) h + D_2 F(x, y) k . $$ {#eq:bder-partials}
$F$ bir $C^1$ dönüşümse $D_1 F$ ve $D_2 F$ dönüşümleri $W$ üzerinde süreklidir.

## Teorem

::: theorem thm:bder-implicit-function (Kapalı fonksiyon teoremi)
$W \subseteq X \times Y$ açık olsun, $F \colon W \to Z$ bir $C^1$ dönüşüm olsun ve $(a, b) \in W$ için $F(a, b) = 0$ olsun. $D_2 F(a, b) \in L(Y, Z)$ tersinir olsun. O zaman $X$ içinde $a$'yı içeren açık bir $U_0$ kümesi, $X \times Y$ içinde $(a, b)$'yi içeren açık bir $W_0$ kümesi ve $g(a) = b$ olan bir $g \colon U_0 \to Y$ $C^1$ dönüşümü vardır; öyle ki $(x, y) \in W_0$ için
$$ F(x, y) = 0 \iff x \in U_0 \text{ ve } y = g(x) . $$
$g$'nin türevi şudur:
$$ Dg(x) = -D_2 F(x, g(x))^{-1} D_1 F(x, g(x)) . $$ {#eq:bder-implicit-derivative}
:::

::: proof
$\Phi(x, y) = (x, F(x, y))$ ile $W$'den $X \times Z$'ye giden dönüşümü tanımlayalım. Bu dönüşüm $C^1$'dir ve @eq:bder-partials gereğince
$$ D\Phi(a, b)(h, k) = \big( h, \; D_1 F(a, b) h + D_2 F(a, b) k \big) . $$
Bu dönüşümün sınırlı tersi $(u, w) \mapsto \big( u, \; D_2 F(a, b)^{-1}(w - D_1 F(a, b) u) \big)$ dönüşümüdür. @thm:bder-inverse-function gereğince $\Phi$'nin $(a, b)$ noktasında bir yerel tersi vardır. Bu ters $\Psi \colon V_0 \to W_0$ olsun; burada $V_0$, $\Phi(a, b) = (a, 0)$ noktasını içeren açık bir kümedir. $\Phi$ ilk koordinatı korur, dolayısıyla $\Psi$ da korur: $C^1$ olan bir $\psi$ dönüşümü için $\Psi(x, z) = (x, \psi(x, z))$.

$U_0 = \{ x \in X : (x, 0) \in V_0 \}$ olsun. Bu küme açıktır, $a$'yı içerir ve $g(x) = \psi(x, 0)$ alırız. O zaman $g$ bir $C^1$ dönüşümdür ve $g(a) = b$ olur. $(x, y) \in W_0$ için $F(x, y) = 0$, $\Phi(x, y) = (x, 0)$ demektir. $\Phi$, $W_0$'ı $V_0$'a birebir örten biçimde gönderdiği ve tersi $\Psi$ olduğu için bu, ancak ve ancak $(x, 0) \in V_0$ ve $(x, y) = \Psi(x, 0)$ ise, yani $x \in U_0$ ve $y = g(x)$ ise doğrudur.

Tersinir operatörlerin kümesi açıktır (@prop:bder-inverse-operators) ve $x \mapsto D_2 F(x, g(x))$ süreklidir. Bu yüzden $U_0$'ı küçülttükten sonra, $x \in U_0$ için $D_2 F(x, g(x))$ tersinirdir. $F(x, g(x)) = 0$ eşitliğine uygulanan zincir kuralı $D_1 F(x, g(x)) + D_2 F(x, g(x)) \, Dg(x) = 0$ verir. Bu da @eq:bder-implicit-derivative eşitliğidir.
:::

::: lean thm:bder-implicit-function
:::

$Dg$ formülü, $F(x, g(x)) = 0$ eşitliğinin türevini alıp $Dg$'yi çözerek elde edilen formüldür. Teorem, $g$'nin var olduğunu ve $C^1$ olduğunu garanti eder, bu yüzden bu hesap meşrudur. Birim çember için, yani $F(x, y) = x^2 + y^2 - 1$ için formül $g'(x) = -x/y$ verir. @fig:bder-implicit içindeki resim, varsayımın iki durumunu gösterir.

::: figure fig:bder-implicit {fig=n3-bder-implicit width=0.5}
$x^2 + y^2 = 1$ çemberi. $D_2 F = 2y = 1.6$ olan $(0.6, 0.8)$ çevresindeki boyalı kutuda çember, $g'(0.6) = -0.75$ olan $g(x) = \sqrt{1 - x^2}$ fonksiyonunun grafiğidir. $D_2 F = 0$ olan $(1, 0)$ çevresindeki kesikli çizgili her kutuda çemberin her $x < 1$ üzerinde iki noktası vardır, $x > 1$ üzerinde ise hiç noktası yoktur.
:::

## Polinomların kökleri

::: example ex:bder-polynomial-roots (Kökler pürüzsüz biçimde hareket eder)
$c = (c_0, \dots, c_{n-1}) \in \mathbb{R}^n$ katsayılarıyla $p_c(x) = x^n + c_{n-1} x^{n-1} + \cdots + c_1 x + c_0$ olsun ve $F(c, x) = p_c(x)$ olsun. $x_0$, $p_{c^0}$ polinomunun basit bir kökü olsun, yani $p_{c^0}'(x_0) \ne 0$. O zaman $D_2 F(c^0, x_0) = p_{c^0}'(x_0)$ tersinirdir. @thm:bder-implicit-function gereğince, $c^0$'a yakın $c$ için $p_c$ polinomunun $x_0$'a yakın tek bir $x(c)$ kökü vardır ve $x(c)$, $c$'nin bir $C^1$ fonksiyonudur. Ayrıca şu geçerlidir:
$$ \frac{\partial x}{\partial c_j} = -\frac{x^j}{p_c'(x)} . $$
@fig:bder-roots-move içindeki resim, $x^3 - 3x + c$ polinomunun köklerini tek bir $c$ katsayısının fonksiyonları olarak gösterir; burada $dx/dc = -1/(3x^2 - 3)$.
:::

::: figure fig:bder-roots-move {fig=n3-bder-roots-move width=0.6}
$x^3 - 3x + c = 0$ denkleminin gerçek kökleri, yani $c$ yatay eksende olacak biçimde çizilmiş $c = 3x - x^3$ eğrisi. $|c| < 2$ için üç basit kök vardır ve her biri $c$'nin bir $C^1$ fonksiyonudur. $c = 1$ için bunlar $-1.879$, $0.347$ ve $1.532$'dir. $c = \pm 2$ için iki kök bir çift katlı kökte birleşir, $3x^2 - 3$ türevi sıfırdır ve teğet dikeydir.
:::

Aynı akıl yürütme, $\mathbb{C} = \mathbb{R}^2$ alınarak karmaşık polinomların karmaşık kökleri için de işler. Basit bir kök pürüzsüz biçimde hareket eder. Çift katlı bir kök ise $c = \pm 2$ noktalarındaki gibi sonsuz hızla iki köke ayrılabilir.

## Bir integral denkleminde parametre

$s \le x$ için $G(x, s) = s(1 - x)$ ve $s \ge x$ için $G(x, s) = x(1 - s)$ olsun ve $C[0, 1]$ üzerinde $(K v)(x) = \int_0^1 G(x, s) v(s) \, ds$ olsun. Her $v \in C[0, 1]$ için $u = K v$ fonksiyonu, $u(0) = u(1) = 0$ koşuluyla $-u'' = v$ probleminin çözümüdür. $K$ operatörü sınırlıdır ve $\lVert K \rVert = \max_x \int_0^1 G(x, s) \, ds = \max_x x(1 - x)/2 = 1/8$ olur.

::: example ex:bder-integral-equation (Bir çözüm dalı)
$\lambda \in \mathbb{R}$ parametresiyle $-u'' = \lambda e^u$, $u(0) = u(1) = 0$ sınır değer problemini ele alın. İntegral biçiminde bu problem $F(\lambda, u) = 0$ olarak yazılır; burada
$$ F(\lambda, u) = u - \lambda K(e^u) $$
dönüşümü $\mathbb{R} \times C[0, 1]$'den $C[0, 1]$'e gider. @prop:bder-superposition gereğince $u \mapsto e^u$ dönüşümü $C^1$'dir, bu yüzden $F$ de $C^1$'dir ve $D_2 F(\lambda, u) k = k - \lambda K(e^u k)$ olur. $(0, 0)$ noktasında $F = 0$ ve $D_2 F(0, 0) = I$ olur. @thm:bder-implicit-function gereğince, küçük $|\lambda|$ için $u_0 = 0$ olan bir $C^1$ çözüm dalı $\lambda \mapsto u_\lambda$ vardır. @eq:bder-implicit-derivative gereğince bu dalın $0$ noktasındaki hızı şudur:
$$ \frac{d u_\lambda}{d\lambda} \Big|_{\lambda = 0} = -I^{-1} \big( -K(e^0) \big) = K 1 = \frac{x (1 - x)}{2} . $$
$\lambda = 1$ için birinci mertebeden tahmin olan $u_1 \approx x(1 - x)/2$ fonksiyonunun maksimumu $0.125$'tir. @sec:bder-newton kısmında bulunan çözümün maksimumu ise $0.1405$'tir.
:::

$D_2 F(\lambda, u_\lambda)$ tersinir kaldığı sürece dal devam eder. Dal $\lambda \approx 3.5138$ değerinde durur; burada dal geri döner. $0 < \lambda < 3.5138$ için problemin iki çözümü vardır, $\lambda > 3.5138$ için hiç çözümü yoktur. $\lambda = 1$ için büzülme ilkesi alt çözümü doğrudan bulur (@exr:bder-bratu-contraction).

::: check chk:bder-implicit
1. $\mathbb{R}^2$ üzerinde $F(x, y) = y^3 + y - x$ olsun. Çözümlerin, bütün $\mathbb{R}$ üzerinde tanımlı bir $C^1$ fonksiyonunun, yani $y = g(x)$ fonksiyonunun grafiğini oluşturduğunu gösterin ve $g'(0)$ değerini hesaplayın.
2. $F(x, y) = y^2 - x^3$ için @thm:bder-implicit-function teoremi $(0, 0)$ noktasında nerede bozulur? $(0, 0)$ yakınındaki çözüm kümesi $x$ ekseni üzerinde bir grafik midir?
3. $x^3 - 3x + c$ polinomunun $x = 0.347$ kökü için $c = 1$ iken $dx/dc$ değerini hesaplayın.
:::
