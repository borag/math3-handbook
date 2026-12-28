---
title: Doğrusal olmayan en küçük kareler
source: content/C4-optimization/08-newton-quasi-newton/06-qnwt-gauss-newton.md
source_hash: "1a311667"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x \in \mathbb{R}^n$ parametreli bir model $N \ge n$ ölçümü öngörür. Uyumsuzluklar $r : \mathbb{R}^n \to \mathbb{R}^N$ artık dönüşümünü oluşturur ve $f(x) = \frac12 \lVert r(x) \rVert^2$ ifadesini minimize ederiz. $J(x)$, $r$'nin satırları $\nabla r_i(x)^{\mathsf T}$ olan $N \times n$ [[jacobian-matrix|Jacobi matrisi]] olsun. Zincir kuralı şunu verir:
$$ \nabla f(x) = J(x)^{\mathsf T} r(x) , \qquad \nabla^2 f(x) = J(x)^{\mathsf T} J(x) + \sum_{i=1}^N r_i(x) \, \nabla^2 r_i(x) . $$ {#eq:qnwt-ls-hessian}
Birinci terim yalnızca birinci türevlere ihtiyaç duyar. İkinci terim, artıklar küçük olduğunda ya da $r$ afin dönüşüme yakın olduğunda küçüktür.

## Gauss-Newton yöntemi

::: definition def:qnwt-gauss-newton (Gauss-Newton yöntemi)
$r_k = r(x_k)$ ve $J_k = J(x_k)$ yazalım ve $J_k$'nin tam sütun rankına sahip olduğunu varsayalım. $x_{k+1} = x_k + d_k$ alan yönteme **Gauss-Newton yöntemi** (Gauss-Newton method) denir; burada $d_k$ şu sistemin çözümüdür:
$$ J_k^{\mathsf T} J_k \, d_k = -J_k^{\mathsf T} r_k . $$ {#eq:qnwt-gn}
:::

::: lean def:qnwt-gauss-newton
:::

Bu, @eq:qnwt-newton-system Newton sisteminin, @eq:qnwt-ls-hessian eşitliğindeki ikinci terim atılmış hâlidir. @thm:normal-equations gereğince @eq:qnwt-gn denklemleri, $\min_d \lVert J_k d + r_k \rVert^2$ doğrusal en küçük kareler probleminin normal denklemleridir. Yani $d_k$, $r(x_k + d)$'nin $r_k + J_k d$ doğrusallaştırmasını minimize eder. Uygulamada bu problemi QR çözer (@thm:least-squares-qr).

$J_k^{\mathsf T} J_k$ matrisi, $\nabla^2 f$ pozitif tanımlı olmadığı yerlerde bile pozitif tanımlıdır (@thm:ata-invertible). $\nabla f(x_k) \ne 0$ ise $\nabla f(x_k)^{\mathsf T} d_k = -d_k^{\mathsf T} J_k^{\mathsf T} J_k d_k < 0$ olur ve $d_k$ bir iniş yönüdür (@def:gdes-descent-direction).

## Yerel yakınsama

::: theorem thm:qnwt-gauss-newton (Gauss-Newton yönteminin yerel yakınsaması) {lean="none: Mathlib has no convergence results for the Gauss Newton method"}
$r$, $x^*$ merkezli bir $B$ kapalı yuvarını içeren bir açık kümede sürekli türevlenebilir olsun ve $J(x^*)^{\mathsf T} r(x^*) = 0$ olsun. Her $x, y \in B$ için şunların sağlandığını varsayalım:
$$ J(x)^{\mathsf T} J(x) \succeq s^2 I , \quad \lVert J(x) - J(y) \rVert \le L \lVert x - y \rVert , \quad \lVert J(x) \rVert \le \beta , \quad \lVert (J(x) - J(x^*))^{\mathsf T} r(x^*) \rVert \le \nu \lVert x - x^* \rVert , $$
burada $s > 0$ ve $\nu < s^2$'dir. O zaman $x \in B$ için $x_+ = x + d$ Gauss-Newton noktası şunu sağlar:
$$ \lVert x_+ - x^* \rVert \le \frac{\nu}{s^2} \lVert x - x^* \rVert + \frac{\beta L}{2 s^2} \lVert x - x^* \rVert^2 . $$ {#eq:qnwt-gn-rate}
:::

::: proof
$J = J(x)$, $r = r(x)$ ve $e = x - x^*$ yazalım. @eq:qnwt-gn gereğince $x_+ - x^* = (J^{\mathsf T} J)^{-1} J^{\mathsf T} (J e - r)$ olur. $J(x^*)^{\mathsf T} r(x^*) = 0$ olduğundan $J^{\mathsf T} r(x^*) = (J - J(x^*))^{\mathsf T} r(x^*)$ elde ederiz, dolayısıyla
$$ J^{\mathsf T} (J e - r) = J^{\mathsf T} \bigl( r(x^*) - r(x) + J e \bigr) - (J - J(x^*))^{\mathsf T} r(x^*) . $$
$x$ ile $x^*$ arasındaki doğru parçası $B$ içindedir ve $r(x^*) - r(x) + J e = \int_0^1 \bigl( J(x - te) - J \bigr) (-e) \, dt$ olur. Lipschitz sınırı gereğince bunun normu en çok $\int_0^1 L t \lVert e \rVert^2 \, dt = \frac{L}{2} \lVert e \rVert^2$ olur. Son terimin normu en çok $\nu \lVert e \rVert$ olur ve $\lVert (J^{\mathsf T} J)^{-1} \rVert \le 1/s^2$ sağlanır. $\lVert J^{\mathsf T} \rVert \le \beta$ ile birlikte bu, @eq:qnwt-gn-rate eşitsizliğini verir.
:::

$r$ iki kez türevlenebilirse $x^*$ yakınında en iyi $\nu$, atılan terim olan $S = \sum_i r_i(x^*) \nabla^2 r_i(x^*)$'nin normuna yakındır. $x^*$'a yakın yerlerde @eq:qnwt-gn-rate eşitsizliğinin sağ tarafı, $q < 1$ olmak üzere $q \lVert x - x^* \rVert$ değerinin altındadır ve yinelemeler yakınsar. Üç durum vardır [@nocedal2006, Kısım 10.3].

- Sıfır artık, $r(x^*) = 0$: o zaman $\nu = 0$ olur ve yakınsama karesel olur.
- Küçük artık, $\nu \ll s^2$: yaklaşık $\nu/s^2$ çarpanıyla hızlı doğrusal yakınsama.
- Büyük artık, $\nu \ge s^2$: yöntem $x^*$ yakınında bile yakınsamayabilir ve Newton ya da yarı Newton yöntemleri daha iyidir.

### Çember uydurma

Düzlemdeki $p_1, \dots, p_N$ noktalarına merkezi $c$ ve yarıçapı $R$ olan bir çember uydururuz. Bilinmeyenler $x = (c_1, c_2, R)$ ve $r_i(x) = \lVert p_i - c \rVert - R$ ifadesi $p_i$'den çembere işaretli uzaklıktır. A1'deki @ex:lsq-circle uydurması farklı bir hatayı ölçer; bu hata başka bilinmeyenlere göre doğrusaldır.

$(4, 2)$, $(1, 5)$, $(-2, 2)$ ve $(1 + 3\cos 1, 2 + 3\sin 1)$ noktaları merkezi $(1, 2)$ ve yarıçapı $3$ olan çember üzerindedir, dolayısıyla çözümdeki artık sıfırdır. $(0, 0, 1)$ noktasından başlayınca $f$ değerleri $25.04$, $2.854$, $0.04366$, $7.86 \cdot 10^{-6}$, $5.6 \cdot 10^{-13}$, $6 \cdot 10^{-27}$ ve $0$ olur. Üs her adımda yaklaşık iki katına çıkar ve yöntem $(1, 2, 3)$ noktasını $10^{-10}$ duyarlıkla bulur (`TestCircle`).

@fig:qnwt-circle-fit içindeki resimde gürültülü 14 nokta vardır ve uydurmada en büyük $\lvert r_i \rvert$ değeri $0.226$'dır. $\lVert x_k - x^* \rVert$ hataları altı adımda $3.0$'dan $2.7 \cdot 10^{-12}$'ye düşer. $k = 3$'ten itibaren her hata, bir öncekinin yaklaşık $0.003$ katıdır: doğrusal ama hızlı yakınsama. $x^*$'da $s^2 = 1.604$ ve $\lVert S \rVert / s^2 = 0.012$ olur, dolayısıyla @eq:qnwt-gn-rate eşitsizliği $0.012$ çarpanına izin verir.

::: figure fig:qnwt-circle-fit {fig=c4-qnwt-circle-fit width=0.8}
Gauss-Newton, gürültülü 14 noktaya bir çember uydurur. Kesikli çember $x_0 = (0, 0, 1)$ başlangıcıdır, noktalı çember $x_1$'dir ve sürekli çember, merkezi $c = (1.034, 1.987)$ ve yarıçapı $3.004$ olan $x^*$ uydurmasıdır.
:::

## Levenberg-Marquardt yöntemi

$x^*$'dan uzakta ya da $J_k$ rank eksikliğine yakınken Gauss-Newton adımı gereğinden çok uzun olabilir. Levenberg [@levenberg1944] ve Marquardt [@marquardt1963], $J_k^{\mathsf T} J_k$ matrisine birim matrisin bir katını ekledi.

::: proposition prop:qnwt-levenberg-marquardt (Levenberg-Marquardt adımı) {lean="none: the properties of the damped step need long matrix algebra that Mathlib does not have"}
$J \in \mathbb{R}^{N \times n}$ ve $J^{\mathsf T} r \ne 0$ olan $r \in \mathbb{R}^N$ olsun. $\lambda > 0$ için şunu tanımlayalım:
$$ d(\lambda) = -(J^{\mathsf T} J + \lambda I)^{-1} J^{\mathsf T} r . $$ {#eq:qnwt-lm}

1. $d(\lambda)$, $\lVert J d + r \rVert^2 + \lambda \lVert d \rVert^2$ ifadesinin tek minimum noktasıdır.
2. $d(\lambda)$, $\lVert J d + r \rVert^2$ ifadesini $\lVert d \rVert \le \lVert d(\lambda) \rVert$ yuvarı üzerinde minimize eder.
3. $\lVert d(\lambda) \rVert$, $\lambda$ arttıkça kesin olarak azalır ve $\lambda \to \infty$ iken $\lambda d(\lambda) \to -J^{\mathsf T} r$ olur. $J$'nin tam sütun rankı varsa $\lambda \to 0$ iken $d(\lambda)$ Gauss-Newton adımına yakınsar.
:::

::: proof
(1) $\lVert J d + r \rVert^2 + \lambda \lVert d \rVert^2$ fonksiyonu, matrisi $J^{\mathsf T} J + \lambda I$ olan bir kuadratik fonksiyondur ve bu matrisin özdeğerleri en az $\lambda > 0$'dır. Dolayısıyla fonksiyon kesin dışbükeydir ve $2 (J^{\mathsf T} J + \lambda I) d + 2 J^{\mathsf T} r$ gradyanı yalnızca $d(\lambda)$'da sıfırdır.

(2) $\lVert d \rVert \le \lVert d(\lambda) \rVert$ olsun. (1) gereğince şu olur:
$$ \lVert J d + r \rVert^2 \ge \lVert J d(\lambda) + r \rVert^2 + \lambda \bigl( \lVert d(\lambda) \rVert^2 - \lVert d \rVert^2 \bigr) \ge \lVert J d(\lambda) + r \rVert^2 . $$

(3) @thm:spectral-real gereğince $J^{\mathsf T} J = Q \operatorname{diag}(\theta_1, \dots, \theta_n) Q^{\mathsf T}$ olur; burada $Q$ ortogonaldir ve her $\theta_i \ge 0$'dır. $c = Q^{\mathsf T} J^{\mathsf T} r \ne 0$ alalım. O zaman şunlar olur:
$$ \lVert d(\lambda) \rVert^2 = \sum_{i=1}^n \frac{c_i^2}{(\theta_i + \lambda)^2} , \qquad \lambda d(\lambda) = -Q \operatorname{diag}\Bigl( \frac{\lambda}{\theta_i + \lambda} \Bigr) c . $$
Toplamın her terimi $\lambda$ arttıkça azalır, $c_i \ne 0$ ise kesin olarak azalır. $\lambda \to \infty$ iken $\lambda d(\lambda) \to -Q c = -J^{\mathsf T} r$ olur. Tam sütun rankı varsa her $\theta_i > 0$ olur ve $d(\lambda) \to -Q \operatorname{diag}(1/\theta_i) c = -(J^{\mathsf T} J)^{-1} J^{\mathsf T} r$ elde edilir.
:::

\(2) gereğince $d(\lambda)$, $\frac12 \lVert J d + r \rVert^2$ modeli için $\lVert d(\lambda) \rVert$ yarıçaplı, @sec:qnwt-modified kısmındaki güven bölgesi adımıdır. Yöntem yarıçap yerine $\lambda$'yı denetler. (3) gereğince büyük bir $\lambda$, $-\nabla f / \lambda$ gradyan adımına yakın kısa bir adım verir, küçük bir $\lambda$ ise Gauss-Newton adımını verir. @eq:qnwt-lm adımlarını atan yönteme **Levenberg-Marquardt yöntemi** (Levenberg-Marquardt method) denir. Bu yöntem, $f$'yi düşüren bir adımdan sonra $\lambda_k$'yi azaltır, düşürmeyen bir adımdan sonra $\lambda_k$'yi artırır ve yeniden dener.

::: algorithm alg:qnwt-gauss-newton (Levenberg-Marquardt; $\lambda_0 = 0$ için Gauss-Newton) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: $r$ ve $J$, bir başlangıç noktası $x_0$, $\lambda_0 \ge 0$ parametresi ve adım sayısı $n$.
1. $x = x_0$ ve $\lambda = \lambda_0$ olsun
2. $k = 0, 1, \dots, n - 1$ için:
3. | $g = J(x)^{\mathsf T} r(x)$ ve $A = J(x)^{\mathsf T} J(x) + \lambda I$ olsun
4. | $A d = -g$ denklemini Cholesky ile çözün; $A$ pozitif tanımlı değilse durun
5. | $\lambda_0 = 0$ ise ya da $f(x + d) < f(x)$ ise: $x = x + d$ ve $\lambda = \lambda/10$ olsun
6. | değilse: $\lambda = 10 \lambda$ olsun
7. $x$ döndürün
:::

`examples/C4/newton/` içindeki `LevenbergMarquardt` fonksiyonu algoritmayı izler. Döngü gövdesi şudur:

```go file=examples/C4/newton/newton.go region=gauss-newton
for i := range A { // A = J^T J + λ I
    for j := range A {
        for l := range J {
            A[i][j] += J[l][i] * J[l][j]
        }
    }
    A[i][i] += lambda
}
L, ok := Cholesky(A)
if !ok {
    break // J has dependent columns and λ = 0
}
d := CholSolve(L, axpy(make([]float64, len(g)), -1, g))
y := axpy(x, 1, d)
ry := p.R(y)
if lambda0 == 0 || half(ry) < half(r) {
    x, r = y, ry // take the step
    lambda /= 10
} else {
    lambda *= 10 // reject it and move toward a short gradient step
}
```

### Üstel bir azalma

$i = 0, \dots, 9$ için $t_i = i$ ve $y_i = 2 e^{-t_i/2} + \epsilon_i$ olsun; gürültü $\epsilon = (0.03, -0.02, 0.04, -0.01, 0.02, -0.03, 0.01, 0, -0.02, 0.01)$ olsun. $x_1 e^{x_2 t}$ fonksiyonunu uydururuz, yani $r_i(x) = x_1 e^{x_2 t_i} - y_i$.

- $(1, 0)$ noktasından, Gauss-Newton ve $\lambda_0 = 10^{-3}$ ile Levenberg-Marquardt, ikisi de $f(x^*) = 0.00212862354$ olan $x^* = (2.02261179, -0.50265704)$ noktasına ulaşır (`TestExpFit`).
- $(1, -1)$ noktasından, Gauss-Newton çöker. İlk adımı yaklaşık $(2.00, 0.599)$ noktasına gider; bu, $f \approx 1.4 \cdot 10^5$ olan artan bir üstel fonksiyondur. Altıncı adımda $f$ yaklaşık $10^{29}$'a sıçrar ve sonraki adımlar taşar.
- $(1, -1)$ noktasından, Levenberg-Marquardt üç deneme adımını reddeder ve $\lambda$'yı $1$'e çıkarır. Sonra $f$ değişmeyi bırakana kadar her adım kabul edilir. $f$ değeri $1.204$'ten $0.220$'ye, $0.0203$'e, $0.00228$'e ve $0.0021286$'ya düşer ve yöntem aynı $x^*$ noktasına ulaşır (`TestExpFit`).

::: check chk:qnwt-gauss-newton
$x \in \mathbb{R}$ için $r(x) = (x^2 - 4, \, x - 2)$ olsun. $x_0 = 1$ noktasından Gauss-Newton adımını ve $\lambda = 5$ ile Levenberg-Marquardt adımını hesaplayın ve iki yeni noktada $f$ değerlerini karşılaştırın. @thm:qnwt-gauss-newton, $x^* = 2$ yakınında hangi hızı verir ve neden?
:::
