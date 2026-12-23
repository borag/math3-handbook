---
title: "Alıştırmalar"
source: content/C6-signal-processing/03-discrete-fourier-transform/exercises.md
source_hash: "a0cd7910"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fftp-bin-distance {level=1}
Bir kayıtta $44\,100$ Hz'de $4096$ örnek vardır. Kutular arasındaki uzaklık nedir? $440$ Hz'lik bir ton hangi konumdadır? Kayıt kaç saniye sürer?
:::

::: exercise exr:fftp-half-ones {level=1}
$(1, 1, 1, 1, 0, 0, 0, 0)$'ın dönüşümünü hesaplayın. Hangi elemanlar $0$'dır ve $N = 4$ için @eq:fftp-kernel eğrisi hakkında ne söylerler?
:::

::: exercise exr:fftp-circulant {level=1}
İlk sütunu $(4, 1, 0, 1)$ olan dolaşımlı matrisi yazın. Özdeğerlerini ve determinantını bulun.
:::

::: exercise exr:fftp-counts {level=1}
$N = 360$, $1000$, $1009$ ve $1024$ için karışık tabanlı dönüşümün çarpma sayısını @eq:fftp-cost ile bulun. $1009$ örneğiniz var ve bazılarını atabilir ya da sıfır ekleyebilirsiniz. Ne yaparsınız ve spektrumda ne değişir?
:::

::: exercise exr:fftp-bins {level=2}
@prop:fftp-bins önermesini ispatlayın. Sonra $X[0], \dots, X[N-1]$ değerlerinin $\hat x$ eğrisinin bütününü belirlediğini, dolayısıyla sıfır doldurmanın hiçbir bilgi eklemediğini gösterin.
:::

::: exercise exr:fftp-hann {level=2}
@prop:fftp-cosine-windows önermesini ispatlayın.

1. Hann penceresini $e^{\pm 2\pi i n/N}$ ile yazın ve onun için (a) ile (c)'yi bulun. Genel durum aynıdır.
2. (b)'yi @eq:fftp-kernel çekirdeğinin sıfırlarından ispatlayın.
3. Hann penceresini sabit $x[n] = 1$ kaydına uygulayın. Hangi kutular $0$ değildir?
:::

::: exercise exr:fftp-real {level=2}
@prop:fftp-real önermesini ispatlayın. Sonra onu $x = (0, 1, 2, 3, 4, 5)$ ile test edin ve @ex:fftp-length-six örneğiyle karşılaştırın.
:::

::: exercise exr:fftp-block-length {level=2}
Bir filtrenin $33$ katsayısı vardır. 2'nin @eq:fftp-block-cost değerini en küçük yapan kuvvetini bulun ve 2'nin daha büyük hiçbir kuvvetinin daha iyi olmadığını ispatlayın. Tek bir dönüşümde bir blok ve iki blok için, gerçek çarpmalarla, doğrudan toplamla karşılaştırın.
:::

::: exercise exr:fftp-padding {level=2}
Karmaşık bir tonun $N$ uzunluğundaki bir kayıttaki konumu $p$'dir. $L \ge N$ uzunluğuna kadar sıfırlar ekliyor ve frekansı en büyük elemandan okuyoruz.

1. $\frac{\lvert \sin \pi d \rvert}{\sin(\pi d/N)}$'nin $0 < d < 1$ için azaldığını ve $1 \le d \le \frac N2$ için $d = \frac12$'dekinden küçük olduğunu gösterin.
2. Okumanın hatasının en çok $\frac{F}{2L}$ olduğunu çıkarın.
3. Okuma, $L = N$'ye göre en çok ne kadar yer değiştirebilir? 440 Hz'lik tonumuz için $L = 4096$ ile ne olur?
:::

::: exercise exr:fftp-noise-bandwidth {level=2}
$x[n]$, varyansı $\sigma^2$ olan beyaz gürültü, $w$ da $N$ uzunluğunda bir pencere fonksiyonu olsun.

1. $w[n]\, x[n]$'nin $Y$ dönüşümü için her $k$'de $\mathbb{E}\, \lvert Y[k] \rvert^2 = \sigma^2 \sum_n w[n]^2$ olduğunu gösterin.
2. Bir $A e^{2\pi i kn/N}$ tonu $k$ kutusunun üzerindedir. Bunun $\lvert Y[k] \rvert^2$ değerinin gürültüye oranının, $b$, @sec:fftp-windows kısmındaki gürültü bant genişliği olmak üzere, $\frac{A^2 N}{\sigma^2 b}$ olduğunu gösterin.
3. $b \ge 1$ olduğunu gösterin. Ne zaman $b = 1$'dir? Hann penceresi için $b$'yi desibel cinsinden hesaplayın.
:::

::: exercise exr:fftp-toeplitz-product {level=3}
@prop:fftp-toeplitz-product önermesini ispatlayın. Sonra bütün $N \times N$ dolaşımlı matrislerin birbirleriyle değişmeli olduğunu ve tersinir bir dolaşımlı matrisin tersinin dolaşımlı olduğunu gösterin.
:::

::: exercise exr:fftp-rotation {level=3}
@lem:fftp-rotation lemmasını yoğunluklarla (@prop:cvar-density) ispatlayın. Sonra lemmanın normal dağılımı gerektirdiğini gösterin: $Z_1$ ve $Z_2$ bağımsız olsun ve her biri $\frac12$'şer olasılıkla $\pm 1$ olsun; $\frac{Z_1 + Z_2}{\sqrt2}$ ve $\frac{Z_1 - Z_2}{\sqrt2}$'ye bakın.
:::

::: exercise exr:fftp-largest-ordinate {level=3}
1. @prop:fftp-largest-ordinate önermesini ispatlayın.
2. Her gerçek $v$ için, $m \to \infty$ iken $\mathbb{P}(\max I[k] > (\log m + v)\, \sigma^2) \to 1 - e^{-e^{-v}}$ olduğunu gösterin.
3. 2\. madde $m = 511$ ve $\alpha = 0.05$ için ne verir? $9.207$ ile karşılaştırın.
:::

::: exercise exr:fftp-toeplitz-inverse {level=3}
Boyutu $3 \times 3$ olan ve tersi Toeplitz matrisi olmayan, tersinir bir simetrik Toeplitz matrisi bulun. Sonra herhangi bir $N$ boyutundaki tersinir bir Toeplitz matrisinin $S$ tersinin $S_{jk} = S_{N-1-k,\, N-1-j}$ eşitliğini sağladığını gösterin.
:::

::: exercise exr:fftp-rader {level=4 source=rader1968}
$p$, 2'den farklı bir asal ve $g$, $p$ modülünde bir ilkel kök olsun; yani $g^0, \dots, g^{p-2}$ kuvvetleri, $p$ modülünde, bir sırayla $1, \dots, p - 1$ sayıları olsun.

1. @eq:fftp-dft içinde $n = g^{-q}$ ve $k = g^r$ koyun ve $X[g^r] - x[0]$'ın $p - 1$ uzunluğunda bir dairesel evrişim olduğunu gösterin.
2. $p = 5$, $g = 2$ ve $x = (0, 1, 2, 3, 4)$ için evrişimin iki sinyalini yazın ve $X[1]$'i hesaplayın.
3. Bu, hangi asallar için @alg:fftp-bluestein algoritmasından daha iyidir? Rader'in evrişimi nasıl hesapladığını kaynakta okuyun.
:::

::: exercise exr:fftp-split-radix {level=4 source=duhamelhollmann1984}
$N = 2^t \ge 8$ olsun. $E$, $x[2n]$'nin; $A$, $x[4n + 1]$'in; $B$, $x[4n + 3]$'ün dönüşümü olsun.

1. $w = e^{-2\pi i/N}$, $S = w^k A[k] + w^{3k} B[k]$ ve $D = w^k A[k] - w^{3k} B[k]$ ile, $0 \le k < \frac N4$ için $X[k] = E[k] + S$, $X[k + \frac N2] = E[k] - S$, $X[k + \frac N4] = E[k + \frac N4] - iD$ ve $X[k + \frac{3N}{4}] = E[k + \frac N4] + iD$ olduğunu gösterin.
2. Gerçek işlemleri @sec:fftp-factoring kısmındaki gibi sayın. $T(N) = T(\frac N2) + 2T(\frac N4) + 6N - 16$ olduğunu gösterin ve $T(N) = 4N \log_2 N - 6N + 8$ sonucunu çıkarın.
3. Tasarrufun nereden geldiğini sözcüklerle açıklayın.
:::

::: exercise exr:fftp-toeplitz-steps {level=2 compute=true}
Elemanları $0.9^{\lvert j-k \rvert}$ olan $T_N x = b$ sistemini $N = 64$, $256$ ve $1024$ için, çarpımları dönüşümlerle hesaplayarak, @alg:pcd-pcg ile çözün. $b = (1, \dots, 1)$ alın ve $10^{-10}$ bağıl artığında durun. Ön koşullandırıcı olmadan ve Strang'ın matrisiyle adım sayılarını yazdırın. Sonra $\frac{1}{1 + \lvert j - k \rvert^2}$ elemanlarını deneyin.
:::

::: exercise exr:fftp-lean {level=2 lean=true}
Mathlib'de `x : ZMod N → ℂ`'nin dönüşümü, çarpansız @eq:fftp-dft toplamı olan `ZMod.dft x`'tir. Dönüşümün dönüşümünün $N\, x[-n]$ olduğunu, `ZMod.dft_dft` lemmasıyla, Lean'de ispatlayın. Art arda dört dönüşümün $N^2 x$ verdiğini çıkarın. Dönüşümün matrisinin olası özdeğerleri nelerdir?
:::

::: lean exr:fftp-lean
:::

## Konuşalım

- Bir arkadaşınız bir kayda, uzunluğu 16 katına çıkana kadar sıfırlar ekliyor ve şöyle diyor: “Artık çözünürlüğüm 16 kat daha iyi.” Bu cümlede ne doğrudur, ne değildir?
- Gürültü kaydınız düzensiz bir periodogram veriyor. Birisi bir saat daha kayıt yapmayı öneriyor. Bu ne zaman yardım eder ve analizde neyi değiştirmeniz gerekir?
- Proje: bir çalgının ya da sesinizin uzatılan bir notasını birkaç saniye boyunca kaydedin. Bir pencere ve bir uzunluk seçin, en büyük tepelerin frekanslarını bulun ve hangi tepelerin, aynı odada alınmış sessiz bir kaydın gürültüsünün üzerine çıktığını @prop:fftp-largest-ordinate ile test edin.
