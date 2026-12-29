---
title: Modifiye Bessel fonksiyonları
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/06-bsfn-modified.md
source_hash: "f71f827a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dalgalar içeren bir problemde radyal denklem $u'' + \frac1r u' + \big( 1 - \frac{\nu^2}{r^2} \big) u = 0$'dır. Bir çubuktan sızan ısı ya da tuzlu suda bir elektrik alanı için 1'in işareti ötekidir. Çözümler artık salınmaz: büyür ya da azalırlar. Bunlar sanal argümanlı Bessel fonksiyonlarıdır, ama onlar için gerçek fonksiyonların olması iyidir.

## Tanım

::: definition def:bsfn-modified (Modifiye Bessel fonksiyonları) {lean="none: Mathlib has no modified Bessel function"}
$\nu \in \mathbb{C}$ olsun ve $z$ yarıklı düzlemde olsun. Birinci türden **modifiye Bessel fonksiyonu** (modified Bessel function) şudur:
$$ I_\nu(z) = \sum_{m=0}^{\infty} \frac{1}{m! \, \Gamma(\nu + m + 1)} \Big( \frac z2 \Big)^{\nu + 2m} . $$ {#eq:bsfn-i-series}
İkinci türden olanı, $\nu$ tam sayı değilse,
$$ K_\nu(z) = \frac\pi2 \, \frac{I_{-\nu}(z) - I_\nu(z)}{\sin \nu\pi} $$ {#eq:bsfn-k-definition}
ve bir $n$ tam sayısı için $K_n(z) = \lim_{\nu \to n} K_\nu(z)$'dir.
:::

Demek ki $I_\nu(z) = \big( \frac z2 \big)^\nu G_\nu(-z^2)$'dir ve @sec:bsfn-second-solution kısmında yaptığımız her şey, $z^2$ yerine $-z^2$ ile de geçerlidir. @eq:bsfn-k-definition ifadesinin payı $\nu$'ye göre tam fonksiyondur ve $I_{-n} = I_n$ olduğundan tam sayılarda 0'dır. Demek ki limitler vardır, $K_\nu(z)$, $\nu$'ye göre tam fonksiyondur ve $K_{-\nu} = K_\nu$'dür. İki fonksiyon da *modifiye Bessel denklemini* çözer:
$$ z^2 w'' + z w' - (z^2 + \nu^2) w = 0 . $$ {#eq:bsfn-modified-equation}
$I_\nu$ ve $I_{-\nu}$'nün Wronskiyeni, @prop:bsfn-wronskian içindeki gibi ilk terimlerden gelir ve yine $-\frac{2 \sin \nu\pi}{\pi z}$'dir. Demek ki
$$ W(I_\nu, K_\nu)(z) = - \frac1z , $$ {#eq:bsfn-modified-wronskian}
ve iki fonksiyon bütün çözümleri verir. İndirgeme bağıntıları şunlardır:
$$ I_{\nu-1} - I_{\nu+1} = \frac{2\nu}{z} I_\nu , \qquad I_{\nu-1} + I_{\nu+1} = 2 I_\nu' , $$
$$ K_{\nu-1} - K_{\nu+1} = - \frac{2\nu}{z} K_\nu , \qquad K_{\nu-1} + K_{\nu+1} = - 2 K_\nu' . $$ {#eq:bsfn-modified-recurrence}
Birinci satır seriden çıkar. $\sin (\nu \pm 1)\pi = -\sin \nu\pi$ olduğundan ikincisi @eq:bsfn-k-definition ifadesinden çıkar. @fig:bsfn-modified, 0 ve 1 mertebeleri için fonksiyonları gösteriyor.

::: figure fig:bsfn-modified {fig=n23-bsfn-modified width=0.8}
$0 < x < 4$ üzerinde, 4 yüksekliğinde kesilmiş olarak, $I_0$, $I_1$ (sürekli çizgi) ve $K_0$, $K_1$ (kesikli) fonksiyonları. İlk ikisi $e^x/\sqrt{2\pi x}$ gibi büyür. Öteki ikisi $\infty$'dan 0'a $\sqrt{\pi/(2x)} \, e^{-x}$ gibi azalır.
:::

@sec:bsfn-hankel kısmının sonuçlarını kullanmak için $J_\nu$ ve $H_\nu^{(1)}$ ile olan bağıntı gerekir. $\operatorname{Arg} z + \frac\pi2$ sayısı $\pi$'den küçükse $iz$ çarpımının argümanı budur. Demek ki $-\pi < \operatorname{Arg} z < \frac\pi2$ için $(iz/2)^{\pm\nu} = e^{\pm i\nu\pi/2} (z/2)^{\pm\nu}$'dür ve @eq:bsfn-hankel-quotient gereğince
$$ I_\nu(z) = e^{-i\nu\pi/2} J_\nu(iz) , \qquad K_\nu(z) = \frac{\pi i}{2} \, e^{i\nu\pi/2} H_\nu^{(1)}(iz) \qquad \big( {-\pi} < \operatorname{Arg} z < \tfrac\pi2 \big) . $$ {#eq:bsfn-modified-turn}
Öteki $z$'ler için $\overline{K_\nu(z)} = K_{\bar\nu}(\bar z)$ eşitliğini ve $I_\nu$ için aynısını kullanın.

## Macdonald integrali

::: theorem thm:bsfn-macdonald-integral (Macdonald integrali) {lean="none: Mathlib has no modified Bessel function"}
$\operatorname{Re} z > 0$ ve $\nu \in \mathbb{C}$ olsun. O zaman
$$ K_\nu(z) = \int_0^\infty e^{-z \cosh t} \cosh \nu t \, dt . $$ {#eq:bsfn-macdonald}
:::

::: proof
$\nu$ tam sayı olmasın ve $z = x > 0$ olsun. @thm:bsfn-schlafli-integral ispatının 1. adımında $z^2$ yerine $-x^2$ yazabiliriz. $t = \frac x2 s$ ile bu şunu verir:
$$ I_\nu(x) = \frac{1}{2\pi i} \int_H e^{\frac x2 (s + \frac1s)} \, s^{-\nu-1} \, ds . $$
Birim çember üzerinde $s + \frac1s = 2 \cos \theta$, kesimin iki yanında $s = e^{t \pm i\pi}$ ve $s + \frac1s = -2 \cosh t$'dir. Demek ki oradaki 2. adımdaki gibi
$$ I_\nu(x) = \frac1\pi \int_0^\pi e^{x \cos \theta} \cos \nu\theta \, d\theta - \frac{\sin \nu\pi}{\pi} \int_0^\infty e^{-x \cosh t - \nu t} \, dt . $$ {#eq:bsfn-i-integral}
$I_{-\nu} - I_\nu$'de birinci integraller birbirini götürür ve öteki ikisinin toplamı şunu verir:
$$ I_{-\nu}(x) - I_\nu(x) = \frac{\sin \nu\pi}{\pi} \int_0^\infty e^{-x \cosh t} \big( e^{\nu t} + e^{-\nu t} \big) \, dt . $$
Bu, $z = x$ için @eq:bsfn-macdonald formülüdür. İki taraf da $\nu$'ye göre tam fonksiyondur, sağ taraf @lem:gmfn-parameter gereğince, dolayısıyla formül tam sayılar için de geçerlidir. $\operatorname{Re} z \ge \varepsilon$ için integrandın modülü en çok $e^{-\varepsilon \cosh t + |\nu| t}$ olduğundan iki taraf da $\operatorname{Re} z > 0$ için holomorftur. Demek ki orada uyuşurlar (@thm:cif-identity).
:::

İntegral, serinin gizlediğini hemen gösterir: gerçek $\nu$ ve $x > 0$ için $K_\nu(x)$ fonksiyonu pozitiftir ve azalır, $|\nu|$ ile ise artar. $K_\nu(x) = \frac12 \int_{-\infty}^\infty e^{-x \cosh t - \nu t} \, dt$ içinde $s = \frac x2 e^t$ değişken değiştirmesi, olasılıkta ve sayı teorisinde sık sık ortaya çıkan ikinci bir biçim verir:
$$ K_\nu(x) = \frac12 \Big( \frac x2 \Big)^\nu \int_0^\infty e^{-s - x^2/(4s)} \, s^{-\nu-1} \, ds . $$ {#eq:bsfn-k-second}

## Büyük argümanlar

::: corollary cor:bsfn-modified-expansion ($K_\nu$ ve $I_\nu$'nün açılımları) {lean="none: Mathlib has no modified Bessel function"}
$\nu \in \mathbb{C}$, $\ell \ge 1$ ve $0 < \delta < \pi$ olsun ve $a_k(\nu)$, @eq:bsfn-ak içindeki sayılar olsun.

1. $|z| \ge 1$ ve $|\operatorname{Arg} z| \le \pi - \delta$ için
$$ K_\nu(z) = \sqrt{\frac{\pi}{2z}} \, e^{-z} \bigg( \sum_{k=0}^{\ell-1} \frac{a_k(\nu)}{z^k} + O \big( |z|^{-\ell} \big) \bigg) . $$ {#eq:bsfn-k-expansion}
2. $x \ge 1$ için
$$ I_\nu(x) = \frac{e^x}{\sqrt{2\pi x}} \bigg( \sum_{k=0}^{\ell-1} \frac{(-1)^k a_k(\nu)}{x^k} + O \big( x^{-\ell} \big) \bigg) . $$ {#eq:bsfn-i-expansion}

Sabitler yalnızca $\nu$'ye, $\ell$'ye ve 1. maddede $\delta$'ya bağlıdır.
:::

::: proof
*Madde 1.* $-\pi + \delta \le \operatorname{Arg} z \le 0$ olsun. O zaman $-\frac\pi2 < \operatorname{Arg}(iz) \le \frac\pi2$'dir. $iz$'yi @eq:bsfn-hankel-expansion içine koyar ve @eq:bsfn-modified-turn eşitliklerini kullanırız. Çarpanlar şunlardır:
$$ \frac{\pi i}{2} \, e^{i\nu\pi/2} \sqrt{\frac{2}{\pi z}} \, e^{-i\pi/4} \; e^{-z - i\nu\pi/2 - i\pi/4} = \sqrt{\frac{\pi}{2z}} \, e^{-z} , \qquad \frac{i^k a_k(\nu)}{(iz)^k} = \frac{a_k(\nu)}{z^k} . $$
$\operatorname{Arg} z > 0$ için karmaşık eşlenik alın.

*Madde 2.* @eq:bsfn-modified-turn ve $J_\nu = \frac12 ( H_\nu^{(1)} + H_\nu^{(2)} )$ gereğince
$$ I_\nu(x) = \tfrac12 e^{-i\nu\pi/2} H_\nu^{(2)}(ix) - \frac i\pi \, e^{-i\nu\pi} K_\nu(x) . $$ {#eq:bsfn-i-two-parts}
Birinci parça için $H_\nu^{(2)}$'nin açılımını, sektörünün içinde olan $\operatorname{Arg}(ix) = \frac\pi2$'de kullanırız. Aynı hesap $e^x/\sqrt{2\pi x}$'i ve $\frac{(-i)^k a_k(\nu)}{(ix)^k} = \frac{(-1)^k a_k(\nu)}{x^k}$ terimlerini verir. İkinci parça 1. madde gereğince $O(e^{-x})$'tir. $e^x/\sqrt{2\pi x}$'e göre bu, $O(\sqrt{x} \, e^{-2x})$'tir ve $\frac1x$'in her kuvvetinden küçüktür.
:::

@eq:bsfn-i-two-parts içindeki ikinci parça $x > 0$ için görünmezdir. Ama $x$, $\operatorname{Arg} z \to \pm \frac\pi2$ olan $z$'ye dönerse iki parçanın büyüklüğü aynı olur ve orada $I_\nu$, $J_\nu$ gibi salınır. Demek ki @eq:bsfn-i-expansion, $|\operatorname{Arg} z| \le \frac\pi2 - \delta$ için geçerlidir, daha büyük bir sektörde değil. Bu, @sec:asxp-stokes kısmındaki Stokes olayıdır.

::: remark rem:bsfn-k-bound ($K_\nu$ için bir sınır)
$\operatorname{Re} \nu > -\frac12$ ve $x > 0$ için $ix$'te @eq:bsfn-hankel-integral şudur:
$$ K_\nu(x) = \sqrt{\frac{\pi}{2x}} \, \frac{e^{-x}}{\Gamma(\nu + \frac12)} \int_0^\infty e^{-u} u^{\nu - 1/2} \Big( 1 + \frac{u}{2x} \Big)^{\nu - 1/2} du . $$
Şimdi @prop:bsfn-hankel-bound ispatı kelimesi kelimesine uygulanır. Gerçek $\nu$ ve $\ell \ge \max(1, |\nu| - \frac12)$ için, @eq:bsfn-k-expansion içindeki parantezin $x$'teki hatası en çok $|a_\ell(\nu)| x^{-\ell}$'dir. Örneğin $K_0(2) = 0.113894$'tür. Birinci terim $0.119938$'dir ve iki terim $0.112442$ verir. O zaman parantezin hatası $0.0121$'dir ve sınır $\frac{9}{512} = 0.0176$'dır.
:::

## Airy fonksiyonu

$y'' = xy$ denkleminin büyüyen bir katsayısı vardır ve $\zeta = \frac23 x^{3/2}$ değişken değiştirmesi onu $\frac13$ mertebesinden bir modifiye Bessel denklemi yapar.

::: proposition prop:bsfn-airy (Airy fonksiyonu ve $K_{1/3}$) {lean="none: Mathlib has neither the Airy function nor the modified Bessel function"}
$x > 0$ ve $\zeta = \frac23 x^{3/2}$ için
$$ \mathrm{Ai}(x) = \frac1\pi \sqrt{\frac x3} \; K_{1/3}(\zeta) . $$ {#eq:bsfn-airy}
:::

::: proof
N4'ün $\mathrm{Ai} = c_1 y_1 - c_2 y_2$ tanımını (@eq:frob-ai-bi) kullanırız. Burada $c_1 = \frac{3^{-2/3}}{\Gamma(2/3)}$ ve $c_2 = \frac{3^{-1/3}}{\Gamma(1/3)}$'tür; $y_1 = 1 + \frac{x^3}{6} + \cdots$ ve $y_2 = x + \frac{x^4}{12} + \cdots$ ise @eq:frob-airy-series içindeki iki seridir. Her birinde $x^{k+3}$'ün katsayısı, $x^k$'nin katsayısı bölü $(k + 2)(k + 3)$'tür. $k = 3m$ için bölen $9 (m + 1)(m + \frac23)$, $k = 3m + 1$ için $9 (m + 1)(m + \frac43)$'tür. Şimdi $\frac\zeta2 = \frac13 x^{3/2}$, dolayısıyla $\big( \frac\zeta2 \big)^2 = \frac{x^3}{9}$'dur ve
$$ \begin{aligned} \sqrt{x} \; I_{-1/3}(\zeta) &= \frac{3^{1/3}}{\Gamma(\frac23)} \sum_{m=0}^{\infty} \frac{x^{3m}}{9^m \, m! \, (\frac23)_m} = 3 c_1 y_1(x) , \\ \sqrt{x} \; I_{1/3}(\zeta) &= \frac{3^{-1/3}}{\Gamma(\frac43)} \sum_{m=0}^{\infty} \frac{x^{3m+1}}{9^m \, m! \, (\frac43)_m} = 3 c_2 y_2(x) . \end{aligned} $$
Son adımda $\Gamma(\frac43) = \frac13 \Gamma(\frac13)$'tür. $\sin \frac\pi3 = \frac{\sqrt3}{2}$ olduğundan $K_{1/3} = \frac{\pi}{\sqrt3} (I_{-1/3} - I_{1/3})$'tür. Demek ki @eq:bsfn-airy formülünün sağ tarafı $\frac{\sqrt x}{3} (I_{-1/3} - I_{1/3})(\zeta) = c_1 y_1 - c_2 y_2$'dir.
:::

@eq:bsfn-k-expansion ve $a_1(\frac13) = -\frac{5}{72}$ ile bu, $\mathrm{Ai}(x) = \frac{e^{-\zeta}}{2 \sqrt\pi \, x^{1/4}} \big( 1 - \frac{5}{72 \zeta} + O(\zeta^{-2}) \big)$ verir. @sec:sdpt-examples kısmında eyer noktaları birinci terimi verdi.

::: check chk:bsfn-modified
1. $I_{1/2}(z)$'yi kapalı biçimde yazın.
2. $\nu > -1$ için $z^{-\nu} I_\nu(z)$'nin bütün sıfırlarının sanal eksen üzerinde olduğunu gösterin.
3. Gerçek $\nu$ ile @eq:bsfn-modified-equation denkleminin bir çözümü $[1, \infty)$ üzerinde sınırlıdır. Bunlar hangi çözümlerdir?
:::
