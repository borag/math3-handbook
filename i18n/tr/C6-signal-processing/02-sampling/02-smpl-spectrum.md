---
title: "Örneklerin spektrumu"
source: content/C6-signal-processing/02-sampling/02-smpl-spectrum.md
source_hash: "7598e7e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir ton tek bir tona katlanır. Bir ses, birçok tonun bir karışımıdır ve $t$ saniye, $\xi$ hertz cinsinden olmak üzere $\hat f(\xi) = \int f(t)\, e^{-2\pi i t \xi} \, dt$ [[fourier-transform|Fourier dönüşümüyle]] betimlenir. Örnekler $\hat f$'den neyi saklar?

$f(t) = e^{-\pi t^2}$ olsun; bu fonksiyon kendi dönüşümüdür. Saniyede iki örnek alın; o zaman $x[n] = e^{-\pi n^2/4}$ olur. Bütün örneklerin toplamı $1 + 2(e^{-\pi/4} + e^{-\pi} + e^{-9\pi/4} + \cdots) = 2.0000139$'dur. Bu, $2 \hat f(0) = 2$'ye yakındır. Geri kalan $2(\hat f(2) + \hat f(-2)) = 4 e^{-4\pi} = 0.0000139$'dur. Demek ki örnekler $\hat f(0)$'ı, $\hat f$'nin, hızın öteki katlarındaki değerleriyle karıştırır.

## Bir spektrumun kopyaları

Bir $x$ sinyali için, periyodu $2\pi$ olan $\hat x(\omega) = \sum_n x[n]\, e^{-in\omega}$ fonksiyonunu yazıyoruz. $x[n]$ sayıları $\frac nF$ zamanlarına aittir, dolayısıyla $e^{2\pi i \xi t}$ dalgasının örnekleri $\omega = \frac{2\pi \xi}{F}$ ile $e^{in\omega}$'dır. $\xi = \frac F2$ katlanma frekansı $\omega = \pi$'ye karşılık gelir.

::: theorem thm:smpl-spectrum (Örneklerin spektrumu) {lean="none: Mathlib has the Poisson summation formula, but not the version for the samples of f with the given decay of f and its transform, nor the second part for band-limited functions"}
$F > 0$ ve $x[n] = f(\frac nF)$ olsun.

1. $f$ sürekli olsun ve bir $C, \eta > 0$ çifti ve bütün gerçek $t$'ler için $|f(t)|$ ve $|\hat f(t)|$'nin ikisi de en çok $C(1 + |t|)^{-1-\eta}$ olsun. O zaman her gerçek $\omega$ için
$$ \hat x(\omega) = F \sum_k \hat f\Big( \frac{F\omega}{2\pi} + kF \Big) , $$ {#eq:smpl-spectrum}
olur ve iki toplam da mutlak yakınsar.
2. $f$, $W \le F$ olmak üzere $[-\frac W2, \frac W2]$'ye bant sınırlı olsun ve $f$'yi sürekli alın. O zaman $\sum_n |x[n]|^2$ sonludur, $\hat x$ serisi bir periyodun $L^2$'sinde yakınsar ve @eq:smpl-spectrum hemen her $\omega$ için geçerlidir. Hemen her $\omega \in [-\pi, \pi]$ için bu, $\hat x(\omega) = F \hat f(\frac{F\omega}{2\pi})$ biçimini alır.
:::

::: proof
Madde 1'deki azalma, @thm:psum-poisson teoreminin varsayımıdır. Demek ki @cor:psum-aliasing, $W$ yerine $F$ hızıyla uygulanabilir. Oradaki @eq:psum-folding eşitliğinde $\xi = \frac{F\omega}{2\pi}$ koyun ve $F$ ile çarpın.

Madde 2 için, $f$ ayrıca $[-\frac F2, \frac F2]$'ye bant sınırlıdır. $W$ yerine $F$ ile @eq:psum-sampling-energy ve @eq:psum-band-series eşitlikleri, $\sum_n |x[n]|^2 = F \int |f|^2$ olduğunu ve $L^2[-\frac F2, \frac F2]$ içinde $\hat f(\xi) = \frac1F \sum_n x[n]\, e^{-2\pi i n\xi/F}$ olduğunu söyler. Bu, son iddiadır. Bu aralıktaki hemen her $\xi$ için, $k \ne 0$ olan bütün $\hat f(\xi + kF)$ değerleri $0$'dır. Demek ki @eq:smpl-spectrum hemen her $\omega \in [-\pi, \pi]$ için geçerlidir ve iki tarafının da periyodu $2\pi$'dir.
:::

Demek ki $\hat f$'nin grafiğini alın, kopyalarını $F$'nin bütün katları kadar kaydırın ve toplayın. @fig:smpl-copies içindeki resim tek bir spektrum için iki hız gösterir.

::: figure fig:smpl-copies {fig=c6-smpl-copies width=0.95}
$|\xi| \ge 1$ için $0$ olan bir spektrumun kopyaları. (a) $2.6$ hızında kopyalar ayrıktır ve $\pm\frac F2$'deki kesikli çizgilerin arasındaki bant boyalı olanı içerir, başka hiçbir şey içermez. (b) $1.5$ hızında kopyalar üst üste biner. Örnekler yalnızca, kesikli çizilmiş olan toplamı bilir.
:::

\(a) paneli, [[shannon-sampling-theorem|örnekleme teoreminin]] arkasındaki fikri gösterir. $f$, $[-\frac W2, \frac W2]$'ye [[band-limited-function|bant sınırlıysa]] ve $F \ge W$ ise kopyalar üst üste binmez. Ortadakini, $[-\frac F2, \frac F2]$ üzerinde $\frac1F$ ve dışında $0$ olan kutuyla kesip çıkarın. Kutu, $\operatorname{sinc}(u) = \frac{\sin \pi u}{\pi u}$ ile $\operatorname{sinc}(Ft)$'nin dönüşümüdür ve bu, @thm:psum-sampling teoreminin $f(t) = \sum_n x[n] \operatorname{sinc}(Ft - n)$ serisini verir. Mümkün olan en küçük $W$, $f$'nin [[nyquist-rate|Nyquist hızıdır]].

\(b) panelinde kutu yanlış bir spektrum keser. Seri, örnekleri aynı olan başka bir fonksiyon verir. Madde 1'deki gibi bir $f$ için @cor:psum-aliasing, bunun $f$'ye uzaklığını her $t$'de $2 \int_{|\xi| > F/2} |\hat f(\xi)| \, d\xi$ ile sınırlar.

::: remark rem:smpl-l2
$L^2(\mathbb{R})$'deki bir fonksiyon yalnızca sıfır ölçülü bir küme farkıyla bilinir, dolayısıyla örneklerinin bir anlamı yoktur. Sürekli olanın örnekleri vardır, ama bunlar fazla büyük olabilir. Her $n$ tam sayısına, yüksekliği $1$ ve genişliği $2^{-|n|}$ olan bir üçgen koyun. Toplam süreklidir ve $L^2(\mathbb{R})$'dedir ve $1$ hızındaki bütün örnekleri $1$'dir. Demek ki $\hat x$ serisi hiçbir $\omega$ için yakınsamaz. Madde 2 böyle fonksiyonları dışlar.
:::

::: check chk:smpl-spectrum
1. Bir spektrum $[-3000, 3000]$ Hz'in dışında $0$'dır. Hız $5000$ Hz'dir. Kopyaların toplamı, $[-2500, 2500]$ bandının hangi kısmında yanlış olabilir?
2. $f(t) = e^{-\pi t^2}$ için @thm:smpl-spectrum teoremini $\omega = \pi$ ve $F = 1$ ile kullanın. Hangi özdeşliği elde edersiniz ve ortak değer dört ondalık basamağa kadar nedir?
:::
