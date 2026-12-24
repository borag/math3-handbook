---
title: "Kesilmiş matrislerle hesaplama"
source: content/N12-spectral-theory/01-unbounded-operators/08-ubd-computing.md
source_hash: "27e4eed4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar bir operatörü bir matris üzerinden görür. $[0, 1]$ üzerindeki türev için doğal matris, bir ızgara üzerindeki fark bölümüdür ve özdeğerlerini bulmak kolaydır. Bu kısım, bunların @prop:ubd-spectrum-examples önermesindeki spektrumlar hakkında ne söylediğini ve nerede yanılttığını gösterir.

## Fark matrisleri

$N \ge 1$ ve $x_j = j / N$ olsun ve bir $u = (u_1, \dots, u_N)$ vektörü $x_1, \dots, x_N$'deki değerleri tutsun. $\alpha \in \mathbb{C}$ için $D_\alpha$ şu $N \times N$ matris olsun:
$$ (D_\alpha u)_j = N (u_j - u_{j-1}) , \qquad j = 1, \dots, N , \qquad u_0 = \alpha u_N . $$ {#eq:ubd-difference}
Bu, $u(0) = \alpha u(1)$ koşullu türevdir. $\alpha = 0$ için $A_0$ operatörü, $\alpha = 1$ için $A_{per}$'dir. $D_0$ matrisinin köşegeninde $N$, onun altında $-N$ vardır; $D_\alpha$'nın ayrıca $(1, N)$ köşesinde $-N \alpha$ elemanı vardır.

::: proposition prop:ubd-difference-eigenvalues (Fark matrislerinin özdeğerleri)
1. $D_0$'ın tek bir özdeğeri vardır, bu $N$'dir; katları farkıyla tek bir özvektörü vardır, bu $e_N$'dir. $D_0 - N$ nilpotenttir: $(D_0 - N)^N = 0 \ne (D_0 - N)^{N-1}$.
2. $\alpha \ne 0$ için $r$, $\alpha$'nın bir $N$-inci kökü ve $\omega = e^{2 \pi i / N}$ olsun. $D_\alpha$'nın özdeğerleri şunlardır:
$$ \lambda_k = N (1 - r \omega^k) , \qquad k = 0, \dots, N - 1 , $$ {#eq:ubd-difference-eigenvalues}
özvektörleri $v_j = (r \omega^k)^{-j}$'dir.
:::

::: proof
1. $S$, $S e_j = e_{j+1}$, $S e_N = 0$ kaydırması olmak üzere $D_0 - N = -N S$'dir. Demek ki $(D_0 - N)^m = (-N)^m S^m$ olur; bu, $m = N$ için $0$'dır, $m = N - 1$ için değildir. $S$'nin çekirdeğini $e_N$ gerer.
2. $q = r \omega^k$ olsun, dolayısıyla $q^N = \alpha$'dır, ve $j = 0, \dots, N$ için $v_j = q^{-j}$ olsun. O zaman $v_0 = 1 = \alpha q^{-N} = \alpha v_N$ olur, dolayısıyla $v$ sınır koşulunu sağlar ve $N (v_j - v_{j-1}) = N (1 - q) v_j$'dir. $N$ tane $q$ sayısı birbirinden farklıdır, dolayısıyla bunlar $N \times N$ matrisin $N$ tane özdeğeridir.
:::

İki madde küçük $\alpha$ için birbirine benzer görünür, ama benzemez. $D_1$ için @eq:ubd-difference-eigenvalues, $N$ merkezli, $N$ yarıçaplı çemberin noktaları olan $\lambda_k = N (1 - e^{2 \pi i k / N})$ sayılarını verir ve bir Taylor açılımı şunu verir:
$$ \lambda_k = -2 \pi i k + \frac{2 \pi^2 k^2}{N} + O\Big( \frac{k^3}{N^2} \Big) . $$ {#eq:ubd-periodic-error}
Demek ki $k$ sabit tutulduğunda özdeğerler $-2 \pi i k$'ye, $k$'nin yerine $N - k$ konduğunda da $2 \pi i k$'ye yaklaşır: bu, $A_{per}$'in $2 \pi i \mathbb{Z}$ spektrumudur. $D_0$ için biricik özdeğer $N$'dir ve sonsuza kaçar; bu, $A_0$'ın spektrumunun boş olmasıyla uyumludur.

::: algorithm alg:ubd-difference-spectrum (Fark matrisinin özdeğerleri)
1. girdi: $N$ boyutu ve $\alpha$ sayısı
2. $r = \alpha^{1/N}$ esas kök olsun; $\alpha = 0$ için $r = 0$ olsun
3. $k = 0, \dots, N - 1$ için: $\omega_k = e^{2 \pi i k / N}$ ve $\lambda_k = N (1 - r \omega_k)$ olsun
4. $\lambda_0, \dots, \lambda_{N-1}$ değerlerini döndürün
:::

```go file=examples/N12/unbounded/unbounded.go region=spectrum
r := cmplx.Pow(alpha, complex(1/float64(n), 0))
for k := 0; k < n; k++ {
    w := cmplx.Rect(1, 2*math.Pi*float64(k)/float64(n))
    eig[k] = complex(float64(n), 0) * (1 - r*w)
}
```

Testler bu formülleri matrislerle, @eq:ubd-periodic-error açılımını da $N = 64, 512$ ve $k \le 3$ için $\%1$ duyarlıkla kontrol eder. @fig:ubd-truncation içindeki resim $N = 8, 16, 32$ için iki spektrumu da gösteriyor.

::: figure fig:ubd-truncation {fig=n12-ubd-truncation width=0.9}
$N = 8, 16, 32$ için $D_1$'in (noktalar) ve $D_0$'ın (kareler) özdeğerleri. $D_1$'inkiler $N$ merkezli, $N$ yarıçaplı çember üzerindedir ve $0$'ın yakınında $2 \pi i k$ noktalarına (çarpılar) yaklaşır. $D_0$'ın $N$ özdeğeri merkezdedir; bu merkez aynı zamanda $N / 2$'ye ait çemberin bir noktasıdır.
:::

## Matrisin rezolventi

$D_0$'ın $N$ özdeğeri $A_0$ hakkında hiçbir şey söylemez. Rezolvent söyler. $D_0$'ın tersi, birlerden oluşan alt üçgen matrisin $\frac1N$ katıdır ve Volterra operatörü için bir Riemann toplamıdır, dolayısıyla $N$'den uzaktaki $z$'ler için $(z - D_0)^{-1}$, $A_0$'ın @eq:ubd-volterra-resolvent rezolventine yaklaşmalıdır. Normu en büyük tekil değerdir, yani $R^* R$'nin en büyük özdeğerinin kareköküdür ve bunu kuvvet yöntemi bulur. Her adım, $R = (z - D_0)^{-1}$ için ileriye, $R^*$ için geriye doğru olmak üzere iki üçgen sistem çözer ve $O(N)$ işlem gerektirir.

::: algorithm alg:ubd-resolvent-norm (Ayrık rezolventin normu)
1. girdi: $N$ boyutu, bir $z \ne N$ noktası ve adımların $m$ sayısı
2. $x = (1, \dots, 1)/\sqrt N$ olsun
3. $m$ kez yineleyin: $(z - D_0) y = x$'i ileriye doğru çözün; $(z - D_0)^* w = y$'yi geriye doğru çözün; $s = \lVert y \rVert$ ve $x = w / \lVert w \rVert$ olsun
4. $\lVert (z - D_0)^{-1} \rVert$'in kestirimi olan $s$'yi döndürün
:::

```go file=examples/N12/unbounded/unbounded.go region=resolvent
for it := 0; it < iters; it++ {
    y := solve(z, x)        // y = R x
    w := solveAdjoint(z, y) // w = R^* R x
    s = norm(y)             // |R x| for the unit vector x
    nw := complex(norm(w), 0)
    for j := range x {
        x[j] = w[j] / nw
    }
}
```

$z = 0$'da norm $1 / (2 N \sin \frac{\pi}{4N + 2})$'dir ve algoritma onu $10^{-9}$ hatayla döndürür. Norm, Volterra operatörünün normu olan $2/\pi$'ye yakınsar ve $N = 1024$ için $0.636931$'dir. $N = 4096$ için çıktı, @fig:ubd-resolvent içindeki sürekli rezolventin normuyla, $\operatorname{Re} z$ $-1$'den $3$'e kadar olduğunda, gerçek doğru üzerinde de dışında da $\%0.5$ duyarlıkla uyuşur.

::: pitfall
Normal olmayan matrislerin özdeğerleri kararsızdır. $D_0$'ın köşedeki elemanını $0$'dan, $\alpha = 10^{-16}$ olmak üzere, $-N \alpha$'ya değiştirin; bu $\alpha$, çift duyarlıklı bir sayının yuvarlama hatasının altındadır. @eq:ubd-difference-eigenvalues gereğince $N$ özdeğeri, $N$'ye uzaklığı $N |\alpha|^{1/N}$, yani $N = 32$ için yaklaşık $10.1$ olan $N$ tane özdeğere ayrılır, dolayısıyla sayısal bir özdeğer programı $D_0$ için böyle noktalar döndürebilir. Matrisin bir $E$ değişikliği, $R(z)$'yi en çok yaklaşık $\lVert R(z) \rVert^2 \lVert E \rVert$ kadar değiştirir ve bu, $\lVert R(z) \rVert$'nin ılımlı olduğu yerde çok küçüktür. Özdeğerlere değil, rezolvente güvenin.
:::

::: check chk:ubd-computing
1. $A_0$'ın hiç özdeğeri yokken her $N \times N$ matrisin neden bir özdeğeri olmak zorundadır?
2. $N = 4$ ve $\alpha = 1$ için @eq:ubd-difference-eigenvalues ile verilen $\lambda_k$'leri hesaplayın.
3. $\alpha = e$ için $D_\alpha$'nın özdeğerleri nerededir ve $N \to \infty$ iken neye yaklaşırlar?
:::
