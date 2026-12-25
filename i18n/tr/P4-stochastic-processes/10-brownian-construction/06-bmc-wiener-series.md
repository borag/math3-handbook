---
title: "Wiener serisi"
source: content/P4-stochastic-processes/10-brownian-construction/06-bmc-wiener-series.md
source_hash: "c68b2547"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önce uç noktayı sabitleyin. $[0, 1]$ üzerindeki bir $B$ Brown hareketi için $\xi_0 = B_1$ değişkeni normaldir ve $B_t - t B_1$, $0$'da başlar ve $0$'da biter. Böyle bir yol, uçları sabit bir teldir ve onu $\sin(k \pi t)$ sinüsleriyle seriye açarız. Şimdi ters yönde gidiyoruz. Bağımsız normal katsayılardan başlar ve toplamın bir Brown hareketi olduğunu gösteririz.

::: theorem thm:bmc-wiener-series (Wiener serisi) {lean="none: uniform convergence of the random series needs a chaining bound, which is not in Lean yet"}
$\xi_0, \xi_1, \xi_2, \ldots$ bağımsız $N(0, 1)$ değişkenleri olsun. Hemen hemen kesin olarak
$$ B_t = \xi_0 t + \sqrt2 \sum_{k=1}^{\infty} \xi_k \, \frac{\sin(k \pi t)}{k \pi} $$ {#eq:bmc-wiener-series}
serisi $t \in [0, 1]$'e göre düzgün yakınsar. Toplamı, yakınsamanın başarısız olduğu yerde bütün $t$'ler için $B_t = 0$ alınarak, $[0, 1]$ üzerinde her yolu sürekli olan bir Brown hareketidir.
:::

@eq:bmc-wiener-series toplamına **Wiener serisi** (Wiener series) denir. Katsayılarının büyüklüğü $1/k$'dir ve $\sum 1/k = \infty$'dur. Dolayısıyla M-testi uygulanmaz ve ispat, terimlerin rastgele olmasını ve birbirini götürmesini kullanmak zorundadır.

::: lemma lem:bmc-sine-complete (Sinüsler her sürekli fonksiyonu görür) {lean="none: the proof needs that the sine system is complete, by odd extension from the Fourier basis on AddCircle, which is not in Lean yet"}
$f$, $[0, 1]$ üzerinde $f(0) = f(1) = 0$ olan sürekli bir fonksiyon olsun. Bütün $k \ge 1$ için $\int_0^1 f(t) \sin(k \pi t) \, dt = 0$ ise $f = 0$'dır.
:::

::: proof
$f$'yi, tek fonksiyon olacak biçimde $[-1, 1]$'e, sonra $2$ periyoduyla $\mathbb{R}$'ye genişletin. $f(0) = f(1) = 0$ olduğundan sonuç süreklidir. $[-1, 1]$ üzerinde varsayım gereğince her $\sin(k \pi t)$'ye, tek fonksiyon olduğu için de sabite ve her $\cos(k \pi t)$'ye ortogonaldir. Dolayısıyla periyodu $2$ olan her $p$ trigonometrik polinomu için $\int_{-1}^1 f p \, dt = 0$'dır. $\theta = \pi t$ ile @cor:sw-trigonometric gereğince, $f$'ye düzgün yakınsayan böyle gerçek $p_n$'ler vardır. Demek ki $\int_{-1}^1 f^2 \, dt = \lim_n \int_{-1}^1 f p_n \, dt = 0$'dır ve $f = 0$'dır.
:::

::: lemma lem:bmc-sine-covariance (Bir sinüs serisi olarak kovaryans)
$s, t \in [0, 1]$ için
$$ st + 2 \sum_{k=1}^\infty \frac{\sin(k \pi s) \sin(k \pi t)}{k^2 \pi^2} = \min(s, t) . $$ {#eq:bmc-sine-covariance}
:::

::: proof
$s$'yi sabitleyin ve $g(t) = \min(s, t) - st$ olsun. $g$ süreklidir, $g(0) = g(1) = 0$'dır ve eğimi $[0, s]$ üzerinde $1 - s$, $[s, 1]$ üzerinde $-s$'dir. İki parçada da kısmi integrasyon yapın. $g$'den gelen $s$'deki terimler birbirini götürür ve
$$ \int_0^1 g(t) \sin(k \pi t) \, dt = \frac{1}{k \pi} \int_0^1 g'(t) \cos(k \pi t) \, dt = \frac{(1 - s) \sin(k \pi s) + s \sin(k \pi s)}{k^2 \pi^2} = \frac{\sin(k \pi s)}{k^2 \pi^2} . $$
$h(t) = 2 \sum_k \sin(k \pi s) \sin(k \pi t) / (k \pi)^2$ serisi M-testi gereğince düzgün yakınsar, dolayısıyla $h$ süreklidir ve $h(0) = h(1) = 0$'dır. Seriyi terim terim integralleyebiliriz. $\int_0^1 \sin(j \pi t) \sin(k \pi t) \, dt$, $j = k$ için $\frac12$ ve öteki durumlarda $0$ olduğundan, $h$'nin sinüslere karşı integralleri $g$'ninkilerle aynıdır. @lem:bmc-sine-complete gereğince $g = h$'dir.
:::

::: lean lem:bmc-sine-covariance
:::

::: proof (@thm:bmc-wiener-series teoreminin ispatı)
*Adım 1: bloklar.* $2^n \le m < 2^{n+1}$ olan $m$ için şunu tanımlayın:
$$ P_{n,m}(t) = \sqrt2 \sum_{k = 2^n}^{m} \xi_k \, \frac{\sin(k \pi t)}{k \pi} , \qquad \lVert P_{n,m} \rVert = \sup_{0 \le t \le 1} \lvert P_{n,m}(t) \rvert . $$
@eq:bmc-wiener-series içindeki serinin her kısmi toplamı, tam $P_{n, 2^{n+1} - 1}$ bloklarının ve tek bir $P_{n,m}$'nin toplamıdır. Dolayısıyla hemen hemen kesin olarak şunun geçerli olduğunu göstermek yeter:
$$ \sum_{n=0}^\infty \; \max_{2^n \le m < 2^{n+1}} \lVert P_{n,m} \rVert < \infty . $$ {#eq:bmc-blocks}
O zaman kısmi toplamlar düzgün bir Cauchy dizisi oluşturur ve limit süreklidir.

*Adım 2: bir ızgara üzerinde maksimum.* $G_n = \{j 4^{-n} : 0 \le j \le 4^n\}$ olsun. $P_{n,m}(t)$ değişkeni normaldir, ortalaması $0$ ve varyansı şudur:
$$ 2 \sum_{k=2^n}^m \frac{\sin^2(k \pi t)}{k^2 \pi^2} \le 2 \cdot 2^n \cdot \frac{1}{4^n \pi^2} \le \frac{2^{-n}}{4} . $$
Dolayısıyla standart normal bir $Z$ ve $\sigma \le 2^{-n/2}/2$ ile $P_{n,m}(t) = \sigma Z$'dir. $x \ge 1$ için Gauss kuyruk sınırı (@prop:brown-gaussian-tail) $\mathbb{P}(\lvert Z \rvert \ge x) \le e^{-x^2/2}$ verir. $2^{-n/4}$ düzeyiyle $x \ge 2 \cdot 2^{n/4}$'tür, dolayısıyla $\mathbb{P}(\lvert P_{n,m}(t) \rvert \ge 2^{-n/4}) \le e^{-2 \cdot 2^{n/2}}$'dir. $m$'nin $2^n$ değeri ve $4^n + 1$ ızgara noktası vardır, dolayısıyla
$$ \mathbb{P}\Big( \max_m \max_{t \in G_n} \lvert P_{n,m}(t) \rvert \ge 2^{-n/4} \Big) \le 2^n (4^n + 1) \, e^{-2 \cdot 2^{n/2}} . $$ {#eq:bmc-block-tail}
Bu sayıların toplamı sonludur. Birinci Borel-Cantelli lemması (@thm:borel-cantelli-first) gereğince hemen hemen kesin olarak, @eq:bmc-block-tail içindeki maksimum bütün büyük $n$'ler için $2^{-n/4}$'ün altındadır.

*Adım 3: ızgara noktalarının arasında.* $P_{n,m}$'nin türevi $\sqrt2 \sum_k \xi_k \cos(k \pi t)$'dir. Dolayısıyla bütün $m$ ve $t$ için $\lvert P_{n,m}' \rvert \le R_n = \sqrt2 \sum_{k = 2^n}^{2^{n+1} - 1} \lvert \xi_k \rvert$'dir. Her $t$'nin en çok $4^{-n}$ uzağında bir ızgara noktası vardır, demek ki
$$ \max_m \lVert P_{n,m} \rVert \le \max_m \max_{t \in G_n} \lvert P_{n,m}(t) \rvert + 4^{-n} R_n . $$
$\mathbb{E} \lvert \xi_k \rvert \le 1$ olduğundan $\mathbb{E}[4^{-n} R_n] \le \sqrt2 \cdot 2^{-n}$'dir. Dolayısıyla $\sum_n 4^{-n} R_n$'nin ortalaması sonludur ve kendisi hemen hemen kesin olarak sonludur. Adım 2 ile birlikte bu, @eq:bmc-blocks ifadesini ispatlar.

*Adım 4: dağılım.* Serinin $S_n$ kısmi toplamlarının düzgün yakınsadığı küme bir olaydır, çünkü sürekli bir fonksiyonun $t$ üzerinden supremumu, rasyonel $t$'ler üzerinden bir supremumdur. Dolayısıyla $B_t$ bir rastgele değişkendir. $t_1, \ldots, t_l \in [0, 1]$ ve $a_1, \ldots, a_l \in \mathbb{R}$ olsun. $\sum_i a_i S_n(t_i)$ değişkeni, ortalaması $0$ olmak üzere, normal ya da sabittir ve varyansı @lem:bmc-sine-covariance gereğince $v = \sum_{i,j} a_i a_j \min(t_i, t_j)$'ye yakınsar. Dolayısıyla karakteristik fonksiyonu $u$'da $e^{-v u^2/2}$'ye yakınsar. Değişkenin kendisi hemen hemen kesin olarak $\sum_i a_i B_{t_i}$'ye yakınsar, bu yüzden bunun dağılımı $N(0, v)$'dir. @prop:lind-gaussian-linear gereğince $(B_{t_1}, \ldots, B_{t_l})$ vektörü bir Gauss vektörüdür ve kovaryansı $\min(t_i, t_j)$'dir.
:::

İspat, Brown hareketinin varlığı üzerine hiçbir teorem kullanmadı. Dolayısıyla bu, $[0, 1]$ üzerinde üçüncü bir inşadır. Birbiri ardına konan bağımsız kopyalar, P3'teki gibi, $[0, \infty)$ üzerindeki hareketi verir.

Adım 2, bloklar için bir maksimal eşitsizliktir. Bir bloğun varyansı $2^{-n}$ mertebesindedir ve Gauss kuyruğu, bütün ızgara noktalarının ve bütün kısmi toplamların bedelini birden ödeyecek kadar küçüktür. @fig:bmc-wiener-series içindeki resim üç kısmi toplam gösterir.

::: figure fig:bmc-wiener-series {fig=p4-bmc-wiener-series width=1.0 panels=3}
Simüle edilmiş tek bir $\xi_0, \xi_1, \ldots$ dizisi için, numpy tohumu $6$ ile, Wiener serisinin (a) $k = 4$, (b) $k = 16$ ve (c) $k = 256$'ya kadarki sinüslerle kısmi toplamları. (a) ve (b)'deki gri yol, (c)'nin toplamıdır. İlk terimler büyük biçimi belirler, sonrakiler ayrıntı ekler.
:::

::: algorithm alg:bmc-wiener (Hızlı bir sinüs dönüşümüyle kısmi toplamlar) {lean="none: this library has not stated the discrete Fourier transform of the algorithm yet"}
$j/m$ anlarındaki toplamlar, $\sin(k \pi j / m) = \operatorname{Im} e^{2 \pi i j k / (2m)}$ olduğundan, uzunluğu $2m$ olan tek bir ayrık Fourier dönüşümünün sanal kısımlarıdır. $k \ge 2m$ olan bir terim için $k - 2m$ kullanın, çünkü iki sinüs bütün bu anlarda uyuşur. Dolayısıyla $m$ anda $n$ terim, $n m$ değil, $n + m \log m$ mertebesinde işlem alır. Paketin `fourier` fonksiyonu bilinen özyinelemeli dönüşümdür.

```go file=examples/P4/brownian/brownian.go region=wiener
// WienerPath returns the partial sum of Wiener's series with the coefficients
// xi[0], ..., xi[n] at the times t = j/m, where n = len(xi)-1 and m is a power
// of 2. At these times the sines of k and k + 2m agree, so one Fourier
// transform of length 2m gives all the sums.
func WienerPath(xi []float64, m int) []float64 {
    a := make([]complex128, 2*m)
    for k := 1; k < len(xi); k++ {
        a[k%(2*m)] += complex(math.Sqrt2*xi[k]/(float64(k)*math.Pi), 0)
    }
    a = fourier(a)
    b := make([]float64, m+1)
    for j := range b {
        b[j] = xi[0]*float64(j)/float64(m) + imag(a[j])
    }
    return b
}
```
:::

::: example ex:bmc-half-variance (Hâlâ eksik olan varyans)
$n$ sinüslü kısmi toplamın $t$ anındaki varyansı $t^2 + 2 \sum_{k \le n} \sin^2(k \pi t)/(k \pi)^2$'dir. $t = \frac12$'de yalnızca tek sayı olan $k$'ler hesaba girer ve varyans $\frac14 + 2 \sum_{k \le n, \, k \text{ tek sayı}} \frac{1}{k^2 \pi^2}$'dir. Limit $\operatorname{Var} B_{1/2} = \frac12$'dir. $n = 1$, $4$, $16$ ve $256$ için değerler $0.4526$, $0.4752$, $0.4937$ ve $0.4996$'dır. Büyük $n$ için eksik kısım yaklaşık $1 / (n \pi^2)$'dir. $3$ tohumuyla, $16$ sinüslü $10^5$ yol üzerinde program $0.4961$ bulur.
:::

Katsayılar yoldan okunabilir. $B$ verilmişse $\xi_0 = B_1$ ve $\xi_k = \sqrt2 \, k \pi \int_0^1 (B_t - t B_1) \sin(k \pi t) \, dt$'dir ve @exr:bmc-coefficients bunların bağımsız $N(0, 1)$ değişkenleri olduğunu gösterir. Dolayısıyla $[0, 1]$ üzerindeki her Brown hareketi hemen hemen kesin olarak kendi Wiener serisinin toplamıdır. Bu cildin Bölüm 9'u, sinüsleri, Brown köprüsünün $\min(s, t) - st$ kovaryansının özfonksiyonları olarak bulur.

@fig:bmc-three-constructions içindeki resim üç inşayı karşılaştırır. Her birinde sonlu bir aşama, sonlu sayıda normal değişkenli rastgele bir eğridir.

::: figure fig:bmc-three-constructions {fig=p4-bmc-three-constructions width=1.0 panels=3}
Üç inşa, her biri kaba ve ince birer aşamada, numpy'nin $11$, $12$ ve $13$ tohumlarıyla. (a) $3$ ve $12$ düzeylerinde Lévy'nin orta noktaları. (b) Bir yolun $3$ ve $12$ düzeylerinin dyadik anlarındaki değerleri; Kısım 10.4 bunları bütün anlara genişletir. (c) $8$ ve $4096$ sinüsle Wiener serisi.
:::

Program üç inşayı, $1$ tohumuyla, her biri için $10^5$ yol üzerinde test eder. $\frac1{16}$ süresi boyunca adımın karesinin ortalaması, $\frac1{16}$'ya bölündüğünde, ızgara yürüyüşü için $0.9998$, Lévy'nin orta noktaları için $1.0002$ ve $1023$ sinüslü seri için $0.9963$'tür. Son değer biraz düşüktür, çünkü $k = 1023$'ten sonraki sinüsler eksiktir.

::: check chk:bmc-wiener-series
1. M-testi @thm:bmc-wiener-series içindeki düzgün yakınsaklığı neden ispatlamaz?
2. $n$ sinüslü kısmi toplamın $t = 1$'deki varyansını yazın. Onu hangi terim verir?
3. @eq:bmc-sine-covariance içinde $s = t = \frac12$ koyun. Tek sayılar üzerinden hangi toplamı elde edersiniz?
:::
