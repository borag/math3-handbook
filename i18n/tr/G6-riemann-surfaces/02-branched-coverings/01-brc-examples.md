---
title: "Dört dönüşüm"
source: content/G6-riemann-surfaces/02-branched-coverings/01-brc-examples.md
source_hash: "c6392866"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1'in her ana örnek yüzeyi $\mathbb{P}^1$'e giden bir dönüşümle birlikte gelir. Bu kısım, böyle dört dönüşüm altında bir noktanın ters görüntülerini sayar. Her durumda hemen hemen her noktanın aynı $n$ sayıda ters görüntüsü vardır, birkaç noktanınki ise daha azdır.

## Küre üzerinde kuvvetler

$n \ge 1$ olsun ve $f \colon \mathbb{P}^1 \to \mathbb{P}^1$, $f(\infty) = \infty$ olmak üzere $f(z) = z^n$ olsun. $\infty$'daki $u = 1/z$ haritasında dönüşüm yine $u \mapsto u^n$'dir, dolayısıyla $f$ holomorftur. Bir $w \ne 0, \infty$ noktasının $n$ ters görüntüsü, $a^n = w$ ve $\zeta = e^{2 \pi i / n}$ olmak üzere $a, a \zeta, \dots, a \zeta^{n-1}$ vardır. $0$ ve $\infty$ noktalarının her birinin yalnız bir ters görüntüsü vardır. $t$, $0$'dan $2 \pi$'ye giderken $w = r e^{i t}$, $|w| = r$ çemberi boyunca bir kez döndüğünde, $r^{1/n} e^{i t / n}$ ters görüntüsü $r^{1/n}$'den $r^{1/n} \zeta$'ya gider. Demek ki $0$'ın çevresindeki bir ilmek, $n = 3$ için @fig:brc-opening içindeki gibi, her ters görüntüyü bir sonrakine taşır.

## Cinsi iki olan hipereliptik yüzey

$X$, Kısım 1.7'deki $y^2 = x^5 - 1$'in kompakt Riemann yüzeyi olsun. Bu, @prop:rsurf-hyperelliptic-chart önermesindeki afin eğri ile bir nokta daha, yani $u = 1/x$ ve $v = y/x^3$ olmak üzere @eq:rsurf-second-chart içindeki $v^2 = u - u^6$ haritasının $u = v = 0$ noktası olan $\infty_X$'tir. $x$ fonksiyonu, $x(\infty_X) = \infty$ olan holomorf bir $X \to \mathbb{P}^1$ dönüşümüdür.

$\zeta = e^{2 \pi i / 5}$ olsun. $x_0^5 \ne 1$ olan bir $x_0 \in \mathbb{C}$ değerinin, $y_0^2 = x_0^5 - 1$ ve $y_0 \ne 0$ olmak üzere iki ters görüntüsü, $(x_0, \pm y_0)$ vardır. Beş $\zeta^k$ değerinin her birinin yalnız bir ters görüntüsü, $(\zeta^k, 0)$ vardır; $\infty$'un da yalnız bir ters görüntüsü, $\infty_X$ vardır. @prop:rsurf-hyperelliptic-chart gereğince $x$'in $(\zeta^k, 0)$'daki katlılığı $2$'dir. Aynı önerme $v^2 = u - u^6$ için $u$'ya $\infty_X$'te $2$ katlılığını verir, bu yüzden $x = 1/u$'nun orada $2$ mertebeli bir kutbu vardır. İki ters görüntünün buluştuğu altı noktanın her birinde $x$ dönüşümü $z \mapsto z^2$'ye benzer.

## Weierstrass fonksiyonu

$\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$ bir kafes (@def:ell-lattice) ve $\wp$ onun Weierstrass fonksiyonu (@def:ell-wp) olsun. Eliptiktir, bu yüzden $\mathbb{C}/\Lambda$ simidi (@def:ell-torus) üzerinde bir fonksiyon verir. Kutupları yalnızca $\Lambda$'nın noktalarıdır ve orada esas kısmı $1/z^2$'dir. Demek ki $\wp(0) = \infty$ olan bir $\wp \colon \mathbb{C}/\Lambda \to \mathbb{P}^1$ holomorf dönüşümüdür.

::: proposition prop:brc-wp-degree (Simit üzerinde $\wp$ fonksiyonu) {lean="none: Mathlib has no theorem that an elliptic function has as many zeros as poles"}
$\wp$, her $c \in \mathbb{P}^1$ değerini $\mathbb{C}/\Lambda$'nın, katlılıklarıyla sayıldığında, iki noktasında alır. $\wp(z)$'nin ters görüntüleri $z$ ve $-z$'dir. Bunlar ancak ve ancak $2z \in \Lambda$ olan dört noktada çakışır; bu noktalar
$$ 0 , \quad \tfrac{1}{2} \omega_1 , \quad \tfrac{1}{2} \omega_2 , \quad \tfrac{1}{2} (\omega_1 + \omega_2) , $$ {#eq:brc-half-periods}
noktalarıdır ve buradaki değerler, her biri $2$ katlılığıyla alınan, @prop:ell-distinct-roots içindeki $\infty$, $e_1$, $e_3$ ve $e_2$'dir.
:::

::: proof
$\wp$ fonksiyonu $2$ mertebeli bir eliptik fonksiyondur, çünkü bir temel paralelkenardaki tek kutbu $0$'daki çift katlı kutuptur. Demek ki her $c \in \mathbb{C}$ değerini, katlılıklarıyla sayıldığında, iki kez alır (@thm:ell-zeros-poles). $\infty$'u yalnızca $0$'da, $2$ mertebesiyle alır. $\wp$ çift fonksiyon olduğundan $\wp(-z) = \wp(z)$'dir, dolayısıyla $z$ ve $-z$, $\wp(z)$'nin ters görüntüleridir. Bunlar simidin farklı noktalarıysa, her biri $1$ katlılığıyla, iki ters görüntüdür. $-z \equiv z$ olduğunda, yani $2z \in \Lambda$ olduğunda çakışırlar; bu @eq:brc-half-periods noktalarını verir. $0$'da katlılık, kutbun $2$ mertebesidir. Üç yarım periyotta $\wp'$'nün basit bir sıfırı vardır (@prop:ell-distinct-roots), bu yüzden $\wp - e_i$'nin $2$ mertebeli bir sıfırı vardır.
:::

Demek ki $\wp$, dört nokta dışında ikiye birdir, bu noktalarda ise birebirdir (@fig:brc-wp). Kısım 2.7 buradaki $\mathbb{P}^1$'i, simidin $z \mapsto -z$'ye göre bölüm uzayı olarak okur.

::: figure fig:brc-wp {fig=g6-brc-wp width=0.8}
Solda, $2z \in \Lambda$ olan dört noktanın, yani köşelerdeki $0$'ın ve üç yarım periyodun işaretlendiği bir temel paralelkenar. $z$ ve $-z$ noktaları aynı renkle çizilmiştir. Sağda, her birinin yalnız bir ters görüntüsü olan dört $\infty$, $e_1$, $e_2$, $e_3$ değeriyle $\mathbb{P}^1$.
:::

## Fermat eğrileri

$d \ge 2$ olsun ve $C_d \subset \mathbb{P}^2$, $x^d + y^d = z^d$ Fermat eğrisi olsun; bu eğri @prop:rsurf-fermat-klein-smooth gereğince pürüzsüz, @exr:rsurf-fermat gereğince bağlantılıdır. $f \colon C_d \to \mathbb{P}^1$, $f(x : y : z) = (x : z)$ olsun. $x = z = 0$, $y^d = 0$ olmasını zorunlu kıldığından, $f$, $C_d$'nin her noktasında tanımlıdır. Holomorftur: $z \ne 0$ olan yerde $x/z$ fonksiyonudur, $x \ne 0$ olan yerde ise $\infty$'daki haritada $z/x$'tir.

$(a : 1)$'in üzerindeki lif, $b^d = 1 - a^d$ olan $(a : b : 1)$ noktalarından oluşur. $a^d \ne 1$ ise bunlardan $d$ tane, $a^d = 1$ ise yalnız bir tane, $(a : 0 : 1)$ vardır. $(1 : 0)$'ın üzerindeki lif, $\eta^d = -1$ olan $(1 : \eta : 0)$ noktalarından oluşur ve bunlardan $d$ tane vardır. $a^d = 1$ olan $(a : 0 : 1)$ yakınında $y$ afin koordinatı bir haritadır, çünkü $\partial (x^d + y^d - 1) / \partial x = d a^{d-1} \ne 0$'dır. $x^d - 1 = -y^d$'den, $g(x) = (x^d - 1)/(x - a)$ için $g(a) = d a^{d - 1} \ne 0$ olmak üzere, $x - a = -y^d / g(x)$ elde ederiz. Demek ki $x - a$ bu noktada $d$ mertebesiyle sıfır olur. $f$ dönüşümü $d$ değeri birer kez, öteki bütün değerleri $d$ kez alır.

::: check chk:brc-examples
1. $w = -8$'in $z \mapsto z^3$ altındaki ters görüntülerini bulun ve $w$'nin $0$'ın çevresindeki yarım dönüşünün bunların her birini $\pi / 3$ açısı kadar taşıdığını kontrol edin.
2. $y^2 = x^5 - 1$'in kompakt yüzeyinin, $x$'in hangi değerlerinin üzerinde yalnız bir noktası vardır? $y$ neden $\infty_X$'te bir harita değildir?
3. $x^3 + y^3 = z^3$ Fermat kübiği için $(1 : 0)$'ın üzerindeki üç noktayı ve yalnız bir ters görüntüsü olan üç değeri listeleyin.
:::
