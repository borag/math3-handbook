---
title: "Bölünmüş adımlarla hesaplama"
source: content/N12-spectral-theory/05-stone-theorem/08-ston-computing.md
source_hash: "c15046be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğru üzerinde $i u_t = -u_{xx} + V u$ Schrödinger denkleminin çözümü, $H = A + V$ ile $u(t) = e^{-itH} u(0)$'dır; burada $A = -\frac{d^2}{dx^2}$, $4\pi^2 \xi^2$ çarpanıdır ve $V$ sınırlı gerçek bir potansiyeldir. @prop:sadj-sum-product önermesinin 3. maddesi gereğince $(A + V)^* = A^* + V = A + V$'dir, dolayısıyla $H$, $D(A)$ üzerinde öz-eşleniktir; @thm:ston-trotter gereğince güçlü anlamda $e^{-itH} = \lim_n (e^{-itA/n} e^{-itV/n})^n$'dir ve buradaki her operatör ya $u$ için ya da dönüşümü için bir çarpandır. $N$ noktalı periyodik $[-\frac L2, \frac L2)$ kutusunda dönüşüm, @alg:spub-fft-calculus algoritmasındaki gibi, ayrık olandır.

::: algorithm alg:ston-split-step (Schrödinger denklemi için bölünmüş adımlar)
1. girdi: $x_j = -\frac L2 + j \frac LN$ noktalarındaki $u_j = u(x_j)$ ve $V_j = V(x_j)$ örnekleri, $t$ zamanı, $n$ adım sayısı ve Lie ya da Strang seçimi
2. $\tau = t/n$, Lie için $p_j = e^{-i\tau V_j}$, Strang için $p_j = e^{-i\tau V_j/2}$ ve $\xi_k$, @alg:spub-fft-calculus algoritmasındaki gibi olmak üzere $q_k = e^{-4\pi^2 i \tau \xi_k^2}$ olsun
3. $n$ kez yineleyin: $u_j$'yi $p_j$ ile çarpın; dönüşümü alın; $k$-inci katsayıyı $q_k$ ile çarpın; ters dönüşümü alın ve $N$'ye bölün; Strang için $u_j$'yi yeniden $p_j$ ile çarpın
4. $u_j$'yi döndürün
:::

3\. adımın döngüsü, `examples/N12/stone/stone.go` dosyasından:

```go file=examples/N12/stone/stone.go region=step
for j := range c {
    c[j] *= pot[j] // e^{-i h V}, with h = tau (Lie) or tau/2 (Strang)
}
_ = FFT(c, false)
for k := range c {
    c[k] *= kin[k] * scale // the multiplier e^{-i tau 4 pi^2 xi^2}
}
_ = FFT(c, true)
if s == Strang {
    for j := range c {
        c[j] *= pot[j] // the second half of the potential step
    }
}
```

$\sqrt N$'ye bölünen ayrık dönüşüm üniter ve çarpanların modülü $1$ olduğundan her adım ızgara üzerinde üniterdir. Demek ki ayrık norm yuvarlama farkıyla korunur ve yöntem patlayamaz. $P = e^{-i\tau V/2}$ ve $S = P e^{-i\tau A} P$ Strang adımı ile, Lie adımı $e^{-i\tau A} P^2 = P^{-1} S P$'dir, dolayısıyla şu geçerlidir:
$$ (e^{-i\tau A} e^{-i\tau V})^n = P^{-1} S^n P . $$ {#eq:ston-lie-strang}
Demek ki Lie adımının birinci mertebeden hatası iki uçtan gelir ve birinci mertebeye kadar $\frac{i\tau}{2} [V, e^{-itH}]$'dir. $V$, kesin $e^{-itH}$ ile değişmeli olduğunda Lie adımı da ikinci mertebedendir; @exr:ston-harmonic-split bu durumla karşılaşır.

## Testler

$V = 0$ ile, hatalar yalnızca kutunun hatalarıdır. $L = 160$ ve $N = 2048$ ile $u = e^{-\pi x^2}$ için, @eq:ston-free-gaussian çözümünün $t = 1$'deki değeri ve onun dönüşümü kenarlarda $e^{-100}$'ün altındadır ve hata $10^{-9}$'un altındadır.

Mertebeler için test, uzunluğu $40$ olan $512$ noktalı bir kutuda, $5 e^{-(x - 1)^2}$ potansiyelinde $e^{-x^2 + 2ix}$ paketini alır ve $t = 1$'de $25\,600$ adımlı Strang adımıyla karşılaştırır. Adım sayısını iki katına çıkarmak, Strang hatasını ($100$ adımdan başlayarak) $4.001$'e, Lie hatasını ($400$ adımdan başlayarak) $1.999$'a böler. @fig:ston-split-step içindeki resim, bir engele çarpan bir paketi gösteriyor.

::: figure fig:ston-split-step {fig=n12-ston-split-step width=0.95}
(a) $e^{-(x + 10)^2/4 + 2ix}$ paketi ve $V = 4 e^{-x^2}$ engeli (dörtte biri kesikli) için $t = 0$, $1.5$, $2.5$, $3.5$ ve $5$ anlarında $|u(t, x)|^2$. (b) $t = 0$'dakine göre normun karesi ve bunun $x < 0$ ile $x > 0$ üzerindeki payları.
:::

## Zaman ortalamaları

$\mu = \sum_j w_j \delta_{\lambda_j}$ saf nokta ölçüsü için Wiener teoreminin zaman ortalamasının kapalı bir biçimi vardır. @thm:ston-wiener teoreminin ispatındaki gibi kareyi açmak ve gerçek kısımları almak şunu verir:
$$ \frac1T \int_0^T | \sum_j w_j e^{-it\lambda_j} |^2 dt = \sum_{j, k} w_j w_k \operatorname{sinc}( T (\lambda_j - \lambda_k) ) , \qquad \operatorname{sinc} y = \frac{\sin y}{y} , $$ {#eq:ston-time-mean}
burada $\operatorname{sinc} 0 = 1$'dir. $T \to \infty$ iken yalnızca $\lambda_j = \lambda_k$ olan çiftler kalır; bu da @eq:ston-wiener eşitliğidir. Öteki terimler $1/T$ gibi azalır, dolayısıyla $|\lambda_j - \lambda_k| = \delta$ için ortalama ancak $T \gg 1/\delta$ iken yerine oturur.

::: algorithm alg:ston-time-mean (Bir saf nokta ölçüsünün zaman ortalaması)
1. girdi: $w_j \ge 0$ ağırlıkları, $\lambda_j$ noktaları ve $T > 0$
2. $w_j w_k \operatorname{sinc}(T(\lambda_j - \lambda_k))$'yi bütün $j, k$ çiftleri üzerinden toplayın
3. toplamı döndürün
:::

```go file=examples/N12/stone/stone.go region=mean
sum := 0.0
for j := range w {
    for k := range w {
        y := T * (lambda[j] - lambda[k])
        sinc := 1.0
        if y != 0 {
            sinc = math.Sin(y) / y
        }
        sum += w[j] * w[k] * sinc
    }
}
```

@ex:ston-oscillator-returns örneğinin salınıcı vektörü için formül $\frac12 + \frac{\sin 4\pi T}{8\pi T}$'yi, yani $\cos^2(2\pi t)$'nin ortalamasını verir ve test bunu $10^{-14}$ hatayla kontrol eder.

::: check chk:ston-computing
1. $\sqrt N$'ye bölünen ayrık dönüşümün $\mathbb{C}^N$ üzerinde üniter olduğunu gösterin ve her bölünmüş adımın ayrık normu koruduğunu çıkarın.
2. @eq:ston-time-mean ile, $w = (\frac12, \frac12)$ ve $\lambda = (0, \delta)$ için $[0, T]$ üzerindeki zaman ortalamasını bulun ve bunun her $T \ge 50/\delta$ için limitine en çok $0.01$ uzaklıkta olduğunu gösterin.
:::
