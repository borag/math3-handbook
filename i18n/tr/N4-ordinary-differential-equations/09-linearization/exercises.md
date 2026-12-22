---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/09-linearization/exercises.md
source_hash: "eac89a3a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lzn-jacobians {level=1}
Her sistemin bütün denge noktalarını, her birindeki Jacobi matrisini ve doğrusallaştırmanın türünü bulun (@thm:lsys-classification).

1. $x' = y$, $y' = x - x^3$.
2. $x' = x(2 - x - y)$, $y' = y(x - 1)$.
3. $x' = y - x^2$, $y' = x - y$.
:::

::: exercise exr:lzn-damped-pendulum {level=1}
$c \ge 0$ için @eq:lzn-pendulum sarkacında, her $(k\pi, 0)$, $k \in \mathbb{Z}$ denge noktasındaki doğrusallaştırmayı ve bunun $c = 0$, $0 < c < 2$, $c = 2$ ve $c > 2$ için türünü bulun. Denge noktalarından hangileri hiperboliktir?
:::

::: exercise exr:lzn-hyperbolic {level=1}
Orijin hiperbolik bir denge noktası mıdır? Öyleyse @thm:lzn-hartman-grobman bu nokta hakkında ne söyler?

1. $x' = -x + y^2$, $y' = -2y + x^2$.
2. $x' = y$, $y' = -x^3 - y$.
3. $x' = x(1 - y)$, $y' = y(x - 1)$; orijin yerine $(1, 1)$ denge noktasında.
4. $x' = \sin(x + y)$, $y' = e^x - 1$.
:::

::: exercise exr:lzn-lotka-volterra {level=1}
$a$, $b$, $c$, $d$ pozitif sabitler olmak üzere Lotka ve Volterra'nın avcı-av sistemi $x' = x(a - b y)$, $y' = y(-c + d x)$ biçimindedir.

1. Kapalı kadrandaki iki denge noktasını ve bunların doğrusallaştırmalarını bulun.
2. Kadranın içindeki denge noktasının hiperbolik olmadığını gösterin.
3. $H(x, y) = d x - c \ln x + b y - a \ln y$ fonksiyonunun açık kadranda çözümler boyunca sabit olduğunu gösterin. Bölüm 11, oradaki yörüngelerin kapalı eğriler olduğunu göstermek için $H$'yi kullanır.
:::

::: exercise exr:lzn-competition-rates {level=2}
İki tür, $a, b > 0$ ve $ab \ne 1$ olmak üzere $x' = x(1 - x - a y)$, $y' = y(1 - b x - y)$ denklemlerine göre rekabet ediyor.

1. Eksenler üzerindeki denge noktalarını ve türlerini bulun.
2. Kadranın içinde bir $(x^*, y^*)$ denge noktasının ancak ve ancak $1 - a$ ve $1 - b$ sayıları $1 - ab$ ile aynı işaretliyse var olduğunu gösterin ve bu noktayı bulun.
3. Bu noktadaki Jacobi matrisinin izinin $-(x^* + y^*)$, determinantının $x^* y^* (1 - ab)$ olduğunu gösterin.
4. Bu noktayı $a = b = \frac12$ ve $a = b = 2$ için sınıflandırın. Hangi durumda iki tür birlikte yaşayabilir?
:::

::: exercise exr:lzn-sir-threshold {level=2}
$\rho = \gamma / \beta$ olmak üzere @eq:lzn-sir SIR modelini ve $S_0, I_0 > 0$ olan $(S_0, I_0)$ başlangıcını ele alın.

1. $S_0 > \rho$ ise $I$'nın en büyük değerinin $I_{\max} = I_0 + S_0 - \rho \ln S_0 - \rho + \rho \ln \rho$ olduğunu gösterin.
2. $I(t) \to 0$ olduğunu ve $S(t)$'nin, $S_\infty - \rho \ln S_\infty = I_0 + S_0 - \rho \ln S_0$ denklemini çözen $S_\infty > 0$ limitine yakınsadığını gösterin.
3. $\beta = 0.5$, $\gamma = 0.2$, $S_0 = 0.99$ ve $I_0 = 0.01$ için $I_{\max}$ değerini ve Newton yöntemiyle $S_\infty$ değerini hesaplayın.
:::

::: exercise exr:lzn-stable-manifold {level=2}
$x' = x$, $y' = -y + x^2$ sistemini ele alın.

1. Sistemi $(x(0), y(0)) = (x_0, y_0)$ başlangıcıyla çözün.
2. Orijinin kararlı ve kararsız kümesini bulun ve bunların özvektör doğrularına teğet olduğunu kontrol edin.
3. Sistem ile doğrusallaştırması arasında $\mathbf{h}(x, y) = (x, y + c x^2)$ biçiminde bir eşleniklik bulun.
:::

::: exercise exr:lzn-hopf-polar {level=2}
1. $\mu > 0$ için $r' = \mu r - r^3$, $r(0) = r_0 > 0$ denklemini çözün. İpucu: $w = r^{-2}$ bir doğrusal denklemi çözer. $r(t) \to \sqrt\mu$ olduğunu gösterin.
2. $\mu < 0$ için subkritik $r' = \mu r + r^3$, $\theta' = 1$ sisteminde periyodik yörüngeyi bulun. Yörüngenin içinden başlayan çözümlerin $\mathbf{0}$'a yakınsadığını, dışından başlayanların ise sınırsız olduğunu gösterin.
3. Subkritik sistemde $\mu > 0$ için ne olur?
:::

::: exercise exr:lzn-saddle-node {level=2}
@eq:lzn-saddle-node denklemini $r = 0$ için, yani $x' = -x^2$, $y' = -y$ sistemini ele alın.

1. Sistemi çözün.
2. $\mathbf{0}$'ın kararlı kümesini bulun ve $\mathbf{0}$'a istenildiği kadar yakın bir yerden başlayan bazı çözümlerin sınırsız olduğunu gösterin.
3. Faz portresini çizin ve $r < 0$ ile $r > 0$ için faz portreleriyle karşılaştırın.
:::

::: exercise exr:lzn-flow-derivative {level=2}
@eq:lzn-quadratic-saddle için, çözüm formülünden yararlanarak her $\boldsymbol{\xi} = (x_0, y_0)$ noktasında $D\varphi_t(\boldsymbol{\xi})$ türevini hesaplayın. $\boldsymbol{\xi} = \mathbf{0}$ noktasında bunun $e^{tA}$ olduğunu, $\boldsymbol{\xi} = (1, 0)$ noktasında ise $X(0) = I$ başlangıç koşuluyla $X' = D\mathbf{f}(\varphi_t(\boldsymbol{\xi})) X$ varyasyonel denklemini çözdüğünü kontrol edin.
:::

::: exercise exr:lzn-compute {level=2 compute=true}
@alg:lzn-unstable-manifold algoritmasını programlayın ya da `manifold` Go paketini kullanın. Sönümlü Duffing denklemi $x' = y$, $y' = x - x^3 - \delta y$ için $\delta = 0.1$ alın.

1. $\mathbf{0}$ eyer noktasındaki özdeğerleri ve birim özvektörleri bulun.
2. Sağa doğru ayrılan kararsız manifold kolunu hesaplayın. $x$ yönündeki ilk iki dönüm noktasını, ilkinde $H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ değerini ve kolun uç noktasını bulun.
3. Sol taraftan gelen kararlı manifold kolunu, $-\varepsilon \mathbf{v}_s$ noktasından başlayıp geriye doğru zamanda integralini alarak hesaplayın. Kolun $y = 0$ eksenini ilk üç kez kestiği noktaları bulun.
4. Programınızı, sağdaki kararsız kolun $x = \sqrt 2$ değerine ulaştığı $\delta = 0$ durumuyla kontrol edin.
:::

::: exercise exr:lzn-lean {level=2 lean=true}
Sönümsüz sarkaç alanı $\mathbf{f}(x_1, x_2) = (x_2, -\sin x_1)$ biçimindedir. Lean'de `HasFDerivAt` ve `fderiv` kullanarak, bu alanın $(0, 0)$ noktasındaki türevinin $(y_1, y_2) \mapsto (y_2, -y_1)$ doğrusal dönüşümü, yani matrisi $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ olan dönüşüm olduğunu ispatlayın.
:::

::: lean exr:lzn-lean
:::

::: exercise exr:lzn-quadratic-form {level=3}
Gerçek $A$ matrisinin bütün özdeğerlerinin gerçek kısmı negatif olsun.

1. $P = \int_0^\infty e^{t A^\mathsf{T}} e^{tA} \, dt$ integralinin yakınsadığını, $P$'nin simetrik ve pozitif tanımlı olduğunu ve $A^\mathsf{T} P + P A = -I$ olduğunu gösterin.
2. @eq:lzn-remainder içindeki gibi $\mathbf{f}(\mathbf{p} + \mathbf{y}) = A\mathbf{y} + \mathbf{r}(\mathbf{y})$ ve $V(\mathbf{y}) = \mathbf{y}^\mathsf{T} P \mathbf{y}$ olsun. $|\mathbf{y}|$ küçük olan çözümler boyunca $\frac{d}{dt} V(\mathbf{y}(t)) \le -\frac12 |\mathbf{y}(t)|^2$ olduğunu gösterin ve buradan bir $\mu > 0$ hızıyla @thm:lzn-attracting sonucunu çıkarın.
3. $A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$ için $A^\mathsf{T} P + P A = -I$ denklemini çözerek $P$'yi bulun.
:::

::: exercise exr:lzn-unstable-not-stable {level=3}
$\mathbf{p}$ bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$ matrisinin gerçek kısmı pozitif bir özdeğeri bulunsun. Öyle bir $\delta > 0$ olduğunu gösterin ki $\mathbf{p}$'nin her komşuluğu, çözümü $\mathbf{p}$ merkezli $\delta$ yarıçaplı yuvarı terk eden bir nokta içersin. İpucu: $\mathbb{R}^n = E_+ \oplus E_-$ yazın; burada $E_+$ gerçek kısmı pozitif olan özdeğerlere aittir (@thm:jor-decomposition). Her iki parçada uyarlanmış iç çarpımlar kullanın ve $\mathbf{y} = \mathbf{u} + \mathbf{v}$ için $V = |\mathbf{u}|_*^2 - |\mathbf{v}|_*^2$ fonksiyonunu inceleyin.
:::

::: exercise exr:lzn-sinks-conjugate {level=3}
$B = \begin{pmatrix} -1 & -4 \\ 4 & -1 \end{pmatrix}$ olsun ve $R(\theta)$, $\theta$ açısı kadar dönme olsun.

1. $e^{tB} = e^{-t} R(4t)$ olduğunu gösterin.
2. $\mathbf{y} \ne \mathbf{0}$ için $\mathbf{h}(\mathbf{y}) = R(-4 \ln |\mathbf{y}|) \mathbf{y}$ ve $\mathbf{h}(\mathbf{0}) = \mathbf{0}$ ile tanımlanan $\mathbf{h}$ dönüşümünün $\mathbb{R}^2$'nin bir homeomorfizması olduğunu ve $\mathbf{h}(e^{-t}\mathbf{y}) = e^{tB} \mathbf{h}(\mathbf{y})$ sağladığını gösterin. Böylece kararlı düğüm $\mathbf{y}' = -\mathbf{y}$ ile kararlı odak $\mathbf{y}' = B\mathbf{y}$ topolojik eşleniktir.
3. $\mathbf{h}$'nin $\mathbf{0}$ noktasında türevlenebilir olmadığını gösterin.
:::

::: exercise exr:lzn-unstable-manifold {level=3}
$x' = -x + y^2$, $y' = y$ sistemini ele alın.

1. Orijinin kararsız ve kararlı kümesini bulun.
2. Zamanı ters çevirin ve $x$ ile $y$'nin adlarının yerini değiştirin. Yeni sistemin @eq:lzn-planar-saddle biçiminde olduğunu ve kararlı kümesinin, eski sistemin kararsız kümesinin koordinatlarının yeri değiştirilmiş hâli olduğunu gösterin. @prop:lzn-planar-saddle neden doğrudan uygulanamaz ve hangi kesme fonksiyonu onu uygulanabilir yapar?
3. Doğrusallaştırmayla pürüzsüz bir eşleniklik bulun.
:::

::: exercise exr:lzn-hartman-paper {level=4 source=hartman1960}
Hartman'ın makalesi [@hartman1960], bugün Grobman'ın adıyla birlikte onun adını da taşıyan teoremi ispatlar. Makale önce, modülü $1$ olan özdeğeri bulunmayan bir $A$ matrisi ve Lipschitz sabiti küçük bir $\mathbf{F}$ pertürbasyonu için $\mathbb{R}^n$'nin $\mathbf{x} \mapsto A\mathbf{x} + \mathbf{F}(\mathbf{x})$ dönüşümleri üzerine bir lemma ispatlar, sonra diferansiyel denklemlere geçer.

1. Lemmayı okuyun ve $A$ ile $\mathbf{F}$ üzerindeki varsayımlarını listeleyin. $\mathbf{y}' = A\mathbf{y}$ hiperbolik ise $e^{A}$ matrisinin modülü $1$ olan bir özdeğeri olmadığını gösterin.
2. @sec:lzn-stable-manifold kısmındaki gibi bir kesme fonksiyonunun, $\mathbf{x}' = A\mathbf{x} + \mathbf{r}(\mathbf{x})$ sisteminin $1$ zamanlı dönüşümünü lemmanın uygulanabildiği bir dönüşüme nasıl çevirdiğini açıklayın.
3. $\varphi_t$, $\mathbb{R}^n$ üzerinde bir akış olsun ve $\mathbf{h}$, $\mathbf{h} \circ \varphi_1 = e^{A} \circ \mathbf{h}$ sağlayan bir homeomorfizma olsun. $\mathbf{H}(\mathbf{x}) = \int_0^1 e^{-sA} \mathbf{h}(\varphi_s(\mathbf{x})) \, ds$ fonksiyonunun her $t$ için $\mathbf{H} \circ \varphi_t = e^{tA} \circ \mathbf{H}$ sağladığını gösterin. Sınırlı sürekli bir $\mathbf{u}$ ile $I + \mathbf{u}$ biçimindeki eşleniklik tek ise $\mathbf{H} = \mathbf{h}$ olduğunu gösterin.
4. @eq:lzn-quadratic-saddle sisteminin doğrusallaştırmasıyla eşlenikliği pürüzsüzdür, @exr:lzn-sinks-conjugate içindeki eşleniklik ise değildir. İkincisi pürüzsüz bir eşleniklikle değiştirilebilir mi?
:::

::: exercise exr:lzn-kermack-paper {level=4 source=kermack1927}
Kermack ve McKendrick [@kermack1927], duyarlı, enfekte ve çıkarılmış kişilerin sayısı için $x$, $y$ ve $z$ harflerini, enfeksiyon hızı için $\kappa$, çıkarılma hızı için $l$ harfini kullanır.

1. Sabit hızlar durumunda $\frac{dx}{dt}$, $\frac{dy}{dt}$ ve $\frac{dz}{dt}$ için yazdıkları denklemleri bulun ve bunları @eq:lzn-sir ile ilişkilendirin. @ex:lzn-sir içindeki $\rho$ gösteriminde eşik yoğunlukları nedir?
2. Başlangıç yoğunluğu eşiği küçük bir $n$ kadar aşarsa salgının bu yoğunluğu eşiğin yaklaşık aynı miktar altına indirdiğini gösterirler. Bunu, $I_0 \to 0$ ve küçük $n = S_0 - \rho$ için @exr:lzn-sir-threshold içindeki $S_\infty$ denkleminden türetin.
3. 1905-06 Bombay vebasındaki haftalık ölümlere $\frac{dz}{dt} = 890 \operatorname{sech}^2(0.2 t - 3.4)$ eğrisini uydururlar. $t = 0$ anından itibaren öngörülen toplam ölüm sayısını hesaplayın.
:::
