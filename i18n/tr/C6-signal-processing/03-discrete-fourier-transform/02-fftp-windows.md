---
title: "Sızıntı ve pencereler"
source: content/C6-signal-processing/03-discrete-fourier-transform/02-fftp-windows.md
source_hash: "7d998ed4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonsuza kadar süren bir tonun yalnız bir frekansı vardır. Kaydımız ondan $N$ örnek içerir ve kesmenin kendisi spektrumu değiştirir. Kesmeyi ikinci bir sinyalle çarpım olarak betimliyoruz.

::: definition def:fftp-window (Pencere)
$N$ uzunluğunda bir **pencere fonksiyonu** (window function), $0 \le n < N$ için $w[n] \ge 0$, öbür bütün $n$ için $w[n] = 0$ ve $\sum_n w[n] > 0$ olan gerçek bir $w$ sinyalidir. $n = 0, \dots, N-1$ için şunları kullanıyoruz:

1. dikdörtgen pencere $r[n] = 1$;
2. **Hann penceresi** (Hann window) $w[n] = \frac12 - \frac12 \cos \frac{2\pi n}{N}$;
3. **Hamming penceresi** (Hamming window) $w[n] = 0.54 - 0.46 \cos \frac{2\pi n}{N}$;
4. [Blackman penceresi]{.idx} $w[n] = 0.42 - 0.5 \cos \frac{2\pi n}{N} + 0.08 \cos \frac{4\pi n}{N}$;
5. $\beta \ge 0$ parametreli **Kaiser penceresi** (Kaiser window) $w[n] = I_0\big( \beta \sqrt{1 - (\tfrac{2n}{N} - 1)^2} \big) / I_0(\beta)$; burada $I_0(t) = \sum_{j \ge 0} \frac{(t/2)^{2j}}{(j!)^2}$'dir.
:::

::: lean def:fftp-window
:::

Birincisi dışında bütün pencereler uçlardaki örnekleri söndürür. Her biri $1 \le n \le N - 1$ için $w[n] = w[N - n]$ eşitliğini sağlar. Bu, pencerelerin periyodik biçimidir: kesirlerde $N - 1$ değil, $N$ vardır.

::: proposition prop:fftp-leakage (Sızıntı) {lean="none: the leakage formulas are computations with the discrete time Fourier transform of a window and the Dirichlet kernel, which have no short proof from Mathlib"}
$w$, $N$ uzunluğunda bir pencere fonksiyonu olsun.

(a) $w[n]\, A \cos(\omega_0 n + \varphi)$ sinyalinin dönüşümü $\frac A2 e^{i\varphi}\, \hat w(\omega - \omega_0) + \frac A2 e^{-i\varphi}\, \hat w(\omega + \omega_0)$'dır.

(b) Dikdörtgen pencere için şu geçerlidir:
$$ \hat r(\omega) = \sum_{n=0}^{N-1} e^{-in\omega} = e^{-i\omega (N-1)/2}\, \frac{\sin(N\omega/2)}{\sin(\omega/2)} , $$ {#eq:fftp-kernel}
burada $2\pi$'nin katlarında değer $N$'dir.

(c) $A \ne 0$ ve bir $p \in [0, N)$ konumu ile $0 \le n < N$ için $x[n] = A e^{2\pi i pn/N}$ olsun. $p$ tam sayıysa $X[p] = AN$ ve öbür bütün $X[k]$'ler $0$'dır. $p$ tam sayı değilse her $k$ için şu geçerlidir:
$$ \lvert X[k] \rvert = \lvert A \rvert\, \frac{\lvert \sin \pi p \rvert}{\lvert \sin(\pi (k - p)/N) \rvert} > 0 . $$ {#eq:fftp-leak}
:::

::: proof
(a) Kosinüsü $\frac12 e^{i(\omega_0 n + \varphi)} + \frac12 e^{-i(\omega_0 n + \varphi)}$ olarak yazın. Sinyaldeki bir $e^{i\omega_0 n}$ çarpanı, $\sum_n w[n]\, e^{-in\omega}$ toplamında $\omega$'nın yerine $\omega - \omega_0$ koyar.

(b) Geometrik toplam $\frac{1 - e^{-iN\omega}}{1 - e^{-i\omega}}$'dır. Paydan $e^{-iN\omega/2}$'yi, paydadan $e^{-i\omega/2}$'yi dışarı alın.

(c) @prop:fftp-bins gereğince $\omega = \frac{2\pi(k-p)}{N}$'de $X[k] = A\, \hat r(\omega)$'dır. Orada $\lvert \sin(N\omega/2) \rvert = \lvert \sin \pi(k-p) \rvert = \lvert \sin \pi p \rvert$'dir. Tam sayı olan bir $p$ için bu $0$'dır ve $k = p$ olmadıkça $\hat r(\omega) = 0$'dır. Aksi durumda pay pozitiftir ve $0 < \lvert k - p \rvert < N$ olduğundan payda da pozitiftir.
:::

Tek sayı olan $N = 2m + 1$ için @eq:fftp-kernel içindeki oran, N8'in $m$. mertebeden [[dirichlet-kernel|Dirichlet çekirdeği]]dir. Bir kutunun üzerinde duran bir ton yalnız bir eleman verir; iki kutunun arasındaki bir ton ise her kutuda bir değer verir. Bu etkiye **spektral sızıntı** (spectral leakage) denir. @eq:fftp-leak gereğince sızan değerler yalnızca $\frac{1}{\lvert k - p \rvert}$ gibi azalır. 440 Hz'lik kaydımızda 100. kutu, 340 Hz'den daha uzakta olduğu hâlde, hâlâ $0.0066$ genliğini gösterir.

\(a) maddesi gereğince yayılma, pencerenin tonun frekansına taşınmış $\hat w$ dönüşümüdür. Demek ki dönüşümü daha iyi olan bir pencere daha az sızdırır. $\lvert \hat w \rvert$'nin ortadaki tümseği onun [ana lob]{.idx}u, daha küçük tümsekler [yan lob]{.idx}larıdır. Kosinüs pencereleri için yeni toplamlar gerekmez.

::: proposition prop:fftp-cosine-windows (Kosinüs pencereleri) {lean="none: the transform of a cosine window as a sum of moved Dirichlet kernels and the decay of its side lobes need computations that Mathlib does not give as a short proof"}
$2J < N$ olmak üzere, $0 \le n < N$ için $w[n] = a_0 - a_1 \cos \frac{2\pi n}{N} + a_2 \cos \frac{4\pi n}{N} - \dots + (-1)^J a_J \cos \frac{2\pi J n}{N}$ olsun.

(a) Dönüşüm, @eq:fftp-kernel çekirdeğinin kaydırılmış kopyalarının bir toplamıdır:
$$ \hat w(\omega) = a_0\, \hat r(\omega) + \sum_{j=1}^{J} \frac{(-1)^j a_j}{2} \Big( \hat r\big(\omega - \tfrac{2\pi j}{N}\big) + \hat r\big(\omega + \tfrac{2\pi j}{N}\big) \Big) . $$ {#eq:fftp-cosine}

(b) $J < k < N - J$ olan $k$ tam sayıları için $\hat w\big(\frac{2\pi k}{N}\big) = 0$'dır.

(c) $x$, $N$ uzunluğunda bir kayıtsa $x[n]\, w[n]$'nin $k$ kutusundaki dönüşümü, indisler $N$ modülünde alınmak üzere, $a_0 X[k] + \sum_{j=1}^{J} \frac{(-1)^j a_j}{2} (X[k - j] + X[k + j])$'dir.
:::

Bunu @exr:fftp-hann alıştırmasında, önce Hann penceresi için ispatlarsınız. Orada (c), pencerelenmiş dönüşümün $\frac12 X[k] - \frac14 X[k-1] - \frac14 X[k+1]$ olduğunu söyler. $\hat w$ içindeki üç kopyanın yan loblarının işaretleri dönüşümlüdür. Merkezden uzakta neredeyse birbirlerini götürürler ve Hann penceresinin yan lobları $\frac{1}{\lvert k \rvert^3}$ gibi azalır. Bedeli, genişliği iki katı olan bir ana lobdur. @fig:fftp-windows pencerelerden dördünü ve dönüşümlerini gösterir.

::: figure fig:fftp-windows {fig=c6-fftp-windows width=1}
Uzunluğu 64 olan dikdörtgen, Hann, Blackman ve Kaiser ($\beta = 8.6$) pencereleri (küçük resimler) ve dönüşümlerinin $\hat w(0)$ tepesine göre desibel cinsinden büyüklüğü. Yatay eksen, kutu cinsinden tepeye uzaklıktır. Kesikli doğrular en yüksek yan lobları işaretler.
:::

Tablo, $N = 64$'te beş pencerenin hepsi için dört ölçü verir. Genişlik, tepenin iki yanındaki iki sıfırın ya da en alçak noktanın arasındaki uzaklıktır. Yan lob, ana lobun dışındaki en büyük değerdir. İki kutunun tam ortasındaki bir ton olduğundan alçak görünür ve “kayıp” sütunu bunun ne kadar olduğunu söyler. Son sütun $N \sum_n w[n]^2 / \big(\sum_n w[n]\big)^2$, yani [gürültü bant genişliği]{.idx}dir: pencerenin, bir kutunun üzerindeki bir tonu beyaz gürültüye karşı zayıflattığı çarpan (@exr:fftp-noise-bandwidth).

| Pencere | Kutu cinsinden genişlik | Yan lob | Kayıp | Gürültü bant genişliği |
| --- | --- | --- | --- | --- |
| dikdörtgen | 2 | $-13.25$ dB | $-3.92$ dB | 1.00 |
| Hann | 4 | $-31.47$ dB | $-1.42$ dB | 1.50 |
| Hamming | 4 | $-42.45$ dB | $-1.75$ dB | 1.36 |
| Blackman | 6 | $-58.11$ dB | $-1.10$ dB | 1.73 |
| Kaiser, $\beta = 8.6$ | 5.83 | $-63.37$ dB | $-1.11$ dB | 1.72 |

Desibeller $\hat w(0)$'a göredir. Birinciden sonraki her satır, alçak yan lobların bedelini geniş bir ana lobla öder. Kaiser penceresinin bu alışveriş için bir parametresi vardır: daha büyük bir $\beta$ yan lobları alçaltır ve ana lobu genişletir.

::: example ex:fftp-weak-tone (Güçlü bir tonun yanında zayıf bir ton)
440 Hz'lik tona, genliği $0.01$ olan, yani birinciye göre $-40$ dB'de duran 550 Hz'lik bir ton ekleyin. Konumu $70.4$'tür. Penceresiz durumda güçlü ton tek başına 70. kutuda $0.0200$ verir; bu, zayıf tonun iki katıdır. @fig:fftp-weak-tone içindeki resimde toplam, 70. kutuda $0.0125$, 71. kutuda $0.0237$ gösterir. 70. kutuda bir çukur, 71. kutuda bir tümsek vardır, ama tümsek 67. kutudaki sızıntıdan alçaktır.

Hann penceresiyle güçlü ton 70. kutuya yalnızca $0.00011$ sızdırır. Toplam orada $0.0091$, yani $-40.8$ dB gösterir ve 65. ve 75. kutulardaki değerler $0.0004$ ve $0.0001$'dir. Zayıf ton açıkça ortaya çıkar. $70.4$ bir kutu olmadığından genliği biraz düşük okunur.
:::

::: figure fig:fftp-weak-tone {fig=c6-fftp-weak-tone width=1}
@ex:fftp-weak-tone örneğindeki tonlar 1024 örnekte: 40-90. kutulardaki genlikler, 1 genliğine göre desibel cinsinden. İçi boş noktalar ve kesikli çizgi: dikdörtgen pencere. Dolu noktalar ve düz çizgi: Hann penceresi. $70.4$ konumundaki zayıf ton (noktalı doğru) yalnızca Hann penceresiyle belirginleşir.
:::

::: pitfall pit:fftp-periodic-window (Her pencerenin iki biçimi)
Birçok program, uzunluğu $N$ olan bir Hann penceresi istediğinizde $\frac12 - \frac12 \cos \frac{2\pi n}{N-1}$ döndürür. Bu biçim kayıt içinde simetriktir ve filtreler için yapılmıştır. Bir spektrumda @prop:fftp-cosine-windows önermesini bozar: $N = 64$ ile 1 sabiti, 2. kutuda 0. kutuya göre $-45.2$ dB verir; periyodik biçim orada $0$ değerinin kendisini verir. Adı `periodic` gibi olan bir seçenek arayın.
:::

::: check chk:fftp-windows
1. Bir ton, $N = 64$ olan bir kaydın tam 10. kutusundadır. Dikdörtgen pencereyle hangi kutular sıfır değildir, Hann penceresiyle hangileri? Ton $e^{2\pi i \cdot 10 n/64}$'tür.
2. İki tonun genlikleri eşittir ve aralarındaki uzaklık $1.5$ kutudur. Tablodaki hangi pencereyi önce denersiniz, neden?
3. Hann penceresi için $\hat w(0)$'ı ve $\sum_n w[n]^2$'yi hesaplayın. Bunlar hangi gürültü bant genişliğini verir?
:::
