---
title: "Gibbs olayı"
source: content/N8-fourier-analysis/02-convergence-summability/07-fejr-gibbs.md
source_hash: "97afc350"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$w$ kare dalgasının kısmi toplamları, $0$'daki sıçramanın yakınında $1$'i aşar (@fig:fejr-opening). Tepe sıçramaya doğru kayar ve sinüs integralinin bir değerine yakınsar:
$$ \operatorname{Si}(x) = \int_0^x \frac{\sin u}{u} \, du . $$
$\operatorname{Si}' (x) = \frac{\sin x}{x}$ olduğundan $\operatorname{Si}$, $[0, \pi]$ üzerinde artar, $[\pi, 2\pi]$ üzerinde azalır ve böyle sürer; $[0, \infty)$ üzerindeki en büyük değeri $\operatorname{Si}(\pi) = 1.85194$'tür ve $x \to \infty$ iken $\operatorname{Si}(x) \to \frac{\pi}{2}$ olur. Çift sayı olan $n$ için $\hat w(n) = 0$ olduğundan $S_{2m} w = S_{2m-1} w$'dir, dolayısıyla $N = 2m - 1$ alırız.

::: theorem thm:fejr-gibbs (Kare dalga için Gibbs olayı) {lean="none: an analysis of the partial sums of the square wave; Mathlib has no Gibbs phenomenon"}
$m \ge 1$ ve $N = 2m - 1$ olsun.

1. $0 \le \theta \le \pi$ için $S_N w(\theta) = \dfrac{2}{\pi} \displaystyle\int_0^\theta \frac{\sin 2mt}{\sin t} \, dt$ olur.
2. $[0, \pi]$ üzerinde $S_N w$ en büyük değerini $\theta = \frac{\pi}{2m} = \frac{\pi}{N + 1}$'de ve $\pi - \frac{\pi}{N + 1}$'de alır.
3. $N \to \infty$ iken $S_N w \big( \frac{\pi}{N + 1} \big) \to \frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$ olur.
4. Her $\delta \in (0, \frac{\pi}{2})$ için $S_N w \to 1$ yakınsaması $[\delta, \pi - \delta]$ üzerinde düzgündür.
:::

::: proof
Madde 1. @eq:fejr-square-sum gereğince $\frac{d}{d\theta} S_N w(\theta) = \frac{4}{\pi} \sum_{j=1}^{m} \cos (2j - 1) \theta$'dır. Çarpım formülü $2 \sin \theta \cos (2j - 1)\theta = \sin 2j\theta - \sin (2j - 2)\theta$ verir ve $j$ üzerinden toplam teleskopik olarak sadeleşir:
$$ \sum_{j=1}^{m} \cos (2j - 1) \theta = \frac{\sin 2m\theta}{2 \sin \theta} , \qquad 0 < \theta < \pi . $$ {#eq:fejr-odd-cosines}
$S_N w(0) = 0$ olduğundan integral almak madde 1'i verir.

Madde 2. Tek sayı olan $k$ ile her $\sin k\theta$, $\frac{\pi}{2}$'ye göre simetriktir, dolayısıyla $S_N w(\pi - \theta) = S_N w(\theta)$ olur ve $[0, \frac{\pi}{2}]$'ye bakmak yeter. $\theta_k = \frac{k\pi}{2m}$ olsun. Madde 1 gereğince $S_N w$, $[\theta_k, \theta_{k+1}]$ üzerinde $k$ çift sayıysa artar, $k$ tek sayıysa azalır. Demek ki $[0, \frac{\pi}{2}]$ üzerindeki en büyük değeri, $k$ tek sayı ve $k \le m$ olan $\theta_k$ noktalarından birinde alınır. $k$ tek sayı ve $k + 2 \le m$ olsun. $t \in [\theta_k, \theta_{k+1}]$ için $t' = t + \frac{\pi}{2m}$ alın. O zaman $\sin 2mt' = -\sin 2mt \ge 0$ olur ve $t < t' \le \frac{\pi}{2}$ olduğundan $\sin t' > \sin t > 0$ olur. Demek ki şu elde edilir:
$$ \int_{\theta_{k+1}}^{\theta_{k+2}} \frac{\sin 2mt'}{\sin t'} \, dt' = \int_{\theta_k}^{\theta_{k+1}} \frac{-\sin 2mt}{\sin (t + \frac{\pi}{2m})} \, dt < \int_{\theta_k}^{\theta_{k+1}} \frac{-\sin 2mt}{\sin t} \, dt , $$
ve madde 1 gereğince bu, $S_N w(\theta_{k+2}) < S_N w(\theta_k)$ demektir. $\theta_1, \theta_3, \dots$ noktalarındaki değerler azalır ve en büyüğü $\theta_1 = \frac{\pi}{2m}$'dedir.

Madde 3. Madde 1'de $u = 2mt$ alın:
$$ S_N w \Big( \frac{\pi}{2m} \Big) = \frac{2}{\pi} \int_0^\pi \frac{\sin u}{2m \sin (u / 2m)} \, du . $$
$m \to \infty$ iken her $u$ için $2m \sin (u/2m) \to u$ olur. $[0, \frac{\pi}{2}]$ üzerinde $\sin x \ge \frac{2x}{\pi}$ ve $\frac{u}{2m} \le \frac{\pi}{2}$ olduğundan payda en az $\frac{2u}{\pi}$, integrant da en çok $\frac{\pi}{2}$'dir. Baskın yakınsaklık gereğince integral $\int_0^\pi \frac{\sin u}{u} \, du = \operatorname{Si}(\pi)$'ye yakınsar.

Madde 4. Simetri gereğince $\theta \in [\delta, \frac{\pi}{2}]$ almak yeter. Kısım 2.3 gereğince $S_N w(\frac{\pi}{2}) \to 1$ olur. Madde 1 ve bir kısmi integrasyon gereğince şu geçerlidir:
$$ \int_\theta^{\pi/2} \frac{\sin 2mt}{\sin t} \, dt = \Big[ -\frac{\cos 2mt}{2m \sin t} \Big]_\theta^{\pi/2} - \int_\theta^{\pi/2} \frac{\cos 2mt \cos t}{2m \sin^2 t} \, dt . $$
Sınır terimleri en çok $\frac{1}{2m} + \frac{1}{2m \sin \delta}$'dır. Son integral en çok $\frac{1}{2m} \int_\theta^{\pi/2} \frac{\cos t}{\sin^2 t} \, dt = \frac{1}{2m} \big( \frac{1}{\sin \theta} - 1 \big)$'dir. Demek ki her $\theta \in [\delta, \frac{\pi}{2}]$ için $|S_N w(\theta) - S_N w(\frac{\pi}{2})| \le \frac{2}{\pi} \cdot \frac{3}{2m \sin \delta}$ olur.
:::

Demek ki kısmi toplamlar her $[\delta, \pi - \delta]$ üzerinde $1$'e yakınsar, ama $(0, \pi)$ üzerindeki maksimumları $1.17898$'e yakınsar. $w$'nin $0$'daki sıçraması $2$'dir ve $0.17898$ olan aşma, bunun $\%8.95$'idir. Buna **Gibbs olayı** (Gibbs phenomenon) denir. @fig:fejr-gibbs içindeki resim, tepenin aynı yükseklikte $0$'a kaydığını gösteriyor. $u = \frac{(N + 1) \theta}{\pi}$ değişkeniyle eğriler, $\pi$ yerine $\pi u$ alınarak madde 3'ün ispatı gereğince, $\frac{2}{\pi} \operatorname{Si}(\pi u)$'ya yaklaşır.

::: figure fig:fejr-gibbs {fig=n8-fejr-gibbs width=0.95}
(a) $[0, 0.8]$ üzerinde $S_9 w$ (kesikli), $S_{99} w$ (noktalı) ve $S_{999} w$ (düz çizgi); $\frac{\pi}{N + 1}$'deki tepeleri $1.18233$, $1.17901$ ve $1.17898$'dir (noktalar). (b) Aynı toplamlar $u = \frac{(N + 1) \theta}{\pi}$'ye göre, $\frac{2}{\pi} \operatorname{Si}(\pi u)$ limit eğrisiyle (kesikli) birlikte. Tepe $u = 1$'dedir.
:::

Aşmayı Henry Wilbraham 1848'de buldu [@wilbraham1848], J. Willard Gibbs de 1899'da yeniden betimledi [@gibbs1899].

## Tepeyi hesaplamak

Aşağıdaki program tepeyi madde 2 olmadan bulur.

::: algorithm alg:fejr-gibbs (Kısmi toplamın tepesi)
1. verilen: tek sayı olan bir $N$
2. $x = 3/(N + 1)$ alın
3. yineleyin: $d_1 = \sum_{k \text{ tek} \le N} \cos kx$ ve $d_2 = -\sum_{k \text{ tek} \le N} k \sin kx$ değerlerini hesaplayın ve $x$'in yerine $x - d_1/d_2$ koyun; adım $10^{-15} x$'in altına inince durun
4. $x$ ve $S_N w(x)$ değerlerini döndürün
:::

```go file=examples/N8/kernels/kernels.go region=gibbs
x = 3 / float64(n+1) // a first guess near pi/(N + 1)
for step := 0; step < 50; step++ {
    d1, d2 := 0.0, 0.0 // the first and second derivatives
    for k := 1; k <= n; k += 2 {
        d1 += math.Cos(float64(k) * x)
        d2 -= float64(k) * math.Sin(float64(k)*x)
    }
    dx := d1 / d2
    x -= dx
    if math.Abs(dx) < 1e-15*x {
        break
    }
}
return x, Square(n, x)
```

Testler $N = 9$, $99$ ve $999$ için $1.18233$, $1.17901$ ve $1.17898$ tepelerini, $\frac{\pi}{N + 1}$'e uzaklığı $10^{-12}$'den küçük olan yerlerde bulur; Simpson kuralıyla da $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$ bulur.

## Başka sıçramalar ve Fejér ortalamaları

Aynı yüzde, parçalı pürüzsüz bir fonksiyonun her sıçramasında ortaya çıkar. A2, Kısım 8.7 bunu @ex:cip-sawtooth örneğindeki $\frac{\pi - x}{2}$ testere dişi için gözlemledi; @exr:fejr-gibbs-sawtooth, buradaki aşmanın, $\pi$ olan sıçramanın $(\operatorname{Si}(\pi) - \frac{\pi}{2})/\pi = 0.0895$ katı olduğunu ispatlar. $x_i$'lerde $J_i$ sıçramaları olan parçalı pürüzsüz bir $f$ için, $x_i$'ye kaydırılmış testere dişinin $\frac{J_i}{\pi}$ katını çıkarın. Geriye, $n \ne 0$ için $\hat g(n) = \widehat{g'}(n)/(in)$ olan sürekli ve parçalı pürüzsüz bir $g$ kalır. Cauchy-Schwarz ve Bessel eşitsizlikleri gereğince $\sum_n |\hat g(n)| < \infty$'dur, dolayısıyla Fejér teoremi gereğince $S_N g \to g$ yakınsaması düzgündür. Her testere dişinin serisi kendi sıçramasından uzakta düzgün yakınsar, dolayısıyla $x_i$ yakınında $f$'nin kısmi toplamları limitte $0.0895 \, |J_i|$ kadar aşma yapar.

Fejér ortalamaları farklı davranır. $m \le f \le M$ ise $m \le \sigma_N f \le M$ olur, çünkü $\sigma_N f(\theta)$, $f(\theta - t)$'nin, ortalaması $1$ olan $F_N \ge 0$ ağırlığıyla bir ortalamasıdır. Kare dalga için $-1 < \sigma_N w < 1$'dir, çünkü $F_N$ yalnızca sonlu sayıda noktada sıfırdır. Fejér ortalamaları hiçbir zaman aşma yapmaz. @fig:fejr-fejer-means içindeki resim onları kısmi toplamlarla karşılaştırıyor.

::: figure fig:fejr-fejer-means {fig=n8-fejr-fejer-means width=0.95}
(a) $[-\pi, \pi]$ üzerinde kare dalganın $\sigma_9 w$ ve $\sigma_{99} w$ Fejér ortalamaları. Kesin olarak $-1$ ile $1$ arasında kalırlar. (b) Sıçramanın yakınında: tepesi $1.17901$ olan $S_{99} w$ ve $1$'e aşma yapmadan yükselen $\sigma_{99} w$.
:::

::: check chk:fejr-gibbs
1. $S_3 w = \frac{4}{\pi} (\sin \theta + \frac13 \sin 3\theta)$'nın $(0, \pi)$ içindeki yerel maksimumları nerededir? @thm:fejr-gibbs teoreminin 2. maddesiyle karşılaştırın.
2. Aşma neden $w$'ye bir sabit eklenerek giderilemez?
3. $0 \le f \le 1$ olan bir $f$ fonksiyonu için $\sigma_N f$ hakkında ve $S_N f$ hakkında ne söylenebilir?
:::
