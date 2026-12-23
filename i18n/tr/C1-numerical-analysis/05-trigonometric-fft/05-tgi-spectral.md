---
title: Spektral türev alma
source: content/C1-numerical-analysis/05-trigonometric-fft/05-tgi-spectral.md
source_hash: "c9183d6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uydu, bir yörüngenin $N$ eşit aralıklı anında konumunu bildirir ve biz aynı anlardaki hızını isteriz. $h = 2\pi/N$ için $(f_{j + 1} - f_{j - 1})/(2h)$ merkezi farkının hatası $h^{2}$ mertebesindedir. $e^{\sin x}$ için 64 örnekle sonuç yine de üçüncü basamakta yanlıştır. Trigonometrik interpolasyon polinomu başka bir yol önerir: interpolasyon polinomunun türevini alın ve türevi noktalarda hesaplayın.

## İnterpolasyon polinomunun türevi

$N = 2n$ çift olsun. @eq:tgi-interpolant denkleminin terim terim türevi şunu verir:
$$ p'(x) = \sum_{k = -n + 1}^{n - 1} ik \, \tilde{c}_k \, e^{ikx} - n \tilde{c}_n \sin nx . $$
Noktalarda $\sin nx_j = \sin \pi j = 0$ olur, bu yüzden en üstteki terim düşer. $p'(x_j)$ değerlerini örneklerden bu yolla hesaplamaya **spektral türev alma** (spectral differentiation) denir ve sonuç örneklerin spektral türevidir.

::: proposition prop:tgi-spectral-derivative (Spektral türev)
$N = 2n$ ve $h = 2\pi/N$ olsun. Trigonometrik interpolasyon polinomunun türevinin $w_j = p'(x_j)$ değerleri şöyledir:
$$ w_j = \sum_{k = 0}^{N - 1} d_k \, \tilde{c}_k \, \omega^{jk}, \qquad d_k = \begin{cases} ik & 0 \le k < n , \\ 0 & k = n , \\ i(k - N) & n < k < N . \end{cases} $$ {#eq:tgi-spectral-transform}
Matris biçiminde $w = D f$ olur ve $D$ şöyledir:
$$ D_{jl} = \frac{1}{2} (-1)^{j - l} \cot \frac{(j - l) h}{2} \quad (j \ne l), \qquad D_{jj} = 0 . $$ {#eq:tgi-spectral-matrix}
:::

::: proof
İlk formül yukarıdaki türevdir; $k < 0$ indisi, @prop:tgi-inverse içindeki gibi $k + N$ yerinde saklanır. Matris için $e_l$ birim vektörünün örneklerini alın. Doğrusallıkla $p = \sum_l f_l S(x - x_l)$ olur; burada $S$, $(1, 0, \dots, 0)$ örneklerinin interpolasyon polinomudur. Katsayılarının hepsi $\tilde{c}_k = 1/N$ olduğundan şunu buluruz:
$$ S(x) = \frac{1}{N} \Bigl( \sum_{k = -n + 1}^{n - 1} e^{ikx} + \cos nx \Bigr) = \frac{1}{N} \Bigl( \frac{\sin (n - \frac{1}{2}) x}{\sin \frac{x}{2}} + \cos nx \Bigr) = \frac{1}{N} \sin nx \cot \frac{x}{2} , $$
Burada orta adımda bir geometrik seri toplanır, son adımda ise $\sin (n - \frac{1}{2}) x = \sin nx \cos \frac{x}{2} - \cos nx \sin \frac{x}{2}$ kullanılır. O zaman $D_{jl} = S'(x_j - x_l)$ olur. $m \ne 0$ için $x = mh$ noktasında $\sin nx = \sin \pi m = 0$ ve $\cos nx = (-1)^{m}$ olduğundan yalnızca $\frac{d}{dx} \sin nx$ içeren terim kalır: $S'(mh) = \frac{1}{N} n (-1)^{m} \cot \frac{mh}{2} = \frac{1}{2} (-1)^{m} \cot \frac{mh}{2}$. $m = 0$ için $S$ çifttir, dolayısıyla $S'(0) = 0$ olur.
:::

::: lean prop:tgi-spectral-derivative
:::

$N = 4$ için $h = \pi/2$ olur ve @eq:tgi-spectral-matrix eşitliği $D_{0,\cdot} = (0, \frac{1}{2}, 0, -\frac{1}{2})$ satırını ve bunun döngüsel kaydırmalarını verir. Yani spektral türev $(f_{j + 1} - f_{j - 1})/2$ olur; merkezi fark ise $2h = \pi$'ye böler. Örnekleri $(0, 1, 0, -1)$ olan $\sin x$ için spektral formül $(1, 0, -1, 0)$ verir; bunlar $\cos x$'in kesin değerleridir. Merkezi fark bu değerlerin $2/\pi$ katını verir.

Matris yoğundur ve her satır bütün örnekleri kullanır. Uygulaması $N^{2}$ işlem tutar; @eq:tgi-spectral-transform denklemi ise iki FFT ve $N$ çarpıma mal olur. Go fonksiyonu dönüşümü kullanır:

```go file=examples/C1/fourier/fourier.go region=spectral-derivative
n := len(v)
F := make([]complex128, n)
for j := range v {
    F[j] = complex(v[j], 0)
}
FFT(F)
for k := 0; k < n; k++ {
    switch {
    case k < n/2:
        F[k] *= complex(0, float64(k)) // multiply c_k by ik
    case k == n/2:
        F[k] = 0 // the halved top term cos(Nx/2) has derivative 0 at the points
    default:
        F[k] *= complex(0, float64(k-n)) // index k stands for k - N
    }
}
IFFT(F)
d := make([]float64, n)
for j := range d {
    d[j] = real(F[j])
}
return d
```

## Doğruluk

@eq:tgi-alias-bound denklemini veren aynı akıl yürütme, türevin hatasını $2 \sum_{\lvert k \rvert \ge N/2} \lvert k \rvert \lvert c_k \rvert$ ile sınırlar. $f$ bir şeritte analitikse fazladan gelen $\lvert k \rvert$ çarpanı geometrik hızı değiştirmez. Paketin Go örneği, $f(x) = e^{\sin x}$ için iki yöntemin de en büyük hatasını yazdırır:

```text
N    spectral  central
8    4.3e-03   3.4e-01
16   1.8e-07   9.4e-02
32   4.7e-15   2.6e-02
64   1.2e-14   6.5e-03
```

$N$'yi iki katına çıkarmak, $h^{2}$'nin öngördüğü gibi merkezi farkın hatasını 4'e böler. Spektral hata ise her iki katına çıkarmada kabaca kendi karesine iner ve $N = 32$'de yuvarlama düzeyine ulaşır. @fig:tgi-spectral bütün aralığı gösterir ve 4. mertebeden farkı, $(-f_{j + 2} + 8 f_{j + 1} - 8 f_{j - 1} + f_{j - 2})/(12h)$, ekler.

::: figure fig:tgi-spectral {fig=c1-tgi-spectral width=0.95}
$e^{\sin x}$ türevinin $N$ noktadaki en büyük hatası, $N = 4, 6, \dots, 64$, 10'un kuvvetleri ölçeğinde. Eğriler 2. mertebeden merkezi fark (siyah), 4. mertebeden fark (kesikli, içi boş) ve spektral türevdir (vurgulu). Farklar eğimi $-2$ ve $-4$ olan doğrular boyunca düşer. Spektral hata daha hızlı düşer ve $N = 32$'de $10^{-14}$'e ulaşır.
:::

## Gürültü ve düzleştirme

@eq:tgi-spectral-transform denklemindeki $ik$ çarpanı yüksek frekansları büyütür. Örnekler $\varepsilon$ büyüklüğünde gürültü taşıyorsa türevdeki gürültü $\varepsilon N$ gibi büyür. Bir karşı örnek: $e^{\sin x}$ örneklerine $10^{-6}$ büyüklüğünde rastgele gürültü ekleyin. $N = 256$ ile spektral türevin hatası $2.3 \cdot 10^{-4}$ olur; bu, $4.1 \cdot 10^{-5}$ olan $N = 64$ durumundan daha kötüdür. Daha fazla veri daha kötü sonuç verdi.

Çare, türev almadan önce yüksek frekansları kesmektir: $\lvert k \rvert > K$ için $\tilde{c}_k = 0$ alın. $e^{\sin x}$ katsayıları $k = 16$ civarında $10^{-15}$'in altına iner ve $K = 16$ ile $N = 256$ için hata $9.8 \cdot 10^{-6}$'ya düşer. $K$ seçimi, kesmenin hatasıyla büyütülen gürültü arasında bir denge kurar.

::: pitfall pit:tgi-second-derivative
Birinci türevde $\tilde{c}_{N/2}$ katsayısı 0 ile çarpılır. İkinci türevde böyle olmamalıdır: $\frac{d^2}{dx^2} \cos nx = -n^{2} \cos nx$ ve $\cos nx_j = (-1)^{j} \ne 0$. Bu yüzden ikinci türev, bütün $k$ için $\tilde{c}_k$ katsayısını $-k^{2}$ ile çarpar; $k = n$ için çarpan $-n^{2}$'dir. Birinci türevi iki kez uygulamak başka bir matris, $D^{2}$, verir ve bu matris en üst frekansı kaybeder.
:::

::: check chk:tgi-spectral
1. @eq:tgi-spectral-transform denklemini kullanarak $N = 8$ noktada $\cos 2x$ örneklerinin spektral türevini bulun.
2. $N = 4$ için $D$'nin ikinci satırını yazın.
3. Gürültü $10^{-8}$ büyüklüğünde ve $N = 1024$ iken spektral türevdeki gürültü yaklaşık ne kadar büyüktür?
:::
