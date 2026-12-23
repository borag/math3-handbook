---
title: "Gürültüye karşı en iyi filtre"
source: content/C6-signal-processing/04-filters/07-fltr-wiener.md
source_hash: "87d2fd36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir algılayıcının gürültüsü bütün frekansları doldurur, sinyal de öyle. Hiçbir filtre onları tümüyle ayıramaz. Çıktısı, ortalama olarak, sinyale en yakın olan filtreyi buluyoruz.

## Rastgele bir dağılımı olan sinyaller

::: definition def:fltr-wide-sense (Geniş anlamda durağan dizi)
$\mathbb{E}\, \lvert x[n] \rvert^2 < \infty$ olan gerçek ya da karmaşık rastgele değişkenlerden oluşan bir $(x[n])_{n \in \mathbb{Z}}$ ailesine, $m = \mathbb{E}\, x[n]$ ortalaması $n$'ye bağlı değilse ve her $k \in \mathbb{Z}$ için
$$ c_x[k] = \mathbb{E}\big[ (x[n+k] - m)\, \overline{(x[n] - m)} \big] $$ {#eq:fltr-autocovariance}
değeri $n$'den bağımsızsa **geniş anlamda durağan dizi** (wide-sense stationary sequence) denir. $c_x$ sinyali onun [otokovaryans]{.idx}ıdır.
:::

::: lean def:fltr-wide-sense
:::

Bundan sonra bütün ortalamalar $0$'dır. O zaman $c_x[k] = \mathbb{E}\big[ x[n+k]\, \overline{x[n]} \big]$'dir ve $c_x[0]$ ortalama güçtür. Cauchy-Schwarz eşitsizliği gereğince $\lvert c_x[k] \rvert \le c_x[0]$'dır ve $c_x[-k] = \overline{c_x[k]}$'dir.

Varyansı $\sigma^2$ olan beyaz gürültü için $c_w = \sigma^2 \delta$'dır. İkinci örneğimiz, kitabın başındaki gürültülü kaydın sinyalidir. $w$, varyansı $1$ olan beyaz gürültü olsun ve şunu alın:
$$ x[n] = 0.9\, x[n-1] + \sqrt{0.19}\, w[n] , \qquad \text{yani} \quad x[n] = \sqrt{0.19} \sum_{j \ge 0} 0.9^j\, w[n-j] . $$ {#eq:fltr-signal}
O zaman $k \ge 0$ için $c_x[k] = 0.19 \sum_{j \ge 0} 0.9^{j}\, 0.9^{j+k} = 0.9^k$'dir, dolayısıyla $c_x[k] = 0.9^{\lvert k \rvert}$'dir.

::: definition def:fltr-power-spectrum (Güç spektral yoğunluğu)
$x$, $c_x \in \ell^1$ olan geniş anlamda durağan bir dizi olsun. Bunun **güç spektral yoğunluğu** (power spectral density) şu sürekli fonksiyondur:
$$ S_x(\omega) = \hat c_x(\omega) = \sum_{k \in \mathbb{Z}} c_x[k]\, e^{-ik\omega} . $$ {#eq:fltr-density}
:::

::: lean def:fltr-power-spectrum
:::

Bu adın üç nedeni vardır. Birincisi, $S_x \ge 0$'dır: ortalama $0$ için şu geçerlidir:
$$ \frac1N\, \mathbb{E}\, \Big\lvert \sum_{n=0}^{N-1} x[n]\, e^{-in\omega} \Big\rvert^2 = \sum_{\lvert k \rvert < N} \Big( 1 - \frac{\lvert k \rvert}{N} \Big)\, c_x[k]\, e^{-ik\omega} \;\longrightarrow\; S_x(\omega) \qquad (N \to \infty), $$ {#eq:fltr-mean-periodogram}
çünkü $c_x$ toplanabilirdir. Sol taraf negatif değildir. Kutularda sol taraf, periodogramın (@def:fftp-periodogram) beklenen değeridir, dolayısıyla bir periodogram $S_x$'in bir kestirimidir.

İkincisi, ortalama güç yoğunluğun ortalamasıdır: $c_x[0] = \frac{1}{2\pi} \int_{-\pi}^{\pi} S_x(\omega)\, d\omega$. Üçüncüsü, bir $h \in \ell^1$ filtresi yoğunluğu kazancının karesiyle değiştirir. $y = h * x$ çıktısı, $\tilde h[n] = \overline{h[-n]}$ olmak üzere, $c_y = h * \tilde h * c_x$ ile geniş anlamda durağandır, dolayısıyla şu geçerlidir:
$$ S_y = \lvert \hat h \rvert^2\, S_x . $$ {#eq:fltr-filtered-density}

Beyaz gürültünün yoğunluğu sabit $\sigma^2$'dir. $c_x[k] = 0.9^{\lvert k \rvert}$ için iki geometrik seri şunu verir:
$$ S_x(\omega) = \frac{0.19}{1.81 - 1.8 \cos \omega} , $$ {#eq:fltr-signal-density}
bu, $\omega = 0$'daki $19$'dan $\omega = \pi$'deki $\frac{1}{19}$'a iner.

## Normal denklemler

Bir $y$ dizisini gözlemliyor ve başka bir $d[n]$ sayısını bilmek istiyoruz. Örneğin $y = x + w$ gürültülü bir kayıt ve $d = x$ sinyaldir ya da $d[n] = y[n+1]$ bir sonraki değerdir. Sonlu bir $F$ katsayı yerleri kümesine izin veriyor ve $d[n]$'yi $\sum_{k \in F} h[k]\, y[n-k]$ ile kestiriyoruz.

::: theorem thm:fltr-wiener (Verilen katsayı yerleriyle en iyi filtre) {lean="none: the Wiener-Hopf equations need wide-sense stationary processes with their correlations and the orthogonality principle in L^2 of a probability space, which Mathlib does not combine"}
$y$ geniş anlamda durağan, $\mathbb{E}\, \lvert d[n] \rvert^2 = P < \infty$ olsun ve $g[k] = \mathbb{E}\big[ d[n]\, \overline{y[n-k]} \big]$'nin $n$'ye bağlı olmadığını varsayın. Bütün ortalamalar $0$'dır. $F \subset \mathbb{Z}$ sonlu olsun. $k \in F$ için $h[k]$ katsayıları, $\mathbb{E}\, \big\lvert d[n] - \sum_{k \in F} h[k]\, y[n-k] \big\rvert^2$ hatasını ancak ve ancak şu geçerliyse olabildiğince küçük yapar:
$$ \sum_{j \in F} c_y[k - j]\, h[j] = g[k] \qquad \text{şunların hepsi için: } k \in F . $$ {#eq:fltr-wiener}
Böyle katsayılar vardır ve en küçük hata $P - \sum_{k \in F} h[k]\, \overline{g[k]}$'dir. $(c_y[k-j])_{k, j \in F}$ matrisi pozitif tanımlıysa katsayılar biriciktir.
:::

Bu en iyi filtreye, $F$'deki katsayı yerleri için **Wiener filtresi** (Wiener filter) denir.

::: proof
$n$'yi sabit tutun. Ortalama karesi sonlu olan rastgele değişkenler, $\langle u, v \rangle = \mathbb{E}\, [\overline{u}\, v]$ iç çarpımıyla bir Hilbert uzayı oluşturur. $k \in F$ için $y[n-k]$'lerin bileşimleri, boyutu sonlu olan bir alt uzaydır. Demek ki bunda $d[n]$'ye en yakın tam olarak bir $\hat d$ noktası vardır ve $\hat d$, $d[n] - \hat d$'nin bütün $y[n-k]$'lere dik olduğu noktadır:
$$ \mathbb{E}\Big[ \Big( d[n] - \sum_{j \in F} h[j]\, y[n-j] \Big)\, \overline{y[n-k]} \Big] = 0 \qquad (k \in F). $$
Burada $\mathbb{E}\big[ y[n-j]\, \overline{y[n-k]} \big] = c_y[k - j]$'dir ve bu, @eq:fltr-wiener eşitliğidir.

Hata $\hat d$'ye diktir. Demek ki, $\mathbb{E}\big[ y[n-k]\, \overline{d[n]} \big] = \overline{g[k]}$ olduğundan, ortalama karesi $\mathbb{E}\big[ (d[n] - \hat d)\, \overline{d[n]} \big] = P - \sum_k h[k]\, \overline{g[k]}$'dir. Pozitif tanımlı bir matris tersinirdir, dolayısıyla o durumda katsayılar biriciktir.
:::

$F$ ardışık sayılardan oluşuyorsa matris bir Toeplitz matrisidir (@def:fftp-toeplitz). $L$ katsayı için yaklaşık $L^2$ işlemli yöntemler vardır [@golubvanloan2013, Kısım 4.7].

$w$, varyansı $\sigma^2$ olan ve $x$ ile ilişkisiz beyaz gürültü olmak üzere $y = x + w$ olsun. O zaman $c_y = c_x + \sigma^2 \delta$'dır ve $d = x$ için $g = c_x$'tir. $\mathbb{E}\, \lvert \sum_k a_k\, y[n-k] \rvert^2 \ge \sigma^2 \sum_k \lvert a_k \rvert^2$ olduğundan matris pozitif tanımlıdır. $0 \in F$ ise $k = 0$ için denklem, hata için kısa bir formül verir. Sol taraf $\sum_j c_x[-j]\, h[j] + \sigma^2 h[0]$ ve $c_x[-j] = \overline{g[j]}$'dir. Demek ki
$$ \mathbb{E}\, \lvert x[n] - \hat x[n] \rvert^2 = c_x[0] - \sum_j h[j]\, \overline{g[j]} = \sigma^2\, h[0] . $$ {#eq:fltr-error-tap}

::: example ex:fltr-three-tap-wiener (Gürültülü kayıt için üç katsayı)
$c_x[k] = 0.9^{\lvert k \rvert}$, $\sigma^2 = 1$ ve $F = \{-1, 0, 1\}$ olsun. Denklemler şunlardır:
$$ \begin{pmatrix} 2 & 0.9 & 0.81 \\ 0.9 & 2 & 0.9 \\ 0.81 & 0.9 & 2 \end{pmatrix} \begin{pmatrix} h[-1] \\ h[0] \\ h[1] \end{pmatrix} = \begin{pmatrix} 0.9 \\ 1 \\ 0.9 \end{pmatrix} . $$
Simetri gereğince $h[-1] = h[1]$'dir. İlk iki satır $2.81\, h[1] + 0.9\, h[0] = 0.9$ ve $1.8\, h[1] + 2\, h[0] = 1$ olur. Çözüm $(0.225, 0.2975, 0.225)$, hata $0.2975$'tir.

Kaydın kendisinin hatası $1$'dir. Üç komşunun ortalamasının hatası $0.38$'dir. Wiener filtresinin katsayılarının toplamı $1$ değil, $0.7475$'tir. Bu, kestirimi $0$ ortalamasına doğru çeker.
:::

Daha çok katsayı gittikçe daha az yardım eder:

| Katsayı yerleri | $\{0\}$ | $-1$'den $1$'e | $-2$'den $2$'ye | $-4$'ten $4$'e | $-10$'dan $10$'a | $0$'dan $2$'ye |
| --- | --- | --- | --- | --- | --- | --- |
| Hata | $0.5$ | $0.2975$ | $0.24608$ | $0.22206$ | $0.21796$ | $0.32983$ |

Son sütun nedensel bir filtredir ve üç katsayılı simetrik olandan kötüdür.

Bir öngörü aynı teoremi kullanır. Gürültüsüz @eq:fltr-signal sinyali için $d[n] = x[n+1]$ ve $F = \{0, \dots, L-1\}$ olsun. O zaman $g[k] = c_x[k+1] = 0.9\, c_x[k]$'dir, dolayısıyla $h = (0.9, 0, \dots, 0)$'dır. En iyi doğrusal öngörü, son değerin $0.9$ katıdır ve hata $1 - 0.81 = 0.19$'dur.

## Bütün katsayılara izin varken

Bütün $k \in \mathbb{Z}$'ler ile @eq:fltr-wiener denklemleri bir evrişim olur: $c_y * h = c_x$. Dönüşümler için bu bir çarpımdır ve onu her frekansta çözebiliriz.

::: proposition prop:fltr-wiener-infinite (Bütün katsayılarla Wiener filtresi) {lean="none: the Wiener filter with all taps needs the power spectra of two stationary processes and the Fourier series of their correlations, which Mathlib does not have"}
$x$ ve $w$, ortalaması $0$ olan geniş anlamda durağan diziler, $c_x, c_w \in \ell^1$ ve bütün $n, k$ için $\mathbb{E}\big[ x[n]\, \overline{w[k]} \big] = 0$ olsun. Her frekansta $S_x + S_w > 0$ ve $y = x + w$ olsun. $\mathbb{E}\, \lvert x[n] - (h * y)[n] \rvert^2$ hatası en küçük olan tam olarak bir $h \in \ell^1$ vardır. Yanıtı ve hatası şunlardır:
$$ \hat h = \frac{S_x}{S_x + S_w} , \qquad \frac{1}{2\pi} \int_{-\pi}^{\pi} \frac{S_x\, S_w}{S_x + S_w}\, d\omega . $$ {#eq:fltr-wiener-response}
:::

İspat @exr:fltr-wiener-infinite alıştırmasıdır. Hata dizisi $(\delta - h) * x - h * w$'dir. @eq:fltr-filtered-density gereğince yoğunluğu şudur:
$$ \lvert 1 - \hat h \rvert^2 S_x + \lvert \hat h \rvert^2 S_w = (S_x + S_w)\, \Big\lvert \hat h - \frac{S_x}{S_x + S_w} \Big\rvert^2 + \frac{S_x\, S_w}{S_x + S_w} . $$ {#eq:fltr-complete-square}
Yalnızca birinci terim $h$'ye bağlıdır. Wiener lemması (@thm:gelf-wiener) gereğince oran, $\ell^1$'deki bir dizinin dönüşümüdür, dolayısıyla bu terimi $0$ yapabiliriz.

Sinyalin gürültüden çok daha güçlü olduğu yerde $\hat h$, $1$'e yakındır. Gürültünün çok daha güçlü olduğu yerde $0$'a yakındır.

::: example ex:fltr-wiener-all (Gürültülü kayıt için bütün katsayılar)
@eq:fltr-signal-density ve $S_w = 1$ ile şunu elde ederiz:
$$ \hat h(\omega) = \frac{0.19}{2 - 1.8 \cos \omega} , \qquad h[k] = 0.217945 \cdot \rho^{\lvert k \rvert} , \quad \rho = \frac{2 - \sqrt{0.76}}{1.8} = 0.626789 . $$
Kazanç $\omega = 0$'daki $0.95$'ten $\omega = \pi$'deki $0.05$'e iner. $S_w = 1$ olduğundan hata, $\hat h$'nin ortalamasıdır. Bu, @eq:fltr-error-tap içindeki gibi, $h[0] = \frac{0.19}{\sqrt{0.76}} = 0.217945$'tir. Demek ki 21 katsayı neredeyse hiçbir şey kaybettirmez ve katsayıları $\ell^1$'de olan hiçbir filtrenin hatası daha küçük değildir. @fig:fltr-wiener kaydı, çıktıyı ve spektrumları gösterir.
:::

::: figure fig:fltr-wiener {fig=c6-fltr-wiener width=1}
(a) Gürültülü kaydın 150 örneği ve sinyal (ince koyu çizgi). (b) 21 katsayılı filtrenin çıktısı ve sinyal. (c) Sinyalin ve gürültünün yoğunlukları ve bütün katsayıları olan filtrenin yanıtı, logaritmik ölçekte.
:::

Bütün geçmiş örnekleri kullanan nedensel bir filtre için frekanslar artık ayrılmaz. Wiener bu problemi spektrumu çarpanlarına ayırarak çözdü. Bölüm 5, sonlu sayıda kovaryansı olan bir spektrumu çarpanlarına ayırır.

::: check chk:fltr-wiener
1. $x[n] = \cos(\omega_0 n + \varphi)$ dizisinin, $[0, 2\pi]$ üzerinde düzgün dağılmış rastgele bir $\varphi$ fazı vardır. Ortalamasını ve otokovaryansını bulun. @def:fltr-power-spectrum tanımının anlamında bir güç spektral yoğunluğu var mıdır?
2. Varyansı $1$ olan beyaz gürültü $(\frac12, \frac12)$ filtresinden geçiyor. Çıktının $0$'daki ve $\pi$'deki yoğunluğunu bulun.
3. $x$ ve $w$'nin spektrumları orantılıysa, $S_w = 3 S_x$ ise, @eq:fltr-wiener-response içindeki $\hat h$ nedir?
:::
