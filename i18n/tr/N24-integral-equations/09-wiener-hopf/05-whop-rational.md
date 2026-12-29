---
title: Rasyonel semboller
source: content/N24-integral-equations/09-wiener-hopf/05-whop-rational.md
source_hash: "3a61b2ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sembol rasyonelse çarpanları sıfırlarından ve kutuplarından buluruz ve rezolvent çekirdeği üstel fonksiyonların bir toplamıdır. İlk durum @sec:whop-opening kısmının çekirdeğidir.

## Üstel çekirdek

@eq:whop-two-transforms gereğince $k(x) = \lambda e^{-|x|}$'in sembolü şudur:
$$ \sigma(\omega) = 1 - \frac{2\lambda}{\omega^2 + 1} = \frac{\omega^2 + 1 - 2\lambda}{\omega^2 + 1} . $$ {#eq:whop-exponential-symbol}

::: proposition prop:whop-exponential (Üstel çekirdek) {lean="none: rests on thm:whop-krein"}
$\lambda < \frac12$ gerçek ve $b = \sqrt{1 - 2\lambda}$ olsun. O zaman $\sigma_+ = \frac{\omega + ib}{\omega + i}$, $\sigma_- = \frac{\omega - ib}{\omega - i}$ ve $\gamma_+(x) = \gamma_-(x) = (1 - b)e^{-bx}$'tir. $1 \le p \le \infty$ ve $g \in L^p(0, \infty)$ için şu denklemin
$$ u(x) = g(x) + \lambda \int_0^\infty e^{-|x - y|} \, u(y) \, dy $$
tam olarak bir $u \in L^p(0, \infty)$ çözümü vardır. Bu, aşağıdaki $r$ ile $u(x) = g(x) + \int_0^\infty r(x, y) \, g(y) \, dy$'dir:
$$ r(x, y) = \frac{1 - b^2}{2b} \, e^{-b|x - y|} - \frac{(1 - b)^2}{2b} \, e^{-b(x + y)} . $$ {#eq:whop-exponential-resolvent}
$g = 1$ için $u(x) = \frac{1}{b^2} - \big( \frac{1}{b^2} - \frac1b \big) e^{-bx}$'tir.
:::

::: proof
$\sigma$'nın sıfırları $\pm ib$, kutupları $\pm i$'dir. Demek ki iki kesir çarpanlardır (@prop:whop-unique-factors) ve $\kappa = 0$'dır.
$$ \frac{1}{\sigma_+} = 1 + \frac{i(1 - b)}{\omega + ib} $$
ve @eq:whop-two-transforms eşitliklerinden $\gamma_+$'yı elde ederiz; $k$ çift olduğundan $\gamma_- = \gamma_+$'dır. $m = \min(x, y)$ olsun. O zaman $x + y - 2m = |x - y|$'dir ve @cor:whop-resolvent şunu verir:
$$ r(x, y) = (1 - b)e^{-b|x-y|} + (1 - b)^2 \int_0^m e^{-b(x + y - 2z)} \, dz , $$
ve ikinci terim şudur:
$$ \frac{(1 - b)^2}{2b} \big( e^{-b|x-y|} - e^{-b(x+y)} \big) . $$
$(1 - b) + \frac{(1-b)^2}{2b} = \frac{(1 - b)(1 + b)}{2b}$ olduğundan bu, @eq:whop-exponential-resolvent eşitliğidir. $g = 1$ için $\sigma_-(0) = b$ ile @prop:whop-constant önermesini kullanırız: $u(x) = \frac1b \big( 1 + \frac{1 - b}{b} (1 - e^{-bx}) \big)$.
:::

@eq:whop-exponential-resolvent içindeki birinci terim bütün doğrunun rezolvent çekirdeğidir. İkinci terim kenar için düzeltmedir. $x + y$'ye, yani $x$'in $y$'nin $-y$ ayna görüntüsüne uzaklığına bağlıdır. $x$ ve $y$ kenardan uzaksa küçüktür.

::: example ex:whop-three-eighths (Baştaki denklem bir kez daha)
$\lambda = \frac38$ için $b = \frac12$'dir ve
$$ r(x, y) = \tfrac34 \, e^{-|x-y|/2} - \tfrac14 \, e^{-(x+y)/2} . $$
Demek ki $g = 1$, $u(x) = 1 + \frac34 \big( 4 - 2e^{-x/2} \big) - \frac14 \cdot 2 e^{-x/2} = 4 - 2e^{-x/2}$ verir. Parçacık için $r(x, y)$ sonraki ziyaretlerin yoğunluğudur: $x$'ten yola çıkınca bir $A \subseteq (0, \infty)$ kümesine sonraki ziyaretlerin ortalama sayısı $\int_A r(x, y) \, dy$'dir.
:::

## Karmaşık sıfırlar

::: example ex:whop-cosine (Kosinüslü bir çekirdek)
$k(x) = \frac34 e^{-|x|} \cos x$ olsun. Bu, üsleri $-(1 \pm i)|x|$ olan iki üstel fonksiyonun ortalamasının $\frac34$ katıdır ve
$$ \sigma(\omega) = \frac{\omega^4 - \frac32 \omega^2 + 1}{\omega^4 + 4} . $$
Kutuplar, işaretlerin dört seçimiyle, $\pm 1 \pm i$'dir. Sıfırlar $\omega^2 = \frac34 \pm \frac{\sqrt7}{4} i$'yi sağlar, dolayısıyla $\alpha = \sqrt{7/8}$ ve $\beta = \frac{1}{2\sqrt2}$ ile $\pm\alpha \pm i\beta$'dır (@fig:whop-planes). Her yarı düzlemde iki sıfır ve iki kutup vardır, dolayısıyla $\kappa = 0$'dır. Alttakiler şunu verir:
$$ \sigma_+(\omega) = \frac{(\omega + i\beta)^2 - \alpha^2}{(\omega + i)^2 - 1} = \frac{\omega^2 + \frac{i}{\sqrt2} \omega - 1}{\omega^2 + 2i\omega - 2} . $$
$g = 1$ olsun. $\sigma(0) = \frac14$'tür, dolayısıyla @prop:whop-constant gereğince $u(0) = 2$ ve $u(\infty) = 4$'tür. $\frac{1}{\sigma_+}$'nın kutupları $\pm\alpha - i\beta$'dır, dolayısıyla bir $B$ sabitiyle
$$ u(x) = 4 - e^{-\beta x} (2\cos \alpha x + B \sin \alpha x) $$ {#eq:whop-cosine-solution}
eşitliği geçerlidir. @eq:whop-constant gereğince $u'(0) = 2\gamma_+(0)$'dır. Büyük $|\omega|$ için $\frac{1}{\sigma_+} - 1 \approx \frac{i(2 - 1/\sqrt2)}{\omega}$'dır ve bir kısmi integrasyondan sonra $\hat\gamma_+(\omega) \approx \frac{i \gamma_+(0)}{\omega}$'dır. Demek ki $\gamma_+(0) = 2 - \frac{1}{\sqrt2}$'dir ve $2\beta - \alpha B = u'(0) = 4 - \sqrt2$ şunu verir:
$$ B = \frac{1}{\alpha} \Big( \frac{1}{\sqrt2} + \sqrt2 - 4 \Big) \approx -2.0084 . $$

| $x$ | 0 | 1 | 2 | 3 | 4 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| $u(x)$ | 2 | 4.3016 | 5.2375 | 4.8827 | 4.1256 | 3.6625 |

Çözümün $x = 0$'da ve $\infty$'daki değerleri $\frac38 e^{-|x|}$ için olanlarla aynıdır. Ama şimdi çözüm limitinin üstüne çıkar ve onun çevresinde salınır. Sıfırların $\pm\alpha$ gerçek kısımları frekansı, $\beta$ sanal kısmı azalmayı verir.
:::

$k(x) = \lambda e^{-|x|} \cos x$ için sembolün payı $\omega^4 - 2\lambda\omega^2 + 4 - 4\lambda$'dır. $\omega^2$'nin bir polinomu olarak bunun, ancak ve ancak $\lambda \ge 2\sqrt2 - 2 \approx 0.8284$ ise $\ge 0$ olan bir kökü vardır. Demek ki bu değere kadar denklemin tek türlü bir çözümü vardır. Bu değerde iki sıfır çifti gerçek doğru üzerinde buluşur.

## Gerçek doğru üzerinde bir sıfır

$\lambda \ge \frac12$ için @eq:whop-exponential-symbol sembolünün, $\beta = \sqrt{2\lambda - 1}$ ile, $\pm\beta$ gerçek sıfırları vardır. Krein teoremi bu durum hakkında hiçbir şey söylemez.

::: proposition prop:whop-critical (Gerçek bir sıfırda indeks yoktur) {lean="none: rests on thm:whop-krein"}
$\lambda \ge \frac12$, $k(x) = \lambda e^{-|x|}$ ve $1 \le p \le \infty$ olsun. O zaman $W_\sigma$, $L^p(0, \infty)$ üzerinde bir Fredholm operatörü değildir.
:::

::: proof
$0 < \varepsilon < 1$ için şöyle olsun:
$$ \sigma_\varepsilon^+(\omega) = \frac{(\omega - \beta - i\varepsilon)(\omega + \beta - i\varepsilon)}{\omega^2 + 1} , \qquad \sigma_\varepsilon^-(\omega) = \frac{(\omega - \beta + i\varepsilon)(\omega + \beta + i\varepsilon)}{\omega^2 + 1} . $$
İkisi de $\mathcal{W}$'dedir, limitleri 1'dir ve gerçek sıfırları yoktur. Üst yarı düzlemde bir kutup vardır. $\sigma_\varepsilon^+$ fonksiyonunun orada iki sıfırı vardır, $\sigma_\varepsilon^-$'nin ise hiç yoktur. Demek ki dolanım sayıları 1 ve $-1$'dir ve @thm:whop-krein gereğince operatörlerin indeksleri $-1$ ve 1'dir. Öte yandan
$$ \sigma_\varepsilon^\pm(\omega) - \sigma(\omega) = \frac{\mp 2i\varepsilon\omega - \varepsilon^2}{\omega^2 + 1} . $$
eşitliği geçerlidir. $\frac{1}{\omega^2 + 1}$ ve $\frac{\omega}{\omega^2 + 1}$ fonksiyonları $\mathcal{W}$'dedir, dolayısıyla farkın $\mathcal{W}$'deki normu en çok $c\varepsilon$'dur. Buradan, $W_\sigma$'nın her komşuluğunda indeksi 1 olan Fredholm operatörleri ve indeksi $-1$ olan başkaları vardır. $W_\sigma$ bir Fredholm operatörü olsaydı indeks onun yakınında sabit olurdu (@prop:fred-open).
:::

$\lambda$ artıp $\frac12$'yi geçince operatör, birebir örten bir dönüşümden indeksi olmayan bir operatöre dönüşür. $p = \infty$ ve $\lambda > \frac12$ için sıfır uzayında @eq:whop-opening-wave fonksiyonu vardır. $p = 2$ için görüntüsü kapalı değildir (@exr:whop-closed-range).

## Arkasındaki diferansiyel denklem

@sec:whop-opening kısmında denklemi bir diferansiyel denklemle çözdük. $g$ sınırlı ve iki kez sürekli türevlenebilir olsun, $u$ da sınırlı bir çözüm olsun. Aynı adımlar şunu verir:
$$ -u'' + b^2 u = g - g'' , \qquad u'(0) - g'(0) = u(0) - g(0) . $$ {#eq:whop-boundary-problem}
Diferansiyel denklem, $\omega$ yerine $i \frac{d}{dx}$ konmuş $(\omega^2 + b^2) \hat u = (\omega^2 + 1) \hat g$'dir. Demek ki sembolün payı $u$'ya, paydası $g$'ye etki eder.

Bu, her rasyonel $\sigma = \frac{P}{Q}$ sembolü için doğrudur. $W_\sigma u = g$ denklemi, 0'da sınır koşulları olan $P\big( i\frac{d}{dx} \big) u = Q\big( i\frac{d}{dx} \big) g$ diferansiyel denklemidir. Sayma basittir:

- $g$'siz diferansiyel denklemin, $P$'nin $\omega$ sıfırları için $e^{-i\omega x}$ çözümleri vardır. Bunların arasında sınırlı olanlar alt yarı düzlemdeki sıfırlara aittir. $m$ katlı bir sıfır, $1, x, \dots, x^{m-1}$ çarpanlarıyla $m$ çözüm verir.
- $v = u - g$ fonksiyonu $\int_0^\infty k(x - y) u(y) \, dy$'dir. Bu formülü $x < 0$ için de kullanabiliriz. Orada $Q\big( i\frac{d}{dx} \big) v = 0$'dır ve yalnızca üst yarı düzlemdeki kutuplar ortaya çıkar, çünkü $x \to -\infty$ iken $v$ sınırlıdır. $x = 0$'da $v$ fonksiyonu ve mertebesi $Q$'nun derecesinden küçük olan türevleri, $u(0)$'dan ve türevlerinden gelen terimler farkıyla, sıçrama olmadan devam eder. Demek ki sınır koşullarının sayısı, $Q$'nun derecesi eksi üst yarı düzlemdeki kutupların sayısıdır. Bu, alt yarı düzlemdeki kutupların sayısıdır.

Serbest sabitler eksi koşullar, $\sigma$'nın alt yarı düzlemdeki sıfırlarının sayısı eksi oradaki kutuplarının sayısıdır. Limiti 1 olan bir sembolün kutupları kadar sıfırı vardır, dolayısıyla bu sayı $-\kappa$'dır. İntegral denklemi bu saymayı gizler, dolanım sayısı ise gösterir.

::: check chk:whop-rational
1. $\lambda = -4$ ise $b$'yi, rezolvent çekirdeğini ve $g = 1$ için çözümü bulun.
2. $\sigma(\omega) = \frac{\omega + i}{\omega - i}$ için denklemi bir diferansiyel denklem olarak yazın. Kaç sınır koşulu vardır?
3. $\lambda < \frac12$ ile $\lambda \to \frac12$ olsun. @eq:whop-exponential-resolvent içindeki $r(x, y)$'nin limiti nedir?
:::
