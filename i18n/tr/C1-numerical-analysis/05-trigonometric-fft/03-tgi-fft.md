---
title: Radix-2 algoritması
source: content/C1-numerical-analysis/05-trigonometric-fft/03-tgi-fft.md
source_hash: "118f70f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fotoğrafta milyonlarca piksel vardır. $N = 2^{20}$ örnek için @eq:tgi-coefficients ile verilen doğrudan toplam $10^{12}$ karmaşık çarpmaya mal olur. Bu kısmın hızlı Fourier dönüşümü ise yaklaşık $10^{7}$ çarpma ister: saatlere karşı saniyeler.

## Çift ve tek örneklere ayırmak

$N$ çift olsun ve $F_k$ toplamını çift $j = 2l$ ve tek $j = 2l + 1$ olan terimlere ayıralım. $\omega_N^{2} = \omega_{N/2}$ olduğundan şunu buluruz:
$$ F_k = \sum_{l = 0}^{N/2 - 1} f_{2l} \, \omega_{N/2}^{-lk} + \omega_N^{-k} \sum_{l = 0}^{N/2 - 1} f_{2l + 1} \, \omega_{N/2}^{-lk} = E_k + \omega_N^{-k} O_k , $$ {#eq:tgi-split}
Burada $E$ ve $O$, çift örneklerin ve tek örneklerin $N/2$ uzunluğundaki dönüşümleridir. İkisinin de $k$ bakımından periyodu $N/2$'dir ve $\omega_N^{-(k + N/2)} = -\omega_N^{-k}$ olur. Böylece $k = 0, \dots, N/2 - 1$ için şu eşitlikler geçerlidir:
$$ F_k = E_k + \omega_N^{-k} O_k, \qquad F_{k + N/2} = E_k - \omega_N^{-k} O_k . $$ {#eq:tgi-butterfly}
Tek bir $\omega_N^{-k} O_k$ çarpımı iki çıktıya hizmet eder.

::: definition def:tgi-butterfly (Kelebek)
$w$ döndürme çarpanlı **kelebek** (butterfly), $\mathbb{C}^{2}$ üzerinde $(a, b) \mapsto (a + wb, \; a - wb)$ dönüşümüdür. Bir karmaşık çarpmaya ve iki karmaşık toplamaya mal olur.
:::

::: lean def:tgi-butterfly
:::

Ad, birbirini kesen iki çizgiden oluşan diyagramının biçiminden gelir. Go dilindeki `FFTRecursive` fonksiyonu @eq:tgi-butterfly ile verilen formülü izler:

```go file=examples/C1/fourier/fourier.go region=fft-recursive
n := len(f)
if n == 1 {
    return []complex128{f[0]}
}
even := make([]complex128, n/2)
odd := make([]complex128, n/2)
for j := 0; j < n/2; j++ {
    even[j], odd[j] = f[2*j], f[2*j+1]
}
E, O := FFTRecursive(even), FFTRecursive(odd)
F := make([]complex128, n)
for k := 0; k < n/2; k++ {
    t := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(n)) * O[k]
    F[k], F[k+n/2] = E[k]+t, E[k]-t // the butterfly
}
return F
```

::: theorem thm:tgi-fft-count (Radix-2 FFT'nin maliyeti)
$N = 2^{p}$ olsun. 1 uzunluğundaki dönüşümlere kadar uygulanan @eq:tgi-butterfly özyinelemesi, $f$'nin $F$ dönüşümünü $\frac{N}{2} \log_2 N$ kelebekle hesaplar. Yani $\frac{N}{2} \log_2 N$ karmaşık çarpma ve $N \log_2 N$ karmaşık toplama gerekir.
:::

::: proof
1 uzunluğundaki dönüşüm $F_0 = f_0$'dır ve hiçbir işlem gerektirmez. $p \ge 1$ olmak üzere $N = 2^{p}$ için @eq:tgi-butterfly, @eq:tgi-split sayesinde doğrudur ve $N/2$ uzunluğunda iki dönüşüm ile $N/2$ kelebek kullanır. Bu yüzden kelebek sayısı $B(N)$ için $B(1) = 0$ ve $B(N) = 2B(N/2) + N/2$ sağlanır. Buradan $B(N)/N = B(N/2)/(N/2) + \frac{1}{2}$ olur, yani $B(N)/N = p/2$ ve $B(N) = \frac{N}{2} p$ bulunur.
:::

::: lean thm:tgi-fft-count
:::

Bu sayıma $w = 1$ olan kelebekler de dahildir. Bunlardan $N - 1$ tane vardır: özyinelemede uzunluğu en az 2 olan $N - 1$ dönüşümün her birinde bir tane. Bu yüzden önemsiz olmayan çarpma sayısı $\frac{N}{2} \log_2 N - N + 1$'dir. Bir karmaşık çarpma 4 gerçek çarpmaya ve 2 gerçek toplamaya mal olur, dolayısıyla FFT yaklaşık $5 N \log_2 N$ gerçek işlem ister. @fig:tgi-cost sayıları karşılaştırır.

::: figure fig:tgi-cost {fig=c1-tgi-cost width=0.95}
10'un kuvvetleri ölçeğinde, $N = 2, 4, \dots, 2^{21}$ değerlerine karşı karmaşık çarpma sayısı: doğrudan toplam için $N^{2}$ (siyah) ve radix-2 FFT için $\frac{N}{2} \log_2 N$ (vurgulu). Oranları $2N/\log_2 N$, $N = 1024$ için 205, $N = 2^{21}$ için $2 \cdot 10^{5}$'tir.
:::

Ölçülen süreler sayımları izler. Bir sunucunun tek çekirdeğinde Go'daki `DFT` ve `FFT` fonksiyonları $N = 1024$ için $27.5$ ms ve $0.31$ ms, $N = 16384$ için $6.94$ s ve $14.7$ ms sürdü. Oranlar 89 ve 472'dir.

## Yinelemeli biçim

Özyineleme her düzeyde bellekte yeni diziler ayırır. Gerçek uygulamalarda kullanılan programlar ise bunun yerine yerinde çalışır. Özyinelemeyi $N = 8$ için açın. İlk ayırma örnekleri indisin son bitine göre sıralar: $(f_0, f_2, f_4, f_6)$ ve $(f_1, f_3, f_5, f_7)$. İkinci ayırma her yarıyı bir sonraki bite göre sıralar ve böyle devam eder. En altta örnekler $f_0, f_4, f_2, f_6, f_1, f_5, f_3, f_7$ sırasında durur. İkili tabanda yazıldığında $4 = 100_2$, $1 = 001_2$ konumunda ve $6 = 110_2$, $3 = 011_2$ konumunda durur: her indis, bitleri tersten okunarak elde edilen konumda yer alır.

::: definition def:tgi-bit-reversal (Bit tersleme permütasyonu)
$N = 2^{p}$ olsun ve $j = b_{p - 1} 2^{p - 1} + \dots + b_1 2 + b_0$ yazalım; burada $b_i \in \{0, 1\}$ bitlerdir. Bit terslemesi $r(j) = b_0 2^{p - 1} + b_1 2^{p - 2} + \dots + b_{p - 1}$'dir. $N$ uzunluğundaki bir vektörün **bit tersleme permütasyonu** (bit-reversal permutation), $j$ indisli elemanı $r(j)$ indisine taşır.
:::

::: lean def:tgi-bit-reversal
:::

$r(r(j)) = j$ olduğundan permütasyonun tersi kendisidir. Her $j < r(j)$ için $f_j$ ile $f_{r(j)}$'nin yerleri değiştirilir ve permütasyon böylece yerinde yapılır. @fig:tgi-bit-reversal bunu $N = 16$ için gösterir.

::: figure fig:tgi-bit-reversal {fig=c1-tgi-bit-reversal width=0.95}
$N = 16$ için bit tersleme permütasyonu. Üst satırdaki her $j$ indisi, dört bitiyle birlikte, alt satırdaki $r(j)$ ile birleştirilir. $1 \leftrightarrow 8$, $3 \leftrightarrow 12$ gibi çiftler yer değiştirir. Bitleri iki yönde de aynı okunan $0$, $6$, $9$ ve $15$ indisleri yerinde kalır (vurgulu).
:::

Permütasyondan sonra algoritma, özyinelemenin düzeylerini alttan yukarı çalıştırır. $s = 1, \dots, p$ olmak üzere $s$ aşamasında, $m = 2^{s}$ için, $m/2$ uzunluğundaki komşu blokları, $k = 0, \dots, m/2 - 1$ için $\omega_m^{-k}$ çarpanlı kelebeklerle $m$ uzunluğunda dönüşümlere birleştirir. @fig:tgi-butterfly bütün hesabı $N = 8$ için çizer.

::: figure fig:tgi-butterfly {fig=c1-tgi-butterfly width=0.95}
8 uzunluğundaki FFT'nin kelebek diyagramı. Örnekler solda bit tersli sırayla girer, $F_0, \dots, F_7$ dönüşümü sağda doğal sırayla çıkar. 1. aşama komşuları, 2. aşama iki satır arayla duran satırları $1$ ve $w_4^{1} = \omega_4^{-1}$ çarpanlarıyla, 3. aşama dört satır arayla duran satırları birleştirir. 3. aşamada 1. ve 5. satırları $w_8^{1} = \omega_8^{-1}$ çarpanıyla birleştiren kelebek vurgu renginde gösterilmiştir.
:::

Go fonksiyonları permütasyonu bir makine kelimesinin bit terslemesiyle, sonra da aşamaları çalıştırarak yapar:

```go file=examples/C1/fourier/fourier.go region=bit-reverse
n := len(f)
shift := 64 - bits.Len(uint(n-1))
for j := 0; j < n; j++ {
    r := int(bits.Reverse64(uint64(j)) >> shift)
    if j < r {
        f[j], f[r] = f[r], f[j]
    }
}
```

```go file=examples/C1/fourier/fourier.go region=fft-iterative
n := len(f)
if n <= 1 {
    return
}
BitReverse(f)
for m := 2; m <= n; m *= 2 { // the length of the transforms built in this stage
    for k := 0; k < m/2; k++ {
        w := cmplx.Rect(1, -2*math.Pi*float64(k)/float64(m))
        for s := 0; s < n; s += m {
            t := w * f[s+k+m/2]
            f[s+k], f[s+k+m/2] = f[s+k]+t, f[s+k]-t
        }
    }
}
```

Ters dönüşüm `IFFT` fonksiyonudur. @prop:tgi-inverse gereğince girdiyi eşleniğiyle değiştirir, `FFT` çağırır, yeniden eşlenik alır ve $N$'ye böler. Bu yüzden bir FFT'ye ve $O(N)$ işleme daha mal olur. Paketin testleri `FFT`'yi `DFT` ile karşılaştırır ve `IFFT`'nin `FFT`'yi geri aldığını kontrol eder.

## Başka uzunluklar

@eq:tgi-split ile verilen ayırma, $N$'nin her çarpanı için çalışır. $N = N_1 N_2$ ise toplam, $N_2$ uzunluğunda $N_1$ dönüşüme ayrılır. Bunlar sonra döndürme çarpanlarıyla $N_1$ uzunluğundaki küçük dönüşümlerle birleştirilir. Bu, Cooley ve Tukey'nin genel algoritmasıdır [@cooley1965]. @exr:tgi-radix-3 ise $N_1 = 3$ durumunu işler. Asal bir $N$ için başka yöntemler dönüşümü bir evrişime çevirir. Bu yüzden kütüphaneler her uzunluğu $O(N \log N)$ işlemle dönüştürür. $N$'nin yalnızca küçük asal çarpanları varsa en hızlı çalışırlar.

Bir karşı örnek: $N$'yi iki yarıya bölen ve çıktıların her yarısını kendi doğrudan toplamıyla hesaplayan bir algoritma yine de $2 \cdot N \cdot \frac{N}{2} = N^{2}$ çarpmaya mal olur. FFT'nin kazancı, her $\omega_N^{-k} O_k$ çarpımının iki kez kullanıldığı @eq:tgi-butterfly formülünden ve bunun her düzeyde tekrarlanmasından gelir.

::: pitfall pit:tgi-pad-length
İnterpolasyon polinomunu ya da Fourier katsayılarını istiyorsanız, 2'nin kuvvetine ulaşmak için örnekleri sıfırlarla doldurmayın. Doldurulmuş vektörün dönüşümü farklıdır: başka frekanslar içerir ve verinin sonunda bir sıçrama vardır. Doldurma evrişimler için doğrudur. @sec:tgi-convolution bunu gösterir.
:::

::: check chk:tgi-fft
1. $N = 8$ için her indisin bit terslemesini yazın ve sabit noktaları listeleyin.
2. 16 uzunluğundaki radix-2 FFT kaç kelebek kullanır ve bunların kaçında $w = 1$'dir?
3. $(1, 3)$ ve $(2, 4)$ dönüşümlerinden $(1, 2, 3, 4)$ dönüşümünü hesaplamak için @eq:tgi-butterfly formülünü bir kez uygulayın.
:::
