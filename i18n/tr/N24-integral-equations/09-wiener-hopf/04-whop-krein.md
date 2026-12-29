---
title: Krein teoremi
source: content/N24-integral-equations/09-wiener-hopf/04-whop-krein.md
source_hash: "bbe5bfce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\kappa = 0$ ise çarpanlar yarı doğru üzerindeki denklemi çözer. Başka $\kappa$'lar için, Bölüm 8'deki gibi, serbest sabitler ya da sağ taraf üzerinde koşullar vardır. Bu kısım bunları sayar ve bunu $1 \le p \le \infty$ olan bütün $L^p(0, \infty)$ uzayları için aynı anda yapar.

## Wiener-Hopf operatörlerinin çarpımları

$\mathcal{W}$'deki $\tau = \alpha + \hat f$ için şöyle olsun:
$$ W_\tau u(x) = \alpha u(x) + \int_0^\infty f(x - y) \, u(y) \, dy , \qquad x > 0 . $$ {#eq:whop-general-operator}
O zaman, önceki gibi, $\lVert W_\tau u \rVert_p \le \lVert \tau \rVert \lVert u \rVert_p$'dir. Bütün doğru üzerinde $C_{\sigma\tau} = C_\sigma C_\tau$'dur. Yarı doğru üzerinde bu kural genel olarak yanlıştır: $W_\sigma W_\tau$ çarpımında $C_\tau u$ fonksiyonu, $C_\sigma$ ona etki etmeden önce 0'da kesilir.

::: lemma lem:whop-product (Çarpım kuralı) {lean="none: rests on eq:whop-general-operator"}
$\sigma, \tau \in \mathcal{W}$ ve $1 \le p \le \infty$ olsun. $\sigma \in \mathcal{W}_-$ ya da $\tau \in \mathcal{W}_+$ ise $L^p(0, \infty)$ üzerinde $W_{\sigma\tau} = W_\sigma W_\tau$'dur.
:::

::: proof
$E \colon L^p(0, \infty) \to L^p(\mathbb{R})$ 0 ile genişletme, $R$, $(0, \infty)$'a kısıtlama ve $Q$, $(-\infty, 0)$'ın gösterge fonksiyonuyla çarpma olsun. O zaman $W_\sigma = R C_\sigma E$'dir ve $L^p(\mathbb{R})$ üzerinde $ER + Q = I$'dır. Demek ki
$$ W_{\sigma\tau} = R C_\sigma C_\tau E = R C_\sigma (ER + Q) C_\tau E = W_\sigma W_\tau + R C_\sigma Q C_\tau E . $$ {#eq:whop-defect}
$\tau \in \mathcal{W}_+$ ise $C_\tau E u$, $(-\infty, 0)$ üzerinde 0'dır, çünkü $(0, \infty)$ üzerindeki iki fonksiyonun evrişimi orada 0'dır. Demek ki $Q C_\tau E = 0$'dır. $\sigma \in \mathcal{W}_-$ ise $C_\sigma$, $(0, \infty)$ üzerinde 0 olan bir fonksiyonu yine böyle bir fonksiyona gönderir. Demek ki $R C_\sigma Q = 0$'dır.
:::

$\sigma_+$ ve $\frac{1}{\sigma_+}$, $\mathcal{W}_+$'da ise lemma $W_{1/\sigma_+} W_{\sigma_+} = W_{\sigma_+} W_{1/\sigma_+} = I$ verir. Aynısı $\sigma_-$ için geçerlidir. Demek ki iki çarpanın operatörleri tersinirdir ve $W_\sigma = W_{\sigma_-} W_{\sigma_+}$'daki sıra önemlidir.

Devriğe de ihtiyacımız var. $\frac1p + \frac1q = 1$ ile $u \in L^p(0, \infty)$ ve $w \in L^q(0, \infty)$ için Fubini teoremi şunu verir:
$$ \int_0^\infty (W_\tau u) \, w \, dx = \int_0^\infty u \, (W_{\tilde\tau} w) \, dx , \qquad \tilde\tau(\omega) = \tau(-\omega) . $$ {#eq:whop-transpose}

## t'nin kuvvetleri

$t = \frac{\omega - i}{\omega + i}$ fonksiyonuyla $S = W_t$ ve $S' = W_{1/t}$ olsun. $t = 1 - \frac{2i}{\omega + i}$, $\frac1t = 1 + \frac{2i}{\omega - i}$ ve @eq:whop-two-transforms eşitliklerinden
$$ S u(x) = u(x) - 2 \int_0^x e^{-(x - y)} \, u(y) \, dy , \qquad S' u(x) = u(x) - 2 \int_x^\infty e^{x - y} \, u(y) \, dy . $$ {#eq:whop-shifts}
Burada $t \in \mathcal{W}_+$ ve $\frac1t \in \mathcal{W}_-$'dir. Demek ki @lem:whop-product gereğince $S^n = W_{t^n}$ ve $S'^n = W_{t^{-n}}$'dir. $n \ge 1$ için
$$ N_n = \{ P(x) \, e^{-x} : P \text{ bir polinom ve derecesi şundan küçük: } n \} , $$ {#eq:whop-null-space}
olsun. Bu, her $L^p(0, \infty)$'da, boyutu $n$ olan bir uzaydır.

::: lemma lem:whop-shifts (S ve S' operatörleri) {lean="none: rests on eq:whop-shifts"}
$1 \le p \le \infty$ ve $n \ge 1$ olsun. $L^p(0, \infty)$ üzerinde şunlar geçerlidir.

1. $S'^n S^n = I$'dır. Demek ki $S^n$ birebirdir ve $S'^n$ örtendir.
2. $S'^n$'nin sıfır uzayı $N_n$'dir.
3. $S^n$'nin görüntüsü, $0 \le j < n$ için $\int_0^\infty g(y) \, y^j e^{-y} \, dy = 0$ olan bütün $g$'lerin kümesidir. Böyle bir $g$ için $S^n u = g$'nin çözümü $u = S'^n g$'dir.
:::

::: proof
*Madde 1.* Bu, $\sigma = t^{-n} \in \mathcal{W}_-$ ve $\tau = t^n$ ile @lem:whop-product lemmasıdır.

*Madde 2.* Önce $n = 1$ olsun. $S'u = 0$ ise $u(x) = 2e^x \int_x^\infty e^{-y} u(y) \, dy$'dir. Demek ki $u$ süreklidir, sonra türevlenebilirdir ve $u' = u - 2u = -u$'dur. Buradan $u = ce^{-x}$'tir ve bu fonksiyonlar $S'u = 0$'ı sağlar. Şimdi
$$ S'(x^j e^{-x}) = x^j e^{-x} - 2e^x \int_x^\infty y^j e^{-2y} \, dy . $$
eşitliğini kullanırız. Kısmi integrasyon, derecesi $j$'den küçük bir $P$ polinomuyla $\int_x^\infty y^j e^{-2y} \, dy = e^{-2x} \big( \frac12 x^j + P(x) \big)$ verir. Demek ki, $N_0 = \{0\}$ olmak üzere, $S'$, $N_n$'yi $N_{n-1}$'in içine gönderir. $S'$'nin $N_n$ üzerindeki sıfır uzayının boyutu 1'dir, dolayısıyla görüntünün boyutu $n - 1$ ve $S' N_n = N_{n-1}$'dir. Bu $S'^n N_n = \{0\}$ verir. Tersine, $n \ge 2$ ile $S'^n u = 0$ olsun. Tümevarımla $S'u \in N_{n-1}$'dir, dolayısıyla bir $w \in N_n$ ile $S'u = S'w$'dur. O zaman $u - w \in N_1$ ve $u \in N_n$'dir.

*Madde 3.* $g = S^n u$ ve $w \in N_n$ olsun. @eq:whop-transpose gereğince $S$'nin devriği $S'$'dir, dolayısıyla $\int g w \, dx = \int u \, (S'^n w) \, dx = 0$'dır. Bunlar koşullardır. Tersine, $g$ bunları sağlasın ve $h = g - S^n S'^n g$ olsun. O zaman madde 1 gereğince $S'^n h = S'^n g - S'^n g = 0$'dır, dolayısıyla $h \in N_n$'dir. $h$ koşulları da sağlar, çünkü $g$ ve $S^n S'^n g$ sağlar. $\bar h \in N_n$ ile $\int |h|^2 \, dx = 0$ elde ederiz. Demek ki $h = 0$ ve $g = S^n (S'^n g)$'dir.
:::

$S$ operatörü dizileri sağa kaydırmaya, $S'$ ise sola kaydırmaya benzer. @sec:tplz-toeplitz kısmında, Hardy uzayı üzerindeki $z$ ve $z^{-1}$ sembollü operatörler bu kaydırmalardır.

## Teorem

Sıradaki sonuç, **yarı doğru üzerindeki denklemler için Krein teoremi**dir (Krein's theorem on the half-line). Boyutların sayılmasından daha keskindir, çünkü içindeki bütün fonksiyonlar her $p$ için aynıdır.

::: theorem thm:whop-krein (Yarı doğru üzerindeki denklemler için Krein teoremi) {lean="none: rests on thm:whop-factorization"}
$k \in L^1(\mathbb{R})$ ile $\sigma = 1 - \hat k$'nin $\mathbb{R}$ üzerinde sıfırı olmasın. $\kappa$ onun dolanım sayısı, $\sigma = \sigma_- t^\kappa \sigma_+$ onun @eq:whop-general-factorization çarpanlara ayırması ve $1 \le p \le \infty$ olsun. $L^p(0, \infty)$ üzerinde $W_\sigma$'yı ele alın.

1. $\kappa = 0$ ise $W_\sigma$ birebir örtendir ve $W_\sigma^{-1} = W_{1/\sigma_+} W_{1/\sigma_-}$'dir.
2. $\kappa < 0$ ise $W_\sigma$ örtendir. Sıfır uzayı $W_{1/\sigma_+} N_{|\kappa|}$'dır. Bunun boyutu $|\kappa|$'dır ve fonksiyonları $L^1 \cap L^\infty$'dadır.
3. $\kappa > 0$ ise $W_\sigma$ birebirdir. $W_\sigma u = g$ denkleminin ancak ve ancak şu koşullar sağlanıyorsa bir çözümü vardır:
$$ \int_0^\infty g(x) \, w_j(x) \, dx = 0 \qquad (0 \le j < \kappa) , \qquad w_j = W_\tau (x^j e^{-x}) , \quad \tau(\omega) = \frac{1}{\sigma_-(-\omega)} . $$ {#eq:whop-conditions}
$w_j$ fonksiyonları doğrusal bağımsızdır ve $L^1 \cap L^\infty$'dadır. Çözüm $u = W_{1/\sigma_+} S'^\kappa W_{1/\sigma_-} g$'dir.

Her durumda $W_\sigma$ bir Fredholm operatörüdür ve indeksi her $p$ için $-\kappa$'dır.
:::

::: proof
Planın dört adımı vardır. Birincisi, $\sigma$'nın çarpanlara ayrılması $W_\sigma$'nın, ikisi tersinir olan üç operatöre çarpanlara ayrılmasını verir. İkincisi, ortadaki $S^\kappa$ ya da $S'^{|\kappa|}$'dır ve onun sıfır uzayını ve görüntüsünü biliyoruz. Üçüncüsü, bunları $W_\sigma$'ya taşırız. Dördüncüsü, bir devrik, koşulları $g$'nin integrallerine dönüştürür.

*Adım 1.* $\sigma_+ \in \mathcal{W}_+$ ve $\sigma_- \in \mathcal{W}_-$ olduğundan @lem:whop-product şunu verir:
$$ W_\sigma = W_{\sigma_- t^\kappa} W_{\sigma_+} = W_{\sigma_-} W_{t^\kappa} W_{\sigma_+} . $$ {#eq:whop-three-factors}
$W_{\sigma_-}$ ve $W_{\sigma_+}$ operatörleri tersinirdir ve tersleri $W_{1/\sigma_-}$ ve $W_{1/\sigma_+}$'dır.

*Adım 2.* $\kappa = 0$ için ortadaki çarpan $I$'dır ve madde 1 ispatlanmıştır. $\kappa < 0$ için bu çarpan, örten olan ve sıfır uzayı $N_{|\kappa|}$ olan $S'^{|\kappa|}$'dır (@lem:whop-shifts). $\kappa > 0$ için birebir olan $S^\kappa$'dır.

*Adım 3.* $\kappa < 0$ olsun. O zaman $W_\sigma$, örten operatörlerin bir çarpımı olarak örtendir. $W_\sigma u = 0$, ancak ve ancak $W_{\sigma_+} u \in N_{|\kappa|}$, yani $u \in W_{1/\sigma_+} N_{|\kappa|}$ ise doğrudur. $W_{1/\sigma_+}$ operatörü birebirdir, $L^1$'i $L^1$'e ve $L^\infty$'u $L^\infty$'a gönderir. Bu, boyutu verir ve fonksiyonlar iki uzaydadır.

*Adım 4.* $\kappa > 0$ olsun. O zaman $W_\sigma$, birebir operatörlerin bir çarpımı olarak birebirdir. $W_\sigma u = g$ denklemi $S^\kappa W_{\sigma_+} u = W_{1/\sigma_-} g$ der. @lem:whop-shifts içindeki madde 3 gereğince bunun ancak ve ancak şu koşullar sağlanıyorsa bir çözümü vardır:
$$ \int_0^\infty (W_{1/\sigma_-} g)(x) \, x^j e^{-x} \, dx = 0 \qquad (0 \le j < \kappa) , $$
ve o zaman $W_{\sigma_+} u = S'^\kappa W_{1/\sigma_-} g$'dir. @eq:whop-transpose gereğince integraller $\int g w_j \, dx$'tir. Burada $\tau \in \mathcal{W}_+$'dır ve tersi de $\mathcal{W}_+$'dadır, dolayısıyla $W_\tau$, $L^1$ üzerinde ve $L^\infty$ üzerinde tersinirdir. Demek ki $w_j$'ler doğrusal bağımsızdır ve $L^1 \cap L^\infty$'dadır.

Hölder eşitsizliği gereğince $g \mapsto \int g w_j \, dx$, her $p$ için $L^p$ üzerinde sınırlı bir fonksiyoneldir. Demek ki $\kappa > 0$ için görüntü kapalıdır ve koboyutu $\kappa$'dır. Her durumda sıfır uzayının boyutu eksi görüntünün koboyutu $-\kappa$'dır (@def:fred-operator, @def:fred-index).
:::

::: remark rem:whop-index-sign (İndeksin işareti)
$W_\sigma$'nın indeksi, $\sigma$'nın dolanım sayısının *eksi* işaretlisidir. Nedenini $S$ operatörü gösterir: $t$'nin dolanım sayısı 1'dir ve $S$ birebirdir, görüntüsünü ise bir koşul belirler. @sec:tplz-toeplitz kısmındaki $z$ sembollü Toeplitz operatörü de bu özellikleri taşır ve Bölüm 11 bütün Toeplitz operatörleri için aynı işareti bulur. @sec:rhpr-dominant kısmında $aI + bS$'nin indeksi, $\frac{a - b}{a + b}$ katsayısının indeksinin *artı* işaretlisidir. Nedeni bu oranın seçimidir. $\frac{a + b}{a - b}$ ile orada da işaret eksi olurdu.
:::

$\sigma = t^\kappa$ için taban fonksiyonları ve $w_j$ fonksiyonları basittir, çünkü iki çarpan da 1'dir. @fig:whop-krein onları gösterir.

::: figure fig:whop-krein {fig=n24-whop-krein width=0.95}
@thm:whop-krein teoreminin $\sigma = t^\kappa$ için söylediği. Ortanın solunda: $\kappa = -2$ ve $\kappa = -1$ için sıfır uzayının bir tabanındaki fonksiyonlar. Ortada, $\kappa = 0$ için, operatör birebir örtendir. Ortanın sağında: $\kappa = 1$ ve $\kappa = 2$ için $\int g w_j \, dx = 0$ koşullarının $w_j$ fonksiyonları.
:::

::: example ex:whop-mobius (Bir koşul ve bir serbest sabit)
*$\frac{\omega - i}{\omega + i}$ sembolü.* Burada $x > 0$ için $k(x) = 2e^{-x}$ ve $x < 0$ için $k(x) = 0$'dır. Dolanım sayısı $\kappa = 1$'dir ve $W_\sigma u = g$ denklemi şudur:
$$ u(x) - 2 \int_0^x e^{-(x - y)} \, u(y) \, dy = g(x) . $$
Bu bir Volterra denklemidir, dolayısıyla her sınırlı aralık üzerinde integrallenebilir olan tam olarak bir $u$ çözümü vardır. Ama bu $u$ yalnızca $\int_0^\infty g(y) e^{-y} \, dy = 0$ ise $L^p(0, \infty)$'dadır. $g = (1 - 2x)e^{-x}$ için integral $\frac12 - \frac12 = 0$ ve $u = e^{-x}$'tir. $g = e^{-x}$ için integral $\frac12$'dir. Volterra denkleminin çözümü $u = e^{-x} + 2 \int_0^x e^{x - y} e^{-y} \, dy = e^x$'tir ve hiçbir $L^p(0, \infty)$'da değildir.

*$\frac{\omega + i}{\omega - i}$ sembolü.* Şimdi $x > 0$ için $k(x) = 0$, $x < 0$ için $k(x) = 2e^x$ ve $\kappa = -1$'dir. Denklem şudur:
$$ u(x) - 2 \int_x^\infty e^{x - y} \, u(y) \, dy = g(x) . $$
Sıfır uzayının fonksiyonu $e^{-x}$'tir. $g = e^{-x}$ için, @lem:whop-shifts içindeki madde 1 gereğince, bir çözüm $Sg = (1 - 2x)e^{-x}$'tir ve bütün çözümler $u = (1 - 2x)e^{-x} + ce^{-x}$'tir.
:::

## Rezolvent

$\kappa = 0$ için çarpanların terslerini $(0, \infty)$ üzerindeki fonksiyonlarla yazın:
$$ \frac{1}{\sigma_+(\omega)} = 1 + \int_0^\infty \gamma_+(x) \, e^{i\omega x} \, dx , \qquad \frac{1}{\sigma_-(\omega)} = 1 + \int_0^\infty \gamma_-(x) \, e^{-i\omega x} \, dx . $$ {#eq:whop-gamma}
$x < 0$ için $\gamma_+(x) = \gamma_-(x) = 0$ koyarız. Çift bir çekirdek için @cor:whop-even gereğince $\gamma_- = \gamma_+$'dır.

::: corollary cor:whop-resolvent (Rezolvent çekirdeği) {lean="none: rests on thm:whop-krein"}
$\kappa = 0$ olsun. $W_\sigma u = g$'nin $L^p(0, \infty)$'daki çözümü, aşağıdaki $r$ ile $u(x) = g(x) + \int_0^\infty r(x, y) \, g(y) \, dy$'dir:
$$ r(x, y) = \gamma_+(x - y) + \gamma_-(y - x) + \int_0^{\min(x, y)} \gamma_+(x - z) \, \gamma_-(y - z) \, dz . $$ {#eq:whop-resolvent}
:::

::: proof
@thm:whop-krein gereğince $v = W_{1/\sigma_-} g$ ile $u = W_{1/\sigma_+} v$'dir. Bunlar şunlardır:
$$ v(z) = g(z) + \int_z^\infty \gamma_-(y - z) \, g(y) \, dy , \qquad u(x) = v(x) + \int_0^x \gamma_+(x - z) \, v(z) \, dz . $$
Birinci formülü ikincinin içine koyun. Fubini teoremi gereğince çift katlı integral $\int_0^\infty g(y) \int_0^{\min(x, y)} \gamma_+(x - z) \gamma_-(y - z) \, dz \, dy$'dir. Fubini teoremi hemen hemen her $x$ için uygulanabilir, çünkü aynı formüller $|\gamma_+|$, $|\gamma_-|$ ve $|g|$ ile $L^p$'de bir fonksiyon verir.
:::

Bütün doğru üzerinde rezolvent çekirdeği yalnızca $x - y$'ye bağlıdır. Burada üçüncü terim, noktaların kenara uzaklığına da bağlıdır.

Sağ taraf 1 ise çarpanlar cevabı $r$ çekirdeği olmadan verir. Bu, @sec:whop-opening kısmındaki kenar değerini açıklar.

::: proposition prop:whop-constant (Sağ taraf 1) {lean="none: rests on thm:whop-krein"}
$\kappa = 0$ olsun. $W_\sigma u = 1$'in $L^\infty(0, \infty)$'daki çözümü şudur:
$$ u(x) = \frac{1}{\sigma_-(0)} \Big( 1 + \int_0^x \gamma_+(y) \, dy \Big) . $$ {#eq:whop-constant}
Süreklidir, 0'daki değeri $\frac{1}{\sigma_-(0)}$ ve $\infty$'daki limiti $\frac{1}{\sigma(0)}$'dır. $k$ gerçek değerli ve çift ise $u(0) = \frac{1}{\sqrt{\sigma(0)}}$'dır.
:::

::: proof
$W_{1/\sigma_-} 1 = 1 + \int_0^\infty \gamma_-(s) \, ds = \frac{1}{\sigma_-(0)}$ fonksiyonu sabittir. @eq:whop-constant eşitliğini elde etmek için $W_{1/\sigma_+}$'yı uygulayın. Limit $\frac{1}{\sigma_-(0)} \cdot \frac{1}{\sigma_+(0)}$'dır. Son iddia @cor:whop-even sonucudur.
:::

$\lambda < \frac12$ ile $k(x) = \lambda e^{-|x|}$ için $\sigma(0) = 1 - 2\lambda = b^2$'dir. Demek ki, @eq:whop-opening-solution içindeki gibi, $u(0) = \frac1b$ ve $u(\infty) = \frac{1}{b^2}$'dir.

::: check chk:whop-krein
1. $\sigma(\omega) = \frac{\omega - 2i}{\omega + i}$ olsun. $\kappa$'yı ve $g$ üzerindeki koşulu bulun.
2. $\sigma = t^{-2}$ için $W_\sigma u = 0$'ın $L^2(0, \infty)$'da kaç çözümü vardır? Bir taban verin.
3. $\kappa = 0$ ve $g \in L^1 \cap L^\infty$ olsun. $L^1(0, \infty)$'daki çözüm neden $L^\infty(0, \infty)$'daki çözümle aynı fonksiyondur?
:::
