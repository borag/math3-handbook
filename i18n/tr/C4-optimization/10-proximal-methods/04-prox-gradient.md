---
title: Proksimal gradyan yöntemi
source: content/C4-optimization/10-proximal-methods/04-prox-gradient.md
source_hash: "4a90af28"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok problem, pürüzsüz bir fonksiyonla köşeleri olan bir fonksiyonun toplamıdır ve ikincisinin proksimal operatörü kolay hesaplanır. $F$ şöyle olsun:
$$ F(x) = f(x) + g(x) , $$ {#eq:prox-composite}
burada $f \colon \mathbb{R}^n \to \mathbb{R}$ dışbükey ve L-pürüzsüzdür (@def:cvxf-l-smooth), $g$ ise has, dışbükey ve kapalıdır. $F$'nin bir $x^*$ minimum noktası olduğunu varsayarız ve $F^* = F(x^*)$ yazarız.

## Yöntem

Bir $y$ noktasında $f$'yi @thm:cvxf-descent-lemma içindeki modeliyle değiştirin ve $g$'yi olduğu gibi bırakın:
$$ f(y) + \langle \nabla f(y), x - y \rangle + \frac{L}{2} \lVert x - y \rVert^2 + g(x) . $$
Bu fonksiyon $F$'nin üstünde kalır ve $x = y$ noktasında $F$'ye eşittir. Kare tamamlanınca bu fonksiyonun minimum noktasının $\operatorname{prox}_{g/L} \big( y - \nabla f(y)/L \big)$ olduğu görülür.

::: definition def:prox-gradient-method (Proksimal gradyan yöntemi)
@eq:prox-composite için **proksimal gradyan yöntemi** (proximal gradient method) $x_0$ noktasından başlar ve şu noktaları alır:
$$ x_{k+1} = \operatorname{prox}_{g/L} \Big( x_k - \frac{1}{L} \nabla f(x_k) \Big) , \qquad k = 0, 1, 2, \dots $$ {#eq:prox-gradient}
:::

::: lean def:prox-gradient-method
:::

Her adım, $f$ üzerinde bir gradyan adımı, yani ileri adım, ardından $g$ üzerinde bir proksimal adım, yani geri adımdır. Yönteme ileri-geri ayırma da denir [@lions1979]. Üç durum tanıdıktır. $g = 0$ ise yöntem, $1/L$ adımlı gradyan inişidir. $g = \iota_C$ ise @prop:prox-indicator-projection onu Bölüm 6'daki izdüşümlü gradyan yöntemi yapar (@def:gdes-projected-gradient). $f = 0$ ise yöntem proksimal nokta yöntemidir.

$G_{1/L}(x) = L \big( x - \operatorname{prox}_{g/L}(x - \nabla f(x)/L) \big)$ vektörü, $\iota_C$ yerine $g$ alınmış hâliyle @def:gdes-gradient-mapping içindeki gradyan dönüşümüdür. Aşağıda göstereceğimiz gibi, bu vektör $F$'nin minimum noktalarında ve yalnızca bu noktalarda sıfırdır; $\lVert G_{1/L}(x) \rVert$ durdurma için doğal bir testtir.

## Hız

Analiz tek bir eşitsizliğe dayanır; bu, bir proksimal adım için @eq:nest-basic eşitsizliğinin benzeridir.

$y \in \mathbb{R}^n$, $y^+ = \operatorname{prox}_{g/L}(y - \nabla f(y)/L)$ ve $d = y^+ - y$ olsun. @eq:cvxf-descent iniş lemması ve $f$'nin $y$ noktasındaki dışbükeyliği (@eq:cvxf-first-order), her $x$ için $f(y^+) \le f(x) + \langle \nabla f(y), y^+ - x \rangle + \frac{L}{2} \lVert d \rVert^2$ verir. @prop:prox-characterization gereğince $-\nabla f(y) - L d \in \partial g(y^+)$ olur, dolayısıyla $g(y^+) \le g(x) + \langle \nabla f(y) + L d, x - y^+ \rangle$ elde ederiz. İki sınırı toplayın. $\nabla f(y)$ içeren terimler birbirini götürür ve $\langle d, x - y^+ \rangle = \langle d, x - y \rangle - \lVert d \rVert^2$ olur. Böylece her $x$ için şu eşitsizlik geçerlidir:
$$ F(x) - F(y^+) \ge \frac{L}{2} \lVert y^+ - y \rVert^2 + L \langle y^+ - y, y - x \rangle . $$ {#eq:prox-basic}
@eq:prox-gradient yönteminin sabit noktaları $F$'nin minimum noktalarıdır. $y^+ = y$ ise @eq:prox-basic her $x$ için $F(x) \ge F(y)$ der. $y$, $F$'yi minimize ediyorsa $x = y$ için @eq:prox-basic, $0 \ge F(y) - F(y^+) \ge \frac{L}{2} \lVert y^+ - y \rVert^2$ verir; yani $y^+ = y$ olur.

$f$ aynı zamanda $\mu$-kuvvetli dışbükey ise (@def:cvxf-strongly-convex), dışbükeylik sınırı $\frac{\mu}{2} \lVert x - y \rVert^2$ terimini kazanır ve @eq:prox-basic eşitsizliğinin sağ yanı da onu kazanır.

::: theorem thm:prox-gradient-rate (Proksimal gradyan yönteminin hızı) {lean="none: Mathlib has no convergence rates for the proximal gradient method"}
$f$ dışbükey ve L-pürüzsüz, $g$ has, dışbükey ve kapalı olsun ve $x^*$, $F = f + g$ fonksiyonunu minimize etsin. @eq:prox-gradient yöntemini $x_0 \in \operatorname{dom} g$ noktasından çalıştırın.

1. $F(x_k)$ değerleri artmaz ve $k \ge 1$ için şu eşitsizlik geçerlidir:
$$ F(x_k) - F^* \le \frac{L \lVert x_0 - x^* \rVert^2}{2k} . $$ {#eq:prox-gradient-rate}
2. $f$ aynı zamanda $\mu$-kuvvetli dışbükey ise $\lVert x_k - x^* \rVert^2 \le (1 - \mu/L)^k \lVert x_0 - x^* \rVert^2$ olur.
:::

İspatın planı, izdüşüm yerine proksimal operatör konarak @thm:gdes-projected-rate ispatını izler; ayrıntıları @exr:prox-gradient-rate-proof ister.

1. @eq:prox-basic eşitsizliğini $y = x_j$ için uygulayın; böylece $y^+ = x_{j+1}$ olur. $x = x_j$ için $F(x_j) - F(x_{j+1}) \ge \frac{L}{2} \lVert x_{j+1} - x_j \rVert^2$ elde edilir, dolayısıyla değerler artmaz.
2. $x = x^*$ için tam kareye tamamlayın: $\frac{L}{2} \lVert d \rVert^2 + L \langle d, x_j - x^* \rangle = \frac{L}{2} \big( \lVert x_{j+1} - x^* \rVert^2 - \lVert x_j - x^* \rVert^2 \big)$. $j < k$ üzerinden toplayın. Uzaklıklar teleskopik olarak sadeleşir ve değerlerin monotonluğu $k (F(x_k) - F^*) \le \sum_{j=1}^k (F(x_j) - F^*)$ verir.
3. Kuvvetli dışbükeylik altında, aynı adım ek $\frac{\mu}{2} \lVert x_j - x^* \rVert^2$ terimi ve $F^* \le F(x_{j+1})$ ile $\lVert x_{j+1} - x^* \rVert^2 \le (1 - \mu/L) \lVert x_j - x^* \rVert^2$ verir.

Bu hızlar, pürüzsüz bir fonksiyon üzerindeki gradyan inişinin hızlarıdır (@thm:gdes-convex-rate, @thm:gdes-strong-rate). $g$'nin köşeleri hiçbir maliyet getirmez, çünkü yöntem $g$'nin gradyanını hiç almaz.

## Lasso

Bölümün başındaki örneğin ceza biçimi, proksimal yöntemleri yaygınlaştıran problemdir.

::: definition def:prox-lasso (Lasso)
$A$, $m \times n$ boyutlu bir matris, $b \in \mathbb{R}^m$ ve $\lambda > 0$ olsun. Şu probleme **lasso** denir:
$$ \text{minimize edin:} \quad F(x) = \frac12 \lVert Ax - b \rVert^2 + \lambda \lVert x \rVert_1 . $$ {#eq:prox-lasso}
:::

::: lean def:prox-lasso
:::

Bunu 1996'da R. Tibshirani önerdi [@tibshirani1996]. Bölüm 4 onun ağırlığını $\tau$ ile yazar ve dualini @eq:ldual-lasso-dual olarak türetir. Burada $f(x) = \frac12 \lVert Ax - b \rVert^2$ fonksiyonunun gradyanı $A^{\mathsf T}(Ax - b)$, sabiti ise $A^{\mathsf T} A$'nın en büyük özdeğeri olan $L = \lVert A \rVert^2$ değeridir. @prop:prox-soft-thresholding gereğince @eq:prox-gradient adımı şudur:
$$ x_{k+1} = S_{\lambda/L} \Big( x_k - \frac{1}{L} A^{\mathsf T} (A x_k - b) \Big) . $$ {#eq:prox-ista}
Bu, ISTA'dır (iterative shrinkage-thresholding algorithm), yani yinelemeli büzme-eşikleme algoritmasıdır. I. Daubechies ve ortak yazarları yakınsamasını 2004'te ispatladı [@daubechies2004]. Bir adım, $A$ ile bir çarpıma ve $A^{\mathsf T}$ ile bir çarpıma mal olur; bu yaklaşık $4mn$ işlemdir.

$A = I$ için $L = 1$ olur ve herhangi bir $x_0$'dan atılan tek adım $x_1 = S_\lambda(x_0 - (x_0 - b)) = S_\lambda(b)$ verir; bu kesin çözümdür. Örneğin $\frac12 (x - 3)^2 + \lvert x \rvert$ fonksiyonunun minimum noktası $S_1(3) = 2$'dir.

::: proposition prop:prox-lasso-zero (Lasso ne zaman sıfır verir)
$x = 0$ noktası @eq:prox-lasso problemini ancak ve ancak $\lambda \ge \lambda_{\max} = \lVert A^{\mathsf T} b \rVert_\infty$ ise çözer.
:::

::: proof
@eq:prox-basic eşitsizliğinden sonra gösterdiğimiz gibi, $F$'nin minimum noktaları @eq:prox-gradient yönteminin sabit noktalarıdır. Dolayısıyla $0$ ancak ve ancak @eq:prox-ista adımı $0$'ı $0$'a götürüyorsa, yani $S_{\lambda/L}(A^{\mathsf T} b / L) = 0$ ise bir çözümdür. @eq:prox-soft gereğince bu, her $i$ için $\lvert (A^{\mathsf T} b)_i \rvert / L \le \lambda / L$ demektir.
:::

::: lean prop:prox-lasso-zero
:::

Bölüm 4 aynı sayıyı dualden bulmuştu. $\lambda$ için bir arama buradan başlar.

## Geri izleme

$L$ sabiti bilinmiyor olabilir ya da çözüm yakınındaki eğrilikten büyük olabilir. Geri izleme, modele uygulanan @alg:gdes-backtracking testiyle işe yarayan bir adım bulur.

::: algorithm alg:prox-ista (Geri izlemeli proksimal gradyan yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $f$ ve gradyanı, $\operatorname{prox}_{\lambda g}$ operatörü, bir $x_0$ başlangıç noktası, bir $L_0 > 0$ ilk tahmini, bir $\eta > 1$ çarpanı ve bir $n$ adım sayısı.
1. $x = x_0$ ve $L = L_0$ olsun
2. $k = 0, 1, \dots, n - 1$ için:
3. | $z = \operatorname{prox}_{g/L}(x - \nabla f(x)/L)$ olsun
4. | $f(z) > f(x) + \langle \nabla f(x), z - x \rangle + \frac{L}{2} \lVert z - x \rVert^2$ olduğu sürece:
5. | | $L = \eta L$ ve $z = \operatorname{prox}_{g/L}(x - \nabla f(x)/L)$ olsun
6. | $x = z$ olsun
7. $x$ döndürün
:::

Satır 4'teki test, yeni noktadaki iniş lemmasıdır; @eq:prox-basic ispatının $L$ hakkında kullandığı tek olgu budur. Bu yüzden @thm:prox-gradient-rate, $L$ yerine $\max(L_0, \eta L)$ ile geçerlidir. $L$ gerçek sabite ulaşınca test geçer; bu yüzden $L$ en çok $\lceil \log_\eta (L / L_0) \rceil$ kez büyür. Lasso için test, $d = z - x$ olmak üzere $\lVert A d \rVert^2 \le L \lVert d \rVert^2$ biçimindedir ve `ISTABacktrack` fonksiyonu bunu, $f$'nin birbirine yakın iki değerini çıkarmanın yol açacağı basamak kaybı olmadan hesaplar:

```go file=examples/C4/proximal/proximal.go region=backtrack
z := p.proxStep(x, L)
d := make([]float64, len(x))
for i := range d {
    d[i] = z[i] - x[i]
}
tr.Evals++
// f(z) ≤ f(x) + ⟨∇f(x), d⟩ + (L/2)‖d‖² is ‖Ad‖² ≤ L‖d‖² for f = ½‖Ax − b‖², with no cancellation
if Ad := MulVec(p.A, d); Dot(Ad, Ad) <= L*Dot(d, d) {
    x = z
    break
}
L *= eta
```

@sec:prox-fista kısmındaki lasso probleminde, $L = \lVert A \rVert^2 = 2.84047$ için sabit $1/L$ adımlı ISTA, $F(x_k) - F^*$ değerini $10^{-6}$'nın altına indirmek için $602$ adım ister. $L_0 = 1$ ve $\eta = 2$ ile geri izleme $L = 2$ değerinde durur ve $423$ adım ister (`TestLassoCounts`). Daha uzun olan $1/2$ adımı testi geçer, çünkü $f$'nin $d$ adımları boyunca eğriliği $\lVert A \rVert^2$ değerinden küçüktür.

## Lasso yolu

Uygulamada lassoyu birçok $\lambda$ değeri için çözer ve birini, yeni verilere uyumuna göre seçeriz (@sec:prox-link-p2). Her çözüm bir önceki çözümden başlar; buna sıcak başlangıç denir.

::: algorithm alg:prox-lasso-path (Lasso yolu) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
Girdi: $A$, $b$, bir $N$ ağırlık sayısı, bir $\theta \in (0, 1)$ oranı, bir $\varepsilon$ toleransı.
1. $\lambda_{\max} = \lVert A^{\mathsf T} b \rVert_\infty$, $L = \lVert A \rVert^2$ ve $x = 0$ olsun
2. $j = 0, 1, \dots, N$ için:
3. | $\lambda = \lambda_{\max} \theta^j$ olsun
4. | $x$ noktasından başlayarak, bu $\lambda$ ile @eq:prox-lasso üzerinde yeniden başlatmalı FISTA'yı (@alg:prox-fista), $x$'teki değişim $\varepsilon$'dan küçük olana kadar çalıştırın
5. | $x_j = x$ olarak kaydedin
6. $x_0, x_1, \dots, x_N$ döndürün
:::

`LassoPath` fonksiyonu çözücüyü $50$ adımlık bloklar hâlinde çalıştırır:

```go file=examples/C4/proximal/proximal.go region=path
tr := FISTA(p, x, L, 50, true) // 50 steps from the warm start
done := Dist(tr.X, x) <= tol
x = tr.X
```

@fig:prox-lasso-path, $30$ denklemli ve $8$ değişkenli bir problemin yolunu izler; burada $x^\circ = (1, 0, -1, 0, 1, 0, -1, 0)$ olmak üzere $b = A x^\circ + 0.01 e$'dir. Bu problemde $\lambda_{\max} = 0.3463747$ olur ve bu değer $A^{\mathsf T} b$'nin $6$ numaralı elemanında alınır (saymaya $0$'dan başlıyoruz). Dolayısıyla @prop:prox-lasso-zero önermesinin öngördüğü gibi $0$'dan ilk ayrılan eleman $x_6$'dır.

::: figure fig:prox-lasso-path {fig=c4-prox-lasso-path width=0.8}
$30$ denklemli ve $8$ değişkenli bir problemin lasso yolu: çözümün elemanları, $\lambda_{\max}$ değerinden $\lambda_{\max}/100$ değerine kadar $\lambda$'ya karşı, logaritmik ölçekte. $\lambda = \lambda_{\max} 10^{-j/40}$ için $x_6$ elemanı $j = 1$'de $0$'dan ayrılır, ardından $x_0$ ve $x_2$ $j = 2$'de, $x_4$ ise $j = 9$'da ayrılır. $x^\circ$ içinde $0$ olan $x_1$ ve $x_5$ elemanları ancak $j = 58$'de ve $j = 65$'te girer (soluk). $x_3$ ve $x_7$ elemanları $0$ kalır. $\lambda_{\max}/100$ değerinde çözüm, $x^\circ$ noktasından $0.0533$ uzaklıktadır.
:::

$x^\circ$ içinde sıfırdan farklı olan dört eleman ilk olarak, diğerlerinden çok önce girer. Lasso, $x^\circ$'nin desteğini gürültülü $30$ denklemden bulmuştur.

Bölüm 4'teki dual, durdurma için bir test verir. Herhangi bir $x$ için, $r = b - Ax$ olmak üzere $y = r \min(1, \lambda / \lVert A^{\mathsf T} r \rVert_\infty)$ noktası, $\tau = \lambda$ ile @eq:ldual-lasso-dual için olurludur. @thm:ldual-fenchel gereğince $F(x) - \langle b, y \rangle + \frac12 \lVert y \rVert^2$ boşluğu $F(x) - F^*$ farkını üstten sınırlar ve $0$'a yakınsar.

::: check chk:prox-gradient
$A$, köşegen elemanları $1$ ve $2$ olan $2 \times 2$ köşegen matris, $b = (3, 2)$ ve $\lambda = 1$ olsun. $L$ ve $\lambda_{\max}$ değerlerini bulun. $x_0 = 0$ noktasından @eq:prox-ista yönteminin iki adımını çalıştırın. İkinci elemanın bir adımdan sonra kesin olduğunu ve birinci elemanın hatasının her adımda $\frac34$ katına indiğini gösterin.
:::
