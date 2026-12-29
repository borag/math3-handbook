---
title: "Ne kadarı yitirilir"
source: content/N24-integral-equations/04-abel-radon/03-abeq-loss.md
source_hash: "e9f9af03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinci tür bir denklemi çözdüğümüzde $f$ verisindeki bir hata büyür. $\int_0^t u(s) \, ds = f(t)$ için çözüm $f'$'dür ve $f$'deki bir $\varepsilon \sin nt$ hatası $u$'da $\varepsilon n \cos nt$ olur. Abel denklemi 1 mertebeli değil, $1 - \alpha$ mertebeli bir integral içerir. Demek ki $n^{1 - \alpha}$ çarpanını bekleriz. Bu kısım ifadeyi iki yolla kesinleştirir: $J^\beta u$'nun pürüzsüzlüğüyle ve tekil değerlerle.

::: proposition prop:abeq-smoothing (β mertebeli bir integralin kazandırdığı) {lean="none: Mathlib has no integral of fractional order"}
$0 < \beta < 1$, $T = 1$ ve $v = J^\beta u$ olsun.

1. $u \in L^2(0, 1)$ ve $0 < h < 1$ için şu geçerlidir:
$$ \Big( \int_0^{1 - h} |v(t + h) - v(t)|^2 \, dt \Big)^{1/2} \le \frac{2 h^\beta}{\Gamma(\beta + 1)} \, \lVert u \rVert_2 . $$ {#eq:abeq-square-modulus}
2. $\gamma > 0$, $\gamma + \beta < 1$, $[0, 1]$ üzerinde $|u(t) - u(s)| \le M |t - s|^\gamma$ ve $u(0) = 0$ olsun. O zaman $0 \le t < t + h \le 1$ için $|v(t + h) - v(t)| \le c M h^{\gamma + \beta}$'dır. $c$ sayısı yalnızca $\beta$ ve $\gamma$'ya bağlıdır.
:::

::: proof
*Madde 1.* $u$'yu 0 ile $\mathbb{R}$'ye genişletin ve $x > 0$ için $k(x) = \frac{x^{\beta - 1}}{\Gamma(\beta)}$, $x \le 0$ için $k(x) = 0$ olsun. $0 < t < 1 - h$ için, $d(x) = k(x + h) - k(x)$ ile, $v(t + h) - v(t) = (d * u)(t)$'dir. $k$ fonksiyonu $\mathbb{R}$ üzerinde integrallenebilir değildir, ama $x^{\beta - 1}$ azaldığından $d$ integrallenebilirdir:
$$ \lVert d \rVert_1 = \frac{1}{\Gamma(\beta)} \bigg( \int_{-h}^0 (x + h)^{\beta - 1} \, dx + \int_0^\infty \big( x^{\beta - 1} - (x + h)^{\beta - 1} \big) \, dx \bigg) = \frac{1}{\Gamma(\beta)} \Big( \frac{h^\beta}{\beta} + \frac{h^\beta}{\beta} \Big) . $$
İkinci integral için $A \to \infty$ iken $\frac1\beta (A^\beta - (A + h)^\beta + h^\beta)$'nın limitini alın. Young eşitsizliği (@prop:lsp-young-convolution) gereğince $\lVert d * u \rVert_2 \le \lVert d \rVert_1 \lVert u \rVert_2$'dir ve $\Gamma(\beta) \beta = \Gamma(\beta + 1)$'dir.

*Madde 2.* $r = t - s$ ile $\Gamma(\beta) v(t) = \int_0^t r^{\beta - 1} u(t - r) \, dr$ ve $\Gamma(\beta) v(t + h) = \int_{-h}^t (r + h)^{\beta - 1} u(t - r) \, dr$'dir. $u(t - r) = u(t) + w(r)$ yazın; o zaman $|w(r)| \le M |r|^\gamma$'dır. Bu durumda $\Gamma(\beta) (v(t + h) - v(t))$ üç terimin toplamıdır:
$$ u(t) \, \frac{(t + h)^\beta - t^\beta}{\beta} + \int_{-h}^0 (r + h)^{\beta - 1} w(r) \, dr - \int_0^t \big( r^{\beta - 1} - (r + h)^{\beta - 1} \big) w(r) \, dr . $$
İkinci terimin büyüklüğü en çok $M h^\gamma \cdot \frac{h^\beta}{\beta}$'dır. Üçüncüde $r = h\rho$ alın. Büyüklüğü, $C = \int_0^\infty (\rho^{\beta - 1} - (\rho + 1)^{\beta - 1}) \, \rho^\gamma \, d\rho$ ile, en çok $C M h^{\gamma + \beta}$'dır. Büyük $\rho$ için integralin altındaki fonksiyon en çok $(1 - \beta) \rho^{\beta + \gamma - 2}$'dir ve $\beta + \gamma < 1$'dir, dolayısıyla $C$ sonludur.

Birinci terim için, $u(0) = 0$ olduğundan $|u(t)| \le M t^\gamma$'dır. $t \le h$ ise $(t + h)^\beta - t^\beta \le h^\beta$'dır ve terim en çok $\frac{M}{\beta} h^{\gamma + \beta}$'dır. $t > h$ ise $(t + h)^\beta - t^\beta \le \beta h t^{\beta - 1}$'dir ve $\gamma + \beta - 1$ üssü negatif olduğundan terim en çok $M h t^{\gamma + \beta - 1} \le M h^{\gamma + \beta}$'dır. Demek ki $c = \frac{1}{\Gamma(\beta)} \big( \frac2\beta + C \big)$ yeterince büyüktür.
:::

Demek ki $J^\beta$, bir Hölder koşulunun üssüne $\beta$ ekler. $u(0) = 0$ koşulu atılamaz: $J^\beta 1$, $t^\beta$'nın bir katıdır ve 0'ın yakınında üssü yalnızca $\beta$'dır.

## Tekil değerler

Kompakt bir operatörün tekil değerleri, bir fonksiyonun her yönde ne kadarının kaldığını söyler (@def:cst-singular-values). $L^2(0, 1)$ üzerinde $J^1 = V$ için bunlar @prop:cst-volterra-norm gereğince $s_n(V) = \frac{1}{(n - \frac12) \pi}$'dir. Sıradaki teorem, $J^\beta$'nın bu dizinin $\beta$ kuvveti gibi davrandığını söyler.

::: theorem thm:abeq-singular-values (β mertebeli integralin tekil değerleri) {lean="none: Mathlib has no singular values of compact operators"}
$0 < \beta \le 1$ olsun. $L^2(0, 1)$ üzerindeki $J^\beta$ operatörü kompakttır ve şu eşitsizlikleri sağlayan $c_1, c_2 > 0$ sayıları vardır:
$$ c_1 n^{-\beta} \le s_n(J^\beta) \le c_2 n^{-\beta} \qquad \text{şunların hepsi için: } n \ge 1 . $$ {#eq:abeq-singular-bounds}
$c_2 = \frac{2^{1 + \beta}}{\Gamma(1 + \beta)}$ alınabilir. $\beta < 1$ için $c_1 = \frac{2^{\beta - 3} \, \Gamma(2 - \beta)}{\pi}$, $\beta = 1$ için $c_1 = \frac1\pi$ alınabilir.
:::

İspat, @lem:hske-approximation-numbers lemmasından iki olgu gerektirir. Madde 1, $s_{N + 1}(A)$'nın, rankı en çok $N$ olan bütün $F$ operatörleri üzerinden $\lVert A - F \rVert$'nin en küçük değeri olduğunu söyler. Madde 3, $m = n - 1$ ile ve $n$'nin yerinde $n - 1$ ile, $s_{2n - 1}(AB) \le s_n(A) \, s_n(B)$ verir.

::: proof
$\beta = 1$ için iki sınır da, $n \le 2n - 1 \le 2n$ olduğundan, $s_n(V) = \frac{2}{(2n - 1)\pi}$'den çıkar. $0 < \beta < 1$ olsun.

*Üst sınır.* $J^\beta$'nın çekirdeğinin $(0, 1)$ üzerinden integrali $\frac{1}{\Gamma(\beta + 1)}$'dir, dolayısıyla Young eşitsizliği $s_1(J^\beta) = \lVert J^\beta \rVert \le \frac{1}{\Gamma(\beta + 1)}$ verir. $(0, 1)$'i $\frac1N$ uzunluğunda $N$ tane $I_j$ aralığına bölün ve $P_N v$, her aralıkta $v$'nin ortalamasını alan basamak fonksiyonu olsun. $P_N$ operatörünün rankı $N$'dir. $I_j$ üzerinde, ortalaması $m$ olan bir $v$ fonksiyonu için, karenin açılımından görüldüğü gibi, şu geçerlidir:
$$ \int_{I_j} |v - m|^2 = \frac N2 \int_{I_j} \! \int_{I_j} |v(t) - v(x)|^2 \, dx \, dt , $$
$v = J^\beta u$ olsun ve $j$ üzerinden toplayın. Bir aralığın iki noktası arasındaki uzaklık $\frac1N$'den küçüktür, dolayısıyla @eq:abeq-square-modulus gereğince şu geçerlidir:
$$ \lVert v - P_N v \rVert_2^2 \le N \int_0^{1/N} \! \int_0^{1 - h} |v(t + h) - v(t)|^2 \, dt \, dh \le \frac{4N \lVert u \rVert_2^2}{\Gamma(\beta + 1)^2} \int_0^{1/N} h^{2\beta} \, dh = \frac{4 \lVert u \rVert_2^2}{\Gamma(\beta + 1)^2} \cdot \frac{N^{-2\beta}}{2\beta + 1} . $$
Demek ki $\lVert J^\beta - P_N J^\beta \rVert \le \frac{2}{\Gamma(\beta + 1)} N^{-\beta}$'dır. Buna göre $J^\beta$ sonlu ranklı operatörlerin bir limitidir ve kompakttır (@prop:fred-ideal). @lem:hske-approximation-numbers lemmasının 1. maddesi gereğince $s_{N + 1}(J^\beta) \le \frac{2}{\Gamma(\beta + 1)} N^{-\beta}$'dır. $n \ge 2$ için $N = n - 1 \ge \frac n2$ alın ve $s_n(J^\beta) \le c_2 n^{-\beta}$ elde edin. $n = 1$ için bunu zaten biliyoruz.

*Alt sınır.* Üst sınırı $(0, 1)$ içindeki her üs için, dolayısıyla $1 - \beta$ için de ispatladık. @eq:abeq-semigroup gereğince $V = J^\beta J^{1 - \beta}$'dır ve @lem:hske-approximation-numbers lemmasının 3. maddesi şunu verir:
$$ \frac{1}{2\pi n} \le \frac{2}{(4n - 3)\pi} = s_{2n - 1}(V) \le s_n(J^\beta) \, s_n(J^{1 - \beta}) \le s_n(J^\beta) \cdot \frac{2^{2 - \beta}}{\Gamma(2 - \beta)} \, n^{\beta - 1} . $$
Son iki çarpana bölün.
:::

Alt sınırın ispatı kısadır, çünkü onu $J^{1 - \beta}$ için üst sınır ve $V$'nin bilinen tekil değerleri verir.

Teoremin sabitleri en iyi sabitler değildir. Kesin limit bilinir: $n \to \infty$ iken $n^\beta s_n(J^\beta) \to \pi^{-\beta}$'dır. Bunu ispatsız veriyoruz; $\beta \le \frac12$ için [@dostanic1993], bütün mertebeler için [@vugorenflo1995] kaynağına bakın. `examples/N24/abel` içindeki `SingularValues` programı sayıları, $J^\beta$'nın Legendre polinomlarıyla yazılan bir matrisinden hesaplar. Onları @fig:abeq-singular gösterir.

| $n$ | 1 | 2 | 4 | 8 | 16 | 32 |
| --- | --- | --- | --- | --- | --- | --- |
| $s_n(V)$ | 0.6366 | 0.2122 | 0.0909 | 0.0424 | 0.0205 | 0.0101 |
| $s_n(J^{1/2})$ | 0.8270 | 0.4591 | 0.3014 | 0.2060 | 0.1433 | 0.1005 |
| $\sqrt n \, s_n(J^{1/2})$ | 0.8270 | 0.6493 | 0.6028 | 0.5826 | 0.5732 | 0.5686 |

Son satırın limiti $\pi^{-1/2} = 0.5642$'dir. Teorem yalnızca bu sayıların $0.0498$ ile $3.192$ arasında olduğunu verir.

::: figure fig:abeq-singular {fig=n24-abeq-singular width=0.72}
$n = 1, \dots, 32$ için $J^{1/2}$'nin ve $V = J^1$'in tekil değerleri; iki eksende de ölçek logaritmiktir. Kesikli çizgiler $(\pi n)^{-1/2}$ ve $(\pi n)^{-1}$'dir.
:::

$\alpha = \frac12$ için bunun basit bir anlamı vardır. Verinin, $s_n$'ye ait yönde $\varepsilon$ büyüklüğünde bir hatası olduğunu varsayın. Çözümde bunun büyüklüğü $\varepsilon / s_n$'dir. $n = 32$ için türev hatayı 99 ile, Abel ters çevirmesi ise 10 ile çarpar. $n$'nin kuvvetleriyle söylersek ters çevirme bir türevin yarısı kadar kötüdür.

::: check chk:abeq-loss
1. Kaç $n$ için $s_n(J^{1/2}) \ge 0.01$ olduğunu kestirmek için yukarıdaki limiti kullanın. $V$ ile karşılaştırın.
2. Hangi $\beta \in (0, 1]$ için $J^\beta$, $L^2(0, 1)$ üzerinde bir Hilbert-Schmidt operatörüdür? Cevabı önce @thm:abeq-singular-values teoreminden, sonra çekirdekten okuyun.
3. $\beta = 1$ için @prop:abeq-smoothing önermesinin ispatındaki ilk formülde $\lVert d \rVert_1$'in değeri başkadır. Bu değer nedir?
:::
