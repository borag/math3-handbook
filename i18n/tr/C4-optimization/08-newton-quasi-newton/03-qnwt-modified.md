---
title: Değiştirilmiş Newton ve güven bölgeleri
source: content/C4-optimization/08-newton-quasi-newton/03-qnwt-modified.md
source_hash: "5147e368"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dışbükey olmayan bir $f$ için bir minimum noktasından uzakta Hesse matrisinin negatif özdeğerleri olabilir ve @eq:qnwt-newton-system Newton sistemi bir eyer noktasına ya da bir maksimuma doğru yönelebilir. Bir çare matrisi değiştirir. Öbür çare adımın uzunluğunu sınırlar.

## Belirsiz bir Hesse matrisi

$f(x, y) = \frac14 x^4 - \frac12 x^2 + \frac12 y^2$ olsun. O zaman $\nabla f = (x^3 - x, y)$ ve $\nabla^2 f = \operatorname{diag}(3x^2 - 1, 1)$ olur. Minimum noktaları $f = -\frac14$ olan $(\pm 1, 0)$ noktalarıdır. $(0, 0)$ ise Hesse matrisi $\operatorname{diag}(-1, 1)$ olan bir [[saddle-point|eyer noktası]]dır.

$(0.3, 1)$ noktasında gradyan $(-0.273, 1)$, Hesse matrisi ise belirsiz olan $\operatorname{diag}(-0.73, 1)$ matrisidir. $p = (-0.3740, -1)$ Newton adımı, eyer noktasının yanındaki $(-0.0740, 0)$ noktasına iner: $x$ doğrultusunda modelin eğriliği negatiftir ve adım modelin maksimumuna gider. $-0.73$ yerine $0.73$ olsaydı adım $(0.3740, -1)$ olurdu ve minimum noktası $(1, 0)$'a doğru giderdi (@fig:qnwt-indefinite).

::: figure fig:qnwt-indefinite {fig=c4-qnwt-indefinite width=0.8}
$f = -0.2$, $-0.1$, $0$, $0.2$ ve $0.6$ için $f$'nin düzey eğrileri; $f = 0$ eğrisi eyer noktasından (içi boş) geçen bir sekizdir. $(0.3, 1)$ noktasından Newton adımı $(-0.074, 0)$ noktasına, değiştirilmiş adım ise $(0.674, 0)$ noktasına gider.
:::

Burada $p$ hâlâ bir [[descent-direction|iniş yönü]]dür. $(0.3, 0.1)$ noktasında öyle değildir: orada $p = (-0.3740, -0.1)$ ve $\nabla f^{\mathsf T} p = 0.102 - 0.01 > 0$ olur, dolayısıyla hiçbir doğru araması yardımcı olamaz.

## Üç değişiklik

$H = \nabla^2 f(x_k)$ ve $g = \nabla f(x_k)$ yazalım. Her değişiklik $H$ yerine [[positive-definite|pozitif tanımlı]] bir $\tilde H$ koyar ve $p = -\tilde H^{-1} g$ alır. @prop:qnwt-descent gereğince bu bir iniş yönüdür. @alg:qnwt-damped-newton algoritmasının doğru araması değişmeden uygulanır.

1. Kaydırma. $\tau > -\lambda_{\min}(H)$ olmak üzere $\tilde H = H + \tau I$ kullanın. `Direction` fonksiyonu, Cholesky ayrışımı başarılı olana kadar $\tau = 0$, $10^{-3}$, $10^{-2}, \dots$ değerlerini dener:

```go file=examples/C4/newton/newton.go region=direction
L, ok := Cholesky(H)
for t := 1e-3; !ok; t *= 10 { // H is not positive definite: shift it
    tau = t
    L, ok = Cholesky(shift(H, tau))
}
```

Örnekte ilk başarı $\tau = 1$ ile gelir (`TestIndefinite`); bu durumda $\tilde H = \operatorname{diag}(0.27, 2)$ ve $p = (1.011, -0.5)$ olur. Her deneme bir [[cholesky-factorization|Cholesky ayrışımı]] tutar, yani yaklaşık $n^3/3$ işlem. Büyük bir $\tau$, kısa gradyan adımı $-g/\tau$'ya yakın bir adım verir.

2. Değiştirilmiş Cholesky. Gill ve Murray yöntemi @alg:cholesky algoritmasını bir kez çalıştırır ve çok küçük olan her pivotu büyütür. Köşegen bir $E \succeq 0$ için $L L^{\mathsf T} = H + E$ elde edilir ve $H$ yeterince pozitif tanımlıysa $E = 0$ olur [@nocedal2006, Kısım 3.4].

3. Özdeğerler. @thm:spectral-real gereğince, $Q$ ortogonal olmak üzere $H = Q \operatorname{diag}(\lambda_i) Q^{\mathsf T}$ yazılır. Küçük bir $\delta > 0$ ile $\tilde H = Q \operatorname{diag}(\max(\lvert \lambda_i \rvert, \delta)) Q^{\mathsf T}$ alın. Negatif bir özdeğerin özvektörü doğrultusunda adım artık aşağı gider. Örnekte $\delta \le 0.73$ olan her değer $\operatorname{diag}(0.73, 1)$ verir.

Hesse matrisi pozitif tanımlı olan bir minimum noktasının yakınında üç değişiklik de $H$'yi değiştirmez, dolayısıyla @thm:qnwt-local-quadratic hâlâ geçerlidir.

## Güven bölgeleri

Bir doğru araması önce bir yön, sonra bir uzunluk seçer. Güven bölgesi yöntemi ise önce uzunluğu sınırlar, sonra modeli bu sınırın içinde minimize eder.

::: definition def:qnwt-trust-region (Güven bölgesi yöntemi)
$f$ iki kez sürekli türevlenebilir olsun, $B_k$ simetrik olsun (örneğin $\nabla^2 f(x_k)$) ve $m_k(p) = f(x_k) + \nabla f(x_k)^{\mathsf T} p + \frac12 p^{\mathsf T} B_k p$ olsun. $\eta \in [0, \frac14)$ ve $\Delta_{\max} > 0$ seçin. $\Delta_k \in (0, \Delta_{\max}]$ verildiğinde **güven bölgesi yöntemi** (trust region method), $m_k(p_k) < m_k(0)$ olacak biçimde
$$ \min_p \; m_k(p) \quad \text{kısıtlar:} \quad \lVert p \rVert \le \Delta_k , $$ {#eq:qnwt-tr-sub}
probleminin yaklaşık bir çözümü $p_k$'yi ve gerçek azalmanın öngörülen azalmaya oranını alır:
$$ \rho_k = \frac{f(x_k) - f(x_k + p_k)}{m_k(0) - m_k(p_k)} . $$ {#eq:qnwt-ratio}
$\rho_k > \eta$ ise $x_{k+1} = x_k + p_k$, aksi hâlde $x_{k+1} = x_k$ alır. $\rho_k < \frac14$ ise $\Delta_{k+1} = \Delta_k / 4$, $\rho_k > \frac34$ ve $\lVert p_k \rVert = \Delta_k$ ise $\Delta_{k+1} = \min(2 \Delta_k, \Delta_{\max})$, aksi hâlde $\Delta_{k+1} = \Delta_k$ alır.
:::

::: lean def:qnwt-trust-region
:::

$\lVert p \rVert \le \Delta_k$ yuvarı güven bölgesidir. Yuvar kompakt olduğundan, $B_k$ belirsiz olsa bile @eq:qnwt-tr-sub probleminin bir minimum noktası vardır. $1$'e yakın bir oran modelin yuvar üzerinde iyi olduğunu, küçük bir oran ise kötü olduğunu söyler.

## Cauchy noktası

En ucuz yararlı adım, modeli yuvarın içinde $-g$ boyunca minimize eder. Bundan sonra $g = \nabla f(x_k) \ne 0$, $B = B_k$, $\Delta = \Delta_k$ ve $m(p) = g^{\mathsf T} p + \frac12 p^{\mathsf T} B p$ olsun; $f(x_k)$ sabiti yazılmaz.

::: proposition prop:qnwt-cauchy-point (Cauchy noktası) {lean="none: Mathlib has no trust region results, and the case analysis of the one dimensional model is long"}
$B$ simetrik, $g \ne 0$ ve $\Delta > 0$ olsun. $g^{\mathsf T} B g \le 0$ ise $\tau = 1$, aksi hâlde $\tau = \min \big( \lVert g \rVert^3 / (\Delta \, g^{\mathsf T} B g), 1 \big)$ alın. O zaman $p^C = -\tau (\Delta / \lVert g \rVert) \, g$ Cauchy noktası, $m$'yi $\{ -s g / \lVert g \rVert : 0 \le s \le \Delta \}$ doğru parçası üzerinde minimize eder ve
$$ m(0) - m(p^C) \ge \frac12 \lVert g \rVert \min \Big( \Delta, \frac{\lVert g \rVert}{\lVert B \rVert} \Big) , $$ {#eq:qnwt-cauchy-decrease}
olur; $B = 0$ ise minimum $\Delta$'dır.
:::

::: proof
$u = g / \lVert g \rVert$ ve $c = u^{\mathsf T} B u$ olsun. Böylece $\lvert c \rvert \le \lVert B \rVert$ ve $\varphi(s) = m(-s u) = -s \lVert g \rVert + \frac12 c s^2$ olur.

Durum 1: $c \le 0$. O zaman $\varphi$, $[0, \Delta]$ üzerinde azalır, orada minimum noktası $s = \Delta$'dır ($\tau = 1$) ve azalma $\Delta \lVert g \rVert - \frac12 c \Delta^2 \ge \Delta \lVert g \rVert$ olur.

Durum 2: $c > 0$. $\varphi$ parabolünün minimum noktası $s^* = \lVert g \rVert / c = \lVert g \rVert^3 / g^{\mathsf T} B g$'dir. $s^* \le \Delta$ ise $s^* = \tau \Delta$ ve azalma $\lVert g \rVert^2 / (2c) \ge \lVert g \rVert^2 / (2 \lVert B \rVert)$ olur. $s^* > \Delta$ ise $\tau = 1$'dir, $\varphi$ $[0, \Delta]$ üzerinde azalır ve $c \Delta < \lVert g \rVert$ olduğundan azalma $\Delta \lVert g \rVert - \frac12 c \Delta^2 > \frac12 \Delta \lVert g \rVert$ olur.

Her iki durum da @eq:qnwt-cauchy-decrease eşitsizliğini verir.
:::

## Dogleg

$B$ pozitif tanımlı olsun. Modelin minimum noktası Newton noktası $p^B = -B^{-1} g$'dir ve $-g$ boyunca minimum noktası $p^U = -(g^{\mathsf T} g / g^{\mathsf T} B g) \, g$'dir. Dogleg yolu $0$'dan $p^U$'ya, oradan da doğrudan $p^B$'ye gider. Dogleg adımı, $\lVert p^B \rVert \le \Delta$ ise $p^B$'dir; $\lVert p^U \rVert \ge \Delta$ ise Cauchy noktası $-\Delta g / \lVert g \rVert$'dir; aksi hâlde yolun yuvardan çıktığı $p^U + s (p^B - p^U)$, $0 < s < 1$ noktasıdır (@fig:qnwt-trust-region).

İkinci parça üzerinde $m$, $s$'nin dışbükey bir kuadratik fonksiyonudur ve $s = 1$ için türevi $\nabla m(p^B)^{\mathsf T} (p^B - p^U) = 0$'dır. Yani $m$ yol boyunca azalır ve dogleg adımı modeli en az Cauchy noktası kadar azaltır. Norm yol boyunca artar [@nocedal2006, Lemma 4.2], dolayısıyla yol yuvardan bir kez çıkar. `Dogleg` fonksiyonu şudur:

```go file=examples/C4/newton/newton.go region=dogleg
cauchy := func() []float64 { // the minimizer of the model along −g in the ball
    tau := 1.0
    if gBg > 0 {
        tau = math.Min(gn*gn*gn/(delta*gBg), 1)
    }
    return axpy(make([]float64, len(g)), -tau*delta/gn, g)
}
L, ok := Cholesky(B)
if !ok {
    return cauchy()
}
minus := axpy(make([]float64, len(g)), -1, g)
pB := CholSolve(L, minus) // the Newton step
if convex.Norm2(pB) <= delta {
    return pB
}
pU := axpy(make([]float64, len(g)), -gn*gn/gBg, g) // the minimizer along −g
if convex.Norm2(pU) >= delta {
    return cauchy()
}
// the point where the segment from pU to pB leaves the ball: |pU + s (pB − pU)| = delta
dd := axpy(pB, -1, pU)
a, b, c := convex.Dot(dd, dd), 2*convex.Dot(pU, dd), convex.Dot(pU, pU)-delta*delta
s := (-b + math.Sqrt(b*b-4*a*c)) / (2 * a)
return axpy(pU, s, dd)
```

::: figure fig:qnwt-trust-region {fig=c4-qnwt-trust-region width=0.8}
$g = (-1.5, -2)$, $B = \operatorname{diag}(1, 4)$ ve $\Delta = 1.1$ için dogleg; modelin düzey eğrileri $p^B = (1.5, 0.5)$ çevresindedir. $p^U = (0.514, 0.685)$ noktası yuvarın içindedir, dolayısıyla Cauchy noktasıdır. $(0.916, 0.610)$ dogleg noktasında model $-1.430$, $p^U$'da ise $-1.070$'dir.
:::

## Algoritma

::: algorithm alg:qnwt-trust-region (Dogleg güven bölgesi yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: gradyanı ve Hesse matrisiyle $f$, bir başlangıç noktası $x_0$, yarıçaplar $0 < \Delta_0 \le \Delta_{\max}$, $\eta \in [0, \frac14)$ ve bir tolerans $\varepsilon$.
1. $x = x_0$ ve $\Delta = \Delta_0$ olsun
2. $\lVert \nabla f(x) \rVert \ge \varepsilon$ iken:
3. | $g = \nabla f(x)$, $B = \nabla^2 f(x)$ olsun ve $p$ dogleg adımı olsun ($B$ pozitif tanımlı değilse Cauchy noktası)
4. | $\rho = (f(x) - f(x + p)) / (m(0) - m(p))$ olsun
5. | $\rho < \frac14$ ise $\Delta = \Delta / 4$ olsun; $\rho > \frac34$ ve $\lVert p \rVert = \Delta$ ise $\Delta = \min(2 \Delta, \Delta_{\max})$ olsun
6. | $\rho > \eta$ ise $x = x + p$ olsun
7. $x$ döndürün
:::

`examples/C4/newton/` içindeki `TrustRegion` fonksiyonu algoritmayı satır satır izler.

Rosenbrock fonksiyonunda @eq:kkt-rosenbrock $(-1.2, 1)$ noktasından, $\Delta_0 = 1$, $\Delta_{\max} = 10$ ve $\eta = 0.1$ ile, reddedilen adımlar dâhil $24$ yinelemede $\lVert \nabla f \rVert$ değerini $10^{-8}$'in altına indirir. Sönümlü Newton yöntemi için bu sayı $21$'dir (`TestRosenbrock`).

Teori yalnızca Cauchy azalmasını gerektirir. $f$ alttan sınırlı olsun ve $x_0$'ın düzey kümesinin yakınında Lipschitz gradyanı olsun; $\lVert B_k \rVert$ sınırlı olsun. Her adım, dogleg'in yaptığı gibi, modeli @eq:qnwt-cauchy-decrease sınırının sabit bir kesri kadar azaltsın. O zaman $\eta = 0$ için $\liminf_k \lVert \nabla f(x_k) \rVert = 0$, $\eta > 0$ için $\lim_k \lVert \nabla f(x_k) \rVert = 0$ olur [@nocedal2006, Teorem 4.5 ve 4.6]. Hesse matrisi pozitif tanımlı olan bir minimum noktasının yakınında yöntem tam Newton adımları atar ve karesel olarak yakınsar [@nocedal2006, Kısım 4.4].

::: check chk:qnwt-modified
@fig:qnwt-trust-region içindeki model için $\Delta = 0.5$ olsun. Dogleg hangi adımı atar? Modelin değerini @eq:qnwt-cauchy-decrease sınırıyla karşılaştırın.
:::
