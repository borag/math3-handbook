---
title: "Kararlılık"
source: content/N24-integral-equations/04-abel-radon/09-abeq-stability.md
source_hash: "734fc909"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki $f$ fonksiyonunun doğru integralleri neredeyse aynı. Birbirlerinden ne kadar uzak olabilirler? Radyal fonksiyonlar için cevap @sec:abeq-loss kısmından gelir: doğru integrali dönüşümü, $p^2$ değişkenine göre $\frac12$ mertebeli bir integraldir. Bütün fonksiyonlar için Fourier dönüşümü kesin bir cevap verir.

$f \in L^1(\mathbb{R}^2)$ için N8'deki gibi $\hat f(\xi) = \int f(x) \, e^{-2\pi i x \cdot \xi} \, dx$ kullanırız. Bir dönme düzlemin ölçüsünü korur, dolayısıyla Fubini teoremi gereğince $Rf(\varphi, p)$ her $\varphi$ ve hemen her $p$ için vardır ve $\int |Rf(\varphi, p)| \, dp \le \lVert f \rVert_1$'dir. $\hat g(\varphi, \sigma) = \int Rf(\varphi, p) \, e^{-2\pi i p \sigma} \, dp$, $p$'ye göre dönüşüm olsun. Doğrunun noktaları $x \cdot \theta = p$'yi sağlar, dolayısıyla Fubini gereğince şu geçerlidir:
$$ \hat g(\varphi, \sigma) = \int_{-\infty}^\infty \int_{-\infty}^\infty f(p\theta + t\theta^\perp) \, e^{-2\pi i \sigma p} \, dt \, dp = \hat f(\sigma \theta) . $$ {#eq:abeq-slice}
Demek ki $\theta$'ya dik bütün doğrular üzerinden integraller, $\hat f$'yi 0'dan $\theta$ yönünde geçen doğru üzerinde verir.

::: theorem thm:abeq-stability (Yarım türev) {lean="none: Mathlib has no Radon transform"}
$f \in L^1(\mathbb{R}^2) \cap L^2(\mathbb{R}^2)$ olsun.

1. Şu geçerlidir:
$$ \lVert f \rVert_2^2 = \int_0^\pi \int_{-\infty}^\infty |\sigma| \, |\hat g(\varphi, \sigma)|^2 \, d\sigma \, d\varphi . $$ {#eq:abeq-stability}
2. $0 \le N_1 \le N_2 < \infty$ olsun ve $N_1 \le |\xi| \le N_2$ değilse $\hat f(\xi) = 0$ olsun. $\lVert Rf \rVert^2 = \int_0^\pi \int_{-\infty}^\infty |Rf(\varphi, p)|^2 \, dp \, d\varphi$ alın. O zaman şu geçerlidir:
$$ \sqrt{N_1} \, \lVert Rf \rVert \le \lVert f \rVert_2 \le \sqrt{N_2} \, \lVert Rf \rVert . $$ {#eq:abeq-band}
:::

::: proof
*Madde 1.* Plancherel teoremi gereğince $\lVert f \rVert_2^2 = \int |\hat f(\xi)|^2 \, d\xi$'dir (@thm:plch-plancherel). Kutupsal koordinatlarla (@thm:cvar-polar) bu, $\int_0^{2\pi} \int_0^\infty |\hat f(\sigma\theta)|^2 \, \sigma \, d\sigma \, d\varphi$'dir. $\pi$ ile $2\pi$ arasındaki $\varphi$ için $\sigma\theta$ noktasını $\varphi - \pi$ açısıyla ve $\sigma$'nın yerinde $-\sigma$ ile yazarız. Demek ki integral $\int_0^\pi \int_{-\infty}^\infty |\hat f(\sigma\theta)|^2 \, |\sigma| \, d\sigma \, d\varphi$'dir. Şimdi @eq:abeq-slice eşitliğini kullanın.

*Madde 2.* $\varphi$'yi sabitleyin. $\hat g(\varphi, \cdot)$ fonksiyonu süreklidir ve $[-N_2, N_2]$'nin dışında 0'dır. Demek ki $L^1$'de ve $L^2$'dedir. Ters çevirme formülü (@thm:ftr-inversion) gereğince hemen her $p$ için $Rf(\varphi, p) = \int \hat g(\varphi, \sigma) \, e^{2\pi i p \sigma} \, d\sigma$'dır. Plancherel teoremi gereğince $\int |Rf(\varphi, p)|^2 \, dp = \int |\hat g(\varphi, \sigma)|^2 \, d\sigma$'dır. @eq:abeq-stability ifadesinde $\hat g \ne 0$ olan yerde $|\sigma|$ çarpanı $N_1$ ile $N_2$ arasındadır. Bu, @eq:abeq-band eşitsizliklerini verir.
:::

$Rf$'nin $p$'ye göre bir türevi $\hat g(\varphi, \sigma)$'yı $2\pi i \sigma$ ile çarpar. @eq:abeq-stability ifadesinde $\hat g$'nin önünde yalnızca $|\sigma|^{1/2}$ çarpanı durur. Demek ki $R$'nin ters çevrilmesi, $J^{1/2}$'ninki gibi, yarım türev yitirir. Verideki, $N$'ye yakın frekanslardan oluşan bir hata $\sqrt N$ çarpanıyla büyür.

::: example ex:abeq-wave (Az doğrunun gördüğü bir dalga)
$N > 0$ ile $f(x) = e^{-\pi |x|^2} \cos 2\pi N x_1$ olsun. Bu, birim uzunlukta $N$ periyodu olan bir dalgadır ve en büyük değeri 1'dir. Dönüşümü, $e = (1, 0)$ ile, $\hat f(\xi) = \frac12 e^{-\pi |\xi - N e|^2} + \frac12 e^{-\pi |\xi + N e|^2}$'dir. @eq:abeq-slice ve $|\sigma\theta - Ne|^2 = (\sigma - N \cos \varphi)^2 + N^2 \sin^2 \varphi$ gereğince şunu elde ederiz:
$$ Rf(\varphi, p) = e^{-\pi p^2} \, e^{-\pi N^2 \sin^2 \varphi} \, \cos(2\pi N p \cos \varphi) . $$ {#eq:abeq-wave}
Onu yalnızca dalganın tepelerine neredeyse paralel olan, $\varphi$'si 0'a ya da $\pi$'ye yakın doğrular görür. Öteki bütün doğrularda tepeler çukurları götürür.

| $N$ | 1 | 4 | 16 | 64 |
| --- | --- | --- | --- | --- |
| $\lVert f \rVert_2$ | 0.5005 | 0.5000 | 0.5000 | 0.5000 |
| $\lVert Rf \rVert$ | 0.5148 | 0.2503 | 0.1250 | 0.0625 |
| bölüm | 0.9722 | 1.9975 | 3.9997 | 8.0000 |

$\frac{\lVert f \rVert_2}{\lVert Rf \rVert}$ bölümü $\sqrt N$'ye yakındır. Demek ki @eq:abeq-band sınırının mertebesi doğrudur.
:::

## Hangi fonksiyonlar doğru integralleridir?

Bir tarayıcıdan gelen veride hatalar vardır, dolayısıyla veri tam olarak bir fonksiyonun doğru integralleri değildir. Bunu nasıl görebiliriz? Bir test @eq:abeq-even eşitliğidir. Başkaları da şunlardır.

::: proposition prop:abeq-moments (Doğru integrallerinin momentleri) {lean="none: Mathlib has no Radon transform"}
$m \ge 0$ bir tam sayı ve $f$, $\int (1 + |x|)^m |f(x)| \, dx < \infty$ olan bir Borel fonksiyonu olsun. O zaman her $\varphi$ için şu geçerlidir:
$$ \int_{-\infty}^\infty p^m \, Rf(\varphi, p) \, dp = \sum_{j=0}^m \binom mj \cos^{m-j} \varphi \, \sin^j \varphi \int_{\mathbb{R}^2} x_1^{m-j} x_2^j \, f(x) \, dx . $$ {#eq:abeq-moments}
:::

::: proof
Doğru üzerinde $p = x \cdot \theta$'dır ve $|x \cdot \theta|^m |f(x)| \le (1 + |x|)^m |f(x)|$ integrallenebilirdir. Demek ki Fubini teoremi gereğince sol yan $\int (x \cdot \theta)^m f(x) \, dx$'tir. Şimdi $(x_1 \cos \varphi + x_2 \sin \varphi)^m$, $\binom mj (x_1 \cos \varphi)^{m-j} (x_2 \sin \varphi)^j$ terimlerinin toplamıdır. Bunların her birinin $f$ ile çarpımı integrallenebilirdir.
:::

Sağ yan, $\cos \varphi$ ve $\sin \varphi$'nin $m$. dereceden homojen bir polinomudur. $m = 0$ için toplam kütledir ve bu, açıya bağlı değildir. $m = 1$ için kütle merkezinin izdüşümünün kütleyle çarpımıdır.

::: definition def:abeq-moment-conditions (Moment koşulları) {lean="none: Mathlib has no Radon transform"}
$g$, $\mathbb{R} \times \mathbb{R}$ üzerinde, bütün $\varphi$'ler ve bütün $m \ge 0$ tam sayıları için $\int |p|^m |g(\varphi, p)| \, dp < \infty$ olan bir fonksiyon olsun. Her $m$ için, iki değişkenli, $m$. dereceden ve şu eşitliği sağlayan homojen bir $P_m$ polinomu varsa $g$, **Radon dönüşümü için moment koşulları** (moment conditions for the Radon transform) denen koşulları sağlar:
$$ \int_{-\infty}^\infty p^m \, g(\varphi, p) \, dp = P_m(\cos \varphi, \sin \varphi) \qquad \text{şunların hepsi için: } \varphi . $$ {#eq:abeq-moment-conditions}
:::

::: example ex:abeq-moments-disc (İlk iki test)
@ex:abeq-off-center içindeki daire için kütle $0.09 \pi = 0.2827$ ve kütle merkezi $(0.5, 0)$'dır. Demek ki her açı için $\int Rf(\varphi, p) \, dp = 0.2827$ ve $\int p \, Rf(\varphi, p) \, dp = 0.1414 \cos \varphi$'dir. Cisim ölçüm sırasında hareket ederse birinci test yine sağlanır, ama ikincisi genel olarak sağlanmaz.
:::

Pürüzsüz fonksiyonlar için iki test görüntü kümesini tam olarak betimler. Teoremi Helgason ve Donald Ludwig buldu [@helgason1965; @ludwig1966]. $g$ sonsuz kez türevlenebilir ve $\varphi$'ye göre $2\pi$ periyotlu olsun. Türevlerinin her biri, $\varphi$'ye göre düzgün olarak, $\frac{1}{|p|}$'nin her kuvvetinden hızlı azalsın. O zaman bir $f$ Schwartz fonksiyonuyla $g = Rf$ olması için gerek ve yeter koşul, $g(\varphi + \pi, -p) = g(\varphi, p)$ olması ve $g$'nin moment koşullarını sağlamasıdır. Koşulların gerekli olduğunu ispatladık. Yeterli oldukları [@natterer2001, Bölüm 2] içinde ispatlanır ve bunu kullanmıyoruz.

Moment koşulları o ispatta ne işe yarar? $g$ çift ise $\hat g(\varphi, \sigma)$, $\sigma \ne 0$ için $\sigma\theta$ noktasının bir fonksiyonudur ve bu fonksiyon $\hat f$ olmalıdır. 0 noktasında bütün açılar buluşur. Moment koşulları fonksiyonun orada pürüzsüz olduğunu söyler.

::: check chk:abeq-stability
1. $f(x - a)$ fonksiyonunun doğru integralleri $Rf(\varphi, p - a \cdot \theta)$'dır. $\hat g(\varphi, \sigma)$ hangi çarpanı alır? @eq:abeq-stability değişir mi?
2. $g(\varphi, p) = (1 + \cos 2\varphi) \, e^{-\pi p^2}$, bir $f$ Schwartz fonksiyonu için $Rf$ fonksiyonu mudur?
3. @ex:abeq-wave içinde $\varphi$'si $5^\circ$ ile $175^\circ$ arasında olan doğrular biliniyor. $N = 16$ için onlar üzerinden integraller en çok ne kadar büyüktür?
:::
