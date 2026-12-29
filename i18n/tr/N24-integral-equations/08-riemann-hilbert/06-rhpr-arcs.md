---
title: Yaylar ve katsayının sıçramaları
source: content/N24-integral-equations/08-riemann-hilbert/06-rhpr-arcs.md
source_hash: "ee408790"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir uçak kanadı, bir levhadaki bir çatlak ve düz bir anten, kapalı bir eğri üzerinde değil, bir yay üzerinde denklemlere götürür. Önceki kısımların yöntemi bir yay için de işler. Uçlar yeni bir şey getirir: $\Phi$'nin orada nasıl davranabileceğini söylememiz gerekir. Her seçim bir çözüm sınıfı verir ve her sınıfın kendi indeksi vardır.

Bu kısımda $\Gamma$, @sec:plem-arcs kısmındaki gibi, $a$'dan $b$'ye giden, $C^2$ sınıfından bir yaydır. Sol taraf yine $+$ tarafıdır. $\Gamma$'nın tümleyeni bağlantılıdır, dolayısıyla $\Phi$ bir bütün olarak bir holomorf fonksiyondur; $\Gamma$'nın $a$ ve $b$ dışındaki her noktasında soldan $\Phi^+$ ve sağdan $\Phi^-$ limitleri vardır.

## Çözüm sınıfları

::: definition def:rhpr-class (Uçlardaki sınıflar) {lean="none: Mathlib has no boundary values on an arc"}
$B$, $\{a, b\}$'nin bir alt kümesi olsun. Şu özellikleri olan bir $\Phi$ fonksiyonu *$B$ sınıfındadır*.

1. $\Phi$, $\mathbb{C} \setminus \Gamma$ üzerinde holomorftur ve $\infty$'da sonlu derecelidir. $\Gamma \setminus \{a, b\}$'nin noktalarında iki taraftan sürekli $\Phi^+$ ve $\Phi^-$ limitleri vardır.
2. $c$, $B$'de olan bir uçsa $\Phi$, $c$'de *hemen hemen sınırlıdır*: her $\varepsilon > 0$ için, $z \to c$ iken $|z - c|^\varepsilon \, \Phi(z) \to 0$'dır.
3. $c$, $B$'de olmayan bir uçsa $c$'nin yakınında $|\Phi(z)| \le M |z - c|^{-\delta}$ olan $M$ ve $\delta < 1$ sayıları vardır.
:::

Bir logaritma hemen hemen sınırlıdır ve @prop:plem-ends, bir Cauchy integralinin bir uçta logaritma gibi büyüyebileceğini gösterir. $\delta < 1$'li sınır, $\Phi$'yi $\Gamma$ üzerinde integrallenebilir yapar. $\delta = 1$'e izin verseydik $\frac{1}{z - c}$, $G = 1$ ve $g = 0$ için bir çözüm olurdu. $B = \varnothing$ kümesi en büyük sınıfı verir.

$0 < \alpha < 1$ olsun ve $G \in C^\alpha(\Gamma)$'nın sıfırı olmasın. Bir yayın çevresini dolaşan kapalı bir yol yoktur, dolayısıyla @lem:rhpr-logarithm, $G$'nin $\Gamma$'nın tamamı üzerinde bir $h$ logaritmasını verir ve $h \in C^\alpha(\Gamma)$'dır. Şunu koyarız:
$$ \gamma_a = n_a - \frac{h(a)}{2\pi i} , \qquad \gamma_b = n_b + \frac{h(b)}{2\pi i} , $$ {#eq:rhpr-exponents}
burada $n_a$ ve $n_b$ tam sayıları $B$ sınıfı için şöyle seçilir:

- $c \in B$ ise $0 \le \operatorname{Re} \gamma_c < 1$'dir.
- $c \notin B$ ise $-1 < \operatorname{Re} \gamma_c \le 0$'dır.

Bu, iki tam sayıyı da belirler. *Sınıfın indeksi* ve kanonik çözümü şunlardır:
$$ \kappa = -(n_a + n_b) , \qquad X(z) = (z - a)^{n_a} (z - b)^{n_b} \, e^{(Ch)(z)} . $$ {#eq:rhpr-arc-canonical}
İki üste $h$'nin önündeki işaretler farklıdır, çünkü $\Gamma$, $a$'da başlar ve $b$'de biter. $h$ yerine $h + 2\pi i k$ alırsak $n_a$, $n_a + k$ olur ve $n_b$, $n_b - k$ olur. İndeks ve $X$ aynı kalır, çünkü $2\pi i k$ sabitinin Cauchy integrali $k \log \frac{z - b}{z - a}$'dır.

Bir $c$ ucunu $B$'den çıkarırsak $n_c$ 1 azalır ve $\kappa$ 1 artar. Yalnızca $\operatorname{Re} \gamma_c = 0$ için hiçbir şey değişmez.

## Teorem

Bir Cauchy integralinin, yoğunluğun 0 olduğu bir uca kadar pürüzsüzlüğü gerekiyor.

::: lemma lem:rhpr-ends (Uçlara kadar pürüzsüz) {lean="none: rests on thm:plem-privalov, which is not in Mathlib"}
$0 < \alpha < 1$ ve $\varphi \in C^\alpha(\Gamma)$ olsun. $\Gamma \setminus \{a, b\}$'nin her noktasının $\Gamma$'da, üzerinde $(C\varphi)^+$ ve $(C\varphi)^-$'nin $\alpha$ üssüyle Hölder sürekli olduğu bir komşuluğu vardır. $c$ bir uçsa ve $\varphi(c) = 0$ ise bu $c$'nin yakınında da doğrudur; orada iki limitin de $c$'deki değeri, $(C\varphi)(z)$'nin $z \to c$ iken limitidir.
:::

::: proof
Önce $c$ bir iç nokta olsun. Bir öteleme ve bir dönmeden sonra $c = 0$'dır ve $\Gamma$, 0'ın yakınında, $f(0) = f'(0) = 0$ olan, $C^2$ sınıfından bir $y = f(x)$ fonksiyonunun grafiğidir. $|x| \le r$ için bu grafiği korur ve $f$'yi, $|x| \le r$ için 1, $|x| \ge 2r$ için 0 olan pürüzsüz bir fonksiyonla çarparız. Küçük bir $r$ için yeni grafik $x$ ekseninin yakınındadır ve $|x| \ge 2r$ için bu eksene eşittir. $-3r$ ve $3r$ noktalarını sol tarafta büyük bir eğriyle birleştiririz. Böylece $\Gamma$'nın $|x| \le r$ parçasını içeren ve orada aynı sol tarafı olan, $C^2$ sınıfından kapalı bir $\Gamma_1$ eğrisi elde ederiz.

$\eta$, 0'ın yakınında 1 ve $|x| < r$ parçasının dışında 0 olan pürüzsüz bir fonksiyon olsun. O zaman $\varphi = \eta\varphi + (1 - \eta)\varphi$'dir. İkinci parçanın Cauchy integrali 0'ın yakınında holomorftur, çünkü yoğunluğu orada 0'dır. Birinci parça, $C^\alpha(\Gamma_1)$'de bir yoğunluktur. @thm:plem-privalov gereğince onun Cauchy integralinin $C^\alpha(\Gamma_1)$'de limitleri vardır.

Şimdi $c$, $\varphi(c) = 0$ olan bir uç olsun. @prop:plem-ends önermesinin ispatındaki gibi, yayı $c$'nin ötesine uzatır ve yeni parça üzerinde $\varphi = 0$ koyarız. Bu, $C\varphi$'nin hiçbir değerini değiştirmez, yeni yoğunluk aynı üsle Hölder süreklidir ve $c$ bir iç noktadır. $\varphi(c)$ sıçraması 0'dır, dolayısıyla $c$'deki iki limit eşittir.
:::

::: theorem thm:rhpr-arcs (Bir yay üzerinde Riemann-Hilbert problemleri) {lean="none: rests on thm:plem-privalov and prop:plem-ends, which are not in Mathlib"}
$0 < \alpha < 1$ olsun, $G \in C^\alpha(\Gamma)$'nın sıfırı olmasın, $B \subseteq \{a, b\}$ olsun ve $\kappa$ ile $X$, @eq:rhpr-arc-canonical içindeki gibi olsun.

1. $X$, $B$ sınıfındadır, $\Gamma$ üzerinde olmayan noktalarda sıfırı yoktur, $\Gamma \setminus \{a, b\}$ üzerinde $X^+ = GX^-$'dir ve $z \to \infty$ için $z^\kappa X(z) \to 1$'dir. Bir $c$ ucunun yakınında $\frac{|X(z)|}{|z - c|^{\operatorname{Re} \gamma_c}}$ oranı iki pozitif sayının arasındadır.
2. $\Phi^+ = G\Phi^-$'nin $B$ sınıfındaki çözümleri, bir $P$ polinomuyla $XP$ fonksiyonlarıdır.
3. $g \in C^\alpha(\Gamma)$ olsun. $\Phi^+ = G\Phi^- + g$'nin $B$ sınıfındaki çözümleri, $\Psi = C \big( \frac{g}{X^+} \big)$ ve bir $P$ polinomuyla $\Phi = X(\Psi + P)$ fonksiyonlarıdır.
4. @thm:rhpr-homogeneous ve @thm:rhpr-nonhomogeneous içindeki, $\infty$'da sınırlı olan çözümler ve $\Phi(\infty) = 0$ olan çözümler için bütün sayımlar, $B$ sınıfında bu $\kappa$ ile ve $\mu_m = \int_\Gamma \frac{g(\tau) \tau^m}{X^+(\tau)} \, d\tau$ momentleriyle geçerlidir. Koşullar bağımsızdır.
:::

İspatın planı dört adımdır:

1. $Ch$'nin uçlardaki davranışı madde 1'i verir.
2. $g = 0$ için bir $\Phi$ çözümünde $\frac{\Phi}{X}$ oranının uçlarda kaldırılabilir tekil noktaları vardır. Bu, madde 2'yi verir.
3. Bir ucun yakınında $\frac{g}{X^+}$'yı bir kuvvet ile Hölder sürekli bir fonksiyonun çarpımı olarak yazarız. O zaman @prop:plem-ends, $X\Psi$'nin $B$ sınıfında olduğunu söyler.
4. Sayımlar yalnızca $\infty$'daki davranışı kullanır ve bu, kapalı bir eğri için olanla aynıdır.

::: proof
*Adım 1.* @prop:plem-ends gereğince $e^{Ch}$ fonksiyonunun iç noktalardaki limitlerinin oranı $e^h = G$'dir ve öteki iki çarpanın sıçraması yoktur. Demek ki $X^+ = GX^-$'dir. $\infty$'da $e^{Ch} \to 1$'dir, dolayısıyla $X$, $z^{n_a + n_b} = z^{-\kappa}$ gibi davranır. Hiçbir çarpanın sıfırı yoktur. $a$'nın yakınında, @prop:plem-ends içindeki madde 2, $Ch + \frac{h(a)}{2\pi i} \log(z - a)$'nın bir limiti olduğunu söyler. Demek ki
$$ X(z) = (z - a)^{\gamma_a} E(z) , \qquad (z - a)^{\gamma_a} = e^{\gamma_a \log(z - a)} , $$ {#eq:rhpr-end-factor}
burada $z \to a$ iken $E$'nin 0'dan farklı bir limiti vardır. Kuvvetin modülü $|z - a|^{\operatorname{Re} \gamma_a} e^{-\operatorname{Im} \gamma_a \arg(z - a)}$'dır. Argüman, $a$'nın yakınında, $\Gamma$ üzerinde olmayan noktalarda sınırlıdır, çünkü $\Gamma$'nın $a$'da bir teğeti vardır. Bu, madde 1'in $a$'daki sınırlarını verir. $b$'de $\frac{h(b)}{2\pi i}$'nin önündeki işaret ötekidir ve aynı akıl yürütme geçerlidir. $n_a$ ve $n_b$'nin seçimi o zaman $X$'in $B$ sınıfında olduğunu söyler: $c \in B$ için $X$, $c$'de sınırlıdır ve $c \notin B$ için $\delta = -\operatorname{Re} \gamma_c < 1$ alırız.

*Adım 2.* $\Phi$, $g = 0$ için $B$ sınıfında bir çözüm ve $q = \frac{\Phi}{X}$ olsun. Kapalı bir eğri için olduğu gibi, iç noktalarda $q^+ = q^-$'dir ve @lem:plem-glue gereğince $q$, $\mathbb{C} \setminus \{a, b\}$ üzerinde holomorftur. $c$ bir uç ve $\sigma = \operatorname{Re} \gamma_c$ olsun.

- $c \in B$ ise $0 \le \sigma < 1$'dir. Demek ki $|z - c| \, |q(z)| \le M |z - c|^{1 - \sigma} \, |\Phi(z)| \to 0$'dır, çünkü $\Phi$ hemen hemen sınırlıdır.
- $c \notin B$ ise $\sigma \le 0$'dır. Demek ki $|z - c| \, |q(z)| \le M |z - c|^{1 - \sigma - \delta} \to 0$'dır, çünkü $\delta < 1$'dir.

İki durumda da $c$ kaldırılabilir bir tekil noktadır (@thm:laur-riemann-removable). Demek ki $q$ bir tam fonksiyondur ve @thm:rhpr-homogeneous teoreminin ispatındaki gibi bir polinomdur. Tersine, $X$ ile birlikte $XP$ de $B$ sınıfındadır. Bu, madde 2'dir.

*Adım 3.* $\rho = \frac{g}{X^+}$ olsun. Bir iç noktanın yakınında $X^+$, @lem:rhpr-ends gereğince Hölder süreklidir ve sıfırı yoktur, dolayısıyla $\rho$ orada Hölder süreklidir. $c$ bir uç, $\sigma = \operatorname{Re} \gamma_c$ olsun ve $s > \sigma$ olan bir $s \in (0, 1)$ seçin. $c$'nin yakınında
$$ \rho(t) = \psi(t) \, (t - c)^{-s} , \qquad \psi(t) = \frac{g(t) \, (t - c)^{s - \gamma_c}}{E^+(t)} , $$ {#eq:rhpr-end-density}
eşitliğinin, bir $\beta < s$ üssüyle Hölder sürekli olan bir $\psi$ fonksiyonuyla geçerli olduğunu iddia ediyoruz. $c = a$ için $h_0 = h - h(a)$ olsun. $h(a)$ sabitinin Cauchy integrali $\frac{h(a)}{2\pi i} \log \frac{z - b}{z - a}$'dır. Demek ki $E = (z - b)^{n_b} \exp \big( \frac{h(a)}{2\pi i} \log(z - b) + Ch_0 \big)$'dır. @lem:rhpr-ends gereğince $E^+$, $a$'nın yakınında Hölder süreklidir ve sıfırı yoktur. $(t - c)^{s - \gamma_c}$ kuvvetinin üssü, $\operatorname{Re} \zeta = s - \sigma > 0$ olan bir $\zeta$'dır. Bu kuvvet, $s - \sigma$'dan küçük olan her $\beta \le 1$ üssüyle Hölder süreklidir. Bunu görmek için $|t - c| \ge |t' - c|$ olsun. $|t - t'| \ge \frac12 |t - c|$ ise iki değer de en çok $M|t - c|^{s - \sigma} \le M'|t - t'|^{s - \sigma}$'dır. Değilse $\Gamma$ üzerinde $t'$ ile $t$ arasındaki türev en çok $M |t - c|^{s - \sigma - 1}$'dir ve fark en çok $M|t - c|^{s - \sigma - 1} |t - t'| \le M'' |t - t'|^\beta$'dır. Demek ki $\psi$, Hölder sürekli fonksiyonların bir çarpımıdır. $\beta$'yı $s$'den küçük alırız. $b$ ucu için akıl yürütme aynıdır.

Şimdi $c$'nin yakınında 1, öteki ucun yakınında 0 olan pürüzsüz bir $\eta$ fonksiyonu alırız. $(1 - \eta)\rho$ yoğunluğu $c$'nin yakınında 0'dır ve Cauchy integrali $c$'de holomorftur. $\eta\rho = \eta\psi \, (t - c)^{-s}$ için @prop:plem-ends içindeki madde 3'ü, $b$ için yayı öteki yönde alarak kullanırız. Demek ki
$$ |\Psi(z)| \le M |z - c|^{-s} \qquad \text{şu noktanın yakınında: } c , $$ {#eq:rhpr-end-growth}
eşitsizliği, $s > \sigma$ olan her $s \in (0, 1)$ için geçerlidir. Madde 1 gereğince $|X\Psi| \le M |z - c|^{\sigma - s}$'dir. $c \in B$ ise $\sigma \ge 0$'dır ve $s$, $\sigma$'ya istediğimiz kadar yakın olabilir, dolayısıyla $X\Psi$ hemen hemen sınırlıdır. $c \notin B$ ise $\sigma > -1$'dir ve $s$, 0'a istediğimiz kadar yakın olabilir, dolayısıyla $\delta = s - \sigma < 1$ olabilir. İç noktalarda, @prop:plem-ends içindeki madde 1'in, $\rho$ çarpı uçların yakınında 0 olan bir fonksiyon için kullanılmasıyla, $\Psi^+ - \Psi^- = \rho$'dur. Demek ki $(X\Psi)^+ = G(X\Psi)^- + g$'dir ve $X\Psi$, $B$ sınıfında bir çözümdür. İki çözümün farkını madde 2 betimler. Bu, madde 3'tür.

*Adım 4.* $\rho$ fonksiyonu integrallenebilirdir, çünkü $s < 1$'dir. Demek ki @eq:rhpr-moment-series, $\Psi$ için geçerlidir. Sayımların kalanı, @thm:rhpr-nonhomogeneous teoreminin ispatındakiyle kelimesi kelimesine aynı biçimde, $z^\kappa X(z) \to 1$'den çıkar. Bağımsızlık için, bütün $g \in C^\alpha(\Gamma)$'lar için $\sum_m c_m \mu_m = 0$ olsun. Bu, $p(\tau) = \sum_m c_m \tau^m$ ile $\int_\Gamma g \, \frac{p}{X^+} \, d\tau = 0$ der. $\Gamma$'nın kısa bir parçasının dışında 0 olan $g$ fonksiyonlarıyla $\Gamma$ üzerinde $p = 0$ olduğu çıkar. Demek ki bütün $c_m$'ler 0'dır.
:::

$c \in B$ ise ve $\gamma_c$, $(0, 1)$'de bir gerçek sayıysa ispat daha fazlasını verir. O zaman @eq:rhpr-end-density içinde $s = \gamma_c$ olabilir, çünkü $\frac{g}{E^+}$ Hölder süreklidir. Demek ki $|\Psi(z)| \le M|z - c|^{-\gamma_c}$'dir ve her çözüm $c$'de sınırlıdır.

## Sabit bir katsayı

$\Gamma = [-1, 1]$, $a = -1$, $b = 1$ ve $0 < \gamma < 1$ ile $G = e^{2\pi i\gamma}$ olsun. $h = 2\pi i\gamma$ ile $\gamma_a = n_a - \gamma$ ve $\gamma_b = n_b + \gamma$ elde ederiz ve
$$ e^{Ch} = \Big( \frac{z - 1}{z + 1} \Big)^\gamma , $$ {#eq:rhpr-constant}
burada, $[-1, 1]$ üzerinde olmayan noktalarda, $\infty$'da 1'e yakınsayan dal alınır. $\frac{z - 1}{z + 1}$'in argümanının limiti doğru parçasının üst tarafında $\pi$, alt tarafında $-\pi$'dir. Demek ki limitlerin oranı, olması gerektiği gibi, $e^{2\pi i\gamma}$'dır. Fonksiyon 1'de 0'dır ve $-1$'de sınırsızdır. $B = \{1\}$ için kanonik çözüm budur (@fig:rhpr-arc). Tablo dört sınıfı da listeliyor. Oradaki kuvvetlerin çarpımları, @eq:rhpr-constant çarpı $z + 1$ ve $z - 1$'in tam sayı kuvvetleri anlamındadır.

| $B$ | $n_a$, $n_b$ | $X$ | $\kappa$ |
| --- | --- | --- | --- |
| $\varnothing$ | $0$, $-1$ | $(z + 1)^{-\gamma} (z - 1)^{\gamma - 1}$ | 1 |
| $\{-1\}$ | $1$, $-1$ | $(z + 1)^{1 - \gamma} (z - 1)^{\gamma - 1}$ | 0 |
| $\{1\}$ | $0$, $0$ | $(z + 1)^{-\gamma} (z - 1)^\gamma$ | 0 |
| $\{-1, 1\}$ | $1$, $0$ | $(z + 1)^{1 - \gamma} (z - 1)^\gamma$ | $-1$ |

::: figure fig:rhpr-arc {fig=n24-rhpr-arc width=0.72}
Gerçek doğru üzerinde $\big( \frac{z - 1}{z + 1} \big)^\gamma$'nın modülü; $\gamma = \frac14$, $\frac12$ ve $-\frac12$ için. $[-1, 1]$ doğru parçası üzerinde iki limitin modülü aynıdır. Pozitif bir $\gamma$, 1'de 0 değerini ve $-1$'de sınırsız bir fonksiyon verir. $\gamma$'nın işareti uçların yerlerini değiştirir.
:::

::: example ex:rhpr-root ($-1$ katsayısı ve karekök)
$G = -1$ için $\gamma = \frac12$'dir ve dört kanonik çözüm şunlardır:
$$ \frac{1}{\sqrt{z^2 - 1}} , \qquad \sqrt{\frac{z + 1}{z - 1}} , \qquad \sqrt{\frac{z - 1}{z + 1}} , \qquad \sqrt{z^2 - 1} , $$ {#eq:rhpr-roots}
burada, $[-1, 1]$ üzerinde olmayan noktalarda, $\infty$'da $\frac1z$, 1, 1 ve $z$ gibi davranan dallar alınır. Bunların her biri doğru parçasının bir tarafından öteki tarafına geçerken işaret değiştirir. $\Phi^+ = -\Phi^-$'nin $\infty$'da 0'a yakınsayan çözümleri $\varnothing$ sınıfında $\frac{c}{\sqrt{z^2 - 1}}$, öteki üç sınıfta yalnızca 0'dır.
:::

## Yeniden kanat profili denklemi

@thm:siec-finite-hilbert, ince bir kanadın denklemini Chebyshev polinomlarıyla çözer:
$$ \frac1\pi \operatorname{PV} \int_{-1}^1 \frac{\varphi(t)}{t - x} \, dt = f(x) \qquad (-1 < x < 1) . $$ {#eq:rhpr-airfoil}
$0 < \alpha < 1$ ile $f \in C^\alpha([-1, 1])$ olsun. Sol taraf $iS\varphi$'dir, dolayısıyla $S\varphi = -if$'dir. $\varphi$'yi, $\Phi$ bir $B$ sınıfında ve $\Phi(\infty) = 0$ olmak üzere, $\Phi^+ - \Phi^-$ fonksiyonları arasında ararız. Böyle bir fonksiyon için
$$ \Phi = C\varphi , \qquad S\varphi = \Phi^+ + \Phi^- . $$ {#eq:rhpr-arc-density}
Birinci formülü ispatlamak için $z$, $\Gamma$ üzerinde olmayan bir nokta olsun ve $\frac{\Phi(\tau)}{\tau - z}$'yi, $\Gamma$'yı çevreleyen ama $z$'yi çevrelemeyen kapalı bir eğri üzerinde integralleyin. Eğri, doğru parçasına paralel iki doğru parçasından ve uçların çevresinde, yarıçapı $r$ olan iki küçük çember yayından oluşur. Dış bölge için Cauchy formülü ve $\Phi(\infty) = 0$ gereğince integral $-2\pi i \, \Phi(z)$'dir. Paralel parçalar $\Gamma$'ya yaklaşınca, $[-1 + r, 1 - r]$ üzerinde $\int (\Phi^- - \Phi^+) \frac{d\tau}{\tau - z}$ artı yayların payını elde ederiz. Yayların uzunluğu $O(r)$'dir ve üzerlerinde, $\delta < 1$ ile, $|\Phi| = O(r^{-\delta})$'dır. Demek ki payları $r \to 0$ için 0'a yakınsar. İkinci formül birinciden ve @prop:plem-ends içindeki madde 1'den çıkar, çünkü $\varphi$, $(-1, 1)$'in her kapalı parçası üzerinde Hölder süreklidir.

Demek ki @eq:rhpr-airfoil, $\Phi(\infty) = 0$ ile $\Phi^+ = -\Phi^- - if$ problemidir. @thm:rhpr-arcs gereğince $\Phi = X(\Psi + P)$'dir. $X^- = -X^+$ olduğundan
$$ \varphi = \Phi^+ - \Phi^- = X^+ \Big( S \Big( \frac{-if}{X^+} \Big) + 2P \Big) . $$
$q$, $X^+$'nın bir sabit katı olan pozitif bir fonksiyon olsun. Sabit, birinci terimde birbirini götürür ve
$$ \varphi(x) = -\frac{q(x)}{\pi} \operatorname{PV} \int_{-1}^1 \frac{f(t)}{q(t) \, (t - x)} \, dt + c \, q(x) . $$ {#eq:rhpr-airfoil-solution}
$c$'ye ne olduğunu sınıfın $\kappa$ sayısı söyler:

| $\varphi$'nin hemen hemen sınırlı olduğu uçlar | $q(x)$ | $\kappa$ | çözümler |
| --- | --- | --- | --- |
| hiçbir uç | $\frac{1}{\sqrt{1 - x^2}}$ | 1 | bir serbest $c$ sabiti |
| $-1$ | $\sqrt{\frac{1 + x}{1 - x}}$ | 0 | tam olarak bir, $c = 0$ |
| $1$ | $\sqrt{\frac{1 - x}{1 + x}}$ | 0 | tam olarak bir, $c = 0$ |
| $-1$ ve $1$ | $\sqrt{1 - x^2}$ | $-1$ | $c = 0$, yalnızca $\int_{-1}^1 \frac{f(t)}{\sqrt{1 - t^2}} \, dt = 0$ ise |

Bir kanat için $\varphi$, dolaşımın yoğunluğudur. Havanın kanattan ayrıldığı uç keskindir ve hız orada sınırlı kalmalıdır. Bu, $\kappa = 0$ olan iki satırdan birini seçer. Dört satır, @thm:siec-finite-hilbert içindeki madde 2, 3 ve 4 ile uyuşur. Orada çözümler ağırlıklı bir $L^2$ uzayında aranır, burada ise uçlarda neye izin verildiğini kanonik çözümün sınıfı söyler.

::: algorithm alg:rhpr-airfoil (Dört sınıfta kanat profili denklemi)
Girdi: `f`, iki doğruluk değeri `left` ($-1$'de sınırlı) ve `right` (1'de sınırlı) olarak sınıf, `x` noktası ve düğümlerin `n` sayısı. Çıktı: $c = 0$ ile $\varphi(x)$. Program $f(t) = f(x) + (f(t) - f(x))$ yazar. $f(x)$ sabitiyle integral kapalı biçimde bilinir. Kalanda, pürüzsüz bir fonksiyon çarpı $\frac{1}{\sqrt{1 - t^2}}$ vardır ve onu, düğümleri $\cos \frac{\pi (j + 1/2)}{n}$ olan Gauss kuralı hesaplar. $x$ noktası bir düğüm olmamalıdır, çünkü o zaman $\frac{f(t) - f(x)}{t - x}$ oranının değeri yoktur. $x = 0$ için bu, tek sayı olan her $n$'de olur.

```go file=examples/N24/rhp/rhp.go region=airfoil
q := math.Sqrt(1 - x*x)
weight := func(t float64) float64 { return 1 } // r(t) sqrt(1 - t^2), r = 1/q
own := 0.0                                     // PV int r(t)/(t - x) dt
switch {
case left && !right:
    q = math.Sqrt((1 + x) / (1 - x))
    weight, own = func(t float64) float64 { return 1 - t }, -math.Pi
case right && !left:
    q = math.Sqrt((1 - x) / (1 + x))
    weight, own = func(t float64) float64 { return 1 + t }, math.Pi
case !left && !right:
    q = 1 / math.Sqrt(1-x*x)
    weight, own = func(t float64) float64 { return 1 - t*t }, -math.Pi*x
}
sum := f(x) * own
for j := 0; j < n; j++ {
    t := math.Cos(math.Pi * (float64(j) + 0.5) / float64(n))
    sum += math.Pi / float64(n) * weight(t) * (f(t) - f(x)) / (t - x)
}
return -q * sum / math.Pi
```
:::

$f(x) = e^x$ ve $n = 64$ için program şu değerleri verir.

| $x$ | $-0.9$ | $-0.5$ | $0.1$ | $0.5$ | $0.9$ |
| --- | --- | --- | --- | --- | --- |
| $-1$'de sınırlı | $-0.02759$ | $-0.01707$ | $0.26500$ | $0.98409$ | $4.76389$ |
| $1$'de sınırlı | $-5.83670$ | $-2.94093$ | $-2.27989$ | $-1.93976$ | $-1.04522$ |
| hiçbir uç, $c = 0$ | $-1.63558$ | $-0.82641$ | $-0.43944$ | $0.17475$ | $3.15590$ |

İki satırın farkları $\frac{1}{\sqrt{1 - x^2}}$'nin katlarıdır. @eq:rhpr-airfoil denkleminin sol tarafına $x = 0.31$'de konunca üçü de $e^{0.31} = 1.36343$'ü, $10^{-10}$'dan küçük bir hatayla verir. Dördüncü sınıfın çözümü yoktur, çünkü $\int_{-1}^1 \frac{e^t}{\sqrt{1 - t^2}} \, dt > 0$'dır. Formül yine de sayılar verir, ama o zaman denklemin sol tarafı 1.36343 yerine 0.09736'dır. Bir program formülü kullanmadan önce koşulu test etmelidir.

## Kapalı bir eğri üzerinde sıçramalar

Kapalı bir $\Gamma$ eğrisi üzerinde, bir $c$ noktasındaki bir sıçrama dışında Hölder sürekli olan bir katsayı aynı türdendir. $\Gamma$'yı $c$'de keseriz. O zaman eğri, iki ucu aynı nokta olan bir yaydır ve $h = \log G$'nin orada iki limiti, $h(c+)$ ve $h(c-)$ vardır. Burada $h(c+)$, $\Gamma$ yönünde $c$'den sonraki noktalardan limit, $h(c-)$ ise $c$'den önceki noktalardan limittir. Yayın başlangıcı $Ch$'nin $-\frac{h(c+)}{2\pi i} \log(z - c)$ terimini, sonu $\frac{h(c-)}{2\pi i} \log(z - c)$ terimini verir. Sonucu ispatsız ifade ediyoruz: $c$'nin yakınında $X$, aşağıdaki kuvvet
$$ (z - c)^{\gamma_c} , \qquad \gamma_c = n + \frac{h(c-) - h(c+)}{2\pi i} , \qquad n \in \mathbb{Z} , $$ {#eq:rhpr-jump-exponent}
çarpı sınırlı ve 0'dan uzak kalan bir fonksiyon gibi davranır. $n$ tam sayısı yine çözüm sınıfına aittir. $X = (z - c)^n e^{Ch}$ ile sınıfın indeksi $-n$'dir. @exr:rhpr-jump bir örneği bütün formülleriyle ele alır. Birden çok sıçramada her biri için bir çarpan vardır. Bir $\Gamma_0$ yayı, $\Gamma_0$'ın $\Gamma$'nın bir parçası olduğu ve kalan kısımda $G = 1$ olduğu özel durumdur. O zaman katsayının iki sıçraması vardır ve @eq:rhpr-jump-exponent, @eq:rhpr-exponents eşitliklerini verir.

::: check chk:rhpr-arcs
1. $\Gamma = [-1, 1]$ ve $G = i$ olsun. $\gamma$'yı ve $\{-1, 1\}$ sınıfında kanonik çözümün iki uçtaki davranışını bulun.
2. $G$ bir yay üzerinde gerçek ve pozitif olsun. Üslerin gerçek kısımları nedir? $\Phi^+ = G\Phi^-$'nin, uçlarda hemen hemen sınırlı ve $\infty$'da sınırlı olan kaç çözümü vardır?
3. $f(x) = x$ için @eq:rhpr-airfoil denkleminin iki uçta da sınırlı olan bir çözümü var mıdır?
:::
