---
title: Bir simpleks üzerindeki integraller
source: content/N23-special-functions-asymptotics-approximation/01-gamma-and-beta/06-gmfn-dirichlet.md
source_hash: "2154f297"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dirichlet integrali

Beta fonksiyonu, $0 < x < 1$ aralığı üzerinde $x$'in bir kuvvetiyle $1 - x$'in bir kuvvetini içeren bir integraldir. Şimdi aralığın yerine şu simpleksi koyarız:
$$ S_d = \{ x \in \mathbb{R}^d : x_1 > 0, \dots, x_d > 0 , \; x_1 + \dots + x_d < 1 \} . $$ {#eq:gmfn-simplex}
@fig:gmfn-simplex, $S_3$'ü gösterir. $x_3 = y$ yüksekliğindeki kesit, $S_2$'ye benzer bir üçgendir ve benzerlik oranı $1 - y$'dir. İspat bu olguyu kullanır.

::: figure fig:gmfn-simplex {fig=n23-gmfn-simplex width=0.6}
Köşeleri $0$, $(1, 0, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ olan $S_3$ simpleksi ve $y = 0.4$ için $x_3 = y$ yüksekliğindeki kesit (dolu). Kesit, $(1 - y) S_2$ kümesidir. Koordinat düzlemleri üzerindeki kenarlarının uzunluğu $1 - y = 0.6$'dır.
:::

::: theorem thm:gmfn-dirichlet (Dirichlet integrali) {lean="none: Mathlib has no integral of this kind over a simplex"}
$d \ge 1$ olsun ve $a_0, a_1, \dots, a_d$, $\operatorname{Re} a_i > 0$ olan karmaşık sayılar olsun. O zaman
$$ \int_{S_d} x_1^{a_1 - 1} \cdots x_d^{a_d - 1} \, (1 - x_1 - \dots - x_d)^{a_0 - 1} \, dx = \frac{\Gamma(a_0) \, \Gamma(a_1) \cdots \Gamma(a_d)}{\Gamma(a_0 + a_1 + \dots + a_d)} , $$ {#eq:gmfn-dirichlet}
ve integral mutlak yakınsar.
:::

Bu, **Dirichlet simpleks integrali**dir (Dirichlet's simplex integral). $a_0, \dots, a_d$'nin sırasını değiştirdiğimizde sağ taraf değişmez. $x_0 = 1 - x_1 - \dots - x_d$ sayısının rolü öteki koordinatlarınkiyle aynıdır.

::: proof
$d$ üzerinden tümevarım kullanırız. $d = 1$ için formül $B(a_1, a_0) = \Gamma(a_1) \Gamma(a_0) / \Gamma(a_1 + a_0)$'dır ve bu, @prop:gz-beta-gamma formülüdür.

$d \ge 2$ olsun ve teorem $d - 1$ için doğru olsun. Önce bütün $a_i$'ler gerçek olsun. İntegrand pozitiftir, dolayısıyla Tonelli teoremi (@thm:fub-tonelli) önce $x_1, \dots, x_{d-1}$ üzerinden, sonra $x_d = y$ üzerinden integral almaya izin verir. $0 < y < 1$ için $(x_1, \dots, x_{d-1}, y)$ noktası ancak ve ancak $u \in S_{d-1}$ ile $(x_1, \dots, x_{d-1}) = (1 - y) u$ ise $S_d$ içindedir. Bu değişken değiştirmesini yaparız (@prop:lint-translation). O zaman $1 - x_1 - \dots - x_{d-1} - y = (1 - y)(1 - u_1 - \dots - u_{d-1})$ ve $dx_1 \cdots dx_{d-1} = (1 - y)^{d-1} du$'dur. $1 - y$'nin kuvvetlerinin üsleri $a_1 - 1, \dots, a_{d-1} - 1$, $a_0 - 1$ ve $d - 1$'dir; toplamları, $s = a_0 + a_1 + \dots + a_{d-1}$ ile, $s - 1$'dir. Demek ki integral şudur:
$$ \int_0^1 y^{a_d - 1} (1 - y)^{s - 1} \, dy \; \int_{S_{d-1}} u_1^{a_1 - 1} \cdots u_{d-1}^{a_{d-1} - 1} \, (1 - u_1 - \dots - u_{d-1})^{a_0 - 1} \, du . $$
Birinci integral $B(a_d, s) = \Gamma(a_d) \Gamma(s) / \Gamma(s + a_d)$'dir. İkincisi, tümevarım hipotezi gereğince, $\Gamma(a_0) \cdots \Gamma(a_{d-1}) / \Gamma(s)$'dir. $\Gamma(s)$ çarpanı sadeleşir ve $d$ için formül çıkar. Özel olarak, integral sonludur.

Şimdi $a_i$'ler karmaşık olsun. İntegrandın modülü, $a_i$'nin yerine $\operatorname{Re} a_i$ konmuş integranddır ve birinci duruma göre integrali sonludur. Demek ki Tonelli teoreminin yerini Fubini teoremi (@thm:fub-fubini) alır ve aynı hesap geçerlidir.
:::

::: example ex:gmfn-triangle-moments (Bir üçgenin momentleri)
$d = 2$ ve $a_0 = 1$ olsun. $j, k \ge 0$ tam sayıları için @eq:gmfn-dirichlet şunu verir:
$$ \int_{S_2} x^j y^k \, dx \, dy = \frac{j! \, k!}{(j + k + 2)!} . $$
$j = k = 0$ için bu, $\frac12$ alanıdır. $j = 1$ ve $k = 0$ için $\frac16$'dır, dolayısıyla $x$'in üçgen üzerindeki ortalama değeri $\frac13$'tür. $j = k = 1$ için $\frac{1}{24}$'tür. Doğrudan bir hesap bununla uyuşur: $\int_0^1 x \, \frac{(1 - x)^2}{2} \, dx = \frac12 B(2, 3) = \frac{1}{24}$.
:::

## Hacimler

İntegral hacimleri de verir. $p > 0$ için şu olsun:
$$ B_p^d = \{ x \in \mathbb{R}^d : |x_1|^p + \dots + |x_d|^p \le 1 \} . $$ {#eq:gmfn-p-ball}
@fig:gmfn-p-balls düzlemde bu kümelerden dördünü gösterir. $p \ge 1$ için küme dışbükeydir. $p < 1$ ve $d \ge 2$ için değildir.

::: figure fig:gmfn-p-balls {fig=n23-gmfn-p-balls width=0.48}
İçeriden dışarıya doğru $p = \frac12$, $1$, $2$ ve $4$ için $|x|^p + |y|^p = 1$ eğrileri. İçlerindeki alanlar $\frac23$, $2$, $\pi$ ve $3.7081$'dir. $p \to \infty$ iken kümeler, alanı $4$ olan $|x| \le 1$, $|y| \le 1$ karesini doldurur.
:::

::: corollary cor:gmfn-p-balls (Hacimler) {lean="none: Mathlib has only the case p at least 1, as MeasureTheory.volume_sum_rpow_le"}
$p > 0$ ve her $d \ge 1$ tam sayısı için $B_p^d$'nin hacmi şudur:
$$ \frac{\big( 2 \, \Gamma(1 + \frac1p) \big)^d}{\Gamma(1 + \frac dp)} . $$ {#eq:gmfn-p-volume}
:::

::: proof
Koordinat düzlemlerinin hacmi 0'dır. $\sum |x_i|^p = 1$ olan bütün $x$'lerin kümesinin hacmi de 0'dır: sabit $x_1, \dots, x_{d-1}$ için $x_d$'nin en çok iki değeri vardır, dolayısıyla Tonelli teoremi 0 integralini verir. Simetriden dolayı hacim, $x_i > 0$ ve $\sum x_i^p < 1$ olan bütün $x$'lerin kümesinin hacminin $2^d$ katıdır.

Bu son hacmi, değerleri 0 ve 1 olan bir fonksiyonun $x_1, \dots, x_d \in (0, \infty)$ üzerinden ardışık integrali olarak yazarız. Her değişkende, sırayla, $dx_i = \frac1p u_i^{1/p - 1} \, du_i$ ile $x_i = u_i^{1/p}$ değişken değiştirmesini yaparız (tek değişkenli @thm:cvar-change-of-variables). Her şey pozitif olduğundan Tonelli teoremi her integral alma sırasına izin verir. Sonuç şudur:
$$ \frac{1}{p^d} \int_{S_d} u_1^{\frac1p - 1} \cdots u_d^{\frac1p - 1} \, du = \frac{1}{p^d} \cdot \frac{\Gamma(\frac1p)^d \, \Gamma(1)}{\Gamma(1 + \frac dp)} , $$
Burada @thm:gmfn-dirichlet teoremini $a_0 = 1$ ve $a_1 = \dots = a_d = \frac1p$ ile kullandık. $2^d$ ile çarpar ve $\frac1p \Gamma(\frac1p) = \Gamma(1 + \frac1p)$ eşitliğini kullanırız.
:::

$p = 2$ için $2 \Gamma(\frac32) = \sqrt\pi$'dir ve hacim $\pi^{d/2} / \Gamma(1 + \frac d2)$'dir. Bu, @thm:volume-ball ile uyuşur: $d = 2k$ için $\pi^k / k!$'dir. $d = 2k + 1$ için oradaki ikinci formüldür, çünkü $\Gamma(k + \frac32) = \frac{1 \cdot 3 \cdots (2k + 1)}{2^{k+1}} \sqrt\pi$'dir. $p = 1$ için hacim $2^d / d!$'dir. Sabit $d$ ve $p \to \infty$ için hacim, küpün hacmi olan $2^d$'ye yakınsar.

::: example ex:gmfn-cubic-ball (Üçüncü kuvvet için bir yuvar)
$|x|^3 + |y|^3 + |z|^3 \le 1$ kümesi için $d = p = 3$'tür. Hacmi şudur:
$$ \frac{\big( 2 \, \Gamma(\frac43) \big)^3}{\Gamma(2)} = 8 \cdot 0.8929795116^3 = 5.6965835415 . $$
Bu hacim, yuvarınki ($\frac{4\pi}{3} = 4.1888$) ile küpünki ($8$) arasındadır.
:::

::: check chk:gmfn-dirichlet
1. @thm:gmfn-dirichlet, $S_d$'nin hacmi için hangi formülü verir?
2. $\int_{S_3} x_1 x_2 x_3 \, dx$ integralini hesaplayın.
3. $\sqrt{|x|} + \sqrt{|y|} \le 1$ kümesinin alanını @cor:gmfn-p-balls ile hesaplayın ve tek değişkenli bir integralle kontrol edin.
:::
