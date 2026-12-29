---
title: Düzlemde Stirling formülü
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/05-eums-stirling.md
source_hash: "b4ccd3d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gama fonksiyonunun logaritması

Logaritma alırsak $n! = 1 \cdot 2 \cdots n$ çarpımı bir toplama dönüşür ve formülü $\ln x$'e uygulayabiliriz. Daha fazlasını istiyoruz: $(-\infty, 0]$ dışındaki her karmaşık $z$'de $\Gamma$'nın değerini, bir hata sınırıyla birlikte. Bunun için $\Gamma$'nın holomorf bir logaritması gerekir. Yarıklı düzlemdeki $z$ için şu olsun:
$$ \operatorname{Log} \Gamma(z) = -\gamma z - \operatorname{Log} z + \sum_{k=1}^{\infty} \Big( \frac zk - \operatorname{Log} \Big( 1 + \frac zk \Big) \Big) . $$ {#eq:eums-log-gamma}
$|w| \le \frac12$ için logaritmanın serisi (@prop:cps-log-series) $|w - \operatorname{Log}(1 + w)| \le |w|^2$ verir. Demek ki $|z| \le R$ ve $k \ge 2R$ için $k$ numaralı terim mutlak değerce en çok $R^2/k^2$'dir ve seri yerel düzgün yakınsar. Toplamı yarıklı düzlemde holomorftur (@thm:cif-weierstrass) ve $z > 0$ için gerçektir. @eq:gz-weierstrass gereğince üsteli $\Gamma(z)$'dir. Bu yüzden $z > 0$ için $\ln \Gamma(z)$'dir.

Bu fonksiyon, $\Gamma(z)$ sayısının esas logaritması değildir. $\operatorname{Log} \Gamma$'nın sanal kısmı süreklidir ve $(-\pi, \pi]$ aralığının dışına çıkar. @ex:eums-critical-line içinde sayılar vardır.

Formül sonlu toplamlar gerektirir. $\operatorname{Log}(1 + \frac zk) = \operatorname{Log}(z + k) - \ln k$ gereğince @eq:eums-log-gamma serisinin ilk $n$ teriminin toplamı, baştaki iki parçayla birlikte, şudur:
$$ -\gamma z - \operatorname{Log} z + z H_n + \ln n! - \sum_{k=1}^{n} \operatorname{Log}(z + k) . $$
$H_n - \gamma - \ln n \to 0$ olduğundan
$$ \operatorname{Log} \Gamma(z) = \lim_{n \to \infty} \Big( z \ln n + \ln n! - \sum_{k=0}^{n} \operatorname{Log}(z + k) \Big) . $$ {#eq:eums-log-gamma-limit}

## Formül ve hatası

::: theorem thm:eums-stirling (Yarıklı düzlemde Stirling formülü) {lean="none: Mathlib has Stirling's formula only for factorials"}
$z \in \mathbb{C} \setminus (-\infty, 0]$, $\theta = \operatorname{Arg} z \in (-\pi, \pi)$ ve $m \ge 1$ olsun. O zaman
$$ \operatorname{Log} \Gamma(z) = \Big( z - \frac12 \Big) \operatorname{Log} z - z + \frac12 \ln 2\pi + \sum_{j=1}^{m-1} \frac{B_{2j}}{2j (2j - 1) z^{2j-1}} + R_m(z) , $$ {#eq:eums-stirling}
burada
$$ R_m(z) = \frac{1}{2m} \int_0^\infty \frac{B_{2m} - \tilde B_{2m}(x)}{(z + x)^{2m}} \, dx , \qquad |R_m(z)| \le \frac{|B_{2m}|}{2m (2m - 1)} \cdot \frac{\sec^{2m}(\theta/2)}{|z|^{2m-1}} . $$ {#eq:eums-stirling-remainder}
Gerçek $z > 0$ için $R_m(z)$, 0 ile atlanan ilk terim $\frac{B_{2m}}{2m(2m-1) z^{2m-1}}$ arasındadır.
:::

::: proof
Planın üç adımı vardır. Euler-Maclaurin toplama formülünü @eq:eums-log-gamma-limit içindeki toplama uygular ve $n \to \infty$ alırız. Sonra gerçek $z$ için kalanı işareti yardımıyla sınırlarız. Son olarak $z$'deki kalanı $|z|$'deki kalanla karşılaştırırız.

*Adım 1: formül.* $x \ge 0$ için $f(x) = \operatorname{Log}(z + x)$ olsun. $z + x$ yolu yarıklı düzlemde kalır. $j \ge 1$ için $f^{(j)}(x) = (-1)^{j-1} (j - 1)! \, (z + x)^{-j}$'dir ve $w \operatorname{Log} w - w$, $\operatorname{Log} w$'nin bir ilkelidir. Demek ki $[0, n]$ üzerinde @eq:eums-even-form şunu verir:
$$ \sum_{k=0}^{n} \operatorname{Log}(z + k) = I + \frac{\operatorname{Log} z + \operatorname{Log}(z + n)}{2} + S + \frac{1}{2m} \int_0^n \frac{\tilde B_{2m}(x)}{(z + x)^{2m}} \, dx $$
burada
$$ I = (z + n) \operatorname{Log}(z + n) - n - z \operatorname{Log} z , \qquad S = \sum_{j=1}^{m} \frac{B_{2j}}{2j (2j - 1)} \Big( \frac{1}{(z + n)^{2j-1}} - \frac{1}{z^{2j-1}} \Big) . $$
Bunu $z \ln n + \ln n!$'den çıkarırız. @thm:stirling gereğince $\ln n! = (n + \frac12) \ln n - n + \frac12 \ln 2\pi + o(1)$'dir. $n$'li parçalar şunlardır:
$$ \Big( z + n + \frac12 \Big) \big( \ln n - \operatorname{Log}(z + n) \big) + \frac12 \ln 2\pi + o(1) . $$
$n > |z|$ için $\operatorname{Log}(z + n) - \ln n = \operatorname{Log}(1 + \frac zn) = \frac zn + O(n^{-2})$'dir. Demek ki bu parçalar $-z + \frac12 \ln 2\pi$'ye yakınsar. $2m \ge 2$ olduğundan $[0, \infty)$ üzerindeki integral mutlak yakınsar. Limitte
$$ \operatorname{Log} \Gamma(z) = \Big( z - \frac12 \Big) \operatorname{Log} z - z + \frac12 \ln 2\pi + \sum_{j=1}^{m} \frac{B_{2j}}{2j (2j - 1) z^{2j-1}} - \frac{1}{2m} \int_0^\infty \frac{\tilde B_{2m}(x)}{(z + x)^{2m}} \, dx . $$ {#eq:eums-stirling-exact}
$(z + x)^{-2m}$'nin $[0, \infty)$ üzerindeki integrali $\frac{1}{(2m - 1) z^{2m-1}}$'dir. Demek ki $j = m$ terimi $\frac{1}{2m} \int_0^\infty B_{2m} (z + x)^{-2m} dx$'tir ve son integralle birlikte $R_m(z)$'dir.

*Adım 2: gerçek $z = r > 0$.* $T_m = \frac{B_{2m}}{2m(2m-1) r^{2m-1}}$ olsun. @lem:eums-sign gereğince $B_{2m} - \tilde B_{2m}(x)$ payının işareti $(-1)^{m-1}$'dir veya pay 0'dır; $T_m$'nin işareti de aynıdır. Demek ki $R_m(r)$'nin işareti $T_m$'nin işaretidir, $R_{m+1}(r)$'nin işareti ise bunun tersidir. $R_m(r) = T_m + R_{m+1}(r)$'den $R_m(r)$'nin 0 ile $T_m$ arasında olduğunu görürüz.

*Adım 3: karmaşık $z$.* $r = |z|$ olsun. $x \ge 0$ için, $4 r x \le (r + x)^2$ olduğundan,
$$ |z + x|^2 = r^2 + 2 r x \cos \theta + x^2 = (r + x)^2 - 4 r x \sin^2 \frac\theta2 \ge (r + x)^2 \cos^2 \frac\theta2 , $$ {#eq:eums-sector-inequality}
Burada $\cos \frac\theta2 > 0$'dır. $R_m$'deki payın işareti sabittir, dolayısıyla
$$ |R_m(z)| \le \frac{\sec^{2m}(\theta/2)}{2m} \int_0^\infty \frac{|B_{2m} - \tilde B_{2m}(x)|}{(r + x)^{2m}} \, dx = \sec^{2m} \Big( \frac\theta2 \Big) \, |R_m(r)| \le \sec^{2m} \Big( \frac\theta2 \Big) \, |T_m| . $$
:::

$\sum_{j \ge 1} \frac{B_{2j}}{2j(2j-1) z^{2j-1}}$ serisine **Stirling serisi** (Stirling series) denir. Şöyle başlar:
$$ \frac{1}{12 z} - \frac{1}{360 z^3} + \frac{1}{1260 z^5} - \frac{1}{1680 z^7} + \cdots . $$ {#eq:eums-stirling-series}
$1 \le j \le n$ olan terimlere *ilk $n$ terim* deriz. Onlardan sonraki kalan $R_{n+1}(z)$'dir.

$\sec^{2m}(\theta/2)$ çarpanı pozitif eksende 1, sanal eksende $2^m$'dir. @fig:eums-sector onun negatif eksenin yakınında sınırsız büyüdüğünü gösterir. Başka türlü olamaz, çünkü $\Gamma$'nın kutupları oradadır. $0 < \delta < \pi$ ile $|\operatorname{Arg} z| \le \pi - \delta$ sektöründe çarpan en çok $\sin^{-2m}(\delta/2)$'dir, dolayısıyla yalnızca $m$ ve $\delta$'ya bağlı bir sabitle $R_m(z) = O(|z|^{1-2m})$'dir.

::: figure fig:eums-sector {fig=n23-eums-sector width=0.8}
$m = 1$ (düz çizgi), $m = 2$ (kesikli) ve $m = 4$ (noktalı) için Stirling formülünün hata sınırındaki $\sec^{2m}(\theta/2)$ çarpanı. $\theta = \operatorname{Arg} z$ açısı $0$'dan $0.9 \pi$'ye gider ve düşey ölçek logaritmiktir. $\theta = \frac\pi2$'de değerler 2, 4 ve 16'dır.
:::

::: example ex:eums-critical-line (Kritik doğru üzerinde gama fonksiyonunun büyüklüğü)
$z = \frac12 + 20i$ olsun. O zaman $|z| = 20.00625$ ve $\theta = 1.5458015$'tir, dolayısıyla $\sec^2(\theta/2) = 1.9512$'dir. Tabloda $m = 1, 2, 3$ için serinin $m - 1$ terimi vardır.

| Terim sayısı | $\operatorname{Log} \Gamma(z)$'nin yaklaşık değeri | Mutlak hata | Sınır |
| --- | --- | --- | --- |
| 0 | $-30.4970921303 + 39.9208935188 \, i$ | $4.2 \cdot 10^{-3}$ | $8.1 \cdot 10^{-3}$ |
| 1 | $-30.4969880287 + 39.9167294546 \, i$ | $3.5 \cdot 10^{-7}$ | $1.3 \cdot 10^{-6}$ |
| 2 | $-30.4969880027 + 39.9167291087 \, i$ | $2.5 \cdot 10^{-10}$ | $1.8 \cdot 10^{-9}$ |

Demek ki $\ln |\Gamma(\frac12 + 20i)| = -30.496988$ ve $|\Gamma(\frac12 + 20i)| = 5.69 \cdot 10^{-14}$'tür. $39.9167$ sanal kısmı, $\Gamma$'nın sürekli bir argümanının değeridir. $\Gamma(z)$ sayısının esas logaritmasının sanal kısmı $39.9167 - 12 \pi = 2.2176$'dır.
:::

## Binet fonksiyonu

Serinin hiçbir terimi olmadan kalanın bir adı vardır. Ona **Binet fonksiyonu** (Binet's function) denir:
$$ \mu(z) = R_1(z) = \operatorname{Log} \Gamma(z) - \Big( z - \frac12 \Big) \operatorname{Log} z + z - \frac12 \ln 2\pi , \qquad z \in \mathbb{C} \setminus (-\infty, 0] . $$ {#eq:eums-binet-definition}
Bu fonksiyon holomorftur ve $|\mu(z)| \le \frac{\sec^2(\theta/2)}{12 |z|}$'dir. Sağ yarı düzlemde bir Laplace dönüşümüdür.

::: proposition prop:eums-binet (Binet'nin birinci formülü) {lean="none: Mathlib has Stirling's formula only for factorials"}
$\operatorname{Re} z > 0$ için
$$ \mu(z) = \int_0^\infty \Big( \frac{1}{e^t - 1} - \frac1t + \frac12 \Big) \frac{e^{-zt}}{t} \, dt . $$ {#eq:eums-binet}
:::

::: proof
$m = 1$ ile @eq:eums-stirling-remainder gereğince $\mu(z) = \frac12 \int_0^\infty (B_2 - \tilde B_2(x)) (z + x)^{-2} \, dx$'tir. $(z + x)^{-2} = \int_0^\infty t \, e^{-(z + x) t} \, dt$ yazarız. $B_2 - B_2(u) = u - u^2$ olduğundan $B_2 - \tilde B_2$ fonksiyonunun değerleri $[0, \frac14]$ içindedir. Demek ki mutlak değerin çift katlı integrali en çok $\frac14 \int_0^\infty (\operatorname{Re} z + x)^{-2} \, dx < \infty$'dur. @thm:fub-fubini gereğince
$$ \mu(z) = \frac12 \int_0^\infty t \, e^{-zt} \, G(t) \, dt , \qquad G(t) = \int_0^\infty (B_2 - \tilde B_2(x)) \, e^{-xt} \, dx . $$
$G$'nin integrandı, periyodik bir fonksiyon çarpı bir üsteldir. $[k, k + 1]$ aralıkları bir geometrik seri verir, dolayısıyla
$$ G(t) = \frac{1}{1 - e^{-t}} \int_0^1 (u - u^2) \, e^{-ut} \, du = \frac{t (1 + e^{-t}) - 2 (1 - e^{-t})}{t^3 (1 - e^{-t})} = \frac{1}{t^2} \Big( 1 + \frac{2}{e^t - 1} \Big) - \frac{2}{t^3} . $$
$\frac t2 G(t)$ çarpanı, $\frac1t$ çarpı @eq:eums-binet içindeki parantezdir.
:::

Parantez bölü $t$, 0'daki değeri $\frac{B_2}{2} = \frac1{12}$ olmak üzere $[0, \infty)$ üzerinde süreklidir. 0'daki kuvvet serisinde $t^{2j-2}$'nin katsayıları $\frac{B_{2j}}{(2j)!}$'dir. Bu seriyi $e^{-zt}$ ile çarpıp terim terim integral alırsak yeniden Stirling serisini elde ederiz. Ama kuvvet serisi yalnızca $|t| < 2\pi$ için yakınsar, integral ise sonsuza gider. Sonraki kısmın gösterdiği gibi, Stirling serisinin ıraksamasının nedeni budur.

## Oranlar ve düşey doğrular

::: corollary cor:eums-ratio (Gama fonksiyonlarının oranları) {lean="none: Mathlib has Stirling's formula only for factorials"}
$a, b \in \mathbb{C}$ ve $0 < \delta < \pi$ olsun. Yalnızca $a$, $b$ ve $\delta$'ya bağlı öyle $r_0$ ve $K$ sayıları vardır ki $|z| \ge r_0$ ve $|\operatorname{Arg} z| \le \pi - \delta$ için
$$ \frac{\Gamma(z + a)}{\Gamma(z + b)} = z^{a-b} \Big( 1 + \frac{(a - b)(a + b - 1)}{2z} + \rho(z) \Big) , \qquad |\rho(z)| \le \frac{K}{|z|^2} . $$ {#eq:eums-ratio}
:::

::: proof
Önce $\operatorname{Log} \Gamma(z + a)$'yı açarız. Bu ispatta $O$'ların bütün sabitleri yalnızca $a$, $b$ ve $\delta$'ya bağlıdır.

*$z + a$'nın logaritması.* $|z| \ge 2 |a|$ ve $|z| \sin \frac\delta2 \ge |a|$ olsun. O zaman $|\operatorname{Arg}(1 + \frac az)| \le \frac\delta2$'dir, çünkü $1 + \frac az$, merkezi 1 ve yarıçapı $\sin \frac\delta2$ olan disktedir. Demek ki $\operatorname{Arg} z + \operatorname{Arg}(1 + \frac az)$, $(-\pi, \pi)$ içindedir. Bu yüzden $\operatorname{Arg}(z + a)$'dır ve $\operatorname{Log}(z + a) = \operatorname{Log} z + \operatorname{Log}(1 + \frac az)$'dir. Ayrıca $|\operatorname{Arg}(z + a)| \le \pi - \frac\delta2$ ve $|z + a| \ge \frac12 |z|$'dir.

*Açılım.* @thm:eums-stirling teoremini $z + a$'da $m = 2$ ile kullanırız. Orada $R_2(z + a) = O(|z|^{-3})$ ve $\frac{1}{12(z + a)} = \frac{1}{12z} + O(|z|^{-2})$'dir. @prop:cps-log-series gereğince $\operatorname{Log}(1 + \frac az) = \frac az - \frac{a^2}{2z^2} + O(|z|^{-3})$'tür, dolayısıyla
$$ \Big( z + a - \frac12 \Big) \operatorname{Log} \Big( 1 + \frac az \Big) = a + \frac{a^2 - a}{2z} + O(|z|^{-2}) . $$
Parçaları toplarız. $B_2(a) = a^2 - a + \frac16$ ile sonuç şudur:
$$ \operatorname{Log} \Gamma(z + a) = \Big( z + a - \frac12 \Big) \operatorname{Log} z - z + \frac12 \ln 2\pi + \frac{B_2(a)}{2z} + O(|z|^{-2}) . $$ {#eq:eums-shifted-stirling}

*Oran.* Aynı eşitliği $b$ için yazıp çıkarırız. $B_2(a) - B_2(b) = (a - b)(a + b - 1)$ olduğundan
$$ \operatorname{Log} \Gamma(z + a) - \operatorname{Log} \Gamma(z + b) = (a - b) \operatorname{Log} z + \frac{(a - b)(a + b - 1)}{2z} + O(|z|^{-2}) . $$
Sınırlı $w$ için $e^w = 1 + w + O(|w|^2)$ olduğundan bunun üsteli @eq:eums-ratio eşitliğidir.
:::

Örneğin $x \to \infty$ iken $\frac{\Gamma(x + \frac12)}{\Gamma(x)} = \sqrt x \, (1 - \frac{1}{8x} + O(x^{-2}))$'dir. Bir faktöriyel her kuvvetten daha hızlı büyür, ama argümanlarının farkı sabit olan iki gama fonksiyonunun oranı bir kuvvet gibi davranır.

::: corollary cor:eums-vertical (Düşey doğrular üzerindeki büyüklük) {lean="none: Mathlib has Stirling's formula only for factorials"}
$\sigma_1 \le \sigma_2$ gerçek olsun. Yalnızca $\sigma_1$ ve $\sigma_2$'ye bağlı öyle bir $K$ sabiti vardır ki $\sigma_1 \le \sigma \le \sigma_2$ ve $|t| \ge 1$ olan gerçek $t$ için
$$ |\Gamma(\sigma + it)| = \sqrt{2\pi} \, |t|^{\sigma - 1/2} \, e^{-\pi |t|/2} \, (1 + \rho) , \qquad |\rho| \le \frac{K}{|t|} . $$ {#eq:eums-vertical}
:::

::: proof
$\Gamma(\bar z) = \overline{\Gamma(z)}$ olduğundan $t \ge 1$ almak yeter. $z = \sigma + it$ ve $\theta = \operatorname{Arg} z = \frac\pi2 - \arctan \frac\sigma t$ olsun. $t \ge 1$ için bu açı, yalnızca $\sigma_1$'e bağlı bir $\delta > 0$ ile, en çok $\pi - \delta$'dır. Demek ki $m = 1$ ile @thm:eums-stirling şunu verir:
$$ \ln |\Gamma(z)| = \Big( \sigma - \frac12 \Big) \ln |z| - t \theta - \sigma + \frac12 \ln 2\pi + O \Big( \frac1t \Big) , $$
çünkü $(z - \frac12) \operatorname{Log} z$'nin gerçek kısmı $(\sigma - \frac12) \ln |z| - t \theta$'dır. Bütün sabitler yalnızca $\sigma_1$ ve $\sigma_2$'ye bağlıdır. Burada $\ln |z| = \ln t + \frac12 \ln(1 + \sigma^2/t^2) = \ln t + O(t^{-2})$'dir. $|\arctan u - u| \le \frac13 |u|^3$'ten $t \theta = \frac{\pi t}{2} - \sigma + O(t^{-2})$ elde ederiz. Demek ki
$$ \ln |\Gamma(\sigma + it)| = \Big( \sigma - \frac12 \Big) \ln t - \frac{\pi t}{2} + \frac12 \ln 2\pi + O \Big( \frac1t \Big) , $$
ve $t \ge 1$ için bir $O(1/t)$ teriminin üsteli $1 + O(1/t)$'dir.
:::

Demek ki $\Gamma$ her düşey doğru üzerinde üstel olarak azalır ve argümanın gerçek kısmı yalnızca $|t|$'nin kuvvetini değiştirir. Düşey doğrular boyunca alınan birçok integral bu yüzden yakınsar. $\sigma = \frac12$ ve $t = 20$ için formülün ana parçası $\sqrt{2\pi} \, e^{-10\pi}$'dir ve logaritması $-30.496988$'dir. @ex:eums-critical-line ile bütün bu basamaklarda uyuşma kritik doğruya özgüdür: orada yansıma formülü (@thm:gz-reflection) gereğince $|\Gamma(\frac12 + it)|^2 = \frac{\pi}{\cosh \pi t}$'dir, dolayısıyla $\rho$ yaklaşık $-\frac12 e^{-2\pi t}$'dir.

::: remark rem:eums-digamma (Türev)
$\operatorname{Log} \Gamma$'nın türevi, @sec:gmfn-digamma kısmındaki $\psi = \Gamma'/\Gamma$ digama fonksiyonudur. Merkezi $z$ ve yarıçapı $|z|$ ile orantılı bir disk üzerinde Cauchy formülü gereğince, biraz daha küçük bir sektörde $R_m$'nin türevi $O(|z|^{-2m})$'dir. Demek ki @eq:eums-stirling eşitliğinin terim terim türevini alabiliriz: $\psi(z) = \operatorname{Log} z - \frac{1}{2z} - \sum_{j=1}^{m-1} \frac{B_{2j}}{2j z^{2j}} + O(|z|^{-2m})$. $\psi(n) = H_{n-1} - \gamma$ olduğundan $z = n$'de bu, @eq:eums-gamma eşitliğidir.
:::

::: check chk:eums-stirling
1. $z = 10i$'de $m = 2$ ile @eq:eums-stirling eşitliğinin hata sınırı ne kadar büyüktür?
2. $n \to \infty$ iken $\sqrt n \, \binom{2n}{n} 4^{-n}$'nin limitini @cor:eums-ratio ile bulun.
3. Büyük $t$ için $\Gamma(2 + it)$ ve $\Gamma(-1 + it)$ fonksiyonlarından hangisi mutlak değerce daha büyüktür ve yaklaşık kaç katıdır?
:::
