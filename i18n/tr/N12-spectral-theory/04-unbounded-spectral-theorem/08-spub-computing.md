---
title: f(A)'yı hesaplama
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/08-spub-computing.md
source_hash: "ed82f261"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:spub-laplacian gereğince doğru üzerinde $f(-\frac{d^2}{dx^2}) = \mathcal{F}^{-1} M_{f(4\pi^2 \xi^2)} \mathcal{F}$'dir. Bir bilgisayar, doğrunun yerine periyodik bir $[-\frac L2, \frac L2)$ kutusunu, dönüşümün yerine de $N$ noktalı ayrık dönüşümü koyar. $A_L$ kutu operatörünün, yani @ex:spub-periodic örneğindeki periyodik operatörün $L$ uzunluklu bir aralıktaki hâlinin kompakt rezolventi, $L^{-1/2} e^{2\pi i k x/L}$ ortonormal özvektörleri ve $4\pi^2 k^2/L^2$ özdeğerleri vardır. Demek ki $f(A_L)$, $k$-inci Fourier katsayısını, $\xi_k = k/L$ olmak üzere $f(4\pi^2 \xi_k^2)$ ile çarpar.

## Periyodik kutu

$N$, ikinin bir kuvveti olmak üzere, $u$'nun $x_j = -\frac L2 + j h$, $h = L/N$, $j = 0, \dots, N-1$ noktalarında örneklerini alın. Frekansları $k/L$, $-\frac N2 \le k < \frac N2$ olan trigonometrik bir polinom, örnekleriyle belirlenir ve hızlı Fourier dönüşümü onun katsayılarını $O(N \log N)$ işlemde kesin olarak hesaplar.

::: algorithm alg:spub-fft-calculus (Periyodik bir kutuda f(A))
1. girdi: $[0, \infty)$ üzerinde bir $f$ fonksiyonu, $L$ uzunluğu ve $j = 0, \dots, N-1$ için $u_j = u(x_j)$ örnekleri
2. $c_k = \sum_j u_j e^{-2\pi i j k/N}$'yi hızlı Fourier dönüşümüyle hesaplayın
3. $c_k$'yi $f(4\pi^2 \xi_k^2)$ ile çarpın; burada $k < \frac N2$ için $\xi_k = k/L$, değilse $\xi_k = (k - N)/L$'dir
4. $v_j = \frac1N \sum_k c_k e^{2\pi i j k/N}$ değerlerini döndürün
:::

```go file=examples/N12/functionalcalculus/functionalcalculus.go region=periodic
for k := range c {
    xi := Frequency(k, n, l)
    c[k] *= complex(f(4*math.Pi*math.Pi*xi*xi), 0) // the multiplier f(4 pi^2 xi^2)
}
```

Izgara üzerinde $e^{2\pi i j k/N} = e^{2\pi i j (k - N)/N}$ olduğundan $k \ge \frac N2$ indisi, negatif $k - N$ frekansını temsil eder. Bütün $k$ için $k/L$ kullanmak, yavaş değişen bir fonksiyonu hızlı değişen bir fonksiyon sayardı.

Kutu ile doğru birbirinden ne kadar uzaktır? $\Pi g(x) = \sum_m g(x + m L)$, $g \in \mathcal{S}(\mathbb{R})$'nin periyodikleştirmesi olsun. Terim terim integral alınırsa $\Pi g$'nin $k$-inci Fourier katsayısı $L^{-1/2} \hat g(k/L)$ olur. Demek ki $f$ sınırlı ve sürekliyse ve, ısı operatöründe olduğu gibi, $f(A) g \in \mathcal{S}(\mathbb{R})$ ise $\Pi f(A) g$ ile $f(A_L) \Pi g$'nin katsayıları aynıdır, $L^{-1/2} f(4\pi^2 k^2/L^2) \hat g(k/L)$'dir ve şu geçerlidir:
$$ f(A_L) \, \Pi g = \Pi \, f(A) g . $$ {#eq:spub-periodization}
Isı operatörü ve $u = e^{-\pi x^2}$ için bu, kutunun $\sum_m u(t, x + mL)$'yi hesapladığını söyler; burada $u(t, x) = (1 + 4\pi t)^{-1/2} e^{-\pi x^2/(1 + 4\pi t)}$ kesin çözümdür ve onun $e^{-\pi (1 + 4\pi t) \xi^2}$ dönüşümü, $\hat u$ ile @eq:spub-laplacian-calculus içindeki $e^{-4\pi^2 t \xi^2}$ çarpanının çarpımıdır. Hata en çok $x = -\frac L2$ kenarındadır; orada görüntü $u(t, \frac L2) = (1 + 4\pi t)^{-1/2} e^{-\pi L^2 / (4 (1 + 4\pi t))}$ ekler. Örnekleme, ızgaranın tutamadığı $|\xi| \ge \frac{N}{2L}$ frekanslarından gelen, $\hat u(\frac{N}{2L}) = e^{-\pi N^2/(4L^2)}$ mertebesinde ikinci bir hata ekler. $N = 512$ ve $L \le 40$ ile bu, $10^{-55}$'in altındadır. $t = 1$'de görüntü hatası $L = 10$ için yaklaşık $8 \times 10^{-4}$, $L = 20$ için yaklaşık $2 \times 10^{-11}$'dir ve $L = 40$ için geriye yalnızca yuvarlama kalır (@fig:spub-computing). Testler, $L = 40$, $N = 512$ ve $t \le 1$ için hatanın $10^{-10}$'un altında olduğunu kontrol eder.

::: figure fig:spub-computing {fig=n12-spub-computing width=0.95}
$u = e^{-\pi x^2}$ için $e^{t\Delta} u$'nun, $N = 512$ noktayla @alg:spub-fft-calculus kullanılarak hesaplandığında kesin çözüme göre hatası, $\log_{10}$ ölçeğinde. (a) $L = 10$, $20$ ve $40$ uzunluklu kutularda $0 \le t \le 1$ için ızgara üzerindeki en büyük hata; @eq:spub-periodization içindeki görüntü hatası kesikli çizilmiştir. (b) $t = 1$'de $L = 10$ uzunluklu kutu üzerindeki hata: görüntülerin girdiği kenarlardan gelir.
:::

## Izgara üzerinde spektral ölçü

Aynı dönüşüm, bir ızgara fonksiyonunun $A_L$ için spektral ölçüsünü verir. Bir faz farkıyla $\hat u(\xi_k)$'nin bir yaklaşığı olan $\hat u_k = h c_k$ ile ölçünün, ağırlıkları $|\hat u_k|^2 / L$ olan $4\pi^2 \xi_k^2$ atomları vardır. Ayrık dönüşüm için Parseval gereğince $\sum_k |c_k|^2 = N \sum_j |u_j|^2$'dir, dolayısıyla ağırlıkların toplamı $h \sum_j |u_j|^2$, yani $\lVert u \rVert^2$ için yamuk kuralıdır. $L \to \infty$ iken $\sum_k \varphi(4\pi^2 \xi_k^2) |\hat u(\xi_k)|^2 / L$ toplamları, $\int \varphi(4\pi^2 \xi^2) |\hat u(\xi)|^2 \, d\xi = \int \varphi \, d\mu_u$ için $1/L$ adımlı Riemann toplamlarıdır. $u = e^{-\pi x^2}$ için limitin yoğunluğu @eq:spub-gaussian-density içindeki yoğunluktur ve hızla azalan pürüzsüz bir fonksiyon için Riemann toplamları $1/L$'nin her kuvvetinden daha hızlı yakınsar. Testler, $k \le 4$ için $(2\pi)^{k - 1/2} \Gamma(k + \frac12)$ momentlerini $L = 40$ ve $N = 512$ ile $10^{-8}$ göreli hatayla kontrol eder.

## Bir aralıkta Dirichlet operatörü

Dirichlet koşuluyla $(0, a)$ üzerinde özfonksiyonlar, @ex:spub-dirichlet-interval ve bir ölçek değişikliği gereğince, $\sin(k\pi x/a)$'dır. $x_j = j a/m$, $j = 1, \dots, m-1$ ızgarası üzerinde, $k = 1, \dots, m-1$ olmak üzere $s_k = (\sin(\pi j k/m))_j$ vektörleri ortogonaldir. Bir $u$ ızgara fonksiyonunu $2m$ uzunluklu, tek fonksiyon olan bir diziye genişletin. $s_k$'nin tek genişlemesi $(e^{\pi i j k/m} - e^{-\pi i j k/m})/2i$'dir; bunun ayrık dönüşümü $k$ ve $2m - k$ indislerindedir. Demek ki dönüşümü $k$ ve $2m - k$'de $f((k\pi/a)^2)$ ile çarpmak, $u$'nun $s_k$ bileşenini $f$'nin $\sin(k\pi x/a)$'nın özdeğerindeki değeriyle çarpar.

::: algorithm alg:spub-sine-calculus (Dirichlet operatörü için f(A))
1. girdi: $[0, \infty)$ üzerinde bir $f$ fonksiyonu, $a$ uzunluğu ve, $m$ ikinin bir kuvveti olmak üzere, $j = 1, \dots, m-1$ için $u_j = u(j a/m)$ örnekleri
2. $v_0 = v_m = 0$ ve $1 \le j < m$ için $v_j = u_j$ ile $v_{2m - j} = -u_j$ alın
3. $v$'nin $2m$ uzunluklu $V_k$ dönüşümünü hesaplayın
4. $V_k$'yi $k \le m$ için $f((k\pi/a)^2)$ ile, $k > m$ için $f(((2m - k)\pi/a)^2)$ ile çarpın
5. ters dönüşümün $1, \dots, m-1$ numaralı elemanlarını $2m$'ye bölerek döndürün
:::

```go file=examples/N12/functionalcalculus/functionalcalculus.go region=sine
// odd extension of length 2m: v_0 = v_m = 0, v_j = u_j, v_{2m-j} = -u_j
v := make([]complex128, 2*m)
for j := 1; j < m; j++ {
    v[j] = complex(u[j-1], 0)
    v[2*m-j] = complex(-u[j-1], 0)
}
if err := FFT(v, false); err != nil {
    return nil, err
}
// V_k = -2i sum_j u_j sin(pi j k / m), and V_{2m-k} = -V_k
for k := range v {
    kk := k
    if k > m {
        kk = 2*m - k
    }
    lam := float64(kk) * math.Pi / a
    v[k] *= complex(f(lam*lam), 0)
}
if err := FFT(v, true); err != nil {
    return nil, err
}
```

Sonuç, $k < m$ olan $\sin(k\pi x/a)$'ların toplamları için kesindir ve testler bunu $(0, \pi)$ üzerindeki ısı operatörü için $10^{-13}$ yakınlıkla kontrol eder. Genel bir $u$ için, sinüs interpolantının ısı akışını hesaplar; $k = m$'den ötedeki terimler kesin çözümde de $e^{-k^2 t}$ ile sönümlenir.

::: pitfall
Kutunun kompakt rezolventi vardır, doğrununki yoktur: $A_L$ için $u$'nun spektral ölçüsü atomların bir toplamıdır, oysa doğru üzerindeki $-\frac{d^2}{dx^2}$'nin özdeğeri yoktur (@prop:spub-laplacian). Atomlar $\mu_u$'ya yalnızca sürekli fonksiyonların integrallerinde yaklaşır; $L \to \infty$ iken her ağırlık $0$'a yakınsar ve her $\lambda$ için $\mu_u(\{\lambda\}) = 0$'dır.
:::

::: check chk:spub-computing
1. $u_j = \cos(6\pi x_j/L)$, $N \ge 8$ ve $f(\lambda) = e^{-t\lambda}$ için @alg:spub-fft-calculus ne döndürür?
2. 3\. adımda $(k - N)/L$ frekansı neden ortaya çıkar ve her $k$ için $k/L$ kullanılırsa $u_j = \cos(2\pi x_j/L)$ için ne ters gider?
:::
