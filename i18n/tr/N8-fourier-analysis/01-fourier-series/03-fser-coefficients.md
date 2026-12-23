---
title: "Fourier katsayıları"
source: content/N8-fourier-analysis/01-fourier-series/03-fser-coefficients.md
source_hash: "363f231b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A1, bir vektörün bir ortonormal sisteme göre [[fourier-coefficient|Fourier katsayılarını]] tanımladı. $L^2(\mathbb{T})$'nin $e_n(\theta) = e^{i n \theta}$ sistemi için $f$'nin katsayısı $\langle e_n, f \rangle$'dir. Onu tanımlayan integral her $f \in L^1(\mathbb{T})$ için anlamlıdır.

## Katsayılar ve seri

::: definition def:fser-fourier-coefficient (Fourier katsayısı)
$f \in L^1(\mathbb{T})$ ve $n \in \mathbb{Z}$ olsun. $f$'nin $n$-inci Fourier katsayısı şudur:
$$ \hat f(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-i n \theta} \, d\theta . $$ {#eq:fser-coefficient}
:::

::: lean def:fser-fourier-coefficient
:::

$|e^{-i n \theta}| = 1$ olduğundan her katsayı normla sınırlıdır:
$$ |\hat f(n)| \le \lVert f \rVert_1 \qquad (n \in \mathbb{Z}) . $$ {#eq:fser-coefficient-bound}
$f \mapsto \hat f(n)$ dönüşümü doğrusaldır ve @eq:fser-shift gereğince integral, uzunluğu $2\pi$ olan herhangi bir aralık üzerinden alınabilir.

::: definition def:fser-fourier-series (Fourier serisi)
$f \in L^1(\mathbb{T})$ olsun. $\sum_{n \in \mathbb{Z}} \hat f(n) e^{i n \theta}$ biçimsel serisine $f$'nin **Fourier serisi** (Fourier series) denir. Şöyle yazarız:
$$ f \sim \sum_{n \in \mathbb{Z}} \hat f(n) e^{i n \theta} . $$
:::

::: lean def:fser-fourier-series
:::

Yakınsaklıktan söz etmek için toplamı simetrik alırız.

::: definition def:fser-partial-sum (Kısmi toplam)
$f \in L^1(\mathbb{T})$ ve $N \ge 0$ olsun. Mertebesi $N$ olan şu trigonometrik polinoma, $f$'nin **Fourier serisinin kısmi toplamı** (partial sum of the Fourier series) denir:
$$ S_N f(\theta) = \sum_{n = -N}^{N} \hat f(n) e^{i n \theta} . $$ {#eq:fser-partial-sum}
$N \to \infty$ iken $S_N f(\theta)$ yakınsıyorsa seri $\theta$ noktasında yakınsar.
:::

::: lean def:fser-partial-sum
:::

@thm:hilb-parseval ve @thm:hilb-trig-complete gereğince her $f \in L^2(\mathbb{T})$ için $L^2(\mathbb{T})$'de $S_N f \to f$ ve $\lVert f \rVert_2^2 = \sum |\hat f(n)|^2$ olur.

Serinin gerçek biçimi $n$ ve $-n$ terimlerini bir araya getirir. Şunları alın:
$$ a_n = \hat f(n) + \hat f(-n) = \frac{1}{\pi} \int_{-\pi}^{\pi} f(\theta) \cos n \theta \, d\theta , \qquad b_n = i \big( \hat f(n) - \hat f(-n) \big) = \frac{1}{\pi} \int_{-\pi}^{\pi} f(\theta) \sin n \theta \, d\theta . $$ {#eq:fser-real-form}
O zaman $n \ge 1$ için $\hat f(\pm n) = (a_n \mp i b_n)/2$ ve $\hat f(n) e^{i n \theta} + \hat f(-n) e^{-i n \theta} = a_n \cos n\theta + b_n \sin n\theta$ olur. Demek ki şu elde edilir:
$$ S_N f(\theta) = \frac{a_0}{2} + \sum_{n = 1}^{N} \big( a_n \cos n \theta + b_n \sin n \theta \big) . $$
Gerçek bir $f$ için $a_n$ ve $b_n$ sayıları gerçektir ve $\hat f(-n) = \overline{\hat f(n)}$ olur.

::: example ex:fser-three-waves (Üç dalganın katsayıları)
Kare dalga için $\hat f(0) = 0$'dır ve $n \ne 0$ için şu geçerlidir:
$$ \hat f(n) = \frac{1}{2\pi} \Big( \int_0^{\pi} e^{-i n \theta} \, d\theta - \int_{-\pi}^{0} e^{-i n \theta} \, d\theta \Big) = \frac{1}{2\pi} \cdot \frac{2 \big( 1 - (-1)^n \big)}{i n} . $$
Demek ki $\hat f(n)$, tek sayı olan $n$ için $2/(\pi i n)$, çift sayı olan $n$ için $0$'dır ve tek sayı olan $n$ için $b_n = 4/(\pi n)$ olur. Özel olarak $|\hat f(\pm 1)| = 2/\pi \approx 0.63662$'dir.

$|\theta|$ üçgen dalgası çift fonksiyondur, dolayısıyla $\hat f(n) = \frac{1}{\pi} \int_0^{\pi} \theta \cos n \theta \, d\theta$ olur. Bu, $\hat f(0) = \pi/2$ verir ve $n \ne 0$ için bir kısmi integrasyon (@thm:integration-by-parts) şunu verir:
$$ \hat f(n) = \frac{1}{\pi} \Big[ \frac{\theta \sin n\theta}{n} + \frac{\cos n\theta}{n^2} \Big]_0^{\pi} = \frac{(-1)^n - 1}{\pi n^2} . $$
Demek ki $\hat f(n)$, tek sayı olan $n$ için $-2/(\pi n^2)$, çift sayı olan $n \ne 0$ için $0$'dır ve tek sayı olan $n$ için $a_n = -4/(\pi n^2)$ olur.

Testere dişi için N7, $\hat f(0) = 0$ ve $\hat f(n) = (-1)^n i / n$ buldu (@sec:hilb-fourier). O zaman $b_n = i \cdot 2 (-1)^n i / n = 2 (-1)^{n+1} / n$ olur. Bu üç sonuç, @eq:fser-three-waves ile verilen serilerdir.
:::

## Katsayıları hesaplamak

$j = 0, \dots, M - 1$ için $\theta_j = 2\pi j / M$ olan $M$ nokta alın ve $[0, 2\pi]$ üzerindeki integralin yerine yamuk kuralını koyun. Periyodik bir fonksiyon için kuralın iki uç değeri eşittir ve kural, örneklerin ortalaması olur:
$$ c_n = \frac{1}{M} \sum_{j = 0}^{M - 1} f(\theta_j) e^{-i n \theta_j} . $$ {#eq:fser-trapezoid}
Bu, A2'deki ayrık Fourier dönüşümüdür. Onun $X_k = \frac{1}{\sqrt M} \sum_j x_j e^{-2\pi i j k / M}$ normalleştirmesiyle (@alg:cip-dft), $x_j = f(\theta_j)$ örnek vektörü $0 < n < M$ için $c_n = X_n / \sqrt M$ ve $c_{-n} = X_{M - n} / \sqrt M$ verir.

::: algorithm alg:fser-coefficients (Örneklerden Fourier katsayıları)
1. girdi: $\mathbb{T}$ üzerinde bir $f$ fonksiyonu, $M$ örnek sayısı, $N < M/2$ mertebesi
2. $j = 0, \dots, M - 1$ için:
3. | $x_j \leftarrow f(2\pi j / M)$
4. $n = -N, \dots, N$ için:
5. | $c_n \leftarrow \frac{1}{M} \sum_{j} x_j e^{-2\pi i m / M}$, burada $m = n j \bmod M$
6. $c_{-N}, \dots, c_N$ değerlerini döndürün
:::

```go file=examples/N8/fseries/fseries.go region=coefficients
x := make([]float64, M)
for j := range x {
    x[j] = f(2 * math.Pi * float64(j) / float64(M))
}
c := make([]complex128, 2*N+1)
for n := -N; n <= N; n++ {
    var sum complex128
    for j := 0; j < M; j++ {
        // exp(-i n theta_j), with n j reduced modulo M
        m := ((n*j)%M + M) % M
        sum += complex(x[j], 0) * cmplx.Rect(1, -2*math.Pi*float64(m)/float64(M))
    }
    c[n+N] = sum / complex(float64(M), 0)
}
```

Kural, bir $P = \sum_{|m| < M/2} p_m e_m$ trigonometrik polinomu için kesindir. Gerçekten de $\frac{1}{M} \sum_j e^{i (m - n) \theta_j}$, sonlu bir geometrik serinin gösterdiği gibi, $M$ sayısı $m - n$'yi bölüyorsa $1$, bölmüyorsa $0$'dır. $|m|, |n| < M/2$ için böyle olan $m$ yalnızca $n$'dir. Başka fonksiyonlar için kuralın bir hatası vardır. @exr:fser-dft-square, $n \le 50$ için hatayı bulur.

## Poisson çekirdeği

N5, [[poisson-kernel|Poisson çekirdeğini]] tanıttı (@def:harm-poisson-kernel). $0 \le r < 1$ için bu çekirdek şudur:
$$ P_r(\theta) = \sum_{n \in \mathbb{Z}} r^{|n|} e^{i n \theta} = \frac{1 - r^2}{1 - 2 r \cos \theta + r^2} , $$
burada son eşitlik @eq:harm-kernel gereğincedir.

::: proposition prop:fser-poisson-coefficients (Poisson çekirdeğinin katsayıları) {lean="none: Mathlib has no Poisson kernel on the circle"}
$0 \le r < 1$ ve $n \in \mathbb{Z}$ için $\hat P_r(n) = r^{|n|}$'dir. Özel olarak $P_r > 0$ ve $\frac{1}{2\pi} \int_{-\pi}^{\pi} P_r = 1$ olur.
:::

::: proof
Serinin terimleri $|r^{|m|} e^{i m \theta}| \le r^{|m|}$ koşulunu sağlar ve $\sum_m r^{|m|} = (1 + r)/(1 - r)$ sonludur. Gerçek ve sanal kısımlara uygulanan M-testi (@thm:weierstrass-m-test) gereğince seri $\theta$'ya göre düzgün yakınsar. $P_r(\theta) e^{-i n \theta}$'nın serisi de öyledir ve terim terim integral alabiliriz (@thm:uniform-limit-integral). @eq:fser-orthogonality gereğince şu elde edilir:
$$ \hat P_r(n) = \sum_{m \in \mathbb{Z}} r^{|m|} \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{i (m - n) \theta} \, d\theta = r^{|n|} . $$
$n = 0$ durumu ortalamadır. Kapalı biçimin payı $1 - r^2 > 0$, paydası $|1 - r e^{i\theta}|^2 > 0$'dır.
:::

@fig:fser-poisson içindeki resim, $r$'nin üç değeri için $P_r$'yi $P_r(0) = (1 + r)/(1 - r)$ tepesiyle gösteriyor.

::: figure fig:fser-poisson {fig=n8-fser-poisson width=0.95}
Solda: $r = 0.5$, $0.8$ ve $0.95$ için $[-\pi, \pi]$ üzerinde $P_r$ Poisson çekirdeği; $\theta = 0$ noktasındaki tepeleri $3$, $9$ ve $39$'dur. Her birinin ortalaması $1$'dir. Sağda: $|n| \le 10$ için $r^{|n|}$ katsayıları. $r$ büyüdükçe çekirdek $0$'da yoğunlaşır ve katsayılar $1$'e doğru düzleşir.
:::

## Simetriler

::: proposition prop:fser-symmetries (Öteleme, modülasyon, eşlenik alma, yansıma)
$f \in L^1(\mathbb{T})$, $a \in \mathbb{R}$ ve $k \in \mathbb{Z}$ olsun. Her $n \in \mathbb{Z}$ için:

1. $g(\theta) = f(\theta - a)$ ötelemesi için $\hat g(n) = e^{-i n a} \hat f(n)$;
2. $g(\theta) = e^{i k \theta} f(\theta)$ modülasyonu için $\hat g(n) = \hat f(n - k)$;
3. $g = \overline{f}$ eşleniği için $\hat g(n) = \overline{\hat f(-n)}$;
4. $g(\theta) = f(-\theta)$ yansıması için $\hat g(n) = \hat f(-n)$.
:::

::: proof
Madde 1 için $\theta = \varphi + a$ yazın ve @eq:fser-shift eşitliğini kullanın: $\hat g(n) = \frac{1}{2\pi} \int_{-\pi}^{\pi} f(\varphi) e^{-i n (\varphi + a)} \, d\varphi = e^{-i n a} \hat f(n)$. Madde 2 için $e^{i k \theta} e^{-i n \theta} = e^{-i (n - k) \theta}$'dır. Madde 3 için $\hat f(-n)$'nin integralinin eşleniğini alın. Madde 4 için $\theta = -\varphi$ yazın; bu, $[-\pi, \pi]$'yi kendisinin üzerine götürür.
:::

::: lean prop:fser-symmetries
:::

Demek ki bir öteleme $|\hat f(n)|$ büyüklüklerini korur ve fazları döndürür, bir modülasyon ise katsayıları $\mathbb{Z}$ boyunca kaydırır. @fig:fser-modulation içindeki resim ikisini de bir Poisson çekirdeği için gösteriyor. $f$ çift fonksiyonsa $\hat f(-n) = \hat f(n)$'dir, dolayısıyla $b_n = 0$'dır ve serisi bir kosinüs serisidir. $f$ tek fonksiyonsa $\hat f(-n) = -\hat f(n)$'dir, dolayısıyla $a_n = 0$'dır ve serisi bir sinüs serisidir. Üçgen dalga gerçek ve çift bir fonksiyondur, katsayıları gerçektir. Kare dalga ve testere dişi gerçek ve tek fonksiyonlardır, katsayıları sanaldır.

::: figure fig:fser-modulation {fig=n8-fser-modulation width=0.95}
Solda: $f = P_{0.6}$ ve onun $f(\theta - \pi/2)$ ötelemesi. Sağda: $|n| \le 8$ için katsayıların büyüklükleri. Fonksiyon ile ötelemesinin büyüklükleri aynıdır: $0.6^{|n|}$ (dolu noktalar). $e^{4 i \theta} f$ modülasyonunun büyüklükleri $0.6^{|n - 4|}$'tür (içi boş noktalar); bunlar aynı değerlerin $4$ yer sağa kaydırılmış hâlidir.
:::

::: check chk:fser-coefficients
1. $f \in L^1(\mathbb{T})$ olsun. $g(\theta) = f(\theta) \cos \theta$'nın katsayılarını $f$'ninkiler cinsinden bulun.
2. $(0, 2\pi)$ üzerinde $\theta$'ya eşit olan ve $2\pi$ periyoduyla genişletilen fonksiyonun katsayılarını bulun. A2'deki $(\pi - \theta)/2$ testere dişiyle karşılaştırın (@ex:cip-sawtooth).
3. Hesap yapmadan, $[-\pi, \pi]$ üzerindeki $\theta^2$'nin katsayılarının gerçek mi sanal mı olduğuna ve $\hat f(-n) = \hat f(n)$ olup olmadığına karar verin.
:::
