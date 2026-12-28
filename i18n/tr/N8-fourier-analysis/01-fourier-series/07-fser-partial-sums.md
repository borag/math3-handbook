---
title: "Teklik ve mutlak yakınsaklık"
source: content/N8-fourier-analysis/01-fourier-series/07-fser-partial-sums.md
source_hash: "0650120a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teklik

::: theorem thm:fser-uniqueness (Katsayıların tekliği) {lean="none: Mathlib has uniqueness of coefficients in L2 by the Hilbert basis but not in L1"}
$f \in L^1(\mathbb{T})$ olsun ve her $n \in \mathbb{Z}$ için $\hat f(n) = 0$ olsun. O zaman hemen her yerde $f = 0$'dır. Demek ki $L^1(\mathbb{T})$'nin katsayıları aynı olan iki fonksiyonu hemen her yerde eşittir.
:::

::: proof
*Adım 1: sürekli bir fonksiyon.* $g$, $\mathbb{T}$ üzerinde sürekli olsun ve her $n$ için $\hat g(n) = 0$ olsun. O zaman $g \in L^2(\mathbb{T})$'dir ve her $n$ için $\langle e_n, g \rangle = \hat g(n) = 0$ olur. @thm:hilb-trig-complete gereğince $(e_n)$ sistemi tamdır, dolayısıyla $\lVert g \rVert_2 = 0$'dır. $\int |g|^2 = 0$ olan sürekli bir fonksiyon her yerde $0$'dır.

*Adım 2: yumuşatma.* $0 < \delta < \pi$ olsun ve $h_\delta$, Kısım 1.6'daki şapka olsun. @thm:fser-convolution gereğince $f * h_\delta$ süreklidir ve katsayıları $\hat f(n) \hat h_\delta(n) = 0$'dır. Adım 1 gereğince $f * h_\delta = 0$ olur.

*Adım 3: limit.* $h_\delta \ge 0$'ın ortalaması $1$ olduğundan ve $\delta \le |\varphi| \le \pi$ için sıfır olduğundan, hemen her $\theta$ için şu geçerlidir:
$$ (f * h_\delta)(\theta) - f(\theta) = \frac{1}{2\pi} \int_{-\delta}^{\delta} \big( f(\theta - \varphi) - f(\theta) \big) h_\delta(\varphi) \, d\varphi $$
Mutlak değer alın, $\theta$'ya göre integral alın ve Tonelli teoremiyle sırayı değiştirin:
$$ \lVert f * h_\delta - f \rVert_1 \le \frac{1}{2\pi} \int_{-\delta}^{\delta} \lVert f(\cdot - \varphi) - f \rVert_1 \, h_\delta(\varphi) \, d\varphi \le \sup_{|\varphi| \le \delta} \lVert f(\cdot - \varphi) - f \rVert_1 . $$
@lem:fser-translation gereğince sağ taraf $\delta \to 0$ iken $0$'a yakınsar. $f * h_\delta = 0$ olduğundan sol taraf her $\delta$ için $\lVert f \rVert_1$'dir. Demek ki $\lVert f \rVert_1 = 0$ olur.
:::

## Mutlak yakınsaklık

::: theorem thm:fser-absolute-convergence (Toplanabilir katsayılar) {lean="none: this library has it only for a continuous function, not for an integrable one"}
$f \in L^1(\mathbb{T})$ ve $\sum_{n \in \mathbb{Z}} |\hat f(n)| < \infty$ olsun. O zaman $S_N f$, $\mathbb{T}$ üzerinde sürekli bir $g$ fonksiyonuna düzgün yakınsar ve hemen her yerde $f = g$ olur. $f$ sürekliyse $S_N f \to f$ yakınsaması düzgündür.
:::

::: proof
$\hat f(n) e^{i n \theta}$ terimlerinin sınırları, toplamı sonlu olan $|\hat f(n)|$ sayılarıdır. Gerçek ve sanal kısımlara uygulanan M-testi (@thm:weierstrass-m-test) gereğince $S_N f$ bir $g$ fonksiyonuna düzgün yakınsar. Bu fonksiyon @thm:nsp-uniform-limit gereğince süreklidir. Sabit bir $m$ için $S_N f(\theta) e^{-i m \theta} \to g(\theta) e^{-i m \theta}$ yakınsaması düzgündür, dolayısıyla @thm:uniform-limit-integral ve @eq:fser-orthogonality gereğince şu elde edilir:
$$ \hat g(m) = \lim_{N \to \infty} \frac{1}{2\pi} \int_{-\pi}^{\pi} S_N f(\theta) e^{-i m \theta} \, d\theta = \hat f(m) . $$
@thm:fser-uniqueness gereğince hemen her yerde $f = g$ olur. $f$ sürekliyse $f - g$ süreklidir ve hemen her yerde $0$'dır, dolayısıyla her yerde $f = g$ olur.
:::

::: corollary cor:fser-c2-convergence (Pürüzsüz bir fonksiyon için yakınsaklık) {lean="none: a rate of uniform convergence of partial sums; Mathlib has no such bound"}
$f \in C^1(\mathbb{T})$ ve $f'$ parçalı $C^1$ olsun. O zaman $N \ge 1$ için şu geçerlidir:
$$ \sup_{\theta} |f(\theta) - S_N f(\theta)| \le \frac{2 \lVert f'' \rVert_1}{N} . $$
:::

::: proof
$k = 2$ ile @prop:fser-decay gereğince $n \ne 0$ için $|\hat f(n)| \le \lVert f'' \rVert_1 / n^2$ olur, dolayısıyla katsayılar toplanabilirdir ve düzgün olarak $f = \sum \hat f(n) e_n$'dir. Demek ki $|f - S_N f| \le \sum_{|n| > N} |\hat f(n)| \le 2 \lVert f'' \rVert_1 \sum_{n > N} n^{-2}$ olur. $n^{-2} < \int_{n-1}^{n} x^{-2} \, dx$ olduğundan son toplam $\int_N^\infty x^{-2} \, dx = 1/N$'den küçüktür.
:::

## Üçgen dalga

Üçgen dalga sürekli ve parçalı $C^1$'dir; $\pi/2$ ve tek sayı olan $n$ için $-2/(\pi n^2)$ katsayıları toplanabilirdir. @thm:fser-absolute-convergence gereğince serisi ona düzgün yakınsar:
$$ |\theta| = \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ tek}} \frac{\cos k \theta}{k^2} \qquad (|\theta| \le \pi) . $$ {#eq:fser-triangle-sum}

::: corollary cor:fser-odd-squares (Karelerin terslerinin toplamları)
$$ \sum_{k \text{ tek}} \frac{1}{k^2} = \frac{\pi^2}{8} , \qquad \sum_{n = 1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
@eq:fser-triangle-sum içinde $\theta = 0$ alın: $0 = \frac{\pi}{2} - \frac{4}{\pi} \sum_{k \text{ tek}} k^{-2}$. İkinci toplam için, çift numaralı terimler $\sum_m (2m)^{-2} = \frac14 \sum_n n^{-2}$'dir. Demek ki $\frac34 \sum_n n^{-2} = \pi^2/8$ olur.
:::

::: lean cor:fser-odd-squares
:::

N7 ikinci toplamı, testere dişi için Parseval özdeşliğinden buldu (@prop:hilb-basel). Burada ise bir noktadaki yakınsaklıktan gelir. Kısmi toplamın hatası şudur:
$$ |\theta| - S_N(\theta) = -\frac{4}{\pi} \sum_{k \text{ tek}, \, k > N} \frac{\cos k\theta}{k^2} , $$
ve büyüklüğü, bütün kosinüslerin $\pm 1$ olduğu $\theta = 0$ ve $\theta = \pm \pi$ noktalarında en büyüktür. Demek ki sup normundaki hata $\frac{4}{\pi} \big( \frac{\pi^2}{8} - \sum_{k \text{ tek}, \, k \le N} k^{-2} \big)$'dir. @fig:fser-triangle içindeki resim toplamları ve hatalarını gösteriyor.

::: figure fig:fser-triangle {fig=n8-fser-triangle width=0.95}
Solda: $|\theta|$ üçgen dalgası (siyah) ve $S_1$ (kesikli), $S_5$ (noktalı) ve $S_{10}$ (düz çizgi) kısmi toplamları. Sağda: aynı çizgi biçimleriyle $|\theta| - S_N$ hataları. Her birinin büyüklüğü $0$'da ve $\pm\pi$'de en büyüktür; sup normundaki hatalar $0.2976$, $0.1052$ ve $0.0635$'tir. Çift numaralı katsayılar $0$ olduğundan $S_{10} = S_9$'dur.
:::

::: algorithm alg:fser-partial-sum (Bir noktada kısmi toplam)
1. girdi: $|n| \le N$ için $c_n$ katsayıları, $N$ mertebesi, bir $\theta$ noktası
2. $s \leftarrow c_0$
3. $n = 1, \dots, N$ için:
4. | $s \leftarrow s + c_n e^{i n \theta} + c_{-n} e^{-i n \theta}$
5. $s$ değerini döndürün
:::

```go file=examples/N8/fseries/fseries.go region=partialsum
s := c(0)
for n := 1; n <= N; n++ {
    s += c(n)*cmplx.Rect(1, float64(n)*theta) + c(-n)*cmplx.Rect(1, -float64(n)*theta)
}
```

## Kosinüs serisi

N3, $\sum \cos(k x)/k^2$ serisinin $[0, 2\pi]$ üzerinde düzgün yakınsadığını ispatladı ve toplamını vermeye söz verdi (@ex:nsp-cosine-series). İşte o toplam.

::: proposition prop:fser-cosine-series (Bir kosinüs serisi)
$0 \le x \le 2\pi$ için şu geçerlidir:
$$ \sum_{k = 1}^{\infty} \frac{\cos k x}{k^2} = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4} . $$ {#eq:fser-cosine-series}
:::

::: proof
$[0, 2\pi]$ üzerinde $g(x) = \frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4}$ olsun. O zaman $g(0) = g(2\pi) = \pi^2/6$'dır, dolayısıyla $g$, $\mathbb{T}$ üzerinde sürekli bir fonksiyona genişler. Bu fonksiyon parçalı $C^1$'dir ve $(0, 2\pi)$ üzerinde $g'(x) = (x - \pi)/2$'dir. Bu, A2'deki $(\pi - x)/2$ testere dişinin $-1$ katıdır; testere dişinin katsayıları $n \ne 0$ için $-i/(2n)$ ve $n = 0$ için $0$'dır (@ex:cip-sawtooth). Demek ki $\widehat{g'}(n) = i/(2n)$ olur ve @prop:fser-derivative gereğince şu elde edilir:
$$ \hat g(n) = \frac{\widehat{g'}(n)}{i n} = \frac{1}{2 n^2} \qquad (n \ne 0) . $$
Ayrıca $2\pi \hat g(0) = \int_0^{2\pi} g = \frac{\pi^3}{3} - \pi^3 + \frac{2\pi^3}{3} = 0$'dır. Katsayılar toplanabilir ve $g$ süreklidir, dolayısıyla @thm:fser-absolute-convergence gereğince her $x$ için şu geçerlidir:
$$ g(x) = \sum_{n \ne 0} \frac{e^{i n x}}{2 n^2} = \sum_{k = 1}^{\infty} \frac{\cos k x}{k^2} . $$
:::

::: lean prop:fser-cosine-series
:::

@fig:fser-cosine-series içindeki resim kapalı biçimi N3'teki bantla birlikte gösteriyor.

::: figure fig:fser-cosine-series {fig=n8-fser-cosine-series width=0.6}
$[0, 2\pi]$ üzerinde $\sum \cos(k x)/k^2$ serisinin $\frac{\pi^2}{6} - \frac{\pi x}{2} + \frac{x^2}{4}$ toplamı (düz çizgi), M-testinin yarı genişliği $t_2 = \pi^2/6 - \frac54 \approx 0.395$ olan bandı içinde. $s_2 = \cos x + \frac14 \cos 2x$ kısmi toplamı (kesikli) bandın içinde kalır ve bütün kosinüslerin $1$ olduğu $0$ ve $2\pi$ noktalarında bandın alt kenarına değer.
:::

::: check chk:fser-partial-sums
1. @eq:fser-cosine-series ile $\sum_{k \ge 1} (-1)^{k+1} / k^2$ toplamını bulun.
2. Kare dalganın katsayılarının neden toplanabilir olmadığını iki yolla açıklayın: değerlerinden ve sıçramadan.
3. $[-\pi, \pi]$ üzerinde $\theta^2$, $|\sin \theta|$ ve testere dişi fonksiyonlarından hangilerinin katsayıları toplanabilirdir?
:::
