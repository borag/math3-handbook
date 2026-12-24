---
title: "Alıştırmalar"
source: content/N12-spectral-theory/08-essential-spectrum/exercises.md
source_hash: "7c192896"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:essp-projection {level=1}
$P$ ortogonal bir izdüşüm olsun. $P$'nin görüntüsünün ve çekirdeğinin sonlu ya da sonsuz boyutlu olduğu dört durumun hepsinde $\sigma(P)$, $\sigma_d(P)$ ve $\sigma_{ess}(P)$'yi bulun.
:::

::: exercise exr:essp-compact {level=1}
$T$, sonsuz boyutlu bir uzay üzerinde kompakt ve öz-eşlenik olsun. $\sigma_{ess}(T) = \{0\}$ olduğunu, önce @thm:essp-weyl teoreminden, sonra @prop:essp-characterization önermesinin 2. maddesinden ve $T$'nin özdeğerlerinden gösterin.
:::

::: exercise exr:essp-multiplication {level=1}
$L^2(0, 1)$ üzerinde $A = M_x$ ve $\lambda \in [0, 1]$ olsun. $I_n$, $[0, 1]$'de $\lambda$'yı içeren $\frac1n$ uzunluğunda bir aralık olmak üzere $x_n = \sqrt n \, \chi_{I_n}$'in $\lambda$ için bir tekil Weyl dizisi olduğunu gösterin. $\sigma_{ess}(A) = [0, 1]$ sonucunu çıkarın.
:::

::: exercise exr:essp-free-band {level=1}
@eq:essp-jacobi içinde $v = 0$ olsun. $\sigma(H) = [-2, 2]$ olduğunu üç yolla gösterin: $H(\theta) = 2 \cos\theta$'dan, $\Delta(E) = E$'den ve $a = 0$ ile @ex:essp-period-two örneğinden.
:::

::: exercise exr:essp-characterization {level=2}
@prop:essp-characterization önermesini ispatlayın. 1. madde için @prop:spub-spectrum-support önermesinin 1. ve 2. maddelerini kullanın ve $E((\lambda - \varepsilon, \lambda + \varepsilon)) = E(\{\lambda\})$ olana kadar $\varepsilon$'u küçültün. 3. madde için, 2. maddedeki $\lambda$'ların kümesinin kapalı olduğunu gösterin.
:::

::: exercise exr:essp-compact-resolvent {level=2}
@cor:essp-compact-resolvent sonucunu @thm:spub-compact-resolvent ile ispatlayın. $\sigma_{ess}(A) = \emptyset$ ise $[-n, n]$'yi, @prop:essp-characterization önermesinin 2. maddesindeki gibi sonlu sayıda aralıkla örtün ve $E([-n, n])$'nin sonlu ranklı olduğunu gösterin. Sonra özvektörlerden oluşan tam bir ortonormal dizi kurun.
:::

::: exercise exr:essp-confining {level=2}
@thm:essp-confining teoremini, ifadesinden sonraki adımlarla ispatlayın. $Q(q)$'da, @eq:essp-tails eşitsizliğini ve ötelemeler için olan sınırı sağlayan sınırlı bir kümenin $L^2(\mathbb{R}^n)$'de tümüyle sınırlı olduğunu gösterin ve $(H + c + 1)^{-1/2}$'nin, dolayısıyla $(H + c + 1)^{-1}$'in kompakt olduğu sonucunu çıkarın.
:::

::: exercise exr:essp-fredholm {level=2}
@prop:essp-fredholm önermesini ispatlayın. $\lambda \in \sigma_d(A)$ için $A - \lambda$'nın görüntüsünün $\operatorname{ran} E(\{\lambda\})^\perp$ olduğunu spektral teoremle gösterin. $\ker(A - \lambda)$'nın sonlu boyutlu olduğu $\lambda \in \sigma_{ess}(A)$ için, $\ker(A - \lambda)$'ya ortogonal bir tekil Weyl dizisi alın ve $A - \lambda$'nın görüntüsünün kapalı olamayacağını gösterin.
:::

::: exercise exr:essp-sech-one {level=2}
$H = -\frac{d^2}{dx^2} - 2 \operatorname{sech}^2 x$ olsun. $u = (\tanh x - ik) e^{ikx}$'in $H u = k^2 u$'yu çözdüğünü ve negatif özdeğerli biricik özfonksiyonun $\operatorname{sech} x$ olduğunu kontrol edin. $u$'yu $x \to \pm\infty$ iken karşılaştırın ve kuyunun dalgaları yansıtmadığını gösterin: iki yanda da $e^{-ikx}$ terimi yoktur.
:::

::: exercise exr:essp-sech-family {level=3}
$H_n = -\frac{d^2}{dx^2} - n(n + 1) \operatorname{sech}^2 x$ ve $a_n = \frac{d}{dx} + n \tanh x$ olsun. $a_n^* a_n = H_n + n^2$ ve $a_n a_n^* = H_{n-1} + n^2$ olduğunu ve $a_n$'nin çekirdeğini $\operatorname{sech}^n x$'in gerdiğini gösterin. Tümevarımla, her özdeğer basit olmak üzere $\sigma_d(H_n) = \{ -1, -4, \ldots, -n^2 \}$ ve $\sigma_{ess}(H_n) = [0, \infty)$ sonucunu çıkarın.
:::

::: exercise exr:essp-step {level=3}
$\mathbb{R}$ üzerinde $V = -\chi_{(0, \infty)}$ olsun. $M_V$'nin $H_0 = -\frac{d^2}{dx^2}$'ye göre göreli sınırının $0$ olduğunu, ama $\sigma_{ess}(H_0 + V) = [-1, \infty)$ olduğunu gösterin. $+\infty$'daki Weyl dizilerini ve $H_0 + V \ge -1$'i kullanın. $M_V$ neden $H_0$'a göre göreli kompakt değildir?
:::

::: exercise exr:essp-jacobi-limit {level=3}
$|n| \to \infty$ iken $a_n \to 1$ ve $b_n \to b$ olan gerçek sayılarla, $\ell^2(\mathbb{Z})$ üzerinde $(H u)(n) = a_n u(n + 1) + a_{n-1} u(n - 1) + b_n u(n)$ olsun. $H$'nin $H_b = H_{free} + b$'den farkının kompakt bir operatör olduğunu ve $\sigma_{ess}(H) = [b - 2, b + 2]$ olduğunu gösterin. Aynısını, $\ell^2(\mathbb{Z})$ üzerindeki $H_{free}$'yi iki yarı doğruya kısıtlamalarıyla karşılaştırarak, $\ell^2(\mathbb{N})$ üzerinde yapın.
:::

::: exercise exr:essp-kronig-limit {level=3}
$\alpha > 0$ olan Kronig-Penney modelinde $f(k) = \cos k + \frac{\alpha}{2k} \sin k$ olsun. $|f(k)| \le 1$ olan $k \in ((m - 1)\pi, m\pi]$'lerin $m\pi$'yi içerdiğini ve $\alpha \to \infty$ iken $\varepsilon_m(\alpha) \to 0$ olmak üzere $[m\pi - \varepsilon_m(\alpha), m\pi]$'de yattığını gösterin. Demek ki bantlar, $(0, 1)$'in Dirichlet özdeğerleri olan $m^2 \pi^2$ enerjilerine büzülür. Bunu limitteki $u(n) = 0$ koşuluyla açıklayın.
:::

::: exercise exr:essp-period-three {level=3}
$p = 3$ olsun. $H(\theta)$'yı açık olarak yazın, @thm:essp-floquet-bloch teoreminin 1. maddesini doğrudan kontrol edin ve $\Delta(E) = (E - v_0)(E - v_1)(E - v_2) - (E - v_0) - (E - v_1) - (E - v_2)$ ile $\det (E - H(\theta)) = \Delta(E) - 2 \cos\theta$ olduğunu gösterin. $v = (0, 0, c)$ için, $c = 0$ iken bantların birbirine değdiğini ve $c \ne 0$ iken iki spektral aralıkla ayrılan üç bant olduğunu gösterin. $\Delta \mp 2$'nin bir kökü ancak ve ancak $H(0)$'ın ya da $H(\pi)$'nin çift katlı bir özdeğeri varsa çift katlıdır.
:::

::: exercise exr:essp-weyl-form {level=4 source=weyl1909}
Weyl [@weyl1909], sınırlı öz-eşlenik bir $A$'nın spektrumunun yığılma noktalarının kümesini, sonsuz katlı özdeğerleriyle birlikte, inceledi. Kompakt öz-eşlenik bir operatör eklendiğinde bu kümenin değişmediğini ispatladı.

1. Bu kümenin $\sigma_{ess}(A)$ olduğunu gösterin ve Weyl'in sonucunu @thm:essp-weyl teoreminden çıkarın.
2. $r_1, r_2, \ldots$, $[0, 1]$'deki rasyonel sayıları sıralasın ve $D$, özdeğerleri $r_j$ olan köşegen operatör olsun. $D$'nin özvektörlerden oluşan bir ortonormal tabanı olduğu ve $M_x$'in hiçbir özdeğeri olmadığı hâlde, $L^2(0, 1)$ üzerinde $\sigma_{ess}(D) = \sigma_{ess}(M_x) = [0, 1]$ olduğunu gösterin.
3. Weyl ayrıca, $D$'nin, bir $U$ üniter operatörü için $M_x - U D U^{-1}$ kompakt olacak biçimde seçilebileceğini ispatladı. Bunun neden @thm:essp-weyl ile çelişmediğini açıklayın.
:::

::: exercise exr:essp-kronig-wells {level=4 source=kronigpenney1931}
Kronig ve Penney [@kronigpenney1931], $1$ uzunluğundaki her periyotta yüksekliği $V_0$ ve genişliği $b$ olan engeller aldılar.

1. $k = \sqrt E$ ve $\kappa = \sqrt{V_0 - E}$ ile $0 < E < V_0$ için şunu gösterin:
$$ \Delta(E) = 2 \cos (k(1 - b)) \cosh (\kappa b) + \frac{\kappa^2 - k^2}{k \kappa} \sin (k(1 - b)) \sinh (\kappa b) . $$
2. $V_0 b = \alpha$ sabit tutularak $b \to 0$ olsun ve $\Delta(E) \to 2 \cos k + \frac{\alpha}{k} \sin k$ olduğunu gösterin; bu, @eq:essp-kronig-penney eşitliğini verir.
3. Limit modelinde, $\alpha \ge 0$ için $0$'ın aşağısında spektrum olmadığını ve $\alpha < 0$ için en alttaki bandın, $2 \cosh \kappa + \frac{\alpha}{\kappa} \sinh \kappa = 2$ olmak üzere $-\kappa^2 < 0$'da başladığını gösterin.
:::

::: exercise exr:essp-box-sech {level=2 compute=true}
`examples/N12/essential` içindeki `BoxEigenvalues` ile, $h = 10^{-3}$ ve $L = 5, 10, 20, 40$ için $(-L, L)$ üzerinde $-\frac{d^2}{dx^2} - 6 \operatorname{sech}^2 x$'in en küçük dört özdeğerini hesaplayın. İlk ikisinin $-4$ ve $-1$'e yakınsadığını gösterin ve ötekileri $\big( \frac{m\pi}{2(L - 3/2)} \big)^2$, $m = 1, 2$, ile karşılaştırın. $\frac32$ sayısını açıklamak için $(3 \tanh^2 x - 3ik \tanh x - 1 - k^2) e^{ikx}$ çözümlerini kullanın.
:::

::: exercise exr:essp-lean-compact {level=2 lean=true}
$\mathbb{C}$ üzerinde normlu bir uzay üzerindeki sürekli doğrusal $S$, $T$ dönüşümleri için, $S$ ve $T - S$ kompaktsa $T$'nin kompakt olduğunu Lean'de Mathlib ile, `IsCompactOperator.add` kullanarak ispatlayın. Sonra “$C - A$ kompakttır”ın geçişken bir bağıntı olduğunu gösterin. @thm:essp-weyl gereğince esas spektrum, bu bağıntının bir sınıfındaki bütün sınırlı öz-eşlenik operatörler için aynıdır.
:::

## Konuşalım

- Esas spektrum kararlıdır, ayrık spektrum değildir. Bir deney hangisini ölçer, bir bilgisayar hangisini bulur?
- Azalan bir potansiyel $[0, \infty)$'u yerinden oynatmaz, büyüyen biri onu ortadan kaldırır, periyodik biri içinde spektral aralıklar açar. Bir yanda büyüyen, öteki yanda azalan bir potansiyel ne yapar?
- Proje: `examples/N12/essential` içindeki `Bands` ile, $p \le 30$ olan $q/p$ kesirleri için $v(n) = 2 \cos (2\pi n q/p)$'nin bantlarını hesaplayın ve $q/p$'ye göre çizin. Resmi, @sec:essp-periodic kısmında adı geçen hemen hemen Mathieu operatörüyle karşılaştırın.
