---
title: Çözümler
source: content/G4-manifolds/05-vector-fields-flows/solutions.md
source_hash: "d0113739"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vff-fields
1. $p = (x, y, z)$ noktasında $p \cdot (y, -x, 1) = xy - yx + z = z$ iç çarpımı ekvatorun dışında $0$ değildir, bu yüzden birinci dönüşüm her noktada $S^2$'ye teğet değildir. İkinci için $p \cdot (-z, 0, x) = -xz + zx = 0$ olur, yani her yerde teğettir. Bu, @ex:vff-sphere-rotation içindeki $-Y$ alanıdır.
2. $\mathbb{R}^3$'ün bir vektörü olarak $\partial/\partial u$, $\mathbf{x}_u = \big( -(a + b\cos v)\sin u, \ (a + b\cos v)\cos u, \ 0 \big)$ vektörüdür. Uzunluğu $a + b\cos v$'dir. Bu uzunluk dış ekvatorda $a + b$, iç ekvatorda $a - b$ olur.
3. $Zf = -y \, \partial f/\partial x + x \, \partial f/\partial y = -y \cdot y + x \cdot x = x^2 - y^2$.
:::

::: answer chk:vff-integral-curves
1. Sistem $x' = 1$, $y' = y$ olur, bu yüzden $\mathbb{R}$ üzerinde $\gamma(t) = (x_0 + t, \ y_0 e^t)$ bulunur. Eğriler, her $c$ sabiti için bir tane olmak üzere $y = c \, e^x$ grafikleridir ve $y = 0$ doğrusu $c = 0$ durumudur.
2. Evet. Burada $\alpha = -3/4 = a/b$ ve $a = -3$, $b = 4$ olduğundan @prop:vff-kronecker gereğince eğri $\gamma(t + 8\pi) = \gamma(t)$ koşulunu sağlar. @exr:vff-kronecker-period gereğince başlangıç noktasına ilk kez $8\pi$ anında döner.
3. Eğri $x(t) = -1/(1 + t)$ olur, çünkü o zaman $x' = 1/(1 + t)^2 = x^2$ ve $x(0) = -1$ sağlanır. Tanım aralığı $(-1, \infty)$'dur: $t \to -1$ iken eğri $-\infty$'a kaçar, $t \to \infty$ iken alanın $0$ sıfırına yakınsar.
:::

::: answer chk:vff-flows
1. $x$ noktasından geçen eğri, $0$'a çarpmadığı sürece $t \mapsto x + t$ eğrisidir. $x > 0$ için tanım aralığı $(-x, \infty)$, $x < 0$ için $(-\infty, -x)$'tir. Dolayısıyla $\mathcal{D} = \{ (t, x) : x \ne 0, \ x(x + t) > 0 \}$.
2. $x' = x$, $y' = 2y$ sistemi $\mathbb{R} \times \mathbb{R}^2$ üzerinde $\theta_t(x, y) = (e^t x, \ e^{2t} y)$ verir. O zaman $\theta_s(\theta_t(x, y)) = (e^{s + t} x, \ e^{2(s + t)} y) = \theta_{s + t}(x, y)$ olur.
3. $R_t Z(p) = R_t(-y, x, 0) = (-y\cos t - x\sin t, \ -y\sin t + x\cos t, \ 0)$. Ayrıca $R_t p = (x\cos t - y\sin t, \ x\sin t + y\cos t, \ z)$ ve $Z$'nin bu noktadaki değeri $\big( -(x\sin t + y\cos t), \ x\cos t - y\sin t, \ 0 \big)$ olur. İki vektör eşittir.
:::

::: answer chk:vff-complete
1. Hayır. $0$'dan geçen eğri $x' = 1 + x^2$, $x(0) = 0$ denklemini çözer, yani $(-\pi/2, \pi/2)$ üzerinde $x(t) = \tan t$ olur ve $t \to \pi/2$ iken her kompakt kümeyi terk eder.
2. $\mathbb{R}$ üzerinde eğriler, $\mathbb{R}$ üzerinde tanımlı $x_0 e^t$ eğrileridir, bu yüzden alan tamdır. $(0, \infty)$ üzerinde aynı eğriler $(0, \infty)$ içinde kalır, yani orada da tamdır. $(0, 1)$ üzerinde $x_0$ noktasından geçen eğri aralığı $-\log x_0$ anında terk eder, bu yüzden tanım aralığı $(-\infty, -\log x_0)$'dır ve alan tam değildir.
3. $\theta_0(x) = x$, $\theta_s(\theta_t(x)) = e^{s + t} x = \theta_{s + t}(x)$ ve $(t, x) \mapsto e^t x$ pürüzsüzdür. @prop:vff-one-parameter gereğince alanı $X_x = \frac{d}{dt}\big|_{t = 0} e^t x = x$ olur, yani $X = x \, d/dx$.
:::

::: answer chk:vff-related
1. @eq:vff-pushforward gereğince $q$ noktasında $F_*(d/dx)$, $dF(d/dx) = 2 \, d/dx$ olur. $x \, d/dx$ için nokta $x = q/2$'dir ve $dF(x \, d/dx) = 2x \, d/dx = q \, d/dx$ olur. Yani $F_*(x \, d/dx) = x \, d/dx$: alan ölçeklemeyle değişmez.
2. Evet. $dF_{(x, y)}$, $(a, b)$ vektörünü $a$'ya gönderir, yani $(1, y)$ vektörünü $1$'e gönderir. Bu da $F(x, y)$ noktasında $d/dx$'tir.
3. Ekvatorda $z = 0$ olduğundan $\varphi_N(x, y, 0) = (x, y)$ olur. Görüntü birim çemberdir.
:::

::: answer chk:vff-bracket
1. $X = (0, x)$ ve $Y = (y, 0)$ için @eq:vff-bracket-coordinates, birinci bileşeni $X(y) - Y(0) = x$, ikinci bileşeni $X(0) - Y(x) = -y$ olarak verir. Yani $[x \, \partial/\partial y, \ y \, \partial/\partial x] = x \, \partial/\partial x - y \, \partial/\partial y$.
2. Yalnızca $\partial(e^x)/\partial x = e^x$ terimi kalır, bu yüzden parantez $e^x \, \partial/\partial y$ olur. Orijinden başlayan yolun dört parçası $(t, 0)$, $(t, te^t)$, $(0, te^t)$ ve $(0, te^t - t)$ noktalarına ulaşır. Fark $\big( 0, t(e^t - 1) \big) = \big( 0, t^2 + t^3/2 + \dots \big)$ olur ve $t^2$ çarpı orijindeki parantez $(0, t^2)$'dir; @eq:vff-gap de bunu söyler.
3. $[L_x, [L_x, L_y]] = [L_x, -L_z] = [L_z, L_x] = -L_y$. Jacobi özdeşliği için $[L_y, L_z] = -L_x$, $[L_z, L_x] = -L_y$ ve $[L_x, L_y] = -L_z$ ifadeleri $[L_x, -L_x]$, $[L_y, -L_y]$ ve $[L_z, -L_z]$ üç terimini verir ve her biri $0$'dır.
:::

::: answer chk:vff-canonical
1. $x = 0$ dilimini kullanın. Yapı $\psi(t, u) = \theta_t(0, u) = (t, u + t)$ verir ve tersi $(x, y) \mapsto (x, y - x)$ olur. $x^1 = x$, $x^2 = y - x$ haritasında $\partial/\partial x^1 = \partial/\partial x + \partial/\partial y = X$ olur ve bu harita bütün $\mathbb{R}^2$ üzerinde geçerlidir.
2. Merkez. Eğrileri $e^{tA}\mathbf{x}_0$, orijin etrafında çemberlerdir ve her biri $2\pi$ periyoduyla kapalıdır. Kaynağın, çukurun ve eyerin eğrileri ise, orijindeki sabit eğri dışında, zamanın bir yönünde sonsuza kaçar.
3. $(0, \infty)$ üzerinde $y = \log x$ alın. O zaman $dy(x \, d/dx) = (1/x) \cdot x = 1$ olur, yani orada $x \, d/dx = d/dy$ ve $\log x$, $1$ yakınında ve bütün $(0, \infty)$ üzerinde bir akış kutusu haritasıdır.
:::

## Alıştırmalar

::: solution exr:vff-saddle
$x' = x$, $y' = -y$ sistemi $\mathbb{R}$ üzerinde $\gamma(t) = (x_0 e^t, \ y_0 e^{-t})$ ve $\theta_t(x, y) = (e^t x, \ e^{-t} y)$ verir. $e^s e^t = e^{s + t}$ olduğundan $\theta_s \circ \theta_t = \theta_{s + t}$ olur. $x(t) y(t) = x_0 y_0$ çarpımı sabittir, bu yüzden $x_0 y_0 = c \ne 0$ olan bir eğri $xy = c$ hiperbolünün bir kolu boyunca ilerler. $c = 0$ olduğunda eğri bir eksen üzerindedir. Böyle beş eğri vardır: orijindeki sabit eğri ve dört açık yarı eksen. $x$ ekseninin iki yarı ekseni orijinden uzaklaşır, $y$ ekseninin ikisi orijine girer. Her eğri $\mathbb{R}$ üzerinde tanımlı olduğundan alan tamdır. Bu, @fig:vff-singular-points içindeki eyerdir.
:::

::: solution exr:vff-circle-sine
1. $\partial_\theta$, $(x, y) = (\cos\theta, \sin\theta)$ noktasında $(-y, x)$ vektörüdür, bu yüzden $X = y \, (-y, x) = (-y^2, xy)$ olur. Sıfırları $y = \sin\theta = 0$ olan noktalardır, yani $(1, 0)$ ve $(-1, 0)$.
2. Açı haritasında denklem $\theta' = \sin\theta$ olur. $\sin\theta = 2\sin(\theta/2)\cos(\theta/2)$ ile,
$$ \frac{d}{dt} \tan\frac{\theta}{2} = \frac{\theta'}{2\cos^2(\theta/2)} = \frac{\sin(\theta/2)}{\cos(\theta/2)} = \tan\frac{\theta}{2} . $$
Böylece $\tan(\theta/2) = e^t \tan(\theta_0/2)$ olur ve $\theta(t) = 2\arctan\big( e^t \tan(\theta_0/2) \big)$ her $t$ için $(0, \pi)$ içinde kalır.
3. $t \to \infty$ iken $\tan(\theta/2) \to \infty$ ve $\theta \to \pi$ olur, yani eğri $(-1, 0)$'a yakınsar. $t \to -\infty$ iken $(1, 0)$'a yakınsar. Alt yarım çember de aynı biçimde davranır, $\theta \to -\pi$ ve $\theta \to 0$ olur. Yani iki açık yarım çember de $(1, 0)$'dan $(-1, 0)$'a akar. Alan, @thm:vff-compact-complete gereğince tamdır ve formül $\mathbb{R}$ tanım aralığını doğrudan gösterir.
:::

::: solution exr:vff-plane-brackets
1. İki alan da doğrusaldır: $X = A\mathbf{x}$ ve $Y = \mathbf{x}$, burada $A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$. @eq:vff-bracket-coordinates gereğince $[X, Y] = DY \, X - DX \, Y = A\mathbf{x} - A\mathbf{x} = 0$. @thm:vff-commuting-flows gereğince akışlar değişmelidir: bir dönme, $\mathbf{x} \mapsto e^s \mathbf{x}$ ölçeklemesiyle değişmelidir.
2. $[\partial/\partial x, x^2 \, \partial/\partial y]$ için yalnızca $X^1 \, \partial Y^2/\partial x = 2x$ kalır, yani parantez $2x \, \partial/\partial y$ olur. $X = (x, 0)$ ve $Y = (0, x^2)$ için ikinci bileşen $X^1 \, \partial Y^2/\partial x = 2x^2$, birinci bileşen $-Y^2 \, \partial X^1/\partial y = 0$ olur. Yani $[x \, \partial/\partial x, \ x^2 \, \partial/\partial y] = 2x^2 \, \partial/\partial y$.
:::

::: solution exr:vff-linear-pushforward
$A$'nın her noktadaki diferansiyeli $A$'dır. @eq:vff-pushforward gereğince $(A_*X)_{\mathbf{q}} = A \, X(A^{-1}\mathbf{q}) = ABA^{-1}\mathbf{q}$ olur. $A = \operatorname{diag}(2, 1)$ ve $B$ dönme matrisi için,
$$ ABA^{-1} = \begin{pmatrix} 0 & -2 \\ \frac12 & 0 \end{pmatrix} , \qquad A_*X = -2y \, \frac{\partial}{\partial x} + \frac{x}{2} \, \frac{\partial}{\partial y} . $$
@prop:vff-related-flows gereğince $A_*X$ eğrileri, $x^2 + y^2 = r^2$ çemberlerinin $A$ altındaki görüntüleridir, yani $x^2 + 4y^2 = 4r^2$ elipsleridir. Kontrol olarak, $A_*X$ alanının $x^2 + 4y^2$ üzerindeki etkisi $2x(-2y) + 8y(x/2) = 0$ verir.
:::

::: solution exr:vff-stereographic-coordinate
1. $\mathbf{u} \ne \mathbf{0}$ olan çakışma bölgesinde $s = \lVert \mathbf{u} \rVert^2$ ve $\mathbf{w} = \mathbf{u}/s$ yazın. Bölüm 2'deki taban değişimi formülü gereğince,
$$ \frac{\partial}{\partial u^1} = \frac{\partial w^1}{\partial u^1} \frac{\partial}{\partial w^1} + \frac{\partial w^2}{\partial u^1} \frac{\partial}{\partial w^2} , \qquad \frac{\partial w^1}{\partial u^1} = \frac{(u^2)^2 - (u^1)^2}{s^2} , \quad \frac{\partial w^2}{\partial u^1} = \frac{-2u^1 u^2}{s^2} . $$
Geçiş dönüşümünün tersi $\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert^2$ olduğundan $u^i/s = w^i$ ve $u^i u^j/s^2 = w^i w^j$ olur. Bu, formülü verir.
2. Sağ taraf $\mathbf{w}$'nin bir polinomudur, bu yüzden $\varphi_S$'nin bütün tanım kümesi $S^2 \setminus \{S\}$ üzerinde pürüzsüz bir alandır ve $\mathbf{w} = \mathbf{0}$ noktasında, yani kuzey kutbunda, değeri $0$'dır. Çakışma bölgesinde $S^2 \setminus \{N\}$ üzerinde pürüzsüz olan $\partial/\partial u^1$ ile uyuşur. Böylece ikisi birlikte $S^2$ üzerinde pürüzsüz bir alan oluşturur. Bir koordinat alanı olduğu $S^2 \setminus \{N\}$ üzerinde sıfırı yoktur, yani tek sıfırı kuzey kutbudur. $w = w^1 + iw^2$ karmaşık sayısında alan $-w^2$ olur. Bir sıfırı vardır; G3 en az bir sıfır olması gerektiğini söyler, bkz. @sec:vff-link-g3.
:::

::: solution exr:vff-bracket-derivation
$Y$ için, sonra $X$ için çarpım kuralıyla,
$$ X\big( Y(fg) \big) = X(f \, Yg + g \, Yf) = (Xf)(Yg) + f \, X(Yg) + (Xg)(Yf) + g \, X(Yf) . $$
$X$ ile $Y$'nin yerini değiştirin ve farkı alın. $(Xf)(Yg) + (Xg)(Yf)$ terimleri ikisinde de bulunur ve sadeleşir, geriye $f \, [X, Y]g + g \, [X, Y]f$ kalır. Örnek için $\mathbb{R}$ üzerinde $X = Y = d/dx$ ve $f = g = x$ alın, nokta $0$ olsun. O zaman $X(Y(x^2)) = 2$ olur, oysa $f(0) \, X(Yg)(0) + g(0) \, X(Yf)(0) = 0$. Yani $X \circ Y$ bir türetme değildir: ikinci türevler yüzünden çarpım kuralı sağlanmaz.
:::

::: solution exr:vff-s3-frame
1. $X_i = A_i \mathbf{x}$ yazın. Her $A_i$ matrisi çarpık simetrik ve ortogonaldir ve çarparak kontrol edebileceğiniz gibi $A_1 A_2 = A_3$, $A_2 A_3 = A_1$, $A_3 A_1 = A_2$ olur. Çarpık simetrik bir $A$ için $\mathbf{x} \cdot A\mathbf{x} = 0$ olduğundan her $X_i$, $S^3$'e teğettir ve @prop:vff-restriction gereğince $S^3$ üzerinde pürüzsüzdür. $A_i$ ortogonal olduğundan $\lVert X_i \rVert = \lVert \mathbf{x} \rVert = 1$ olur. $i \ne j$ için $A_i\mathbf{x} \cdot A_j\mathbf{x} = -\mathbf{x} \cdot A_i A_j \mathbf{x}$ ve $A_i A_j = \pm A_k$ çarpık simetrik olduğundan bu $0$'dır. $3$ boyutlu $T_pS^3$ uzayında üç ortonormal vektör bir tabandır.
2. $D(B\mathbf{x}) = B$ ve $D(A\mathbf{x}) = A$ olduğundan @eq:vff-bracket-coordinates, $B A\mathbf{x} - A B\mathbf{x}$ verir.
3. $A_1 A_2 = A_3$ eşitliğinin devriği $A_2 A_1 = -A_3$ olur. Böylece $[X_1, X_2] = (A_2 A_1 - A_1 A_2)\mathbf{x} = -2A_3\mathbf{x} = -2X_3$. Aynı biçimde $[X_2, X_3] = -2X_1$ ve $[X_3, X_1] = -2X_2$. $-1$ çarpanı farkıyla bunlar $i$, $j$, $k$ kuaterniyonlarının $[i, j] = 2k$ kurallarıdır ve Bölüm 12 bunlarla $S^3$ üzerinde sol değişmez alanlar olarak karşılaşır.
:::

::: solution exr:vff-linear-growth
$\gamma \colon J \to \mathbb{R}^n$ maksimal bir integral eğrisi olsun ve $b = \sup J < \infty$ olduğunu varsayın. $0 \le t < b$ için $u(t) = 1 + \lVert \gamma(t) \rVert$ alın. $\gamma(t) = \gamma(0) + \int_0^t X(\gamma(r)) \, dr$ eşitliğinden,
$$ u(t) \le u(0) + C \int_0^t u(r) \, dr = U(t) . $$
O zaman $U' = Cu \le CU$ olur, yani $(e^{-Ct} U)' \le 0$ ve $u(t) \le U(t) \le u(0) e^{Ct} \le u(0) e^{Cb}$. Böylece $\gamma(t)$, $0 \le t < b$ için yarıçapı $u(0)e^{Cb}$ olan kapalı yuvarda kalır ve bu yuvar kompakttır. Bu, @prop:vff-escape ile çelişir. Demek ki $\sup J = \infty$. $-X$ alanı aynı sınıra uyar ve eğrileri $t \mapsto \gamma(-t)$ olduğundan $\inf J = -\infty$ da olur.
:::

::: solution exr:vff-reparametrize
1. $\tau$ pürüzsüzdür ve $\tau' = f \circ \gamma > 0$ olduğundan $J$'yi $0$'ı içeren açık bir $J'$ aralığı üzerine gönderen bir difeomorfizmadır. $\gamma = \beta \circ \tau$ eşitliğinden ve zincir kuralından $\gamma'(s) = \tau'(s) \, \beta'(\tau(s))$ olur. Ayrıca $\gamma'(s) = f(\gamma(s)) \, X(\gamma(s))$. $\tau'(s) = f(\gamma(s))$ ile bölün: $\beta'(\tau(s)) = X(\beta(\tau(s)))$. Böylece $\beta$, $J'$ üzerinde $X$'in bir integral eğrisidir.
2. $f = 1/\sqrt{1 + \lVert X \rVert^2}$ fonksiyonu pürüzsüz ve pozitiftir ve $\lVert fX \rVert < 1$ olur. Bu yüzden @exr:vff-linear-growth, $C = 1$ ile uygulanır ve $fX$ tamdır.
:::

::: solution exr:vff-cube
$Y = g \, d/dy$ alanının $d/dx$ ile $F$-ilişkili olduğunu varsayın. O zaman her $x$ için $g(x^3) = F'(x) = 3x^2$ olur, yani $g(y) = 3y^{2/3}$ bulunur, burada $y^{1/3}$ gerçek küpköktür. Bu durumda $h \to 0$ iken $(g(h) - g(0))/h = 3h^{-1/3}$ sınırsızdır, yani $g$, $0$'da türevlenebilir değildir ve pürüzsüz bir $Y$ yoktur. $x \, d/dx$ için $dF_x(x) = 3x^2 \cdot x = 3F(x)$ olur ve bu, $3y \, d/dy$ alanının $F(x)$'teki değeridir. Akışlar $\theta_t(x) = e^t x$ ve $\psi_t(y) = e^{3t} y$ olur ve $F(\theta_t(x)) = e^{3t} x^3 = \psi_t(F(x))$ sağlanır.
:::

::: solution exr:vff-projective
1. Bir $h$ fonksiyonu için $f(gh')' - g(fh')' = fg'h' + fgh'' - gf'h' - gfh'' = (fg' - gf')h'$ olur. Böylece $[X_0, X_1] = X_0$, $[X_0, X_2] = 2X_1$ ve $[X_1, X_2] = (x \cdot 2x - x^2) \, d/dx = X_2$.
2. $X_0$ akışı $x + t$, $X_1$ akışı $e^t x$ olur, ikisi de $\mathbb{R} \times \mathbb{R}$ üzerindedir. $X_2$ için $x' = x^2$ denklemi şunu verir:
$$ \theta_t(x) = \frac{x}{1 - tx} , \qquad \mathcal{D} = \{ (t, x) : tx < 1 \} . $$
Üçü de $(ax + b)/(cx + d)$ biçimindedir: matrisler $\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$, $\begin{pmatrix} e^t & 0 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ -t & 1 \end{pmatrix}$'dir.
3. $X_0$ ve $X_1$ tamdır. $X_2$ tam değildir: $x > 0$ noktasından geçen eğri yalnızca $t < 1/x$ için tanımlıdır, @fig:vff-escape içindeki gibi. Üç alan $3$ boyutlu bir Lie cebirini gerer. Sonsuza kaçışın bir nokta olduğu $\mathbb{R}P^1$ projektif doğrusu üzerinde üç akış da tamdır.
:::

::: solution exr:vff-stereographic-x
1. Küre üzerinde $u = x/(1 - z)$ ve $v = y/(1 - z)$ olur. $L_x$ boyunca $x$, $y$, $z$ türevleri $0$, $-z$, $y$ olduğundan,
$$ L_x u = \frac{xy}{(1 - z)^2} = uv , \qquad L_x v = \frac{-z(1 - z) + y^2}{(1 - z)^2} . $$
$s = u^2 + v^2$ ile $1 - z = 2/(1 + s)$, $z = (s - 1)/(s + 1)$ ve $y = 2v/(1 + s)$ olur ve ikincisi $\big( -2(s - 1) + 4v^2 \big)/4 = \frac12(1 - u^2 + v^2)$ olur. @eq:vff-pushforward gereğince bunlar $(\varphi_N)_* L_x$ alanının bileşenleridir. Bir sıfır için $uv = 0$ ve $1 - u^2 + v^2 = 0$ gerekir. $u = 0$ ise ikincisi $1 + v^2 \ne 0$ olur, bu yüzden $v = 0$ ve $u = \pm 1$: sıfırlar $(\pm 1, 0)$ noktalarıdır, yani $(\pm 1, 0, 0)$ noktalarının görüntüleridir.
2. $L_x$ akışı $x$ ekseni etrafında dönmedir, bu yüzden her eğri bir $x = c$ düzlemi üzerinde yatar. @prop:vff-related-flows içindeki 2. madde gereğince $\varphi_N$ bu eğrileri ileri itmenin eğrilerine taşır. Küre üzerinde $x = 2u/(1 + s)$ olur. $c = 0$ için koşul $u = 0$'dır. $c \ne 0$ için koşul $u^2 + v^2 - 2u/c + 1 = 0$, yani $(u - 1/c)^2 + v^2 = 1/c^2 - 1$ olur. $0 < |c| < 1$ için bu, merkezi $(1/c, 0)$ olan bir çemberdir ve $c = \pm 1$ için $(\pm 1, 0)$ sıfırıdır.
3. $g = u^2 + v^2 - 2u/c + 1$ olsun. Alanın $g$ üzerindeki etkisi $uv(2u - 2/c) + (1 - u^2 + v^2)v = v(u^2 + v^2 - 2u/c + 1) = vg$ verir ve bu, $g = 0$ çemberi üzerinde $0$'dır.
:::

::: solution exr:vff-kronecker-period
1. @eq:smf-torus içindeki $\mathbf{x}$ dönüşümü, $\mathbf{x}(u, v) = \mathbf{x}(u', v')$ eşitliğini ancak ve ancak $u - u'$ ve $v - v'$ ikisi de $2\pi\mathbb{Z}$ içindeyse sağlar. Yani $\gamma(t + T) = \gamma(t)$ ancak ve ancak $T = 2\pi k$ ve $\alpha T = 2\pi m$ olacak biçimde $k$ ve $m$ tam sayıları varsa geçerlidir. İkinci koşul $ka/b$ sayısının tam sayı olduğunu söyler, yani $b$, $ka$'yı böler ve $a$ ile $b$'nin ortak böleni olmadığından $b$, $k$'yi böler. $T > 0$ olan en küçük değer $2\pi b$'dir. Bu sürede $u$ açısı $2\pi b$, $v$ açısı $2\pi a$ kadar artar, yani eğri $u$ yönünde $b$ kez, $v$ yönünde $|a|$ kez dolanır.
2. $T \ne 0$ olan bir periyot, $k \ne 0$ ile $T = 2\pi k$ ve $\alpha T = 2\pi m$ verirdi. O zaman $\alpha = m/k$ rasyonel olurdu.
:::

::: solution exr:vff-rotation-derivative
Burada $\theta_t = R_t$ doğrusaldır, bu yüzden $d(\theta_{-t}) = R_{-t}$ olur. @eq:vff-lie-derivative içindeki vektör,
$$ R_{-t} \big( \mathbf{e}_1 \times R_t p \big) = R_{-t}\mathbf{e}_1 \times R_{-t} R_t p = (R_{-t}\mathbf{e}_1) \times p . $$
$R_{-t}\mathbf{e}_1 = (\cos t, -\sin t, 0)$ olduğundan bunun $t = 0$'daki türevi $-\mathbf{e}_2$ olur ve vektörün türevi $-\mathbf{e}_2 \times p = -L_y(p)$ olur. @eq:vff-rotation-brackets, $[L_z, L_x] = -L_y$ verir, aynı alan.
:::

::: solution exr:vff-commuting-local
Plan: $d\theta_t$ diferansiyelinin $p$ yakınında $Y$'yi $Y$'ye taşıdığını göstermek, böylece $\theta_t$'nin $\psi$-eğrilerini $\psi$-eğrilerine taşıdığını görmek, sonra bütün dönüşümler tanımlı olacak biçimde $U$ ve $\varepsilon$ seçmek.

$M$ yerine $[X, Y] = 0$ olan açık $W$ kümesini alın. Eğriler $W$ içinde kaldığı sürece, $W$'ye kısıtlanan alanların akışları $\theta$ ve $\psi$ ile uyuşur. Kompakt bir komşuluğa uygulanan @lem:vff-uniform-time ve @thm:vff-fundamental-flows içindeki akış tanım kümelerinin açıklığı sayesinde, bir $\varepsilon > 0$ ve $p \in U$ olan $U \subseteq U' \subseteq W$ açık kümeleri vardır ve üç özellik sağlanır. Birincisi, $|s| < \varepsilon$ için $\psi_s(U) \subseteq U'$. İkincisi, $q \in U'$ ve $|t| < \varepsilon$ için $\theta_t(q)$ tanımlıdır. Üçüncüsü, $q \in U$ ve $|s|, |t| < \varepsilon$ için $\psi_s(\theta_t(q))$ tanımlıdır.

Adım 1. $q \in U'$ ve $|t| < \varepsilon$ için $d(\theta_t)_q(Y_q) = Y_{\theta_t(q)}$ olur. $0$ ile $t$ arasındaki $r$ için $V(r) = d(\theta_{-r})_{\theta_r(q)}\big( Y_{\theta_r(q)} \big)$ alın. @thm:vff-commuting-flows ispatındaki hesap yalnızca $r \mapsto \theta_r(q)$ eğrisini kullanır ve $V' = 0$ verir. Böylece $V(t) = V(0) = Y_q$ olur ve $d\theta_t$ buna uygulanınca iddia elde edilir.

Adım 2. $q \in U$ ve $|t| < \varepsilon$ sabitleyin ve $|s| < \varepsilon$ için $\sigma(s) = \theta_t(\psi_s(q))$ alın. $\psi_s(q) \in U'$ noktasında Adım 1 ile $\sigma'(s) = d\theta_t\big( Y_{\psi_s(q)} \big) = Y_{\sigma(s)}$ olur. Yani $\sigma$, $Y$'nin $\theta_t(q)$ noktasından başlayan bir integral eğrisidir. @thm:vff-integral-curves içindeki teklik gereğince $\sigma(s) = \psi_s(\theta_t(q))$ olur.
:::

::: solution exr:vff-two-parameter
@thm:vff-fundamental-flows gereğince $\hat{c}$, $(0, 0)$ yakınında pürüzsüzdür, bu yüzden Taylor teoremi şunu verir:
$$ \hat{c}(s, t) = \hat{p} + \sum_{1 \le k + l \le 2} \frac{s^k t^l}{k! \, l!} \, \partial_s^k \partial_t^l \hat{c}(0, 0) + O\big( (|s| + |t|)^3 \big) . $$
Her $s$ için $c(s, 0) = \psi_{-s}\psi_s(p) = p$ olduğundan her $\partial_s^k \hat{c}(0, 0)$ türevi $0$'dır ve $c(0, t) = \theta_{-t}\theta_t(p) = p$ olduğundan her $\partial_t^l \hat{c}(0, 0)$ türevi de $0$'dır. Yalnızca $st \, \partial_s \partial_t \hat{c}(0, 0)$ terimi kalır. $s = t$ koyun: $\hat{c}(t, t) = \hat{p} + t^2 \, \partial_s \partial_t \hat{c}(0, 0) + O(t^3)$ olur. @eq:vff-gap gereğince $t^2$'nin katsayısı $[X, Y]^\wedge(\hat{p})$'dir, yani $\partial_s \partial_t \hat{c}(0, 0) = [X, Y]^\wedge(\hat{p})$.
:::

::: solution exr:vff-linear-part
1. İki haritada $X_q$ vektörünün bileşenleri $\hat{X}(\mathbf{x})$ ve $\tilde{X}(\tau(\mathbf{x}))$'dir, burada $\mathbf{x}$, $q$'nun birinci haritadaki koordinatıdır. Bölüm 2'deki taban değişimi formülü gereğince bileşenler $D\tau(\mathbf{x})$ Jacobi matrisiyle değişir.
2. Madde 1'deki eşitliğin $\hat{p}$ noktasındaki türevini çarpım kuralıyla alın:
$$ D\tilde{X}(\tau(\hat{p})) \, D\tau(\hat{p}) = D^2\tau(\hat{p})\big( \hat{X}(\hat{p}), \cdot \big) + D\tau(\hat{p}) \, D\hat{X}(\hat{p}) . $$
İlk terim $\hat{X}(\hat{p}) = \mathbf{0}$ içerir, bu yüzden kaybolur ve sağdan $D\tau(\hat{p})^{-1}$ ile çarpmak formülü verir. $X_p \ne 0$ olduğunda $\tau$'nun ikinci türevleri formülde kalır.
3. Burada $\tau(x) = e^x$ ve $\tilde{X}(e^x) = e^x$ olur, yani $\tilde{X}(y) = y$ ve $X = y \, d/dy$. O zaman her noktada $D\hat{X} = 0$ olur, ama $D\tilde{X} = 1$. 2. maddenin formülü $0$ verirdi, yani geçersizdir; $X$'in sıfırı olmadığı için böyle olması gerekir.
:::

::: solution exr:vff-lie
Lie, sonsuz küçük bir dönüşümü $Xf = \xi_1(x) \, \partial f/\partial x_1 + \dots + \xi_n(x) \, \partial f/\partial x_n$ biçiminde birinci mertebeden bir operatör olarak yazar [@lie1888]. Bizim sözlerimizle bu, bileşenleri $\xi_i$ olan ve $f$ fonksiyonuna @prop:vff-derivation içindeki gibi etki eden bir $X$ vektör alanıdır. Dönüşümlerin tek parametreli grubu, $dx_i/dt = \xi_i(x)$ sistemini integre ederek elde edilir ve @prop:vff-one-parameter içindeki gibi $X$'in akışıdır. Tersine, grubun $t = 0$'daki türevi $Xf$'i geri verir. Bu tür iki operatör için $X(Yf) - Y(Xf)$ ifadesini kurar ve bunu yuvarlak parantezle yazar. $f$'nin ikinci türevleri @def:vff-lie-bracket içindeki gibi sadeleşir, bu yüzden sonuç yine birinci mertebeden bir operatördür. Ana koşulu şunu söyler: $r$ bağımsız sonsuz küçük dönüşüm $X_1 f, \dots, X_r f$ bir $r$ parametreli grubu ancak ve ancak, aralarından herhangi ikisinin parantezi sabit katsayılı bir $\sum_s c_{iks} X_s f$ bileşimi ise üretir. $c_{iks}$ sabitleri Lie cebirinin yapı sabitleridir ve @prop:vff-rotation-brackets içindeki dönme alanları $r = 3$ olan örnektir.
:::

::: solution exr:vff-jacobi
Jacobi, birinci mertebeden bir kısmi diferansiyel denklemi ve bu tür denklemlerin bir sistemini, çözümler boyunca sabit kalan yeterince fonksiyon bularak integre etmek ister [@jacobi1862]. $A(f) = \sum_i a_i \, \partial f/\partial x_i$ ve $B(f) = \sum_i b_i \, \partial f/\partial x_i$ gibi iki doğrusal birinci mertebeden operatör için $A(B(f)) - B(A(f))$ ifadesini kurar. Her $a_i b_j \, \partial^2 f/\partial x_i \partial x_j$ terimi ikisinde de bulunur ve karışık kısmi türevler eşit olduğundan sadeleşir, bu yüzden bileşim yine doğrusal birinci mertebeden bir operatördür. Bu, @eq:vff-bracket-coordinates denklemidir. Sonra $x_i$ ve $p_i$ değişkenlerinin iki fonksiyonunun $(f, g)$ Poisson parantezine geçer. Kısım 26'da, $((f, g), h)$ biçimindeki ve devirli sırayla alınan üç parantezin toplamının $0$ olduğunu ispatlar. Bu, $g$ fonksiyonlarının tanımladığı $f \mapsto (g, f)$ operatörleri için @eq:vff-jacobi denklemidir. İki ilk integralin parantezinin yine bir ilk integral olduğunu gösterir.
:::

::: solution exr:vff-compute
1. `TestOrder` testi bunu çalıştırır. $n = 10$, $20$ ve $40$ için hatalar yaklaşık $2.666 \times 10^{-5}$, $1.667 \times 10^{-6}$ ve $1.042 \times 10^{-7}$'dir. Her ikiye katlama hatayı $16.00 = 2^4$'e böler. Yani yöntemin hatası $h = t/n$ adımında $O(h^4)$'tür ve yöntemin mertebesi $4$'tür.
2. $\lVert \text{fark} \rVert / t^2$ değerleri yaklaşık $0.6712$, $0.6292$, $0.6067$, $0.5950$, $0.5891$ ve $0.5861$'dir. @eq:vff-rotation-brackets gereğince $[L_x, L_y] = -L_z$ olduğundan bu değerler $\lVert L_z(\mathbf{q}) \rVert = \sqrt{0.34} \approx 0.583095$ sayısına yakınsar. Bu sayıdan farklar yaklaşık $0.088$, $0.046$, $0.024$, $0.012$, $0.006$ ve $0.003$'tür, yani $t$ ile birlikte yarıya iner; bu, $t^2$'ye bölündükten sonra @eq:vff-gap içindeki $O(t^3)$ terimidir. Farkın $t^2$'ye bölünmesiyle elde edilen vektör $-L_z(\mathbf{q}) = (y, -x, 0) = (-0.5, -0.3, 0)$ vektörüne yakınsar; $t = 0.00625$ için değeri $(-0.5022, -0.3022, -0.0006)$'dır.
:::

::: solution exr:vff-lean
Mathlib'deki `VectorField.lieBracket_swap` lemması, her normlu uzay için bu önermedir.

```lean
example (V W : ℝ × ℝ → ℝ × ℝ) (x : ℝ × ℝ) :
    VectorField.lieBracket ℝ V W x = - VectorField.lieBracket ℝ W V x :=
  VectorField.lieBracket_swap
```

İspatı tanımı açar: iki taraf $DW \, V - DV \, W$ ve $-(DV \, W - DW \, V)$ olur ve eşittir. Bir manifold üzerindeki alanların parantezi, haritalar aracılığıyla tanımlanan `VectorField.mlieBracket` ile verilir ve `VectorField.mlieBracket_swap` orada aynı kuraldır.
:::
