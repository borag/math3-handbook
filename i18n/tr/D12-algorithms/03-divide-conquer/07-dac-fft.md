---
title: Hızlı Fourier dönüşümü
source: content/D12-algorithms/03-divide-conquer/07-dac-fft.md
source_hash: "f49ed264"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, derecesi $n$'den küçük bir polinomun $n$. dereceden birim köklerdeki değerini $O(n \log n)$ işlemde hesaplar ve bu değerlerden aynı sınırla interpolasyon yapar. Burada $n$, 2'nin bir kuvvetidir ve vektörler, bir polinomun katsayıları gibi 0'dan başlayarak numaralanır. İşlemler karmaşık sayılarda toplama ve çarpmadır ve her biri bir adımdır.

## Dönüşüm

$\omega = e^{2\pi i/n}$ olsun. Bu sayı ilkel bir $n$. dereceden birim köktür (@def:uni-primitive) ve $\omega^0, \omega^1, \dots, \omega^{n-1}$ kuvvetleri birbirinden farklı $n$ tane $n$. dereceden birim köktür (@thm:uni-roots-of-unity).

::: definition def:dac-transform (Birim köklerde dönüşüm)
$a = (a_0, \dots, a_{n-1})$ karmaşık sayılardan oluşan bir vektör ve $\omega = e^{2\pi i/n}$ olsun. $a$'nın dönüşümü, şu eşitlikle tanımlanan $y = (y_0, \dots, y_{n-1})$ vektörüdür:
$$
y_k = \sum_{j=0}^{n-1} a_j \omega^{jk} = A(\omega^k) , \qquad 0 \le k < n ,
$$
Burada $A(x) = \sum_j a_j x^j$. Buna $a$'nın ayrık Fourier dönüşümü de denir.
:::

::: lean def:dac-transform
:::

Horner algoritmasıyla dönüşüm $\Theta(n^2)$ işlem alır. Birim kökler, sonraki lemma sayesinde her düzeyde @sec:dac-point-value içindeki bölmeyi yapmamıza izin verir. @fig:dac-roots-of-unity bunu $n = 8$ için gösteriyor.

::: lemma lem:dac-halving (Yarılama lemması)
$n$ çift sayı ve $\omega$ ilkel bir $n$. dereceden birim kök olsun. O zaman $\omega^{n/2} = -1$ olur ve $\omega^2$ ilkel bir $(n/2)$. dereceden birim köktür. Yani $n$ tane $\omega^k$ kuvvetinin kareleri, $\omega^2$'nin $n/2$ tane kuvvetidir ve $\omega^k$ ile $\omega^{k + n/2} = -\omega^k$ aynı kareye sahiptir.
:::

::: proof
$z = \omega^{n/2}$ sayısı için $z^2 = \omega^n = 1$ olduğundan $z = \pm 1$ olur. $\omega$ ilkel ve $0 < n/2 < n$ olduğundan $z \ne 1$ olur. Yani $z = -1$. Sonra, $(\omega^2)^j = 1$ eşitliği ancak ve ancak $n$, $2j$'yi bölüyorsa, yani $n/2$, $j$'yi bölüyorsa sağlanır. Yani $\omega^2$ ilkel bir $(n/2)$. dereceden birim köktür.
:::

::: lean lem:dac-halving
:::

::: figure fig:dac-roots-of-unity {fig=d12-dac-roots-of-unity width=0.8}
Solda: $\omega = e^{2\pi i/8}$ için sekizinci dereceden birim kökler $\omega^k$. Karşıt kökler $\omega^1$ ve $\omega^5 = -\omega^1$ kesikli bir çizgiyle birleştirilmiştir. Sağda: bunların kareleri dördüncü dereceden birim kökler $1, \omega^2, \omega^4, \omega^6$'dır ve her dördüncü dereceden kök, iki karşıt sekizinci dereceden kökün karesidir.
:::

## Algoritma

$A(x) = A_e(x^2) + x A_o(x^2)$ biçiminde bölün. Burada $A_e$'nin katsayıları $a_0, a_2, \dots, a_{n-2}$ ve $A_o$'nun katsayıları $a_1, a_3, \dots, a_{n-1}$'dir. $0 \le k < n/2$ için $e_k = A_e(\omega^{2k})$ ve $d_k = A_o(\omega^{2k})$ olsun. Bunlar, iki yarının $\omega^2$ kökü ile alınan $n/2$ uzunluklu dönüşümleridir. @lem:dac-halving gereğince, $0 \le k < n/2$ için
$$
y_k = e_k + \omega^k d_k , \qquad y_{k + n/2} = e_k - \omega^k d_k .
$$

::: algorithm alg:dac-fft (Hızlı Fourier dönüşümü)
1. $n$ 2'nin bir kuvveti olmak üzere $a_0, \dots, a_{n-1}$ ve ilkel bir $n$. dereceden birim kök $\omega$ verilsin
2. $n = 1$ ise $(a_0)$ değerini döndürün
3. bir çağrıyla, $e$, $(a_0, a_2, \dots, a_{n-2})$ vektörünün $\omega^2$ kökü ile dönüşümü olsun
4. bir çağrıyla, $d$, $(a_1, a_3, \dots, a_{n-1})$ vektörünün $\omega^2$ kökü ile dönüşümü olsun
5. $k = 0$ değerinden $n/2 - 1$ değerine kadar her $k$ için
6. | $t = \omega^k d_k$, $y_k = e_k + t$ ve $y_{k+n/2} = e_k - t$ olsun
7. $(y_0, \dots, y_{n-1})$ değerini döndürün
:::

Go dilindeki `FFT` fonksiyonu bir $s$ işareti alır ve $e^{2\pi i s/n}$ kökünü kullanır. Böylece $s = 1$ dönüşümü, $s = -1$ ise $\omega^{-1}$ ile dönüşümü verir:

```go file=examples/D12/divide/fft.go region=fft
func FFT(a []complex128, s float64) []complex128 {
    n := len(a)
    if n == 1 {
        return []complex128{a[0]}
    }
    h := n / 2
    even, odd := make([]complex128, h), make([]complex128, h)
    for j := range h {
        even[j], odd[j] = a[2*j], a[2*j+1]
    }
    ye, yo := FFT(even, s), FFT(odd, s)
    y := make([]complex128, n)
    for k := range h {
        t := cmplx.Rect(1, s*2*math.Pi*float64(k)/float64(n)) * yo[k]
        y[k], y[k+h] = ye[k]+t, ye[k]-t
    }
    return y
}
```

@alg:dac-fft algoritmasına ya da aynı bölmelerle aynı değerleri hesaplayan bir algoritmaya **hızlı Fourier dönüşümü** (fast Fourier transform) denir.

::: theorem thm:dac-fft (FFT)
$n = 2^k$ için @alg:dac-fft, $a$'nın dönüşümünü $\omega$'nın kuvvetleriyle $\frac{n}{2} \log_2 n$ çarpma ve $n \log_2 n$ toplama ve çıkarma ile hesaplar. Yani $O(n \log n)$ işlem alır.
:::

::: proof
Doğruluk, yukarıdaki iki formülden $k$ üzerinde tümevarımla çıkar. Yarılar, $\omega^2$ kökü ile alınan dönüşümlerdir ve @lem:dac-halving gereğince $\omega^2$ ilkel bir $(n/2)$. dereceden birim köktür. $M(n)$ ve $S(n)$ çarpma ve toplama sayısını göstersin. O zaman $M(1) = S(1) = 0$, $M(n) = 2M(n/2) + n/2$ ve $S(n) = 2S(n/2) + n$ olur. Özyineleme ağacının her düzeyi $n/2$ çarpma ve $n$ toplama yapar ve $k = \log_2 n$ düzey vardır. Yani $M(n) = \frac{n}{2} \log_2 n$ ve $S(n) = n \log_2 n$.
:::

::: lean thm:dac-fft
:::

## Özyinelemesiz

Özyineleme ağacının yaprakları girdileri yeni bir sırayla tutar. $n = 8$ için ilk bölme $a_0, a_2, a_4, a_6$'yı sola koyar, ikinci bölme $a_0, a_4$'ü $a_2, a_6$'dan önce koyar. Yapraklar $a_0, a_4, a_2, a_6, a_1, a_5, a_3, a_7$ sırasını tutar. $a_j$ girdisi, 3 ikili basamağı $j$'nin basamaklarının ters sırası olan yere gider: $a_1 = a_{001}$, $100 = 4$ numaralı yere gider. Bir program diziyi bu bit-ters sıraya permüte edebilir, sonra $2, 4, \dots, n$ uzunluklu blokları yapraklardan yukarıya doğru yerinde birleştirebilir. 6. satırın iki girdi üzerinde yaptığı adıma kelebek denir. Adını @fig:dac-butterfly içindeki çiziminin biçiminden alır. Go paketindeki `FFTIter` fonksiyonu bunu yapar ve aşağıdaki @alg:dac-ntt aynı döngülere sahiptir.

::: figure fig:dac-butterfly {fig=d12-dac-butterfly width=0.95}
$n = 8$ için FFT'nin kelebek ağı. Girdiler bit-ters sırayla girer ve üç aşama 2, 4 ve 8 uzunluklu blokları birleştirir. Her kelebek alt girdisini, üzerinde yazılı olan $\omega_m = e^{2\pi i/m}$'nin $\omega_m^k$ kuvvetiyle çarpar ve toplamı ile farkı çıktı olarak verir. $y_0, \dots, y_7$ çıktıları doğal sırayla çıkar.
:::

## Ters dönüşüm

::: proposition prop:dac-inverse-transform (Ters dönüşüm)
$y$, $a$'nın $\omega$ kökü ile dönüşümü olsun. O zaman
$$
a_j = \frac{1}{n} \sum_{k=0}^{n-1} y_k \omega^{-jk} , \qquad 0 \le j < n .
$$
Yani $a$, $y$'nin $\omega^{-1}$ kökü ile dönüşümünün $\frac{1}{n}$ katıdır. $\omega^{-1}$ de ilkel bir $n$. dereceden birim köktür.
:::

::: proof
$y_k$'nın tanımını toplamda yerine koyun:
$$
\sum_{k=0}^{n-1} y_k \omega^{-jk} = \sum_{l=0}^{n-1} a_l \sum_{k=0}^{n-1} \omega^{(l-j)k} .
$$
İç toplam, $n$ sayısı $l - j$'yi bölüyorsa $n$, bölmüyorsa 0'dır (@prop:uni-power-sums). $0 \le j, l < n$ için $n$ yalnızca $l = j$ iken $l - j$'yi böler. Yani toplam $n a_j$'dir.
:::

::: lean prop:dac-inverse-transform
:::

Ters dönüşüm de bir dönüşümdür, bu yüzden FFT onu $O(n \log n)$ işlemde hesaplar.

::: theorem thm:dac-convolution (FFT ile çarpımlar)
$A$ ve $B$, derecesi $n$'den küçük polinomlar olsun ve $N$, $N \ge 2n - 1$ koşulunu sağlayan 2'nin en küçük kuvveti olsun. $a$ ve $b$ vektörlerini sıfırlarla $N$ uzunluğuna tamamlayın ve $\hat a$ ile $\hat b$ bunların $N$ uzunluklu dönüşümleri olsun. O zaman $C = AB$'nin katsayıları, $(\hat a_k \hat b_k)_{k<N}$ vektörünün $\omega^{-1}$ kökü ile dönüşümünün $\frac{1}{N}$ katıdır. Bunlar $O(n \log n)$ işlem alır.
:::

::: proof
$\hat a$ vektörü $A(\omega^k)$ değerlerini, $\hat b$ vektörü $B(\omega^k)$ değerlerini ve çarpımları $0 \le k < N$ için $C(\omega^k)$ değerlerini tutar. $C$'nin derecesi en çok $2n - 2 < N$ olduğundan bu değerler, $N$ uzunluğuna tamamlanmış $C$ katsayılarının dönüşümüdür. @prop:dac-inverse-transform katsayıları geri verir. Üç dönüşüm $O(N \log N)$ işlem, çarpımlar $N$ işlem alır ve $N < 4n$.
:::

::: lean thm:dac-convolution
:::

Go paketindeki `PolyMulFFT` fonksiyonu, `FFTIter` ile teoremi izler. Her biri $10^6$ elemanlı iki vektör, evrişim formülüyle yaklaşık $10^{12}$ çarpım ister. $N = 2^{21}$ ile üç dönüşüm yaklaşık $2 \cdot 10^8$ işlem ister.

## Bir asal modülünde kesin çarpımlar

`cmplx.Rect` değerlerinde ve çarpımlarda yuvarlama hataları vardır. Go paketinin testi, tanımla yapılan dönüşümle karşılaştırarak, $n \le 1024$ için $10^{-9}$'dan küçük hatalar bulur. Tam sayıların çarpımı için kesin katsayılar gerekir, bu yüzden yuvarlama hatası $\frac12$'nin altında kalmalıdır ve bu, uzun girdilerde sağlanmaz. Çare, bir $P$ asalı modülünde, yani F1'deki $P$ modülündeki tam sayılarda ([[congruence|denklikler]]) hesap yapmaktır.

Yukarıdaki ispatlar $\omega$ hakkında yalnızca üç olguyu kullanır: $\omega^n = 1$, $\omega^{n/2} = -1$ ve $\omega^j \ne 1$ için $\sum_k \omega^{jk} = 0$. $P = 998\,244\,353 = 119 \cdot 2^{23} + 1$ olsun. Bu bir asaldır ve $\sqrt{P}$'ye kadar bütün sayılara bölme ile doğrulanır. Tersinir elemanlar grubunun mertebesi $P - 1 = 2^{23} \cdot 7 \cdot 17$'dir. Bir hesap, $q = 2, 7, 17$ için $3^{(P-1)/q} \not\equiv 1 \pmod P$ olduğunu gösterir. Yani 3'ün $P$ modülündeki mertebesi $P - 1$'dir ve sayı teorisinin diliyle 3, $P$ modülünde bir ilkel köktür. $r \le 23$ olan her $m = 2^r$ kuvveti için $\omega_m = 3^{(P-1)/m} \bmod P$ sayısının mertebesi tam $m$ olur. Bir asal modülünde $z^2 \equiv 1$ eşitliği $z \equiv \pm 1$ verir, bu yüzden $\omega_m^{m/2} \equiv -1$ olur. $\omega^j \ne 1$ ise $(\omega^j - 1) \sum_k \omega^{jk} = \omega^{jn} - 1 \equiv 0$ olur ve $\omega^j - 1$'in bir [[modular-inverse|modüler tersi]] vardır, bu yüzden toplam 0'dır. $n$'ye bölme, Fermat'nın küçük teoremi (@thm:fermat-little) gereğince $n^{P-2}$ ile çarpmadır.

::: algorithm alg:dac-ntt ($P$ modülünde dönüşüm)
1. $n = 2^r$ ve $r \le 23$ olmak üzere $P$ modülünde $a_0, \dots, a_{n-1}$ verilsin
2. $a$'yı bit-ters sıraya permüte edin
3. $m = 2, 4, \dots, n$ için
4. | $w = 3^{(P-1)/m} \bmod P$ olsun
5. | $b = 0, m, 2m, \dots$ olmak üzere her $a_b, \dots, a_{b+m-1}$ bloğu için
6. | | $k = 0$ değerinden $m/2 - 1$ değerine kadar her $k$ için
7. | | | $u = a_{b+k}$ ve $t = w^k a_{b+k+m/2} \bmod P$ olsun
8. | | | $a_{b+k} = (u + t) \bmod P$ ve $a_{b+k+m/2} = (u - t) \bmod P$ olsun
:::

Ters dönüşüm için program 4. satırda $w^{-1} \equiv w^{P-2}$ kullanır, sonra her elemanı $n^{P-2}$ ile çarpar:

```go file=examples/D12/divide/fft.go region=ntt
func NTT(a []uint64, invert bool) {
    n := len(a)
    BitReverse(a)
    for m := 2; m <= n; m *= 2 {
        w := PowMod(G, (P-1)/uint64(m))
        if invert {
            w = PowMod(w, P-2)
        }
        for b := 0; b < n; b += m {
            x := uint64(1)
            for k := range m / 2 {
                u, t := a[b+k], x*a[b+k+m/2]%P
                a[b+k], a[b+k+m/2] = (u+t)%P, (u+P-t)%P
                x = x * w % P
            }
        }
    }
    if invert {
        inv := PowMod(uint64(n), P-2)
        for i := range a {
            a[i] = a[i] * inv % P
        }
    }
}
```

`MulNTT` fonksiyonu $n$ ondalık basamaklı iki tam sayıyı çarpar. Çarpımın her katsayısı en çok $81n$'dir ve bu, $n < 1.2 \cdot 10^7$ için $P$'den küçüktür. Böylece $P$ modülündeki katsayılar doğru katsayılardır ve bir elde geçişi basamakları verir. $N$ uzunluğu $2^{23}$'ü bölmelidir, bu yüzden bu yöntem yaklaşık 4 milyon basamağa kadar olan sayılarda, kelimeler üzerinde $O(n \log n)$ işlemle çalışır. Paketin testi `MulNTT` fonksiyonunu `math/big` ile karşılaştırır.

::: check chk:dac-fft
1. $(1, 2, 3, 4)$ vektörünün dönüşümünü $\omega = i$ ile hesaplayın.
2. $a_0, \dots, a_{15}$ için bit-ters sırayı yazın.
3. $n = 1024$ için FFT kaç karmaşık çarpma yapar ve tanımla yapılan dönüşüm kaç çarpma yapar?
:::
