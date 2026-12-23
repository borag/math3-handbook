---
title: "Bir spektrumdaki gürültü"
source: content/C6-signal-processing/03-discrete-fourier-transform/08-fftp-periodogram.md
source_hash: "9a1b93b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek bir kayıtta gürültü vardır ve gürültünün de bir spektrumu vardır. Bu neye benzer ve içindeki bir tepe ne zaman bir tondur?

::: definition def:fftp-periodogram (Periodogram)
$x[0], \dots, x[N-1]$, dönüşümü $X$ olan gerçek bir kayıt olsun. Bunun **periodogram**ı şu listedir:
$$ I[k] = \frac{1}{N} \lvert X[k] \rvert^2 , \qquad 0 \le k \le \tfrac N2 . $$
$I[k]$ sayıları onun [ordinatları]{.idx}dır.
:::

::: lean def:fftp-periodogram
:::

$\frac1N$ çarpanıyla $I[k]$'nin gürültü için büyüklüğü $N$'ye bağlı değildir. $x[n]$'ler, varyansı $\sigma^2$ olan beyaz gürültü olsun. O zaman $\mathbb{E}\, \lvert X[k] \rvert^2 = \sum_{n, m} \mathbb{E}(x[n]\, x[m])\, e^{-2\pi i k(n - m)/N} = N\sigma^2$'dir, çünkü yalnızca $n = m$ olan terimler kalır. Demek ki her kutuda $\mathbb{E}\, I[k] = \sigma^2$'dir. $I[k]$'nin dağılımı için varyanstan fazlası gerekir. [Gauss beyaz gürültüsü]{.idx} alıyoruz: $x[n]$'ler bağımsızdır ve dağılımları $\mathcal{N}(0, \sigma^2)$'dir.

::: lemma lem:fftp-rotation (Döndürülmüş normal vektörler)
$Z = (Z_1, \dots, Z_N)$'nin bileşenleri bağımsız ve standart normal olsun, $Q$ da $N \times N$ bir ortogonal matris olsun. O zaman $QZ$'nin bileşenleri yine bağımsız ve standart normaldir.
:::

::: lean lem:fftp-rotation
:::

Bunu @exr:fftp-rotation alıştırmasında ispatlarsınız. Nedeni, ortak yoğunluğun yalnızca orijine uzaklığa bağlı olmasıdır.

::: theorem thm:fftp-periodogram (Gauss beyaz gürültüsünün periodogramı) {lean="none: the independence and the exponential laws of the periodogram ordinates need the rotation of a Gaussian vector and the chi-squared law with two degrees, which Mathlib does not combine"}
$N$ çift sayı olsun ve $x[0], \dots, x[N-1]$ bağımsız, dağılımları $\mathcal{N}(0, \sigma^2)$, $\sigma > 0$, olsun. O zaman şunlar geçerlidir:

(a) $\frac N2 + 1$ tane $I[0], \dots, I[\frac N2]$ ordinatı bağımsızdır;

(b) $0 < k < \frac N2$ için $I[k]$ ordinatının dağılımı, ortalaması $\sigma^2$ olan üstel dağılımdır, dolayısıyla $s \ge 0$ için $\mathbb{P}(I[k] > s\sigma^2) = e^{-s}$'dir ve varyansı $\sigma^4$'tür;

(c) $I[0]$ ve $I[\frac N2]$'nin dağılımı, $Y$'nin dağılımı $\chi^2(1)$ olmak üzere, $\sigma^2 Y$'nin dağılımıdır. Ortalama $\sigma^2$, varyans $2\sigma^4$'tür.
:::

::: proof
$0 \le k < N$ için $e^{2\pi i jk/N}$ vektörleri $\mathbb{C}^N$'de diktir ve normlarının karesi $N$'dir (@prop:cip-dft-unitary). Gerçek ve sanal kısımları alın. Elemanları
$$ \tfrac{1}{\sqrt N} , \quad \tfrac{(-1)^n}{\sqrt N} , \quad \sqrt{\tfrac 2N} \cos \tfrac{2\pi kn}{N} , \quad \sqrt{\tfrac 2N} \sin \tfrac{2\pi kn}{N} \qquad \big( 0 < k < \tfrac N2 \big) $$ {#eq:fftp-real-basis}
olan $N$ gerçek vektör, $\mathbb{R}^N$'nin bir ortonormal tabanıdır. Örneğin üstel sayıların vektörü $e_k$ ile gösterilirse $\cos$, $\frac12 (e_k + e_{N-k})$'dir ve normunun karesi $\frac14 (N + N) = \frac N2$'dir. Listedeki, $k$'leri farklı olan vektörler farklı üstel sayılar kullanır, dolayısıyla diktirler. Aynı $k$'nin kosinüsü ve sinüsü için $(e_k + e_{N-k}) \perp (e_k - e_{N-k})$'yi kullanın.

$Q$, satırları bunlar olan ortogonal matris ve $Z = \frac1\sigma Qx$ olsun. @lem:fftp-rotation gereğince $Z$'nin bileşenleri bağımsız ve standart normaldir. Bunlara, @eq:fftp-real-basis içindeki sırayla $A_0$, $A_{N/2}$, $A_k$ ve $B_k$ deyin. O zaman $X[0] = \sigma \sqrt N A_0$, $X[\frac N2] = \sigma \sqrt N A_{N/2}$ ve $X[k] = \sigma \sqrt{\frac N2}\, (A_k - i B_k)$'dir. Demek ki şu geçerlidir:
$$ I[0] = \sigma^2 A_0^2 , \qquad I[\tfrac N2] = \sigma^2 A_{N/2}^2 , \qquad I[k] = \frac{\sigma^2}{2} \big( A_k^2 + B_k^2 \big) . $$ {#eq:fftp-ordinates}
Farklı ordinatlar $Z$'nin farklı bileşenlerini kullanır ve yoğunlukları olan bağımsız değişkenlerin ayrı gruplarının fonksiyonları bağımsızdır (@prop:jd-functions-independent, ispatından sonraki notla birlikte). Bu, (a)'dır. $A_k^2 + B_k^2$ toplamının dağılımı $\chi^2(2)$, yani ortalaması 2 olan üstel dağılımdır (@def:cl-chi-squared). Yarısının ortalaması 1'dir. Bu, @prop:cl-exponential-moments önermesinden gelen varyansla (b)'yi, $\chi^2(1)$'in 1 ortalaması ve 2 varyansıyla (c)'yi verir.
:::

(b)'deki dağılımda $N$ sayısı görünmez. Uzunluğu 16 katı olan bir kayıtta ordinatların sayısı da 16 katıdır ve her biri önceki kadar belirsizdir: standart sapması ortalamasına eşittir. Daha uzun bir kayıt, gürültünün spektrumunu daha pürüzsüz yapmaz (@fig:fftp-periodogram).

## Ortalama almak

Pürüzsüz bir spektrum elde etmek için çözünürlükten vazgeçeriz. Kaydı $N$ uzunluğunda $K$ parçaya kesin ve periodogramlarının ortalamasını alın.

::: proposition prop:fftp-averaging (Ayrık parçaların ortalamaları) {lean="none: the mean and variance of an averaged periodogram need the laws of thm:fftp-periodogram, which the Lean files do not state"}
$x[0], \dots, x[KN - 1]$ bağımsız ve dağılımları $\mathcal{N}(0, \sigma^2)$ olsun, $N$ çift sayı olsun. $I_j$, $x[jN], \dots, x[jN + N - 1]$ parçasının periodogramı ve $P[k] = \frac1K \sum_{j=0}^{K-1} I_j[k]$ olsun. $0 < k < \frac N2$ için $P[k]$ sayısının ortalaması $\sigma^2$, varyansı $\frac{\sigma^4}{K}$'dir ve $\frac{2K}{\sigma^2} P[k]$'nin dağılımı $\chi^2(2K)$'dir.
:::

::: proof
Parçaların ortak örneği yoktur, dolayısıyla aynı olgu gereğince $I_0[k], \dots, I_{K-1}[k]$ bağımsızdır ve @thm:fftp-periodogram gereğince her birinin ortalaması $\sigma^2$, varyansı $\sigma^4$'tür. @thm:variance-of-sum gereğince toplamın varyansı $K\sigma^4$'tür ve $\frac1K$ çarpanı $\frac{\sigma^4}{K}$ verir. @eq:fftp-ordinates gereğince $\frac{2K}{\sigma^2} P[k]$, bağımsız $2K$ standart normal değişkenin karelerinin toplamıdır.
:::

Bir pencereyle, her parçanın uçlarındaki örnekler neredeyse hiç hesaba katılmaz. Bu yüzden Welch 1967'de parçaların örtüşmesine izin vermeyi önerdi. Her biri bir pencereyle alınan, örtüşen parçaların periodogramlarının ortalamasına **Welch yöntemi** (Welch's method) denir.

::: algorithm alg:fftp-welch (Welch yöntemi)
Girdi: bir $x$ kaydı, $N$ uzunluğunda bir $w$ penceresi, $1 \le S \le N$ olan bir $S$ adımı.

1. $U \leftarrow \sum_n w[n]^2$ ve $0 \le k \le \frac N2$ için $P[k] \leftarrow 0$
2. $x[jS], \dots, x[jS + N - 1]$ parçası kaydın içinde olduğu sürece her $j = 0, 1, \dots, K - 1$ için
3. | $X \leftarrow$ $w[n]\, x[jS + n]$, $0 \le n < N$, sinyalinin dönüşümü
4. | $P[k] \leftarrow P[k] + \lvert X[k] \rvert^2$
5. $\frac{P[k]}{KU}$'yu döndürün
:::

```go file=examples/C6/fft/periodogram.go region=welch
N, K := len(w), 0.0
P := make([]float64, N/2+1)
for s := 0; s+N <= len(x); s += step {
    X := Mixed(complexes(Times(x[s:s+N], w), N))
    for k := range P {
        P[k] += real(X[k])*real(X[k]) + imag(X[k])*imag(X[k])
    }
    K++
}
for k := range P {
    P[k] /= K * dot(w, w)
}
return P
```

Beyaz gürültü için $U$'ya bölme, ortalamayı yine $\sigma^2$ yapar (@exr:fftp-noise-bandwidth). $S = N$ ve dikdörtgen pencereyle bu, @prop:fftp-averaging önermesidir. $S < N$ ile parçalar örnekleri paylaşır, ordinatları bağımlıdır ve önerme uygulanamaz. Hann penceresi ve $S = \frac N2$ için bağımlılık zayıftır. Böyle 15 parçalı simülasyonumuzda varyans, spektrumun uçlarından uzakta, yaklaşık $1.05 \cdot \frac{\sigma^4}{15}$'tir. Aynı kayıtta yalnızca 8 ayrık parça vardır. Demek ki örtüşme varyansı neredeyse yarıya indirir.

::: figure fig:fftp-periodogram {fig=c6-fftp-periodogram width=1}
$\sigma = 1$ olan beyaz gürültü. Solda: 256 örneğin periodogramı. Ortada: 4096 örneğinki; ordinatlar daha çoktur, ama saçılma daha az değildir. Sağda: aynı 4096 örnekten alınan, her biri 256 örneklik 16 ayrık parçanın periodogramlarının ortalaması. Yatay eksen, örnekleme hızının bir kesri olarak frekanstır. Kesikli doğru, bütün ordinatların $\sigma^2 = 1$ ortalamasıdır.
:::

## Bir ton var mı?

$0 < k < \frac N2$ olan bir $k$ kutusundaki, genliği $A$ olan saf bir ton, $I[k]$'nin ortalamasını $\frac{A^2 N}{4}$ kadar yükseltir. Bu terim $N$ ile büyür, gürültü ise büyümez. Demek ki daha uzun bir kayıt, bir tonu bulmaya gerçekten yardım eder. Ama bir tepe ne kadar yüksek olmalıdır? Belirli bir ordinat $3.00\, \sigma^2$'yi $0.05$ olasılıkla aşar. 511 ordinatın arasında bazıları bunu neredeyse kesinlikle yapacaktır, bu yüzden en büyüğünü sormamız gerekir.

::: proposition prop:fftp-largest-ordinate (En büyük ordinat) {lean="none: the law of the largest ordinate needs the independence and the exponential laws of thm:fftp-periodogram, which the Lean files do not state"}
$x$, @thm:fftp-periodogram teoremindeki gibi olsun, $m = \frac N2 - 1 \ge 1$ ve $\sigma^2$ bilinsin. $s \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\Big( \max_{0 < k < N/2} I[k] > s \sigma^2 \Big) = 1 - (1 - e^{-s})^m . $$ {#eq:fftp-largest}
Bu olasılık, $s = s_\alpha = -\log\big( 1 - (1 - \alpha)^{1/m} \big)$ için $\alpha \in (0, 1)$'dir.
:::

Bunu @exr:fftp-largest-ordinate alıştırmasında ispatlarsınız. $N = 1024$ için $m = 511$'dir; $\alpha = 0.05$ için $s_\alpha = 9.207$, $\alpha = 0.01$ için $10.84$'tür. $s_\alpha$ sayısı yalnızca $\log m$ gibi büyür.

Bu bir test verir. $0$ ile $\frac N2$ arasındaki kutulara bakın ve en büyük ordinat $s_\alpha \sigma^2$'yi aşarsa bir ton bildirin. Kayıt, varyansı $\sigma^2$ olan gürültüyse bu yanlış alarmın olasılığı $\alpha$'dır. Varyans, örneğin tonun bulunmadığı uzun bir kayıttan, bilinmelidir. Onu aynı ordinatlardan kestirirsek, Fisher'in 1929'da bulduğu başka bir dağılım gerekir [@fisher1929].

::: example ex:fftp-hidden-tone (Gürültüde gizli bir ton)
Üretecimizden, 1 tohumuyla, $\sigma = 1$ olan gürültünün $N = 1024$ değerini alıyoruz. En büyük ordinat, 52. kutudaki $6.62$'dir. $9.207$'nin altındadır ve hiçbir şey bildirmeyiz.

Şimdi genliği $A = 0.3$ olan 440 Hz'lik tonu ekliyoruz. Örneklerin bir grafiğinde onu görmezsiniz: ortalama gücü $\frac{A^2}{2} = 0.045$, gürültünün 1 olan gücünün 13.5 dB altındadır. Şimdi en büyük ordinat, 56. kutudaki $21.34$'tür. @eq:fftp-largest gereğince gürültü bu yüksekliğe $2.8 \cdot 10^{-7}$ olasılıkla ulaşır. Bir sonraki en büyük ordinat $6.03$'tür. Tonun payını açılıştan biliyoruz: $\frac{A^2 N}{4} \cdot 0.840^2 = 16.26$.

Test iki türden hata da yapar. 1'den 8'e kadar olan tohumlar arasında, tohumu 4 olan gürültüde, hiçbir ton olmadan, $9.47$'lik bir ordinat vardır: bir yanlış alarm. Tohum 6 iken tonu içeren kayıt yalnızca $9.02$'ye ulaşır ve tonu kaçırırız.
:::

Gürültü beyaz değilse $I[k]$'nin ortalaması frekansa bağlıdır ve bütün kutular için tek bir düzey yanlıştır. Bölüm 4 bunu ele alır.

::: check chk:fftp-periodogram
1. Bir gürültü kaydında 2048 örnek vardır. Onu 8 ayrık parçaya kesiyorsunuz. $\sigma = 1$ için $P[k]$'nin ortalaması ve standart sapması nedir, $0$ ile katlanma frekansı arasında kaç kutu kalır?
2. Birisi, 511 ordinat varken, 100. kutuda $5\sigma^2$'lik bir ordinat buluyor. Bu kutuda böyle bir değerin olasılığı nedir? En büyüğünün bu kadar yüksek olmasının olasılığı nedir?
3. $0$ ve $\frac N2$ kutuları neden @eq:fftp-largest dışında kalmalıdır?
:::
