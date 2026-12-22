---
title: Ters fonksiyon teoremi
source: content/N3-real-analysis/11-banach-derivatives/06-bder-inverse.md
source_hash: "096f4056"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sınırlı bir tersi olan sınırlı bir $A$ doğrusal dönüşümü, $X$'ten $Y$'ye birebir örten bir dönüşümdür. Bir $C^1$ dönüşüm, bir noktanın yakınında türevine yakındır. Ters fonksiyon teoremi, $Df(a)$'nın sınırlı bir tersi olduğunda birebir örtenliğin noktanın yakınında korunduğunu söyler. $f(x) = y$ denklemini Bölüm 8'deki büzülme ilkesiyle çözeriz ve ispat açık yarıçaplar verir.

## Yerel tersler

::: definition def:bder-local-inverse (Yerel ters)
$U \subseteq X$ açık olsun, $f \colon U \to Y$ olsun ve $a \in U$ olsun. $a$'yı içeren açık bir $U_0 \subseteq U$ kümesi ve $f(a)$'yı içeren açık bir $V_0 \subseteq Y$ kümesi, $f$ dönüşümü $U_0$'ı $V_0$ üzerine birebir örten biçimde taşıyacak şekilde verilsin. Bu birebir örten dönüşümün tersi olan $g \colon V_0 \to U_0$ dönüşümüne $f$'nin $a$ noktasında bir **yerel ters**i (local inverse) denir.
:::

::: lean def:bder-local-inverse
:::

Yerel bir ters, $y \in V_0$ için $f(x) = y$ denkleminin $U_0$ içindeki bütün $x$ çözümlerini betimler: tek bir çözüm vardır ve o da $g(y)$'dir. Başka çözümler $U_0$'ın dışında kalabilir.

## Teorem

İspatın fikri @fig:bder-contraction-inverse içindeki resimde görülür. $A = Df(a)$ olsun. $f(x) = y$ denklemini çözmek için $f$'yi doğrusal kısmıyla değiştirir ve düzeltiriz: $x_{k+1} = x_k + A^{-1}(y - f(x_k))$. Bu, sabit noktaları çözümler olan $\varphi_y(x) = x + A^{-1}(y - f(x))$ dönüşümünün yinelemesidir. Türevi $I - A^{-1} Df(x)$, $a$'nın yakınında küçüktür, bu yüzden $\varphi_y$ orada bir büzülme dönüşümüdür.

::: figure fig:bder-contraction-inverse {fig=n3-bder-contraction-inverse width=0.9}
$f(x) = x^3 + x$ için $a = 1$ yakınında büzülme. Burada $f(a) = 2$ ve $A = f'(1) = 4$'tür. (a) $f$'nin grafiği ve $y = 2.3$ yüksekliğindeki doğru. Doğru, grafiği boyalı kutuda keser. (b) $[0.6, 1.4]$ üzerinde $\varphi(x) = x + (2.3 - f(x))/4$ dönüşümü. Burada $|\varphi'| \le 0.72$'dir. $0.6$'dan başlayan yinelemeler, $f(x) = 2.3$ denkleminin çözümü olan $1.0712$ sabit noktasına yaklaşır.
:::

::: theorem thm:bder-inverse-function (Ters fonksiyon teoremi)
$X$ ve $Y$ Banach uzayları olsun, $U \subseteq X$ açık olsun ve $f \colon U \to Y$ bir $C^1$ dönüşüm olsun. $a \in U$ olsun ve $Df(a)$ tersinir olsun. O zaman $f$'nin $a$ noktasında bir $g \colon V_0 \to U_0$ yerel tersi vardır. $g$ dönüşümü $C^1$'dir ve
$$ Dg(y) = Df(g(y))^{-1} \qquad \text{şu değerler için: } y \in V_0 . $$ {#eq:bder-inverse-derivative-g}
:::

::: proof
*Adım 1: yarıçap.* $A = Df(a)$ ve $\beta = \lVert A^{-1} \rVert$ olsun. $Df$ sürekli ve $U$ açık olduğundan öyle bir $r > 0$ vardır ki $\bar B = \bar B(a, r)$ kapalı yuvarı $U$ içinde kalır ve şu geçerlidir:
$$ \lVert Df(x) - A \rVert \le \frac{1}{2\beta} \qquad \text{şu değerler için: } x \in \bar B . $$ {#eq:bder-inverse-radius}

*Adım 2: büzülme.* $y \in Y$ için $U$ üzerinde $\varphi_y(x) = x + A^{-1}(y - f(x))$ olsun. $A^{-1}$ birebir olduğundan, $\varphi_y(x) = x$ eşitliği ancak ve ancak $f(x) = y$ ise sağlanır. Türev $D\varphi_y(x) = I - A^{-1} Df(x) = A^{-1}(A - Df(x))$ olur ve $\bar B$ üzerinde normu en çok $\beta / (2\beta) = \frac12$'dir. Yuvar dışbükey olduğundan @thm:bder-mean-value şunu verir:
$$ \lVert \varphi_y(x) - \varphi_y(x') \rVert \le \tfrac12 \lVert x - x' \rVert \qquad \text{şu değerler için: } x, x' \in \bar B . $$

*Adım 3: bir alt sınır.* $x, x' \in \bar B$ için $x - x' = \varphi_y(x) - \varphi_y(x') + A^{-1}(f(x) - f(x'))$ olur, bu yüzden $\lVert x - x' \rVert \le \frac12 \lVert x - x' \rVert + \beta \lVert f(x) - f(x') \rVert$ elde edilir. Dolayısıyla
$$ \lVert x - x' \rVert \le 2 \beta \, \lVert f(x) - f(x') \rVert \qquad \text{şu değerler için: } x, x' \in \bar B . $$ {#eq:bder-inverse-lower}
Özellikle $f$, $\bar B$ üzerinde birebirdir.

*Adım 4: çözümler.* $V_0 = B(f(a), r / (2\beta))$ olsun ve $y \in V_0$ olsun. $x \in \bar B$ için
$$ \lVert \varphi_y(x) - a \rVert \le \lVert \varphi_y(x) - \varphi_y(a) \rVert + \lVert \varphi_y(a) - a \rVert \le \tfrac12 r + \beta \lVert y - f(a) \rVert < r . $$
Yani $\varphi_y$, $\bar B$'yi açık $B(a, r)$ yuvarının içine taşır. Kapalı yuvar $\bar B$, bir Banach uzayının kapalı bir alt kümesidir, bu yüzden tamdır ve @thm:cmap-banach bir $x \in \bar B$ sabit noktası verir. $x = \varphi_y(x)$ olduğundan bu nokta $B(a, r)$ içindedir. Böylece her $y \in V_0$, $\bar B$ içindeki tek bir $x$ için $f(x)$'e eşittir ve bu $x$, $B(a, r)$ içindedir. $U_0 = B(a, r) \cap f^{-1}(V_0)$ olsun. $f$ sürekli olduğundan $U_0$ açıktır ve $a$'yı içerir. $f$ dönüşümü $U_0$'ı $V_0$ üzerine birebir örten biçimde taşır ve tersine $g \colon V_0 \to U_0$ diyelim. @eq:bder-inverse-lower gereğince $\lVert g(y) - g(y') \rVert \le 2\beta \lVert y - y' \rVert$ olur, bu yüzden $g$ süreklidir.

*Adım 5: $g$'nin türevi.* $y \in V_0$ ve $x = g(y)$ olsun. @eq:bder-inverse-radius ve @prop:bder-inverse-operators gereğince $B = Df(x)$ tersinirdir ve $\lVert B^{-1} \rVert \le 2\beta$ olur. Küçük $k$ için $h = g(y + k) - x$ olsun; böylece $f(x + h) = y + k$ ve $\lVert h \rVert \le 2\beta \lVert k \rVert$ olur. $r_x$, $f$'nin $x$ noktasındaki kalanı olsun. O zaman
$$ g(y + k) - g(y) - B^{-1} k = h - B^{-1}\big( f(x + h) - f(x) \big) = -B^{-1} r_x(h) . $$
$\varepsilon > 0$ olsun. Küçük $k$ için $h$ küçüktür, $\lVert r_x(h) \rVert \le \varepsilon \lVert h \rVert$ olur ve sağ tarafın normu en çok $2\beta \varepsilon \cdot 2\beta \lVert k \rVert$'dir. Böylece $g$, $y$ noktasında türevlenebilirdir ve $Dg(y) = B^{-1}$ olur; bu da @eq:bder-inverse-derivative-g eşitliğidir.

*Adım 6: süreklilik.* $Dg$ dönüşümü, $g$'nin, $Df$'nin ve $B \mapsto B^{-1}$ tersleme dönüşümünün bileşkesidir. Üçü de süreklidir; sonuncusu @prop:bder-inverse-operators gereğince. Dolayısıyla $g$ bir $C^1$ dönüşümdür.
:::

::: lean thm:bder-inverse-function
:::

İspat, yarıçapları iki sayıdan verir: $A^{-1}$'in normu olan $\beta$ ve $Df$'nin $A$'ya uzaklığının en çok $1/(2\beta)$ kaldığı bir yarıçap. @fig:bder-inverse-balls içindeki resim bunları karmaşık kare alma dönüşümü için gösterir.

::: figure fig:bder-inverse-balls {fig=n3-bder-inverse-balls width=0.8}
$\mathbb{C} = \mathbb{R}^2$ üzerinde $f(z) = z^2$ için $a = 1 + 0.5i$ noktasında ispattaki yarıçaplar. Burada $Df(p) h = 2 p h$, $\beta = 1/|2a| = 1/\sqrt5$ ve $\lVert Df(p) - Df(a) \rVert = 2 |p - a|$'dır, bu yüzden $r = \sqrt5 / 4$ olur. (a) $B(a, r)$ yuvarı ve boyalı olarak $U_0$ kümesi. (b) $f(B(a, r))$ görüntüsü ve $f(a) = 0.75 + i$ etrafında yarıçapı $r/(2\beta) = 5/8$ olan, kesikli çizgiyle gösterilen $V_0$ yuvarı.
:::

Teorem, $Df(x)$ her $x$ için tersinir olsa bile, global değil yerel bir ters verir.

::: pitfall
$\mathbb{C} = \mathbb{R}^2$ üzerinde $f(z) = e^z$ üstel fonksiyonunun türevi $h \mapsto e^z h$'dir ve her $z$ için tersinirdir. Bu yüzden $f$'nin her noktada bir yerel tersi, yani logaritmanın bir dalı vardır. Ama $e^{z + 2\pi i} = e^z$ olduğundan $f$ birebir değildir. Global bir ters için daha fazlası gerekir. Örneğin, $f$ bütün $X$ üzerinde $C^1$ ise ve tersinir bir $A$ ile her $x$ için $\lVert Df(x) - A \rVert \le 1/(2 \lVert A^{-1} \rVert)$ ise, $f$ dönüşümü $X$'ten $Y$'ye birebir örten bir dönüşümdür (@exr:bder-global-inverse).
:::

## Bir diferansiyel denklem

Teorem, fonksiyon uzayları arasındaki dönüşümlere uygulanır. Doğrusallaştırılmış denklemin sınırlı bir tersi olduğunda, bilinen bir çözümün yakınında doğrusal olmayan bir denklemi çözer.

::: example ex:bder-riccati (Bir Riccati denklemi)
$X = \{ u \in C^1[0, 1] : u(0) = 0 \}$ olsun ve normu $\lVert u \rVert_{C^1} = \lVert u \rVert_\infty + \lVert u' \rVert_\infty$ olsun. Bu, @prop:nsp-derivative-limit önermesindeki $C^1[0, 1]$ Banach uzayının kapalı bir alt uzayıdır, bu yüzden tamdır. $Y = C[0, 1]$ olsun ve şunu tanımlayalım:
$$ F(u) = u' + u^2 . $$
$u \mapsto u'$ dönüşümü sınırlı ve doğrusaldır; $u \mapsto u^2$ ise @ex:bder-linear-bilinear örneğindeki sınırlı çift doğrusal çarpımdır. Dolayısıyla $F$, $DF(u) h = h' + 2 u h$ ile $C^1$'dir. $u = 0$ noktasında $DF(0) h = h'$ türevinin tersi $c \mapsto \int_0^x c$'dir ve $\lVert \int_0^x c \rVert_{C^1} \le 2 \lVert c \rVert_\infty$ olur. @thm:bder-inverse-function gereğince, maksimum normu küçük olan her $c \in C[0, 1]$ için
$$ u' + u^2 = c , \qquad u(0) = 0 $$
probleminin $X$ içinde $0$ yakınında tek bir $u$ çözümü vardır ve $u$, $c$'ye bir $C^1$ dönüşüm olarak bağlıdır. Sabit bir $c > 0$ için çözüm $u(x) = \sqrt{c} \tanh(\sqrt{c} \, x)$'tir. Sabit bir $c < 0$ için çözüm $u(x) = -\sqrt{|c|} \tan(\sqrt{|c|} \, x)$'tir ve $[0, 1]$ üzerinde yalnızca $c > -\pi^2/4$ için vardır. $c \le -\pi^2/4$ için $[0, 1]$ üzerinde çözüm yoktur. Demek ki teorem $c$ bakımından da yereldir.
:::

::: check chk:bder-inverse
1. $f(x) = x^3 + x$ olsun ve $a = 1$ yakınında @fig:bder-contraction-inverse içindeki gibi düşünün. Yerel ters $g$ için $g'(2)$ değerini hesaplayın.
2. $\mathbb{R}$ üzerinde $f(x) = x^2$ olsun. Teorem nerede bir yerel ters verir? $0$ noktasında bir yerel ters var mı?
3. @ex:bder-riccati örneğindeki Riccati dönüşümü $F$ için, $F$'nin $0$ noktasındaki yerel tersi $G$ olmak üzere $DG(0)$ değerini hesaplayın.
:::
