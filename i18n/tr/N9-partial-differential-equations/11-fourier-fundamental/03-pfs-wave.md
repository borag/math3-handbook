---
title: "Dalgalar"
source: content/N9-partial-differential-equations/11-fourier-fundamental/03-pfs-wave.md
source_hash: "378855d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dönüşümü aynı olan üç çekirdek

$\Box = \partial_t^2 - \Delta$ dalga operatörü (hız $1$) için $x$'e göre dönüşümü alın. $t = 0$'da $u = 0$ ve $u_t = h$ ile $u_{tt} = \Delta u$'nun çözümü için, @eq:fpde-wave-factors içindeki şu çarpanla $\hat u(\xi, t) = S_t(\xi) \hat h(\xi)$'dir:
$$ S_t(\xi) = \frac{\sin(2\pi t|\xi|)}{2\pi|\xi|} \quad (\xi \ne 0) , \qquad S_t(0) = t . $$ {#eq:pfs-wave-factor}
$0$ noktasındaki bir itme, $\hat h = 1$ ile $h = \delta$'dır. Demek ki $t$ anındaki etkisi $S_t$'nin ters dönüşümüdür. $S_t$ fonksiyonu, $n = 1$ için bile, integrallenebilir değildir, dolayısıyla ters çevirme formülünü uygulayamayız ve tersi tahmin etmemiz gerekir. Bölüm 6'nın formülleri neyi denememiz gerektiğini söyler. $t > 0$ için $W_t$, $\mathbb{R}^n$ üzerinde şu pozitif ölçü olsun:

- $n = 1$ için, yoğunluğu $(-t, t)$ üzerinde $\frac12$, başka yerlerde $0$ olan ölçü;
- $n = 2$ için, yoğunluğu $|x| < t$ üzerinde $\frac{1}{2\pi\sqrt{t^2 - |x|^2}}$, başka yerlerde $0$ olan ölçü;
- $n = 3$ için, $dS$ yüzey ölçüsü olmak üzere, $|x| = t$ küresi üzerindeki $\frac{1}{4\pi t} \, dS$ ölçüsü.

$S_t$'nin formülü her boyutta aynı olduğu hâlde çekirdekler farklıdır (@fig:pfs-wave-kernels). $\mathbb{R}^n \times \mathbb{R}$ üzerinde $W$'yi şöyle tanımlayın:
$$ \langle W, \varphi \rangle = \int_0^\infty \int_{\mathbb{R}^n} \varphi(x, t) \, dW_t(x) \, dt , \qquad \varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R}) . $$ {#eq:pfs-wave-solution}

::: figure fig:pfs-wave-kernels {fig=n9-pfs-wave-kernels width=0.95}
$1$, $2$ ve $3$ boyutta $W_1$ çekirdekleri, orijine uzaklığa göre. $n = 1$ için yoğunluk $\frac12$'dir. $n = 2$ için orijinde $\frac{1}{2\pi} = 0.159$'dur ve kenarda sonsuzdur. $n = 3$ için bir yoğunluk yoktur: $1$ kütlesi birim kürenin üzerindedir ve ok onu gösterir. Üçünün de toplam kütlesi $1$'dir.
:::

::: theorem thm:pfs-wave (Bir, iki ve üç boyutta dalga çekirdekleri) {lean="none: Mathlib has no wave kernels as distributions and no surface measures on spheres with their Fourier transform"}
$n \in \{ 1, 2, 3 \}$ olsun.

1. $t > 0$ için $W_t$ ölçüsünün toplam kütlesi $t$'dir ve bütün $\xi \in \mathbb{R}^n$ için $\int e^{-2\pi i x \cdot \xi} \, dW_t(x) = S_t(\xi)$'dir.
2. $W$ fonksiyoneli bir distribüsyondur ve $\mathbb{R}^n \times \mathbb{R}$ üzerinde $\Box W = \delta$'dır.
3. $W$'nin desteği $n = 1$ ve $n = 2$ için içi dolu $\{ |x| \le t \}$ konisidir. $n = 3$ için, $t \ge 0$ ile, yalnızca $\{ |x| = t \}$ yüzeyidir.
:::

::: proof
Plan: dönüşümü $n = 1$ ve $n = 3$ için hesaplar ve $\mathbb{R}^3$'ten $\mathbb{R}^2$'ye ineriz. 2. madde, her $\xi$ için $t$'ye göre bir kısmi integrasyondur.

*Adım 1: $n = 1$.* $\xi \ne 0$ için $\frac12 \int_{-t}^t e^{-2\pi i x\xi} \, dx = \frac{\sin 2\pi t\xi}{2\pi\xi}$'dir. Bu, $\xi$'nin bir çift fonksiyonudur. $\xi = 0$ için değer $t$'dir.

*Adım 2: $n = 3$.* Ölçü dönmeler altında değişmez, dolayısıyla $\xi = |\xi| e_3$ olsun. Arşimet'e göre, $|x| = t$ küresinin iki $x_3$ yüksekliği arasındaki parçasının alanı, yüksekliklerin farkının $2\pi t$ katıdır. Buradan şu elde edilir:
$$ \frac{1}{4\pi t} \int_{|x| = t} e^{-2\pi i x_3|\xi|} \, dS(x) = \frac{1}{4\pi t} \int_{-t}^t e^{-2\pi i s|\xi|} \, 2\pi t \, ds = \frac12 \int_{-t}^t e^{-2\pi i s|\xi|} \, ds = S_t(\xi) . $$
Kütle, $\xi = 0$'daki değerdir, yani $\frac{4\pi t^2}{4\pi t} = t$'dir.

*Adım 3: $n = 2$.* $\chi$, $\mathbb{R}^2$ üzerinde sürekli ve sınırlı olsun. $\mathbb{R}^3$'teki $|x| = t$ küresi, $x_3 = \pm\sqrt{t^2 - x_1^2 - x_2^2}$ gibi iki grafikten ve alanı $0$ olan bir çemberden oluşur. Her grafiğin alan elemanı $\frac{t}{\sqrt{t^2 - x_1^2 - x_2^2}} \, dx_1 \, dx_2$'dir. Demek ki şu elde edilir:
$$ \frac{1}{4\pi t} \int_{|x| = t} \chi(x_1, x_2) \, dS(x) = \frac{2}{4\pi t} \int_{|y| < t} \chi(y) \, \frac{t}{\sqrt{t^2 - |y|^2}} \, dy = \int_{\mathbb{R}^2} \chi \, dW_t . $$
Bu, başka harflerle @eq:pwv-disc-mean eşitliğidir. $\chi(y) = e^{-2\pi i y \cdot \xi}$ için sol taraf, $\mathbb{R}^3$'teki çekirdeğin dönüşümünün $(\xi, 0)$ noktasındaki değeridir. $|(\xi, 0)| = |\xi|$ olduğundan Adım 2 gereğince bu $S_t(\xi)$'dir. Bu, 1. maddeyi ispatlar.

*Adım 4: $W$ bir distribüsyondur.* $W_t$ ölçüsü, $W_1$'in $x \mapsto tx$ altındaki görüntüsünün $t$ katıdır, dolayısıyla $\int \varphi(x, t) \, dW_t(x) = t \int \varphi(tx, t) \, dW_1(x)$, $t$'ye göre süreklidir. $t \ge T$ için $\varphi = 0$ ise $|\langle W, \varphi \rangle| \le \frac{T^2}{2} \sup|\varphi|$'dir.

*Adım 5: $x$'e göre dönüşüm.* $\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ ve $\hat\varphi(\xi, t) = \int \varphi(x, t) e^{-2\pi i x \cdot \xi} \, dx$ olsun. $\varphi$ pürüzsüz ve kompakt bir kümenin dışında $0$ olduğundan, $\hat\varphi$ ve $t$'ye göre türevleri, her $N$ için, $t$'ye göre düzgün olarak, en çok $C_N (1 + |\xi|)^{-N}$'dir. Ters çevirme (@thm:ftr-inversion) gereğince $\varphi(x, t) = \int \hat\varphi(\xi, t) e^{2\pi i x \cdot \xi} \, d\xi$'dir. $W_t$ üzerinden integral alır, Fubini teoremini, 1. maddeyi ve $S_t(-\xi) = S_t(\xi)$'yi kullanır ve $\int \varphi(x, t) \, dW_t(x) = \int S_t(\xi) \, \hat\varphi(\xi, t) \, d\xi$ elde ederiz.

*Adım 6: denklem.* $\Box$ operatörü kendi devriğidir ve $\Box\varphi$'nin dönüşümü $\hat\varphi_{tt} + 4\pi^2|\xi|^2 \hat\varphi$'dir. Adım 5 ve $|S_t| \le t$ olduğu için uygulanabilen Fubini teoremi gereğince şu geçerlidir:
$$ \langle \Box W, \varphi \rangle = \langle W, \Box\varphi \rangle = \int_{\mathbb{R}^n} \int_0^\infty S_t \, \big( \hat\varphi_{tt} + 4\pi^2|\xi|^2 \hat\varphi \big) \, dt \, d\xi . $$
$\xi$'yi sabit tutun. $t$'ye göre iki kez kısmi integrasyon yaparız. Büyük $t$'deki terimler $0$'dır. $\partial_t^2 S_t = -4\pi^2|\xi|^2 S_t$ olduğundan integraller birbirini götürür ve içteki integral $-S_0 \hat\varphi_t(\xi, 0) + (\partial_t S_t)|_{t=0} \, \hat\varphi(\xi, 0)$'dır. Burada $S_0 = 0$'dır ve $\partial_t S_t = \cos(2\pi t|\xi|)$, $t = 0$'da $1$'dir. Demek ki $\langle \Box W, \varphi \rangle = \int \hat\varphi(\xi, 0) \, d\xi = \varphi(0, 0)$ olur.

*Adım 7: destek.* $n = 1$ ve $n = 2$ için yoğunluk, açık $|x| < t$ konisi üzerinde pozitif, kapanışının dışında $0$'dır. $n = 3$ için, yüzey üzerinde $0$ olan bir test fonksiyonu $\langle W, \varphi \rangle = 0$ verir; yüzeyin $t > 0$ olan bir noktasında $\varphi(x, t) > 0$ olan bir $\varphi \ge 0$ test fonksiyonu ise pozitif bir değer verir. Destek kapalıdır, dolayısıyla orijini içerir.
:::

@fig:pfs-forward içindeki resme göre sinyalin hızı en çok $1$'dir. Huygens ilkesi, @prop:pwv-huygens önermesindeki gibi, $\mathbb{R}^3$'te geçerlidir, ama $\mathbb{R}^2$'de geçerli değildir.

::: figure fig:pfs-forward {fig=n9-pfs-forward width=0.95}
$W$'nin uzayda ve zamanda desteği. $n = 1$ (a) ve $n = 2$ (b) için içi dolu $|x| \le t$ konisidir. $n = 3$ (c) için yalnızca $|x| = t$ yüzeyidir; burada üç uzay değişkeninden ikisiyle çizilmiştir. $x$'teki bir dinleyici itmeyi (a) ve (b)'de $|x|$ anından itibaren, (c)'de yalnızca $|x|$ anında duyar.
:::

::: example ex:pfs-kirchhoff (Yeniden Kirchhoff formülü)
$n = 3$ ve $g, h \in \mathcal{S}(\mathbb{R}^3)$ olsun. @thm:fpde-wave gereğince, $t = 0$'da $u = g$ ve $u_t = h$ ile $u_{tt} = \Delta u$'nun çözümü için $\hat u = \partial_t S_t \, \hat g + S_t \, \hat h$'dir. $S_t \hat h$ fonksiyonu, pürüzsüz $\int h(x - y) \, dW_t(y) = t \, M_h(x, t)$ fonksiyonunun dönüşümüdür; burada $M_h(x, t)$, $h$'nin $x$ çevresindeki $t$ yarıçaplı küre üzerindeki ortalamasıdır. Demek ki $u = \partial_t(t M_g) + t M_h$'dir; bu, @eq:pwv-kirchhoff formülüdür. Bir $f \in C_c^\infty(\mathbb{R}^3 \times \mathbb{R})$ kaynağı için $W * f$ çözümü şudur:
$$ (W * f)(x, t) = \int_0^\infty \frac{1}{4\pi s} \int_{|y| = s} f(x - y, t - s) \, dS(y) \, ds = \int_{\mathbb{R}^3} \frac{f(x - y, t - |y|)}{4\pi|y|} \, dy , $$
bu bir *gecikmeli potansiyeldir*. $t < 0$ için $f = 0$ ise bu, @eq:pwv-retarded formülüdür. Bölüm 6 daha azını ister: verilerin birkaç türevini.
:::

## Geçmişi olmayan başka çözüm yoktur

::: proposition prop:pfs-forward (İleri çözümün tekliği) {lean="none: needs the uniqueness for the wave equation for distributions, which Mathlib does not have"}
$n \in \{ 1, 2, 3 \}$ olsun.

1. $D \in \mathcal{D}'(\mathbb{R}^n \times \mathbb{R})$, $\Box D = 0$'ı sağlıyorsa ve açık $\{ t < 0 \}$ kümesi üzerinde $D = 0$ ise $D = 0$'dır.
2. $\mathbb{R}^n \times \mathbb{R}$ üzerinde $\Box$'ın $W$'den başka ileri temel çözümü yoktur.
:::

::: proof
$\varphi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$, $|x| \le R$ ve $|t| \le R$ olmadıkça $0$ olsun. $\psi(y, s) = \langle W, \varphi(y + \cdot, s + \cdot) \rangle$ olsun. @lem:pfs-testing gereğince $\psi$ pürüzsüzdür ve $\Box\psi = \varphi$'dir; desteğinin her noktası, $|a| \le R$, $|b| \le R$ ve $|x| \le t$ ile, $(y, s) = (a - x, b - t)$ biçimindedir. Ayrıca $s \ge -1$ ise $t = b - s \le R + 1$'dir. Demek ki $|x| \le R + 1$, $|y| \le 2R + 1$ ve $-1 \le s \le R$ olur. Buradan $\operatorname{supp} \psi$'nin $s \ge -1$ içindeki parçası kompakttır.

$\chi \in C_c^\infty(\mathbb{R}^n \times \mathbb{R})$ bu kompakt kümenin bir komşuluğu üzerinde $1$ olsun. $(1 - \chi)\psi$ fonksiyonu $s > -1$ için $0$'dır. Demek ki $\varphi - \Box(\chi\psi) = \Box\big( (1 - \chi)\psi \big)$, desteği $D$'nin $0$ olduğu $s \le -1$ içinde olan bir test fonksiyonudur. Bu yüzden şu geçerlidir:
$$ \langle D, \varphi \rangle = \langle D, \Box(\chi\psi) \rangle = \langle \Box D, \chi\psi \rangle = 0 . $$
2\. madde için: iki ileri temel çözümün farkı, 1. maddedeki gibi bir $D$'dir.
:::

İspat sonlu hızı kullandı: geçmişin yalnızca sınırlı bir parçası bir noktaya etki eder. Isı operatörü için $E$'nin desteği $t \ge 0$ yarı uzayıdır, kompaktlık sağlanmaz, sonuç da sağlanmaz. *Geri* çözüm, yani $t$'ye göre yansıtılmış $W$ de $\Box$'ın bir temel çözümüdür.

::: check chk:pfs-wave
1. Hangi boyutlarda $W_t$ sınırlı bir fonksiyonla verilir?
2. $n = 3$ olsun ve $\varphi \in C_c^\infty(\mathbb{R}^3)$ ile, bütün $t \in \mathbb{R}$ için $f(x, t) = \varphi(x)$ olsun. $f$'nin gecikmeli potansiyelini @ex:pfs-kirchhoff içindeki gibi hesaplayın. Hangi potansiyeli buluyorsunuz?
3. $D$, $\mathbb{R} \times \mathbb{R}$ üzerinde $x > t$ için $1$, $x \le t$ için $0$ olan fonksiyon olsun. $\Box D = 0$ olduğunu gösterin. Bu neden @prop:pfs-forward ile çelişmez?
:::
