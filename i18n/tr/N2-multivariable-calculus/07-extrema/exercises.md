---
title: Alıştırmalar
source: content/N2-multivariable-calculus/07-extrema/exercises.md
source_hash: "9aaef259"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ext-critical-practice {level=1}
Her fonksiyonun kritik noktalarını bulun ve her birini yerel minimum, yerel maksimum ya da eyer noktası olarak sınıflandırın.

1. $f(x, y) = x^2 + xy + y^2 - 3y$.
2. $f(x, y) = x^3 + y^3 - 3xy$.
3. $f(x, y) = x^3 - 12x + y^2 + 4y$.
:::

::: exercise exr:ext-definiteness-practice {level=1}
Her simetrik matrisin pozitif tanımlı, negatif tanımlı, belirsiz ya da yarı tanımlı olup olmadığına karar verin.

1. $\begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$
2. $\begin{bmatrix} -1 & 2 \\ 2 & -5 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 3 \\ 3 & 4 \end{bmatrix}$
4. $\begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$
:::

::: exercise exr:ext-compact-practice {level=1}
1. $f(x, y) = x^2 + y^2 - 2x$ fonksiyonunun $x^2 + y^2 \le 4$ kapalı dairesindeki en büyük ve en küçük değerini ve $f$'nin bunları aldığı noktaları bulun.
2. Aynısını $f(x, y) = x + 2y$ için kapalı birim dairede yapın.
:::

::: exercise exr:ext-convex-practice {level=1}
$\mathbb{R}^2$ üzerindeki bu fonksiyonlardan hangileri dışbükeydir, hangileri kesin dışbükeydir?

1. $x^2 + xy + y^2$.
2. $e^{x + y}$.
3. $x^2 - y^2$.
4. $\sqrt{x^2 + y^2}$.
:::

::: exercise exr:ext-descent-practice {level=1}
$f(x, y) = x^2 + 3y^2$ olsun.

1. $(1, 1)$ noktasından, sabit $t = 0.1$ adımıyla gradyan inişinin iki adımını yapın.
2. Hangi sabit $t > 0$ adımları için yöntem her başlangıç noktasından $(0, 0)$'a yakınsar?
3. @eq:ext-descent-rate anlamında en iyi sabit adım hangisidir ve o zaman çarpan kaçtır?
:::

::: exercise exr:ext-triangle {level=2}
$T$, köşeleri $(0, 0)$, $(6, 0)$ ve $(0, 6)$ olan kapalı üçgen olsun ve $f(x, y) = xy(4 - x - y)$ olsun. $f$'nin $T$ üzerindeki en büyük ve en küçük değerini ve $f$'nin bunları aldığı noktaları bulun.
:::

::: exercise exr:ext-two-by-two-from-general {level=2}
Bu alıştırma, @prop:ext-two-by-two-forms içindeki tam kareye tamamlama yerine özdeğerlerle, @prop:two-by-two-test sonucunu @thm:second-derivative-test-rn teoreminden türetir.

1. $H = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$ matrisinin özdeğerleri $\lambda_1$ ve $\lambda_2$ olsun. $\lambda_1 \lambda_2 = ac - b^2$ ve $\lambda_1 + \lambda_2 = a + c$ olduğunu gösterin.
2. $D = ac - b^2 > 0$ olsun. $a$ ile $c$'nin aynı işaretli olduğunu ve iki özdeğerin de bu işareti taşıdığını gösterin.
3. @prop:two-by-two-test sonucunun 1'den 3'e kadar olan maddelerini çıkarın.
:::

::: exercise exr:ext-degenerate {level=2}
Her fonksiyonun orijinde $D = 0$ olan bir kritik noktası vardır. Her durumda orijinin kesin yerel minimum mu, kesin olmayan bir yerel minimum mu, yoksa eyer noktası mı olduğuna karar verin.

1. $x^2 y^2$.
2. $x^4 + y^4 - 4x^2$.
3. $(x + y)^2 + y^4$.
4. $x^3 + y^3$.
:::

::: exercise exr:ext-descent-quadratic {level=2}
$A$ simetrik pozitif tanımlı bir $n \times n$ matris olsun, $\mathbf{b} \in \mathbb{R}^n$ olsun ve $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x}$ olsun. Minimum noktası $\mathbf{x}^* = A^{-1}\mathbf{b}$'dir.

1. Sabit $t$ adımlı gradyan inişinin $\mathbf{x}_{k+1} - \mathbf{x}^* = (I - tA)(\mathbf{x}_k - \mathbf{x}^*)$ eşitliğini sağladığını gösterin.
2. Yöntemin ancak ve ancak $0 < t < 2/\lambda_{\max}$ ise her başlangıç noktasından yakınsadığını çıkarın.
3. $A = \operatorname{diag}(2, 8)$ olsun. Yakınsayan adımların aralığını, en iyi adımı ve onun çarpanını bulun. Hatayı $10^{6}$'ya bölmek için kaç adım gerekir?
:::

::: exercise exr:ext-hessian-necessary {level=2}
$U \subseteq \mathbb{R}^n$ açık olsun, $f \colon U \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun ve $f$'nin $\mathbf{a}$ noktasında bir yerel minimumu olsun.

1. $\nabla f(\mathbf{a}) = \mathbf{0}$ olduğunu ve $H_f(\mathbf{a})$ matrisinin pozitif yarı tanımlı olduğunu gösterin. $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ fonksiyonunu kullanın.
2. $x^2 + y^3$ ile tersinin doğru olmadığını gösterin: Hesse matrisi pozitif yarı tanımlı olan bir kritik nokta yerel minimum olmak zorunda değildir.
:::

::: exercise exr:ext-distance-lines {level=2}
$\mathbb{R}^3$ içinde $L_1$, $t(1, 1, 0)$ noktalarının doğrusu, $L_2$ de $(1, 0, 0) + s(0, 1, 1)$ noktalarının doğrusu olsun. Burada $s, t \in \mathbb{R}$.

1. Uzaklığın karesini $(s, t)$ değişkenlerinin fonksiyonu olarak en küçük yaparak, $L_1$ üzerindeki bir nokta ile $L_2$ üzerindeki bir nokta arasındaki en küçük uzaklığı bulun.
2. En yakın iki nokta arasındaki doğru parçasının iki doğruya da dik olduğunu gösterin.
3. İkinci türev testini kullanmadan, kritik noktanın neden global minimum olduğunu açıklayın.
:::

::: exercise exr:ext-second-test-full {level=3}
Bu alıştırma, Peano biçimi yerine kalanın Lagrange biçimini (@eq:hder-taylor-lagrange) kullanarak @thm:second-derivative-test-rn teoreminin 1. ve 3. maddelerini yeniden ispatlar. $f$, $\mathbf{a}$ ve $H = H_f(\mathbf{a})$ teoremdeki gibi olsun. Bir $B$ matrisi için $\lVert B \rVert_F = \big(\sum_{i,j} b_{ij}^2\big)^{1/2}$ yazın.

1. Her $n \times n$ matris $B$ için $|\mathbf{h}^{\mathsf T} B \mathbf{h}| \le \lVert B \rVert_F \lVert \mathbf{h} \rVert^2$ olduğunu gösterin. @prop:operator-norm-bound sonucunu ve Cauchy-Schwarz eşitsizliğini kullanın.
2. $H$ pozitif tanımlı olsun ve $m$, @lem:ext-definite-bound içindeki gibi olsun. Her $\mathbf{h}$ ve her $\mathbf{c} \in B(\mathbf{a}, \delta)$ için $\mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h} \ge \tfrac{m}{2} \lVert \mathbf{h} \rVert^2$ olacak şekilde bir $\delta > 0$ bulunduğunu gösterin.
3. $\lVert \mathbf{h} \rVert < \delta$ için $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) \ge \tfrac{m}{4} \lVert \mathbf{h} \rVert^2$ olduğunu çıkarın.
4. $H$ belirsiz olsun ve $\mathbf{u}^{\mathsf T} H \mathbf{u} > 0$ olsun. N1 testini kullanmadan, aynı yolla, yeterince küçük her $t \ne 0$ için $f(\mathbf{a} + t\mathbf{u}) > f(\mathbf{a})$ olduğunu gösterin.
5. 2\. madde, $B(\mathbf{a}, \delta)$ yuvarının tamamında Hesse matrisi hakkında ne söylüyor? $f$'nin bu yuvar üzerinde kesin dışbükey olduğu sonucuna varın.
:::

::: exercise exr:ext-least-squares-line {level=3}
Dört nokta $(t_i, y_i)$, $(0, 1)$, $(1, 2)$, $(2, 2)$ ve $(3, 4)$ olsun.

1. $E(c, d) = \sum_{i=1}^{4} (c + dt_i - y_i)^2$ olsun. $\partial E/\partial c = 0$ ve $\partial E/\partial d = 0$ denklemlerini yazın ve bunların, satırları $(1, t_i)$ olan $A$ matrisi için A1'deki $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{y}$ normal denklemleri olduğunu gösterin.
2. Denklemleri çözün ve $E$'nin en küçük değerini bulun.
3. @prop:two-by-two-test sonucunu kullanarak kritik noktanın kesin yerel minimum olduğunu gösterin ve neden global minimum olduğunu açıklayın.
4. Sonucu, regresyon doğrusu için A1'deki formüllerle (@prop:regression-line) karşılaştırarak kontrol edin.
:::

::: exercise exr:ext-one-critical-point {level=3}
$\mathbb{R}^2$ üzerinde $f(x, y) = x^2 + y^2(1 + x)^3$ olsun.

1. Orijinin $f$'nin tek kritik noktası olduğunu ve kesin yerel minimum olduğunu gösterin.
2. Orijinin global minimum olmadığını gösterin.
3. $g \colon \mathbb{R} \to \mathbb{R}$ türevlenebilir olsun ve tek bir $c$ kritik noktası olsun; $g$'nin bu noktada kesin yerel minimumu olsun. Her $x \ne c$ için $g(x) > g(c)$ olduğunu gösterin. Yani 1. ve 2. maddelerdeki durum tek değişkende olamaz.
:::

::: exercise exr:ext-strongly-convex {level=3}
$f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun ve her $\mathbf{x}$ ile $\mathbf{h}$ için $\mathbf{h}^{\mathsf T} H_f(\mathbf{x}) \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2$ olacak şekilde bir $m > 0$ bulunsun.

1. Her $\mathbf{x}$ ve $\mathbf{y}$ için $f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) + \tfrac{m}{2} \lVert \mathbf{y} - \mathbf{x} \rVert^2$ olduğunu gösterin.
2. $f$'nin koersif olduğunu ve tek bir $\mathbf{x}^*$ minimum noktası bulunduğunu gösterin.
3. Her $\mathbf{x}$ için $\lVert \mathbf{x} - \mathbf{x}^* \rVert \le \lVert \nabla f(\mathbf{x}) \rVert / m$ olduğunu gösterin. Yani küçük bir gradyan, $\mathbf{x}$'in minimum noktaya yakın olduğu anlamına gelir.
4. $x^4 + y^4$ fonksiyonu kesin dışbükeydir. Böyle bir $m$'nin bulunmadığını ve 3. maddedeki sınırın orijin yakınında bu fonksiyon için geçerli olmadığını gösterin.
:::

::: exercise exr:ext-mountain-pass {level=4 source=courant1950}
$f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonu $C^1$ sınıfından ve koersif olsun; $\mathbf{p} \ne \mathbf{q}$ olan iki noktada kesin yerel minimumları bulunsun. $f$'yi zeminin yüksekliği olarak düşünün. Bir vadiden ötekine yürümek için bir sırtı aşmanız gerekir ve onu aşmanın en alçak yeri bir dağ geçididir. Bu alıştırma, $f$'nin geçidin yüksekliğinde üçüncü bir kritik noktası olduğunu gösterir. $\Gamma$, $\boldsymbol{\gamma}(0) = \mathbf{p}$ ve $\boldsymbol{\gamma}(1) = \mathbf{q}$ olan sürekli $\boldsymbol{\gamma} \colon [0, 1] \to \mathbb{R}^n$ yollarının kümesi olsun ve şunu yazın:
$$ c = \inf_{\boldsymbol{\gamma} \in \Gamma} \ \max_{0 \le s \le 1} f\big(\boldsymbol{\gamma}(s)\big) . $$
1. $r < \lVert \mathbf{q} - \mathbf{p} \rVert$ olacak şekilde ve $0 < \lVert \mathbf{x} - \mathbf{p} \rVert \le r$ için $f(\mathbf{x}) > f(\mathbf{p})$ olacak şekilde bir $r > 0$ seçin. $\Gamma$ içindeki her yolun $\lVert \mathbf{x} - \mathbf{p} \rVert = r$ küresini kestiğini gösterin. Buradan $c > \max\big(f(\mathbf{p}), f(\mathbf{q})\big)$ olduğunu çıkarın.
2. $K = \{\mathbf{x} : f(\mathbf{x}) \le c + 1\}$ kümesinin kompakt olduğunu ve $\max f \circ \boldsymbol{\gamma} \le c + 1$ olan her yolun $K$ içinde kaldığını gösterin.
3. $f$'nin $c$ değerini alan bir kritik noktası olmadığını varsayın. $|f(\mathbf{x}) - c| \le \varepsilon$ olduğunda her zaman $\lVert \nabla f(\mathbf{x}) \rVert \ge \alpha$ olacak şekilde $\varepsilon > 0$ ve $\alpha > 0$ bulunduğunu gösterin. @thm:bolzano-weierstrass-rn teoremini kullanın.
4. Aynı varsayım altında, $\max f \circ \boldsymbol{\gamma} < c + \eta$ olan bir yolu $\mathbf{x} \mapsto \mathbf{x} - \tau \rho(\mathbf{x}) \nabla f(\mathbf{x})$ dönüşümüyle deforme edin. Burada $\rho$, $[0, 1]$ içinde değer alan sürekli bir fonksiyondur; $f \ge c - \varepsilon/2$ olan yerde 1'e, $f \le c - \varepsilon$ olan yerde 0'a eşittir; $\tau, \eta > 0$ da küçüktür. Yeni yolun $\Gamma$ içinde olduğunu ve $\max f < c$ olduğunu gösterin. Bu, $c$'nin tanımıyla çelişir. Demek ki $f$'nin $c$ değerini alan bir kritik noktası vardır ve bu nokta $\mathbf{p}$ ile $\mathbf{q}$'dan farklıdır.
5. $f(x, y) = (x^2 - 1)^2 + y^2$ fonksiyonunun üç kritik noktasını, $c$ değerini ve üçüncü noktanın türünü bulun.
:::

## Konuşalım

- $\mathbb{R}^n$ içindeki Fermat kuralı, her eksen boyunca tek değişkenli Fermat kuralından gelir. İkinci türev testi ise bütün yönleri aynı anda ister. İspat tam olarak nerede birden fazla yön kullanır?
- Peano'nun örneğinde orijinden geçen her doğru üzerinde kesin bir minimum vardır ama minimum yoktur. Bu örnek, çok değişkenli bir iddiayı her seferinde tek bir doğru üzerinde kontrol etmek hakkında size ne öğretiyor?
- Kompakt bir kümede ekstremumları, ikinci türev testi olmadan, değerleri karşılaştırarak bulabilirsiniz. Kritik noktaları sınıflandırmak yine de ne zaman yararlıdır?
- Gradyan inişi yalnızca gradyanı kullanır. Dar bir vadide neden yavaştır ve doğrudan dibe gitmesine hangi ek bilgi yardımcı olur?
