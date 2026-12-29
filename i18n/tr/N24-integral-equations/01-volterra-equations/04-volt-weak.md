---
title: Zayıf tekilliği olan çekirdekler
source: content/N24-integral-equations/01-volterra-equations/04-volt-weak.md
source_hash: "7779281a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Fizikte karşılaşılan birçok çekirdek köşegenin yakınında sınırlı değildir. Tipik bir örnek, ısı uzun bir çubuğun ucundan geçerken ortaya çıkan $\frac{1}{\sqrt{t - s}}$'dir. $t$'den önceki son anın ağırlığı büyüktür, ama ağırlığın integrali sonludur.

::: definition def:volt-weak (Zayıf tekillik) {lean="none: Mathlib has no Volterra equations"}
$0 < \beta < 1$ ve $\Delta$ üzerinde sürekli bir $m$ fonksiyonu ile
$$ k(t, s) = m(t, s) \, (t - s)^{\beta - 1} , \qquad 0 \le s < t \le T , $$ {#eq:volt-weak-kernel}
fonksiyonuna **zayıf tekilliği olan Volterra çekirdeği** (Volterra kernel with a weak singularity) denir. $|m|$'nin en büyük değerine $M$ deriz.
:::

Başlıca aracımız bir integraldir. $\alpha, \beta > 0$ ve $s < t$ için $x = s + (t - s)\tau$ değişken değiştirmesi şunu verir:
$$ \int_s^t (t - x)^{\alpha - 1} (x - s)^{\beta - 1} \, dx = B(\alpha, \beta) \, (t - s)^{\alpha + \beta - 1} = \frac{\Gamma(\alpha) \Gamma(\beta)}{\Gamma(\alpha + \beta)} \, (t - s)^{\alpha + \beta - 1} $$ {#eq:volt-beta-integral}
Son eşitlik @prop:gz-beta-gamma gereğincedir. Demek ki zayıf bir tekilliği kendisiyle bileştirirsek zayıflar ve yeterince çok adımdan sonra ortadan kalkar.

::: lemma lem:volt-weak-composition (Zayıf tekilliklerle bileşke) {lean="none: Mathlib has no composition of kernels on a triangle"}
$\alpha, \beta > 0$ olsun, $m_1$ ve $m_2$, $\Delta$ üzerinde sürekli olsun ve $s < t$ için $a = m_1 \cdot (t - s)^{\alpha - 1}$ ve $b = m_2 \cdot (t - s)^{\beta - 1}$ olsun. O zaman $\Delta$ üzerinde sürekli bir $m_3$ fonksiyonuyla $a \circ b = m_3 \cdot (t - s)^{\alpha + \beta - 1}$'dir. Çekirdekleri $a$ ve $b$ olan $A$ ve $B$ operatörleri $L^1(0, T)$ üzerinde sınırlıdır, $C[0, T]$'yi kendi içine gönderir ve $AB$'nin çekirdeği $a \circ b$'dir. Böyle üç çekirdeğin bileşkesi birleşmelidir.
:::

::: proof
Yukarıdaki değişken değiştirmesi $a \circ b = m_3 \cdot (t - s)^{\alpha + \beta - 1}$ verir; burada
$$ m_3(t, s) = \int_0^1 m_1 \big( t, s + (t - s) \tau \big) \, m_2 \big( s + (t - s) \tau, s \big) \, (1 - \tau)^{\alpha - 1} \tau^{\beta - 1} \, d\tau . $$ {#eq:volt-weak-factor}
İçindeki $m_1 m_2$ çarpımı $(t, s, \tau)$'ya göre düzgün süreklidir ve ağırlık integrallenebilirdir. Demek ki $m_3$, köşegen dahil, $\Delta$ üzerinde süreklidir.

$u \in L^1(0, T)$ için Tonelli teoremi şunu verir:
$$ \int_0^T \int_0^t |a(t, s)| |u(s)| \, ds \, dt = \int_0^T |u(s)| \int_s^T |a(t, s)| \, dt \, ds \le \frac{T^\alpha \max |m_1|}{\alpha} \, \lVert u \rVert_1 . $$
Demek ki $(Au)(t)$ hemen her $t$ için vardır ve $A$ sınırlıdır. $u \in C[0, T]$ için $s = t\tau$ değişken değiştirmesi $(Au)(t) = t^\alpha \int_0^1 m_1(t, t\tau) \, u(t\tau) \, (1 - \tau)^{\alpha - 1} \, d\tau$ verir ve bu, $[0, T]$ üzerinde süreklidir. Her yerde mutlak değer alırsak $ABu$, $A$ ve $B$ için bulunan sınır gereğince hemen her yerde sonludur. Demek ki Fubini teoremi, @lem:volt-composition lemmasındaki gibi, integrallerin sırasını değiştirmemize izin verir. Bir $s < t$ noktasında birleşme özelliği de aynı biçimde çıkar, çünkü mutlak değerlerle alınan üç katlı integral @eq:volt-beta-integral gereğince sonludur.
:::

::: theorem thm:volt-weak-resolvent (Zayıf tekilliği olan çekirdekler) {lean="none: Mathlib has no Volterra equations"}
$k$, $0 < \beta < 1$ ile @eq:volt-weak-kernel içindeki gibi olsun ve $k_1 = k$ ve $k_{n+1} = k \circ k_n$ olsun.

1. $s < t$ ve $n \ge 1$ için
$$ |k_n(t, s)| \le \frac{(M \Gamma(\beta))^n}{\Gamma(n\beta)} \, (t - s)^{n\beta - 1} , $$ {#eq:volt-weak-bound}
ve $\Delta$ üzerinde sürekli bir $m_n$ fonksiyonuyla $k_n = m_n \cdot (t - s)^{n\beta - 1}$'dir. Demek ki $n\beta \ge 1$ ise $k_n$, $\Delta$ üzerinde süreklidir.
2. $r = \sum_{n=1}^\infty k_n$ serisi $s < t$ için yakınsar ve $\Delta$ üzerinde sürekli bir $\rho$ fonksiyonuyla $r = \rho \cdot (t - s)^{\beta - 1}$'dir. Ayrıca $s < t$ için $r = k + k \circ r = k + r \circ k$'dir.
3. $R$, çekirdeği $r$ olan operatör olsun. $g \in C[0, T]$ için $u = g + Ku$ denkleminin $C[0, T]$'de tam olarak bir çözümü vardır. $g \in L^1(0, T)$ için ise $L^1(0, T)$'de tam olarak bir çözümü vardır. Her iki durumda da çözüm $u = g + Rg$'dir.
:::

::: proof
*Madde 1.* @lem:volt-weak-composition ve tümevarım gereğince, $m_n$ sürekli olmak üzere $k_n = m_n \cdot (t-s)^{n\beta - 1}$'dir. $n\beta > 1$ için $(t - s)^{n\beta - 1}$ fonksiyonu $\Delta$ üzerinde süreklidir, $n\beta = 1$ için ise sabittir, dolayısıyla $\{s < t\}$ üzerinde $k_n = m_n$'dir ve $m_n$ onun sürekli genişlemesidir. Sınır $n = 1$ için doğrudur. $n$ için geçerliyse @eq:volt-beta-integral şunu verir:
$$ |k_{n+1}(t, s)| \le M \, \frac{(M \Gamma(\beta))^n}{\Gamma(n\beta)} \cdot \frac{\Gamma(\beta) \Gamma(n\beta)}{\Gamma((n+1)\beta)} \, (t - s)^{(n+1)\beta - 1} , $$
ve bu, $n + 1$ için olan sınırdır.

*Madde 2.* $c_n = (M\Gamma(\beta))^n / \Gamma(n\beta)$ koyun. @eq:volt-weak-bound gereğince $\{s < t\}$ üzerinde, süreklilik gereğince de $\Delta$ üzerinde $|m_n| \le c_n$'dir. $M > 0$ alabiliriz. $\frac{c_{n+1}}{c_n} = M \, B(n\beta, \beta) = M \int_0^1 \tau^{n\beta - 1} (1 - \tau)^{\beta - 1} \, d\tau$ oranı, $n \to \infty$ iken baskın yakınsaklık gereğince 0'a yakınsar. Demek ki $\sum c_n x^n$ her $x > 0$ için yakınsar. Şu serinin
$$ \rho(t, s) = \sum_{n=1}^\infty m_n(t, s) \, (t - s)^{(n-1)\beta} $$
terimlerinin büyüklüğü en çok $c_n T^{(n-1)\beta}$'dır. Demek ki seri $\Delta$ üzerinde düzgün yakınsar ve $\rho$ süreklidir. $r$'yi elde etmek için $(t - s)^{\beta - 1}$ ile çarpın. Sabit $s < t$ için $\int_s^t |k(t, x)| |k_n(x, s)| \, dx$ integralleri en çok $c_{n+1} (t - s)^{(n+1)\beta - 1}$'dir ve bunların toplamı sonludur. Demek ki terim terim integral alabiliriz ve $k \circ r = \sum k_{n+1} = r - k$'dir. Birleşme özelliği gereğince $k_n \circ k = k_{n+1}$'dir, dolayısıyla aynı biçimde $r \circ k = r - k$'dir.

*Madde 3.* $k$ ve $r$ çekirdekleri @lem:volt-weak-composition lemmasının hipotezlerini $\beta$ üssüyle sağlar. Demek ki $K$ ve $R$, $L^1(0, T)$ üzerinde sınırlıdır ve $C[0, T]$'yi kendi içine gönderir. Artık @thm:volt-resolvent teoreminin 2. ve 3. maddelerinin ispatı hiç değişmeden işler.
:::

@fig:volt-weak bir örnek gösterir.

::: figure fig:volt-weak {fig=n24-volt-weak width=0.72}
$t - s$'nin fonksiyonları olarak $k(t, s) = \frac{1}{\sqrt{\pi (t - s)}}$'nin yinelenmiş çekirdekleri. Burada $\beta = \frac12$'dir ve $k_2 = 1$, kapalı üçgen üzerinde sürekli olan ilk çekirdektir.
:::

## Mittag-Leffler fonksiyonu

Sabit bir $m \ge 0$ için @eq:volt-weak-bound sınırı bir eşitliğe dönüşür ve serinin bir adı vardır.

::: definition def:volt-mittag-leffler (Mittag-Leffler fonksiyonu) {lean="none: Mathlib does not have this function"}
$\beta > 0$ için **Mittag-Leffler fonksiyonu** (Mittag-Leffler function) şudur:
$$ E_\beta(z) = \sum_{n=0}^\infty \frac{z^n}{\Gamma(n\beta + 1)} , \qquad z \in \mathbb{C} . $$ {#eq:volt-mittag-leffler}
:::

Seri, son ispattaki gibi iki terimin oranı gereğince, her $z$ için yakınsar. Demek ki $E_\beta$ bir tam fonksiyondur. $\beta = 1$ için $E_1(z) = e^z$'dir.

::: proposition prop:volt-mittag-leffler (Kuvvet çekirdekli denklem) {lean="none: Mathlib does not have the function of Mittag-Leffler"}
$0 < \beta \le 1$ ve $\lambda \in \mathbb{C}$ olsun.

1. $k(t, s) = \frac{\lambda}{\Gamma(\beta)} (t - s)^{\beta - 1}$ çekirdeğinin yinelenmiş çekirdekleri $k_n(t, s) = \frac{\lambda^n}{\Gamma(n\beta)} (t - s)^{n\beta - 1}$'dir. Şu denklemin
$$ u(t) = 1 + \frac{\lambda}{\Gamma(\beta)} \int_0^t (t - s)^{\beta - 1} u(s) \, ds $$ {#eq:volt-power-equation}
$C[0, T]$'deki çözümü $u(t) = E_\beta(\lambda t^\beta)$'dır.
2. Her $z \in \mathbb{C}$ için
$$ E_{1/2}(z) = e^{z^2} \Big( 1 + \frac{2}{\sqrt\pi} \int_0^z e^{-w^2} \, dw \Big) . $$ {#eq:volt-half}
$\beta = \frac12$ ve $\lambda = -1$ için @eq:volt-power-equation denkleminin çözümü $u(t) = e^t \operatorname{erfc}(\sqrt t)$'dir; burada $\operatorname{erfc}(x) = \frac{2}{\sqrt\pi} \int_x^\infty e^{-w^2} \, dw$'dir.
:::

::: proof
*Madde 1.* $k_n$ için formül, $\alpha = \beta$ ile ve $\beta$'nın yerine $n\beta$ konarak @eq:volt-beta-integral eşitliğinden tümevarımla çıkar. @thm:volt-weak-resolvent, $\beta = 1$ için ise @thm:volt-resolvent gereğince çözüm şudur:
$$ u(t) = 1 + \sum_{n=1}^\infty \frac{\lambda^n}{\Gamma(n\beta)} \int_0^t (t - s)^{n\beta - 1} \, ds = 1 + \sum_{n=1}^\infty \frac{\lambda^n t^{n\beta}}{n\beta \, \Gamma(n\beta)} = E_\beta(\lambda t^\beta) . $$
Terim terim integral alabiliriz, çünkü mutlak değerlerin toplamının integrali sonludur.

*Madde 2.* $E_{1/2}(z)$'nin $n = 2j$ olan terimleri $z^{2j}/j!$'dir ve toplamları $e^{z^2}$'dir. $F(z) = \sum_{j=0}^\infty z^{2j+1} / \Gamma(j + \frac32)$ öteki terimlerin toplamı olsun. $(2j + 1)/\Gamma(j + \frac32) = 2/\Gamma(j + \frac12)$ olduğundan
$$ F'(z) = \sum_{j=0}^\infty \frac{2 z^{2j}}{\Gamma(j + \frac12)} = \frac{2}{\sqrt\pi} + 2z \sum_{j=1}^\infty \frac{z^{2j-1}}{\Gamma(j + \frac12)} = \frac{2}{\sqrt\pi} + 2z F(z) . $$
Demek ki $(e^{-z^2} F(z))' = \frac{2}{\sqrt\pi} e^{-z^2}$'dir. $F(0) = 0$ olduğundan bu, $F(z) = e^{z^2} \frac{2}{\sqrt\pi} \int_0^z e^{-w^2} \, dw$ verir ve @eq:volt-half ispatlanmış olur. $z = -\sqrt t$'de ayraç $1 - \frac{2}{\sqrt\pi} \int_0^{\sqrt t} e^{-w^2} \, dw = \operatorname{erfc}(\sqrt t)$'dir, çünkü $\int_0^\infty e^{-w^2} \, dw = \frac{\sqrt\pi}{2}$'dir.
:::

::: example ex:volt-erfc (Teğeti düşey olan bir çözüm)
$u(t) = 1 - \int_0^t \frac{u(s)}{\sqrt{\pi (t - s)}} \, ds$ denkleminin çözümü $u(t) = E_{1/2}(-\sqrt t) = e^t \operatorname{erfc}(\sqrt t)$'dir.

| $t$ | 0.1 | 1 | 4 |
| --- | --- | --- | --- |
| $E_{1/2}(-t^{1/2})$ | 0.7236 | 0.4276 | 0.2554 |
| $E_{3/4}(-t^{3/4})$ | 0.8283 | 0.3931 | 0.1351 |
| $E_1(-t) = e^{-t}$ | 0.9048 | 0.3679 | 0.0183 |

İki şey yenidir. Seri $u(t) = 1 - \frac{2 \sqrt t}{\sqrt\pi} + t - \cdots$ ile başlar. Demek ki $g = 1$'in her mertebeden türevi olduğu hâlde $t \to 0$ iken $u'(t) \to -\infty$'dur. Ayrıca @fig:volt-mittag ile gösterildiği gibi $u$ 0'a yavaş yakınsar.
:::

::: figure fig:volt-mittag {fig=n24-volt-mittag width=0.72}
$\beta = \frac12, \frac34$ ve $1$ için, $\lambda = -1$ olan @eq:volt-power-equation denkleminin $E_\beta(-t^\beta)$ çözümleri.
:::

::: check chk:volt-weak
1. $\beta = \frac13$ olsun. @eq:volt-weak-kernel çekirdeğinin hangi yinelenmiş çekirdekleri, $m$'nin her seçimi için $\{s < t\}$ üzerinde sınırlıdır?
2. @eq:volt-power-equation denkleminin çözümü için $\lim_{t \to 0} (u(t) - 1)/t^\beta$ limitini bulun.
3. @prop:volt-mittag-leffler önermesindeki $k_n$ formülü her $\beta > 0$ için geçerlidir. $\beta = 2$ ve $\lambda = -1$ için $k_1$ ve $r$ nedir?
:::
