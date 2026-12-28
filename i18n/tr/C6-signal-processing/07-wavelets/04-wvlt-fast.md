---
title: "Hızlı algoritma"
source: content/C6-signal-processing/07-wavelets/04-wvlt-fast.md
source_hash: "206bf99a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\varphi$ ve $\psi$, $h$ ve $g$ filtreleriyle, @thm:wvlt-mallat-meyer teoremindeki gibi olsun. $f \in L^2(\mathbb{R})$ için şunları alın:
$$ a_j[k] = \langle \varphi_{j, k}, f \rangle , \qquad d_j[k] = \langle \psi_{j, k}, f \rangle . $$ {#eq:wvlt-coefficients}
$a_j$ sayıları $f$'yi $j$ ölçeğinde betimler, $d_j$'ler ise $j + 1$ ölçeğine götüren ayrıntılardır. Bunları hesaplamak için ilk ölçekten sonra integral gerekmez ve $\varphi$ ve $\psi$ fonksiyonlarının kendilerine hiçbir zaman ihtiyacımız olmaz.

::: theorem thm:wvlt-fast (Hızlı dalgacık dönüşümü) {lean="none: the fast wavelet transform needs the scaling functions and wavelets of a multiresolution analysis, which Mathlib does not have"}
Bütün $j$, $k$, $n \in \mathbb{Z}$ için şu geçerlidir:
$$ a_j[k] = \sum_n \overline{h[n]} \, a_{j + 1}[2k + n] , \qquad d_j[k] = \sum_n \overline{g[n]} \, a_{j + 1}[2k + n] , $$ {#eq:wvlt-down}
$$ a_{j + 1}[n] = \sum_k h[n - 2k] \, a_j[k] + \sum_k g[n - 2k] \, d_j[k] . $$ {#eq:wvlt-up}
:::

::: proof
@eq:wvlt-two-scale içindeki birinci formül, $j$ ölçeğinde, $\varphi_{j, k} = \sum_n h[n] \, \varphi_{j + 1, 2k + n}$'dir. $f$ ile iç çarpım @eq:wvlt-down içindeki birinci toplamı verir, $\psi_{j, k}$ de aynı yolla ikincisini verir. @lem:wvlt-unitary gereğince $(a_j, d_j)$'den @eq:wvlt-up eşitliğinin sağ tarafına giden dönüşüm üniterdir. Tersi eşleniğidir, o da @eq:wvlt-down dönüşümüdür. Demek ki dönüşüm $(a_j, d_j)$'yi yine $a_{j + 1}$'e gönderir.
:::

Haar için bunlar @eq:wvlt-haar-step ve @eq:wvlt-haar-back formülleridir. Ortalamalar üzerinde @eq:wvlt-down adımını yineleyen sürece **hızlı dalgacık dönüşümü** (fast wavelet transform) denir. @def:smpl-resampling tanımının sözleriyle @eq:wvlt-down, $\overline{h[-n]}$ katsayılı bir filtre ve ardından, her iki değerden birinin atıldığı alt örneklemedir. Dönüş yolu, sıfırların araya konduğu üst örnekleme ve ardından $h$ ve $g$ filtreleridir (@fig:wvlt-tree).

::: figure fig:wvlt-tree {fig=c6-wvlt-tree width=0.95}
Dönüşümün üç adımı. Her kutu bir filtredir, burada $\bar h[n] = \overline{h[-n]}$ ya da $\bar g[n] = \overline{g[-n]}$; $\downarrow 2$ yazılı her çember ise her iki değerden birini tutar. Ayrıntılar ağaçtan hemen çıkar, ortalamalar devam eder. $N$ örneklik bir kayıt $\frac N2 + \frac N4 + \frac N8$ ayrıntı ve $\frac N8$ ortalama verir.
:::

*Maliyet.* Filtrelerin $L$ katsayısı, bir kaydın $N$ örneği olsun. Bir adım $N$ sayı, yani $\frac N2$ ortalama ve $\frac N2$ ayrıntı hesaplar ve her biri için $2L$'den az işlem yapar. Sonraki adım $\frac N2$ sayıdan başlar. Hepsi birlikte
$$ 2LN \Big( 1 + \frac12 + \frac14 + \dots \Big) = 4LN $$ {#eq:wvlt-cost}
işlemden azdır. Hızlı Fourier dönüşümü yaklaşık $5 N \log_2 N$ işlem gerektirir. $L = 4$ ve $N = 2^{20}$ için bu, $16N$'ye karşı $100N$'dir.

*Bir kaydın uçları.* Çift sayı olan bir $N$ için bir $x[0], \dots, x[N - 1]$ kaydının, sonunun sağında değeri yoktur. En basit yol onu $N$ periyoduyla devam ettirmektir. O zaman @eq:wvlt-down, periyodu $\frac N2$ olan diziler verir ve @eq:wvlt-pair, $\omega = \frac{2\pi k}{N}$ noktalarındaki ayrık dönüşümler için geçerlidir. Demek ki bir adım, $N$ boyutunda ortogonal bir matristir ve enerji korunur. Bedeli, $x[0]$ ve $x[N - 1]$ farklıysa yanlış bir sıçramadır. Yansıtarak devam ettirmede böyle bir sıçrama yoktur, ama bu, @sec:wvlt-lifting kısmının simetrik filtrelerini gerektirir.

::: algorithm alg:wvlt-fast (Bir kaydın hızlı dalgacık dönüşümü)
1. girdi: $N$ uzunluğunda gerçek bir $x$ kaydı, gerçek bir $h[0], \dots, h[L - 1]$ filtresi ve $2^s$, $N$'yi bölecek biçimde bir $s$ adım sayısı
2. $a = x$ ve $2 - L \le n \le 1$ için $g[n] = (-1)^n h[1 - n]$ alın
3. $i = 1, \dots, s$ için: $M$, $a$'nın uzunluğu olsun; $0 \le k < \frac M2$ için $a'[k] = \sum_n h[n] \, a[(2k + n) \bmod M]$ ve $d_i[k] = \sum_n g[n] \, a[(2k + n) \bmod M]$ alın; $a$ yerine $a'$ koyun
4. çıktı: $a, d_s, \dots, d_1$
5. dönüş yolu: $i = s, \dots, 1$ için, uzunluğu $a$'nın uzunluğunun iki katı olan $M$ uzunluğundaki sıfır kaydından başlayın, bütün $k$, $n$ için $(2k + n) \bmod M$ yerine $h[n] \, a[k] + g[n] \, d_i[k]$ ekleyin ve sonuca $a$ deyin
:::

```go file=examples/C6/wavelet/wavelet.go region=step

// Step sends a record of even length M to its averages and its details.
func Step(x, h []float64) (a, d []float64) {
    M, L := len(x), len(h)
    a, d = make([]float64, M/2), make([]float64, M/2)
    for k := range a {
        for n, c := range h {
            a[k] += c * x[(2*k+n)%M]
            // g[1-n] = -(-1)^n h[n], read at the place 2k + 1 - n
            d[k] += sign(n+1) * c * x[(2*k+1-n+L*M)%M]
        }
    }
    return a, d
}

// Back undoes Step.
func Back(a, d, h []float64) []float64 {
    M, L := 2*len(a), len(h)
    x := make([]float64, M)
    for k := range a {
        for n, c := range h {
            x[(2*k+n)%M] += c * a[k]
            x[(2*k+1-n+L*M)%M] += sign(n+1) * c * d[k]
        }
    }
    return x
}

```

::: example ex:wvlt-four-taps (Dört katsayıyla bir adım ve geri dönüş)
Daubechies'in, @sec:wvlt-daubechies kısmının kurduğu dört katsayılı filtresini alın:
$$ h = \tfrac{1}{4\sqrt2} \big( 1 + \sqrt3, \ 3 + \sqrt3, \ 3 - \sqrt3, \ 1 - \sqrt3 \big) = (0.482963, \ 0.836516, \ 0.224144, \ -0.129410) . $$ {#eq:wvlt-four}
O zaman $(g[-2], g[-1], g[0], g[1]) = (h[3], -h[2], h[1], -h[0])$'dır. $8$ periyoduyla $x = (3, 5, 4, 8, 13, 11, 7, 5)$ blok sinyali için şu geçerlidir:
$$ a[0] = 3 h[0] + 5 h[1] + 4 h[2] + 8 h[3] = 5.4928 . $$
Bir adım şunu verir:
$$ a = (5.4928, \ 10.1143, \ 16.4022, \ 7.5887) , \qquad d = (-1.9319, \ -2.0266, \ 3.2513, \ -0.7071) . $$
Enerjiler $459.09$ ve $18.91$, toplamları $478$'dir. Dönüş yolu $x[2] = h[2] a[0] + h[0] a[1] + g[0] d[1] + g[-2] d[2] = 1.2312 + 4.8849 - 1.6953 - 0.4208 = 4.0000$ verir. $(0, 1, \dots, 7)$ rampasında ayrıntılar $(-2.83, 0, 0, 0)$'dır. Filtre yalnızca uçtaki yanlış sıçramayı görür, çünkü $g$ doğrulara ortogonaldir. Haar için rampanın dört ayrıntısının hepsi $-0.71$'dir.
:::

*Başlangıç.* Algoritmanın en ince ölçekteki $a_J$'ye ihtiyacı vardır. Uygulamada elimizde $f(2^{-J} k)$ örnekleri vardır. $\int \varphi = 1$ ve $f$ sürekliyse $\varphi_{J, k}$ kısadır ve şu geçerlidir:
$$ a_J[k] = 2^{-J/2} \int_{\mathbb{R}} \overline{\varphi(y)} \, f\big( 2^{-J} (y + k) \big) \, dy \approx 2^{-J/2} f(2^{-J} k) . $$ {#eq:wvlt-start}
Demek ki örnekler, tek bir çarpan dışında, $a_J$'nin yerini alır.

## Filtre bankaları

Algoritma, hiçbir fonksiyon olmadan, diziler için de anlamlıdır. Alt örneklemeli bir filtre çiftine, dönüş yolu için bir çiftle birlikte, **filtre bankası** (filter bank) denir. Her sinyali ne zaman tam olarak geri verir? Analiz filtreleri $\tilde h$, $\tilde g$, sentez filtreleri $h$, $g$ ve hepsi sonlu olsun ve şunları alın:
$$ \begin{aligned} a[k] &= \sum_n \overline{\tilde h[n - 2k]} \, x[n] , \qquad d[k] = \sum_n \overline{\tilde g[n - 2k]} \, x[n] , \\ y[n] &= \sum_k h[n - 2k] \, a[k] + \sum_k g[n - 2k] \, d[k] . \end{aligned} $$ {#eq:wvlt-bank}
$m_0$, $m_1$, $\tilde m_0$, $\tilde m_1$, sırasıyla $h$, $g$, $\tilde h$, $\tilde g$'nin $\sqrt2$'ye bölünmüş dönüşümleri olsun.

::: proposition prop:wvlt-perfect-reconstruction (Tam geri kurma) {lean="none: the conditions for perfect reconstruction need the filter bank with up and down sampling as maps of l^2 and their responses on the circle, which the Lean files do not develop"}
@eq:wvlt-bank bankası her $x \in \ell^2(\mathbb{Z})$ için $y = x$'i ancak ve ancak her $\omega$ için şunlar geçerliyse verir:
$$ \begin{aligned} m_0(\omega) \, \overline{\tilde m_0(\omega)} + m_1(\omega) \, \overline{\tilde m_1(\omega)} &= 1 , \\ m_0(\omega) \, \overline{\tilde m_0(\omega + \pi)} + m_1(\omega) \, \overline{\tilde m_1(\omega + \pi)} &= 0 . \end{aligned} $$ {#eq:wvlt-perfect}
:::

::: proof
Alt örneklemeden önce birinci dalın dönüşümü $u(\omega) = \sqrt2 \, \overline{\tilde m_0(\omega)} \, \hat x(\omega)$'dır. Çift numaralı yerlerdeki değerleri tutmak $\hat a(2\omega) = \frac12 \big( u(\omega) + u(\omega + \pi) \big)$ verir ve aynısı $d$ için de geçerlidir. Dönüş yolu $\hat y(\omega) = \sqrt2 \, m_0(\omega) \hat a(2\omega) + \sqrt2 \, m_1(\omega) \hat d(2\omega)$ verir. Birlikte şunu elde ederiz:
$$ \hat y(\omega) = A(\omega) \, \hat x(\omega) + B(\omega) \, \hat x(\omega + \pi) , $$ {#eq:wvlt-alias}
burada $A$ ve $B$, @eq:wvlt-perfect içindeki iki denklemin sol taraflarıdır. $A = 1$ ve $B = 0$ ise $y = x$'tir. Tersine, her $x$ için $y = x$ olsun. $0$'daki birim darbe $A + B = 1$ verir. $1$'deki darbe için $\hat x(\omega + \pi) = -\hat x(\omega)$'dır, dolayısıyla o, $A - B = 1$ verir. Demek ki $A = 1$ ve $B = 0$'dır.
:::

Birinci koşul hiçbir frekansın değişmediğini söyler. İkincisinde $\hat x(\omega + \pi)$, sinyalin, alt örneklemenin yanlış frekansa katladığı parçasıdır. Her dalda böyle bir hata vardır ve iki dalın hataları birbirini götürmelidir. $\tilde h = h$ ve $\tilde g = g$ ile iki koşul, $M(\omega)$'nın sütunlarının ortonormal olduğunu söyler. Demek ki bir eşlenik ayna filtresi, bir ölçekleme fonksiyonu olsun olmasın, her zaman tam geri kurma verir.

::: check chk:wvlt-fast
1. Bir kayıtta $1024$ örnek, filtrede $8$ katsayı vardır. Tam bir dönüşümün işlem sayısını sınırlayın.
2. Bir adım $x = \delta$'yı $(a, d)$'ye gönderir. @eq:wvlt-four filtresi için $a$ ve $d$'yi, periyot olmadan, bulun.
3. Analiz: çift numaralı örnekleri $a$, tek numaralıları $d$ olarak tutun. Bunlar hangi filtrelerdir ve dönüş yolu nedir?
:::
