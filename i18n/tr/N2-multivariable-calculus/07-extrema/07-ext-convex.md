---
title: Dışbükey fonksiyonlar ve gradyan inişi
source: content/N2-multivariable-calculus/07-extrema/07-ext-convex.md
source_hash: "0a5a0694"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Genel olarak bir kritik nokta minimum, maksimum ya da eyer noktası olabilir ve yerel bir minimum global olmak zorunda değildir. Bir fonksiyon sınıfında bu sorunların hiçbiri yoktur: N1'deki gibi, grafiği her kirişin altında kalan dışbükey fonksiyonlar (@def:convex-function).

## $\mathbb{R}^n$ üzerinde dışbükey fonksiyonlar

Bölüm 2'den hatırlayın: bir $C \subseteq \mathbb{R}^n$ kümesi, herhangi iki noktası arasındaki doğru parçasını içeriyorsa dışbükeydir (@sec:top-connected).

::: definition def:convex-function-rn ($\mathbb{R}^n$ üzerinde dışbükey fonksiyon)
$C \subseteq \mathbb{R}^n$ dışbükey bir küme olsun. Her $\mathbf{x}, \mathbf{y} \in C$ ve her $t \in [0, 1]$ için
$$ f\big((1 - t)\mathbf{x} + t\mathbf{y}\big) \le (1 - t) f(\mathbf{x}) + t f(\mathbf{y}) $$ {#eq:ext-convex}
oluyorsa $f \colon C \to \mathbb{R}$ fonksiyonuna **dışbükey** (convex) denir. $\mathbf{x} \ne \mathbf{y}$ ve $0 < t < 1$ için eşitsizlik kesinse $f$ fonksiyonuna **kesin dışbükey** (strictly convex) denir.
:::

::: lean def:convex-function-rn
:::

$(1 - t)\mathbf{x} + t\mathbf{y}$ noktası $\mathbf{x}$'ten $\mathbf{y}$'ye giden doğru parçası üzerinde ilerler ve @eq:ext-convex eşitsizliğinin sağ tarafı grafiğin kirişi üzerinde ilerler. Bu yüzden $f$, ancak ve ancak $C$ içindeki her doğru parçasında $\varphi(t) = f\big(\mathbf{x} + t(\mathbf{y} - \mathbf{x})\big)$ tek değişkenli fonksiyonu N1 anlamında dışbükeyse dışbükeydir. @fig:ext-convex-bowl içindeki resim bir kirişi ve bir kısıtlamayı gösterir.

::: figure fig:ext-convex-bowl {fig=n2-convex-bowl width=0.95}
$f(x, y) = \tfrac12 x^2 + \tfrac14 xy + y^2$ dışbükey fonksiyonu. (a) Grafik, $P = (-0.9, -0.5)$ noktasından $Q = (0.8, 0.7)$ noktasına giden doğru parçasının üzerindeki eğri ve uçlarını birleştiren kiriş. Kiriş eğrinin üstündedir. (b) $0 \le t \le 1$ için $\varphi(t) = f\big(P + t(Q - P)\big)$ kısıtlaması: kirişinin altında kalan dışbükey bir parabol.
:::

Doğrusal fonksiyonlar dışbükeydir ve @eq:ext-convex eşitsizliğinde eşitlik sağlanır. Norm da dışbükeydir, çünkü üçgen eşitsizliğinden $\lVert (1 - t)\mathbf{x} + t\mathbf{y} \rVert \le (1 - t)\lVert \mathbf{x} \rVert + t \lVert \mathbf{y} \rVert$ çıkar. Türevlenebilir fonksiyonlar için iki test vardır: biri gradyanla, biri Hesse matrisiyle.

::: proposition prop:ext-convex-tangent (Teğet düzlem altta kalır)
$C \subseteq \mathbb{R}^n$ açık ve dışbükey olsun ve $f \colon C \to \mathbb{R}$ türevlenebilir olsun. O zaman $f$, ancak ve ancak şu koşul sağlanırsa dışbükeydir:
$$ f(\mathbf{y}) \ge f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) \qquad \text{şu değerlerin her biri için: } \mathbf{x}, \mathbf{y} \in C . $$ {#eq:ext-tangent-below}
:::

::: proof
$f$ dışbükey olsun ve $\mathbf{x}, \mathbf{y} \in C$ alalım. $C$ açık ve dışbükey olduğundan, $\mathbf{x} + t(\mathbf{y} - \mathbf{x}) \in C$ koşulunu sağlayan $t$ değerlerinin kümesi $[0, 1]$ aralığını içeren açık bir $I$ aralığıdır. $I$ üzerinde $\varphi(t) = f\big(\mathbf{x} + t(\mathbf{y} - \mathbf{x})\big)$ fonksiyonu dışbükeydir ve zincir kuralı (@eq:chain-along-curve) gereğince türevlenebilirdir; $\varphi'(0) = \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x})$ olur. @prop:convex-second-derivative önermesinin 3. maddesi $\varphi(1) \ge \varphi(0) + \varphi'(0)$ verir. Bu da @eq:ext-tangent-below eşitsizliğidir.

Tersine, @eq:ext-tangent-below sağlansın ve $t \in [0, 1]$ için $\mathbf{z} = (1 - t)\mathbf{x} + t\mathbf{y}$ olsun. @eq:ext-tangent-below eşitsizliğini $\mathbf{z}$ noktasında, bir kez $\mathbf{x}$ yönünde, bir kez $\mathbf{y}$ yönünde uygulayın:
$$ f(\mathbf{x}) \ge f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{x} - \mathbf{z}), \qquad f(\mathbf{y}) \ge f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{y} - \mathbf{z}) . $$
Birincisini $1 - t$ ile, ikincisini $t$ ile çarpın ve toplayın. $(1 - t)(\mathbf{x} - \mathbf{z}) + t(\mathbf{y} - \mathbf{z}) = \mathbf{0}$ olduğundan sonuç $(1 - t) f(\mathbf{x}) + t f(\mathbf{y}) \ge f(\mathbf{z})$ olur.
:::

::: lean prop:ext-convex-tangent
:::

::: proposition prop:ext-convex-hessian (Dışbükeylik ve Hesse matrisi) {lean="none: the proof needs Taylor's formula of order two in R^n, which this library has not stated yet"}
$C \subseteq \mathbb{R}^n$ açık ve dışbükey olsun ve $f \colon C \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun.

1. $f$ fonksiyonu, ancak ve ancak her $\mathbf{x} \in C$ için $H_f(\mathbf{x})$ pozitif yarı tanımlıysa dışbükeydir.
2. Her $\mathbf{x} \in C$ için $H_f(\mathbf{x})$ pozitif tanımlıysa $f$ kesin dışbükeydir.
:::

::: proof
$H_f$, $C$ üzerinde pozitif yarı tanımlı olsun ve $\mathbf{x}, \mathbf{y} \in C$ alalım. $[\mathbf{x}, \mathbf{y}]$ doğru parçası $C$ içindedir. Lagrange kalanlı Taylor formülü (@eq:hder-taylor-lagrange), doğru parçası üzerinde öyle bir $\mathbf{c}$ noktası verir ki
$$ f(\mathbf{y}) = f(\mathbf{x}) + \nabla f(\mathbf{x}) \cdot (\mathbf{y} - \mathbf{x}) + \tfrac12 (\mathbf{y} - \mathbf{x})^{\mathsf T} H_f(\mathbf{c}) (\mathbf{y} - \mathbf{x}) . $$
Son terim $\ge 0$ olduğundan @eq:ext-tangent-below sağlanır ve @prop:ext-convex-tangent gereğince $f$ dışbükeydir.

Tersine, $f$ dışbükey olsun, $\mathbf{x} \in C$ ve $\mathbf{h} \in \mathbb{R}^n$ alalım. 0 çevresinde küçük bir açık aralıkta $\varphi(t) = f(\mathbf{x} + t\mathbf{h})$ fonksiyonu dışbükeydir ve iki kez türevlenebilirdir. @prop:convex-second-derivative önermesinin 2. maddesi gereğince $\varphi''(0) \ge 0$ olur ve @eq:hder-second-along-segment gereğince $\varphi''(0) = \mathbf{h}^{\mathsf T} H_f(\mathbf{x}) \mathbf{h}$ olur. Bu, 1. maddeyi ispatlar.

2\. madde için $\mathbf{x} \ne \mathbf{y}$, $0 < t < 1$ ve $\mathbf{z} = (1 - t)\mathbf{x} + t\mathbf{y}$ olsun. O zaman $\mathbf{x} \ne \mathbf{z}$ olur ve yukarıdaki Taylor formülünün $\mathbf{z}$'den $\mathbf{x}$'e yazılmış hâlinde son terim pozitiftir. Böylece $f(\mathbf{x}) > f(\mathbf{z}) + \nabla f(\mathbf{z}) \cdot (\mathbf{x} - \mathbf{z})$ olur ve $\mathbf{y}$ için de aynısı geçerlidir. @prop:ext-convex-tangent ispatındaki ağırlıklı toplam şimdi $(1 - t) f(\mathbf{x}) + t f(\mathbf{y}) > f(\mathbf{z})$ verir.
:::

2\. maddenin karşıtı geçerli değildir: $x^4 + y^4$ kesin dışbükeydir ama Hesse matrisi orijinde sıfırdır.

::: example ex:ext-convex-examples (Bazı dışbükey fonksiyonlar)
1. $A$ simetrik bir matris olmak üzere $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x}$ kuadratik fonksiyonunun Hesse matrisi $H_f = A$'dır. $A$ pozitif yarı tanımlıysa fonksiyon dışbükeydir, $A$ pozitif tanımlıysa kesin dışbükeydir. @fig:ext-convex-bowl içindeki resimde gösterilen fonksiyonda $A = \begin{bmatrix} 1 & 1/4 \\ 1/4 & 2 \end{bmatrix}$ ve $D = 2 - \tfrac{1}{16} > 0$'dır.
2. @sec:ext-least-squares kısmındaki hata karesi $E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2$ için $H_E = 2A^{\mathsf T}A$ olur ve bu matris pozitif yarı tanımlıdır. Yani $E$ dışbükeydir.
3. $e^{x + y}$ fonksiyonunun Hesse matrisi $H = e^{x + y} \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$'dir ve pozitif yarı tanımlıdır. Yani fonksiyon dışbükeydir ama kesin dışbükey değildir: $x + y = s$ doğrularının her birinde sabittir.
:::

## Dışbükey bir fonksiyonun kritik noktası

Dışbükey fonksiyonlar için Fermat'nın yerel testi global minimumu bulur.

::: theorem thm:convex-critical-global (Dışbükey bir fonksiyonun kritik noktası global minimumdur)
$C \subseteq \mathbb{R}^n$ açık ve dışbükey olsun, $f \colon C \to \mathbb{R}$ dışbükey ve türevlenebilir olsun, $\mathbf{a} \in C$ de $f$'nin bir kritik noktası olsun. O zaman her $\mathbf{x} \in C$ için $f(\mathbf{a}) \le f(\mathbf{x})$ olur. $f$ kesin dışbükeyse $f$ bu değeri yalnızca $\mathbf{a}$ noktasında alır.
:::

::: proof
@prop:ext-convex-tangent önermesini $\nabla f(\mathbf{a}) = \mathbf{0}$ ile uygularsak her $\mathbf{x} \in C$ için $f(\mathbf{x}) \ge f(\mathbf{a}) + \mathbf{0} \cdot (\mathbf{x} - \mathbf{a}) = f(\mathbf{a})$ olur. $f$ kesin dışbükey olsun ve $\mathbf{b} \ne \mathbf{a}$ için $f(\mathbf{b}) = f(\mathbf{a})$ olduğunu varsayalım. $\mathbf{m} = \tfrac12 (\mathbf{a} + \mathbf{b})$ orta noktası $C$ içindedir ve $f(\mathbf{m}) < \tfrac12 f(\mathbf{a}) + \tfrac12 f(\mathbf{b}) = f(\mathbf{a})$ olur. Bu, ilk kısımla çelişir.
:::

::: lean thm:convex-critical-global
:::

Yani dışbükey ve türevlenebilir bir fonksiyon için $\nabla f = \mathbf{0}$ denkleminin her çözümü global bir minimum noktasıdır ve ikinci türevlere gerek yoktur. @ex:ext-three-variables örneğindeki minimum ve @prop:least-squares-minimum önermesindeki en küçük kareler çözümleri örnektir. $A$ pozitif tanımlı olduğunda @ex:ext-convex-examples örneğindeki kuadratik fonksiyon için $\nabla f(\mathbf{x}) = A\mathbf{x} - \mathbf{b}$ olur ve tek minimum noktası $A^{-1}\mathbf{b}$'dir.

## Gradyan inişi

$\nabla f = \mathbf{0}$ sistemi çözülemeyecek kadar zor ya da büyük olduğunda yokuş aşağı yürürüz. @thm:gradient-steepest gereğince $-\nabla f(\mathbf{x})$, $f$'nin en hızlı düştüğü yönü gösterir. Bu yönde uzunluğu $\lVert \nabla f(\mathbf{x}) \rVert$ ile orantılı bir adım atarız ve bunu tekrarlarız:
$$ \mathbf{x}_{k+1} = \mathbf{x}_k - t_k \nabla f(\mathbf{x}_k) , \qquad k = 0, 1, 2, \dots $$ {#eq:ext-descent-step}
Bu yönteme **gradyan inişi** (gradient descent) denir. $t_k > 0$ sayısı adımdır. $t_k$ çok küçükse yürüyüş yavaştır. Çok büyükse yürüyüş vadiyi aşabilir ve karşı yamaca tırmanabilir. Güvenli bir kural, bir deneme adımı $t_0$ ile başlar ve $f$ yeterince düşene kadar onu yarıya böler. Bu, Armijo'nun geri izleme kuralıdır.

::: algorithm alg:gradient-descent (Geri izlemeli gradyan inişi)
1. girdi: $f$, gradyanı, bir başlangıç noktası $\mathbf{x}_0$, bir deneme adımı $t_0 > 0$, bir $c \in (0, 1)$ sabiti ve bir $\varepsilon > 0$ toleransı
2. $\mathbf{x} = \mathbf{x}_0$ olsun
3. tekrarlayın
4. | $\mathbf{g} = \nabla f(\mathbf{x})$ olsun; $\lVert \mathbf{g} \rVert \le \varepsilon$ ise $\mathbf{x}$'i döndürün
5. | $t = t_0$ olsun
6. | $f(\mathbf{x} - t\mathbf{g}) > f(\mathbf{x}) - c \, t \lVert \mathbf{g} \rVert^2$ olduğu sürece $t = t/2$ olsun
7. | $\mathbf{x} = \mathbf{x} - t\mathbf{g}$ olsun
:::

Sabit bir $t$ adımı kullanıyorsanız 5. ve 6. adımları atlayın. 6. adımdaki döngü sona erer. $\psi(t) = f(\mathbf{x} - t\mathbf{g})$ fonksiyonu için zincir kuralı gereğince $\psi'(0) = -\lVert \mathbf{g} \rVert^2$ olur, yani $\psi(t) = f(\mathbf{x}) - t \lVert \mathbf{g} \rVert^2 + o(t)$ olur. $c < 1$ olduğundan bu değer, yeterince küçük her $t > 0$ için $f(\mathbf{x}) - ct\lVert \mathbf{g} \rVert^2$ değerinden küçüktür. O zaman her adım $f$ değerini en az $ct\lVert \mathbf{g} \rVert^2$ kadar düşürür. $10^{-4}$ gibi küçük bir $c$, $f$ değerini azıcık da olsa düşüren adımların çoğunu kabul eder.

İki Go fonksiyonu algoritmayı izler. `Fixed` fonksiyonu sabit bir $t$ ile $n$ adım atar:

```go file=examples/N2/graddescent/graddescent.go region=fixed
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < n; k++ {
    x = step(x, grad(x), t) // x <- x - t grad f(x)
    path = append(path, x)
}
return path
```

`Backtracking` fonksiyonu her adımı 6. adımın kuralıyla seçer:

```go file=examples/N2/graddescent/graddescent.go region=backtracking
x := append([]float64(nil), x0...)
path := [][]float64{x}
for k := 0; k < maxIter; k++ {
    g := grad(x)
    gg := dot(g, g)
    if math.Sqrt(gg) <= tol {
        break // the gradient is small: stop
    }
    fx, t := f(x), t0
    y := step(x, g, t)
    for f(y) > fx-c*t*gg {
        t /= 2 // not enough decrease: halve the step
        y = step(x, g, t)
    }
    x = y
    path = append(path, x)
}
return path
```

## Kuadratik bir fonksiyonda gradyan inişi

Kuadratik bir fonksiyonda her adımı tam olarak izleyebiliriz. $A$ pozitif tanımlı olmak üzere $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$ alalım. Özdeğerleri $0 < \lambda_{\min} \le \dots \le \lambda_{\max}$ olsun ve özvektörlerden oluşan bir ortonormal taban bulunsun. Minimum noktası $\mathbf{0}$'dır. $\nabla f(\mathbf{x}) = A\mathbf{x}$ olduğundan sabit bir $t$ adımı için şu olur:
$$ \mathbf{x}_{k+1} = (I - tA)\mathbf{x}_k . $$
Özvektörlerin tabanında, $\lambda$ özdeğerine ait bir özvektör boyunca koordinat her adımda $1 - t\lambda$ ile çarpılır. Bu yüzden ancak ve ancak her özdeğer için $|1 - t\lambda| < 1$ ise, yani şu koşul sağlanırsa her başlangıçtan $\mathbf{x}_k \to \mathbf{0}$ olur:
$$ 0 < t < \frac{2}{\lambda_{\max}} . $$ {#eq:ext-descent-stable}
En yavaş koordinat $\max\big(|1 - t\lambda_{\min}|, |1 - t\lambda_{\max}|\big)$ çarpanıyla küçülür. Bu çarpan, $1 - t\lambda_{\min} = t\lambda_{\max} - 1$ olduğunda, yani $t = 2/(\lambda_{\min} + \lambda_{\max})$ için en küçüktür ve o zaman şu değere eşittir:
$$ \frac{\lambda_{\max} - \lambda_{\min}}{\lambda_{\max} + \lambda_{\min}} = \frac{\kappa - 1}{\kappa + 1}, \qquad \kappa = \frac{\lambda_{\max}}{\lambda_{\min}} . $$ {#eq:ext-descent-rate}
$\kappa$ oranı büyük olduğunda düzey kümeleri uzun ince elipslerdir ve çarpan 1'e yakındır. O zaman gradyan inişi yavaştır.

::: example ex:ext-descent-valley (Dar bir vadi)
$f(x, y) = \tfrac12 (x^2 + 10y^2)$ olsun. Bu durumda $A = \operatorname{diag}(1, 10)$ ve $\kappa = 10$ olur. En iyi sabit adım $t = 2/11$'dir ve çarpan $9/11$'dir. $(4, 1)$ noktasından ilk adım şunu verir:
$$ \mathbf{x}_1 = \big( (1 - \tfrac{2}{11}) \cdot 4, \ (1 - \tfrac{20}{11}) \cdot 1 \big) = \big( \tfrac{36}{11}, -\tfrac{9}{11} \big) . $$
Her adımda iki koordinat da $\pm \tfrac{9}{11}$ ile çarpılır, bu yüzden $\lVert \mathbf{x}_k \rVert = (9/11)^k \lVert \mathbf{x}_0 \rVert$ olur. $y$'nin işareti her adımda değişir ve yol, @fig:ext-gradient-descent-path içindeki resimde olduğu gibi vadiyi çaprazlayarak zikzak çizer. $\lVert \mathbf{x}_k \rVert \le 10^{-6} \lVert \mathbf{x}_0 \rVert$ olması için $k \ge 6 \ln 10 / \ln(11/9) \approx 68.9$ gerekir, yani 69 adım. Go testi bu sayıyı kontrol eder. @eq:ext-descent-stable içindeki $2/10$ sınırının üstünde olan $t = 0.21$ için $y$'nin çarpanı $1 - 2.1 = -1.1$ olur ve $|y_{50}| = 1.1^{50} \approx 117$ bulunur: yürüyüş ıraksar.
:::

::: figure fig:ext-gradient-descent-path {fig=n2-gradient-descent-path width=0.95}
İki vadide gradyan inişi. (a) $\tfrac12(x^2 + 10y^2)$ vadisi, $(4, 1)$ noktasından sabit $t = 2/11$ adımıyla: her adım vadiyi çaprazlar ve minimuma olan uzaklık $9/11$ çarpanıyla küçülür. (b) $100(y - x^2)^2 + (1 - x)^2$ Rosenbrock fonksiyonu, $(-1.2, 1)$ noktasından geri izlemeyle: yol, kesikli $y = x^2$ parabolü boyunca uzanan eğri vadiye iner, sonra vadi boyunca $(1, 1)$ minimumuna doğru sürünür.
:::

::: example ex:ext-rosenbrock (Rosenbrock fonksiyonu)
$f(x, y) = 100(y - x^2)^2 + (1 - x)^2$ Rosenbrock fonksiyonu standart bir test fonksiyonudur. En az 0'dır ve yalnızca $(1, 1)$ noktasında 0 olur, yani minimumu oradadır. Minimum, $y = x^2$ parabolü boyunca uzanan dar ve eğri bir vadinin dibindedir. $(1, 1)$ noktasındaki Hesse matrisi şudur:
$$ H = \begin{bmatrix} 802 & -400 \\ -400 & 200 \end{bmatrix}, \qquad \det H = 400, \qquad \operatorname{tr} H = 1002 , $$
Özdeğerleri yaklaşık $1001.6$ ve $0.40$ olduğundan $\kappa \approx 2500$'dür. O zaman @eq:ext-descent-rate çarpanı yaklaşık $0.9992$ olur. Go testinde $t_0 = 0.01$ ve $c = 10^{-4}$ ile $(-1.2, 1)$ noktasından başlayan geri izleme, $\lVert \nabla f \rVert$ değerini $10^{-4}$'ün altına indirmek için yaklaşık 6400 adım ister. Yürüyüş $(1, 1)$ yakınında biter ve @fig:ext-gradient-descent-path içindeki resimde olduğu gibi her adımda $f$ düşer. Bölüm 8'de Hesse matrisini kullanan ve bu tür problemleri birkaç adımda çözen Newton yöntemiyle tanışacaksınız.
:::

::: check chk:ext-convex
1. $f(x, y) = x^2 + xy + y^2 - 3y$ dışbükey midir? Bunu kullanarak, @chk:ext-critical içindeki $(-1, 2)$ kritik noktasının ne tür bir nokta olduğunu söyleyin.
2. $f(x, y) = \tfrac12(x^2 + 4y^2)$ için hangi sabit $t$ adımlarında gradyan inişi her başlangıçtan yakınsar?
:::
