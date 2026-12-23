---
title: "Düzlemde Stirling formülü"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/04-anzf-stirling.md
source_hash: "48dcec10"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X(s)$ çarpanı gama fonksiyonları içerir, dolayısıyla $\Gamma(z)$'nin gerçek eksenden uzaktaki büyüklüğü gerekir. $n!$ için Stirling formülü (@thm:stirling) karmaşık $z$ için de geçerli midir? Şu olsun:
$$ S(z) = \big( z - \tfrac12 \big) \log z - z + \tfrac12 \log 2\pi . $$ {#eq:anzf-stirling-main}
Tablo $\log \Gamma(z)$'nin $S(z)$'ye uzaklığını gösterir.

| $z$ | $1$ | $10$ | $1 + 5i$ | $\frac12 + 10i$ | $-3 + 3i$ | $-10 + 10i$ |
|---|---|---|---|---|---|---|
| $\lvert \log\Gamma(z) - S(z) \rvert$ | $0.08106$ | $0.00833$ | $0.01636$ | $0.00833$ | $0.01964$ | $0.00589$ |
| $1/(12 \lvert z \rvert)$ | $0.08333$ | $0.00833$ | $0.01634$ | $0.00832$ | $0.01964$ | $0.00589$ |

Bütün bu yönlerde hata $\frac{1}{12|z|}$'ye yakındır. $\Gamma$'nın kutuplarının bulunduğu negatif gerçek eksenin yakınında bu geçerli değildir, dolayısıyla bir teorem $z$'yi bu ışından uzak tutmalıdır.

## Hangi logaritma

$(-\infty, 0]$ çıkarılmış düzlemde $\Gamma$ fonksiyonunun sıfırı da kutbu da yoktur, dolayısıyla orada holomorf bir logaritması vardır (@cor:cint-log-simply-connected). $z > 0$ için gerçek olanı $\log \Gamma(z)$ ile gösteririz.

::: pitfall pit:anzf-log-gamma (İki logaritma)
$\log\Gamma(z)$, $\Gamma(z)$ sayısının logaritmasının esas değeri değildir. $\log \Gamma(\frac12 + 10i)$'nin sanal kısmı $13.03$'tür, esas değerin sanal kısmı ise $(-\pi, \pi]$ içindedir.
:::

## Teorem

::: theorem thm:anzf-stirling (Düzlemde Stirling formülü)
$(-\infty, 0]$ çıkarılmış düzlemdeki $z$ için,
$$ \log \Gamma(z) = \big( z - \tfrac12 \big) \log z - z + \tfrac12 \log 2\pi + R(z) , \qquad R(z) = \frac12 \int_0^\infty \frac{\{x\} - \{x\}^2}{(x + z)^2} \, dx . $$ {#eq:anzf-stirling}
$0 < \delta \le \pi$ olsun. $z \neq 0$ ve $|\arg z| \le \pi - \delta$ ise
$$ |R(z)| \le \frac{1}{12 \, |z| \sin^2(\delta/2)} . $$ {#eq:anzf-stirling-bound}
:::

Bu, **düzlemde Stirling formülü** (Stirling's formula in the plane) adını taşır. Sınır, $z > 0$ için $\frac{1}{12z}$ ($\delta = \pi$ alın), $\operatorname{Re} z > 0$ için $\frac{1}{6|z|}$'dir ($\delta = \frac\pi2$ alın). $\delta \to 0$ iken sınır büyür, dolayısıyla değişmeyen bir sabit ancak sabit tutulan bir sektörde geçerlidir (@fig:anzf-stirling).

::: figure fig:anzf-stirling {fig=t3-anzf-stirling width=0.95}
Solda: $\delta = \frac\pi6$ için $|\arg z| \le \pi - \delta$ sektörü ve içindeki üç ışın. Sağda: $\arg z = 0$ (düz çizgi), $\frac\pi2$ (kesik çizgi) ve $\frac{5\pi}{6}$ (noktalı) ışınları üzerinde $|z| \cdot |R(z)|$. Üçü de ince doğru olan $\frac1{12}$'ye yakınsar. Sonuncusu küçük $|z|$ için salınır.
:::

::: proof
Gauss çarpımında logaritma alır ve toplamı Euler-Maclaurin formülüyle hesaplarız.

*Adım 1: sonlu bir biçim.* $L_n(z) = \log n! + z \log n - \sum_{j = 0}^n \log(z + j)$ olsun. @eq:gz-gauss gereğince $e^{L_n(z)} \to \Gamma(z)$'dir. $[0, n]$ üzerinde $f(x) = \log(x + z)$ için @eq:anzf-euler-maclaurin formülünü $m = 2$ ile kullanın. $f'(x) = \frac{1}{x + z}$ ve $f''(x) = -\frac{1}{(x + z)^2}$ olduğundan $B_2$'li ve $\tilde B_2$'li terimler şudur:
$$ \frac{1}{12} \Big( \frac{1}{n + z} - \frac1z \Big) + \frac12 \int_0^n \frac{\tilde B_2(x)}{(x + z)^2} \, dx = - \frac12 \int_0^n \frac{\frac16 - \tilde B_2(x)}{(x + z)^2} \, dx = - R_n(z) , $$
burada $R_n(z) = \frac12 \int_0^n \frac{\{x\} - \{x\}^2}{(x + z)^2} \, dx$'tir. $f$'nin integrali $(n + z) \log(n + z) - n - z \log z$'dir. Demek ki
$$ \sum_{j = 0}^n \log(z + j) = \big( n + z + \tfrac12 \big) \log(n + z) - n - \big( z - \tfrac12 \big) \log z - R_n(z) . $$

*Adım 2: limit.* @thm:stirling gereğince $\log n! = (n + \frac12) \log n - n + \frac12 \log 2\pi + o(1)$'dir. Dolayısıyla
$$ L_n(z) = \big( z - \tfrac12 \big) \log z + \tfrac12 \log 2\pi + R_n(z) - \big( n + z + \tfrac12 \big) \log\big( 1 + \tfrac zn \big) + o(1) . $$
$n \to \infty$ iken $o(1)$'den önceki çarpım $z$'ye yakınsar. Demek ki $L_n(z)$, $L(z) = S(z) + R(z)$'ye yakınsar ve $e^{L(z)} = \Gamma(z)$'dir.

*Adım 3: dal.* $R(z)$ integrali kesilmiş düzlemin kompakt alt kümelerinde düzgün yakınsar, dolayısıyla $L$ süreklidir. $L(z) - \log \Gamma(z)$ farkı süreklidir ve değerleri $2\pi i$'nin katlarıdır. $z > 0$ için iki fonksiyon da gerçektir, dolayısıyla fark orada $0$'dır ve o zaman bütün kesilmiş düzlemde $0$'dır.

*Adım 4: sınır.* $r = |z|$ ve $x \ge 0$ olsun. $\cos(\arg z) \ge -\cos \delta$ olduğundan
$$ |x + z|^2 \ge x^2 + r^2 - 2xr \cos \delta = (x + r)^2 - 4xr \cos^2 \tfrac\delta2 \ge (x + r)^2 \sin^2 \tfrac\delta2 , $$
burada son adım $4xr \le (x + r)^2$ eşitsizliğini kullanır. Demek ki $|R(z)| \sin^2 \frac\delta2 \le \frac12 \int_0^\infty \big( \frac16 - \tilde B_2(x) \big) \frac{dx}{(x + r)^2}$'dir. @thm:anzf-zeta-em ispatının 3. adımı gereğince, azalan dışbükey $g(x) = (x + r)^{-2}$ fonksiyonuyla, $\tilde B_2$'li parçanın integrali $\ge 0$'dır. Demek ki sağ taraf en çok $\frac{1}{12} \int_0^\infty \frac{dx}{(x + r)^2} = \frac{1}{12r}$'dir.
:::

@eq:anzf-stirling formülünün integral altında türevini alın. 4. adımdaki sınır $|R'(z)| \le \frac14 \int_0^\infty \frac{dx}{|x + z|^3} = O_\delta(|z|^{-2})$ verir, dolayısıyla aynı sektörde, $|z| \ge 1$ için,
$$ \frac{\Gamma'}{\Gamma}(z) = \log z - \frac{1}{2z} + O_\delta\Big( \frac{1}{|z|^2} \Big) . $$ {#eq:anzf-digamma}

::: remark rem:anzf-stirling-series (Daha çok terim)
Aynı ispat, $2$ yerine $m = 2K + 2$ ile, $S(z)$'den sonra $\sum_{k = 1}^K \frac{B_{2k}}{2k (2k - 1) z^{2k - 1}}$ terimlerini ve bir $O_{K, \delta}(|z|^{-2K - 1})$ hatasını verir. Bu bölümün programları, $z$'yi $\operatorname{Re} z \ge 12$'ye öteledikten sonra $K = 10$ kullanır.
:::

## Düşey doğrular üzerindeki büyüklük

::: corollary cor:anzf-gamma-size (Gama fonksiyonunun büyüklüğü)
$a < b$ olsun. $a \le \sigma \le b$ ve $|t| \ge 1$ için,
$$ |\Gamma(\sigma + it)| = \sqrt{2\pi} \, |t|^{\sigma - 1/2} \, e^{-\pi|t|/2} \Big( 1 + O\Big( \frac{1}{|t|} \Big) \Big) , $$ {#eq:anzf-gamma-size}
burada sabit yalnızca $a$ ve $b$'ye bağlıdır.
:::

::: proof
$\Gamma(\bar z) = \overline{\Gamma(z)}$ olduğundan $t \ge 1$ alalım. İfadedeki bütün $z = \sigma + it$'ler, $\delta$'nın $a$'ya bağlı olduğu tek bir $|\arg z| \le \pi - \delta$ sektöründedir. Demek ki $R(z) = O(\frac1t)$'dir. $S(z)$'nin gerçek kısmı $(\sigma - \frac12) \log |z| - t \arg z - \sigma + \frac12 \log 2\pi$'dir. Burada $\log|z| = \log t + O(\frac{1}{t^2})$ ve $\arg z = \frac\pi2 - \arctan\frac\sigma t = \frac\pi2 - \frac\sigma t + O(\frac{1}{t^3})$'tür. Demek ki $-t \arg z - \sigma = -\frac{\pi t}{2} + O(\frac{1}{t^2})$'dir. Üstel fonksiyonu alın.
:::

::: example ex:anzf-gamma-ten (Gama fonksiyonunun bir değeri)
$z = \frac12 + 10i$'de formül $\sqrt{2\pi} \, e^{-5\pi} = 3.7775 \cdot 10^{-7}$ verir. @exr:gz-gamma-critical alıştırmasındaki kesin değer $\sqrt{\pi/\cosh 10\pi}$'nin basamakları aynıdır. $\sigma = 2$'de $|\Gamma(2 + it)|$'nin ana terime oranı $t = 5$ için $1.0198$, $t = 50$ için $1.0002$'dir.
:::

::: proposition prop:anzf-factor-size (Çarpanın büyüklüğü)
$a < b$ olsun. $a \le \sigma \le b$ ve $|t| \ge 1$ için,
$$ |X(\sigma + it)| = \Big( \frac{|t|}{2\pi} \Big)^{1/2 - \sigma} \Big( 1 + O\Big( \frac{1}{|t|} \Big) \Big) , $$ {#eq:anzf-factor-size}
burada sabit yalnızca $a$ ve $b$'ye bağlıdır. Kritik doğru üzerinde $|X(\frac12 + it)| = 1$'dir.
:::

::: proof
$|t| \ge 2$ olsun ve @eq:anzf-factor-symmetric formülünü kullanın. Sanal kısımlarının büyüklüğü $\frac{|t|}{2}$ olan $\frac{1 - s}{2}$ ve $\frac s2$'de @eq:anzf-gamma-size gereğince sabitler ve üstel çarpanlar birbirini götürür. Geriye $\pi^{\sigma - 1/2} \big( \frac{|t|}{2} \big)^{\frac{1 - \sigma}{2} - \frac\sigma2} = \big( \frac{|t|}{2\pi} \big)^{1/2 - \sigma}$ çarpı $1 + O(\frac{1}{|t|})$ kalır. $1 \le |t| \le 2$ için iki tarafın oranı kompakt bir küme üzerinde süreklidir, dolayısıyla sınırlıdır. Son cümle @exr:anzf-factor-line alıştırmasıdır.
:::

Bu, Kısım 2.1'deki ilk tablonun üçüncü sütununu açıklar. @fig:anzf-factor, $|X|$'i üç doğru üzerinde gösterir.

::: figure fig:anzf-factor {fig=t3-anzf-factor width=0.8}
$\sigma = -\frac12$ (düz çizgi), $\sigma = \frac12$ (kesik çizgi, $1$'e eşit) ve $\sigma = \frac32$ (noktalı) doğruları üzerinde, logaritmik ölçeklerle, $1 \le t \le 100$ için $|X(\sigma + it)|$. Eğimler $1$, $0$ ve $-1$'dir.
:::

::: check chk:anzf-stirling
1. $\Gamma(3 + 100i)$'nin büyüklüğü nedir ve ondalık noktadan sonra kaç sıfır gelir?
2. @eq:anzf-stirling-bound neden $z = -2.5$'te hiçbir şey söylemez?
3. Hangi düşey doğrular üzerinde $t \to \infty$ iken $|X(s)|$, $0$'a yakınsar?
:::
