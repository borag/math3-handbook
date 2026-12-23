---
title: "Holomorf ve meromorf diferansiyeller"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/03-sdf-holomorphic.md
source_hash: "c71f0731"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, Kısım 3.1'in diferansiyellerini ve mertebelerini genel olarak tanımlar. Sonra cinsi $g$ olan hipereliptik bir yüzey üzerinde ve pürüzsüz bir düzlem eğrisi üzerinde, kutbu olmayan $g$ tane doğrusal bağımsız diferansiyel yazar.

## Tanımlar

::: definition def:sdf-holomorphic-differential (Holomorf diferansiyel)
Bir $X$ Riemann yüzeyi üzerinde $(1, 0)$ tipinde olan ve her $z$ haritasında, $f$ holomorf olmak üzere $f(z) \, dz$ olan bir $\omega$ formuna **holomorf diferansiyel** (holomorphic differential) denir. $X$ üzerindeki holomorf diferansiyellerin karmaşık vektör uzayı $\Omega(X)$ ile gösterilir.
:::

::: lean def:sdf-holomorphic-differential
:::

@eq:sdf-chart-change gereğince, $\omega = f \, dz = g \, dw$ ise, $w'$ holomorf olmak üzere $f = g \, w'$ olur. Demek ki bir atlasın haritalarını kontrol etmek yeter. $\omega$ holomorf ve $h$ holomorf bir fonksiyon ise $h \omega$ holomorf bir diferansiyeldir; @prop:sdf-holomorphic-dbar gereğince $dh$ de öyledir.

::: definition def:sdf-meromorphic-differential (Meromorf diferansiyel)
$P \subset X$, $X$ içinde yığılma noktası olmayan bir küme olsun. $X \setminus P$ üzerinde, şu özelliği olan bir $\omega$ holomorf diferansiyeline $X$ üzerinde **meromorf diferansiyel** (meromorphic differential) denir: her $p \in P$ noktasındaki bir $z$ haritasında $\omega = f \, dz$'nin $f$ katsayısının $p$'de bir kutbu vardır. $P$'nin noktaları $\omega$'nın kutuplarıdır.
:::

::: lean def:sdf-meromorphic-differential
:::

::: definition def:sdf-order (Bir diferansiyelin mertebesi)
$\omega$, $0$ olmayan bir meromorf diferansiyel olsun ve $p$'deki bir $z$ haritasında $\omega = f \, dz$ olsun. $\operatorname{ord}_p \omega$ mertebesi, $f$ meromorf fonksiyonunun $p$'deki mertebesidir (@eq:rsurf-order). $\operatorname{ord}_p \omega = k > 0$ ise $p$ noktası $k$ mertebeli bir sıfırdır, $\operatorname{ord}_p \omega = -k < 0$ ise $k$ mertebeli bir kutuptur.
:::

::: lean def:sdf-order
:::

Başka bir haritada $g = f / w'$'dür ve $w'$ holomorftur ve $p$'de $0$ değildir. Demek ki mertebe haritaya bağlı değildir. Mertebe sonludur: $f$, $p$ yakınında $0$ olsaydı, yakınında $\omega$'nın $0$ olduğu noktaların kümesi açık olur ve boş olmazdı. Haritalarda @prop:rsurf-identity gereğince bu küme kapalı da olurdu ve $\omega$, bağlantılı $X$ yüzeyi üzerinde $0$ olurdu. Aynı biçimde $\omega$'nın sıfırlarının yığılma noktası yoktur. Demek ki kompakt bir $X$ üzerinde sonlu sayıda sıfır ve kutup vardır.

::: proposition prop:sdf-quotient (İki diferansiyelin oranı) {lean="none: the proof that the quotient of two differentials does not depend on the chart and is meromorphic on the whole surface is long and is not in Mathlib"}
$\omega$ ve $\eta$, $\eta \neq 0$ olmak üzere $X$ üzerinde meromorf diferansiyeller olsun. $X$ üzerinde $\omega = \varphi \, \eta$ olan yalnız bir $\varphi$ meromorf fonksiyonu vardır. $\omega \neq 0$ ise her noktada $\operatorname{ord}_p \omega = \operatorname{ord}_p \varphi + \operatorname{ord}_p \eta$ olur.
:::

::: proof
Bir haritada $\omega = f \, dz$ ve $\eta = h \, dz$'dir ve $\varphi = f/h$ meromorftur. Başka bir haritada $f$ de $h$ de aynı $w'$ fonksiyonuna bölünür, bu yüzden oran aynıdır. Fonksiyonlar birleşip $X$ üzerinde $\varphi$'yi oluşturur. Mertebeler için kural, fonksiyonların oranları için olan kuraldır.
:::

Demek ki sıfırdan farklı tek bir $\eta$ meromorf diferansiyeli, $\varphi \eta$ çarpımları olarak hepsini verir. $\mathbb{P}^1$ üzerinde bunlar, @prop:rsurf-sphere-functions gereğince, $R$ rasyonel bir fonksiyon olmak üzere $R(z) \, dz$ formlarıdır. $\mathbb{C}/\Lambda$ üzerinde bunlar, $f$ eliptik bir fonksiyon olmak üzere $f \, dz$ formlarıdır.

## Meromorf bir fonksiyonun diferansiyeli

$f$, $X$ üzerinde sabit olmayan bir meromorf fonksiyon olsun. O zaman $df$ meromorf bir diferansiyeldir. $p$ merkezli bir $z$ haritasında, $f(p) = c$ sonlu ise $a \neq 0$ ve $k \geq 1$ ile $f = c + a z^k + \cdots$ yazın; $p$, $n$ mertebeli bir kutup ise $f = a z^{-n} + \cdots$ yazın. Türev almak, $k$ sayısı $f$'nin $p$'deki katlılığı ve $n$ sayısı $p$ kutbunun mertebesi olmak üzere, şunu verir:
$$ \operatorname{ord}_p (df) = \begin{cases} k - 1 & \text{eğer } f(p) \text{ sonluysa; } f \text{ fonksiyonunun katlılığı } k \text{, nokta } p , \\ - n - 1 & \text{eğer } p \text{ bir kutupsa; kutbun mertebesi } n . \end{cases} $$ {#eq:sdf-order-df}
Demek ki $df$'nin basit kutbu yoktur. $df/f$ oranının yalnızca basit kutupları vardır ve bunlar $f$'nin sıfırlarında ve kutuplarındadır: $m = \operatorname{ord}_p f \neq 0$ ise $h(p) \neq 0$ olmak üzere $f = z^m h$ ve $df/f = m \, dz/z + dh/h$ olur.

## Hipereliptik yüzeyler

$h$, $g \geq 1$ olmak üzere derecesi $2g + 1$ ya da $2g + 2$ olan, kökleri birbirinden farklı bir polinom olsun. $X$, Kısım 2.4'teki gibi şu iki afin eğriden yapıştırılan kompakt $y^2 = h(x)$ yüzeyi olsun:
$$ y^2 = h(x) , \qquad v^2 = k(u) = u^{2g + 2} \, h(1/u) , \qquad u = \frac{1}{x} , \quad v = \frac{y}{x^{g + 1}} . $$ {#eq:sdf-hyperelliptic-charts}
$k$ polinomunun kökleri de birbirinden farklıdır ve $X$'in cinsi $g$'dir (@prop:brc-hyperelliptic-genus).

::: proposition prop:sdf-hyperelliptic-differentials ($y^2 = h(x)$ üzerinde diferansiyeller) {lean="none: the proof needs the charts of y² = h(x) and the genus, which Mathlib does not have"}
$X$ üzerindeki
$$ \frac{dx}{y} , \quad \frac{x \, dx}{y} , \quad \dots , \quad \frac{x^{g - 1} \, dx}{y} $$ {#eq:sdf-hyperelliptic-differentials}
diferansiyelleri holomorftur ve doğrusal bağımsızdır. $j \geq g$ için $x^j \, dx/y$ diferansiyelinin $x = \infty$'un üzerinde bir kutbu vardır.
:::

::: proof
Önce $y^2 = h(x)$ afin eğrisini alın. $y \neq 0$ olduğu yerde $x$ bir haritadır ve $dx/y$ holomorftur ve sıfırı yoktur. $y = 0$ olduğu yerde $y$ bir haritadır ve $h'(x) \neq 0$'dır; $2 y \, dy = h'(x) \, dx$ eşitliği $dx/y = 2 \, dy/h'(x)$ verir ve bu da holomorftur ve sıfırı yoktur. Demek ki her $j \geq 0$ için $x^j \, dx/y$ bu eğri üzerinde holomorftur. $v^2 = k(u)$ üzerinde aynı akıl yürütme, $du/v$'nin orada holomorf olduğunu ve sıfırı olmadığını gösterir. Şimdi $dx = - du/u^2$ ve $y = v/u^{g + 1}$'dir, dolayısıyla
$$ \frac{x^j \, dx}{y} = - u^{-j} \, \frac{du}{u^2} \, \frac{u^{g + 1}}{v} = - u^{g - 1 - j} \, \frac{du}{v} . $$ {#eq:sdf-hyperelliptic-infinity}
$0 \leq j \leq g - 1$ için bunun $u = 0$ olan noktalarda kutbu yoktur. $j \geq g$ için orada bir kutbu vardır. $\sum c_j x^j \, dx/y = 0$ ise $\sum c_j x^j$ polinomu sonsuz sayıda noktada sıfır olur, dolayısıyla bütün $c_j$'ler $0$'dır.
:::

## Pürüzsüz düzlem eğrileri

$C \subset \mathbb{P}^2$, derecesi $d$ olan ve $F(X, Y, Z)$ ile verilen pürüzsüz bir projektif düzlem eğrisi olsun ve $f(x, y) = F(x, y, 1)$ onun afin kısmını tanımlasın. @prop:brc-plane-curve-genus gereğince $C$ bağlantılıdır, dolayısıyla kompakt bir Riemann yüzeyidir ve cinsi $(d - 1)(d - 2)/2$'dir. Afin kısımda $f_x \, dx + f_y \, dy = 0$'dır, çünkü orada $f = 0$'dır. Demek ki iki paydanın da $0$ olmadığı yerde
$$ \frac{dx}{f_y} = - \frac{dy}{f_x} $$ {#eq:sdf-plane-form}
olur. Bir $P(x, y)$ polinomu için $\omega_P$, afin kısım üzerinde, $f_y \neq 0$ olduğu yerde $P \, dx/f_y$ ve $f_x \neq 0$ olduğu yerde $- P \, dy/f_x$ olan diferansiyel olsun. Pürüzsüzlük gereğince bu iki küme afin kısmı örter. $d \geq 2$ olduğunda ne $f_x$ ne de $f_y$ bütün $C$ üzerinde $0$'dır. Örneğin $f_y$ öyle olsaydı, indirgenemez $F$, derecesi daha küçük olan $F_Y$'yi bölerdi, dolayısıyla $F_Y = 0$ olurdu. O zaman $F$, $X$ ve $Z$'nin bir polinomu olurdu ve $(0 : 1 : 0)$, $C$'nin tekil bir noktası olurdu.

::: theorem thm:sdf-plane-curve-differentials (Pürüzsüz bir düzlem eğrisi üzerinde diferansiyeller) {lean="none: the proof needs the complex manifold structure on a smooth plane curve, which Mathlib does not have"}
$C$, derecesi $d \geq 3$ olan pürüzsüz bir projektif düzlem eğrisi olsun. Derecesi en çok $d - 3$ olan her $P(x, y)$ polinomu için $\omega_P$, $C$ üzerinde holomorf bir diferansiyele genişler. $P \neq 0$ ise $\omega_P \neq 0$'dır. Demek ki $\omega_P$'ler $\Omega(C)$ içinde boyutu $(d - 1)(d - 2)/2$ olan bir vektör uzayı oluşturur.
:::

::: proof
*Afin kısım.* $f_y \neq 0$ olduğu yerde @thm:rsurf-affine-curve gereğince $x$ bir haritadır ve $\omega_P = P \, dx/f_y$ holomorftur. $f_x \neq 0$ olduğu yerde $y$ bir haritadır ve $- P \, dy/f_x$ holomorftur.

*Sonsuzdaki noktalar.* Böyle bir noktada $Z = 0$'dır ve $X \neq 0$ ya da $Y \neq 0$'dır. $x$ ile $y$'nin yerlerini değiştirmek, $\omega_P$'nin yerine, yerleri değiştirilmiş polinomlar için $- \omega_P$'yi koyar, bu yüzden $X \neq 0$ olsun. $s = Y/X$ ve $t = Z/X$ koordinatlarını kullanın; bunlarda $C$, $G(s, t) = F(1, s, t) = 0$'dır ve $x = 1/t$, $y = s/t$'dir. $F$, $d$ dereceli homojen ve $F_Y$, $d - 1$ dereceli homojen olduğundan
$$ G_s(s, t) = F_Y(1, s, t) = t^{d - 1} f_y(1/t, s/t) . $$
$\deg P \leq d - 3$ olduğundan $Q(s, t) = t^{d - 3} P(1/t, s/t)$ bir polinomdur. $dx = - dt/t^2$ ile
$$ \omega_P = \frac{P \, dx}{f_y} = - \frac{t^{3 - d} \, Q}{t^{1 - d} \, G_s} \, \frac{dt}{t^2} = - \frac{Q \, dt}{G_s} . $$ {#eq:sdf-plane-infinity}
Bu, $t \neq 0$ ve $G_s \neq 0$ olduğu yerde geçerlidir. $t \neq 0$ ve $G_t \neq 0$ olduğu yerde $G_s \, ds + G_t \, dt = 0$ eşitliği onu $Q \, ds/G_t$'ye çevirir. $G$ ve $Q$'ya uygulanan birinci adım gereğince, son iki ifade $C$'nin $X \neq 0$ kısmı üzerinde, $t = 0$ olan noktalar dahil, holomorf bir diferansiyel tanımlar. Bu diferansiyel $t \neq 0$ ve $f_y \neq 0$ olduğu yerde $\omega_P$ ile uyuşur, dolayısıyla @prop:rsurf-identity gereğince $t \neq 0$ olan her yerde uyuşur.

*Bağımsızlık.* $\omega_P = 0$ olsun. Afin kısmın bir noktası yakınında $dx/f_y$ ve $- dy/f_x$'ten biri sıfırı olmayan bir diferansiyeldir, dolayısıyla afin kısmın, yani sonsuz bir kümenin, her noktasında $P = 0$'dır. $f$ polinomu indirgenemezdir, çünkü $F$ indirgenemezdir (@exr:rsurf-irreducible) ve $Z$'nin bir katı değildir. $P \neq 0$ ise $f$, $P$'yi bölmez, çünkü $\deg P < d$'dir. O zaman $f$ ve $P$'nin sonlu sayıda ortak sıfırı vardır; bu bir çelişkidir. Derecesi en çok $d - 3$ olan polinomların, $a + b \leq d - 3$ olmak üzere $x^a y^b$ tabanı vardır ve bunun $\binom{d - 1}{2}$ elemanı vardır.
:::

::: example ex:sdf-klein-fermat (Klein kuartiği ve Fermat eğrileri)
Klein kuartiği $f = x^3 y + y^3 + x$ için $d = 4$ ve $f_y = x^3 + 3 y^2$'dir. $dx/f_y$, $x \, dx/f_y$ ve $y \, dx/f_y$ diferansiyellerinin üçü de holomorftur, bunlar doğrusal bağımsızdır ve cins $3$'tür. $x^d + y^d = 1$ Fermat eğrisi üzerinde $f_y = d \, y^{d - 1}$'dir. Demek ki $a + b \leq d - 3$ olmak üzere $x^a y^b \, dx/y^{d - 1}$ formları holomorftur. $d = 3$ için bu, tek bir formdur: $dx/y^2$.
:::

İki ailede de bulunan sayı $g$ cinsidir. @exr:sdf-upper-bound gereğince $\dim \Omega(X) \leq g$'dir, dolayısıyla @eq:sdf-hyperelliptic-differentials, $\Omega(X)$'in bir tabanıdır ve $\omega_P$'ler $\Omega(C)$'nin tümüdür. Bölüm 4, cinsi $g$ olan her kompakt $X$ yüzeyi için $\dim \Omega(X) = g$ olduğunu ispatlar.

::: check chk:sdf-holomorphic
1. $z^2 \, dz/(z - 1)$'in $\mathbb{P}^1$'in her noktasındaki mertebesini bulun.
2. $y^2 = x^8 - 1$ için @eq:sdf-hyperelliptic-differentials uzayının bir tabanını yazın ve $dx/y$'nin sıfırlarını bulun.
3. Derecesi $4$ olan Fermat eğrisi üzerinde @thm:sdf-plane-curve-differentials teoreminin üç formunu yazın.
:::
