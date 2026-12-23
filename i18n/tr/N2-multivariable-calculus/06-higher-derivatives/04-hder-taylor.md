---
title: İkinci mertebeden Taylor formülü
source: content/N2-multivariable-calculus/06-higher-derivatives/04-hder-taylor.md
source_hash: "a34fb05b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Türev, $f(\mathbf{a} + \mathbf{h})$ için en iyi afin yaklaşımı verir: $f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h}$. Bir sonraki adım kuadratik bir terim ekler. Yöntem @sec:chain-mvt kısmındaki yöntemdir: $f$ fonksiyonunu $\mathbf{a}$ noktasından $\mathbf{a} + \mathbf{h}$ noktasına giden doğru parçasına kısıtlayın ve elde ettiğiniz tek değişkenli fonksiyon için N1'deki Taylor teoremini kullanın. @fig:hder-taylor-segment içindeki resim fikri bir fonksiyon için gösterir.

::: figure fig:hder-taylor-segment {fig=n2-taylor-segment width=0.95}
$f(x, y) = e^x \cos y$, $\mathbf{a} = (0, 0)$ ve $\mathbf{h} = (1, 0.8)$ için bir doğru parçası boyunca Taylor formülü. (a) $f$ fonksiyonunun düzey eğrileri ve $\mathbf{a}$ noktasından $\mathbf{a} + \mathbf{h}$ noktasına giden doğru parçası. (b) $[0, 1]$ üzerinde $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ fonksiyonu ve onun Taylor polinomu $\varphi(0) + \varphi'(0) t + \tfrac12 \varphi''(0) t^2 = 1 + t + 0.18 \, t^2$.
:::

$f$, açık bir $U$ kümesi üzerinde $C^2$ sınıfından olsun ve $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ doğru parçası $U$ içinde bulunsun. $U$ açık olduğu için
$$ \varphi(t) = f(\mathbf{a} + t\mathbf{h}) $$
fonksiyonu, $[0, 1]$ aralığını içeren açık bir aralıkta tanımlıdır. Bir eğri boyunca zincir kuralına (@eq:chain-along-curve) göre, hız vektörü $\mathbf{h}$ olmak üzere,
$$ \varphi'(t) = \nabla f(\mathbf{a} + t\mathbf{h}) \cdot \mathbf{h} = \sum_{i=1}^{n} h_i \, \partial_i f(\mathbf{a} + t\mathbf{h}) . $$
Her terim, doğru parçası boyunca yine $C^1$ sınıfından bir fonksiyondur ve aynı kural şunu verir:
$$ \varphi''(t) = \sum_{i=1}^{n} h_i \sum_{j=1}^{n} h_j \, \partial_j \partial_i f(\mathbf{a} + t\mathbf{h}) = \mathbf{h}^{\mathsf T} H_f(\mathbf{a} + t\mathbf{h}) \, \mathbf{h} . $$ {#eq:hder-second-along-segment}
Demek ki bir doğru boyunca ikinci türev, Hesse matrisinin kuadratik formunun doğrunun yönünde hesaplanan değeridir. @fig:hder-taylor-segment içindeki resim, bir fonksiyon ve bir doğru parçası için $\varphi$ fonksiyonunu gösterir.

::: theorem thm:taylor-second-order-rn (İkinci mertebeden Taylor formülü) {lean="none: Mathlib has Taylor's formula with an integral remainder, but not the form with a point c on the segment for a function of several variables"}
$U \subseteq \mathbb{R}^n$ açık olsun, $f \colon U \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun ve $\mathbf{a}, \mathbf{a} + \mathbf{h} \in U$ için $[\mathbf{a}, \mathbf{a} + \mathbf{h}] \subseteq U$ olsun.

1. $[\mathbf{a}, \mathbf{a} + \mathbf{h}]$ doğru parçası üzerinde öyle bir $\mathbf{c}$ noktası vardır ki
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \, \mathbf{h} . $$ {#eq:hder-taylor-lagrange}
2. $\mathbf{h} \to \mathbf{0}$ iken
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} + o(\lVert \mathbf{h} \rVert^2) . $$ {#eq:hder-taylor-peano}
:::

::: proof
1. $\varphi$ fonksiyonu, $[0, 1]$ aralığını içeren açık bir aralıkta iki kez türevlenebilirdir. Lagrange kalanlı Taylor teoremine (@thm:taylor-lagrange) göre, $n = 1$ için öyle bir $\tau \in (0, 1)$ vardır ki
$$ \varphi(1) = \varphi(0) + \varphi'(0) + \tfrac12 \varphi''(\tau) . $$
Burada $\varphi(1) = f(\mathbf{a} + \mathbf{h})$, $\varphi(0) = f(\mathbf{a})$ ve $\varphi'(0) = \nabla f(\mathbf{a}) \cdot \mathbf{h}$ olur. @eq:hder-second-along-segment ise $\mathbf{c} = \mathbf{a} + \tau\mathbf{h}$ için $\varphi''(\tau) = \mathbf{h}^{\mathsf T} H_f(\mathbf{c}) \mathbf{h}$ değerini verir.
2. $B(\mathbf{a}, r) \subseteq U$ olacak şekilde bir $r > 0$ seçin. $\lVert \mathbf{h} \rVert < r$ için doğru parçası, dışbükey olan yuvarın içinde kalır, dolayısıyla 1. madde uygulanır. @eq:hder-taylor-peano eşitliğinin iki tarafı arasındaki fark, $o(\lVert \mathbf{h} \rVert^2)$ terimi olmadan, şudur:
$$ R(\mathbf{h}) = \tfrac12 \, \mathbf{h}^{\mathsf T} \big( H_f(\mathbf{c}) - H_f(\mathbf{a}) \big) \mathbf{h} , $$
Burada $\mathbf{c}$ doğru parçası üzerindedir. Cauchy-Schwarz eşitsizliği ve operatör normu (@eq:rn-operator-inequality) gereğince şu olur:
$$ |R(\mathbf{h})| \le \tfrac12 \, \lVert H_f(\mathbf{c}) - H_f(\mathbf{a}) \rVert \, \lVert \mathbf{h} \rVert^2 . $$
Operatör normu, elemanlarının karelerinin toplamının karekökü olan Frobenius normundan büyük olamaz (@eq:rn-frobenius-bound). $H_f$ matrisinin her elemanı $\mathbf{a}$ noktasında süreklidir ve $\lVert \mathbf{c} - \mathbf{a} \rVert \le \lVert \mathbf{h} \rVert$ olur. Böylece $\mathbf{h} \to \mathbf{0}$ iken $\lVert H_f(\mathbf{c}) - H_f(\mathbf{a}) \rVert \to 0$ ve $|R(\mathbf{h})| / \lVert \mathbf{h} \rVert^2 \to 0$ olur.
:::

$\mathbf{h}$ cinsinden 2. dereceden şu polinom,
$$ T_2(\mathbf{h}) = f(\mathbf{a}) + \nabla f(\mathbf{a}) \cdot \mathbf{h} + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} , $$
$f$ fonksiyonunun $\mathbf{a}$ noktasındaki ikinci mertebeden Taylor polinomudur. İki değişkenli durumda, $\mathbf{h} = (h, k)$ ve $f_{xy} = f_{yx}$ simetrisiyle şu olur:
$$ T_2(h, k) = f + f_x h + f_y k + \tfrac12 \big( f_{xx} h^2 + 2 f_{xy} hk + f_{yy} k^2 \big) , $$ {#eq:hder-taylor-two-variables}
Burada bütün türevler $\mathbf{a}$ noktasında alınır.

::: example ex:hder-taylor-exp-cos (Kuadratik bir yaklaşım)
$f(x, y) = e^x \cos y$ ve $\mathbf{a} = (0, 0)$ olsun. Orijinde $f = f_x = f_{xx} = 1$, $f_y = f_{xy} = 0$ ve $f_{yy} = -1$ olur, dolayısıyla
$$ e^x \cos y \approx T_2(x, y) = 1 + x + \tfrac12 (x^2 - y^2) . $$
$(0.1, 0.2)$ noktasında fonksiyonun değeri $1.083141$, polinomun değeri $1.085$'tir. $0.0019$ olan hata, $\lVert \mathbf{h} \rVert^2 = 0.05$ yanında küçüktür; teoremin 2. maddesi de bunu söyler. $1 + x = 1.1$ afin yaklaşımının hatası $0.017$'dir. @fig:hder-quadratic-approx içindeki resim, orijin yakınında $f$ fonksiyonunun grafiğini ve $T_2$ polinomunun grafiğini gösterir.
:::

::: figure fig:hder-quadratic-approx {fig=n2-quadratic-approx width=0.7}
$|x|, |y| \le 1$ karesi üzerinde $f(x, y) = e^x \cos y$ fonksiyonunun grafiği (düz çizgi) ve onun orijindeki ikinci mertebeden Taylor polinomunun, $1 + x + \tfrac12 (x^2 - y^2)$ polinomunun, grafiği (kesik çizgi). İki yüzey orijinde ikinci mertebeden temas eder ve köşelerde birbirinden uzaklaşır.
:::

$\nabla f(\mathbf{a}) = \mathbf{0}$ olan bir noktanın yakınında grafiğin biçimini kuadratik terim belirler. Orada $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a})$ farkı, daha küçük mertebeden bir hata farkıyla $\tfrac12 \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \mathbf{h}$ değerine eşittir. Kuadratik form her $\mathbf{h} \ne \mathbf{0}$ için pozitifse grafik bir çanağa benzer; negatifse bir kubbeye benzer; iki işareti de alıyorsa bir eyere benzer. @fig:hder-hessian-shapes içindeki resim üç biçimi gösterir. Bölüm 7 bu resmi ikinci türev testine dönüştürür.

::: check chk:hder-taylor
1. $f(x, y) = \sin(x + 2y)$ fonksiyonunun orijindeki ikinci mertebeden Taylor polinomunu bulun.
2. $f(x, y) = x^2 y$ için $\mathbf{a} = (1, 1)$ ve $\mathbf{h} = (1, 2)$ alarak $\varphi(t) = f(\mathbf{a} + t\mathbf{h})$ yazın ve @eq:hder-second-along-segment bağıntısını $t = 0$ için kontrol edin.
:::
