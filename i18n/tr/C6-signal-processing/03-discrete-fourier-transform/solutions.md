---
title: "Çözümler"
source: content/C6-signal-processing/03-discrete-fourier-transform/solutions.md
source_hash: "2da1270c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fftp-opening
1. Uzaklık $\frac{48\,000}{2000} = 24$ Hz'dir. $\frac{440}{24} = 18.33$ olduğundan en yakın kutu, 432 Hz'deki 18. kutudur.
2. $X[7] = 2 + i$ ve $X[5] = -4i$. Gerçek bir kayıt için $X[0]$ ve $X[4]$ gerçektir, ama değerlerini bilmezsiniz.
3. En az bir saniye, iki saniye daha iyidir. $\frac FN$ uzaklığı, birin kaydın saniye cinsinden süresine bölümüdür, dolayısıyla daha yüksek bir hız hiçbir şeyi değiştirmez.
:::

::: answer chk:fftp-windows
1. Dikdörtgen pencereyle yalnızca 10. kutu. Hann penceresiyle, @prop:fftp-cosine-windows önermesinin (c) maddesi gereğince, 9, 10 ve 11. kutular.
2. Dikdörtgen pencere. Onun ana lobu tepeden bir kutu uzakta, öbürlerininki ise iki kutu ya da daha uzakta biter. İki genlik eşitken yan loblar az zarar verir.
3. $\hat w(0) = \frac N2$ ve $N \ge 3$ için $\sum w[n]^2 = N(\frac14 + \frac18) = \frac{3N}{8}$. Gürültü bant genişliği $N \cdot \frac{3N}{8} \cdot \frac{4}{N^2} = \frac32$'dir.
:::

::: answer chk:fftp-factoring
1. $12 = 2 \cdot 2 \cdot 3$, $144$'e karşı $12 \cdot (7 + 2) = 108$ çarpma verir. Bu kadar kısa bir uzunluk için kazanç küçüktür.
2. $N = 8$'dir ve $k_2$, $0$ ya da $1$'dir. $k_2 = 1$ ve $n_1 = 1, 2, 3$ için çarpanlar $e^{-\pi i/4}$, $-i$ ve $e^{-3\pi i/4}$'tür. Öbürleri $1$'dir.
3. Daha kısa bir kaydın dönüşümünü gösterir. Kutular arasındaki uzaklık $\frac{F}{1008}$'dir ve önce bir kutunun üzerinde olan bir ton şimdi iki kutunun arasındadır. Çarpma sayısı $1008 \cdot (21 + 7 - 1) = 27\,216$'dır.
:::

::: answer chk:fftp-bluestein
1. $N = 500$ için $L \ge 999$ gerekir, dolayısıyla $L = 1024$'tür. $N = 520$ için $L \ge 1039$ gerekir, dolayısıyla $L = 2048$'dir.
2. $c = (1, e^{-\pi i/3}, e^{-4\pi i/3})$. O zaman $c[3] = e^{-3\pi i} = -1$'dir ve $N$ tek sayı olduğundan bu, $c[0]$ değildir.
3. Bluestein algoritması $L \ge 2N - 1$ uzunluğunda en az iki dönüşüm gerektirdiğinden, $2^t$ uzunluğundaki tek bir dönüşüm işin yaklaşık dörtte birini ya da daha azını gerektirir. Yuvarlama hataları da daha azdır.
:::

::: answer chk:fftp-overlap
1. Burada $M = 2$'dir. $j$ bloğu, $4j \le n \le 4j + 5$'te çıktı verir. Demek ki $j \ge 1$ için $n = 4j$ ve $n = 4j + 1$ iki katkı alır.
2. $B$ uzunluğundaki dairesel evrişim, bloğun son $M$ çıktısını ilk $M$ çıktısının üstüne koyar. Bu toplamlar birbirinden ayrılamaz.
3. $B = 4096 - 128 = 3968$ örnek, yani $0.496$ saniye.
:::

::: answer chk:fftp-toeplitz
1. Evet, $(j - k) \bmod N$ yalnızca $j - k$'ye bağlıdır. Çarpım da dolaşımlıdır: $C_c C_d x = c \circledast (d \circledast x) = (c \circledast d) \circledast x$.
2. $\hat t(\omega) = 2 - 2\cos \omega$; bu, $\omega = 0$'da $0$'dır. Demek ki $\hat t > 0$ bozulur. $C_N$'nin satırlarının toplamı $2 - 1 - 1 = 0$'dır, dolayısıyla $C_N \cdot (1, \dots, 1) = 0$'dır ve $C_N$ tekildir.
3. En çok $2K$. @eq:fftp-tail kuyruğu $0$'dır, dolayısıyla teorem her $\varepsilon > 0$ için geçerlidir.
:::

::: answer chk:fftp-rounding
1. 2 katına. Payda 1'e yakındır, dolayısıyla etkisi küçüktür.
2. Hatalar birinci mertebede toplanır. $N = 2^t$'ye bölme ikili aritmetikte kesindir, dolayısıyla sınır $2 \cdot 4.83\, u \log_2 N$'dir.
3. Hayır. $X$'in normu $N = 65\,536$'dır, dolayısıyla teorem normda $4.6 \cdot 10^{-6} \cdot 65\,536 = 0.30$'a kadar hataya izin verir.
:::

::: answer chk:fftp-periodogram
1. Parçalarda 256 örnek vardır. Ortalama $1$, standart sapma $\frac{1}{\sqrt8} = 0.354$'tür. $0$ ile katlanma frekansı arasında $127$ kutu vardır.
2. Bu kutuda $e^{-5} = 0.0067$. En büyüğü için $1 - (1 - e^{-5})^{511} = 0.968$. Demek ki böyle bir tepe, gürültünün neredeyse her zaman yaptığı şeydir.
3. Onların dağılımı başkadır: üstel dağılımın yerinde $\sigma^2 \chi^2(1)$. Bunun büyük değerlerdeki ağırlığı daha çoktur. Sinyalin sabit bir kısmı da 0. kutuda görünür.
:::

## Çözümler

::: solution exr:fftp-bin-distance
Uzaklık $\frac{44\,100}{4096} = 10.7666$ Hz, konum $\frac{440 \cdot 4096}{44\,100} = 40.87$'dir. Kayıt $\frac{4096}{44\,100} = 0.0929$ saniye sürer; bu, birin uzaklığa bölümüdür.
:::

::: solution exr:fftp-half-ones
$X[0] = 4$. $k \ne 0$ için geometrik toplam şudur:
$$ X[k] = \frac{1 - e^{-\pi i k}}{1 - e^{-\pi i k/4}} . $$
Çift sayı olan $k \ne 0$ için bu $0$'dır. Tek sayı olan $k$ için pay $2$'dir ve $\theta = \frac{\pi k}{4}$ ile $\frac{2}{1 - e^{-i\theta}} = 1 - i \cot \frac\theta2$'dir. $\cot \frac\pi8 = 1 + \sqrt2$ ve $\cot \frac{3\pi}{8} = \sqrt2 - 1$ olduğundan şu elde edilir:
$$ X = \big( 4,\ 1 - 2.4142\, i,\ 0,\ 1 - 0.4142\, i,\ 0,\ 1 + 0.4142\, i,\ 0,\ 1 + 2.4142\, i \big) . $$
$k = 1$ ve $k = 3$'teki büyüklükler $2.6131$ ve $1.0824$'tür. Kayıt, uzunluğu $4$ olan sabit kayda dört sıfır eklenmişidir. Demek ki indisi çift sayı olan elemanlar 4 uzunluğunun kutularıdır ve orada bir sabit yalnızca 0. kutuda görünür. İndisi tek sayı olanlar $\lvert \hat r \rvert$ eğrisini sıfırlarının arasında gösterir.
:::

::: solution exr:fftp-circulant
$$ C = \begin{pmatrix} 4 & 1 & 0 & 1 \\ 1 & 4 & 1 & 0 \\ 0 & 1 & 4 & 1 \\ 1 & 0 & 1 & 4 \end{pmatrix} . $$
Özdeğerler ilk sütunun dönüşümüdür: $4 + (-i)^k + i^k = 4 + 2\cos \frac{\pi k}{2}$, yani $6, 4, 2, 4$. Determinant bunların çarpımı, $192$'dir.
:::

::: solution exr:fftp-counts
$360 = 2^3 \cdot 3^2 \cdot 5$ için $360 \cdot (6 + 6 + 5 + 5) = 7920$. $1000 = 2^3 \cdot 5^3$ için $1000 \cdot (21 + 5) = 26\,000$. $1009$ asalı için $1009^2 = 1\,018\,081$. $1024 = 2^{10}$ için $1024 \cdot (20 + 9) = 29\,696$.

Kutuların tam yerleri önemli değilse 15 sıfır ekleyin ve $1024$ kullanın. $\hat x$ eğrisi aynı kalır ve onu, aralarında $\frac{F}{1024}$ olan başka noktalarda görürsünüz. 9 örnek atarsanız eğrinin kendisi biraz değişir. $1009$'un kutuları önemliyse, örneğin kayıt tam sayıda tur içerdiği için, $26\,594$ çarpmayla Bluestein algoritmasını kullanın.
:::

::: solution exr:fftp-bins
(a) $\hat x(\omega) = \sum_{n=0}^{N-1} x[n]\, e^{-in\omega}$ içinde $\omega = \frac{2\pi k}{N}$ koyun. (b) Sıfırlar toplama bir şey eklemez, dolayısıyla $Y[k] = \sum_{n=0}^{N-1} x[n]\, e^{-2\pi i kn/L}$'dir. (c) $e^{-2\pi i Nn/N} = 1$ olduğundan $X[N - k] = \sum_n x[n]\, e^{2\pi i kn/N}$'dir ve gerçek $x$ için bu, $X[k]$'nin eşleniğidir. $\frac N2$'den büyük her indis, $\frac N2$'den küçük bir $k$ için $N - k$'dir.

Ters dönüşüm $X[0], \dots, X[N-1]$'den $x$'i, $x$ de $\hat x$'i verir. @eq:fftp-kernel ile açıkça yazılırsa şu elde edilir:
$$ \hat x(\omega) = \frac1N \sum_{k=0}^{N-1} X[k]\, \hat r\big( \omega - \tfrac{2\pi k}{N} \big) . $$
Demek ki sıfır doldurmayla gelen her değer, elimizde olan $N$ değerin bir bileşimidir.
:::

::: solution exr:fftp-hann
1. $0 \le n < N$ için Hann penceresi $w[n] = \frac12 - \frac14 e^{2\pi i n/N} - \frac14 e^{-2\pi i n/N}$'dir. Bir $e^{2\pi i jn/N}$ çarpanı dönüşümde $\omega$'nın yerine $\omega - \frac{2\pi j}{N}$ koyar. Demek ki
$$ \hat w(\omega) = \tfrac12 \hat r(\omega) - \tfrac14 \hat r\big( \omega - \tfrac{2\pi}{N} \big) - \tfrac14 \hat r\big( \omega + \tfrac{2\pi}{N} \big) , $$
olur; bu, $J = 1$ ve $a_0 = a_1 = \frac12$ için @eq:fftp-cosine eşitliğidir. Aynı adım $k$ kutusunda $x[n]\, w[n]$ üzerinde $\frac12 X[k] - \frac14 X[k-1] - \frac14 X[k+1]$ verir. $e^{-2\pi i kn/N}$'nin $k$'ye göre periyodu $N$ olduğundan indisler $N$ modülünde alınır. Genel bir $J$ için her $(-1)^j a_j \cos \frac{2\pi jn}{N}$ terimini $\frac{(-1)^j a_j}{2} (e^{2\pi i jn/N} + e^{-2\pi i jn/N})$ olarak yazın ve toplayın.
2. $\ell$, $N$'nin bir katı olmadıkça $\hat r(\frac{2\pi \ell}{N})$, $0$'dır. $\hat w(\frac{2\pi k}{N})$ içindeki argümanlar için $\ell = k$ ve, $j \le J$ olmak üzere, $\ell = k \pm j$'dir. $J < k < N - J$ için bunların hepsi kesin olarak $0$ ile $N$ arasındadır, dolayısıyla bütün terimler $0$'dır.
3. $X = (N, 0, \dots, 0)$. Demek ki elemanlar 0. kutuda $\frac N2$, $1$ ve $N - 1$ kutularında $-\frac N4$'tür. Öbürlerinin hepsi $0$'dır.
:::

::: solution exr:fftp-real
$E$ ve $O$, $x[2n]$ ve $x[2n+1]$'in $\frac N2$ uzunluğundaki dönüşümleri olsun. Doğrusallık gereğince $Z = E + iO$'dur. İki kısım da gerçektir, dolayısıyla @prop:fftp-bins önermesinin (c) maddesi, indis $\frac N2$ modülünde alınmak üzere, $\overline{E[\frac N2 - k]} = E[k]$ ve $O$ için aynısını verir. Dolayısıyla $\overline{Z[\frac N2 - k]} = E[k] - iO[k]$'dir. $Z[k]$ ile toplam ve fark iki formülü verir. Son adım, $N_1 = 2$ ile @thm:fftp-cooley-tukey teoremidir: dıştaki toplamın iki terimi $E[k]$ ve $\pm e^{-2\pi i k/N} O[k]$'dir.

$x = (0, \dots, 5)$ için $z = (i, 2 + 3i, 4 + 5i)$'dir. O zaman $Z[0] = 6 + 9i$'dir, dolayısıyla örnekteki gibi $E[0] = 6$ ve $O[0] = 9$'dur. $E[1] = O[1] = -3 + \sqrt3\, i$'den $Z[1] = (-3 + \sqrt3\, i)(1 + i)$ ve $Z[2] = (-3 - \sqrt3\, i)(1 + i)$ elde ederiz ve formüller $E[1]$ ile $O[1]$'i geri verir.
:::

::: solution exr:fftp-block-length
Burada $M = 32$'dir. $\frac{L(\log_2 L + 1)}{L - 32}$ maliyeti $L = 64, 128, 256, 512$ için $14.00$, $10.67$, $10.29$ ve $10.67$'dir. $L \ge 1024$ için $\log_2 L + 1 \ge 11$'den büyüktür. Demek ki en iyisi, $B = 224$ ile $L = 256$'dır.

Gerçek çarpmalarla bu, her dönüşümde bir blok için $4 \cdot 10.29 = 41.1$'dir ve doğrudan toplamın $33$'ünden kötüdür. Tek bir dönüşümde iki blokla $20.6$'dır ve bu daha iyidir. Kısa filtreler için doğrudan toplamı yenmek zordur.
:::

::: solution exr:fftp-padding
1. $f(d)$ bu oran olsun. $0 < d < 1$ için $\log f$'nin türevi, $g(v) = v \cot v$ ile, $\pi \cot \pi d - \frac\pi N \cot \frac{\pi d}{N} = \frac1d \big( g(\pi d) - g(\tfrac{\pi d}{N}) \big)$'dir. $(0, \pi)$ üzerinde $g'(v) = \frac{\sin 2v - 2v}{2 \sin^2 v} < 0$'dır, dolayısıyla $N \ge 2$ için $g(\pi d) < g(\frac{\pi d}{N})$'dir ve $f$ azalır. $1 \le d \le \frac N2$ için $f(d) \le \frac{1}{\sin(\pi/N)} < \frac{1}{\sin(\pi/(2N))} = f(\frac12)$'dir.
2. Sıfır doldurulmuş dönüşümün $j$ elemanı, eğrinin eski kutular cinsinden $\frac{jN}{L}$ konumundaki değeridir. @prop:fftp-leakage gereğince büyüklüğü $\lvert A \rvert f(d)$'dir; burada $d$, uzunluğu $N$ olan çember üzerinde $\frac{jN}{L}$'den $p$'ye uzaklıktır ve $f(0) = N$'dir. En yakın eleman için $d \le \frac{N}{2L} \le \frac12$'dir. 1\. madde gereğince, uzaklığı daha büyük olan her eleman daha küçüktür. Demek ki en büyük eleman bir en yakın elemandır ve hata en çok $\frac{N}{2L}$ kutudur, yani $\frac{N}{2L} \cdot \frac FN = \frac{F}{2L}$'dir.
3. Eski okuma en çok $\frac{F}{2N}$, yeni okuma en çok $\frac{F}{2L}$ kadar yanlıştır. Demek ki okuma en çok $\frac{F}{2N} + \frac{F}{2L}$ kadar yer değiştirir. 440 Hz için konumlar $56.32$ ve $4 \cdot 56.32 = 225.28$'dir. Okuma 56. kutudan 225. kutuya, $437.5$ Hz'den $439.45$ Hz'e, yani $1.95$ Hz kadar yer değiştirir. Tonumuz karmaşık bir ton değil, bir kosinüstür, ama $-440$ Hz'deki kısım burada küçüktür ve program aynı kutuları bulur.
:::

::: solution exr:fftp-noise-bandwidth
1. $\mathbb{E}\, \lvert Y[k] \rvert^2 = \sum_{n,m} w[n]\, w[m]\, \mathbb{E}(x[n]\, x[m])\, e^{-2\pi i k(n-m)/N}$'dir. Beyaz gürültü için beklenen değer $n = m$ iken $\sigma^2$, aksi durumda $0$'dır.
2. Ton $Y[k] = A \sum_n w[n]$ verir. Oran, $b = \frac{N \sum w[n]^2}{(\sum w[n])^2}$ ile, $\frac{A^2 (\sum w[n])^2}{\sigma^2 \sum w[n]^2} = \frac{A^2 N}{\sigma^2 b}$'dir.
3. Cauchy-Schwarz eşitsizliği gereğince $(\sum_n w[n] \cdot 1)^2 \le N \sum_n w[n]^2$'dir, dolayısıyla $b \ge 1$'dir. Eşitlik yalnızca $w$, $0, \dots, N - 1$ üzerinde sabitse sağlanır; bu, bir çarpan farkıyla dikdörtgen penceredir. Hann penceresi için $b = 1.5$ ve $10 \log_{10} 1.5 = 1.76$ dB'dir. Demek ki tonun gürültüden yüksekliği $1.76$ dB daha azdır. Bu, alçak yan lobların bedelidir.
:::

::: solution exr:fftp-toeplitz-product
(a) $(Cx)[j] = \sum_k c[(j - k) \bmod N]\, x[k] = (c \circledast x)[j]$'dir. $x[k] = e^{2\pi i k\ell/N}$ vektörü için $n = (j - k) \bmod N$ koyun. $k$, $0, \dots, N - 1$ değerlerini dolaşırken $n$ de bunları dolaşır ve $x[k] = e^{2\pi i (j - n)\ell/N}$'dir. Demek ki $(Cx)[j] = e^{2\pi i j\ell/N} \sum_n c[n]\, e^{-2\pi i n\ell/N}$'dir ve toplam, $c$'nin dönüşümünün $\ell$ elemanıdır.

(b) $L - N + 1 \ge N$ olduğundan $0, \dots, N - 1$ ve $L - N + 1, \dots, L - 1$ yerleri birbirinden farklıdır. Demek ki $c$ iyi tanımlıdır. $0 \le j, k < N$ olsun. $j \ge k$ ise dolaşımlı matrisin elemanı $c[j - k] = t[j - k]$'dir. $j < k$ ise $c[L - (k - j)] = t[-(k - j)] = t[j - k]$'dir. Demek ki blok $T$'dir. $(x, 0)$ ile çarpımda yalnızca ilk $N$ sütun hesaba katılır ve ilk $N$ satır $Tx$'i verir.

(a)'daki $N$ vektör $\mathbb{C}^N$'nin bir tabanıdır ve $c$'ye bağlı değildir. Bu tabanda bütün dolaşımlı matrisler köşegendir ve köşegen matrisler birbirleriyle değişmelidir. $C$ tersinirse hiçbir özdeğer $0$ değildir. $d$, dönüşümünün elemanları birin özdeğerlere bölümleri olan sinyal olsun. $d$'nin dolaşımlı matrisi bu tabanda terstir, dolayısıyla $C^{-1}$'dir.
:::

::: solution exr:fftp-rotation
@thm:independence-product-density gereğince $Z$'nin ortak yoğunluğu $f(z) = (2\pi)^{-N/2} e^{-\lVert z \rVert^2/2}$'dir. $z \mapsto Qz$ dönüşümünün tersi, $\lvert \det Q^{\mathsf T} \rvert = 1$ ve $\lVert Q^{\mathsf T} y \rVert = \lVert y \rVert$ olan $y \mapsto Q^{\mathsf T} y$'dir. @prop:cvar-density gereğince $QZ$'nin yoğunluğu $f(Q^{\mathsf T} y) = f(y)$'dir. Bu yine $N$ standart normal yoğunluğun çarpımıdır, dolayısıyla $QZ$'nin bileşenleri bağımsız ve standart normaldir.

İşaretler için $U = \frac{Z_1 + Z_2}{\sqrt2}$ ve $V = \frac{Z_1 - Z_2}{\sqrt2}$ olsun. $Z_1 = Z_2$ ise $V = 0$ ve $\lvert U \rvert = \sqrt2$'dir. Aksi durumda $U = 0$ ve $\lvert V \rvert = \sqrt2$'dir. Demek ki $\mathbb{P}(U = 0, V = 0) = 0$'dır, oysa $\mathbb{P}(U = 0)\, \mathbb{P}(V = 0) = \frac14$'tür. Bunlar ilişkisizdir, ama bağımsız değildir.
:::

::: solution exr:fftp-largest-ordinate
1. Maksimum, ancak ve ancak $m$ ordinatın hepsi en çok $s\sigma^2$ ise en çok $s\sigma^2$'dir. Ordinatlar bağımsızdır ve @thm:fftp-periodogram gereğince her biri $\mathbb{P}(I[k] \le s\sigma^2) = 1 - e^{-s}$ eşitliğini sağlar. Demek ki olasılık $(1 - e^{-s})^m$'dir ve @eq:fftp-largest bunun tümleyenidir. Bu, $s = 0$'daki $1$'den $0$'a sürekli ve kesin olarak azalır. $1 - (1 - e^{-s})^m = \alpha$'yı çözün: $e^{-s} = 1 - (1 - \alpha)^{1/m}$.
2. Büyük $m$ için pozitif olan $s = \log m + v$ için $e^{-s} = \frac{e^{-v}}{m}$'dir. Ayrıca $\big( 1 - \frac{e^{-v}}{m} \big)^m \to e^{-e^{-v}}$'dir.
3. $1 - e^{-e^{-v}} = 0.05$ koyun. O zaman $v = -\log(-\log 0.95) = 2.970$ ve $\log 511 = 6.236$'dır. Toplam $9.207$'dir ve yazılan bütün basamaklarda kesin değere eşittir.
:::

::: solution exr:fftp-toeplitz-inverse
$t[0] = 1$, $t[\pm 1] = \frac12$ ve $t[\pm 2] = 0$ alın. O zaman şunlar geçerlidir:
$$ T = \begin{pmatrix} 1 & \frac12 & 0 \\ \frac12 & 1 & \frac12 \\ 0 & \frac12 & 1 \end{pmatrix} , \qquad T^{-1} = \frac12 \begin{pmatrix} 3 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 3 \end{pmatrix} . $$
Kontrol etmek için çarpın: $T$'nin birinci satırı ile $T^{-1}$'in birinci sütununun çarpımı $\frac12 (3 - 1) = 1$'dir ve öbür çarpımlar da bu kadar basittir. $T^{-1}$'in köşegeni sabit değildir.

$J$, elemanların sırasını tersine çeviren matris olsun: $j + k = N - 1$ için $J_{jk} = 1$, aksi durumda $0$. O zaman $J^2 = I$ ve $(JT^{\mathsf T}J)_{jk} = T_{N-1-k,\, N-1-j} = t[j - k] = T_{jk}$'dir. Tersleri alın: $S = J S^{\mathsf T} J$; bu, iddiadır. Demek ki ters, $T$'nin bir simetrisini, ikinci köşegene göre yansımayı korur.
:::

::: solution exr:fftp-rader
1. $k = 0$ için eleman, $x$'in toplamıdır. $k = g^r$ için, $n \ne 0$ olan terimler, kuvvetler $p$ modülünde alınarak, $n = g^{-q}$, $0 \le q \le p - 2$ ile sıralanabilir. $kn$ üssü, $p$ modülünde $g^{r - q}$'dur. Demek ki
$$ X[g^r] = x[0] + \sum_{q=0}^{p-2} x[g^{-q}]\, e^{-2\pi i g^{r-q}/p} = x[0] + (a \circledast b)[r] , $$
olur; burada $a[q] = x[g^{-q}]$ ve $b[q] = e^{-2\pi i g^q/p}$'dir. Fermat teoremi gereğince ikisinin de $q$'ya göre periyodu $p - 1$'dir.
2. $2$'nin $5$ modülündeki kuvvetleri $1, 2, 4, 3$, $2^{-1} = 3$'ünkiler $1, 3, 4, 2$'dir. Demek ki $w = e^{-2\pi i/5}$ ile $a = (1, 3, 4, 2)$ ve $b = (w, w^2, w^4, w^3)$'tür. $r = 0$ için, @ex:fftp-length-five örneğindeki gibi, $a[0] b[0] + a[1] b[3] + a[2] b[2] + a[3] b[1] = w + 3w^3 + 4w^4 + 2w^2 = -2.5 + 3.4410\, i$ elde ederiz.
3. Evrişimin uzunluğu $p - 1$'dir ve bu, $p \ge 5$ için hiçbir zaman asal değildir. $p = 257$ ya da $1008 = 2^4 \cdot 3^2 \cdot 7$ olan $p = 1009$ için olduğu gibi, $p - 1$'in yalnızca küçük çarpanları varsa, @alg:fftp-mixed ile $p - 1$ uzunluğunda iki dönüşüm yeter. Bunlar Bluestein'ın $L \ge 2p - 1$ uzunluğundan kısadır. $p - 1$'in büyük bir asal çarpanı varsa, örneğin $p'$ asal olmak üzere $p = 2p' + 1$ ise, bu evrişime de sıfır doldurulur ya da Bluestein algoritması kullanılır.
:::

::: solution exr:fftp-split-radix
1. @eq:fftp-dft toplamını, $n$'nin $4$ modülündeki kalanına göre, çift sayı olan iki kalanı birlikte tutarak ayırın: $X[k] = E[k] + w^k A[k] + w^{3k} B[k]$; burada $k$'ye göre $E$'nin periyodu $\frac N2$, $A$ ile $B$'nin periyodu $\frac N4$'tür. Bu, birinci formüldür. $k + \frac N2$ için hem $w^k$ hem $w^{3k}$ işaret değiştirir. $k + \frac N4$ için bunlar $w^{N/4} = -i$ ve $w^{3N/4} = i$ çarpanlarını alır, dolayısıyla $S$, $-iD$ olur. $k + \frac{3N}{4}$ için çarpanlar $i$ ve $-i$'dir.
2. Her $k$ için döndürme çarpanlarıyla iki çarpma, yani $12$ işlem ve altı karmaşık toplama, yani $12$ işlem vardır: $S$, $D$ ve dört çıktı. $i$ ile çarpma iki sayının yerini değiştirir ve hiçbir şeye mal olmaz. $k$'nin $\frac N4$ değeri için bu $6N$'dir. $k = 0$'da iki çarpma bedavadır; bu, $12$ tasarruf eder. $k = \frac N8$'de çarpanlar, her biri dört işlemli $\frac{1 - i}{\sqrt2}$ ve $\frac{-1 - i}{\sqrt2}$'dir; bu, $4$ tasarruf eder. Bu, $N \ge 8$ için özyinelemeyi verir. Başlangıç değerleri $T(1) = 0$, $T(2) = 4$ ve $T(4) = T(2) + 2T(1) + 24 - 12 = 16$'dır. Formül $N = 2$ ve $N = 4$ için $4$ ve $16$ verir. $\frac N2$ ve $\frac N4$ için geçerliyse, $t = \log_2 N$ ile şu elde edilir:
$$ T(N) = \big( 2N(t-1) - 3N + 8 \big) + 2 \big( N(t-2) - \tfrac{3N}{2} + 8 \big) + 6N - 16 = 4Nt - 6N + 8 . $$
3. İki kez uygulanan 2 tabanı, $B$'nin örneklerini önce $w^{2k}$ ile, sonra $w^k$ ile çarpar. Bölünmüş taban ikisini $w^{3k}$ ile tek bir çarpmaya koyar. İndisi çift sayı olan kısımda bu adımda döndürme çarpanı yoktur, dolayısıyla orada 2 tabanı zaten daha iyi seçimdir.
:::

::: solution exr:fftp-toeplitz-steps
Program, `examples/C6/fft/toeplitz.go` içindeki `SolveToeplitz`'dir. $T_N$ ile çarpımlar için $L = 2N$ alır. Adım sayıları ön koşullandırıcı olmadan yaklaşık $40$, $92$ ve $144$, Strang'ın matrisiyle $3$, $3$ ve $2$'dir. Yuvarlamanın yalın eşlenik gradyanlar üzerinde etkisi olduğundan, ilk üçü başka bir makinede bir ya da iki değişebilir.

$t[k] = \frac{1}{1 + k^2}$ için elemanların toplamı sonludur ve $[0, 2\pi]$ üzerindeki $\hat t(\omega) = \frac{\pi \cosh(\pi - \omega)}{\sinh \pi}$'nin minimumu $\omega = \pi$'de $\frac{\pi}{\sinh \pi} = 0.272$, maksimumu $0$'da $\pi \coth \pi = 3.153$'tür. Demek ki koşul sayısı $11.6$'nın altında kalır. İki sayı da sınırlı kalır: ön koşullandırıcı olmadan yaklaşık $26$, $32$ ve $32$ adım, onunla üç uzunluğun hepsi için $5$. Koşul sayısı baştan küçük olduğunda ön koşullandırıcı daha az kazandırır.
:::

::: solution exr:fftp-lean
Lemma, birinci ifadedir. İkincisi onu iki kez kullanır.

```lean
import Mathlib

theorem fftp_dft_dft (N : ℕ) [NeZero N] (x : ZMod N → ℂ) :
    ZMod.dft (ZMod.dft x) = fun n ↦ (N : ℂ) • x (-n) :=
  ZMod.dft_dft x

theorem fftp_dft_four (N : ℕ) [NeZero N] (x : ZMod N → ℂ) :
    ZMod.dft (ZMod.dft (ZMod.dft (ZMod.dft x))) = fun n ↦ (N : ℂ) ^ 2 • x n := by
  rw [ZMod.dft_dft, ZMod.dft_dft]
  funext n
  simp [pow_two, mul_assoc]
```

$\lambda$, dönüşümün bir özdeğeriyse $\lambda^4 = N^2$'dir. Demek ki $\lambda$; $\sqrt N$, $-\sqrt N$, $i\sqrt N$ ve $-i\sqrt N$ sayılarından biridir.
:::
