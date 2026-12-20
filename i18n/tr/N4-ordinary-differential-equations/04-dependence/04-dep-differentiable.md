---
title: Türevlenebilir bağımlılık
source: content/N4-ordinary-differential-equations/04-dependence/04-dep-differentiable.md
source_hash: "785a41b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısım, çözümün başlangıç değerine göre türevi için, türevin var olduğu varsayımı altında bir aday buldu. Bu kısım, $D_{\mathbf{x}} \mathbf{f}$ sürekli olduğunda türevin var olduğunu ispatlar. İspat, @lem:dep-near yönteminin ikinci kez kullanılmasıdır: iki çözümü karşılaştırırız, ama bu kez doğrusal yaklaşımla, ve kalanı Grönwall eşitsizliğiyle sınırlarız.

## Teorem

$U \subseteq \mathbb{R} \times \mathbb{R}^n$ açık olsun ve $\mathbf{f}$ ile $D_{\mathbf{x}} \mathbf{f}$ fonksiyonları $U$ üzerinde sürekli olsun. O zaman $\mathbf{f}$, $\mathbf{x}$ değişkenine göre yerel Lipschitz'tir (@prop:exu-c1-lipschitz). $t_0$'ı sabitleyin. $(t_0, \boldsymbol{\xi}) \in U$ olan $\boldsymbol{\xi}$ için $\mathbf{x}(t; \boldsymbol{\xi})$, $\mathbf{x}(t_0; \boldsymbol{\xi}) = \boldsymbol{\xi}$ koşulunu sağlayan maksimal çözüm olsun. $X(t; \boldsymbol{\xi})$ de bu çözüm boyunca @eq:dep-variational varyasyonel denkleminin çözümü olsun. @prop:dep-flow-continuous içindeki gibi, $\mathbf{x}(t; \boldsymbol{\xi})$ çözümünün tanımlı olduğu $(t, \boldsymbol{\xi})$ ikililerinin $\Omega_{t_0}$ kümesi açıktır. $\mathbb{R}^{n \times n}$ üzerinde operatör normunu kullanırız.

::: theorem thm:dep-differentiable (Başlangıç değerine türevlenebilir bağımlılık)
$(t, \boldsymbol{\xi}) \mapsto \mathbf{x}(t; \boldsymbol{\xi})$ dönüşümü $\Omega_{t_0}$ üzerinde $C^1$ sınıfındadır ve
$$ D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi}) = X(t; \boldsymbol{\xi}) . $$ {#eq:dep-derivative}
Özel olarak, alanı $C^1$ sınıfında olan otonom bir sistemin akışı $\Omega$ üzerinde $C^1$ sınıfındadır ve $D\varphi_t(\boldsymbol{\xi})$, $t \mapsto \varphi_t(\boldsymbol{\xi})$ boyunca varyasyonel denklemin çözümüdür.
:::

::: proof
$\boldsymbol{\xi}$'yi sabitleyin ve $\mathbf{x}(t) = \mathbf{x}(t; \boldsymbol{\xi})$, $A(t) = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t))$ ve $X(t) = X(t; \boldsymbol{\xi})$ yazın. $t_1 > t_0$ maksimal aralıkta olsun. $t_1 < t_0$ durumu, daha önceki gibi, zamanı ters çevirmekle elde edilir.

*Adım 1: türev.* @lem:dep-near ispatındaki gibi $r$, $K_r$, $L$ ve $\delta$'yı alın ve $C = e^{L(t_1 - t_0)}$ olsun. $\lVert \mathbf{h} \rVert < \delta$ için $\mathbf{y}(t) = \mathbf{x}(t; \boldsymbol{\xi} + \mathbf{h})$ çözümü $[t_0, t_1]$ üzerinde vardır ve $\lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le C \lVert \mathbf{h} \rVert$ sağlanır. $D_{\mathbf{x}} \mathbf{f}$ dönüşümü kompakt $K_r$ kümesi üzerinde süreklidir. Bu yüzden orada bir $M > 0$ ile sınırlıdır ve orada düzgün süreklidir (@thm:uniform-continuity-rn). $\eta > 0$ olsun ve $\lVert \mathbf{u} - \mathbf{x}(t) \rVert < \rho$ olduğunda $\lVert D_{\mathbf{x}} \mathbf{f}(t, \mathbf{u}) - D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t)) \rVert \le \eta$ olacak biçimde $\rho \in (0, r]$ seçin.

$\lVert \mathbf{h} \rVert < \min(\delta, \rho / C)$ olsun ve şu fonksiyonu tanımlayalım:
$$ \mathbf{r}(t) = \mathbf{y}(t) - \mathbf{x}(t) - X(t) \mathbf{h} . $$
O zaman $\mathbf{r}(t_0) = \boldsymbol{\xi} + \mathbf{h} - \boldsymbol{\xi} - \mathbf{h} = \mathbf{0}$ olur ve şu eşitlik sağlanır:
$$ \mathbf{r}' = \mathbf{f}(t, \mathbf{y}) - \mathbf{f}(t, \mathbf{x}) - A(t) X(t) \mathbf{h} = \big[ \mathbf{f}(t, \mathbf{y}) - \mathbf{f}(t, \mathbf{x}) - A(t)(\mathbf{y} - \mathbf{x}) \big] + A(t) \mathbf{r} . $$
Sabit $t$ için, $B(\mathbf{x}(t), \rho)$ yuvarı üzerindeki $\mathbf{g}(\mathbf{u}) = \mathbf{f}(t, \mathbf{u}) - A(t) \mathbf{u}$ dönüşümünün türevi $D_{\mathbf{x}} \mathbf{f}(t, \mathbf{u}) - D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}(t))$'dir ve normu en çok $\eta$'dır. Yuvar dışbükeydir ve $\mathbf{x}(t)$ ile $\mathbf{y}(t)$'yi içerir. Bu yüzden @cor:chain-convex-lipschitz gereğince köşeli parantezin normu en çok $\eta \lVert \mathbf{y}(t) - \mathbf{x}(t) \rVert \le \eta C \lVert \mathbf{h} \rVert$ olur. $t_0$'dan itibaren integral alın:
$$ \lVert \mathbf{r}(t) \rVert \le \int_{t_0}^t \big( M \lVert \mathbf{r}(s) \rVert + \eta C \lVert \mathbf{h} \rVert \big) \, ds . $$
@cor:dep-gronwall-affine sonucu, $0$, $M$ ve $\eta C \lVert \mathbf{h} \rVert$ sabitleriyle şu eşitsizliği verir:
$$ \lVert \mathbf{r}(t) \rVert \le \frac{\eta C}{M} \big( e^{M(t_1 - t_0)} - 1 \big) \lVert \mathbf{h} \rVert \qquad (t_0 \le t \le t_1) . $$
$\lVert \mathbf{h} \rVert$'ın önündeki çarpan, $\eta$ seçimiyle istediğimiz kadar küçük yapılabilir. Bu yüzden $\mathbf{h} \to \mathbf{0}$ iken $\mathbf{r}(t) / \lVert \mathbf{h} \rVert \to \mathbf{0}$ olur ve bu, $t \in [t_0, t_1]$ için düzgündür. Bu, @eq:dep-derivative eşitliğidir.

*Adım 2: türevin sürekliliği.* $\boldsymbol{\eta}_k \to \boldsymbol{\xi}$ olsun ve $\mathbf{x}_k$, $A_k$ ile $X_k$, $\boldsymbol{\eta}_k$'ye ait olsun. @lem:dep-near gereğince $[t_0, t_1]$ üzerinde düzgün olarak $\mathbf{x}_k \to \mathbf{x}$ olur ve büyük $k$ için $\mathbf{x}_k$'nin grafiği $K_r$ içinde kalır. $D_{\mathbf{x}} \mathbf{f}$ dönüşümünün $K_r$ üzerindeki düzgün sürekliliği gereğince $\varepsilon_k = \max_{[t_0, t_1]} \lVert A_k(t) - A(t) \rVert \to 0$ olur. @ex:dep-gronwall-norm gereğince $\lVert X_k(t) \rVert \le e^{M(t_1 - t_0)} = B$ sağlanır. $Z_k = X_k - X$ farkı şu denklemi çözer:
$$ Z_k' = A(t) Z_k + \big( A_k(t) - A(t) \big) X_k , \qquad Z_k(t_0) = 0 , $$
bu yüzden $\lVert Z_k(t) \rVert \le \int_{t_0}^t \big( M \lVert Z_k(s) \rVert + \varepsilon_k B \big) \, ds$ olur ve @cor:dep-gronwall-affine, $t$'ye göre düzgün olarak $\lVert Z_k(t) \rVert \le (\varepsilon_k B / M)(e^{M(t_1 - t_0)} - 1) \to 0$ sonucunu verir. Her $X$'in $t$'ye göre sürekliliğiyle birlikte bu, $(t, \boldsymbol{\eta}) \mapsto X(t; \boldsymbol{\eta})$ dönüşümünün sürekli olduğunu ispatlar.

*Adım 3: $C^1$ sınıfı.* $\mathbf{x}(t; \boldsymbol{\xi})$ dönüşümünün $\boldsymbol{\xi}$'ye göre kısmi türevleri $X(t; \boldsymbol{\xi})$'nin sütunlarıdır ve $t$'ye göre kısmi türevi $\mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi}))$'dir. İkisi de, Adım 2 ve @prop:dep-parameters gereğince $\Omega_{t_0}$ üzerinde süreklidir. @thm:c1-implies-differentiable gereğince dönüşüm $C^1$ sınıfındadır.
:::

$C^1$ sınıfında otonom bir alan için her $\varphi_t$ zaman-$t$ dönüşümü, açık $W_t$ kümesi üzerinde $C^1$ sınıfındadır ve ters dönüşümü $\varphi_{-t}$ de öyledir. Dolayısıyla $\varphi_t$, $W_t$ kümesinden $W_{-t}$ kümesine bir [[diffeomorphism]]dır. Türevi $X(t)$ tersinirdir ve bir sonraki kısım determinantı için bir formül verir.

Varsayım gereklidir. $f(x) = |x|$ alanı Lipschitz'tir ama $0$'da türevlenebilir değildir. Akışı, $\xi \ge 0$ için $\varphi_t(\xi) = \xi e^t$ ve $\xi < 0$ için $\varphi_t(\xi) = \xi e^{-t}$'dir. $t \ne 0$ için zaman-$t$ dönüşümünün $\xi = 0$'da bir köşesi vardır ve tek yönlü türevleri $e^t$ ile $e^{-t}$'dir.

## Yüksek mertebeden türevler

$\mathbf{f}$'nin daha fazla türevi varsa çözümün de vardır. İspat, teoremi $\mathbf{x}$ ve $X$ için birlikte yazılan daha büyük sisteme uygular.

::: corollary cor:dep-ck ($C^k$ sınıfından alanlar)
$\mathbf{f}$, $U$ üzerinde $C^k$ sınıfında olsun, $k \ge 1$. O zaman $(t, \boldsymbol{\xi}) \mapsto \mathbf{x}(t; \boldsymbol{\xi})$ dönüşümü $\Omega_{t_0}$ üzerinde $C^k$ sınıfındadır.
:::

::: proof
$k$ üzerinden tümevarımla. $k = 1$ durumu @thm:dep-differentiable teoremidir. $k \ge 2$ olsun ve $(\mathbf{x}, Y) \in \mathbb{R}^n \times \mathbb{R}^{n \times n}$ için şu sistemi ele alın:
$$ \mathbf{x}' = \mathbf{f}(t, \mathbf{x}) , \qquad Y' = D_{\mathbf{x}} \mathbf{f}(t, \mathbf{x}) Y $$
Bu sistemin sağ tarafı $C^{k - 1}$ sınıfındadır. Tümevarım varsayımı gereğince, $t_0$'da $(\boldsymbol{\xi}, \Xi)$ başlangıç değerli çözümü $(t, \boldsymbol{\xi}, \Xi)$'ye göre $C^{k - 1}$ sınıfındadır. $\Xi = I$ için bileşenleri $\mathbf{x}(t; \boldsymbol{\xi})$ ve $X(t; \boldsymbol{\xi})$'dir. Böylece $\mathbf{x}(t; \boldsymbol{\xi})$'nin bütün birinci kısmi türevleri, yani $\mathbf{f}(t, \mathbf{x}(t; \boldsymbol{\xi}))$ ve $X(t; \boldsymbol{\xi})$'nin sütunları, $C^{k - 1}$ sınıfındadır ve $\mathbf{x}$, $C^k$ sınıfındadır.
:::

Polinom alan ya da sarkaç gibi $C^\infty$ sınıfından bir alan için akış $C^\infty$ sınıfındadır.

## Parametreler ve başlangıç zamanları

@prop:dep-parameters önermesindeki hüner, bir parametreye göre türevi verir. $\mathbf{f}(t, \mathbf{x}, \boldsymbol{\mu})$ dönüşümü $C^1$ sınıfında olsun ve sabit bir $\mathbf{x}(t_0) = \boldsymbol{\xi}$ başlangıç değerli çözüm için $\mathbf{x}(t; \boldsymbol{\mu})$ yazın.

::: corollary cor:dep-parameter-derivative (Bir parametreye göre türev)
$\mathbf{x}(t; \boldsymbol{\mu})$ çözümü $(t, \boldsymbol{\mu})$'ye göre $C^1$ sınıfındadır ve $n \times m$ boyutlu bir matris olan $Z(t) = D_{\boldsymbol{\mu}} \mathbf{x}(t; \boldsymbol{\mu})$ şu denklemi çözer:
$$ Z' = D_{\mathbf{x}} \mathbf{f}\big(t, \mathbf{x}(t), \boldsymbol{\mu}\big) Z + D_{\boldsymbol{\mu}} \mathbf{f}\big(t, \mathbf{x}(t), \boldsymbol{\mu}\big) , \qquad Z(t_0) = 0 . $$ {#eq:dep-parameter-variational}
:::

::: proof
$\mathbf{x}' = \mathbf{f}(t, \mathbf{x}, \mathbf{m})$, $\mathbf{m}' = \mathbf{0}$ sisteminin sağ tarafı $(\mathbf{x}, \mathbf{m})$'ye göre $C^1$ sınıfındadır ve Jacobi matrisi $\begin{bmatrix} A(t) & B(t) \\ 0 & 0 \end{bmatrix}$'dir. Burada $A = D_{\mathbf{x}} \mathbf{f}$ ve $B = D_{\boldsymbol{\mu}} \mathbf{f}$ çözüm boyunca alınır. @thm:dep-differentiable gereğince çözümü, $(\boldsymbol{\xi}, \boldsymbol{\mu})$ başlangıç değerine göre $C^1$ sınıfındadır. $\mathbf{m}$'nin başlangıç değerine göre türev, varyasyonel denklemin çözümünün sağ blok sütunu $\begin{bmatrix} Z \\ W \end{bmatrix}$'dir ve başlangıç değeri $\begin{bmatrix} 0 \\ I \end{bmatrix}$'dir. Varyasyonel denklem $W' = 0$ verir, yani $W = I$ olur, sonra $Z' = AZ + B$ bulunur.
:::

@eq:dep-parameter-variational denklemi, kaynak terimli varyasyonel denklemdir. Çözümü, sabit durumda Bölüm 2'deki, genel durumda Bölüm 5'teki sabitlerin değişimi ile, kaynağın çözüm boyunca alınan ve doğrusal akışla ileri taşınan bir integralidir.

::: example ex:dep-secular (Yanlış bir frekans)
$x(0) = 1$, $x'(0) = 0$ olan $x'' = -\omega^2 x$ osilatörünün çözümü $x(t; \omega) = \cos \omega t$'dir. $\omega$'ya göre türevi şudur:
$$ z(t) = \frac{\partial x}{\partial \omega} = -t \sin \omega t . $$
$z$'yi, $x$ formülünü kullanmadan @eq:dep-parameter-variational denkleminden de bulabiliriz. $x'' = -\omega^2 x$ denklemini $\omega$'ya göre türetin: $z'' = -\omega^2 z - 2\omega x$, $z(0) = z'(0) = 0$. $\omega = 1$ için bu $z'' + z = -2\cos t$ olur, yani rezonansta zorlanmış bir osilatördür ve çözümü $t$ gibi büyür (@prop:lsys-resonance). Bütün $\cos \omega t$ çözümleri sınırlı kalsa da $z$'nin genliği sınırsız büyür. Frekanstaki bir $\Delta\omega$ hatası, fazda yaklaşık $t\, \Delta\omega$ hata verir ve $\pi/\Delta\omega$ zamanından sonra iki salınım zıt işaretlidir.
:::

Hareket sınırlı olduğu hâlde zamanla büyüyen $t \sin \omega t$ gibi terimlere seküler terimler denir. Bir parametredeki birinci mertebeden değişimin uzun süre iyi olabileceğini, yine de her zaman için bir sınır vermediğini gösterirler.

Başlangıç zamanına göre türev de aynı biçimde elde edilir. $\mathbf{x}(t; t_0, \boldsymbol{\xi})$, $\mathbf{x}(t_0) = \boldsymbol{\xi}$ olan çözüm ise şu eşitlik sağlanır:
$$ \frac{\partial \mathbf{x}}{\partial t_0}(t; t_0, \boldsymbol{\xi}) = -X(t) \, \mathbf{f}(t_0, \boldsymbol{\xi}) , $$
burada $X$, $X(t_0) = I$ olan varyasyonel denklemi çözer. Bunu görmek için $\mathbf{x}(t; t_0 + s, \mathbf{x}(t_0 + s; t_0, \boldsymbol{\xi})) = \mathbf{x}(t; t_0, \boldsymbol{\xi})$ eşitliğine dikkat edin, çünkü iki taraf aynı çözümdür. Zincir kuralıyla $s = 0$'da $s$'ye göre türetin. Bu, @exr:dep-initial-time alıştırmasıdır.

::: check chk:dep-differentiable
1. $x' = \mu x$, $x(0) = 1$ denkleminin çözümü $e^{\mu t}$'dir. $z = \partial x / \partial \mu$ fonksiyonunun @eq:dep-parameter-variational denklemini sağladığını kontrol edin.
2. $x' = x^{1/3}$ denkleminin $0$ yakınındaki akışı @thm:dep-differentiable kapsamında mıdır?
3. @thm:dep-differentiable ispatı, neden yalnızca çözümün noktalarında süreklilik yerine $D_{\mathbf{x}} \mathbf{f}$'nin kompakt bir küme üzerinde düzgün sürekliliğine ihtiyaç duyar?
:::
