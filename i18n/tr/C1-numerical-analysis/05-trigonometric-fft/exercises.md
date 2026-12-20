---
title: Alıştırmalar
source: content/C1-numerical-analysis/05-trigonometric-fft/exercises.md
source_hash: "6f87d3b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tgi-dft-four {level=1}
$N = 4$ ve $f = (2, 1, 0, 1)$ olsun.

1. @eq:tgi-coefficients ile verilen ölçeklenmemiş dönüşümü, $\omega = i$ alarak elle hesaplayın: $F_0, \dots, F_3$.
2. Trigonometrik interpolasyon polinomu $p$'yi yazın ve dört değeri aldığını kontrol edin.
3. $\sum_k \lvert F_k \rvert^2 = N \sum_j \lvert f_j \rvert^2$ eşitliğini kontrol edin.
:::

::: exercise exr:tgi-three-points {level=1}
$(1, 2, 0)$ örneklerinin $0, \frac{2\pi}{3}, \frac{4\pi}{3}$ noktalarındaki trigonometrik interpolasyon polinomunu bulun ve kosinüs ve sinüslerle yazın.
:::

::: exercise exr:tgi-bit-reverse-13 {level=1}
1. $N = 16$ ve $N = 32$ için $r(13)$ bit terslemesini bulun.
2. Her $j$ için $r(r(j)) = j$ olduğunu gösterin.
3. Bit tersleme permütasyonunun $N = 16$ ve $N = 32$ için kaç sabit noktası vardır?
:::

::: exercise exr:tgi-circular-four {level=1}
1. @def:tgi-circular-convolution tanımından $(1, 2, 3, 4) \circledast (1, 1, 0, 0)$ işlemini hesaplayın.
2. İki vektörün dönüşümlerini hesaplayın, eleman eleman çarpın ve @eq:tgi-inverse ile geri dönüştürün. Aynı vektörü bulduğunuzu kontrol edin.
3. $(1, 2, 3, 4)$ ve $(1, 1)$ listelerinin doğrusal evrişimini hesaplayın ve farkı açıklayın.
:::

::: exercise exr:tgi-alias-trapezoid {level=2}
$f(x) = 1/(2 - \cos x)$ olsun; $c_k = r^{\lvert k \rvert}/\sqrt{3}$ ve $r = 2 - \sqrt{3}$.

1. @eq:tgi-aliasing ile $\tilde{c}_0 = \frac{1}{\sqrt{3}} \frac{1 + r^{N}}{1 - r^{N}}$ olduğunu gösterin.
2. $\int_0^{2\pi} f \, dx = 2\pi/\sqrt{3}$ için yamuk kuralı $T_N$'nin hatasını çıkarın ve @sec:tgi-aliasing içinde $N = 4$ ve $8$ için verilen $3.8 \cdot 10^{-2}$ ve $1.9 \cdot 10^{-4}$ değerleriyle kontrol edin.
3. Hatanın $10^{-12}$'nin altında olması için $N$ ne kadar büyük olmalıdır?
:::

::: exercise exr:tgi-cos5 {level=2}
Her fonksiyonun $N = 8$ nokta üzerindeki trigonometrik interpolasyon polinomunu bulun:

1. $\cos 5x$;
2. $\sin 4x$;
3. $\cos 4x$;
4. $\cos 12x + \sin 9x$.
:::

::: exercise exr:tgi-count-1024 {level=2}
$N = 1024$ için:

1. Radix-2 FFT kaç kelebek kullanır ve bunların kaçının döndürme çarpanı 1'den farklıdır?
2. Bir karmaşık çarpma için 6, bir karmaşık toplama için 2 alarak gerçek kayan nokta işlemlerinin sayısını kestirin.
3. Doğrudan toplamla ve @sec:tgi-fft içinde ölçülen süre oranıyla karşılaştırın.
:::

::: exercise exr:tgi-padding {level=2}
Uzunluğu 100 olan bir sinyal, uzunluğu 50 olan bir çekirdekle düzleştiriliyor.

1. @prop:tgi-zero-padding sonucunun doğrusal evrişimi vermesi için en küçük $N$ nedir ve Go fonksiyonu 2'nin hangi kuvvetini seçer?
2. $N = 128$ kullandığımızı varsayın. Sonucun $c_j = l_j + l_{j + 128}$ olduğunu gösterin; burada $l$ doğrusal evrişimdir. Yanlış olan $j$ indislerini bulun.
:::

::: exercise exr:tgi-sin-exact {level=2}
$N = 2n$ çift olsun.

1. $n \ge 2$ için $\sin x$ örneklerinin spektral türevinin tam olarak $\cos x_j$ olduğunu gösterin.
2. Hangi $k \ge 1$ tam sayıları için $\sin kx$ örneklerinin spektral türevi tam olarak $k \cos kx_j$ olur?
3. Yöntem $\sin nx$ için ne döndürür ve neden?
:::

::: exercise exr:tgi-multiply {level=2 compute=true}
`fourier` paketinin Go fonksiyonu `Multiply`'ı kullanın.

1. 10 000 basamaklı iki rastgele tam sayıyı çarpın ve çarpımı `math/big` paketiyle hesaplanan çarpımla karşılaştırın.
2. Kayan noktalı evrişimin bir elemanı ile en yakın tam sayı arasındaki en büyük uzaklığı yazdırın.
3. `Multiply` fonksiyonunun 10 000 ve 100 000 basamaklı sayılar için çalışma süresini ölçün ve okul yönteminin $O(n^2)$ maliyetiyle karşılaştırın.
:::

::: exercise exr:tgi-strip {level=3}
$f$, $2\pi$-periyodik olsun ve $\lvert \operatorname{Im} z \rvert < a$ şeridinde analitik olsun; orada $\lvert f(z) \rvert \le M$ olsun. @thm:tgi-geometric teoreminin ilk iddiası olan $\lvert c_k \rvert \le M e^{-a \lvert k \rvert}$ eşitsizliğini ispatlayın. Kenarları $[0, 2\pi]$ ve $[0, 2\pi] \mp ib$, $0 < b < a$ olan bir dikdörtgen üzerinde Cauchy teoremini kullanın.
:::

::: exercise exr:tgi-radix-3 {level=3}
$N = 3M$ olsun.

1. $F_k$ toplamını $j \bmod 3$ değerine göre ayırın ve $F_k = A_k + \omega_N^{-k} B_k + \omega_N^{-2k} C_k$ olduğunu gösterin; burada $A$, $B$ ve $C$ uzunluğu $M$ olan dönüşümlerdir.
2. $0 \le k < M$ için $F_k$, $F_{k + M}$ ve $F_{k + 2M}$ değerlerini $A_k$, $\omega_N^{-k} B_k$, $\omega_N^{-2k} C_k$ ve $\zeta = e^{-2\pi i/3}$ cinsinden yazın.
3. $N = 3^{q}$ için döndürme çarpanlarıyla yapılan çarpmaları sayın ve toplam maliyetin $O(N \log N)$ olduğunu gösterin.
:::

::: exercise exr:tgi-dct-half-length {level=3}
$g$ uzunluğu $2n$ olan gerçek bir vektör olsun ve $l = 0, \dots, n - 1$ için $z_l = g_{2l} + i g_{2l + 1}$ alın. $Z$, $E$ ve $O$ sırasıyla $z$'nin, $g$'nin çift örneklerinin ve $g$'nin tek örneklerinin uzunluğu $n$ olan dönüşümleri olsun.

1. $Z_n = Z_0$ alarak $E_k = \frac{1}{2}(Z_k + \overline{Z_{n - k}})$ ve $O_k = \frac{1}{2i}(Z_k - \overline{Z_{n - k}})$ olduğunu gösterin.
2. $g$'nin uzunluğu $2n$ olan $G$ dönüşümünün, dolayısıyla @prop:tgi-chebyshev-dct içindeki kosinüs dönüşümünün, uzunluğu $n$ olan bir karmaşık FFT ve $O(n)$ ek işleme mal olduğunu çıkarın.
:::

::: exercise exr:tgi-skew {level=3}
$D$, çift $N$ için @prop:tgi-spectral-derivative içindeki spektral türev alma matrisi olsun. @eq:tgi-spectral-matrix kullanmadan, @eq:tgi-spectral-transform denkleminden şunları ispatlayın:

1. $D$ gerçektir;
2. $D$ çarpık simetriktir, $D^{\mathsf T} = -D$;
3. $D$'nin özdeğerleri $\lvert k \rvert < N/2$ için $ik$ ve $0$'dır ve $D$'nin rankı $N - 2$'dir.
:::

::: exercise exr:tgi-gauss {level=4 source=heideman1984}
Heideman, Johnson ve Burrus'u izleyin. Gauss'un 1805'te Juno asteroidinin 12 gözleminin trigonometrik interpolasyon polinomunu, gözlemleri gruplara ayırarak nasıl hesapladığını anlatın ve yöntemini @eq:tgi-split içindeki $N = N_1 N_2$ parçalanışı olarak yazın.
:::

::: exercise exr:tgi-fft-accuracy {level=4 source=higham2002}
Higham'ı izleyin. Hatası en çok $\mu$ olan hesaplanmış döndürme çarpanlarıyla, radix-2 FFT için @eq:tgi-fft-error sınırını standart modelde ispatlayın.
:::

## Konuşalım

- Eşit aralıklı noktalar polinom interpolasyonu için en kötü seçimdir, trigonometrik interpolasyon için ise en iyisidir. İki problemin farkı nedir?
- FFT, 1965'te Fourier dönüşümünü ucuz hâle getirdi. Bugünün hangi hesapları doğrudan toplamla mümkün olmazdı?
- Örtüşme, örnekleme yapıldıktan sonra geri alınamaz. Ses kaydeden bir cihaz örneklemeden önce ne yapmalıdır?
- Küçük proje: bir haftanın saatlik sıcaklıklarını okuyan, trigonometrik interpolasyon polinomunu hesaplayan, katsayıların büyüklüğünü yazdıran ve örnekler arasındaki en yüksek sıcaklığın zamanını bulan bir Go programı yazın. Programı bilinen bir fonksiyondan üretilmiş verilerle deneyin.
