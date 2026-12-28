---
title: "Pürüzsüzlük ve azalma"
source: content/N8-fourier-analysis/01-fourier-series/04-fser-decay.md
source_hash: "795b5f5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$'nin her türevi, $\hat f(n)$'nin azalmasında $n$'nin bir kuvvetini kazandırır.

## Türevler

$\mathbb{T}$ üzerindeki sürekli bir $f$ fonksiyonu için, her $[t_{j-1}, t_j]$ üzerinde $f$ bir $C^1$ fonksiyonuyla çakışacak biçimde $-\pi = t_0 < t_1 < \dots < t_m = \pi$ noktaları varsa, $f$'ye parçalı $C^1$ deriz. O zaman $t_j$ noktaları dışında $f'$ vardır, sınırlıdır ve integrallenebilirdir.

::: proposition prop:fser-derivative (Bir türevin katsayıları) {lean="none: this library has it only for a function with a derivative at every point, not for a piecewise smooth one"}
$f$, $\mathbb{T}$ üzerinde sürekli ve parçalı $C^1$ olsun. O zaman her $n \in \mathbb{Z}$ için $\widehat{f'}(n) = i n \hat f(n)$ olur.
:::

::: proof
Her parça üzerinde kısmi integrasyon yapın (@thm:integration-by-parts):
$$ \int_{t_{j-1}}^{t_j} f'(\theta) e^{-i n \theta} \, d\theta = \Big[ f(\theta) e^{-i n \theta} \Big]_{t_{j-1}}^{t_j} + i n \int_{t_{j-1}}^{t_j} f(\theta) e^{-i n \theta} \, d\theta . $$
$j$ üzerinden toplayın. $f$ sürekli olduğundan sınır terimleri teleskopik olarak $f(\pi) e^{-i n \pi} - f(-\pi) e^{i n \pi}$'ye sadeleşir. Bu $0$'dır, çünkü $e^{-i n \pi} = e^{i n \pi}$ ve $f(\pi) = f(-\pi)$'dir. $2\pi$'ye bölün.
:::

::: pitfall
Kural, yalnızca $(-\pi, \pi)$ üzerinde değil, $\mathbb{T}$ üzerinde süreklilik ister. Testere dişi için $(-\pi, \pi)$ üzerinde $f' = 1$'dir, dolayısıyla $n \ne 0$ için $\widehat{f'}(n) = 0$ olur. Ama $i n \hat f(n) = i n (-1)^n i / n = (-1)^{n+1}$'dir. Kural bozulur, çünkü testere dişi $\pi$'de sıçrar ve ispattaki sınır terimleri birbirini götürmez.
:::

::: proposition prop:fser-decay (Pürüzsüzlük azalma verir) {lean="none: the coefficients of a piecewise C1 derivative; Mathlib has the derivative rule only for smooth periodic functions and no piecewise C1 functions"}
$k \ge 1$ olsun ve $f \in C^{k-1}(\mathbb{T})$, $f^{(k-1)}$ parçalı $C^1$ olacak biçimde verilsin. O zaman $\widehat{f^{(k)}}(n) = (i n)^k \hat f(n)$ olur ve $n \ne 0$ için şu geçerlidir:
$$ |\hat f(n)| \le \frac{\lVert f^{(k)} \rVert_1}{|n|^k} . $$ {#eq:fser-decay}
Ayrıca $\sum_n |n|^{2k} |\hat f(n)|^2 \le \lVert f^{(k)} \rVert_2^2$'dir, dolayısıyla $|n| \to \infty$ iken $|n|^k \hat f(n) \to 0$ olur.
:::

::: proof
$j < k - 1$ için $f^{(j)}$ fonksiyonu $\mathbb{T}$ üzerinde $C^1$'dir, dolayısıyla @prop:fser-derivative, $\widehat{f^{(j+1)}}(n) = i n \widehat{f^{(j)}}(n)$ verir. Önerme $j = k - 1$ için de uygulanır, çünkü $f^{(k-1)}$, $\mathbb{T}$ üzerinde sürekli ve parçalı $C^1$'dir. Demek ki $\widehat{f^{(k)}}(n) = (i n)^k \hat f(n)$ olur ve @eq:fser-coefficient-bound, @eq:fser-decay eşitsizliğini verir. $f^{(k)}$ fonksiyonu sınırlıdır, dolayısıyla $L^2(\mathbb{T})$ içindedir. $(e_n)$ ortonormal sistemi için Bessel eşitsizliği (@prop:hilb-bessel), $\sum |n|^{2k} |\hat f(n)|^2 = \sum |\widehat{f^{(k)}}(n)|^2 \le \lVert f^{(k)} \rVert_2^2$ verir. Yakınsak bir serinin terimleri $0$'a yakınsar.
:::

Üçgen dalga sürekli ve parçalı $C^1$'dir; türevi $(-\pi, 0)$ ve $(0, \pi)$ üzerinde kare dalgaya eşittir. Kural, tek sayı olan $n$ için $i n \cdot (-2)/(\pi n^2) = 2/(\pi i n)$ verir; bu, @ex:fser-three-waves örneğindeki kare dalganın katsayısıdır.

## Sıçramalar

::: example ex:fser-jumps (Sıçramaları olan bir fonksiyonun katsayıları)
$-\pi < t_1 < \dots < t_m = \pi$ olsun ve $\mathbb{T}$ üzerindeki $f$, her $(t_{j-1}, t_j)$ açık yayı üzerinde, kapalı yay üzerinde $C^1$ olan bir fonksiyonla çakışsın; burada $t_0 = -\pi$'dir. $J_j = f(t_j^+) - f(t_j^-)$, $t_j$'deki sıçrama olsun; $t_m = \pi$'de $f(\pi^+)$ değeri $f(-\pi^+)$ anlamına gelir. @prop:fser-derivative ispatındaki gibi her yay üzerinde kısmi integrasyon yapmak, bu kez sınır terimleri bırakır. $t_j$'de bunlar birleşip $J_j e^{-i n t_j} / (i n)$ verir ve $n \ne 0$ için şu elde edilir:
$$ 2\pi \hat f(n) = \frac{1}{i n} \Big( \sum_{j = 1}^{m} J_j e^{-i n t_j} + \int_{-\pi}^{\pi} f'(\theta) e^{-i n \theta} \, d\theta \Big) . $$ {#eq:fser-jumps}
Kare dalga için $0$'da $J = 2$, $\pi$'de $J = -2$ ve $f' = 0$'dır. Demek ki önceki gibi $2\pi \hat f(n) = (2 - 2 (-1)^n)/(i n)$ olur. Testere dişi için $\pi$'de $J = -2\pi$ ve $f' = 1$'dir; $f'$ ile $e^{-i n \theta}$'nın çarpımının integrali $0$'dır. Demek ki $2\pi \hat f(n) = -2\pi (-1)^n / (i n)$ ve $\hat f(n) = (-1)^n i / n$ olur.
:::

Sonraki kısmın Riemann-Lebesgue lemması gereğince @eq:fser-jumps içindeki integral $0$'a yakınsar. Demek ki tek bir $J \ne 0$ sıçraması $|n \hat f(n)| \to |J| / 2\pi$ verir ve katsayıların mertebesi tam olarak $1/n$'dir. @fig:fser-coefficients içindeki resim üç hızı karşılaştırıyor: bir sıçrama, bir köşe ve her mertebeden türevi olan bir fonksiyon.

::: figure fig:fser-coefficients {fig=n8-fser-coefficients width=0.6}
Logaritmik ölçeklerde $|\hat f(n)|$ büyüklükleri. Kare dalga için bunlar, tek sayı olan $n$'lerde $2/(\pi n)$'dir (dolu noktalar, eğim $-1$). Üçgen dalga için, tek sayı olan $n$'lerde $2/(\pi n^2)$'dir (içi boş noktalar, eğim $-2$). Pürüzsüz $e^{\cos \theta}$ fonksiyonunun $n = 1, \dots, 6$ için katsayıları $0.565$, $0.136$, $0.0222$, $0.00274$, $0.000271$ ve $0.0000225$'tir; bunlar $n$'nin her kuvvetinden daha hızlı azalır.
:::

$e^{\cos \theta}$ her $k$ için $C^k$ olduğundan @eq:fser-decay, onun katsayılarını her $k$ için $|n|^{-k}$'nin sabit bir katıyla sınırlar.

## Sınırlı değişim

$k = 1$ için @eq:fser-decay sınırı sürekli bir fonksiyon ister. [[bounded-variation|Sınırlı değişimli]] fonksiyonlar (@def:bv-bounded-variation) sıçrayabilir, yine de katsayılarının mertebesi $1/n$'dir.

::: proposition prop:fser-bounded-variation (Sınırlı değişimli bir fonksiyonun katsayıları) {lean="none: Mathlib has no bound on Fourier coefficients by the variation of a function"}
$f$'nin $[-\pi, \pi]$ üzerindeki değişimi sonlu bir $V$ sayısı olsun. O zaman $n \ne 0$ için şu geçerlidir:
$$ |\hat f(n)| \le \frac{V}{\pi |n|} . $$ {#eq:fser-bv}
:::

::: proof
@thm:bv-jordan gereğince $f$, iki artan fonksiyonun farkıdır, dolayısıyla sınırlı ve integrallenebilirdir. $K \ge 1$, $\theta_k = -\pi + 2\pi k / K$ ve $E(\theta) = e^{-i n \theta} / (-i n)$ olsun; o zaman $E' = e^{-i n \theta}$, $|E| = 1/|n|$ ve $E(\pi) = E(-\pi)$ olur. $f_k = f(\theta_k)$ ve $E_k = E(\theta_k)$ yazın. $R = \sum_{k = 1}^{K} f_k (E_k - E_{k-1})$ Riemann toplamı, kısmi toplama ile ve $E_0 = E_K$ kullanılarak şuna eşittir:
$$ R = (f_K - f_1) E_K - \sum_{k = 1}^{K - 1} (f_{k+1} - f_k) E_k , $$
dolayısıyla $|R| \le V/|n| + V/|n|$ olur. $[\theta_{k-1}, \theta_k]$ üzerinde $|f(\theta) - f_k|$ farkı en çok $f$'nin oradaki $V_k$ değişimi kadardır, dolayısıyla şu elde edilir:
$$ \Big| \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta - R \Big| \le \sum_{k = 1}^{K} \frac{2\pi}{K} V_k \le \frac{2\pi V}{K} . $$
$K \to \infty$ alın: $2\pi |\hat f(n)| \le 2V/|n|$.
:::

Sınır keskindir. $[-\pi, \pi]$ üzerinde, $[-\pi, 0)$'da $f = -1$, $f(0) = 0$ ve $(0, \pi]$'de $f = 1$ alın. Değişimi $V = 2$'dir ve katsayıları kare dalganınkilerdir, dolayısıyla tek sayı olan $n$ için $|\hat f(n)| = 2/(\pi n) = V/(\pi n)$ olur. @exr:fser-bv-proof, çember üzerindeki bir fonksiyon için, $\pi$'deki sıçramayı da sayarak sınırı iyileştirir.

::: check chk:fser-decay
1. $[-\pi, \pi]$ üzerinde $f(\theta) = \theta (\pi^2 - \theta^2)$ olsun. $f$'nin $\mathbb{T}$ üzerinde $C^1$ olduğunu gösterin ve $f'' = -6\theta$ ile $n \ne 0$ için $\hat f(n)$'yi bulun.
2. $1/(1 + n^2)$ sayıları, $\mathbb{T}$ üzerindeki bir $C^2$ fonksiyonunun katsayıları olabilir mi?
3. Üçgen dalga için @eq:fser-bv sınırını gerçek katsayılarıyla karşılaştırın.
:::
