---
title: "Çember üzerinde evrişim"
source: content/N8-fourier-analysis/01-fourier-series/06-fser-convolution.md
source_hash: "8097d7b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N6, $\mathbb{R}^n$ üzerinde integrallenebilir iki fonksiyonun [[convolution-of-functions|evrişimini]] tanımladı (@def:fub-convolution). Çember üzerinde aynı integral, $d\varphi / 2\pi$ ölçüsüyle bir periyot üzerinden alınır.

::: definition def:fser-convolution (Çember üzerinde evrişim)
$f, g \in L^1(\mathbb{T})$ olsun. $f$ ile $g$'nin **çember üzerinde evrişim**i (convolution on the circle) şudur:
$$ (f * g)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - \varphi) \, g(\varphi) \, d\varphi $$ {#eq:fser-convolution}
burada $\theta$, integralin mutlak yakınsadığı herhangi bir noktadır.
:::

::: lean def:fser-convolution
:::

@eq:fser-shift gereğince $f * g$'nin periyodu $2\pi$'dir ve integral, uzunluğu $2\pi$ olan herhangi bir aralık üzerinden alınabilir.

::: theorem thm:fser-convolution (Çember üzerinde evrişim) {lean="none: Mathlib has no convolution on the circle and no transform of a convolution of coefficients"}
$f, g, k \in L^1(\mathbb{T})$ olsun.

1. @eq:fser-convolution içindeki integral hemen her $\theta$ için mutlak yakınsar ve $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ olur.
2. Her $n \in \mathbb{Z}$ için $\widehat{f * g}(n) = \hat f(n) \, \hat g(n)$ olur.
3. Hemen her yerde $f * g = g * f$ ve $(f * g) * k = f * (g * k)$ olur.
4. $g \in L^\infty(\mathbb{T})$ ise @eq:fser-convolution her $\theta$ noktasında yakınsar, $f * g$ süreklidir ve $\lVert f * g \rVert_\infty \le \lVert f \rVert_1 \lVert g \rVert_\infty$ olur. $1 \le p \le \infty$ ile $g \in L^p(\mathbb{T})$ ise $\lVert f * g \rVert_p \le \lVert f \rVert_1 \lVert g \rVert_p$ olur.
:::

::: proof
Madde 1 ve 2'yi ispatlıyoruz. @exr:fser-convolution-proof, madde 3 ve 4'ü ispatlar.

1. $[-\pi, \pi]^2$ üzerinde $(\theta, \varphi) \mapsto f(\theta - \varphi) g(\varphi)$ fonksiyonu, @prop:fub-convolution-l1 ispatındaki gibi ölçülebilirdir. Tonelli teoremi (@thm:fub-tonelli) ve @eq:fser-shift gereğince şu geçerlidir:
$$ \frac{1}{4\pi^2} \int_{-\pi}^{\pi} \int_{-\pi}^{\pi} |f(\theta - \varphi)| \, |g(\varphi)| \, d\theta \, d\varphi = \frac{1}{2\pi} \int_{-\pi}^{\pi} |g(\varphi)| \, \lVert f \rVert_1 \, d\varphi = \lVert f \rVert_1 \lVert g \rVert_1 . $$
Öteki sırayla sol taraf $\frac{1}{2\pi} \int \big( \frac{1}{2\pi} \int |f(\theta - \varphi)| |g(\varphi)| \, d\varphi \big) d\theta$'dır. Demek ki iç integral hemen her $\theta$ için sonludur ve $|f * g|$ en çok iç integral kadardır. Bu, sınırı verir.
2. $e^{-i n \theta} = e^{-i n (\theta - \varphi)} e^{-i n \varphi}$ yazın. Madde 1 gereğince $f(\theta - \varphi) g(\varphi) e^{-i n \theta}$ fonksiyonu kare üzerinde integrallenebilirdir, dolayısıyla Fubini teoremi (@thm:fub-fubini) önce $\theta$'ya göre integral almamıza izin verir:
$$ \widehat{f * g}(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} g(\varphi) e^{-i n \varphi} \Big( \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta - \varphi) e^{-i n (\theta - \varphi)} \, d\theta \Big) d\varphi = \hat g(n) \, \hat f(n) , $$
çünkü @eq:fser-shift gereğince iç integral $\hat f(n)$'dir.
:::

## Kısmi toplamlar ve çekirdekler

$e_m$ fonksiyonları tek bir katsayıyı seçip alır:
$$ (e_m * f)(\theta) = \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i m (\theta - \varphi)} f(\varphi) \, d\varphi = \hat f(m) \, e^{i m \theta} . $$
$|m| \le N$ üzerinden toplamak, @eq:fser-partial-sum ile verilen kısmi toplamı bir evrişim olarak yazar:
$$ S_N f = D_N * f , \qquad D_N(\theta) = \sum_{|n| \le N} e^{i n \theta} . $$ {#eq:fser-partial-sum-kernel}
$D_N$ trigonometrik polinomu Dirichlet çekirdeğidir. Bölüm 2 onun için kapalı bir biçim bulur ve $S_N f$'nin yakınsaklığını onun yardımıyla inceler.

Aynı biçimde N5, çember üzerindeki $g$'nin Poisson integralini $P[g](r e^{i \theta}) = \frac{1}{2\pi} \int_0^{2\pi} P_r(\theta - t) g(t) \, dt$ olarak tanımladı (@def:harm-poisson-integral). Bu, $(P_r * g)(\theta)$'dır. Madde 2 ve @prop:fser-poisson-coefficients gereğince katsayıları $r^{|n|} \hat g(n)$'dir. Demek ki $P_r * g$, $r^{|n|}$ çarpanları eklenmiş hâliyle $g$'nin serisidir ve $r \to 1$ iken bu çarpanlar $1$'e yakınsar.

## Yumuşatma

$0 < \delta < \pi$ olsun ve $h_\delta$ şapkası $|\theta| < \delta$ için $\frac{2\pi}{\delta} (1 - |\theta|/\delta)$, $[-\pi, \pi]$'nin geri kalanında $0$ olsun. Süreklidir, $h_\delta \ge 0$'dır ve ortalaması $\hat h_\delta(0) = 1$'dir. $n \ne 0$ için şu geçerlidir:
$$ \hat h_\delta(n) = \frac{1}{\delta} \int_{-\delta}^{\delta} \Big( 1 - \frac{|\theta|}{\delta} \Big) \cos n\theta \, d\theta = \Big( \frac{\sin(n \delta / 2)}{n \delta / 2} \Big)^2 , $$ {#eq:fser-hat}
bu, bir kısmi integrasyonla çıkar. O zaman $f * h_\delta$, $f$'nin $[\theta - \delta, \theta + \delta]$ üzerindeki değerlerinin, en büyük ağırlığı $\theta$'da olan bir ortalamasıdır. $h_\delta$ sınırlı olduğundan madde 4, bunun her $f \in L^1(\mathbb{T})$ için sürekli olduğunu gösterir. @fig:fser-convolution içindeki resim onu bir basamak fonksiyonu için gösteriyor.

::: figure fig:fser-convolution {fig=n8-fser-convolution width=0.95}
Solda: $\delta = 0.5$ için $h_\delta$ şapkası; tepesi $2\pi/\delta \approx 12.57$, ortalaması $1$'dir. Sağda: $f = \mathbf{1}_{(-\pi/2, \pi/2)}$ basamağı ve $f * h_\delta$. Evrişim $[-\pi/2 + \delta, \pi/2 - \delta]$ üzerinde $1$, $\pi/2 + \delta \le |\theta| \le \pi$ için $0$'dır. Her rampada, $f$'nin sıçramasında $\frac12$ değerinden geçer ve $\pi/2 + \delta/2$'de $\frac18$'dir.
:::

$f * h_\delta$'nın katsayıları $\hat f(n) \hat h_\delta(n)$'dir. @eq:fser-hat gereğince bunlar mutlak değerce en çok $4 |\hat f(n)| / (n \delta)^2$'dir, dolayısıyla yumuşatma kendini daha hızlı azalma olarak gösterir.

## Bir evrişimi hesaplamak

$f$ ve $g$'yi $\theta_j = 2\pi j / M$ noktalarında örneklemek ve @eq:fser-convolution integraline yamuk kuralını uygulamak, $j - k$ indisi $M$ modülünde alınmak üzere $\frac{1}{M} \sum_{k} f(\theta_{j - k}) g(\theta_k)$ döngüsel toplamını verir. Madde 2'nin integral için yaptığı gibi, ayrık dönüşüm bu toplamı bir çarpıma çevirir.

::: algorithm alg:fser-convolution (Ayrık dönüşümle evrişim)
1. girdi: $\mathbb{T}$ üzerinde $f$ ve $g$ fonksiyonları, $M$ örnek sayısı
2. $j = 0, \dots, M - 1$ için:
3. | $x_j \leftarrow f(\theta_j)$, $y_j \leftarrow g(\theta_j)$, burada $\theta_j = 2\pi j / M$
4. $n = 0, \dots, M - 1$ için $a \leftarrow$ $x$'in @eq:fser-trapezoid katsayıları, $b \leftarrow$ $y$'ninkiler
5. $n = 0, \dots, M - 1$ için: $a_n \leftarrow a_n b_n$
6. $j = 0, \dots, M - 1$ için: $w_j \leftarrow \sum_{n} a_n e^{2\pi i j n / M}$
7. $(f * g)(\theta_j)$'nin yaklaşık değerleri olan $w_0, \dots, w_{M - 1}$ değerlerini döndürün
:::

```go file=examples/N8/fseries/fseries.go region=convolution
x := make([]complex128, M)
y := make([]complex128, M)
for j := 0; j < M; j++ {
    theta := 2 * math.Pi * float64(j) / float64(M)
    x[j], y[j] = complex(f(theta), 0), complex(g(theta), 0)
}
a, b := dft(x, false), dft(y, false)
for n := range a {
    a[n] *= b[n] // the coefficient of f * g is the product
}
h := dft(a, true)
out := make([]float64, M)
for j := range out {
    out[j] = real(h[j])
}
```

4-6 numaralı adımlar, ayrık üstellerin ortogonalliği gereğince $w_j = \frac{1}{M} \sum_k x_{j-k} y_k$ verir.

::: check chk:fser-convolution
1. $f$ kare dalga olsun. $e_2 * f$ ve $e_1 * f$'yi bulun.
2. $f \in L^1(\mathbb{T})$ için $S_N(S_M f) = S_{\min(N, M)} f$ olduğunu gösterin.
3. $f$ kare dalga olsun. $f * f$'nin katsayılarını bulun ve bunları üçgen dalganınkilerle karşılaştırın.
:::
