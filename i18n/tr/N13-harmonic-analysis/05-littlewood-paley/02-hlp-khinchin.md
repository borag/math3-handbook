---
title: "Rastgele işaretler"
source: content/N13-harmonic-analysis/05-littlewood-paley/02-hlp-khinchin.md
source_hash: "d6809e74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Somut bir ölçü uzayı üzerinde bağımsız işaretlerden oluşan bir diziye ihtiyacımız var. $d_j(t) \in \{0, 1\}$, $t \in [0, 1)$'in ikili basamakları olsun, dolayısıyla, sonsuz sayıda $0$ basamağıyla, $t = \sum_{j \ge 1} d_j(t) 2^{-j}$'dir.

::: definition def:hlp-rademacher (Rademacher fonksiyonları) {lean="none: Mathlib has independent signs in probability but not these functions"}
**Rademacher fonksiyonları** (Rademacher functions), $0 \le t < 1$ ve $j \ge 1$ için $r_j(t) = (-1)^{d_j(t)}$'dir.
:::

Demek ki $r_j$, uzunluğu $2^{1-j}$ olan her dyadik aralığın ilk yarısında $1$, ikinci yarısında $-1$'dir. @fig:hlp-rademacher ilk dördünü gösteriyor. @thm:fub-binary-digits gereğince bunlar bağımsızdır ve her biri $1$ ve $-1$ değerlerini $\frac12$ ölçüsüyle alır. Buna göre $j_1 < \dots < j_m$, $m \ge 1$, için $r_{j_1} \cdots r_{j_m}$'nin integrali integrallerin çarpımıdır ve bu $0$'dır. Özellikle $r_j$'ler $L^2(0, 1)$'de ortonormaldir.

::: figure fig:hlp-rademacher {fig=n13-hlp-rademacher width=0.95}
$[0, 1)$ üzerinde $r_1, r_2, r_3, r_4$ Rademacher fonksiyonları. $r_{j+1}$ fonksiyonu, $r_j$'nin sabit olduğu her aralığın ortasında işaretini değiştirir.
:::

::: example ex:hlp-fourth-moment (Dördüncü moment)
Gerçek $a_1, \dots, a_N$ için $F = \sum_j a_j r_j$ ve $\sigma^2 = \sum_j a_j^2$ olsun. @exr:hlp-fourth-moment gereğince
$$ \int_0^1 F^4 \, dt = 3 \sigma^4 - 2 \sum_{j=1}^N a_j^4 . $$ {#eq:hlp-fourth-moment}
Tek bir terim için bu $a_1^4$'tür. $\sigma = 1$ olan $N$ eşit terim için $3 - \frac2N$'dir ve bu, normal dağılımın dördüncü momenti olan $3$'e yakınsar.
:::

@eq:hlp-fourth-moment gereğince, $N$ ne olursa olsun, $\sigma \le \lVert F \rVert_4 \le 3^{1/4} \sigma$'dır.

::: theorem thm:hlp-khinchin (Khinchin eşitsizliği) {lean="none: new; Mathlib has sub-Gaussian variables but not this inequality"}
$0 < p < \infty$ olsun. Öyle $A_p, B_p > 0$ sabitleri vardır ki bütün $N$ ve bütün karmaşık $a_1, \dots, a_N$ için
$$ A_p \Big( \sum_{j=1}^N |a_j|^2 \Big)^{1/2} \le \Big( \int_0^1 \Big| \sum_{j=1}^N a_j r_j(t) \Big|^p dt \Big)^{1/p} \le B_p \Big( \sum_{j=1}^N |a_j|^2 \Big)^{1/2} . $$ {#eq:hlp-khinchin}
$p \le 2$ için $B_p = 1$, $p > 2$ için $B_p = \big( p \, 2^{p/2} \, \Gamma(\tfrac p2) \big)^{1/p}$, $p \ge 2$ için $A_p = 1$ ve $p < 2$ için $A_p = B_{4-p}^{-(4-p)/p}$ alabiliriz.
:::

Bu, **Khinchin eşitsizliği**dir (Khinchin's inequality). Bağımsızlık $e^{\lambda F}$'nin integralini bir çarpıma çevirir, dolayısıyla $|F|$ yalnızca küçük bir küme üzerinde büyüktür ve $\lVert F \rVert_2$ bilindiğinden alt sınır üst sınırdan çıkar.

::: proof
$\sigma^2 = \sum |a_j|^2 = 1$ varsayabiliriz. $F = \sum a_j r_j$ olsun. $p = 2$ için ortonormallik $\lVert F \rVert_2 = 1$ verir. Ölçüsü $1$ olan bir uzayda $\lVert F \rVert_p$, $p$ ile arttığından $p \le 2$ için $\lVert F \rVert_p \le 1$ ve $p \ge 2$ için $\lVert F \rVert_p \ge 1$ elde ederiz.

*Gerçek $a_j$ ve $p > 2$ için üst sınır.* $\lambda > 0$ olsun. $e^{\lambda a_j r_j}$ fonksiyonları bağımsızdır ve, kuvvet serilerinin karşılaştırılmasının gösterdiği gibi, $\cosh s \le e^{s^2/2}$'dir. Demek ki
$$ \int_0^1 e^{\lambda F} \, dt = \prod_{j=1}^N \cosh(\lambda a_j) \le e^{\lambda^2 / 2} . $$
Markov eşitsizliği gereğince $|\{F > \alpha\}| \le e^{-\lambda \alpha + \lambda^2/2}$'dir ve $\lambda = \alpha$ için bu $e^{-\alpha^2/2}$'dir. Aynısı $-F$ için geçerlidir. Buna göre
$$ |\{t : |F(t)| > \alpha\}| \le 2 e^{-\alpha^2/2} \qquad (\alpha > 0) . $$ {#eq:hlp-gauss-tail}
@eq:hmx-power gereğince, $u = \frac{\alpha^2}{2}$ değişken değiştirmesiyle,
$$ \int_0^1 |F|^p \, dt \le 2p \int_0^\infty \alpha^{p-1} e^{-\alpha^2/2} \, d\alpha = p \, 2^{p/2} \, \Gamma(\tfrac p2) = B_p^p . $$

*Karmaşık $a_j$.* Gerçek ve sanal kısımların toplamlarıyla $F = F_1 + i F_2$ ve $p > 2$ olsun. $L^{p/2}$'de Minkowski eşitsizliği gereğince $\lVert F \rVert_p^2 = \lVert F_1^2 + F_2^2 \rVert_{p/2} \le \lVert F_1 \rVert_p^2 + \lVert F_2 \rVert_p^2 \le B_p^2 \sum |a_j|^2$'dir.

*$p < 2$ için alt sınır.* O zaman $4 - p > 2$'dir ve Cauchy-Schwarz eşitsizliği ile üst sınır gereğince
$$ 1 = \int_0^1 |F|^{p/2} \, |F|^{(4 - p)/2} \, dt \le \lVert F \rVert_p^{p/2} \, \lVert F \rVert_{4-p}^{(4-p)/2} \le \lVert F \rVert_p^{p/2} \, B_{4-p}^{(4-p)/2} . $$
Demek ki $\lVert F \rVert_p \ge B_{4-p}^{-(4-p)/p}$'dir.
:::

$\sum |a_j|^2 < \infty$ ise @eq:hlp-khinchin, $\sum a_j r_j$'nin kısmi toplamlarının $1 \le p < \infty$ olan her $L^p(0, 1)$'de bir Cauchy dizisi olduğunu gösterir. Demek ki eşitsizlik serinin toplamı için de geçerlidir. @fig:hlp-khinchin, @eq:hlp-gauss-tail sınırını iki kesin dağılımla karşılaştırıyor.

::: figure fig:hlp-khinchin {fig=n13-hlp-khinchin width=0.95}
$\sigma = 1$ olan $12$ terim için $|\sum a_j r_j| > \alpha$ olan kümenin ölçüsü ve $2 e^{-\alpha^2/2}$ sınırı (kesikli). Solda: eşit katsayılar, dördüncü moment $2.8333$. Sağda: $\frac1j$ ile orantılı $a_j$, dördüncü moment $2.1163$.
:::

Teoremin sabitleri en iyileri değildir. $p = 1$ için en iyi sabit $A_1 = \frac{1}{\sqrt2}$'dir ve @exr:hlp-best-constant bunu gerçek ve karmaşık katsayılar için ispatlar.

## Tek bir fonksiyondan birçoğuna

$L^p$ üzerinde sınırlı bir $T$ operatörü, bir $(f_j)$ listesinin her fonksiyonuna etki eder. Listenin tümünün $\big( \sum_j |Tf_j|^2 \big)^{1/2}$ büyüklüğü için, uzun listelerde kayıp olmadan, bir sınır var mıdır? Tekil integraller için @ex:hcz-many-functions bir sınır verir. Her doğrusal operatör için bunu rastgele işaretler verir: @eq:hlp-khinchin karelerin toplamını, tek tek $\sum_j r_j(t) f_j$ fonksiyonlarının normlarının bir ortalamasına çevirir ve $T$ bunların her biri için sınırlıdır.

::: proposition prop:hlp-marcinkiewicz-zygmund (Fonksiyon listeleri) {lean="none: new; Mathlib has no Khinchin inequality"}
$\mu$ ve $\nu$ $\sigma$-sonlu ve $1 \le p < \infty$ olsun ve $T$, $L^p(\mu)$'den $L^p(\nu)$'ye, $\lVert Tf \rVert_p \le M \lVert f \rVert_p$ olan bir doğrusal dönüşüm olsun. O zaman $L^p(\mu)$'deki bütün $(f_j)$ dizileri için
$$ \Big\lVert \Big( \sum_j |T f_j|^2 \Big)^{1/2} \Big\rVert_{L^p(\nu)} \le \frac{B_p}{A_p} \, M \, \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_{L^p(\mu)} . $$ {#eq:hlp-marcinkiewicz-zygmund}
:::

İspatı @exr:hlp-marcinkiewicz-zygmund verir.

::: pitfall
Operatör doğrusal olmalıdır. Maksimal fonksiyon için $M \big( \sum_j r_j(t) f_j \big)$, $\sum_j r_j(t) M f_j$ değildir ve başka araçlar gerekir (@sec:hlp-vector-maximal).
:::

::: check chk:hlp-khinchin
1. $\int_0^1 |3 r_1 + 4 r_2| \, dt$'yi hesaplayın ve $\frac{5}{\sqrt2}$ ile karşılaştırın.
2. Hangi gerçek $a_1, \dots, a_N$ için $\lVert \sum a_j r_j \rVert_4 = \big( \sum a_j^2 \big)^{1/2}$'dir?
3. @eq:hlp-khinchin içinde bir $B_\infty$ sabiti var mıdır?
:::
