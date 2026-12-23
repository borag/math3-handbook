---
title: "Frekans yanıtı"
source: content/C6-signal-processing/01-lti-systems/05-ltis-frequency.md
source_hash: "ed2453f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir filtrenin bir tonu çarptığı sayıyı hesaplar.

## Bir sinyalin dönüşümü

::: definition def:ltis-frequency-response (Bir sinyalin dönüşümü, frekans yanıtı)
$x \in \ell^1$ için [sinyalin dönüşümü]{.idx} şu fonksiyondur:
$$ \hat x(\omega) = \sum_{n \in \mathbb{Z}} x[n]\, e^{-in\omega}, \qquad \omega \in \mathbb{R} . $$ {#eq:ltis-transform}
$x \in \ell^2$ için aynı formülü kullanırız; burada toplam, $\lvert n \rvert \le N$ üzerinden toplamların bir periyot üzerindeki $L^2$ limitidir. O zaman $\hat x$ yalnızca sıfır ölçülü bir kümenin dışında belirlidir. Darbe yanıtı $h \in \ell^1$ ya da $h \in \ell^2$ olan bir filtrenin **frekans yanıtı** (frequency response) $\hat h$ fonksiyonudur.
:::

::: lean def:ltis-frequency-response
:::

$x \in \ell^1$ için seri M-testi (@thm:weierstrass-m-test) gereğince düzgün yakınsar, dolayısıyla $\hat x$ süreklidir ve $\lvert \hat x(\omega) \rvert \le \lVert x \rVert_1$ olur. Fonksiyonun periyodu $2\pi$'dir, dolayısıyla $[-\pi, \pi]$ aralığı her şeyi içerir ve en hızlı tonda $\omega = \pi$'dir.

Dönüşüm, üssün işareti ters çevrilmiş olarak, N8'in Fourier serisidir: $x[n]$, $\hat x$'in $-n$ indisli [[fourier-coefficient|Fourier katsayısıdır]]. Demek ki şunlar geçerlidir:
$$ x[n] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat x(\omega)\, e^{in\omega}\, d\omega, \qquad \sum_{n} \lvert x[n] \rvert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} \lvert \hat x(\omega) \rvert^2\, d\omega . $$ {#eq:ltis-inversion}
@thm:ltwo-riesz-fischer gereğince @def:ltis-frequency-response içindeki limit her $x \in \ell^2$ için vardır, iki formül de geçerlidir ve çemberin $L^2$'sindeki her fonksiyon yalnız bir $x \in \ell^2$'nin dönüşümüdür. Çember üzerindeki normda $\frac{1}{2\pi}$ çarpanı vardır, dolayısıyla $\lVert x \rVert_2 = \lVert \hat x \rVert_2$'dir.

Bir gecikme, büyüklüğü $1$ olan bir çarpana, bir evrişim de bir çarpıma dönüşür:
$$ \widehat{Sx}(\omega) = e^{-i\omega}\, \hat x(\omega), \qquad \widehat{h * x}(\omega) = \hat h(\omega)\, \hat x(\omega) \quad \text{şunlar için: } h, x \in \ell^1 . $$ {#eq:ltis-product-rule}
İkinci kural için iki katlı toplamda $e^{-in\omega} = e^{-ik\omega} e^{-i(n-k)\omega}$ yazın. Toplam mutlak yakınsar, dolayısıyla önce $n$ üzerinden toplayabiliriz.

## Tonlar özvektördür

::: proposition prop:ltis-eigenvectors (Özvektörler olarak tonlar)
$\omega \in \mathbb{R}$ için $e_\omega[n] = e^{i\omega n}$ olsun ve $h \in \ell^1$ olsun.

(a) $h * e_\omega = \hat h(\omega)\, e_\omega$.

(b) $x \ne 0$ sınırlıysa ve $\lambda \in \mathbb{C}$ ile $Sx = \lambda x$ ise, bir $\omega \in \mathbb{R}$ ve bir $c \ne 0$ için $\lambda = e^{-i\omega}$ ve $x = c\, e_\omega$ olur.

(c) $h$ gerçekse $\hat h(-\omega) = \overline{\hat h(\omega)}$ olur. $\hat h(\omega) = \lvert \hat h(\omega) \rvert\, e^{i\theta}$ yazın. $\cos \omega n$ girdisi $\lvert \hat h(\omega) \rvert \cos(\omega n + \theta)$ çıktısını verir.
:::

::: lean prop:ltis-eigenvectors
:::

\(a) maddesi tek satırdır: $\sum_k h[k]\, e^{i\omega(n-k)} = e^{i\omega n} \sum_k h[k]\, e^{-ik\omega}$. @exr:ltis-eigenvectors öteki iki maddeyi ister. Demek ki bütün kararlı filtrelerin özvektörleri olarak tonlar ortaktır ve özdeğerler frekans yanıtını oluşturur. Sonlu durum @prop:fagr-circulant önermesidir. $\ell^2$ üzerinde kaydırmanın özvektörü yoktur, çünkü $e_\omega$'nın enerjisi sonsuzdur.

::: example ex:ltis-recursion-response (Özyinelemeli yumuşatıcı)
$n \ge 0$ için $h[n] = 0.1 \cdot 0.9^n$ olduğunda, oranı $0.9\, e^{-i\omega}$ olan geometrik seri, @eq:ltis-recursion-factor ile uyumlu olarak $\hat h(\omega) = \frac{0.1}{1 - 0.9\, e^{-i\omega}}$ verir. Demek ki $\lvert \hat h(\omega) \rvert^2 = \frac{0.01}{1.81 - 1.8 \cos \omega}$'dır. $h$'nin enerjisi $\frac{0.01}{1 - 0.81} = \frac{1}{19}$'dur; bu aynı zamanda $\lvert \hat h \rvert^2$'nin bir periyot üzerindeki ortalamasıdır.

Genel olarak, @alg:ltis-filter algoritmasındaki filtre için $h \in \ell^1$ olsun. $h[n] = \sum_k b_k\, \delta[n-k] + \sum_j a_j\, h[n-j]$'nin dönüşümü şunu verir:
$$ \hat h(\omega) = \frac{\sum_{k=0}^M b_k\, e^{-ik\omega}}{1 - \sum_{j=1}^N a_j\, e^{-ij\omega}} , $$ {#eq:ltis-rational}
bu, paydanın $0$ olmadığı her yerde geçerlidir.
:::

## $\ell^2$ üzerindeki bütün sınırlı sistemler

Kararlı bir filtre $\hat x$'i sürekli bir fonksiyonla çarpar. Yalnızca $\ell^2$ üzerinde sınırlı bir sistem istediğimizde hangi fonksiyonlar mümkündür? Bir fonksiyon ölçülebilirse, periyodu $2\pi$ ise ve sıfır ölçülü bir kümenin dışında sınırlıysa çemberin $L^\infty$'undadır. $\lVert m \rVert_\infty$ normu, $\lvert m \rvert$'nin [[essential-supremum|esas supremumudur]].

::: theorem thm:ltis-multiplier ($\ell^2$ üzerindeki DZD sistemleri çarpmalardır) {lean="none: Mathlib has the Fourier basis of L^2 of the circle, but not the bounded LTI systems on l^2 as multipliers by L^infinity functions with the equality of norms"}
(a) $m$, çemberin $L^\infty$'unda olsun. $x \in \ell^2$ için $T_m x$, dönüşümü $m\, \hat x$ olan sinyal olsun. O zaman $T_m$, $\ell^2$ üzerinde sınırlı bir DZD sistemidir ve $\lVert T_m \rVert = \lVert m \rVert_\infty$'dur.

(b) $\ell^2$ üzerindeki her sınırlı $T$ DZD sistemi, yalnız bir $m \in L^\infty$ için $T_m$'dir; bu, $h = T\delta$ ile $m = \hat h$'dir.
:::

::: proof
(a) $\hat x \in L^2$ ise $m \hat x \in L^2$'dir, dolayısıyla $T_m x$ @thm:ltwo-riesz-fischer gereğince vardır. Dönüşüm doğrusaldır. $S$ ile değişmelidir, çünkü $m(\omega) e^{-i\omega} \hat x(\omega) = e^{-i\omega} m(\omega) \hat x(\omega)$'dır. @eq:ltis-inversion gereğince $\lVert T_m x \rVert_2 = \lVert m \hat x \rVert_2 \le \lVert m \rVert_\infty \lVert x \rVert_2$ olur.

Sınır keskindir. $0 < \varepsilon < \lVert m \rVert_\infty$ olsun. $\lvert m(\omega) \rvert > \lVert m \rVert_\infty - \varepsilon$ olan $\omega \in [-\pi, \pi]$'lerin $E$ kümesinin ölçüsü pozitiftir. $x$, dönüşümü $E$ üzerinde $1$, başka her yerde $0$ olan sinyal olsun. O zaman $x \ne 0$ ve $\lVert T_m x \rVert_2 \ge (\lVert m \rVert_\infty - \varepsilon) \lVert x \rVert_2$ olur.

(b) $h = T\delta \in \ell^2$ ve $m = \hat h \in L^2$ olsun. Sonlu bir $x$ için $Tx = \sum_k x[k]\, S^k h$'dir. Demek ki $Tx$'in dönüşümü $\sum_k x[k]\, e^{-ik\omega}\, m(\omega) = \hat x(\omega)\, m(\omega)$'dır.

*$m$ fonksiyonu sınırlıdır.* $C = \lVert T \rVert$ ve $g = C^2 - \lvert m \rvert^2$ koyun; $g$ integrallenebilir bir fonksiyondur. Her sonlu $x$ için $\lVert Tx \rVert_2^2 \le C^2 \lVert x \rVert_2^2$ şunu söyler:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} g(\omega)\, \lvert \hat x(\omega) \rvert^2\, d\omega \ge 0 . $$ {#eq:ltis-positive-mean}
$\omega_0$'ı sabitleyin ve $0 \le k \le N$ için $x[k] = e^{ik\omega_0} / \sqrt{N+1}$, öteki durumda $x[k] = 0$ alın. O zaman $\lvert \hat x(\omega) \rvert^2 = \frac{1}{N+1} \big\lvert \sum_{k=0}^N e^{-ik(\omega - \omega_0)} \big\rvert^2$, @prop:fejr-fejer-formula önermesinin 3. maddesi gereğince $F_N(\omega_0 - \omega)$ Fejér çekirdeğidir. Demek ki @eq:ltis-positive-mean, $\sigma_N g(\omega_0)$ Fejér ortalamasının bütün $N$ ve $\omega_0$'lar için en az $0$ olduğunu söyler. @thm:fejr-fejer teoreminin 2. maddesi gereğince $L^1$'de $\sigma_N g \to g$ olur. Bir alt dizi hemen her yerde yakınsar (@thm:lsp-riesz-fischer), dolayısıyla hemen her yerde $g \ge 0$'dır. Buradan hemen her yerde $\lvert m \rvert \le C$ ve $m \in L^\infty$ çıkar.

*İki sistem çakışır.* $T$ ve $T_m$, $\ell^2$ üzerinde sınırlıdır ve $\ell^2$'de yoğun olan sonlu sinyaller üzerinde eşittir. Demek ki $T = T_m$'dir. Ayrıca $T = T_{m'}$ ise $m' = m' \hat\delta$, $T\delta$'nın dönüşümüdür, dolayısıyla $m' = m$ olur.
:::

$h \in \ell^1$ için filtrenin $\ell^2$ üzerindeki normu $\max_\omega \lvert \hat h(\omega) \rvert \le \lVert h \rVert_1$'dir. @fig:ltis-worst-input içindeki yanıt için bu iki sayı $2.793$ ve $3.525$'tir.

## Kararlı olmayan sınırlı bir sistem

@thm:ltis-multiplier gereğince sınırlı herhangi bir $m$ seçebiliriz, sıçraması olan bir $m$ bile. O zaman $h \notin \ell^1$ olur, çünkü $\ell^1$'deki bir sinyalin dönüşümü süreklidir.

::: proposition prop:ltis-hilbert-filter (Ayrık Hilbert filtresi) {lean="none: the Fourier series of the discrete Hilbert filter and its norm as a system on l^2 need a computation with Fourier coefficients on the circle that Mathlib does not give as a short proof"}
Tek sayı olan $n$'ler için $h[n] = \frac{2}{\pi n}$ ve çift sayı olan $n$'ler için $h[n] = 0$ olsun. O zaman $h \in \ell^2$'dir ve $0 < \omega < \pi$ için $\hat h(\omega) = -i$, $-\pi < \omega < 0$ için $\hat h(\omega) = i$ olur. $\ell^2$ üzerindeki $x \mapsto x * h$ sistemi $1$ normuyla sınırlıdır. Her sinyalin enerjisini korur ve iki kez uygulandığında $-x$ verir. Kararlı değildir.
:::

Bu, ayrık zamanlı sinyaller için N8'in [[hilbert-transform|Hilbert dönüşümüdür]] (@def:plch-hilbert). @exr:ltis-hilbert ispatı ister. Bir makine yanıtı kesmek zorundadır (@fig:ltis-hilbert).

::: figure fig:ltis-hilbert {fig=c6-ltis-hilbert width=1}
$\lvert n \rvert \le N$'de kesilmiş Hilbert filtresi. (a) $\lvert n \rvert \le 15$ için $h[n]$ filtre katsayıları. (b) $N = 31$'de ve $N = 127$'de kesilmiş filtreler için, gerçek olan $i\,\hat h_N(\omega)$ fonksiyonu. Sıçramaların yakınındaki aşma küçülmez.
:::

Kesilmiş filtreler kararlıdır. $\lVert h_N \rVert_1$ toplamı $N = 31$ için $3.02$, $N = 127$ için $3.90$'dır ve sınırsız büyür. $\lvert \hat h_N \rvert$'nin en büyük değeri $1.18$'in yakınında kalır. Bu, [[gibbs-phenomenon|Gibbs'in aşmasıdır]].

::: check chk:ltis-frequency
1. $y[n] = x[n] - x[n-1]$ için $\hat h$'yi bulun. $\omega = 0$ ve $\omega = \pi$'deki değerleri nedir?
2. Kararlı bir filtrede $\hat h(\frac{\pi}{2}) = -2i$'dir ve filtre katsayıları gerçektir. $x[n] = \cos \frac{\pi n}{2}$ için çıktısı nedir?
3. Üç komşunun ortalamasının $\ell^2$ üzerindeki normu nedir? $\ell^\infty$ üzerindeki normu nedir?
:::
