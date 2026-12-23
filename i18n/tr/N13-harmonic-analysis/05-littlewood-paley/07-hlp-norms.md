---
title: "Parçalardan okunan normlar"
source: content/N13-harmonic-analysis/05-littlewood-paley/07-hlp-norms.md
source_hash: "19bf2349"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Frekansları en çok $R$ olan bir fonksiyon $\frac1R$'lik bir uzaklıkta fazla değişemez. Demek ki türevleri fonksiyonla, supremumu ortalama büyüklüğüyle denetlenir. $f \in L^p(\mathbb{R}^n)$'nin dönüşümü ılımlı bir distribüsyondur (@def:tdis-fourier). Daha büyük bir $|\xi| < R + \delta$ yuvarında $0$ olan her $\varphi$ Schwartz fonksiyonu için $\hat f(\varphi) = 0$ ise dönüşümün desteği $|\xi| \le R$ yuvarındadır.

::: proposition prop:hlp-bernstein (Bernstein eşitsizliği) {lean="none: planned for p = 2; Mathlib has no Bernstein inequality for band-limited functions"}
$1 \le p \le q \le \infty$, $R > 0$ ve $f \in L^p(\mathbb{R}^n)$ olsun ve $\hat f$'nin desteği $|\xi| \le R$'de olsun. O zaman $f$ hemen her yerde pürüzsüz bir fonksiyona eşittir ve her $\beta$ çoklu indisi için
$$ \lVert f \rVert_q \le C R^{n (\frac1p - \frac1q)} \lVert f \rVert_p , \qquad \lVert \partial^\beta f \rVert_p \le C_\beta R^{|\beta|} \lVert f \rVert_p , $$ {#eq:hlp-bernstein}
burada $C$ yalnızca $n$'ye, $C_\beta$ yalnızca $n$ ve $\beta$'ya bağlıdır.
:::

Bu, **bant sınırlı fonksiyonlar için Bernstein eşitsizliği**dir (Bernstein's inequality for band-limited functions). Bant sınırlı bir fonksiyon, sembolü bant üzerinde $1$ olan bir çekirdekle evrişimi alınınca değişmez ve o zaman türevi çekirdek üstlenir.

::: proof
$t = \frac{1}{2R}$ olsun. $\hat\Phi(t \xi)$ sembolü $|\xi| \le 2R$ için $1$'dir. @prop:tdis-rules önermesinin 3. maddesi gereğince $f - f * \Phi_t$'nin dönüşümü $(1 - \hat\Phi(t\xi)) \hat f$'dir. Bir $\varphi$ Schwartz fonksiyonu için $(1 - \hat\Phi(t \xi)) \varphi$ çarpımı $|\xi| < 2R$ için $0$'dır, dolayısıyla bu dönüşüm $0$'dır ve hemen her yerde $f = f * \Phi_t$'dir. Sağ taraf pürüzsüzdür.

$\frac1r = 1 - \frac1p + \frac1q$ olsun. @cor:hip-young gereğince $\lVert f * \Phi_t \rVert_q \le \lVert \Phi_t \rVert_r \lVert f \rVert_p$ ve $\lVert \Phi_t \rVert_r = t^{-n(1 - 1/r)} \lVert \Phi \rVert_r = (2R)^{n(1/p - 1/q)} \lVert \Phi \rVert_r$'dir. $\lVert \Phi \rVert_r$ normları en çok $\lVert \Phi \rVert_1 + \lVert \Phi \rVert_\infty$'dur. Türevler için $\partial^\beta (f * \Phi_t) = f * \partial^\beta \Phi_t$ ve $\lVert \partial^\beta \Phi_t \rVert_1 = (2R)^{|\beta|} \lVert \partial^\beta \Phi \rVert_1$'dir.
:::

Önerme $\Delta_j f$'ye ve $\Delta_{<j} f$'ye $R = 2^{j+1}$ ve $R = 2^j$ ile uygulanır. Demek ki $\Delta_j f$ parçası için mertebesi $1$ olan bir türev en çok bir $C 2^j$ çarpanına mal olur. $\gamma > 0$ için
$$ [f]_\gamma = \sup_{x \ne y} \frac{|f(x) - f(y)|}{|x - y|^\gamma} , $$ {#eq:hlp-holder-seminorm}
olsun ve $C^{0,\gamma}$, $[f]_\gamma < \infty$ olan sınırlı fonksiyonların, $\lVert f \rVert_\infty + [f]_\gamma$ normuyla alınan uzayı olsun.

::: theorem thm:hlp-holder (Parçalardan Sobolev ve Hölder normları) {lean="none: new; Mathlib has Hölder functions but no Littlewood-Paley decomposition"}
1. $s \ge 0$ olsun. Yalnızca $s$'ye bağlı bir $C$ vardır öyle ki $f \in L^2(\mathbb{R}^n)$ için
$$ \frac1C \lVert f \rVert_{H^s}^2 \le \lVert \Delta_{<0} f \rVert_2^2 + \sum_{j \ge 0} 2^{2js} \lVert \Delta_j f \rVert_2^2 \le C \lVert f \rVert_{H^s}^2 , $$ {#eq:hlp-sobolev-pieces}
burada değerler $\infty$ olabilir.
2. $0 < \gamma < 1$ olsun. Yalnızca $n$ ve $\gamma$'ya bağlı, şu özellikleri taşıyan bir $C$ vardır. $f \in C^{0,\gamma}$ ise bütün $j \in \mathbb{Z}$ için $\lVert \Delta_j f \rVert_\infty \le C \, 2^{-j\gamma} [f]_\gamma$'dır. $f \in L^\infty(\mathbb{R}^n)$ ve $B = \sup_{j \ge 0} 2^{j\gamma} \lVert \Delta_j f \rVert_\infty < \infty$ ise $f$ hemen her yerde, $C^{0,\gamma}$'da olan ve $[f]_\gamma \le C (\lVert f \rVert_\infty + B)$'yi sağlayan sürekli bir fonksiyona eşittir.
:::

1\. madde Plancherel teoremidir. 2. maddenin karşıtı için parçaların toplamını $2^j \approx \frac{1}{|x - y|}$'de ikiye ayırırız: yavaş parçalar $x$ ile $y$ arasında az değişir ve hızlı parçalar küçüktür.

::: proof
*Madde 1.* Her $\xi$'de $\hat\Phi(2\xi)$ ve $\hat\psi(2^{-j}\xi)$, $j \ge 0$, sembollerinin en çok ikisi $0$'dan farklıdır ve toplamları $1$'dir. Demek ki karelerinin toplamı $\frac12$ ile $1$ arasındadır. $j \ge 0$ ile $\hat\psi(2^{-j}\xi) \ne 0$ olan yerde $2^{j-1} < |\xi| < 2^{j+1}$ ve $\frac14 2^{2j} \le 1 + |\xi|^2 \le 5 \cdot 2^{2j}$'dir. $\hat\Phi(2\xi) \ne 0$ olan yerde $1 \le 1 + |\xi|^2 \le 2$'dir. Demek ki $(1 + |\xi|^2)^s$ ile $2^{2js}$ ve $1$ çarpanları en çok $5^s$ çarpanı farkıyla aynıdır. $|\hat f(\xi)|^2$ ile çarpın ve integral alın.

*Madde 2, $f \in C^{0,\gamma}$'nın parçaları.* $\int \psi \, dx = 0$ olduğundan her $x$ için
$$ |\Delta_j f(x)| = \Big| \int \psi_{2^{-j}}(y) \big( f(x - y) - f(x) \big) \, dy \Big| \le [f]_\gamma \int |y|^\gamma |\psi_{2^{-j}}(y)| \, dy = 2^{-j\gamma} [f]_\gamma \int |y|^\gamma |\psi(y)| \, dy . $$ {#eq:hlp-holder-pieces}

*Madde 2, karşıtı.* $\gamma > 0$ olduğundan sürekli fonksiyonların $\Delta_{<0} f + \sum_{j \ge 0} \Delta_j f$ toplamı düzgün yakınsar. Limiti süreklidir ve @prop:hlp-decomposition gereğince hemen her yerde $f$'dir. Limiti yeniden $f$ ile gösteririz. $0 < |x - y| < 1$ olsun. @prop:hlp-bernstein ve ortalama değer teoremi gereğince
$$ |\Delta_j f(x) - \Delta_j f(y)| \le C \min \big( 2^j |x - y|, \, 1 \big) \, 2^{-j\gamma} B \qquad (j \ge 0) , $$
ve $|\Delta_{<0} f(x) - \Delta_{<0} f(y)| \le C |x - y| \lVert f \rVert_\infty$'dur. Birinci sınırı $2^j \le \frac{1}{|x - y|}$ üzerinden, ikincisini öteki $j$'ler üzerinden toplarız. İkisi de geometrik seridir, birincisi $\gamma < 1$, ikincisi $\gamma > 0$ olduğundan yakınsar ve
$$ |f(x) - f(y)| \le C |x - y| \lVert f \rVert_\infty + CB |x - y| \! \sum_{2^j \le 1/|x - y|} \! 2^{j(1 - \gamma)} + CB \! \sum_{2^j > 1/|x - y|} \! 2^{-j\gamma} \le C' |x - y|^\gamma (\lVert f \rVert_\infty + B) . $$ {#eq:hlp-holder-sum}
$|x - y| \ge 1$ için $|f(x) - f(y)| \le 2 \lVert f \rVert_\infty \le 2 |x - y|^\gamma \lVert f \rVert_\infty$'dur.
:::

$\gamma = 1$ için karşıt geçersizdir. $f = \sum_{j \ge 1} 2^{-j} \cos(2\pi 2^j x)$ fonksiyonu için $\Delta_j f = 2^{-j} \cos(2\pi 2^j x)$'tir. Lipschitz olsaydı $f'$ sınırlı olurdu, ama $f'$'nün $\pm 2^j$'deki Fourier katsayılarının hepsinin modülü $\pi$'dir. Bu, Parseval formülüyle çelişir.

::: pitfall
$j \ge 0$ olan $\lVert \Delta_j f \rVert_\infty$ sayıları alçak frekansları görmez. Frekansı $\frac18$ olan $f(x) = \cos \frac{\pi x}{4}$ için hepsi $0$'dır, ama $[f]_\gamma > 0$'dır. Demek ki $[f]_\gamma$ için olan sınırda alçak frekanslar için bir terim, burada $\lVert f \rVert_\infty$, vardır.
:::

::: example ex:hlp-root (Bir sivri ucun parçaları)
$n = 1$ ve $a(x) = |x|^{1/2}$ olsun. O zaman $a(2^{-j} x) = 2^{-j/2} a(x)$'tir, dolayısıyla
$$ a * \psi_{2^{-j}}(x) = 2^{-j/2} F(2^j x) , \qquad F(x) = \int |x - y|^{1/2} \psi(y) \, dy . $$ {#eq:hlp-root}
$0$'ın yakınında $\hat\psi = 0$ olduğundan bütün $m \ge 0$ için $\int y^m \psi(y) \, dy = 0$'dır. Büyük $|x|$ için, $|y| \le \frac12 |x|$ üzerinde $|x - y|^{1/2}$'nin yerine, $y$'ye göre $m$'inci dereceden Taylor polinomunu, en çok $C |x|^{-m - 1/2} |y|^{m+1}$ hatayla koyarız. Demek ki $F$, $|x|$'in her kuvvetinden daha hızlı azalır.

Kompakt destekli ve $[-1, 1]$ üzerinde $\chi = 1$ olan pürüzsüz bir $\chi$ ile $f = a \chi$ olsun. $|x| \le \frac12$ için $\Delta_j f$ ve $a * \psi_{2^{-j}}$ fonksiyonlarının farkı yalnızca $|y| \ge \frac12$ üzerinde bir integraldir ve bu, her $m$ için en çok $C_m 2^{-jm}$'dir. $|x| > \frac12$ için $f$ fonksiyonu $x$ yakınında pürüzsüzdür ve Taylor formülü $j \ge 0$ için $|\Delta_j f(x)| \le C_m 2^{-jm} (1 + |x|)^{-m}$ verir. Demek ki
$$ \lVert \Delta_j f \rVert_\infty = 2^{-j/2} \lVert F \rVert_\infty + O(2^{-jm}) , \qquad \lVert \Delta_j f \rVert_2 = 2^{-j} \lVert F \rVert_2 + O(2^{-jm}) . $$ {#eq:hlp-root-sizes}
Bizim $\psi$'miz için program $\lVert F \rVert_\infty = 0.1081$ bulur. @thm:hlp-holder gereğince $f$ ancak ve ancak $\gamma \le \frac12$ ise $C^{0,\gamma}$'dadır ve ancak ve ancak $s < 1$ ise $H^s$'dedir. $L^2$'de parça $2^{-j/2}$ çarpanıyla daha küçüktür, çünkü yalnızca uzunluğu yaklaşık $2^{-j}$ olan bir aralık üzerinde büyüktür.
:::

@fig:hlp-slopes içindeki, periyodu $1$ olan fonksiyonlar bir sivri uç için aynı eğimi, bir köşe ve bir sıçrama için başka iki eğimi gösteriyor.

::: figure fig:hlp-slopes {fig=n13-hlp-slopes width=0.8}
Periyodu $1$ olan $|\sin \pi x|^{1/2}$, $|\sin \pi x|$ ve $\operatorname{sgn} \sin 2\pi x$ fonksiyonları için $\log_2 \lVert \Delta_j f \rVert_\infty$ sayıları. $j = 2$'den başlayarak noktalar, eğimleri $-\frac12$, $-1$ ve $0$ olan doğruların yakınındadır.
:::

::: corollary cor:hlp-embeddings (İki gömme) {lean="none: new; Mathlib has no Sobolev spaces of real order with these embeddings"}
1. $\frac n2 < s < \frac n2 + 1$ ve $f \in H^s(\mathbb{R}^n)$ olsun. O zaman, sıfır ölçülü bir küme üzerinde bir değişiklikten sonra, $\gamma = s - \frac n2$ için $f \in C^{0,\gamma}$ ve $\lVert f \rVert_\infty + [f]_\gamma \le C \lVert f \rVert_{H^s}$'dir.
2. $0 < \gamma < 1$ ile $f \in C^{0,\gamma}$ bir yuvarın dışında $0$ olsun. O zaman $0 \le s < \gamma$ için $f \in H^s(\mathbb{R}^n)$'dir.
:::

::: proof
*Madde 1.* $p = 2$ ve $q = \infty$ ile @prop:hlp-bernstein ve @eq:hlp-sobolev-pieces gereğince $j \ge 0$ için $\lVert \Delta_j f \rVert_\infty \le C 2^{jn/2} \lVert \Delta_j f \rVert_2 \le C' 2^{-j\gamma} \lVert f \rVert_{H^s}$'dir. Aynı biçimde $\lVert \Delta_{<0} f \rVert_\infty \le C \lVert f \rVert_2$'dir. Bu sınırların toplamı sonludur, dolayısıyla $f \in L^\infty$'dur. Şimdi @thm:hlp-holder teoreminin 2. maddesini kullanın.

*Madde 2.* $\rho \ge 1$ ile $|x| \ge \rho$ için $f = 0$ olsun ve $j \ge 0$ olsun. $|x| \le 2\rho$ için $|\Delta_j f(x)| \le C 2^{-j\gamma}$'dır. $|x| > 2\rho$ ve $|y| < \rho$ için $|x - y| \ge \frac12 |x|$ ve $|\psi_{2^{-j}}(x - y)| \le C 2^{jn} (2^j |x|)^{-n-1}$'dir, dolayısıyla $|\Delta_j f(x)| \le C_f 2^{-j} |x|^{-n-1}$'dir. Buna göre $\lVert \Delta_j f \rVert_2 \le C_f 2^{-j\gamma}$'dır ve @eq:hlp-sobolev-pieces içindeki toplam $s < \gamma$ için yakınsar.
:::

::: check chk:hlp-norms
1. @eq:hlp-bernstein, $q = p = \infty$ ve $\beta = 1$ ile $f(x) = e^{2\pi i R x}$ için ne der?
2. Kompakt destekli, tek bir sıçraması olan ve başka tekil noktası olmayan bir fonksiyon hangi $s$ için $H^s(\mathbb{R})$'dedir?
3. Bu ispatla sonucun 2. maddesinde neden $s = \gamma$ alamayız?
:::
