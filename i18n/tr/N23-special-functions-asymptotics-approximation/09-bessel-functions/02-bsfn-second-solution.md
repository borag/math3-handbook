---
title: İkinci çözüm
source: content/N23-special-functions-asymptotics-approximation/09-bessel-functions/02-bsfn-second-solution.md
source_hash: "1ef79e7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karmaşık mertebe ve karmaşık argüman

N4, $J_\nu(x)$'i gerçek $\nu$ ve $x > 0$ için tanımlar. Bu bölümün integralleri için karmaşık $\nu$ ve karmaşık $z$ gerekir. Şöyle olsun:
$$ G_\nu(w) = \sum_{m=0}^{\infty} \frac{(-1)^m}{m! \, \Gamma(\nu + m + 1)} \Big( \frac w4 \Big)^m , \qquad J_\nu(z) = \Big( \frac z2 \Big)^\nu G_\nu(z^2) , $$ {#eq:bsfn-series}
burada $1/\Gamma$, sıfırları $0, -1, -2, \dots$ olan tam fonksiyondur ve $z$ yarıklı düzlemdedir. Kuvvet $(z/2)^\nu = e^{\nu \operatorname{Log}(z/2)}$'dir. Gerçek $\nu$ ve $z > 0$ için bu, @def:frob-bessel tanımındaki fonksiyondur.

*Seri hızlı yakınsar.* $|\nu| \le R$ olsun. $j \ge 2R$ için $|\nu + j| \ge j - R \ge \frac j2$'dir. Sabit bir $N \ge 2R$ için $\Gamma(\nu + m + 1) = (\nu + m)(\nu + m - 1) \cdots \Gamma(\nu + N + 1)$ ile, yalnızca $R$'ye bağlı olan ve şunu sağlayan bir $C$ sabiti elde ederiz:
$$ \Big| \frac{1}{\Gamma(\nu + m + 1)} \Big| \le C \, \frac{2^m}{m!} \qquad (|\nu| \le R , \; m \ge 0) . $$ {#eq:bsfn-gamma-bound}
Demek ki $G_\nu(w)$'nin terimlerinin modülü en çok $C (|w|/2)^m/(m!)^2$'dir. Seri $|\nu| \le R$ ve $|w| \le R$ için düzgün yakınsar. @cor:cif-series gereğince $G_\nu(w)$, sabit $\nu$ için $w$'nin bir tam fonksiyonu ve sabit $w$ için $\nu$'nün bir tam fonksiyonudur. $(\nu, w)$ çiftine göre de süreklidir.

*N4'ün formülleri karmaşık $\nu$ ve $z$ için geçerlidir.* Şu formüllerden birini alın:
$$ \big( z^\nu J_\nu \big)' = z^\nu J_{\nu - 1} , \qquad \big( z^{-\nu} J_\nu \big)' = - z^{-\nu} J_{\nu + 1} , $$ {#eq:bsfn-derivative}
$$ J_{\nu - 1} + J_{\nu + 1} = \frac{2\nu}{z} J_\nu , \qquad J_{\nu - 1} - J_{\nu + 1} = 2 J_\nu' , $$ {#eq:bsfn-three-term}
$$ z^2 J_\nu'' + z J_\nu' + (z^2 - \nu^2) J_\nu = 0 . $$ {#eq:bsfn-equation}
N4 onu gerçek $\nu$ ve $z = x > 0$ için ispatlar (@prop:frob-bessel-recurrence, @thm:frob-bessel-series). Sabit $x$ için iki taraf da $\nu$'nün tam fonksiyonudur: $z$'ye göre türev terim terim alınabilir ve yeni seri aynı biçimde yakınsar. [[identity-theorem]] (@thm:cif-identity) gereğince formül bütün karmaşık $\nu$'ler için geçerlidir. Şimdi sabit $\nu$ için iki taraf da yarıklı düzlemde $z$'ye göre holomorftur ve $z > 0$ için eşittir, dolayısıyla yarıklı düzlemde eşittirler.

Bir $n$ tam sayısı için $J_n(z) = (z/2)^n G_n(z^2)$ tam fonksiyondur. $n$ çift sayı ise çift fonksiyondur, $n$ tek sayı ise tek fonksiyondur. $J_{-n}$'nin serisinin ilk $n$ terimi 0'dır ve N4'teki gibi
$$ J_{-n} = (-1)^n J_n , \qquad J_n(-z) = (-1)^n J_n(z) \qquad (n \in \mathbb{Z}) . $$ {#eq:bsfn-minus-n}

## Wronskiyen

İki fonksiyon için $W(f, g) = f g' - f' g$ olsun. $f$ ve $g$'nin, aynı $\nu^2$ ile @eq:bsfn-equation denklemini çözdüğünü varsayalım. $g$'nin denklemini $f$ ile, $f$'nin denklemini $g$ ile çarpar ve çıkarırız. Sonuç $z^2 (f g'' - f'' g) + z (f g' - f' g) = 0$'dır ve bu, $(z \, W(f, g))' = 0$ demektir. Yarıklı düzlem bağlantılıdır, dolayısıyla
$$ W(f, g) = \frac cz \qquad \text{bir sabit: } c . $$ {#eq:bsfn-abel}
$c \ne 0$ ise $f$ ve $g$ bütün çözümleri verir. Üçüncü bir $w$ çözümü için
$$ w \, W(f, g) = W(w, g) \, f + W(f, w) \, g $$
özdeşliği bütün fonksiyonlar için geçerlidir ve üç Wronskiyenden her biri bir sabit bölü $z$'dir. Demek ki $\alpha$ ve $\beta$ sabitleriyle $w = \alpha f + \beta g$'dir.

::: proposition prop:bsfn-wronskian ($J_\nu$ ve $J_{-\nu}$'nün Wronskiyeni) {lean="none: Mathlib has the function as Complex.besselJ but no differential equation for it; the tie comes with the Lean file of the volume"}
Her $\nu \in \mathbb{C}$ ve yarıklı düzlemdeki her $z$ için
$$ W(J_\nu, J_{-\nu})(z) = - \frac{2 \sin \nu\pi}{\pi z} . $$ {#eq:bsfn-wronskian}
:::

::: proof
Bir $\nu$ tam sayısı için @eq:bsfn-minus-n gereğince iki taraf da 0'dır. $\nu$ tam sayı olmasın. İki fonksiyon da @eq:bsfn-equation denklemini çözer, dolayısıyla $z W = c$ sabittir ve onu $z > 0$ boyunca $z \to 0$ iken limitten hesaplarız. @eq:bsfn-series ve türevi gereğince
$$ J_{\pm\nu}(z) = \frac{(z/2)^{\pm\nu}}{\Gamma(1 \pm \nu)} \big( 1 + O(z^2) \big) , \qquad z \, J_{\pm\nu}'(z) = \frac{\pm\nu \, (z/2)^{\pm\nu}}{\Gamma(1 \pm \nu)} \big( 1 + O(z^2) \big) . $$
$z W = J_\nu \cdot z J_{-\nu}' - z J_\nu' \cdot J_{-\nu}$ içinde $(z/2)^\nu$ ve $(z/2)^{-\nu}$ kuvvetleri birbirini götürür ve
$$ c = \frac{-\nu - \nu}{\Gamma(1 + \nu) \, \Gamma(1 - \nu)} = - \frac{2 \nu}{\Gamma(1 + \nu) \, \Gamma(1 - \nu)} . $$
Yansıma formülü (@thm:gz-reflection) gereğince $\Gamma(1 + \nu) \Gamma(1 - \nu) = \nu \, \Gamma(\nu) \Gamma(1 - \nu) = \frac{\nu\pi}{\sin \nu\pi}$'dir. Bu, $c = -\frac{2 \sin \nu\pi}{\pi}$ verir.
:::

Demek ki $\nu$ tam sayı değilse $J_\nu$ ve $J_{-\nu}$ bütün çözümleri verir. Bir tam sayı için bunlar birbirinin katıdır ve bir çözüm eksiktir. İkisinin, $1/\sin \nu\pi$ çarpanlı bir doğrusal bileşimi bunu onarır.

## İkinci tür Bessel fonksiyonları

::: definition def:bsfn-second (İkinci tür Bessel fonksiyonu) {lean="none: Mathlib has no Bessel function of the second kind"}
$z$ yarıklı düzlemde olsun. $\nu$ tam sayı değilse
$$ Y_\nu(z) = \frac{J_\nu(z) \cos \nu\pi - J_{-\nu}(z)}{\sin \nu\pi} . $$ {#eq:bsfn-second}
Bir $n$ tam sayısı için $Y_n(z) = \lim_{\nu \to n} Y_\nu(z)$ koyarız. $Y_\nu$ fonksiyonu, $\nu$ mertebesinden ikinci tür Bessel fonksiyonudur.
:::

::: theorem thm:bsfn-second-solution (İkinci çözüm) {lean="none: Mathlib has no Bessel function of the second kind"}

1. @def:bsfn-second tanımındaki limit vardır ve yarıklı düzlemdeki her $z$ için $\nu \mapsto Y_\nu(z)$ tam fonksiyondur.
2. Her $\nu \in \mathbb{C}$ için $Y_\nu$ fonksiyonu yarıklı düzlemde holomorftur ve @eq:bsfn-equation denklemini çözer, ve
$$ W(J_\nu, Y_\nu)(z) = \frac{2}{\pi z} . $$ {#eq:bsfn-second-wronskian}
3. $\nu = 0$ ve $z = x > 0$ için $Y_0$ fonksiyonu @eq:frob-y0 içindeki fonksiyondur.
:::

::: proof
*Madde 1.* $z$ sabit olsun. @eq:bsfn-second ifadesinin payı $\nu$'nün bir tam fonksiyonudur. $\nu = n$'de pay, @eq:bsfn-minus-n gereğince $(-1)^n J_n(z) - J_{-n}(z) = 0$'dır. $\sin \nu\pi$ fonksiyonunun tam sayılarda basit sıfırları vardır ve başka sıfırı yoktur. Demek ki oranın yalnızca kaldırılabilir tekillikleri vardır (@prop:cif-factor) ve limitler değer olarak alındığında oran tam fonksiyondur.

*Madde 2.* $\nu$ tam sayı olmasın. O zaman $Y_\nu$ iki çözümün bir doğrusal bileşimidir, dolayısıyla bir çözümdür. @prop:bsfn-wronskian gereğince
$$ W(J_\nu, Y_\nu) = - \frac{W(J_\nu, J_{-\nu})}{\sin \nu\pi} = \frac{2}{\pi z} . $$
Şimdi $\nu = n$ bir tam sayı olsun. Madde 1 ve $\nu$ değişkeninde Cauchy integral formülü (@thm:cif-integral-formula) gereğince, $|\nu - n| < \frac12$ için
$$ Y_\nu(z) = \frac{1}{2\pi i} \oint_{|\mu - n| = 1/2} \frac{Y_\mu(z)}{\mu - \nu} \, d\mu . $$
Çember üzerinde $\sin \mu\pi$'nin sıfırı yoktur, dolayısıyla integrand $(\mu, \nu, z)$'ye göre süreklidir. Demek ki $Y_\nu(z)$, $\nu = n$'de de, $(\nu, z)$'ye göre süreklidir. $\nu_k \to n$ tam sayı olmayan sayıların bir dizisi ise, yarıklı düzlemin her kompakt alt kümesi üzerinde düzgün olarak $Y_{\nu_k} \to Y_n$'dir. @thm:cif-weierstrass gereğince $Y_n$ holomorftur ve ilk iki türev de yakınsar. Demek ki @eq:bsfn-equation denklemi ve @eq:bsfn-second-wronskian formülü limite geçer.

*Madde 3.* $\nu = 0$'da, $\nu$ değişkeninde l'Hôpital kuralını kullanırız. @eq:bsfn-second ifadesinin payının oradaki türevi şudur:
$$ \partial_\nu J_\nu \big|_{\nu = 0} - \partial_\nu ( J_{-\nu} ) \big|_{\nu = 0} = 2 \, \partial_\nu J_\nu \big|_{\nu = 0} , $$
ve $\sin \nu\pi$'nin türevi $\pi$'dir. Demek ki $Y_0 = \frac2\pi \, \partial_\nu J_\nu |_{\nu = 0}$'dır. Türev terim terim alınabilir (@cor:cif-series). [[digamma-function]] $\psi = \Gamma'/\Gamma$ ve onun $\psi(m + 1) = H_m - \gamma$ değerleriyle (@sec:gmfn-digamma)
$$ \partial_\nu \, \frac{(z/2)^{\nu + 2m}}{\Gamma(\nu + m + 1)} \bigg|_{\nu = 0} = \frac{(z/2)^{2m}}{m!} \Big( \operatorname{Log} \frac z2 + \gamma - H_m \Big) . $$
$(-1)^m/m!$ ile çarpar ve toplarız:
$$ Y_0(z) = \frac2\pi \bigg[ \Big( \operatorname{Log} \frac z2 + \gamma \Big) J_0(z) - \sum_{m=1}^{\infty} \frac{(-1)^m H_m}{(m!)^2} \Big( \frac z2 \Big)^{2m} \bigg] . $$ {#eq:bsfn-y0}
$z = x > 0$ için bu, terim terim @eq:frob-y0 formülüdür.
:::

@fig:bsfn-first iki türün ilk fonksiyonlarını gösteriyor. $x \to 0$ için $Y_n$'ler $-\infty$'a gider ve davul onları kullanamaz.

::: figure fig:bsfn-first {fig=n23-bsfn-first width=1}
Solda: $0 \le x \le 15$ üzerinde $J_0$ (kalın) ve $J_1$. Sağda: $0 < x \le 15$ üzerinde, $-1.2$'de kesilmiş olarak, $Y_0$ (kalın) ve $Y_1$. 0'da $Y_0$ fonksiyonu $\frac2\pi \ln x$ gibi, $Y_1$ ise $-\frac{2}{\pi x}$ gibi $-\infty$'a gider.
:::

::: remark rem:bsfn-second ($Y_\nu$ için formüller)
1. $Y_\nu$, her yerde $J$ yerine $Y$ ile, @eq:bsfn-derivative ve @eq:bsfn-three-term eşitliklerini sağlar. İspat için tam sayı olmayan bir $\nu$ alın. O zaman $\sin (\nu \pm 1)\pi = -\sin \nu\pi$ ve $\cos (\nu \pm 1)\pi = -\cos \nu\pi$'dir. Tanım şunu verir:
$$ Y_{\nu \pm 1} = \frac{J_{\nu \pm 1} \cos \nu\pi + J_{-\nu \mp 1}}{\sin \nu\pi} . $$
Şimdi $J_\nu$ ve $J_{-\nu}$ için @eq:bsfn-three-term, $Y_\nu$ için iki bağıntıyı da verir. İki bağıntının toplamı ve farkı @eq:bsfn-derivative eşitliklerini verir. Bir tam sayı için limit alın.
2. $\nu > 0$ için, $x \to 0+$ iken $Y_\nu(x) \sim -\frac{\Gamma(\nu)}{\pi} \big( \frac2x \big)^\nu$'dür. $\nu$ tam sayı değilse bu, @eq:bsfn-second ifadesindeki $-J_{-\nu}/\sin \nu\pi$ teriminden ve yansıma formülünden gelir. $\nu = 1$ için $Y_1 = -Y_0'$ eşitliğinden ve @eq:bsfn-y0 formülünden gelir. $\nu = n + 1$ için $Y_{n+1} = \frac{2n}{x} Y_n - Y_{n-1}$ eşitliğinden tümevarımla çıkar, çünkü $x \to 0+$ iken $Y_{n-1}$, sağdaki birinci terime göre küçüktür.
3. $\nu = \frac12$ için @eq:bsfn-second ifadesindeki kosinüs 0'dır, dolayısıyla $Y_{1/2} = -J_{-1/2}$'dir. @prop:frob-bessel-half ile
$$ J_{1/2}(z) = \sqrt{\frac{2}{\pi z}} \, \sin z , \qquad Y_{1/2}(z) = - \sqrt{\frac{2}{\pi z}} \, \cos z . $$ {#eq:bsfn-half}
:::

::: example ex:bsfn-wronskian (Bir tablonun testi)
Wronskiyen, hesaplanmış değerler için iyi bir testtir. $\nu = 0$ ile @eq:bsfn-derivative gereğince $J_0' = -J_1$ ve $Y_0' = -Y_1$'dir. Demek ki @eq:bsfn-second-wronskian şudur:
$$ J_1(x) \, Y_0(x) - J_0(x) \, Y_1(x) = \frac{2}{\pi x} . $$
$x = 1$ için bir tabloda $J_0 = 0.765198$, $J_1 = 0.440051$, $Y_0 = 0.088257$ ve $Y_1 = -0.781213$ vardır. Sol taraf $0.038838 + 0.597782 = 0.636620$'dir ve $\frac2\pi = 0.636620$'dir.
:::

::: check chk:bsfn-second-solution
1. $\nu = \frac12$ için $W(J_\nu, Y_\nu)$'yü @eq:bsfn-half eşitliklerinden bulun ve @eq:bsfn-second-wronskian ile karşılaştırın.
2. $\nu \ge 0$ mertebesinden Bessel denkleminin hangi çözümleri 0 yakınında sınırlıdır?
3. $J_\nu$ ve $Y_\nu$'nün yarıklı düzlemde ortak sıfırının olmadığını gösterin.
:::
