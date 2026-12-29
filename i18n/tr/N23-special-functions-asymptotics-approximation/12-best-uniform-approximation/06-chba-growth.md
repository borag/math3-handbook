---
title: Ekstrem polinomlar
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/06-chba-growth.md
source_hash: "350492ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Aralığın dışında büyüme

Derecesi en çok $n$ olan bir polinom $[-1, 1]$ üzerinde $-1$ ile $1$ arasında olsun. $1.5$ noktasında ne kadar büyük olabilir? $T_n$ [[chebyshev-polynomial|Chebyshev polinomu]] koşulu sağlar ve $n + 1$ tane $\cos \frac{i\pi}{n}$ noktasında dönüşümlü işaretlerle $\pm 1$ değerlerini alır. Aynı dereceden hiçbir polinom bundan daha hızlı büyümez ve aynısı her türev için doğrudur.

::: theorem thm:chba-growth (Aralığın dışında büyüme) {lean="none: Mathlib has the case of real polynomials that are bounded on the whole interval and x ≥ 1, as Polynomial.Chebyshev.eval_iterate_derivative_le_of_forall_abs_le_one; the form here comes with the Lean file of the volume"}
$n \ge 1$ olsun ve $p$, gerçek ya da karmaşık katsayılı, derecesi en çok $n$ olan ve $0 \le i \le n$ olmak üzere $\xi_i = \cos \frac{i\pi}{n}$ noktalarında $|p(\xi_i)| \le 1$'i sağlayan bir polinom olsun. O zaman
$$ |p^{(k)}(x)| \le |T_n^{(k)}(x)| \qquad \text{şu koşulu sağlayan her gerçek } x \text{ için: } |x| \ge 1 \text{, ve her } k \ge 0 . $$
:::

::: proof
$x \ge 1$ ve $k \le n$ olsun. @prop:dual-lagrange gereğince $p = \sum_i p(\xi_i) \, \ell_i$'dir; burada
$$ \ell_i(x) = \prod_{j \ne i} \frac{x - \xi_j}{\xi_i - \xi_j} . $$
$\ell_i$'nin $n$ sıfırı $[-1, 1]$'in farklı noktalarıdır. Rolle teoremi (@thm:rolle) gereğince $\ell_i'$'nün $n - 1$ sıfırı da orada farklı noktalardır ve bu her türev için böyle sürer. Demek ki $\ell_i^{(k)}$'nin 1'in sağında hiç sıfırı yoktur. Orada $\ell_i$'nin baş katsayısının işaretini taşır, 1'de ise bu işareti taşır ya da 0'dır. Bu işaret $(-1)^i$'dir, çünkü $\xi_i - \xi_j < 0$ ancak ve ancak $j < i$ ise doğrudur ve böyle $i$ tane indis vardır. $T_n(\xi_i) = \cos i\pi = (-1)^i$ olduğundan şunu elde ederiz:
$$ |p^{(k)}(x)| \le \sum_{i=0}^n |\ell_i^{(k)}(x)| = \sum_{i=0}^n (-1)^i \ell_i^{(k)}(x) = \sum_{i=0}^n T_n(\xi_i) \, \ell_i^{(k)}(x) = T_n^{(k)}(x) . $$
$x \le -1$ için bunu $p(-x)$ polinomu için kullanırız ve $T_n(-x) = (-1)^n T_n(x)$'ten yararlanırız. $k > n$ için iki taraf da 0'dır.
:::

@fig:chba-growth, $T_5$'i başka üç polinomla karşılaştırıyor.

::: figure fig:chba-growth {fig=n23-chba-growth width=0.9}
$|x| \le 1$ için değerleri $[-1, 1]$ içinde olan dört polinom: $T_5$ (kalın), $T_4$ (kesikli), $T_3$ (noktalı) ve $x^5$ (ince). Aralığın dışında hepsi $-|T_5|$ ile $|T_5|$ arasındaki boyalı bölgede kalır. $x = 1.1$'de dört değer $4.65$, $3.03$, $2.02$ ve $1.61$'dir.
:::

Sınırın ne kadar büyük olduğunu görmek için $x \ge 1$ için $w = x + \sqrt{x^2 - 1}$ koyun. O zaman
$$ T_n(x) = \tfrac12 \big( w^n + w^{-n} \big) . $$ {#eq:chba-growth-formula}
İki taraf da $n = 0$ için 1, $n = 1$ için $x$'tir ve ikisi de $u_{n+1} = 2x u_n - u_{n-1}$'i sağlar, çünkü $w + w^{-1} = 2x$'tir. Demek ki $[-1, 1]$ dışında büyüme $n$'ye göre üsteldir ve tabanı $w$'dur.

::: example ex:chba-extrapolation (Ekstrapolasyon)
Bir $p$ polinomunun derecesi 10 olsun ve $[-1, 1]$ üzerindeki değerlerini en çok $10^{-6}$ hatayla bilelim. $p(1.5)$'i ne kadar iyi biliyoruz? $p$ ile bizim polinomumuzun farkının derecesi en çok 10'dur ve $[-1, 1]$ üzerinde en çok $10^{-6}$'dır. Burada $w = 1.5 + \sqrt{1.25} = 2.618034$ ve $T_{10}(1.5) = 7563.5$'tir. Demek ki $1.5$'teki hata en çok $0.0075635$'tir ve bu gerçekleşebilir. $x = 3$'te çarpan zaten $T_{10}(3) = 22\,619\,537$'dir ve altı basamaktan geriye hiçbir şey kalmaz.
:::

Uç noktada teorem $|p^{(k)}(1)| \le T_n^{(k)}(1)$ verir, örneğin $|p'(1)| \le n^2$. Aralığın içindeki türev için Kısım 13.5'e bakın.

## Kapalı biçimde bir hata

En iyi polinomların kapalı biçimi neredeyse hiçbir fonksiyon için bilinmez. Bir basit kutbu olan fonksiyonlar bir istisnadır. $a > 1$ olsun ve $\rho$ şöyle tanımlansın:
$$ \rho = a - \sqrt{a^2 - 1} , \qquad \text{dolayısıyla} \quad 0 < \rho < 1 , \quad a = \frac{1 + \rho^2}{2 \rho} , \quad a^2 - 1 = \frac{(1 - \rho^2)^2}{4 \rho^2} . $$ {#eq:chba-rho}

::: proposition prop:chba-pole (Bir basit kutup) {lean="none: Mathlib has no theorem on best uniform approximation; the proof comes with the Lean file of the volume"}
$a > 1$, $n \ge 0$ ve $[-1, 1]$ üzerinde $f(x) = \frac{1}{x - a}$ için
$$ E_n(f) = \frac{\rho^n}{a^2 - 1} = \frac{\big( a - \sqrt{a^2 - 1} \big)^n}{a^2 - 1} . $$
:::

::: proof
$|z| = 1$, $z = e^{i\theta}$ ve $x = \cos \theta$ için şöyle olsun:
$$ g(z) = z^n \, \frac{z - \rho}{1 - \rho z} . $$
$|z - \rho| = |z| \, |1 - \rho \bar z| = |1 - \rho z|$'dir, dolayısıyla $|g(z)| = 1$'dir. $\operatorname{Re} g$'nin, bir polinomun hatasının bir katı olduğunu gösteriyoruz.

*Gerçek kısım.* @eq:chba-rho gereğince $(1 - \rho z)(1 - \rho \bar z) = 1 - 2 \rho x + \rho^2 = 2 \rho (a - x)$'tir. Ayrıca $(z - \rho)(1 - \rho \bar z) = z - 2\rho + \rho^2 \bar z$'dir. Demek ki $T_{-1} = T_1$ ile
$$ \operatorname{Re} g(z) = \frac{N(x)}{2 \rho (a - x)} , \qquad N = T_{n+1} - 2 \rho \, T_n + \rho^2 \, T_{n-1} . $$
$w = a + \sqrt{a^2 - 1} = \rho^{-1}$ için @eq:chba-growth-formula formülü $T_k(a) = \frac12 (\rho^k + \rho^{-k})$ verir. Demek ki
$$ N(a) = \tfrac12 \rho^{-n-1} (1 - 2\rho^2 + \rho^4) + \tfrac12 \rho^{n+1} (1 - 2 + 1) = \tfrac12 \rho^{-n-1} (1 - \rho^2)^2 = 2 \rho \cdot \rho^{-n} (a^2 - 1) . $$
$N(x) - N(a)$ polinomunun $x - a$ çarpanı vardır. Demek ki derecesi en çok $n$ olan ve şunu sağlayan gerçek bir $P$ polinomu vardır:
$$ \operatorname{Re} g(z) = P(x) - \frac{\rho^{-n} (a^2 - 1)}{x - a} . $$
$d = \frac{\rho^n}{a^2 - 1}$ ve $p = dP$ olsun. O zaman $f(x) - p(x) = - d \operatorname{Re} g(z)$'dir ve $\lVert f - p \rVert \le d$'dir.

*Alternasyon.* $0 \le \theta \le \pi$ için $\alpha(\theta) \in (-\frac\pi2, \frac\pi2)$, $1 - \rho e^{-i\theta}$'nın argümenti olsun. Süreklidir ve $\alpha(0) = \alpha(\pi) = 0$'dır. $z - \rho = z (1 - \rho \bar z)$ olduğundan, $\varphi(\theta) = (n + 1) \theta + 2 \alpha(\theta)$ ile $g(e^{i\theta}) = e^{i\varphi(\theta)}$'dır. Sürekli $\varphi$ fonksiyonu 0'da 0, $\pi$'de $(n + 1)\pi$'dir. $0 \le k \le n + 1$ için $\theta_k$, $\varphi(\theta) = k\pi$ olan en küçük $\theta$ olsun. Ara değer teoremi gereğince $\theta_0 < \theta_1 < \dots < \theta_{n+1}$'dir. Bu $n + 2$ noktada $\operatorname{Re} g = (-1)^k$'dir. @thm:chba-alternation gereğince $p$ en iyi polinomdur ve $E_n(f) = d$'dir.
:::

::: example ex:chba-pole (İki fonksiyon)
1. $a = \frac54$ için $\sqrt{a^2 - 1} = \frac34$ ve $\rho = \frac12$'dir. Demek ki $E_n = \frac{16}{9} \cdot 2^{-n}$'dir, örneğin $E_1 = 0.888889$, $E_2 = 0.444444$ ve $E_4 = 0.111111$.
2. $f(x) = \frac{1}{1 + 25 x^2}$ olsun. $s = 2x^2 - 1$ ve $a = \frac{27}{25}$ ile $f(x) = \frac{2}{25} \cdot \frac{1}{s + a}$'dır. $s$ yerine $-s$ koymak, ikinci çarpanı, işaret farkıyla, önermedeki fonksiyona dönüştürür. Burada $\rho = \big( \frac{\sqrt{26} - 1}{5} \big)^2$ ve $a^2 - 1 = \frac{104}{625}$'tir. $q$, $s$'ye göre $m$. dereceden en iyi polinom olsun. $x$, 0'dan 1'e giderken $s$, $-1$'den $1$'e gider ve $q(2x^2 - 1)$'in hatası $m + 2$ noktada dönüşümlü işaretlidir. Bunlardan biri $x = 0$'dır, çünkü $s = -1$, ispattaki noktalardan biridir. $-x$ noktalarıyla birlikte işaretleri dönüşümlü $2m + 3$ nokta vardır. Demek ki $q(2x^2 - 1)$, $2m$ ve $2m + 1$ dereceleri için en iyisidir ve
$$ E_{2m}(f) = E_{2m+1}(f) = \frac{25}{52} \Big( \frac{\sqrt{26} - 1}{5} \Big)^{2m} . $$
Bu $E_{10}(f) = 0.0659229$ ve $E_{20}(f) = 0.00903933$ verir. Taban $0.819804$'tür. İki basamak daha kazanmak için derecenin yaklaşık 23 artması gerekir.
:::

$\rho$ hızı, $f$'nin $[-1, 1]$ üzerindeki büyüklüğünden değil, kutbun yerinden gelir. Kısım 13.7 bunu bütün holomorf fonksiyonlar için gösterir.

::: check chk:chba-growth
1. Derecesi en çok 5 olan bir polinom $[0, 2]$ üzerinde $|p| \le 0.01$'i sağlıyor. $|p(2.5)|$ ne kadar büyük olabilir?
2. Formüle göre $\frac{1}{x - a}$ için $E_0$ nedir ve bunu bir bakışta nasıl görürsünüz?
3. @thm:chba-growth içindeki sınır $|x| < 1$ ve $k = 0$ için de doğru mudur?
:::
