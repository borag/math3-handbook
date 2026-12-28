---
title: "Çarpma operatörleri"
source: content/N12-spectral-theory/01-unbounded-operators/06-ubd-multiplication.md
source_hash: "963d9b4a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N7, $[0, 1]$ üzerinde sürekli $g$ için, $L^2[0, 1]$ üzerindeki $M_g$ çarpma operatörünün (@def:bop-multiplication) spektrumunun $g$'nin görüntüsü olduğunu buldu (@cor:gelf-multiplication). Ölçülebilir $g$ için doğru küme sıfır ölçülü kümeleri göz ardı eder, çünkü bunlar $M_g$'yi değiştirmez. Bu kısımda $(X, \mu)$ $\sigma$-sonlu bir ölçü uzayı ve $g \colon X \to \mathbb{C}$ ölçülebilirdir.

## Esas görüntü

::: definition def:ubd-essential-range (Esas görüntü)
$g$'nin **esas görüntü**sü (essential range), şu koşulu sağlayan $z \in \mathbb{C}$ sayılarının kümesidir:
$$ \mu \{ x \in X : |g(x) - z| < \varepsilon \} > 0 \qquad \text{şu değerlerin her biri için: } \varepsilon > 0 . $$ {#eq:ubd-essential-range}
Onu $\operatorname{ess\,ran} g$ diye yazarız.
:::

Hemen her yerde $g = h$ ise ikisinin esas görüntüsü aynıdır (@fig:ubd-essential-range). $\mu$ Lebesgue ölçüsü ve $g$ bir aralıkta sürekli olduğunda esas görüntü, görüntünün kapanışıdır. Genel olarak kapalı bir kümedir: $z$ onda değilse bir $|w - z| < \varepsilon$ diskinin ters görüntüsünün ölçüsü $0$'dır. O zaman $z$ merkezli, $\varepsilon / 2$ yarıçaplı diskteki hiçbir $w$ de onda değildir. Gerçek $g$ için $\mathbb{R}$'nin içindedir ve bir $C$ için hemen her yerde $|g| \le C$ olduğunda $|g|$'nin esas supremumu, esas görüntüdeki $z$'ler için en büyük $|z|$'dir.

::: figure fig:ubd-essential-range {fig=n12-ubd-essential-range width=0.8}
$[0, 1]$ üzerinde $g(x) = x^2$ fonksiyonu; $x = \frac1k$ noktalarının sıfır ölçülü kümesinde değeri $\frac32$ olarak değiştirilmiştir (içi boş noktalar). Görüntü, $\frac{1}{k^2}$ noktaları çıkarılmış $[0, 1]$ ile $\frac32$'den oluşur. Düşey eksen üzerindeki esas görüntü $[0, 1]$'dir ve görüntünün dışında kalan noktalar içerir.
:::

$g$'nin değerleri hemen her yerde kendi esas görüntüsündedir, çünkü $\operatorname{ess\,ran} g$'nin tümleyeni, merkezleri ve yarıçapları rasyonel olan ve ters görüntülerinin ölçüsü $0$ olan sayılabilir sayıda diskin birleşimidir. Özel olarak, $\mu(X) > 0$ olduğunda esas görüntü boş değildir.

## Bir çarpma operatörünün spektrumu

::: theorem thm:ubd-multiplication-spectrum (Bir çarpma operatörünün spektrumu)
$(X, \mu)$ $\sigma$-sonlu ve $g$ ölçülebilir olsun. O zaman şu geçerlidir:
$$ \sigma(M_g) = \operatorname{ess\,ran} g , $$ {#eq:ubd-multiplication-spectrum}
ve $z$, ancak ve ancak $\mu \{ g = z \} > 0$ ise $M_g$'nin bir özdeğeridir. O zaman özuzay, $\{ g = z \}$ kümesinin $L^2$'sidir.
:::

::: proof
$z \notin \operatorname{ess\,ran} g$ olsun. Hemen her yerde $|g - z| \ge \varepsilon$ olan bir $\varepsilon > 0$ vardır, dolayısıyla $h = 1/(z - g)$ için hemen her yerde $|h| \le 1/\varepsilon$ olur. $f \in L^2$ için $u = h f$ olsun. O zaman $u \in L^2$ ve $g u = z u - f \in L^2$ olur, dolayısıyla $u \in D(M_g)$ ve $(z - M_g) u = f$'dir. $(z - M_g) u = 0$ ise hemen her yerde $(z - g) u = 0$'dır ve $|z - g| \ge \varepsilon$ olduğundan $u = 0$ olur. Demek ki $z - M_g$, $D(M_g)$'den $L^2$ üzerine birebir örtendir, tersi normu en çok $1/\varepsilon$ olan $M_h$'dir ve $z \in \rho(M_g)$'dir.

$z \in \operatorname{ess\,ran} g$ olsun. Her $n$ için $E_n = \{ |g - z| < \frac1n \}$ kümesinin ölçüsü pozitiftir ve $\mu$ $\sigma$-sonlu olduğundan bu küme $0 < \mu(F_n) < \infty$ olan bir $F_n$ kümesi içerir. $f_n = \mu(F_n)^{-1/2} \mathbf{1}_{F_n}$ olsun. O zaman $\lVert f_n \rVert = 1$ ve $|g f_n| \le (|z| + 1) f_n$, dolayısıyla $f_n \in D(M_g)$ ve $\lVert (z - M_g) f_n \rVert \le \frac1n$ olur. $z$, $\rho(M_g)$'de olsaydı bütün $n$'ler için şu geçerli olurdu:
$$ 1 = \lVert R(z) (z - M_g) f_n \rVert \le \frac{\lVert R(z) \rVert}{n} $$
Bu yanlıştır. Demek ki $z \in \sigma(M_g)$'dir.

Özdeğerler için, $(z - M_g) f = 0$, $f$'nin $\{ g = z \}$ dışında hemen her yerde $0$ olması demektir. Bu kümenin ölçüsü $0$ ise $f = 0$'dır. Ölçüsü pozitifse onun dışında sıfır olan her $f \in L^2$ bir özvektördür ya da $0$'dır ve bunlardan biri, ölçüsü sonlu ve pozitif olan bir alt kümenin gösterge fonksiyonudur.
:::

İspatın ikinci yarısı, spektrumun her noktasının, @def:sptr-approximate tanımındaki gibi bir yaklaşık özdeğer olduğunu gösterir. $A_0$'ın spektrumundan farklı olarak, $L^2(X, \mu) \ne 0$ olduğunda $M_g$'nin spektrumu hiçbir zaman boş değildir ve gerçek $g$ için gerçektir. Bölüm 4, her öz-eşlenik operatörün gerçek bir fonksiyonla çarpmaya üniter olarak denk olduğunu gösterir, dolayısıyla teorem her öz-eşlenik operatörün spektrumunu betimler.

::: example ex:ubd-position-spectrum
$L^2(\mathbb{R})$ üzerindeki $M_x$ konum operatörü için $\sigma(M_x) = \mathbb{R}$'dir, çünkü her aralığın uzunluğu pozitiftir. Her $\{ x = z \}$ kümesi, ölçüsü $0$ olan bir tek noktadır, dolayısıyla $M_x$'in özdeğeri yoktur.
:::

::: example ex:ubd-step-multiplication
$[0, 1]$ üzerinde $g(x) = x$ ve $(1, 2]$ üzerinde $g(x) = 2$ olsun ve $M_g$, $L^2(0, 2)$ üzerinde etki etsin. Spektrumu $\operatorname{ess\,ran} g = [0, 1] \cup \{ 2 \}$'dir (@fig:ubd-multiplication). $2$ değeri, uzunluğu $1$ olan $(1, 2]$ üzerinde alınır, dolayısıyla bir özdeğerdir ve $L^2(1, 2)$ özuzayı sonsuz boyutludur. Demek ki $2$, katlılığı sonsuz olan, sıfırdan farklı, yalıtılmış bir özdeğerdir; hiçbir kompakt operatörün böyle bir özdeğeri olamaz.
:::

::: figure fig:ubd-multiplication {fig=n12-ubd-multiplication width=0.8}
$[0, 1]$ üzerinde $x$, $(1, 2]$ üzerinde $2$ olan $g$ fonksiyonu. Düşey eksen üzerinde $\sigma(M_g)$ vardır: yaklaşık özdeğerlerin $[0, 1]$ aralığı ve yalıtılmış $2$ özdeğeri.
:::

::: pitfall
$M_g$'nin spektrumu, sınırlı $g$ için bile, $g$'nin görüntüsü değildir. $g$'yi sıfır ölçülü bir küme üzerinde değiştirmek görüntüyü değiştirir ama $M_g$'yi değiştirmez ve $(0, 1)$ üzerinde $g(x) = x$ için görüntüde spektrumun $0$ ve $1$ noktaları eksiktir.
:::

::: check chk:ubd-multiplication
1. $g(x) = \lfloor x \rfloor$ için $L^2(0, 3)$ üzerindeki $M_g$'nin spektrumunu ve özdeğerlerini bulun.
2. $0$, $L^2(0, 1)$ üzerindeki $M_x$'in spektrumunda mıdır? Bir özdeğer midir?
3. $g$ ölçülebilir ve değerleri $\{ z : \operatorname{Re} z > 0 \}$'da olsun. $0 \notin \sigma(M_g)$ olmak zorunda mıdır?
:::
