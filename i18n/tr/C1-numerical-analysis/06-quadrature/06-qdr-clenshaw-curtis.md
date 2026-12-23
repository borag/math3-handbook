---
title: Clenshaw-Curtis kuadratürü
source: content/C1-numerical-analysis/06-quadrature/06-qdr-clenshaw-curtis.md
source_hash: "de7d38ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss kuralları en yüksek dereceye sahiptir ama düğümlerinin hesaplanması gerekir ve $n$ düğümlü kural ile $2n$ düğümlü kural hiçbir değeri paylaşmaz. Bölüm 4, $x_j = \cos(j\pi/n)$ Chebyshev noktalarındaki interpolasyonun en iyi yaklaşıma yakın olduğunu gösterdi. Bölüm 5 ise interpolasyon polinomunun Chebyshev katsayılarını tek bir FFT ile hesapladı. Bu polinomun integralini almak, açık düğümleri, pozitif ağırlıkları ve hızlı bir algoritması olan bir kural verir. Çoğu integrandda bu kural yaklaşık olarak Gauss kuralı kadar doğrudur.

## Kural

Her Chebyshev polinomunun basit bir integrali vardır. $x = \cos \theta$ ile
$$ \int_{-1}^{1} T_k(x) \, dx = \int_0^{\pi} \cos k\theta \, \sin \theta \, d\theta = \begin{cases} \dfrac{2}{1 - k^{2}} , & k \text{ çift} , \\ 0 , & k \text{ tek} , \end{cases} $$ {#eq:qdr-chebyshev-moments}
çünkü $2 \cos k\theta \sin \theta = \sin(k + 1)\theta - \sin(k - 1)\theta$ ve $m \ne 0$ için $\int_0^{\pi} \sin m\theta \, d\theta = (1 - (-1)^{m})/m$ olur. $k = 1$ durumu doğrudan görülür.

::: definition def:qdr-clenshaw-curtis (Clenshaw-Curtis kuralı)
$n \ge 1$ olsun ve $p_n = \sum_{k = 0}^{n} c_k T_k$, $f$ fonksiyonunun @def:itp-chebyshev-points içindeki $n + 1$ tane $x_j = \cos(j\pi/n)$ Chebyshev noktasındaki interpolasyon polinomu olsun. Clenshaw-Curtis kuralı şudur:
$$ Q^{\mathrm{CC}}_{n}(f) = \int_{-1}^{1} p_n(x) \, dx = \sum_{\substack{k = 0 \\ k \text{ çift}}}^{n} \frac{2 \, c_k}{1 - k^{2}} . $$
Bu kurallarla, başka aralıklarda ise doğrusal bir değişken değiştirmesinden sonra integral almaya **Clenshaw-Curtis kuadratürü** (Clenshaw-Curtis quadrature) denir.
:::

::: lean def:qdr-clenshaw-curtis
:::

$c_k$ katsayıları, @prop:tgi-chebyshev-dct gereğince, uzunluğu $2n$ olan tek bir FFT ile bulunur. Böylece kural, $f$'nin $n + 1$ değerinin dışında $O(n \log n)$ işleme mal olur. Go fonksiyonu `ClenshawCurtis`, Bölüm 5'teki `ChebCoeffsFFT` fonksiyonunu çağırır ve çift terimleri toplar. Kural $n + 1$ düğümlü, interpolasyona dayalı bir kuraldır, bu yüzden kesinlik derecesi en az $n$'dir. Çift $n$ için simetri nedeniyle $n + 1$'dir.

## Ağırlıklar

Ağırlıklar, @eq:bap-coeff-sum tanımda yerine konarak bulunur.

::: proposition prop:qdr-clenshaw-curtis-weights (Clenshaw-Curtis ağırlıkları) {lean="none: the proof is long: sums of cosines from the Chebyshev series of the interpolant"}
$n$ çift olsun. Clenshaw-Curtis kuralı $\sum_{j = 0}^{n} w_j f(x_j)$ biçimindedir ve ağırlıkları şunlardır:
$$ w_j = \frac{\gamma_j}{n} \Bigl( 1 - \sum_{k = 1}^{n/2} \frac{b_k}{4k^{2} - 1} \cos \frac{2kj\pi}{n} \Bigr) , $$ {#eq:qdr-cc-weights}
Burada $\gamma_0 = \gamma_n = 1$ ve diğer $j$ için $\gamma_j = 2$'dir. Ayrıca $k < n/2$ için $b_k = 2$ ve $b_{n/2} = 1$'dir. Bütün ağırlıklar pozitiftir.
:::

::: proof
@eq:bap-coeff-sum gereğince $c_k = \frac{2}{n} \sum''_{j} f(x_j) \cos(jk\pi/n)$ olur. Burada çift üs işareti $j = 0$ ve $j = n$ terimlerini yarıya böler, $c_0$ ve $c_n$ ise bir kez daha yarıya bölünür. Bunu tanımda yerine koyun ve $f(x_j)$'nin katsayısını toplayın. $k = 0$ terimi $\frac{2}{n} \cdot \frac{1}{2} \cdot 2 = \frac{2}{n}$ verir. $0 < 2m < n$ olan çift $k = 2m$ terimi $\frac{2}{n} \cos(2mj\pi/n) \cdot \frac{2}{1 - 4m^{2}}$ verir, $k = n$ terimi bunun yarısını verir. $\frac{2}{n}$ ile $j = 0$ ve $j = n$ için $\frac{1}{2}$ çarpanını dışarı almak @eq:qdr-cc-weights eşitliğini verir. Pozitiflik için, $\frac{1}{4k^{2} - 1} = \frac{1}{2} \bigl( \frac{1}{2k - 1} - \frac{1}{2k + 1} \bigr)$ olduğundan teleskopik toplamla $\sum_{k \ge 1} \frac{2}{4k^{2} - 1} = 1$ bulunur. $b_{n/2} = 1 < 2$ olduğundan $\sum_{k} b_k/(4k^{2} - 1)$ toplamı 1'den küçüktür, dolayısıyla parantez her $j$ için pozitiftir.
:::

$n = 4$ için ağırlıklar $\frac{1}{15}, \frac{8}{15}, \frac{4}{5}, \frac{8}{15}, \frac{1}{15}$'tir. Bir kosinüs dönüşümü bütün ağırlıkları $O(n \log n)$ işlemle hesaplar.

```go file=examples/C1/quad/quad.go region=clenshaw-curtis
w := make([]float64, n+1)
for j := 0; j <= n; j++ {
    s := 1.0 // the term k = 0
    for k := 1; k <= n/2; k++ {
        b := 2.0
        if 2*k == n {
            b = 1 // the last term is halved
        }
        s -= b / float64(4*k*k-1) * math.Cos(float64(2*k*j)*math.Pi/float64(n))
    }
    w[j] = 2 * s / float64(n)
}
w[0] /= 2
w[n] /= 2
return w
```

Go testi, ağırlıkların pozitif olduğunu ve toplamlarının 2 olduğunu kontrol eder. $n$ için Chebyshev noktaları $2n$ için olanların arasındadır. Bu yüzden $n$ iki katına çıkarıldığında bütün eski değerler yeniden kullanılır ve bu, bedavaya bir hata kestirimi verir.

## Gauss ve Clenshaw-Curtis karşılaştırması

$f$'nin $N$ değeriyle Gauss kuralının derecesi $2N - 1$, Clenshaw-Curtis kuralının derecesi yaklaşık $N$'dir. Gauss'un yarı sayıda değere ihtiyaç duyması beklenir. @fig:qdr-gauss-vs-cc üç fonksiyon için karşılaştırmayı gösterir.

::: figure fig:qdr-gauss-vs-cc {fig=c1-qdr-gauss-vs-cc width=0.95}
$[-1, 1]$ üzerinde Gauss-Legendre (siyah noktalar) ve Clenshaw-Curtis (vurgulu daireler) hataları, $f$'nin değer sayısı $N = 3, 5, \dots, 65$ için. (a) $f = e^{x}$: Gauss yuvarlama düzeyine $N = 7$'de, Clenshaw-Curtis $N = 13$'te ulaşır. (b) $f = 1/(1 + 16x^{2})$: iki hata yaklaşık $10^{-10}$'a kadar birbirine yakındır, $N = 65$'te $1.3 \cdot 10^{-14}$ ve $9.5 \cdot 10^{-13}$'tür. (c) $f = \lvert x \rvert^{3}$: iki hata da $N^{-4}$ gibi azalır, $N = 65$'te $8.8 \cdot 10^{-8}$ ve $9.7 \cdot 10^{-8}$'dir.
:::

2 çarpanı yalnızca tam fonksiyon $e^{x}$ için görülür. Go örneği ikinci fonksiyon için karşılaştırmayı yazdırır; $n$ Gauss düğümü ve $n + 1$ Chebyshev noktası kullanılır:

```text
4   1.5e-01  2.6e-01
8   2.3e-02  3.1e-02
16  4.4e-04  5.8e-04
32  1.6e-07  2.3e-07
```

Trefethen bunu açıkladı [@trefethen2008]. Clenshaw-Curtis yalnızca $n + 1$ dereceye kadar kesindir ama $n < k < 2n$ için $T_k$'yi neredeyse doğru integre eder. $x_j$ noktalarında $T_k$, $T_{2n - k}$ ile aynı değerleri alır. Bu, Bölüm 5'teki gibi örtüşmedir. Bu yüzden kural, $2/(1 - k^{2})$ yerine $\int T_{2n - k} = 2/(1 - (2n - k)^{2})$ değerini verir. İki sayı ancak $k$, $2n$'ye yakın olduğunda belirgin biçimde farklıdır ve orada pürüzsüz bir fonksiyonda $T_k$'nin katsayısı zaten Gauss'un hatası kadar küçüktür. Böylece kuralın $f = \sum a_k T_k$ üzerindeki hatası, küçük çarpanlarla birlikte kabaca $\sum_{k > n} \lvert a_k \rvert$ kadardır. $E_\rho$ içinde analitik bir fonksiyon için katsayılar $\rho^{-k}$ gibi azalır ve Clenshaw-Curtis hatası $O(\rho^{-n})$'dir, Gauss için ise $O(\rho^{-2n})$'dir. Trefethen ayrıca Clenshaw-Curtis hatasının önce yaklaşık Gauss hızı olan $\rho^{-2n}$ ile azaldığını ve ancak hata zaten küçükken daha yavaş hıza geçtiğini gösterdi. (b) resminde bu geçiş $10^{-10}$ civarında olur. Sınırlı değişimli $k$ türevi olan bir fonksiyon için iki hata da benzer sabitlerle $O(n^{-k})$'dir [@trefethen2008].

Bir karşı örnek: Chebyshev noktaları yerine eşit aralıklı düğümlü Clenshaw-Curtis kuralları, negatif ağırlıklı Newton-Cotes kuralları olurdu. @prop:qdr-clenshaw-curtis-weights içindeki pozitiflik, noktaların $\pm 1$ yakınında yoğunlaşmasına bağlıdır.

::: pitfall pit:qdr-count-values
Kuralları aynı $n$ ile değil, $f$'nin aynı sayıda değeriyle karşılaştırın. Go fonksiyonu `ClenshawCurtis(f, n)` $n + 1$ değer kullanır, `Gauss(f, a, b, n)` ise $n$ değer kullanır. Pahalı integrandlarda maliyet, değer sayısıdır. $n$ iki katına çıkarken değerlerin yeniden kullanılması da Clenshaw-Curtis lehine sayılır.
:::

::: check chk:qdr-clenshaw-curtis
1. @eq:qdr-cc-weights ile, $n = 2$ için Clenshaw-Curtis kuralının Simpson kuralı olduğunu gösterin.
2. $n = 4$ için ağırlıkların toplamının 2 olduğunu kontrol edin.
3. @fig:qdr-gauss-vs-cc içindeki üç fonksiyondan hangisi için Gauss'u tercih edersiniz ve neden?
:::
