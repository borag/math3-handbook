---
title: "Marcinkiewicz teoremi"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/05-hip-marcinkiewicz.md
source_hash: "3b9c3fa0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$ maksimal fonksiyonu $\lVert Mf \rVert_\infty \le \lVert f \rVert_\infty$'u sağlar ve $L^1$ üzerinde zayıf bir sınırı vardır. Doğrusal değildir ve $L^1$ üzerinde güçlü bir sınırı yoktur, dolayısıyla @thm:hip-riesz-thorin onun hakkında hiçbir şey söylemez. Ama daha zayıf bir özelliği vardır.

::: definition def:hip-sublinear (Alt doğrusal operatör) {lean="none: Mathlib states this property inside single theorems and has no name for it"}
$T$, $X$ üzerindeki ölçülebilir fonksiyonların bir $D$ doğrusal uzayını $Y$ üzerindeki ölçülebilir fonksiyonlara götürsün. Bütün $f, g \in D$'ler ve bütün $c$ skalerleri için hemen her yerde $|T(f + g)| \le |Tf| + |Tg|$ ve $|T(cf)| = |c| \, |Tf|$ ise $T$ **alt doğrusal**dır (sublinear).
:::

Her doğrusal operatör alt doğrusaldır; sayılabilir çoklukta doğrusal operatörün bir $\sup_j |T_j f|$ supremumu da, hemen her yerde sonluysa, öyledir.

::: theorem thm:hip-marcinkiewicz (Marcinkiewicz interpolasyon teoremi) {lean="none: new; the Carleson project has a version, but Mathlib does not"}
$\mu$ ve $\nu$ $\sigma$-sonlu, $1 \le p_0 \le q_0 \le \infty$, $1 \le p_1 \le q_1 \le \infty$ ve $q_0 \ne q_1$ olsun. $T$, $L^{p_0}(\mu) + L^{p_1}(\mu)$ üzerinde, $M_0$ sabitiyle zayıf $(p_0, q_0)$ tipli ve $M_1$ sabitiyle zayıf $(p_1, q_1)$ tipli olan alt doğrusal bir operatör olsun. $0 < \theta < 1$ için $p$ ve $q$, @eq:hip-theta içindeki gibi olsun. O zaman
$$ \lVert Tf \rVert_q \le C \, M_0^{1 - \theta} M_1^{\theta} \, \lVert f \rVert_p \quad (f \in L^p(\mu)) , \qquad C = 2 \bigg( \frac{q \, r_0}{|q - q_0|} + \frac{q \, r_1}{|q - q_1|} \bigg)^{1/q} , $$ {#eq:hip-marcinkiewicz}
burada $r_j = \frac{q_j}{p_j}$'dir ve $q_j = \infty$ olan bir üssün terimi atılır.
:::

Açılıştaki gibi, $f$'yi bir $A$ yüksekliğinde keseriz (@fig:hip-marcinkiewicz) ve her parça için bir zayıf sınır kullanırız. Yeni olan nokta, $A$'nın, $Tf$'yi ölçtüğümüz $\alpha$ yüksekliğine bağlı olmasıdır.

::: figure fig:hip-marcinkiewicz {fig=n13-hip-marcinkiewicz width=0.95}
$(0, 6)$ üzerinde, $A = 1$ yüksekliğinde kesilmiş $f(x) = x^{-1/2}$ fonksiyonu. Büyük parça $g$ sınırlı değildir, ama $(0, 1)$ üzerinde yaşar ve integrali $2$'dir. Küçük parça $h$ en çok $A$'dır.
:::

::: proof
*Normalleştirme.* $M_0, M_1 > 0$ olduğunu varsayabiliriz: daha büyük her sabite de izin vardır ve sonunda $M_j$'ye gidebilir. $s, c > 0$ ile $T$'nin yerine $sT$ ve $\nu$'nün yerine $c \nu$ koyun. Bu, $M_j$ zayıf sabitini $s c^{1/q_j} M_j$'ye çevirir ve $T$'nin $L^p$'den $L^q$'ya normunu $s c^{1/q}$ ile çarpar. $q_0 \ne q_1$ olduğundan, $j = 0, 1$ için $s c^{1/q_j} M_j = 1$ olacak biçimde önce $c$'yi, sonra $s$'yi seçebiliriz. O zaman $s c^{1/q} = M_0^{\theta - 1} M_1^{-\theta}$'dır. Demek ki teoremi $M_0 = M_1 = 1$ için ve ayrıca $\lVert f \rVert_p = 1$ için ispatlamak yeter.

$q$ kesin olarak $q_0$ ile $q_1$ arasında olduğundan sonludur ve $p \le q$ da sonludur. $|Tf|^q$ için katmanlı pasta formülü, @def:hmx-distribution içindeki $d_{Tf}(\alpha) = \nu\{ |Tf| > \alpha \}$ dağılım fonksiyonuyla, şunu verir:
$$ \lVert Tf \rVert_q^q = q \int_0^\infty \alpha^{q-1} d_{Tf}(\alpha) \, d\alpha = 2^q \, q \int_0^\infty \alpha^{q-1} d_{Tf}(2\alpha) \, d\alpha . $$ {#eq:hip-layer}

*$p_0 = p_1$ durumu.* Burada $p = p_0$'dır ve $d_{Tf}(\alpha) \le \min(\alpha^{-q_0}, \alpha^{-q_1})$'dir. Bir $q_j = \infty$ ise $|Tf| \le 1$'dir ve $\alpha \ge 1$ için $d_{Tf}(\alpha) = 0$'dır. @eq:hip-layer içindeki birinci biçim, $\alpha = 1$'de kesilince, sonsuz bir $q_j$'nin terimi olmadan, $\lVert Tf \rVert_q^q \le \frac{q}{|q - q_0|} + \frac{q}{|q - q_1|}$ verir. Bu en çok $C^q$'dur, çünkü $r_j \ge 1$'dir.

*Kesim.* Şimdi $p_0 < p_1$ olsun; değilse iki uç noktanın yerlerini değiştiririz. $\alpha > 0$ için, aşağıda seçeceğimiz bir $\sigma \ne 0$ gerçek sayısıyla $A = \alpha^\sigma$ olsun. $|f| > A$ olan yerde $g = f$, başka yerlerde $g = 0$ ve $h = f - g$ olsun. Şunları koyun:
$$ G_0(\alpha) = \int_{\{|f| > A\}} |f|^{p_0} \, d\mu \le A^{p_0 - p} , \qquad G_1(\alpha) = \int_{\{|f| \le A\}} |f|^{p_1} \, d\mu \le A^{p_1 - p} \quad (p_1 < \infty) . $$
İki sınır geçerlidir, çünkü $G_j$'nin kümesi üzerinde $|f|^{p_j} \le A^{p_j - p} |f|^p$ ve $\lVert f \rVert_p = 1$'dir. Demek ki $g \in L^{p_0}$ ve $h \in L^{p_1}$'dir. $|Tf| \le |Tg| + |Th|$'den şunu elde ederiz:
$$ d_{Tf}(2\alpha) \le d_{Tg}(\alpha) + d_{Th}(\alpha) . $$ {#eq:hip-split}

*$q_0, q_1 < \infty$ durumu.* O zaman $p_1 < \infty$'dur. Zayıf sınırlar $d_{Tg}(\alpha) \le \alpha^{-q_0} G_0(\alpha)^{r_0}$ ve $d_{Th}(\alpha) \le \alpha^{-q_1} G_1(\alpha)^{r_1}$ verir. Demek ki @eq:hip-split, $d_{Tf}(2\alpha) \le \alpha^{-q_0} G_0(\alpha)^{r_0} + \alpha^{-q_1} G_1(\alpha)^{r_1}$ verir. $G_j$ fonksiyonları $\alpha$'ya göre monotondur, dolayısıyla ölçülebilirdir. $G_j$'nin birinci kuvveti gerekir. $r_j \ge 1$ ve $G_j \le A^{p_j - p}$ olduğundan $G_j^{r_j} \le A^{(p_j - p)(r_j - 1)} G_j$'dir. Buna göre, Tonelli teoremi gereğince
$$ \int_0^\infty \alpha^{q-1-q_0} G_0(\alpha)^{r_0} \, d\alpha \le \int_X |f|^{p_0} \int_{\{ \alpha : \, \alpha^\sigma < |f| \}} \alpha^{e_0 - 1} \, d\alpha \, d\mu , \qquad e_0 = q - q_0 + \sigma (p_0 - p)(r_0 - 1) . $$
Sonucun $\int |f|^p \, d\mu = 1$'in bir katı olmasını istiyoruz. İçteki integral $\sigma > 0$ ise $(0, |f|^{1/\sigma})$, $\sigma < 0$ ise $(|f|^{1/\sigma}, \infty)$ üzerindendir. $e_0$ ile $\sigma$'nın işareti aynıysa $\frac{1}{|e_0|} |f|^{e_0/\sigma}$'ya eşittir. Demek ki $e_0 = \sigma (p - p_0)$ gerekir ve bu, $q - q_0 = \sigma r_0 (p - p_0)$ demektir. O zaman $e_0 = \frac{q - q_0}{r_0}$'ın işareti $\sigma$'nınkidir ve integral $\frac{r_0}{|q - q_0|}$'dır. Aynı biçimde, $G_1$'li integral en çok şudur:
$$ \int_X |f|^{p_1} \int_{\{ \alpha : \, \alpha^\sigma \ge |f| \}} \alpha^{e_1 - 1} \, d\alpha \, d\mu = \frac{r_1}{|q - q_1|} , \qquad \text{şu koşulla:} \quad q - q_1 = \sigma \, r_1 \, (p - p_1) . $$
$\sigma$ üzerindeki iki koşul da şunu söyler:
$$ \sigma = \frac{q}{p} \cdot \frac{\frac{1}{q_j} - \frac1q}{\frac{1}{p_j} - \frac1p} \qquad (j = 0, 1) . $$ {#eq:hip-sigma}
İki oran eşittir, çünkü $(\frac1p, \frac1q)$ ve $(\frac{1}{p_j}, \frac{1}{q_j})$ noktalarının üçü de tek bir doğru üzerindedir. Demek ki aynı $\sigma$ ikisini de sağlar ve $q_0 \ne q_1$ olduğundan $\sigma \ne 0$'dır. @eq:hip-layer ve $d_{Tf}(2\alpha)$ için sınır gereğince $\lVert Tf \rVert_q^q \le 2^q q \big( \frac{r_0}{|q - q_0|} + \frac{r_1}{|q - q_1|} \big) = C^q$'dur.

*$q_1 = \infty$ durumu.* $\sigma$'yı yine @eq:hip-sigma eşitliğinden alırız. $j = 1$ için o, $\sigma = \frac{p_1}{p_1 - p}$, $p_1 = \infty$ ise $\sigma = 1$ der. Demek ki $p_1 < \infty$ ise $\lVert h \rVert_{p_1} \le A^{(p_1 - p)/p_1} = \alpha$, $p_1 = \infty$ ise $|h| \le A = \alpha$'dır. Buna göre hemen her yerde $|Th| \le \alpha$ ve $d_{Th}(\alpha) = 0$'dır. $G_0$'lı terim önceki gibidir, çünkü $q_0 < \infty$'dur.

*$q_0 = \infty$ durumu.* Şimdi $j = 0$ için @eq:hip-sigma, $\sigma = -\frac{p_0}{p - p_0}$ der, dolayısıyla $\lVert g \rVert_{p_0} \le A^{(p_0 - p)/p_0} = \alpha$ ve $d_{Tg}(\alpha) = 0$'dır. $G_1$'li terim önceki gibidir, çünkü $q_1 < \infty$ ve dolayısıyla $p_1 < \infty$'dur.
:::

Bu, **Marcinkiewicz interpolasyon teoremi**dir (Marcinkiewicz interpolation theorem). Zayıf sınırlara, alt doğrusal operatörlere ve gerçek skalerlere izin verir. Bedeli, $C$ sabiti ve $p_j \le q_j$ koşuludur.

## Sabitin büyüklüğü

Bir uç noktanın yakınında $C$, $|q - q_j|^{-1/q}$ gibi büyür. Uç noktada güçlü bir sınır yoksa $\infty$'a gitmek zorundadır. $(1, 1)$ ve $(2, 2)$ uç noktaları için sabit şudur:
$$ C(p) = 2 \Big( \frac{p}{p - 1} + \frac{p}{2 - p} \Big)^{1/p} \qquad (1 < p < 2) . $$
@fig:hip-constant onu gösterir. $p = 1.1$'de $19.469$ ve $p = \frac43$'te $7.6673$'tür. Fourier dönüşümünün uç noktaları $(1, \infty)$ ve $(2, 2)$'dir. $p = \frac43$'te teorem onun için $2 \cdot 2^{1/4} = 2.3784$ sabitini verir ve doğru üzerinde asıl sabit $0.9367$'dir.

::: figure fig:hip-constant {fig=n13-hip-constant width=0.7}
$(1, 1)$ ve $(2, 2)$ uç noktaları için $C(p)$ sabiti. En küçük değer olan $6.5275$, $p = 1.567$'dedir.
:::

::: example ex:hip-maximal (Maksimal fonksiyon)
$M$ operatörü alt doğrusaldır. $3^n$ sabitiyle zayıf $(1, 1)$ tipli (@thm:ldiff-maximal-inequality) ve $1$ sabitiyle $(\infty, \infty)$ tiplidir. Burada $r_0 = 1$'dir, ikinci terim atılır ve $1 - \theta = \frac1p$'dir. Demek ki $1 < p < \infty$ için $\lVert Mf \rVert_p \le 2 (3^n p')^{1/p} \lVert f \rVert_p$'dir ve bu, @prop:ldiff-maximal-lp önermesinin sınırıdır.

$p \to 1$ için büyümenin mertebesi doğrudur. Doğru üzerinde $f = 1_{[-1, 1]}$ olsun. $|x| > 1$ için $x$ çevresindeki en iyi aralık $[-1, 1]$'in uzak ucuna ulaşır, dolayısıyla $Mf(x) = \frac{1}{1 + |x|}$'tir. Buna göre $\lVert Mf \rVert_p^p \ge 2 \int_1^\infty (1 + x)^{-p} \, dx = \frac{2^{2-p}}{p - 1}$'dir, oysa $\lVert f \rVert_p^p = 2$'dir. Bkz. @exr:hip-maximal.
:::

## Varsayımlar

::: example ex:hip-limits (Varsayımlar olmadan ne bozulur)
*Eşit üsler, $q_0 = q_1$.* $(0, 1)$ üzerinde, $1 \le q < \infty$ ile $Tf(y) = y^{-1/q} \int_0^1 f \, dx$ olsun. $\lVert y^{-1/q} \rVert_{q,\infty} = 1$ ve $|\int f| \le \lVert f \rVert_p$ olduğundan $T$, bütün $p \ge 1$'ler için zayıf $(p, q)$ tiplidir. Ama $y^{-1/q}$, $L^q$'da değildir, dolayısıyla $T$ hiçbir $p$ için $(p, q)$ tipli değildir.

*$q_j < p_j$ olan üsler.* $(0, \infty)$ üzerinde, $1 < s < \infty$ ile $Tf(x) = x^{-1/s} f(x)$ olsun. $s' \le p < \infty$ için $\frac1r = \frac1p + \frac1s$ olsun. O zaman $T$, böyle her $p$ için zayıf $(p, r)$ tiplidir, ama hiçbiri için $(p, r)$ tipli değildir. Aşağıdaki üçüncü soru ispatı ister.
:::

::: check chk:hip-marcinkiewicz
1. Alt doğrusal bir operatör zayıf $(1, 1)$ tipli ve zayıf $(3, 3)$ tiplidir. Hangi $p$'ler için $(p, p)$ tiplidir?
2. Alt doğrusal bir operatör, ikisi de $1$ sabitiyle, zayıf $(1, 2)$ tipli ve $(2, \infty)$ tiplidir. $\theta = \frac12$'de $p$, $q$ ve $C$'yi bulun.
3. @ex:hip-limits içindeki son iddiayı ispatlayın. Zayıf tip için $x^{-1/s} > t$'de kesin ve $(e, \infty)$ üzerinde $f(x) = x^{-1/p} (\log x)^{-1/r}$'yi kullanın.
:::
