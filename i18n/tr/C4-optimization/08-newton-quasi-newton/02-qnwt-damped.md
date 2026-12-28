---
title: Sönümlü Newton yöntemi ve Newton azalması
source: content/C4-optimization/08-newton-quasi-newton/02-qnwt-damped.md
source_hash: "7f5f15df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rosenbrock fonksiyonuna uygulanan saf Newton yöntemi, tek bir adımda $f$ değerini $4.73$'ten $1411.8$'e çıkardı. Çare, Bölüm 6'daki doğru aramasıdır: Newton adımının yönünü koruyun ve $f$ yeterince azalana kadar adımı kısaltın.

::: proposition prop:qnwt-descent (Newton adımı bir iniş yönüdür)
$\nabla^2 f(x)$ pozitif tanımlı ve $\nabla f(x) \ne 0$ ise, $p = -\nabla^2 f(x)^{-1} \nabla f(x)$ Newton adımı, $f$ için $x$ noktasında bir iniş yönüdür (@def:gdes-descent-direction).
:::

::: proof
Pozitif tanımlı bir matrisin tersi de pozitif tanımlıdır. Bu yüzden $\nabla f(x)^{\mathsf T} p = - \nabla f(x)^{\mathsf T} \nabla^2 f(x)^{-1} \nabla f(x) < 0$ olur.
:::

::: lean prop:qnwt-descent
:::

Bu, @def:gdes-descent-direction sonrasındaki açıklamanın $D = \nabla^2 f(x)^{-1}$ durumudur.

## Newton azalması

İspattaki $-\nabla f(x)^{\mathsf T} p$ sayısı, $x$'in minimum noktasından ne kadar uzak olduğunu koordinatlara bağlı olmayan bir biçimde ölçer.

::: definition def:qnwt-decrement (Newton azalması)
$\nabla^2 f(x)$ pozitif tanımlı olsun. $f$'nin $x$ noktasındaki **Newton azalması** (Newton decrement) şudur:
$$ \lambda(x) = \big( \nabla f(x)^{\mathsf T} \nabla^2 f(x)^{-1} \nabla f(x) \big)^{1/2} . $$ {#eq:qnwt-decrement}
:::

::: lean def:qnwt-decrement
:::

$p$ Newton adımı olmak üzere $\lambda(x)^2 = -\nabla f(x)^{\mathsf T} p = p^{\mathsf T} \nabla^2 f(x) p$ olur. Yani $\lambda(x)$, Newton adımının Hesse matrisinin verdiği $(v^{\mathsf T} \nabla^2 f(x) v)^{1/2}$ normundaki uzunluğudur. Afin değişmezdir: $g(y) = f(Ay + b)$ için @prop:qnwt-affine-invariance ispatındaki formüller $\lambda_g(y) = \lambda_f(Ay + b)$ sonucunu verir (@exr:qnwt-affine-decrement).

::: proposition prop:qnwt-decrement-bound (Azalma, optimal değere kalan farkı ölçer) {lean="none: the second part needs Hessian bounds for functions of several variables, which Mathlib does not have"}
$\nabla^2 f(x)$ pozitif tanımlı olsun.

1. $x$ noktasındaki @eq:qnwt-model modeli en küçük değer olarak $f(x) - \frac12 \lambda(x)^2$ değerini alır.
2. Her $y \in \mathbb{R}^n$ için $\mu I \preceq \nabla^2 f(y) \preceq M I$ ise, burada $0 < \mu \le M$ ve $f^* = \min f$ olmak üzere,
$$ \frac{\mu}{2M} \lambda(x)^2 \le f(x) - f^* \le \frac{M}{2\mu} \lambda(x)^2 . $$
:::

::: proof
1. Modelin minimum noktası $p$ Newton adımıdır. $\nabla f(x)^{\mathsf T} p = -\lambda^2$ ve $p^{\mathsf T} \nabla^2 f(x) p = \lambda^2$ olduğundan model orada $f(x) - \lambda^2 + \frac12 \lambda^2$ değerini alır.
2. $g = \nabla f(x)$ ve $H = \nabla^2 f(x)$ yazalım. $H^{-1}$'in özdeğerleri $[1/M, 1/\mu]$ aralığındadır, bu yüzden $\lVert g \rVert^2 / M \le \lambda^2 \le \lVert g \rVert^2 / \mu$ olur. @prop:cvxf-hessian-bounds gereğince $f$, $\mu$ modülüyle kuvvetli dışbükeydir ve $M$ sabitiyle L-pürüzsüzdür. @eq:cvxf-pl eşitsizliği $f(x) - f^* \le \lVert g \rVert^2 / (2\mu) \le M \lambda^2 / (2\mu)$ sonucunu verir. $x - g/M$ noktasında iniş lemması (@thm:cvxf-descent-lemma) $f^* \le f(x) - \lVert g \rVert^2 / (2M)$ verir, dolayısıyla $f(x) - f^* \ge \lVert g \rVert^2 / (2M) \ge \mu \lambda^2 / (2M)$ olur.
:::

Birinci madde, $\frac12 \lambda(x)^2$ değerinin modelin öngördüğü azalma olduğunu söyler. Kuadratik bir $f$ için bu, $f(x) - f^*$ farkının ta kendisidir. Bu yüzden yöntemler $\frac12 \lambda(x)^2 \le \varepsilon$ olduğunda durur. İkinci madde bu testi $M/\mu$ çarpanı farkıyla haklı çıkarır ve öz-uyumlu fonksiyonlar teorisi bu çarpanı ortadan kaldırır (aşağıya bakın).

## Sönümlü Newton yöntemi

$\nabla f(x)^{\mathsf T} p = -\lambda(x)^2$ olduğundan, Newton adımı boyunca Armijo koşulu @eq:gdes-armijo $f(x + tp) \le f(x) - \alpha t \lambda(x)^2$ biçimini alır. Geri izleme önce $t = 1$ değerini dener, bu yüzden yöntem, tam Newton adımı $f$'yi yeterince düşürdüğü her durumda o adımı atar.

::: algorithm alg:qnwt-damped-newton (Sönümlü Newton yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$, gradyanı ve Hesse matrisi, bir başlangıç noktası $x_0$, $\alpha \in (0, \frac12)$ ve $\beta \in (0, 1)$ sabitleri, bir tolerans $\varepsilon > 0$ ve bir adım sayısı $n$.
1. $x = x_0$ olsun
2. $k = 0, 1, \dots, n - 1$ için:
3. | $\nabla^2 f(x) \, p = -\nabla f(x)$ denklemini Cholesky ile çözün ve $\lambda^2 = -\nabla f(x)^{\mathsf T} p$ olsun
4. | eğer $\lambda^2 / 2 \le \varepsilon$ ise: $x$ döndürün
5. | $t = 1$ olsun
6. | $f(x + t p) > f(x) - \alpha t \lambda^2$ iken:
7. | | $t = \beta t$ olsun
8. | $x = x + t p$ olsun
9. $x$ döndürün
:::

`examples/C4/newton/` içindeki `Damped` fonksiyonunun döngü gövdesi şöyledir:

```go file=examples/C4/newton/newton.go region=damped-newton
d, lam2, _ := Direction(p.Hess(x), g) // solve the Newton system by Cholesky
tr.Dec = append(tr.Dec, math.Sqrt(lam2))
if lam2/2 <= eps { // the decrement bounds f(x) − f*: stop
    break
}
t := 1.0
for p.F(axpy(x, t, d)) > fx-alpha*t*lam2 { // backtracking on the Newton step
    t *= beta
    tr.Evals++
}
x = axpy(x, t, d)
```

Rosenbrock fonksiyonunda $(-1.2, 1)$ noktasından, $\alpha = 10^{-4}$ ve $\beta = \frac12$ ile ilk adım tamdır ve $f$, $24.2$'den $4.732$'ye düşer. İkinci adım $t = \frac18$ değerine kısaltılır. Toplamda yöntem, gradyanı $10^{-8}$'in altına indirmek için $21$ adım atar ve $f$'yi $50$ kez hesaplar (`TestRosenbrock`). Burada ve aşağıda değer sayısı, koddaki $f$'ye yapılan her çağrıyı, aynı noktadaki tekrarlı çağrılar dâhil, kapsar. `Direction` fonksiyonu ayrıca pozitif tanımlı olmayan bir Hesse matrisini kaydırır; bunu @sec:qnwt-modified kısmı açıklar.

## İki aşama

Boyd ve Vandenberghe'nin yakınsama teorisi [@boyd2004, Kısım 9.5.3] bir çalıştırmayı iki aşamaya böler. Gradyan büyükken her adım $f$'yi en az sabit bir miktar düşürür. Gradyan küçüldüğünde tam adım kabul edilir ve yakınsama karesel olur.

::: theorem thm:qnwt-damped (Sönümlü Newton yönteminin iki aşaması) {lean="none: Mathlib has no convergence results for the damped Newton method"}
$f \colon \mathbb{R}^n \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun ve $0 < \mu \le M$ ile $L > 0$ sabitleri, her $x, y \in \mathbb{R}^n$ için şu koşulları sağlasın:
$$ \mu I \preceq \nabla^2 f(x) \preceq M I , \qquad \lVert \nabla^2 f(x) - \nabla^2 f(y) \rVert \le L \lVert x - y \rVert . $$
@alg:qnwt-damped-newton adımlarını, durma testi olmadan, $\alpha \in (0, \frac12)$ ve $\beta \in (0, 1)$ ile çalıştırın ve şunları tanımlayın:
$$ \eta = \min \big( 1, 3 (1 - 2\alpha) \big) \frac{\mu^2}{L} , \qquad \gamma = \alpha \beta \eta^2 \frac{\mu}{M^2} . $$

1. $\lVert \nabla f(x_k) \rVert \ge \eta$ ise $f(x_{k+1}) \le f(x_k) - \gamma$ olur.
2. $\lVert \nabla f(x_k) \rVert < \eta$ ise doğru araması $t = 1$ alır, $\lVert \nabla f(x_{k+1}) \rVert < \eta$ olur ve
$$ \frac{L}{2\mu^2} \lVert \nabla f(x_{k+1}) \rVert \le \Big( \frac{L}{2\mu^2} \lVert \nabla f(x_k) \rVert \Big)^2 . $$
$f^* = \min f$, $\varepsilon_0 = 2\mu^3 / L^2$ ve $0 < \varepsilon \le \varepsilon_0 / 2$ olsun. O zaman $k$ en az şu sayı kadar olduğunda $f(x_k) - f^* \le \varepsilon$ olur:
$$ \frac{f(x_0) - f^*}{\gamma} + \log_2 \log_2 \frac{\varepsilon_0}{\varepsilon} . $$ {#eq:qnwt-count}
:::

İspatın planı aşağıdadır; ayrıntılar için @exr:qnwt-damped-proof alıştırmasına bakın. $g = \nabla f(x_k)$ yazalım, $p$ Newton adımı olsun ve $\lambda = \lambda(x_k)$ alalım.

1. $\nabla^2 f \preceq M I$ sınırından ve $\lVert p \rVert^2 \le \lambda^2 / \mu$ eşitsizliğinden $f(x_k + tp) \le f(x_k) - t \lambda^2 + \frac{M}{2\mu} t^2 \lambda^2$ elde ederiz. Böylece $t \le \mu / M$ olan her $t$ Armijo testini geçer ve geri izleme $t \ge \beta \mu / M$ ile durur. Azalma en az $\alpha \beta (\mu / M) \lambda^2 \ge \alpha \beta \mu \lVert g \rVert^2 / M^2 \ge \gamma$ olur.
2. Hesse matrisinin ışın boyunca Lipschitz sınırı $f(x_k + p) \le f(x_k) - \lambda^2 \big( \frac12 - \frac{L \lambda}{6 \mu^{3/2}} \big)$ verir. $\lVert g \rVert < \eta$ için parantez en az $\alpha$'dır, dolayısıyla $t = 1$ testi geçer. Sonra $\nabla f(x_k + p) = \int_0^1 \big( \nabla^2 f(x_k + sp) - \nabla^2 f(x_k) \big) p \, ds$ olur ve bunun normu en çok $\frac{L}{2} \lVert p \rVert^2 \le \frac{L}{2\mu^2} \lVert g \rVert^2$ kadardır.
3. $f$ azaldığından birinci madde en çok $(f(x_0) - f^*)/\gamma$ adımda geçerlidir. Bundan sonra ikinci madde hep geçerlidir; $\frac{L}{2\mu^2} \lVert g \rVert$ sayısının, en çok $\frac12$ değerinden başlayarak her adımda karesi alınır ve @eq:cvxf-pl bunu $f(x_k) - f^*$ için bir sınıra çevirir.

@eq:qnwt-count ifadesindeki ikinci terim küçüktür: $\varepsilon = 10^{-20} \varepsilon_0$ için yaklaşık $6.1$ eder. Birinci terim zayıf bir göstergedir. $\mu$, $M$ ve $L$ sabitleri koordinatlara bağlıdır, yöntem ise bağlı değildir (@prop:qnwt-affine-invariance) ve $\gamma$ çoğu zaman çok küçüktür. Her doğruya kısıtlaması $\varphi$, $\lvert \varphi''' \rvert \le 2 (\varphi'')^{3/2}$ eşitsizliğini sağlayan öz-uyumlu fonksiyonlarda aynı iki aşama, yalnızca $\alpha$ ve $\beta$'ya bağlı bir $\gamma$ ile geçerlidir [@boyd2004, Kısım 9.6], [@nesterov2018]. Bölüm 9 bu teoriyi kullanır.

## Bir çalıştırmada iki aşama

$f(x, y) = \log (e^{x + y} + e^{-x} + e^{-y})$ olsun; bu fonksiyon kesin dışbükeydir, minimum noktası $(0, 0)$ ve $f^* = \log 3$'tür. Orijinden uzakta bir üstel terim baskındır ve Hesse matrisi neredeyse $0$'dır. $(10, 2)$ noktasında Newton adımının uzunluğu $8.9 \cdot 10^8$ olur. $\alpha = \frac14$ ve $\beta = \frac12$ ile geri izleme onu $t = 2^{-26}$ değerine kısaltır ve sonraki nokta $(-1.87, 7.93)$ olur. Adımlar şöyledir:
$$ 2^{-26}, \; 2^{-15}, \; \tfrac18, \; 1, \; 1, \; 1, \; 1 , $$
ve $\lambda(x_k)$ azalmaları $1.996 \cdot 10^4$, $367.2$, $2.952$, $0.6347$, $0.1782$, $0.008457$, $2.56 \cdot 10^{-5}$ ve $2.32 \cdot 10^{-10}$ değerleridir (`TestDampedPhases`). $k = 3$'ten itibaren $\lambda(x_{k+1}) \le \lambda(x_k)^2$ olur. Fonksiyon tüm $\mathbb{R}^2$ üzerinde kuvvetli dışbükey değildir, bu yüzden teorem olduğu gibi uygulanmaz, ama @fig:qnwt-damped iki aşamayı gösterir. $(6, 6)$ noktasından başlayan saf Newton yöntemi yaklaşık $(-7.3 \cdot 10^6, -7.3 \cdot 10^6)$ noktasına sıçrar.

::: figure fig:qnwt-damped {fig=c4-qnwt-damped width=0.8}
$\alpha = \frac14$ ve $\beta = \frac12$ ile $\log (e^{x + y} + e^{-x} + e^{-y})$ üzerinde sönümlü Newton yönteminin üç başlangıç noktasından Newton azalması $\lambda(x_k)$, logaritmik ölçekte. İçi boş noktalar $x_k$'den atılan kısaltılmış bir adımı ($t < 1$) gösterir. Noktalı çizgi, $(10, 2)$ noktasından başlayan çalıştırmanın saf aşamasının başlangıcını gösterir. $(6, 6)$ noktasından adımlar $2^{-20}$, $\frac14$, $1$, $1$, $(-8, 4)$ noktasından ise $2^{-12}$, $\frac12$, $1$, $1$, $1$'dir.
:::

::: check chk:qnwt-damped
$f(x) = x - \log x$ olsun ve $x \le 0$ için $f(x) = +\infty$ alınsın. $x_0 = 3$ noktasında Newton adımını ve $\lambda(x_0)$ değerini hesaplayın. $\alpha = \frac14$ ve $\beta = \frac12$ ile geri izlemenin kabul ettiği $t$ adımını bulun. Yeni $x_1$ noktasında $\frac12 \lambda(x_1)^2$ ile $f(x_1) - f^*$ değerlerini karşılaştırın.
:::
