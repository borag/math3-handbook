---
title: Büyük mertebeli Bessel fonksiyonları
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/07-sdpt-examples.md
source_hash: "fe93013e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kontur integrali

Bir $n$ tam sayısı ve $x > 0$ için $J_n(x)$, $\exp \big( \frac x2 (t - \frac1t) \big)$'nin Laurent serisinde $t^n$'nin katsayısıdır (@eq:frob-generating). Laurent katsayıları tektir (@prop:laur-uniqueness), dolayısıyla
$$ J_n(x) = \frac{1}{2\pi i} \oint e^{x(t - 1/t)/2} \, t^{-n-1} \, dt $$ {#eq:sdpt-bessel-circle}
Bu integral, merkezi 0 olan bir çember üzerindedir. $t = e^w$ koyarız. Yarıçapı $e^c$ olan çember bir doğru parçası olur ve $\frac12 (t - \frac1t) = \sinh w$'dir:
$$ J_n(x) = \frac{1}{2\pi i} \int_{c - i\pi}^{c + i\pi} e^{x \sinh w - nw} \, dw \qquad (c \in \mathbb{R}) . $$ {#eq:sdpt-bessel-contour}
İntegrand tam fonksiyondur. Demek ki $c - i\pi$'den $c + i\pi$'ye giden herhangi bir yolu alabiliriz.

$x$ ve $n$, sabit bir $\alpha > 0$ için $x = \frac{n}{\cosh\alpha}$ olacak şekilde birlikte büyüsün. O zaman $x < n$'dir. Üs $n f(w)$'dir; burada
$$ f(w) = \frac{\sinh w}{\cosh\alpha} - w , \qquad f'(w) = \frac{\cosh w}{\cosh\alpha} - 1 , $$ {#eq:sdpt-debye-f}
ve $|\operatorname{Im} w| \le \pi$ şeridinde eyer noktaları $\pm\alpha$'dır. @fig:sdpt-debye onları gösteriyor.

::: theorem thm:sdpt-debye (Debye) {lean="none: rests on thm:sdpt-saddle"}
$\alpha > 0$ sabit olsun. Tam sayılar üzerinden $n \to \infty$ iken
$$ J_n \Big( \frac{n}{\cosh\alpha} \Big) = \frac{e^{-n(\alpha - \tanh\alpha)}}{\sqrt{2\pi n \tanh\alpha}} \Big( 1 + O \Big( \frac1n \Big) \Big) . $$ {#eq:sdpt-debye}
:::

::: proof
@eq:sdpt-bessel-contour içinde $c = \alpha$ alırız, dolayısıyla doğru parçası $\alpha$ eyer noktasından $\omega = i$ yönünde geçer. $f(\alpha) = \tanh\alpha - \alpha$ ve $f''(\alpha) = \tanh\alpha > 0$'dır, dolayısıyla $f''(\alpha) \, \omega^2 < 0$'dır. Doğru parçası üzerinde
$$ \operatorname{Re} f(\alpha + i\theta) = \frac{\sinh\alpha \cos\theta}{\cosh\alpha} - \alpha = \tanh\alpha \cos\theta - \alpha , $$
ve bu, $|\theta|$, 0'dan $\pi$'ye büyürken azalır. Demek ki @thm:sdpt-saddle teoreminin bütün koşulları sağlanır. Argümanı $\arg i = \frac\pi2$ yakınında olan kök $i \sqrt{\frac{2\pi}{n \tanh\alpha}}$'dır. $2\pi i$'ye böleriz.
:::

$\alpha > \tanh\alpha$ olduğundan $J_n(x)$ fonksiyonu $x = \frac{n}{\cosh\alpha}$ için üstel olarak küçüktür. $\alpha = 1$ için $J_n$'nin baş terime oranı $n = 10$ için $0.97389$, $n = 40$ için $0.99268$ ve $n = 100$ için $0.99699$'dur. $x > n$ için eyer noktaları, $x = \frac{n}{\cos\beta}$ olmak üzere $\pm i\beta$'dır. O zaman yola ikisi de gerekir ve $J_n(x)$ salınır (@exr:sdpt-debye-oscillating).

::: figure fig:sdpt-debye {fig=n23-sdpt-debye width=1}
$w$ düzleminde $J_n(n/\cosh\alpha)$ için en dik iniş yolları; soldan sağa $\alpha = 1.2$, $0.5$ ve $0$. Noktalar $\pm\alpha$ eyer noktalarıdır. $\alpha > 0$ için yol gerçek ekseni $\alpha$'da dik açıyla keser. $\alpha = 0$ için iki eyer noktası buluşur ve yolun, yönleri $e^{\pm i\pi/3}$ olan bir köşesi vardır.
:::

## Buluşan iki eyer noktası

@eq:sdpt-debye içinde $\tanh\alpha$ çarpanı paydadadır, dolayısıyla formül $\alpha \to 0$ için geçerliliğini yitirir. $\alpha = 0$'da, yani $x = n$'de, $\pm\alpha$ eyer noktaları buluşur. O zaman $f(w) = \sinh w - w = \frac{w^3}6 + \cdots$ için $f'(0) = f''(0) = 0$'dır ve integral, $\mathrm{Ai}(0)$'ınkine benzer.

::: proposition prop:sdpt-cauchy-bessel ($J_n(n)$ için Cauchy formülü) {lean="none: Mathlib has no Bessel functions"}
$n \to \infty$ iken
$$ J_n(n) = \frac{2^{1/3}}{3^{2/3} \, \Gamma(2/3)} \, n^{-1/3} \, \big( 1 + O(n^{-2/3}) \big) . $$ {#eq:sdpt-cauchy-bessel}
:::

::: proof
*Yol.* @eq:sdpt-bessel-contour içinde $c = \frac{\pi}{\sqrt3}$ alırız. $P$ yolu $c - i\pi$'den doğruca 0'a ve 0'dan doğruca $c + i\pi$'ye gider. Bu iki doğru parçası $e^{\mp i\pi/3}$ yönlerindeki ışınların üzerindedir ve uzunlukları $R = \frac{2\pi}{\sqrt3}$'tür. Demek ki $J_n(n) = \frac{1}{2\pi i} \int_P e^{n(\sinh w - w)} \, dw$'dir.

*Yol üzerinde bir sınır.* Şunu sağlayan bir $\kappa > 0$ bulunduğunu gösteriyoruz:
$$ \operatorname{Re} (\sinh w - w) \le -\kappa \, |w|^3 \qquad (w \in P) . $$ {#eq:sdpt-cubic-bound}
$0 < a \le \frac{\pi}{\sqrt3}$ ve $|b| = \sqrt3 \, a$ ile $w = a + ib$ olsun. $\cos b \le 0$ ise $\sinh a \cos b - a < 0$'dır. $|b| < \frac\pi2$ ise, $(2k+1)! \ge 6^k k!$'den çıkan $\sinh a \le a e^{a^2/6}$ ve $\cos b \le e^{-b^2/2}$ sınırlarını kullanırız. Bunlar $\sinh a \cos b \le a e^{a^2/6 - 3a^2/2} < a$ verir. Demek ki @eq:sdpt-cubic-bound eşitsizliğinin sol tarafı $P$ üzerinde, 0 dışında, negatiftir. $|w|^3$'e bölündüğünde $w \ne 0$ için süreklidir ve 0'da $-\frac16$'ya yakınsar. Demek ki $P$ üzerinde negatif bir $-\kappa$ maksimumu vardır ve $\kappa \le \frac16$'dır.

*Karşılaştırma.* $\sinh w - w - \frac{w^3}6$ fonksiyonu $P$ üzerinde $O(|w|^5)$'tir ve orada $\operatorname{Re} \frac{w^3}6 = -\frac{|w|^3}6$'dır. Karmaşık $u, v$ için $|e^u - e^v| \le |u - v| \, \max(|e^u|, |e^v|)$'dir. Demek ki bir $K$ sabitiyle
$$ \Big| \int_P e^{n(\sinh w - w)} \, dw - \int_P e^{nw^3/6} \, dw \Big| \le 2 K n \int_0^\infty r^5 e^{-n\kappa r^3} \, dr = \frac{2K}{3\kappa^2 n} . $$
$P$'yi ışınların tamamına, yani @prop:sdpt-airy-integral içindeki $C$ yoluna genişletirsek ikinci integral üstel olarak küçük bir miktar değişir.

*Ana terim.* $w = (2/n)^{1/3} \, t$ ile $\frac{nw^3}6 = \frac{t^3}3$'tür, dolayısıyla
$$ \frac{1}{2\pi i} \int_C e^{nw^3/6} \, dw = \Big( \frac2n \Big)^{1/3} \mathrm{Ai}(0) , \qquad \mathrm{Ai}(0) = \frac{3^{-2/3}}{\Gamma(2/3)} . $$
Demek ki $J_n(n) = (2/n)^{1/3} \, \mathrm{Ai}(0) + O(\frac1n)$'dir ve bu, @eq:sdpt-cauchy-bessel formülüdür.
:::

| $n$ | $1$ | $10$ | $100$ | limit |
| --- | --- | --- | --- | --- |
| $n^{1/3} J_n(n)$ | $0.4400506$ | $0.4470153$ | $0.4472945$ | $0.4473073$ |

$O(n^{-2/3})$ hatası doğrudur, ama en iyisi değildir. Sonraki terim $\frac{nw^5}{120}$'den gelir. $\int_C t^5 e^{t^3/3} \, dt$'yi içerir ve bu 0'dır, çünkü $t^5 \, dt$'nin değerleri iki ışın üzerinde aynıdır. Demek ki bağıl hata $O(n^{-4/3})$'tür. Tablo bununla uyuşur: $n = 10$'dan $n = 100$'e hata yaklaşık $\frac1{23}$'üne iner; burada $23 \approx 10^{4/3}$'tür.

## Bir kontur integralinden Stirling formülü

::: example ex:sdpt-stirling-contour (Stirling formülüne üçüncü yol)
$x > 1$ için @eq:gmfn-vertical içinde $a = s = x$ alır ve yeni değişken için $s = 1 + i\tau$ yazarız:
$$ \frac{1}{\Gamma(x)} = \frac{x^{1-x}}{2\pi i} \int_{\operatorname{Re} s = 1} e^{x(s - \operatorname{Log} s)} \, ds . $$ {#eq:sdpt-stirling-contour}
Burada $f(s) = s - \operatorname{Log} s$ için $f'(s) = 1 - \frac1s$'dir, dolayısıyla eyer noktası 1'dir ve $f(1) = 1$, $f''(1) = 1$'dir. Doğru üzerinde $\operatorname{Re} f = 1 - \frac12 \ln(1 + \tau^2)$, $s = 1$'de en büyüktür ve $e^{2 \operatorname{Re} f}$ integrallenebilirdir. Demek ki $\omega = i$ ile @thm:sdpt-saddle şunu verir:
$$ \frac{1}{\Gamma(x)} = \frac{x^{1-x} e^x}{2\pi i} \cdot i \sqrt{\frac{2\pi}{x}} \; \Big( 1 + O \Big( \frac1x \Big) \Big) = \sqrt{\frac{x}{2\pi}} \; \frac{e^x}{x^x} \Big( 1 + O \Big( \frac1x \Big) \Big) . $$
$s = e^z$ ile $f$ fonksiyonu $e^z - z$ olur. En dik iniş yolu @ex:sdpt-exp-paths içindeki eğridir. $s$ düzleminde bu, Hankel integralindeki (@thm:gmfn-hankel) gibi, negatif eksenin çevresinde bir ilmektir. $\varphi = -f$ ile, yani $\varphi_2 = -1$, $\varphi_3 = 2$ ve $\varphi_4 = -6$ ile, $A$'nın formülü $A = \frac68 - \frac{20}{24} = -\frac1{12}$ verir. Bu doğrudur, çünkü burada $\frac1\Gamma$'yı açıyoruz.
:::

::: check chk:sdpt-examples
1. Yol @eq:sdpt-debye-f içindeki hangi eyer noktasından geçmez ve orada $\operatorname{Re} f$ nedir?
2. $J_{100}(50)$'nin büyüklüğü nedir? @eq:sdpt-debye formülünü kullanın.
3. @prop:sdpt-cauchy-bessel önermesinin ispatı neden 0'dan geçen düşey doğru parçasını almaz?
:::
