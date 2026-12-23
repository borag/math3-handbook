---
title: "Bir kaydın dönüşümü"
source: content/C6-signal-processing/06-time-frequency/03-tfrq-discrete.md
source_hash: "d61fda35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayarda sayılardan oluşan bir $x[n]$ kaydı vardır ve bilgisayar düzenli adımlarla parçalar keser. Bu kısımda bütün diziler karmaşıktır ve $n \in \mathbb{Z}$ ile indislenir. $L$ sayılık bir kayıt sıfırlarla ya da, öyle dediğimizde, $L$ periyoduyla devam ettirilir.

::: definition def:tfrq-discrete-stft (Bir kaydın kısa zamanlı dönüşümü)
$w[0], \dots, w[N-1]$ bir pencere ve $1 \le H \le N$ olsun. $x$'in $H$ atlamasıyla kısa zamanlı dönüşümü şu tablodur:
$$ X_m[k] = \sum_{n = 0}^{N - 1} x[n + mH] \, w[n] \, e^{-2\pi i k n / N} , \qquad m \in \mathbb{Z}, \quad 0 \le k < N . $$ {#eq:tfrq-discrete-stft}
:::

::: lean def:tfrq-discrete-stft
:::

$0 \le n < N$ için $x[n + mH] \, w[n]$ sayıları $m$ numaralı parçadır. $X_m$ satırı onun ayrık dönüşümüdür. Her parça için bir hızlı dönüşüm, tabloyu, her atlama için $N \log_2 N$'nin bir katı kadar işlemle hesaplar.

::: example ex:tfrq-block-frames (Blok sinyalinin parçaları)
$8$ periyoduyla $x = (3, 5, 4, 8, 13, 11, 7, 5)$, $N = 4$, $H = 2$ ve $w = (0, \frac12, 1, \frac12)$ Hann penceresini alın. Dört parça ve dönüşümleri şunlardır:

| $m$ | $x[n + 2m] \, w[n]$ | $X_m[0], \ X_m[1], \ X_m[2], \ X_m[3]$ |
| --- | --- | --- |
| $0$ | $0, \ 2.5, \ 4, \ 4$ | $10.5, \ -4 + 1.5i, \ -2.5, \ -4 - 1.5i$ |
| $1$ | $0, \ 4, \ 13, \ 5.5$ | $22.5, \ -13 + 1.5i, \ 3.5, \ -13 - 1.5i$ |
| $2$ | $0, \ 5.5, \ 7, \ 2.5$ | $15, \ -7 - 3i, \ -1, \ -7 + 3i$ |
| $3$ | $0, \ 2.5, \ 3, \ 2.5$ | $8, \ -3, \ -2, \ -3$ |

Her satırın ters dönüşümü parçayı geri verir. Şimdi parçaları yerlerinde toplayın. $n = 3$'te $0$ ve $1$ numaralı parçalar $4 + 4 = 8 = x[3]$ verir. $n = 4$'te $1$ ve $2$ numaralı parçalar $13 + 0 = x[4]$ verir. Kaydın bütünü geri gelir, çünkü taşınmış pencerelerin toplamı her yerde $1$'dir.
:::

## Parçaları toplamak

@thm:tfrq-orthogonality teoremindeki gibi, dönüş yolu için ikinci bir $v$ penceresine izin veriyoruz.

::: proposition prop:tfrq-overlap-add (Örtüştür ve topla) {lean="none: the overlap-add reconstruction is a bookkeeping of finite sums of windowed records with no short proof from Mathlib"}
$w$ ve $v$, sıfırlarla devam ettirilen, $N$ uzunluğunda pencereler olsun ve $0 \le n < N$ için, sıfırlarla devam ettirilmek üzere, $x_m[n] = \frac1N \sum_{k=0}^{N-1} X_m[k] \, e^{2\pi i k n/N}$ olsun. Şu koşulu sağlayan bir $C \ne 0$ sabiti varsa
$$ \sum_{m \in \mathbb{Z}} w[n - mH] \, v[n - mH] = C \quad \text{şu değerlerin her biri için: } n \in \mathbb{Z} , $$ {#eq:tfrq-cola}
her $n$ için $x[n] = \frac1C \sum_{m \in \mathbb{Z}} v[n - mH] \, x_m[n - mH]$ olur.
:::

@exr:tfrq-overlap-add ispatı ister. Ters ayrık dönüşüm $x_m[j] = x[j + mH] \, w[j]$ verir ve o zaman @eq:tfrq-cola toplamı $x[n]$'nin bir çarpanı olarak ortaya çıkar. @eq:tfrq-cola koşuluna **sabit örtüşme toplamı koşulu** (constant overlap-add) denir. Sol tarafının periyodu $H$'dir, dolayısıyla onu $n$'nin $H$ değeri için kontrol ederiz. $c[n]$ toplamı sabit değilse, ama hiçbir zaman $0$ da değilse, $C$ yerine $c[n]$'ye böleriz.

::: example ex:tfrq-hann (Hann penceresi)
$4 \mid N$ ve $H = \frac N4$ olsun. $\theta = \frac{2\pi n}{N}$ ile, $n$ yerinin üzerindeki dört pencerenin değerleri $j = 0, 1, 2, 3$ için $\frac12 - \frac12 \cos(\theta + \frac{j\pi}{2})$'dir. Dört kosinüs çiftler hâlinde birbirini götürür, dolayısıyla toplam $2$'dir. Kareler için şu geçerlidir:
$$ \Big( \frac12 - \frac12 \cos\alpha \Big)^2 = \frac38 - \frac12 \cos\alpha + \frac18 \cos 2\alpha . $$ {#eq:tfrq-hann-square}
$\alpha = \theta + \frac{j\pi}{2}$ için iki kosinüs de çiftler hâlinde götürülür ve toplam $4 \cdot \frac38 = \frac32$'dir. Demek ki $v = 1$ ve $C = 2$ ile ya da $v = w$ ve $C = \frac32$ ile yeniden kurabiliriz (@fig:tfrq-overlap).
:::

::: figure fig:tfrq-overlap {fig=c6-tfrq-overlap width=0.95}
$16$ atlamasıyla, $N = 64$ uzunluğunda Hann pencereleri. Kalın çizgi toplamlarıdır. Dört pencerenin örtüştüğü her yerde $2$'dir. Kesikli çizgi karelerin toplamıdır, $\frac32$.
:::

$v = w$ seçiminin, bir program tabloyu dönüş yolundan önce değiştirdiğinde bir üstünlüğü vardır. Değiştirilmiş bir tablo herhangi bir kaydın tablosu olmayabilir.

## En yakın kayıt

Kaydın periyodu $L$ olsun ve $H \mid L$ ve $N \le L$ olsun, dolayısıyla $M = \frac LH$ parça vardır. $x$'in tablosu için $\Phi x$ yazın. $\Phi \colon \mathbb{C}^L \to \mathbb{C}^{M \times N}$ dönüşümü doğrusaldır ve iki uzayda da standart iç çarpım vardır. $H < N$ için tablonun $MN > L$ elemanı vardır, dolayısıyla tabloların çoğu $\Phi x$ biçiminde değildir.

İndisler $L$ modülünde okunmak üzere $c[n] = \sum_m |w[n - mH]|^2$ olsun ve her $n$ için $c[n] > 0$ olduğunu varsayalım. Her parça için Parseval özdeşliği gereğince $\lVert \Phi x \rVert^2 = N \sum_n c[n] \, |x[n]|^2$'dir. Demek ki $\Phi^* \Phi$, $N c[n]$ ile çarpmadır. Bir $Z$ tablosu için, $\lVert \Phi x - Z \rVert$'si en küçük olan $x$ kaydı $\Phi^* \Phi x = \Phi^* Z$ normal denklemlerini çözer, dolayısıyla şu geçerlidir:
$$ x[n] = \frac{1}{N c[n]} \, (\Phi^* Z)[n] = \frac{1}{c[n]} \sum_{m} \overline{w[n - mH]} \, z_m[n - mH] , $$ {#eq:tfrq-nearest}
burada $z_m$, $Z_m$ satırının ters ayrık dönüşümüdür. Bu, $v = \overline w$ ile örtüştürüp toplamaktır. $x = \Phi^+ Z$ yazarız. O zaman $\Phi \Phi^+$, kayıtların tablolarının uzayı üzerine ortogonal izdüşümdür.

Şimdi bir tablonun yalnızca $A_m[k] \ge 0$ modüllerini bildiğimizi varsayalım. Bir spektrogramı çizen ya da değiştiren bir programın, sonuç için fazları yoktur. Şu hatası küçük olan bir $x$ kaydı arıyoruz:
$$ d(x) = \Big( \sum_{m, k} \big( A_m[k] - |(\Phi x)_m[k]| \big)^2 \Big)^{1/2} . $$ {#eq:tfrq-gl-error}

::: algorithm alg:tfrq-griffin-lim (Griffin ve Lim)
1. girdi: $A_m[k]$ modülleri, bütün $n$'ler için $c[n] > 0$ olacak biçimde bir $w$ penceresi ve bir $H$ atlaması, bir ilk $x$ kaydı ve bir $K$ sayısı
2. $K$ kez yineleyin:
3. $Y = \Phi x$ tablosunu hesaplayın
4. $Z_m[k] = A_m[k] \, \frac{Y_m[k]}{|Y_m[k]|}$ alın; $Y_m[k] = 0$ ise $Z_m[k] = A_m[k]$ alın
5. @eq:tfrq-nearest ile $x = \Phi^+ Z$ alın
6. $x$'i döndürün
:::

**Griffin-Lim algoritması** verilen modülleri korur ve fazları son tablodan alır. Programda `Analyze`, $\Phi$'yi, `Synthesize` ise $\Phi^+$'yı hesaplar. Gerçek bir ilk kayıt, gerçek bir pencere ve gerçek bir kaydınkiler gibi $A_m[N - k] = A_m[k]$ olan modüller için bütün adımlar gerçek kalır. Bu yüzden program, yuvarlamanın bıraktığı küçük sanal kısımları atar.

```go file=examples/C6/timefreq/timefreq.go region=griffinlim
for i := 0; ; i++ {
    Y, s := Analyze(x, w, H), 0.0
    for m := range Y {
        for k, y := range Y[m] {
            r := cmplx.Abs(y)
            s += (A[m][k] - r) * (A[m][k] - r)
            if r == 0 {
                y, r = 1, 1
            }
            Y[m][k] = y * complex(A[m][k]/r, 0)
        }
    }
    d = append(d, math.Sqrt(s))
    if i == K {
        return x, d
    }
    x = realPart(Synthesize(Y, w, w, H))
}
```

::: proposition prop:tfrq-griffin-lim (Hata hiçbir zaman büyümez) {lean="none: the monotone error of the Griffin-Lim algorithm needs the projections onto the consistent spectrograms and the set of given magnitudes, which is not a convex set, and has no short proof from Mathlib"}
$x_0, x_1, x_2, \dots$, @alg:tfrq-griffin-lim algoritmasının kayıtları ve $Y_i = \Phi x_i$ olsun. O zaman her $i$ için $d(x_{i+1}) \le d(x_i)$'dir ve $\sum_{i \ge 0} \lVert Y_{i+1} - Y_i \rVert^2 \le d(x_0)^2$'dir.
:::

::: proof
$Z_i$, $Y_i$ için 4. adımın tablosu olsun. Bir $y$ karmaşık sayısı ve $A \ge 0$ için $y$'nin $A$ yarıçaplı çembere uzaklığı $|A - |y||$'dir ve 4. adım çemberin bu uzaklıktaki bir noktasını alır. Demek ki $\lVert Z_i - Y_i \rVert = d(x_i)$'dir ve modülleri $A$ olan her $Z$ tablosu için $\lVert Z - Y_i \rVert \ge d(x_i)$'dir.

Sonra, $Y_{i+1} = \Phi \Phi^+ Z_i$, $Z_i$'nin $\Phi$'nin görüntüsü üzerine ortogonal izdüşümüdür ve $Y_i$ bu görüntüdedir. Pisagor teoremi gereğince
$$ d(x_i)^2 = \lVert Z_i - Y_i \rVert^2 = \lVert Z_i - Y_{i+1} \rVert^2 + \lVert Y_{i+1} - Y_i \rVert^2 \ge d(x_{i+1})^2 + \lVert Y_{i+1} - Y_i \rVert^2 , $$ {#eq:tfrq-gl-step}
çünkü $Z_i$'nin modülleri $A$'dır. İki iddia da çıkar; ikincisi, @eq:tfrq-gl-step $i$ üzerinden toplanarak.
:::

Adımlar $0$'a yakınsar, ama hata yakınsamayabilir. @fig:tfrq-griffin-lim, periyodu $64$ olan $x[n] = \cos \frac{\pi n^2}{64}$ kaydı için, uzunluğu $16$ olan bir Hann penceresi ve $4$ atlamasıyla dört çalıştırmayı gösterir. İki çalıştırma azalmayı sürdürür ve $x$'e ya da $-x$'e yaklaşır. Öbür ikisi, sıfır hata olanaklı olduğu hâlde, yanlış bir kayıtta durur. $x$ ve $-x$ kayıtlarının modülleri aynıdır, dolayısıyla işaret hiçbir zaman bulunamaz. Bir vektörü doğrusal ölçümlerin modüllerinden bulmak, C4'ün Kısım 12.6'sının sonunda adını andığı fazı geri kazanma problemidir.

::: figure fig:tfrq-griffin-lim {fig=c6-tfrq-griffin-lim width=0.85}
Griffin-Lim algoritmasının $d(x_i)/\lVert A \rVert$ bağıl hatası, dört rastgele ilk kayıt için, $100$ adım boyunca, logaritmik ölçekte. Hiçbir eğri hiçbir zaman yükselmez. İkisi $0.14$ ve $0.25$ yakınında kalır.
:::

::: check chk:tfrq-discrete
1. $8$ örneklik bir kaydın periyodu $8$'dir. $N = 4$ ve $H = 1$ için tablosunda kaç sayı vardır?
2. $w[n] = 1$, $0 \le n < N$ kutu penceresi, $v = w$ ve $H = N$ ile @eq:tfrq-cola koşulunu sağlar mı? Tablo değiştirildiğinde neden yine de kötü bir seçimdir?
3. Yanlış işaretli $-x$ için neden $d(x) = 0$'dır?
:::
