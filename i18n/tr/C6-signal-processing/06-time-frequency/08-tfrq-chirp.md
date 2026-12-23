---
title: "Bir andaki frekans"
source: content/C6-signal-processing/06-time-frequency/08-tfrq-chirp.md
source_hash: "80ad51a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yükselen ıslığın $t$ anındaki frekansı $500 + 1000 t$'dir. Spektrogram bunu bir sırt olarak gösterir. “$t$ anındaki frekans” sözüne pencere olmadan bir anlam verebilir miyiz?

## Analitik sinyal

$A > 0$ olan karmaşık bir $A(t) e^{i\theta(t)}$ sinyali için fazın hızı, $\frac{\theta'(t)}{2\pi}$, doğal bir adaydır. Gerçek bir $f$ sinyalinin biricik bir $A \cos \theta$ biçimi yoktur. Ama gerçek bir sinyalin dönüşümü $\hat f(-\xi) = \overline{\hat f(\xi)}$ eşitliğini sağlar, dolayısıyla sinyali pozitif frekanslar belirler. Yalnızca bunları tutuyoruz.

::: definition def:tfrq-analytic-signal (Analitik sinyal) {lean="none: Mathlib has no Hilbert transform on L^2 of the line, so the analytic signal has no definition there"}
Gerçek bir $f \in L^2(\mathbb{R})$'nin **analitik sinyal**i (analytic signal), $H$ Hilbert dönüşümü (@def:plch-hilbert) olmak üzere, $f_+ = f + i H f$'dir.
:::

$H f$'nin dönüşümü $-i \operatorname{sgn}(\xi) \hat f(\xi)$'dir, dolayısıyla $f_+$'nın dönüşümü $(1 + \operatorname{sgn} \xi) \hat f(\xi)$'dir. Bu, $\xi > 0$ için $2 \hat f(\xi)$, $\xi < 0$ için $0$'dır. $H f$ gerçek olduğundan $f = \operatorname{Re} f_+$'dır ve $\lVert f_+ \rVert^2 = 2 \lVert f \rVert^2$'dir. Aynı anlamda $\cos 2\pi\nu t$, $\nu > 0$ tonunun analitik sinyali $e^{2\pi i \nu t}$, $\sin 2\pi\nu t$'ninki $-i e^{2\pi i \nu t}$'dir.

$f_+$, $t$'de türevlenebilirse ve $f_+(t) \ne 0$ ise $t$ yakınında, $A > 0$ olmak üzere, $f_+ = A e^{i\theta}$ yazarız. $f$'nin $t$'deki **anlık frekans**ı (instantaneous frequency) şudur:
$$ \nu_f(t) = \frac{\theta'(t)}{2\pi} = \frac{1}{2\pi} \operatorname{Im} \frac{f_+'(t)}{f_+(t)} . $$ {#eq:tfrq-instantaneous}

Zarfı yavaş olan tek bir ton için bu, tonun frekansıdır (@exr:tfrq-envelope). İki ton için yanıltabilir.

::: example ex:tfrq-two-tones (Birlikte iki ton)
$0 < r < 1$ olmak üzere $f(t) = \cos(2\pi \cdot 440 \, t) + r \cos(2\pi \cdot 450 \, t)$ olsun. O zaman $\alpha = 20\pi t$ ile $f_+ = e^{2\pi i \cdot 440 t} (1 + r e^{i\alpha})$'dır ve şu geçerlidir:
$$ \nu_f(t) = 440 + 10 \, \frac{r^2 + r \cos\alpha}{1 + r^2 + 2r \cos\alpha} . $$
$r = \frac12$ için bu, tonların birbirini desteklediği yerdeki $440 + \frac{10}{3} = 443.3$ Hz ile birbirine karşı koyduğu yerdeki $440 - 10 = 430$ Hz arasında değişir. Demek ki $f$ başka frekans içermediği hâlde, anlık frekans $440$'tan $450$ Hz'e kadar olan aralıktan çıkar.
:::

Anlık frekans, her anda tek bir frekansı olan bir sinyali betimler.

## Cıvıltı

Frekansı düzenli olarak değişen bir sinyale **cıvıltı** (chirp) denir. Model, $c \in \mathbb{R}$, $c \neq 0$ olmak üzere $f(t) = e^{\pi i c t^2}$'dir. Fazı $\theta(t) = \pi c t^2$'dir, dolayısıyla $t$'deki frekansı $\frac{\theta'(t)}{2\pi} = ct$'dir. $c$ sayısı, saniyede hertz cinsinden hızdır. Bu $f$, $L^2(\mathbb{R})$'de değildir, ama @eq:tfrq-stft integrali integrallenebilir her pencere için yakınsar.

::: proposition prop:tfrq-chirp (Bir cıvıltının sırtı)
$f(t) = e^{\pi i c t^2}$ olsun.

1. $g \in L^1(\mathbb{R})$ için $|V_g f(x, \xi)|$ değeri yalnızca $\xi - cx$'e bağlıdır.
2. $g_\sigma$ Gauss penceresi ve sabit tutulan $x$ için $\xi \mapsto |V_{g_\sigma} f(x, \xi)|^2$ fonksiyonu, ortalaması $cx$ ve varyansı şu olan normal yoğunluktur:
$$ \frac{1}{16\pi^2\sigma^2} + c^2 \sigma^2 . $$ {#eq:tfrq-ridge}
:::

::: lean prop:tfrq-chirp
:::

Demek ki bir Gauss penceresi için her andaki en büyük değer, cıvıltının frekansının $\xi = cx$ doğrusu üzerindedir. 1\. maddenin nedeni şudur. $t = x + s$ ile üs $\pi c t^2 - 2\pi t \xi = (\pi c x^2 - 2\pi x \xi) + \pi c s^2 - 2\pi s (\xi - cx)$ olur, dolayısıyla şu geçerlidir:
$$ |V_g f(x, \xi)| = \Big| \int_{\mathbb{R}} e^{\pi i c s^2} \, \overline{g(s)} \, e^{-2\pi i s (\xi - cx)} \, ds \Big| . $$ {#eq:tfrq-chirp-stft}
@exr:tfrq-chirp, karmaşık bir Gauss fonksiyonunun dönüşümüyle, 2. maddeyi ister.

Varyansın iki terimi vardır. Birincisi, pencerenin frekanstaki yayılımının karesidir ve pencere büyüdüğünde küçülür. İkincisi, cıvıltının, pencerenin $\sigma$ yayılımı süresince aldığı $|c| \sigma$ yolunun karesidir. Çarpımları $\frac{c^2}{16\pi^2}$'dir, dolayısıyla toplam, terimler eşit olduğunda en küçüktür:
$$ \sigma^2 = \frac{1}{4\pi |c|} , \qquad \text{ve o zaman varyans şudur: } \frac{|c|}{2\pi} . $$ {#eq:tfrq-best-window}

::: example ex:tfrq-chirp (Islık için en iyi pencere)
Açılıştaki ıslık için $c$, saniyede $1000$ hertzdir. En iyi Gauss penceresi için $\sigma = \frac{1}{\sqrt{4000\pi}} = 8.92$ ms'dir ve sırtın standart sapması $\sqrt{\frac{1000}{2\pi}} = 12.6$ Hz'dir. $\sigma = 2.82$ ms'lik ya da $28.2$ ms'lik, yani en iyisinden bir $\sqrt{10}$ çarpanı kadar farklı olan bir pencere $28.4$ Hz verir.
:::

## Wigner dağılımı

Spektrogram pencereye bağlıdır. Sinyalin kendisi kendi penceresi olarak iş görebilir.

::: definition def:tfrq-wigner (Wigner dağılımı)
$f \in L^2(\mathbb{R})$'nin **Wigner dağılımı** (Wigner distribution) şudur:
$$ W_f(x, \xi) = \int_{\mathbb{R}} f\big( x + \tfrac s2 \big) \, \overline{f\big( x - \tfrac s2 \big)} \, e^{-2\pi i s \xi} \, ds . $$ {#eq:tfrq-wigner}
:::

::: lean def:tfrq-wigner
:::

Cauchy-Schwarz eşitsizliği gereğince integral yakınsar ve $|W_f(x, \xi)| \le 2 \lVert f \rVert^2$'dir. $s \to -s$ yerine koyması eşleniği verir, dolayısıyla $W_f$ gerçektir. Cıvıltı için, biçimsel olarak, integralin içindeki çarpım $e^{2\pi i c x s}$'dir ve $W_f$, $\xi = cx$ doğrusu üzerindeki deltadır. Bu, hiçbir pencere olmadan, kusursuz keskindir.

::: proposition prop:tfrq-wigner (Marjinaller ve çapraz terimler) {lean="none: the marginals of the Wigner distribution need Fourier inversion for Schwartz functions inside a double integral, which Mathlib does not give as a short proof"}
1. $f \in \mathcal{S}(\mathbb{R})$ ve bütün $x, \xi \in \mathbb{R}$ için şu geçerlidir:
$$ \int_{\mathbb{R}} W_f(x, \eta) \, d\eta = |f(x)|^2 , \qquad \int_{\mathbb{R}} W_f(y, \xi) \, dy = |\hat f(\xi)|^2 . $$ {#eq:tfrq-marginals}
2. $h(t) = 2^{1/4} e^{-\pi t^2}$, $d > 0$ ve $f(t) = h(t - d) + h(t + d)$ olsun. O zaman $W_h(x, \xi) = 2 e^{-2\pi (x^2 + \xi^2)}$'dir ve şu geçerlidir:
$$ W_f(x, \xi) = W_h(x - d, \xi) + W_h(x + d, \xi) + 2 \cos(4\pi d \xi) \, W_h(x, \xi) . $$ {#eq:tfrq-cross}
:::

::: proof
@exr:tfrq-marginals 1. maddeyi ister. 2\. maddede $h(x + \frac s2) h(x - \frac s2) = \sqrt2 \, e^{-2\pi x^2} e^{-\pi s^2/2}$'dir ve $e^{-\pi s^2/2}$'nin dönüşümü $\sqrt2 \, e^{-2\pi \xi^2}$'dir. Bu, $W_h$'yi verir. $f$ için @eq:tfrq-wigner içindeki çarpımın dört terimi vardır. İki kare $W_h(x \mp d, \xi)$'yi verir. $h(x + \frac s2 - d) \, h(x - \frac s2 + d)$ teriminde $s = r + 2d$ koyarız ve bu terim $e^{-4\pi i d \xi} \, W_h(x, \xi)$'yi verir. Son terim eşleniktir ve ikisinin toplamı $2 \cos(4\pi d \xi) W_h(x, \xi)$'dir.
:::

@eq:tfrq-cross içindeki üçüncü terim bir *çapraz terim*dir. $x = 0$'da, atımların arasında, tam ortada, sinyalin neredeyse $0$ olduğu yerde durur. $d$ küçük değilse atımların iki katı yüksekliktedir: orijinin yakınında $W_f \approx 4$, atımlarda $W_f \approx 2$'dir (@fig:tfrq-wigner). $\xi = \frac{1}{4d}$'de negatiftir. $x = 0$'da $\xi$ üzerinden integrali $2\sqrt2 \, e^{-2\pi d^2}$'dir; bu, birinci marjinalin gerektirdiği gibi, çok küçüktür. Birçok parçanın bir toplamında her çift arasında bir çapraz terim vardır ve bu, resmin okunmasını zorlaştırır.

::: figure fig:tfrq-wigner {fig=c6-tfrq-wigner width=0.8}
$x = \pm \frac32$'deki iki atımın Wigner dağılımı. Koyu bölgeler pozitif, kenarları kesikli çizgili taralı bölgeler negatiftir. Atımların arasında, $\xi$'de periyodu $\frac{1}{2d} = \frac13$ olan dalgalarıyla çapraz terim durur.
:::

Düzlemdeki bir olasılık yoğunluğu hiçbir zaman negatif değildir. $W_f$ ne zaman bir olasılık yoğunluğudur? Hudson'ın teoremi, $L^2(\mathbb{R})$'deki $f \neq 0$ için, ancak ve ancak $\operatorname{Re} \alpha > 0$ ile $f(t) = e^{-\alpha t^2 + \beta t + \gamma}$ ise her yerde $W_f \ge 0$ olduğunu söyler [@hudson1974]. Bunlar, taşınmış Gauss fonksiyonları ve bunların cıvıltılarla çarpımlarıdır. Öbür bütün sinyallerin bir yerde negatif değerleri vardır.

Spektrogramın hiçbir zaman negatif değeri yoktur ve spektrogram, bulanıklaştırılmış bir Wigner dağılımıdır:
$$ |V_g f(x, \xi)|^2 = \iint W_f(y, \eta) \, W_g(y - x, \eta - \xi) \, dy \, d\eta $$ {#eq:tfrq-smoothing}
[@grochenig2001, Bölüm 4]. Gauss penceresi için $W_g$, alanı Heisenberg kutusunun alanı olan bir tümsektir. Bulanıklık çapraz terimlerin dalgalarını giderir, sırtları da bulanıklaştırır.

::: check chk:tfrq-chirp
1. $f(t) = \cos(2\pi \cdot 5t) \cos(2\pi \cdot 100 t)$'nin analitik sinyalini ve, tanımlı olduğu yerlerde, anlık frekansını bulun.
2. $c$'si saniyede $100$ hertz olan bir cıvıltının sırtı hangi Gauss penceresi için en dardır?
3. $u(t) = e^{2\pi i \xi_0 t} f(t - x_0)$ için $W_u(x, \xi) = W_f(x - x_0, \xi - \xi_0)$ olduğunu gösterin.
:::
