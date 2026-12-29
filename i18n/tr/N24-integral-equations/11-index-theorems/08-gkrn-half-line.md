---
title: Yarı doğru
source: content/N24-integral-equations/11-index-theorems/08-gkrn-half-line.md
source_hash: "e012b06d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:whop-krein kısmındaki $t(\omega) = \frac{\omega - i}{\omega + i}$ fonksiyonu gerçek doğruyu, 1 noktası dışında çember üzerine gönderir. Bölüm 9'da, Toeplitz operatörleri için $z$'nin oynadığı rolü oynadı. Bu kısım bunun bir benzerlikten daha fazlası olduğunu gösterir. Üniter bir dönüşüm $H^2$'yi $L^2(0, \infty)$'a taşır ve sembolü sürekli olan her Toeplitz operatörünü bir Wiener-Hopf operatörüne taşır. Demek ki indeks teoremi yarı doğru üzerinde, Bölüm 9'dakinden daha büyük bir sembol sınıfı için geçerlidir.

## Çemberden doğruya

$t$ dönüşümü $-\infty, -1, 0, 1, \infty$'u $1, i, -1, -i, 1$'e gönderir, dolayısıyla $\omega$, $-\infty$'dan $\infty$'a giderken $t(\omega)$ çemberi pozitif yönde bir kez dolanır (@fig:gkrn-cayley). Ters dönüşüm $\omega = i \, \frac{1 + z}{1 - z}$'dir. $z = e^{i\theta} = t(\omega)$ ile
$$ dm = \frac{d\theta}{2\pi} = \frac{1}{2\pi} \Big| \frac{dt}{d\omega} \Big| \, d\omega = \frac{d\omega}{\pi (1 + \omega^2)} . $$ {#eq:gkrn-cayley-measure}

::: figure fig:gkrn-cayley {fig=n24-gkrn-cayley width=0.85}
$t(\omega) = \frac{\omega - i}{\omega + i}$ dönüşümü. Solda: işaretlenmiş beş noktasıyla $\omega$ düzlemindeki gerçek doğru ve üst yarı düzlem (boyalı). Sağda: bunların görüntüleri, birim çember üzerinde ve içinde. Üst yarı düzlem diske, $i$ noktası 0'a gider. Doğrunun iki ucu da $z = 1$'e gider.
:::

Bölüm 9'un dönüşümünü, onu üniter yapan çarpanla kullanırız:
$$ (\mathcal{F}u)(\omega) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^\infty u(x) \, e^{i\omega x} \, dx $$ {#eq:gkrn-fourier}
Dönüşüm $L^2(\mathbb{R})$ üzerindedir (@rem:whop-transform). $L^2(0, \infty)$'u, $(-\infty, 0)$ üzerinde 0 olan $u \in L^2(\mathbb{R})$'lerin uzayı olarak görürüz. $P_{>}$, $L^2(\mathbb{R})$'nin onun üzerine ortogonal izdüşümü, yani $(0, \infty)$'un gösterge fonksiyonuyla çarpma olsun.

$W_\sigma$ operatörü @def:whop-operator tanımında, $k \in L^1(\mathbb{R})$ ile $\sigma = 1 - \hat k$ için tanımlandı. $L^2$ üzerinde yalnızca $\sigma$'nın sınırlı olması gerekir. $\sigma$, $\mathbb{R}$ üzerinde sürekliyse ve $\omega \to -\infty$ ve $\omega \to \infty$ iken aynı sonlu $\sigma(\infty)$ limiti varsa $\sigma$'ya *limitleri eşit sürekli* deriz. Başka bir deyişle, $\sigma(\omega) = a(t(\omega))$ ve $a(1) = \sigma(\infty)$ olan bir $a \in C(\mathbb{T})$ vardır.

::: definition def:gkrn-wiener-hopf (Sembolü sürekli olan Wiener-Hopf operatörü) {lean="none: rests on the Fourier transform on the space L2 and a projection; Mathlib has no Wiener-Hopf operators"}
$\sigma$ limitleri eşit sürekli olsun. $L^2(0, \infty)$ üzerindeki $W_\sigma$ operatörü şudur:
$$ W_\sigma u = P_{>} \, \mathcal{F}^{-1} \big( \sigma \cdot \mathcal{F}u \big) . $$ {#eq:gkrn-wiener-hopf}
:::

$\sigma = 1 - \hat k$ için bu, Bölüm 9'un operatörüdür. $u \in L^1 \cap L^2$ için $k * u$'nun dönüşümü $\hat k \, \hat u$'dur, dolayısıyla $\mathcal{F}^{-1}(\sigma \mathcal{F}u) = u - k * u$'dur. İki taraf da $L^2$ üzerinde sınırlı operatörlerdir ve böyle $u$'lar yoğundur. Yeni tanımda $\lVert W_\sigma \rVert \le \sup |\sigma|$'dır.

::: proposition prop:gkrn-cayley (Yarı doğru üzerinde Toeplitz operatörleri) {lean="none: the library has no Hardy space of the circle and no Wiener-Hopf operators"}
$f \in L^2(\mathbb{T})$ için şöyle olsun:
$$ (Uf)(\omega) = \frac{1}{\sqrt\pi \, (\omega + i)} \, f\Big( \frac{\omega - i}{\omega + i} \Big) . $$ {#eq:gkrn-cayley}

1. $U$, $L^2(\mathbb{T})$'den $L^2(\mathbb{R})$ üzerine üniter bir operatördür ve $U H^2 = \mathcal{F} L^2(0, \infty)$'dur.
2. $\Phi = \mathcal{F}^{-1} U$, $H^2$'den $L^2(0, \infty)$ üzerine bir operatör olarak alınsın. $a \in C(\mathbb{T})$ ve $\sigma(\omega) = a(t(\omega))$ ise
$$ W_\sigma = \Phi \, T(a) \, \Phi^{-1} . $$ {#eq:gkrn-equivalence}
:::

::: proof
1. @eq:gkrn-cayley-measure gereğince $\int_{\mathbb{R}} |Uf|^2 \, d\omega = \int_{\mathbb{R}} \frac{|f(t(\omega))|^2}{\pi(\omega^2 + 1)} \, d\omega = \int_{\mathbb{T}} |f|^2 \, dm$'dir. Demek ki $U$ normu korur. Örtendir, çünkü her $h \in L^2(\mathbb{R})$, $f(t(\omega)) = \sqrt\pi \, (\omega + i) \, h(\omega)$ ile $Uf$'dir.

$n \ge 0$ olsun. O zaman
$$ (U z^n)(\omega) = \frac{1}{\sqrt\pi} \, \frac{1}{\omega + i} \, \Big( \frac{\omega - i}{\omega + i} \Big)^n . $$ {#eq:gkrn-laguerre}
$n = 0$ için bu, $(0, \infty)$ üzerindeki $e^{-x}$ fonksiyonunun dönüşümünün bir katıdır, çünkü $\int_0^\infty e^{-x + i\omega x} \, dx = \frac{1}{1 - i\omega} = \frac{i}{\omega + i}$'dir. Şimdi $t(\omega) = 1 - 2 \, \frac{i}{\omega + i}$'dir ve bir evrişimin dönüşümü bir çarpımdır. Demek ki $u \in L^2(0, \infty)$ için $t$ ile $\mathcal{F}u$'nun çarpımı, $u(x) - 2\int_0^x e^{-(x-y)} u(y) \, dy$ fonksiyonunun dönüşümüdür. Bu, @eq:whop-shifts içindeki birinci operatördür. Yeni fonksiyon da $(-\infty, 0)$ üzerinde 0'dır. Demek ki her $n \ge 0$ için $U z^n \in \mathcal{F} L^2(0, \infty)$'dur. Bu uzay kapalıdır ve $z^n$, $n \ge 0$, kuvvetleri $H^2$'yi gerer, dolayısıyla $U H^2 \subseteq \mathcal{F} L^2(0, \infty)$'dur.

$n \ge 1$ olsun. Gerçek doğru üzerinde
$$ (U z^{-n})(\omega) = \frac{1}{\sqrt\pi} \, \frac{(\omega + i)^{n-1}}{(\omega - i)^n} = \overline{(U z^{n-1})(\omega)} . $$
$h = \mathcal{F}u$ ise $\overline{h}$, $\overline{u(-x)}$'in dönüşümüdür. Demek ki $U z^{-n} \in \mathcal{F} L^2(-\infty, 0)$'dır ve $U$, $H^2$'nin ortogonal tümleyenini $\mathcal{F} L^2(-\infty, 0)$'ın içine gönderir. $\mathcal{F} L^2(0, \infty)$ ve $\mathcal{F} L^2(-\infty, 0)$ uzayları birbirinin ortogonal tümleyenidir ve $U$ örtendir. Demek ki iki kapsama da eşitliktir.

2. Tanımdan $U(af) = \sigma \cdot Uf$'dir. 1\. madde gereğince $U$, $H^2$ üzerine $P$ izdüşümünü $\mathcal{F} L^2(0, \infty)$ üzerine izdüşüme, yani $\mathcal{F} P_{>} \mathcal{F}^{-1}$'e taşır. Demek ki $f \in H^2$ ve $u = \Phi f$ için, yani $\mathcal{F} u = Uf$ iken,
$$ \Phi \, T(a) f = \mathcal{F}^{-1} U P(af) = P_{>} \mathcal{F}^{-1}(\sigma \cdot Uf) = P_{>} \mathcal{F}^{-1}(\sigma \cdot \mathcal{F}u) = W_\sigma u . $$
:::

Demek ki $z$'nin kuvvetleri yarı doğru üzerindeki fonksiyonlara karşılık gelir. $n = 0$ ile @eq:gkrn-laguerre gereğince $\Phi 1$, $e^{-x}$'in bir katıdır. $\Phi z^n$ fonksiyonu, $e^{-x}$ ile $n$. dereceden bir polinomun çarpımıdır, çünkü sembolü $t$ olan operatör bu biçimi korur. Bu fonksiyonlar $L^2(0, \infty)$'un bir ortonormal tabanıdır ve bu tabanda $W_\sigma$'nın matrisi $a$'nın Toeplitz matrisidir. @eq:whop-shifts içindeki $W_t$ ve $W_{1/t}$ operatörleri iki kaydırmadır.

## Yarı doğru üzerinde indeks

$\sigma$'nın $\mathbb{R}$ üzerinde sıfırı olmasın ve $\sigma(\infty) \ne 0$ olsun. Bölüm 9'daki gibi $\operatorname{wind} \sigma$, $\omega$, $-\infty$'dan $\infty$'a giderken $\sigma(\omega)$'nın 0'ın çevresindeki tur sayısıdır. Bu, çember üzerinde $a(t(\omega)) = \sigma(\omega)$ olan $a$ fonksiyonunun dolanım sayısıdır (@def:rhpr-index).

::: theorem thm:gkrn-half-line (Yarı doğru üzerinde indeks) {lean="none: rests on thm:gkrn-gohberg-krein"}
$\sigma$ limitleri eşit sürekli olsun ve $K$, $L^2(0, \infty)$ üzerinde kompakt bir operatör olsun.

1. $W_\sigma + K$, $L^2(0, \infty)$ üzerinde, ancak ve ancak $\sigma$'nın $\mathbb{R}$ üzerinde sıfırı yoksa ve $\sigma(\infty) \ne 0$ ise bir Fredholm operatörüdür. Bu durumda $\operatorname{ind}(W_\sigma + K) = -\operatorname{wind} \sigma$'dır.
2. $W_\sigma$, ancak ve ancak buna ek olarak $\operatorname{wind} \sigma = 0$ ise tersinirdir. $\operatorname{wind} \sigma > 0$ için birebir, $\operatorname{wind} \sigma < 0$ için örtendir.
:::

::: proof
$a \in C(\mathbb{T})$, $a(t(\omega)) = \sigma(\omega)$ ve $a(1) = \sigma(\infty)$ olan fonksiyon olsun. @prop:gkrn-cayley gereğince $W_\sigma + K = \Phi \big( T(a) + \Phi^{-1} K \Phi \big) \Phi^{-1}$'dir ve $\Phi^{-1} K \Phi$ kompakttır. Demek ki $W_\sigma + K$, ancak ve ancak $T(a) + \Phi^{-1} K \Phi$ bir Fredholm operatörüyse bir Fredholm operatörüdür ve iki operatörün indeksleri eşittir. $a$ fonksiyonunun, ancak ve ancak $\sigma$'nın sıfırı yoksa ve $\sigma(\infty) \ne 0$ ise sıfırı yoktur. $t(\omega)$ çemberi pozitif yönde dolandığından $\operatorname{wind} a$, $\omega$, $-\infty$'dan $\infty$'a giderken $\sigma(\omega)$'nın tur sayısıdır. Şimdi 1. madde @thm:gkrn-gohberg-krein teoremidir. 2\. madde, @thm:gkrn-spectrum ile birlikte @eq:gkrn-both-dimensions eşitlikleridir.
:::

$\sigma$ yerine $\sigma - \lambda$ ile $W_\sigma$'nın spektrumunu elde ederiz: spektrum, $\sigma(\mathbb{R}) \cup \{\sigma(\infty)\}$ kapalı eğrisi ile, çevrelerinde eğrinin dolanım sayısının 0'dan farklı olduğu bütün noktalardır. $p = 2$ için teorem, $\sigma(\omega) = \frac{\omega^2 + 1 - 2\lambda}{\omega^2 + 1}$'in gerçek bir sıfırının olduğu @prop:whop-critical önermesini içerir.

::: example ex:gkrn-slow-symbol (Bölüm 9'un dışında bir sembol)
Şöyle olsun:
$$ g(\omega) = \frac{\omega}{(1 + |\omega|) \, \log(e + |\omega|)} , \qquad \sigma(\omega) = \frac{\omega - i}{\omega + i} \, \Big( 1 + \tfrac12 g(\omega) \Big) . $$ {#eq:gkrn-slow-symbol}
$g$ fonksiyonu gerçek değerlidir, tek fonksiyondur ve süreklidir; $|g| < 1$'dir ve $\omega \to \pm\infty$ iken $g(\omega) \to 0$'dır, ama yalnızca $\frac{1}{\log |\omega|}$ kadar yavaş. Demek ki $\sigma$ limitleri eşit süreklidir ve $\sigma(\infty) = 1$'dir. $1 + \frac12 g$ çarpanı pozitiftir, dolayısıyla $\operatorname{wind} \sigma = 1$'dir. Teorem gereğince $W_\sigma$, $L^2(0, \infty)$ üzerinde birebirdir ve bir koşulu vardır.

Bu, Bölüm 9'dan çıkmaz, çünkü $\sigma - 1$, $L^1(\mathbb{R})$'deki bir fonksiyonun dönüşümü değildir. Bunu önce $g$ için gösteriyoruz. $h \in L^1(\mathbb{R})$ ile $g = \hat h$ olduğunu varsayın. $g$ tek fonksiyon olduğundan $h(x)$ yerine $\frac12(h(x) - h(-x))$ koyabiliriz. O zaman $g(\omega) = 2i \int_0^\infty h(x) \sin(\omega x) \, dx$'tir ve $R > 1$ için
$$ \int_1^R \frac{g(\omega)}{\omega} \, d\omega = 2i \int_0^\infty h(x) \int_x^{Rx} \frac{\sin v}{v} \, dv \, dx . $$
İçteki integral bütün $x$ ve $R$'ler için sınırlıdır, dolayısıyla sağ taraf sınırlıdır. Ama sol taraf, $\log \log R$ gibi sınırsız büyüyen $\int_1^R \frac{d\omega}{(1 + \omega) \log(e + \omega)}$'dır. Demek ki $g$ böyle bir dönüşüm değildir. $\sigma - 1$ böyle olsaydı $\sigma$ ve $\frac1t$, $k \in L^1(\mathbb{R})$ ile $\text{sabit} + \hat k$ biçiminde olurdu. Çarpımlar bu biçimi korur ve $\frac12 g = \frac{\sigma}{t} - 1$ de 0 sabitiyle bu biçimde olurdu.
:::

@thm:whop-krein ile karşılaştırınca ne kazanırız, ne kaybederiz?

| | @thm:whop-krein | @thm:gkrn-half-line |
| --- | --- | --- |
| semboller | $k \in L^1$ ile $\sigma = 1 - \hat k$ | limitleri eşit bütün sürekli $\sigma$'lar |
| uzaylar | $1 \le p \le \infty$ için $L^p(0, \infty)$ | yalnızca $L^2(0, \infty)$ |
| yöntem | $\sigma$'nın çarpanlara ayrılması | eğrinin deformasyonu |
| sonuç | formül olarak ters, sıfır uzayı vektörleri ve koşullar | boyutlar |
| kompakt terimler | ele alınmaz | olabilir |
| sıfırı olan semboller | bir örnek (@prop:whop-critical) | hiçbir zaman Fredholm operatörü değil |

$L^2$ üzerinde, sembolü küçük olan bir operatörün normu da küçüktür, çünkü $\lVert W_\sigma \rVert \le \sup |\sigma|$'dır. Burada sürekliliğin yetmesinin nedeni budur. $p \ne 2$ için bu sınır geçerli değildir.

::: pitfall pit:gkrn-infinity (Sonsuzdaki nokta)
$\mathbb{R}$ üzerinde sürekli ve sıfırı olmayan bir $\sigma$ fonksiyonu yetmez. $\sigma(\infty)$ limiti de $a$'nın bir değeridir, $z = 1$'deki değeri, ve 0'dan farklı olmalıdır. $\sigma = -\hat k$ için, yani yarı doğru üzerinde birinci tür bir denklem için $\sigma(\infty) = 0$'dır ve operatör hiçbir zaman bir Fredholm operatörü değildir. $-\infty$ ve $\infty$'daki limitler farklıysa $a$'nın $z = 1$'de bir sıçraması vardır. @sec:gkrn-systems kısmı böyle sembolleri ele alır.
:::

::: check chk:gkrn-half-line
1. $\sigma(\omega) = \frac{\omega^2}{\omega^2 + 1}$'e hangi $a \in C(\mathbb{T})$ aittir? $W_\sigma$ bir Fredholm operatörü müdür?
2. $\sigma(\omega) = \Big( \frac{\omega + i}{\omega - i} \Big)^2$ için $W_\sigma$'nın indeksini ve $z$'nin sıfır uzayı vektörlerine karşılık gelen kuvvetlerini bulun.
3. $W_\sigma^* = W_{\overline{\sigma}}$ olduğunu gösterin.
:::
