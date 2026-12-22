---
title: Alıştırmalar
source: content/N2-multivariable-calculus/08-inverse-implicit/exercises.md
source_hash: "ff2cb6e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:inv-exp-map {level=1}
$\mathbf{f}(x, y) = (e^x \cos y, \ e^x \sin y)$ olsun. Bu, $z \mapsto e^z$ karmaşık üstel fonksiyonunun gerçek koordinatlarla yazılışıdır.

1. $D\mathbf{f}(x, y)$ matrisini hesaplayın ve $\det D\mathbf{f}(x, y) = e^{2x}$ olduğunu gösterin. Böylece $\mathbf{f}$, düzlemin her noktasında bir yerel difeomorfizmadır.
2. $\mathbf{f}$ dönüşümünün $\mathbb{R}^2$ üzerinde birebir olmadığını gösterin.
3. $\mathbf{g}$, $\mathbf{f}(0, \pi/2) = (0, 1)$ noktasının yakınında $\mathbf{f}$ dönüşümünün $\mathbf{g}(0, 1) = (0, \pi/2)$ olacak şekilde yerel tersi olsun. $D\mathbf{g}(0, 1)$ matrisini bulun.
:::

::: exercise exr:inv-implicit-apply {level=1}
Her denklem ve nokta için, kapalı fonksiyon teoreminin noktanın yakınında $y$'yi $x$'in $C^1$ sınıfından bir $\varphi$ fonksiyonu olarak tanımlayıp tanımlamadığına karar verin. Tanımlıyorsa, noktada $\varphi'$ türevini bulun.

1. $(\tfrac32, \tfrac32)$ noktasında $x^3 + y^3 - 3xy = 0$.
2. $(0, 0)$ noktasında $x^3 + y^3 - 3xy = 0$.
3. $(0, 0)$ noktasında $x e^y + y = 0$.
:::

::: exercise exr:inv-regular-values {level=1}
$F(x, y) = x^2 - y^2$ olsun.

1. $F$ fonksiyonunun kritik noktalarını ve kritik değerlerini bulun. Hangi değerler regülerdir?
2. $F = 1$, $F = 0$ ve $F = -1$ düzey kümelerinin çizimini yapın. Bunlardan hangisi her noktasında pürüzsüz bir eğridir?
3. $F = 1$ düzey kümesinin $(\sqrt2, 1)$ noktasındaki teğet uzayını bulun.
:::

::: exercise exr:inv-contraction-practice {level=1}
$\mathbf{g}(x, y) = \big(\tfrac14(1 + \cos y), \ \tfrac14 \sin x + \tfrac12\big)$ olsun.

1. Her noktada $\lVert D\mathbf{g}(x, y) \rVert \le \tfrac14$ olduğunu gösterin. Böylece $\mathbf{g}$, $\mathbb{R}^2$ üzerinde bir büzülme dönüşümüdür.
2. $\mathbf{x}_0 = (0, 0)$ noktasından başlayarak $\mathbf{x}_1$ ve $\mathbf{x}_2$ noktalarını hesaplayın.
3. Hatanın $10^{-6}$'dan küçük olması için @eq:inv-contraction-error kaç adım ister?
:::

::: exercise exr:inv-newton-one-step {level=1}
@ex:inv-newton-circle örneğindeki $x^2 + y^2 = 4$, $xy = 1$ sistemi için:

1. $(2, 0)$ noktasından bir Newton adımı yapın.
2. Newton yönteminin neden $(1, 1)$ noktasından başlayamayacağını açıklayın. $x^2 + y^2 = r^2$ çemberleri ve $xy = c$ hiperbolleri $y = x$ doğrusu üzerinde nasıl kesişir?
:::

::: exercise exr:inv-second-derivative {level=2}
$F$, $C^2$ sınıfından olsun. $F(a, b) = 0$ ve $F_y(a, b) \ne 0$ olsun. $\varphi$ da @thm:implicit-function-two-variables teoremindeki kapalı fonksiyon olsun.

1. $\varphi$ fonksiyonunun $C^2$ sınıfından olduğunu ve
$$ \varphi'' = -\frac{F_{xx} F_y^2 - 2F_{xy} F_x F_y + F_{yy} F_x^2}{F_y^3} , $$
olduğunu gösterin. Kısmi türevler $(x, \varphi(x))$ noktasında alınır.
2. Formülü $x^2 + y^2 = 1$ çemberi için $(0.6, 0.8)$ noktasında kontrol edin.
:::

::: exercise exr:inv-not-c1 {level=2}
$x \ne 0$ için $f(x) = x + 2x^2 \sin(1/x)$ ve $f(0) = 0$ olsun.

1. $f$ fonksiyonunun $\mathbb{R}$ üzerinde türevlenebilir olduğunu ve $f'(0) = 1$ olduğunu gösterin.
2. Her pozitif $k$ tam sayısı için $f'(1/(2\pi k)) = -1$ ve $f'(1/((2k + 1)\pi)) = 3$ olduğunu gösterin.
3. $f$ fonksiyonunun hiçbir $(-\delta, \delta)$ aralığında birebir olmadığını gösterin. @thm:inverse-function teoreminin hangi varsayımı sağlanmaz?
:::

::: exercise exr:inv-polar-inverse {level=2}
$\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ kutupsal dönüşüm olsun (@def:polar-map).

1. @prop:inverse-derivative-rn önermesini kullanarak $r$ ve $\theta$ değişkenlerinin $x$ ve $y$'ye göre kısmi türevlerini $x$, $y$ ve $r$ cinsinden bulun.
2. $\partial r/\partial x$ türevini $r = \sqrt{x^2 + y^2}$ ifadesinin türevini alarak kontrol edin.
3. $\partial \theta / \partial x$ türevinin $1/(\partial x / \partial \theta)$ olmadığını gösterin ve nedenini açıklayın.
:::

::: exercise exr:inv-space-curve {level=2}
$x^2 + y^2 + z^2 = 3$ ve $x^2 - y^2 + z = 1$ yüzeyleri, $(1, 1, 1)$ noktasından geçen bir eğri boyunca kesişir.

1. $(1, 1, 1)$ noktasının $\mathbf{F}(x, y, z) = (x^2 + y^2 + z^2, \ x^2 - y^2 + z)$ dönüşümü için regüler bir nokta olduğunu gösterin.
2. Eğrinin $(1, 1, 1)$ noktasındaki teğet doğrusunu bulun.
3. $(1, 1, 1)$ yakınında eğrinin parametresi olarak hangi değişkenler kullanılabilir? Orada $dy/dx$ ve $dz/dx$ türevlerini bulun.
:::

::: exercise exr:inv-one-variable {level=2}
$f \colon \mathbb{R} \to \mathbb{R}$, $C^1$ sınıfından olsun ve her $x$ için $f'(x) \ne 0$ olsun. $f$ fonksiyonunun birebir olduğunu, $f(\mathbb{R})$ kümesinin açık bir $J$ aralığı olduğunu ve $f$ fonksiyonunun $\mathbb{R}$ kümesinden $J$ üzerine bir difeomorfizma olduğunu gösterin. @exr:inv-exp-map ile karşılaştırın: bu akıl yürütme düzlemde neden bozulur?
:::

::: exercise exr:inv-cusp {level=2}
$\mathbf{f}(x, y) = (x, \ y^3 + xy)$ olsun.

1. $\det D\mathbf{f} = 0$ olan kümeyi bulun ve çizimini yapın.
2. $t > 0$ için görüntüsü $(-t^2, 0)$ olan üç nokta bulun. $\mathbf{f}$ dönüşümünün orijin çevresindeki hiçbir diskte birebir olmadığı sonucunu çıkarın.
3. $\mathbf{f}$ dönüşümünün $x > 0$ yarı düzleminde birebir olduğunu gösterin.
:::

::: exercise exr:inv-perturbation {level=2}
$A$, $n \times n$ boyutlu tersinir bir matris olsun. $N$ de $\lVert A^{-1} \rVert \, \lVert N - A \rVert \le \theta < 1$ koşulunu sağlayan $n \times n$ boyutlu bir matris olsun.

1. $N$ matrisinin tersinir olduğunu ve $\lVert N^{-1} \rVert \le \lVert A^{-1} \rVert / (1 - \theta)$ olduğunu gösterin.
2. $\lVert N^{-1} - A^{-1} \rVert \le \lVert A^{-1} \rVert^2 \, \lVert N - A \rVert / (1 - \theta)$ olduğunu gösterin. $M \mapsto M^{-1}$ dönüşümünün tersinir matrisler üzerinde sürekli olduğu sonucunu çıkarın.
:::

::: exercise exr:inv-newton-compute {level=2}
@sec:inv-newton kısmındaki `Solve` Go fonksiyonunu ya da kendi programınızı şu sistem için kullanın:
$$ x^2 + y^2 + z^2 = 6, \qquad x + y + z = 4, \qquad x = z^3 . $$

1. Newton yöntemini $(2, 2, 0)$ ve $(2, 1, 1)$ noktalarından çalıştırın. İki başlangıcın iki farklı çözüme götürdüğünü gösterin ve $(1, 2, 1)$ noktasının bu çözümlerden biri olduğunu kontrol edin.
2. $e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$ hatalarını yazdırın, $\log_{10} e_k$ değerlerini $k$'ye karşı çizin ve sona yakın her adımda hatanın yaklaşık olarak karesinin alındığını kontrol edin.
3. $(1.5, 1.5, 1.5)$ başlangıcının neden başarısız olduğunu açıklayın.
:::

::: exercise exr:inv-from-implicit {level=3}
@sec:inv-implicit kısmında kapalı fonksiyon teoremi ters fonksiyon teoreminden türetildi. Karşıtını ispatlayın: @thm:inverse-function teoremini @thm:implicit-function teoreminden türetin. $\mathbf{f} \colon U \to \mathbb{R}^n$, $C^1$ sınıfından olsun ve $D\mathbf{f}(\mathbf{a})$ tersinir olsun. Kapalı fonksiyon teoremini $\mathbb{R}^n \times U$ üzerinde $\mathbf{F}(\mathbf{y}, \mathbf{x}) = \mathbf{f}(\mathbf{x}) - \mathbf{y}$ dönüşümüne uygulayın ve $\mathbf{x}$ için çözün. Ters fonksiyon teoreminin $V$ ve $W$ açık kümelerini oluşturun ve $\mathbf{f}$ dönüşümünün $V$ kümesini $W$ üzerine birebir gönderdiğini ve tersinin $C^1$ sınıfından olduğunu gösterin.
:::

::: exercise exr:inv-system-near {level=3}
$$ x + y + z + u^2 = 0, \qquad x - y + z + u + z^3 = 0 $$
sistemi $\mathbb{R}^4$ uzayının orijininde sağlanır.

1. Orijin yakınında sistemin $x$ ve $y$ değişkenlerini $(z, u)$ değişkenlerinin $C^1$ fonksiyonları olarak tanımladığını gösterin ve bunların dört kısmi türevini orijinde bulun.
2. Bu türevleri kullanarak $z = 0.1$ ve $u = 0.2$ olan çözümü tahmin edin ve kesin çözümle karşılaştırın.
3. Teorem orijinde hangi değişken çiftleri için uygulanır? Sistemin orijin yakınında $x$ ve $z$ değişkenlerini $(y, u)$ değişkenlerinin $C^1$ fonksiyonları olarak tanımlamadığını ispatlayın.
:::

::: exercise exr:inv-global-lipschitz {level=3}
$\mathbf{g} \colon \mathbb{R}^n \to \mathbb{R}^n$ dönüşümü $L < 1$ olmak üzere $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ koşulunu sağlasın ve $\mathbf{f}(\mathbf{x}) = \mathbf{x} + \mathbf{g}(\mathbf{x})$ olsun.

1. $\mathbf{f}$ dönüşümünün $\mathbb{R}^n$ kümesinden $\mathbb{R}^n$ kümesi üzerine bir birebir örten dönüşüm olduğunu ve tersinin $\lVert \mathbf{f}^{-1}(\mathbf{y}) - \mathbf{f}^{-1}(\mathbf{y}') \rVert \le \lVert \mathbf{y} - \mathbf{y}' \rVert/(1 - L)$ koşulunu sağladığını gösterin.
2. $\mathbf{g}$ ayrıca $C^1$ sınıfından olsun. $\lVert D\mathbf{g}(\mathbf{x}) \rVert \le L$ olduğunu gösterin ve $\mathbf{f}$ dönüşümünün $\mathbb{R}^n$ kümesinden $\mathbb{R}^n$ kümesi üzerine bir difeomorfizma olduğu sonucunu çıkarın.
:::

::: exercise exr:inv-open-map {level=3}
$U \subseteq \mathbb{R}^n$ açık olsun. $\mathbf{F} \colon U \to \mathbb{R}^m$, $m \le n$ olmak üzere $C^1$ sınıfından olsun. $U$ kümesinin her noktasının $\mathbf{F}$ için regüler bir nokta olduğunu varsayın. Her $O \subseteq U$ açık kümesi için $\mathbf{F}(O)$ kümesinin açık olduğunu gösterin. İpucu: bir noktanın yakınında $\mathbf{F}$ dönüşümünü, @thm:implicit-function teoreminin ispatındaki $\mathbf{G}$ dönüşümünün ardından bir izdüşüm olarak yazın.
:::

::: exercise exr:inv-kantorovich {level=4 source=ortega2000}
Bu alıştırma Kantorovich teoremini ispatlar. @thm:newton-rn teoreminden farklı olarak bir çözüm varsaymaz: koşulları $\mathbf{x}_0$ başlangıcında kontrol eder ve bir çözümün var olduğu sonucunu çıkarır. $U \subseteq \mathbb{R}^n$ açık olsun, $\mathbf{F} \colon U \to \mathbb{R}^n$ türevlenebilir olsun ve $D\mathbf{F}(\mathbf{x}_0)$ tersinir olacak şekilde $\mathbf{x}_0 \in U$ olsun. $\beta$, $\gamma$ ve $\eta$ şu koşulları sağlayan pozitif sayılar olsun:
$$ \lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \rVert \le \beta, \qquad \lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \mathbf{F}(\mathbf{x}_0) \rVert \le \eta, \qquad K = \beta\gamma, \qquad h = K\eta \le \tfrac12 , $$
$t^* = (1 - \sqrt{1 - 2h})/K$ olsun. $\bar B = \bar B(\mathbf{x}_0, t^*)$ kapalı yuvarı $U$ içinde yer alsın ve $\bar B$ üzerinde $\lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert$ olsun.

1. $\bar B$ içindeki $\mathbf{x}, \mathbf{y}$ için $\lVert \mathbf{F}(\mathbf{y}) - \mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x})(\mathbf{y} - \mathbf{x}) \rVert \le \tfrac{\gamma}{2} \lVert \mathbf{y} - \mathbf{x} \rVert^2$ olduğunu gösterin. İpucu: bir $\mathbf{w}$ birim vektörü için analizin temel teoremini $\psi(t) = \mathbf{w} \cdot \big(\mathbf{F}(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) - t \, D\mathbf{F}(\mathbf{x})(\mathbf{y} - \mathbf{x})\big)$ fonksiyonuna uygulayın.
2. $\mathbf{x} \in \bar B$ ve $\lVert \mathbf{x} - \mathbf{x}_0 \rVert \le t < 1/K$ olsun. $D\mathbf{F}(\mathbf{x})$ matrisinin tersinir olduğunu ve $\lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le \beta/(1 - Kt)$ olduğunu gösterin. @exr:inv-perturbation alıştırmasını kullanın.
3. Küçük kökü $t^*$ olan $p(t) = \tfrac{K}{2} t^2 - t + \eta$ polinomunu alın. $p$ için Newton yönteminin $t_0 = 0$ noktasından başlayarak $t^*$ değerine yakınsayan, $t_k < t^*$ olan artan bir $t_k$ dizisi verdiğini gösterin.
4. $\mathbf{F}$ için Newton yinelemeleri olan $\mathbf{x}_k$ noktalarının tanımlı olduğunu ve her $k$ için $\lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert \le t_{k+1} - t_k$ ve $\lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_k$ olduğunu tümevarımla ispatlayın.
5. Yinelemelerin, $\bar B$ içinde $\mathbf{F}(\mathbf{p}) = \mathbf{0}$ olan bir $\mathbf{p}$ noktasına yakınsadığı sonucunu çıkarın.
:::
