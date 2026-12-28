---
title: Disk içinde Cauchy teoremi
source: content/N5-complex-analysis/03-cauchy-theorem/05-cint-disc.md
source_hash: "421ff4bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Goursat teoremi ile @sec:cint-primitives kısmındaki ilkel kurulumu birbirine iyi oturur. Bir noktaya göre [[star-shaped|yıldız biçimli]] olan bir kümede, bir köşesi bu noktada olan üçgenler boyunca integraller sıfır olur ve böylece bir ilkel vardır. Bu, diskler, yarı düzlemler, dışbükey kümeler ve diğer yıldız biçimli kümeler için Cauchy teoremini verir.

## Teorem

::: theorem thm:cint-cauchy-disc (Yıldız biçimli kümeler için Cauchy teoremi) {lean="none: this library has the theorem only for a disc, not for a star-shaped set"}
$U$, bir $c$ noktasına göre yıldız biçimli olan açık bir küme olsun, örneğin bir disk ya da dışbükey bir açık küme. $f$, $U$ üzerinde holomorf olsun ya da $U$ üzerinde sürekli ve bir $p$ noktası için $U \setminus \{p\}$ üzerinde holomorf olsun. O zaman $f$'nin $U$ üzerinde bir ilkeli vardır ve $U$ içindeki her kapalı parçalı pürüzsüz $\gamma$ eğrisi için şu eşitlik geçerlidir:
$$ \oint_\gamma f(z) \, dz = 0 $$ {#eq:cint-cauchy}

:::

::: proof
$T \subseteq U$, köşelerinden biri $c$ olan bir üçgen olsun. @thm:cint-goursat gereğince, iki biçiminden hangisi söz konusuysa, $\oint_{\partial T} f = 0$ olur. Böylece @cor:cint-primitive-star sonucu $F(z) = \int_{[c, z]} f(w) \, dw$ ilkelini verir. Sonra @eq:cint-cauchy, @thm:cint-primitive-integral teoreminden çıkar.
:::

Bu, ilk biçimiyle **Cauchy teoremi**dir (Cauchy's theorem). @fig:cint-star yıldız biçimli bir kümeyi ve ilkeli tanımlayan, merkezden çıkan doğru parçalarını gösteriyor. Bir disk merkezine göre, dışbükey bir küme de her noktasına göre yıldız biçimlidir.

::: figure fig:cint-star {fig=n5-cint-star width=0.45}
$c$ noktasına göre yıldız biçimli ama dışbükey olmayan bir küme. Sınır, $c$ çevresinde $r = 1 + 0.35 \cos 5\theta$ eğrisidir ve $r$, $0.65$ ile $1.35$ arasındadır. $c$ noktasından kümenin bir noktasına çizilen her doğru parçası kümenin içinde kalır ve $z$ noktasındaki ilkel, $[c, z]$ boyunca alınan integraldir.
:::

$\mathbb{C} \setminus (-\infty, 0]$ yarıklı düzlemi, her pozitif gerçek sayıya göre yıldız biçimlidir. $0 < |z| < 1$ delinmiş diski hiçbir noktaya göre yıldız biçimli değildir, çünkü $c$ ile $-c$ arasındaki doğru parçası $0$'dan geçer. $1/z$ fonksiyonu, teoremin orada bozulduğunu gösterir.

::: example ex:cint-cauchy-examples (İlk kullanımlar)
$1/z$ fonksiyonu, $C(2, 1)$ çemberini içeren $D(2, \frac32)$ diski üzerinde holomorftur. Böylece $\oint_{C(2, 1)} dz/z = 0$ olur. $z \ne 0$ için $f(z) = \frac{\sin z}{z}$ ve $f(0) = 1$ ile verilen fonksiyon $\mathbb{C}$ üzerinde sürekli, $\mathbb{C} \setminus \{0\}$ üzerinde holomorftur. Teoremin ikinci biçimine göre bu fonksiyonun her kapalı eğri boyunca integrali de $0$'dır.
:::

## Green teoremiyle bir ispat

Cauchy'nin 1846 tarihli kendi ispatı Green teoremini kullandı. Bu ispat sürekli bir türev ister, Goursat'nın ispatı istemez. Buna karşılık Green teoreminin uygulanabildiği her bölge için, yıldız biçimli olsun olmasın, geçerlidir. [[wirtinger-derivatives|Wirtinger türevleriyle]], burada @def:hol-wirtinger içindeki $\frac{\partial f}{\partial \bar z} = \frac12 \big( \frac{\partial f}{\partial x} + i \frac{\partial f}{\partial y} \big)$ ile, ispat şöyle yazılır.

::: proposition prop:cint-green (Green teoremiyle Cauchy teoremi) {lean="none: this library has the formula only for a rectangle, not for a region with a piecewise smooth boundary"}
$D$, sınırı $\partial D$, @thm:green-general teoremindeki gibi yönlendirilmiş, sonlu sayıda parçalı pürüzsüz kapalı eğriden oluşan sınırlı bir bölge olsun. $f$'nin, $D$ ile $\partial D$'yi içeren açık bir küme üzerinde sürekli kısmi türevleri olsun. O zaman
$$ \oint_{\partial D} f(z) \, dz = 2i \iint_D \frac{\partial f}{\partial \bar z} \, dA . $$ {#eq:cint-green}
$f$ holomorf ise integral $0$'dır.
:::

::: proof
$f = u + iv$ yazın. @eq:cint-real-parts ve Green teoremi şunu verir:
$$ \oint_{\partial D} f \, dz = \iint_D \big( -v_x - u_y \big) \, dA + i \iint_D \big( u_x - v_y \big) \, dA . $$
Sağ taraftaki integrand $i(u_x - v_y) - (v_x + u_y) = i \big( (u_x + i v_x) + i (u_y + i v_y) \big) = i (f_x + i f_y)$ olur. Bu, $2i \, \partial f / \partial \bar z$ ifadesidir. Holomorf bir $f$ için $u_x = v_y$ ve $u_y = -v_x$ Cauchy-Riemann denklemleri geçerlidir (@thm:hol-cauchy-riemann), bu yüzden $\partial f / \partial \bar z = 0$ olur.
:::

$f(z) = \bar z$ için $\partial f / \partial \bar z = 1$ olur ve @eq:cint-green, $\oint_{\partial D} \bar z \, dz = 2i \operatorname{area}(D)$ sonucunu verir. Birim disk için bu, @ex:cint-path-dependence içindeki $2\pi i$ değeridir.

Bölüm 4, her holomorf fonksiyonun sürekli bir türevi olduğunu ispatlar, bu yüzden sonunda @prop:cint-green önermesinin varsayımının bir maliyeti kalmaz. Ama bu ispat @thm:cint-cauchy-disc teoremine ve dolayısıyla Goursat teoremine dayanır.

::: check chk:cint-disc
1. $\{ z : |z| < 2 \} \setminus [1, 2)$ kümesi yıldız biçimli midir? Hangi noktalara göre?
2. $\oint_{C(0, 3)} (z^4 + e^z) \, dz$ ve $\oint_{C(3, 1)} \frac{dz}{z^2 + 1}$ integrallerini hesaplayın.
3. $\oint_{C(0, 1)} z \bar z^2 \, dz$ integralini hesaplamak için @eq:cint-green eşitliğini kullanın.
:::
