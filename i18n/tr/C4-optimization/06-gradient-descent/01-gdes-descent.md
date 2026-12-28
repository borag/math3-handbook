---
title: İniş yöntemleri
source: content/C4-optimization/06-gradient-descent/01-gdes-descent.md
source_hash: "af292a84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, [[gradient-descent|gradyan inişi]] yöntemini tanıtmıştı: @eq:ext-descent-step içindeki $x_{k+1} = x_k - t_k \nabla f(x_k)$ adımı; burada $t_k$ adımı yarılamayla bulunur (@alg:gradient-descent). Bu bölümdeki hızlar, L-pürüzsüz bir fonksiyonun $L$ sabitine (@def:cvxf-l-smooth) ve kuvvetli dışbükey bir fonksiyonun $\mu$ modülüne (@def:cvxf-strongly-convex) bağlıdır.

Bölümün tamamında $f \colon \mathbb{R}^n \to \mathbb{R}$ türevlenebilirdir, $f^* = \inf f$ olur ve varsa $x^*$ bir minimum noktasıdır. $x_k$ yinelemesindeki gradyanı $g_k = \nabla f(x_k)$ ile yazarız.

## İniş yönleri ve adımlar

::: definition def:gdes-descent-direction (İniş yönü)
$\langle \nabla f(x), d \rangle < 0$ olduğunda, $d \in \mathbb{R}^n$ vektörüne $f$ fonksiyonunun $x$ noktasındaki **iniş yönü** (descent direction) denir.
:::

::: lean def:gdes-descent-direction
:::

Bir iniş yönü boyunca $f$, bütün küçük adımlar için azalır: $\varphi(t) = f(x + t d)$ için $\varphi'(0) = \langle \nabla f(x), d \rangle < 0$ olur. $d$ birim vektörleri arasında Cauchy-Schwarz eşitsizliği $\langle \nabla f(x), d \rangle \ge - \lVert \nabla f(x) \rVert$ verir ve eşitlik ancak ve ancak $d = -\nabla f(x) / \lVert \nabla f(x) \rVert$ ise sağlanır. Demek ki negatif gradyan en dik iniş yönüdür. Simetrik pozitif tanımlı bir $D$ ve $\nabla f(x) \ne 0$ için $-D \nabla f(x)$ vektörü de bir iniş yönüdür. Bölüm 8'deki Newton yöntemi $D$ matrisini ters Hesse matrisi olarak alır.

::: definition def:gdes-step-size (Adım uzunluğu)
Bir $x_0$ noktasından başlayan gradyan inişi şu yinelemedir:
$$ x_{k+1} = x_k - t_k \nabla f(x_k) , \qquad k = 0, 1, 2, \dots $$ {#eq:gdes-iteration}
$t_k > 0$ sayısına $k$. adımın **adım uzunluğu** (step size) denir.
:::

::: lean def:gdes-step-size
:::

Makine öğrenmesinde adım uzunluğuna öğrenme oranı denir. Adım uzunluğu sabit olabilir, $t_k = t$; kesin olabilir, yani $t \ge 0$ üzerinde $t \mapsto f(x_k - t g_k)$ fonksiyonunu minimize edebilir; ya da @alg:gradient-descent içindeki geri izleme gibi bir doğru araması ile bulunabilir. @sec:gdes-line-search son ikisini ele alır.

Yalnızca uğradığı noktalardaki $f(x)$ değerlerini ve $\nabla f(x)$ gradyanlarını kullanan bir yönteme **birinci mertebeden yöntem** (first-order method) denir. Gradyan inişi bunlardan biridir. Bölüm 7, böyle bir yöntemin ulaşabileceği en iyi hızı bulur.

## Sabit adım uzunluğuyla tek adım

$y = x - t \nabla f(x)$ noktasında uygulanan iniş lemması (@thm:cvxf-descent-lemma), tek bir adım için temel kestirimi verir.

::: proposition prop:gdes-one-step (Sabit adım uzunluğuyla tek adım)
$f$ L-pürüzsüz olsun, $x \in \mathbb{R}^n$ alalım ve $g = \nabla f(x)$ olsun. O zaman her $t > 0$ için
$$ f(x - t g) \le f(x) - t \Big( 1 - \frac{L t}{2} \Big) \lVert g \rVert^2 . $$ {#eq:gdes-one-step}
Özel olarak $0 < t < 2/L$ ve $g \ne 0$ ise $f(x - t g) < f(x)$ olur.
:::

::: proof
$y - x = -t g$ alınarak @eq:cvxf-descent gereğince şu elde edilir:
$$ f(x - t g) \le f(x) + \langle g, -t g \rangle + \frac{L}{2} \lVert t g \rVert^2 = f(x) - t \lVert g \rVert^2 + \frac{L t^2}{2} \lVert g \rVert^2 , $$
Bu da @eq:gdes-one-step eşitsizliğidir. $0 < t < 2/L$ için $t(1 - Lt/2)$ çarpanı pozitiftir.
:::

::: lean prop:gdes-one-step
:::

$t(1 - Lt/2)$ çarpanı $t = 1/L$ noktasında en büyüktür ve orada $1/(2L)$ değerine eşittir. Bu, @eq:cvxf-sufficient-decrease içindeki yeterli azalmadır: $f(x_{k+1}) \le f(x_k) - \frac{1}{2L} \lVert g_k \rVert^2$. @fig:gdes-descent-lemma içindeki resimde $1/L$ adımı, $f$ grafiğinin üstünde kalan @eq:cvxf-descent parabolünün en alçak noktasına gider. @exr:gdes-lean-step alıştırması cebiri Lean ile kontrol eder.

::: figure fig:gdes-descent-lemma {fig=c4-gdes-descent-lemma width=0.8}
$L = 0.45$ olan $f(x) = \log(1 + e^x) + \frac{1}{10} x^2$ fonksiyonunda $t = 1/L$ ile gradyan inişinin bir adımı. $u$ parabolü, $x_k = 3$ noktasındaki @eq:cvxf-descent üst sınırıdır. Minimum noktası $x_{k+1} = x_k - f'(x_k)/L \approx -0.450$ noktasıdır ve orada $u$ fonksiyonunun değeri $f(x_k) - f'(x_k)^2/(2L) \approx 1.270$ olur. $f(x_{k+1}) \approx 0.514$ değeri bundan da düşüktür.
:::

## Sabit adım uzunluklu algoritma

::: algorithm alg:gdes-fixed (Sabit adım uzunluklu gradyan inişi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, bir $x_0$ başlangıç noktası, bir $t > 0$ adımı ve bir $n$ adım sayısı.
1. $x = x_0$ ve $g = \nabla f(x)$ olsun; $f(x)$ ve $\lVert g \rVert$ değerlerini kaydedin
2. $k = 0, 1, \dots, n - 1$ için:
3. | $x = x - t g$ ve $g = \nabla f(x)$ olsun
4. | $f(x)$ ve $\lVert g \rVert$ değerlerini kaydedin
5. $x$ ve kaydı döndürün
:::

`examples/C4/gradient/` içindeki `Fixed` fonksiyonu algoritmayı izler. Döngü gövdesi şudur:

```go file=examples/C4/gradient/gradient.go region=fixed
for i := range x {
    x[i] -= t * g[i] // x_{k+1} = x_k − t ∇f(x_k)
}
g = p.Grad(x)
```

Uygulamada döngü $\lVert g \rVert$ küçüldüğünde durur (@sec:gdes-practice).

## Vadi üzerinde yöntem

@eq:gdes-valley vadisinde, yani $\kappa \ge 1$ için $f(x, y) = \frac12 (x^2 + \kappa y^2)$ fonksiyonunda $\mu = 1$, $L = \kappa$ ve $f^* = 0$ olur (@prop:cvxf-hessian-bounds). $t$ uzunluğundaki bir adım şu dönüşümü yapar:
$$ (x, y) \mapsto \big( (1 - t) x, \, (1 - \kappa t) y \big) . $$ {#eq:gdes-valley-step}
Dik yön için $\lvert 1 - \kappa t \rvert \le 1$ gerekir, yani $t \le 2/L$. O zaman düz yöndeki $1 - t$ çarpanı en az $1 - 2/\kappa$ olur ve $\kappa$ büyükken 1'e yakındır.

@fig:gdes-step-sizes içindeki resim, $\kappa = 10$ için $(10, 1)$ noktasından başlayan dört sabit adımı gösterir. $t = 1/L = 0.1$ ile ilk adım $y$'yi yok eder, sonra $x_k = 10 \cdot 0.9^k$ olur, dolayısıyla
$$ f(x_k, y_k) = 50 \cdot 0.81^k \qquad (k \ge 1) . $$
Bu değer $10^{-3}$'ün altına ilk kez $k = 52$ için iner. $\kappa = 100$ için $(1, 1)$ noktasından $t = 1/100$ ile $f = \frac12 \cdot 0.99^{2k}$ değeri $10^{-6}$'nın altına ilk kez $k = 653$ için iner. `TestFixedKappa10` ve `TestFixedKappa100` testleri iki sayıyı da kontrol eder.

::: figure fig:gdes-step-sizes {fig=c4-gdes-step-sizes width=1.0}
$f(x, y) = \frac12 (x^2 + 10 y^2)$ fonksiyonunda $(10, 1)$ noktasından dört sabit adımla gradyan inişi; burada $L = 10$ olur. Her panel $x_0, \dots, x_{12}$ noktalarını ve $f = 55$, $20$, $5$ ve $1$ düzey kümelerini gösterir. (a) $t = 0.5/L$: çarpanlar $0.95$ ve $0.5$ olur. (b) $t = 1/L$: $y$ bir adımdan sonra yok olur. (c) $t = 2/L$: $y$, $1$ ile $-1$ arasında sıçrar ve $f(x_k)$ değeri $5$'e yakınsar. (d) $t = 2.1/L$: $-1.1$ çarpanı $y$'yi büyütür ve yöntem ıraksar. 200 adımdan sonra $f$ değeri (a) panelinde $10^{-3}$'ün altında, (b) panelinde $10^{-8}$'in altında, (c) panelinde kayan noktalı aritmetikte $5$'e eşit, (d) panelinde ise $10^3$'ün üstündedir (`TestStepSizes`).
:::

$2/L$ adımı $x$'i $1/L$ adımından daha hızlı hareket ettirir ama $y$'yi hiçbir zaman yok etmez. En iyi sabit adım iki çarpanı dengeler; @sec:gdes-strong onu bulur: $2/(\mu + L) = 2/11$. Kesin adımlarla yol zikzak çizer (@fig:gdes-opening).

## Hız nedir

Yakınsama hızı, $k$ adım sonraki bir hatayı, bütün bir fonksiyon sınıfı için $k$'nin bir fonksiyonuyla sınırlar. Hatalar; $f(x_k) - f^*$ farkı, $\lVert x_k - x^* \rVert$ uzaklığı ve $\lVert \nabla f(x_k) \rVert$ normudur. Vadide $t = 1/L$ ile fark $f(x_k) - f^* = c q^k$ olur; burada $q = (1 - 1/\kappa)^2$'dir. Dolayısıyla şu eşitlik geçerlidir:
$$ \log_{10} \big( f(x_k) - f^* \big) = \log_{10} c + k \log_{10} q . $$
$k$'ye karşı çizildiğinde bu, eğimi $\log_{10} q < 0$ olan bir doğrudur: her adım aynı sayıda basamak kazandırır. Bu, N1 anlamında [[order-of-convergence|doğrusal yakınsama]]dır ve kuvvetli dışbükey fonksiyonlar için @sec:gdes-strong kısmında ispatlanır. Dışbükey fonksiyonlarda fark $1/k$ gibi azalabilir; bu da $\log k$'ye karşı çizildiğinde bir doğrudur (@sec:gdes-convex).

::: check chk:gdes-descent
$f(x, y) = x^2 + 2y^2$ olsun. $d = (1, -1)$, $(1, 1)$ noktasında bir iniş yönü müdür? $f$ fonksiyonunun $L$ sabiti nedir? @prop:gdes-one-step, hangi sabit $t$ adımları için $f$ değerinin $(1, 1)$ noktasından atılan adımda azalacağını garanti eder ve hangi $t$ en iyi garantiyi verir?
:::
