---
title: "Tutmak ve birleştirmek"
source: content/C6-signal-processing/02-sampling/05-smpl-hold.md
source_hash: "a94f8798"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir hoparlörün bir listeye değil, her anda bir gerilime ihtiyacı vardır. Örnekleme serisinin her değeri, geçmişteki ve gelecekteki bütün örnekleri ister. Bu yüzden bir telefondaki dönüştürücü daha basit bir şey yapar. Gerilimi, bir sonraki örnek gelene kadar örnekteki değerinde tutar. Bu merdiven doğru fonksiyondan ne kadar uzaktır?

## Merdivenler ve doğru parçaları

$0$, $1$, $2$ zamanlarında $3$, $5$, $4$ örneklerini alın. Merdiven $[0, 1)$ üzerinde $3$, $[1, 2)$ üzerinde $5$'tir. Noktaları doğru parçalarıyla birleştirmek $\frac12$ zamanında $4$, $\frac32$ zamanında $4.5$ verir.

::: definition def:smpl-hold (Sıfırıncı mertebeden tutma)
$x$, $F$ hızında bir sinyal olsun. $x$'in **sıfırıncı mertebeden tutma**sı (zero-order hold), $\frac nF \le t < \frac{n + 1}{F}$ için $Hx(t) = x[n]$ olan $Hx$ fonksiyonudur. $Lx$ fonksiyonu süreklidir, $\frac nF$ zamanlarında $x[n]$ değerlerini alır ve bunların arasında doğrusaldır.
:::

::: lean def:smpl-hold
:::

::: proposition prop:smpl-hold (Tutmanın ve doğru parçalarının çarpanları) {lean="none: the Fourier transforms of the hold and line signals need the Fourier transform of a box and a triangle in sinc form, which Mathlib does not have"}
$F > 0$ ve $x$, $\sum_n |x[n]| < \infty$ olan bir sinyal olsun. Her gerçek $\xi$ için şunlar geçerlidir:
$$ \widehat{Hx}(\xi) = \frac1F\, e^{-\pi i \xi/F} \operatorname{sinc}\Big( \frac \xi F \Big)\, \hat x\Big( \frac{2\pi \xi}{F} \Big) \quad \text{ve} \quad \widehat{Lx}(\xi) = \frac1F \operatorname{sinc}\Big( \frac \xi F \Big)^2 \hat x\Big( \frac{2\pi \xi}{F} \Big) . $$ {#eq:smpl-hold}
İkinci türevi sürekli ve $|f''| \le M$ olan gerçek bir $f$ fonksiyonu için $x[n] = f(\frac nF)$ ise her $t$ için $|f(t) - Lx(t)| \le \frac{M}{8F^2}$ olur.
:::

İspatın fikri şudur: $Hx$, her örnek için bir tane olmak üzere kutuların bir toplamı, $Lx$ ise üçgenlerin bir toplamıdır ve bir üçgen iki kutunun evrişimidir. @exr:smpl-hold ayrıntıları ister.

$f$, @thm:smpl-spectrum teoreminin 1. maddesindeki varsayımları sağlıyorsa @eq:smpl-spectrum eşitliğini @eq:smpl-hold içine koyabiliriz. O zaman $\widehat{Hx}(\xi) = e^{-\pi i \xi/F} \operatorname{sinc}(\frac \xi F) \sum_k \hat f(\xi + kF)$ olur. Demek ki merdivenin üç etkisi vardır. $e^{-\pi i \xi/F}$ çarpanı yarım adımlık bir gecikmedir. $\operatorname{sinc}(\frac \xi F)$ çarpanı bandın yüksek tonlarını zayıflatır. $k \ne 0$ olan kopyalar ise daha küçüktür ama hâlâ oradadır. @fig:smpl-hold içindeki resim çarpanları gösterir.

::: figure fig:smpl-hold {fig=c6-smpl-hold width=0.95}
(a) $F = 1$ ile, bir fonksiyon (ince), örnekleri, bunların sıfırıncı mertebeden tutması (düz) ve örneklerin arasındaki doğru parçaları (kesikli). (b) Tutmanın $|\operatorname{sinc}(\frac \xi F)|$ çarpanı (düz) ve doğru parçalarının $\operatorname{sinc}(\frac \xi F)^2$ çarpanı (kesikli).
:::

[[decibel|Desibel]] cinsinden bir $g$ kazancı $20 \log_{10} g$'dir. $\xi = \frac F2$'de tutmanın kazancı $\operatorname{sinc}(\frac12) = \frac2\pi$, yani $-3.92$ dB'dir. Doğru parçalarınınki bunun karesi, yani $-7.84$ dB'dir.

::: example ex:smpl-hold (Tutmadan sonra tek bir ton)
$\cos(2\pi \cdot 1000\, t)$ tonu saniyede $8000$ örnekle örnekleniyor ve tutuluyor. Bantta, $1000$ Hz'de, kazancı $\operatorname{sinc}(\frac18) = 0.974$ olan ton vardır; bu $0.22$ dB'lik bir kayıptır. Tonun kopyaları $8000 - 1000 = 7000$ Hz'de $|\operatorname{sinc}(\frac78)| = 0.139$ kazancıyla, $9000$ Hz'de $|\operatorname{sinc}(\frac98)| = 0.108$ kazancıyla ve sonra $15\,000$ ve $17\,000$ Hz'de ve böylece devam eden yerlerdedir. Bunlar merdivenin keskin köşeleridir.
:::

İki çare vardır. Dönüştürücüden sonraki bir filtre kopyaları giderir ve bantta $\frac{1}{\operatorname{sinc}(\xi/F)}$ kazancı kaybı düzeltir. İkinci çare daha yüksek bir hızdır. $F$ dört katına çıkarsa müziğin bandı $\frac{F}{8}$'de biter; orada tutma yalnızca $0.22$ dB kaybettirir ve ilk kopya uzaktadır. Bu yüzden dönüştürücüler önce eski örneklerin arasına yeni örnekler hesaplar (@sec:smpl-rate), sonra tutar.

::: check chk:smpl-hold
1. Tutmanın çarpanı hangi frekanslarda $0$'dır? Tutma sabit bir sinyale ne yapar?
2. Hız iki katına çıkarıldığında, doğru parçalarının hatası için sınır nasıl değişir?
:::
