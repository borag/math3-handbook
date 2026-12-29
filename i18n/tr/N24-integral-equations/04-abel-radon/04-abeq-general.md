---
title: "Genel bir çekirdek"
source: content/N24-integral-equations/04-abel-radon/04-abeq-general.md
source_hash: "8789cbfb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok problem, yalnızca köşegenin yakınında Abel'inkine benzeyen bir çekirdeğe götürür. @sec:abeq-support kısmında, $(t - s)^{-1/2}$ ile bir kökün bir polinomunun çarpımı olan çekirdekle karşılaşacağız. Sonunda bir formül beklemezsek @sec:abeq-inversion kısmının yöntemi yine işe yarar.

::: definition def:abeq-general (Genel çekirdek) {lean="none: Mathlib has no Abel equation"}
$0 < \alpha < 1$ olsun, $k$ ve $\partial_1 k$, $\Delta = \{ 0 \le s \le t \le T \}$ üzerinde sürekli ve bütün $t \in [0, T]$ için $k(t, t) \ne 0$ olsun. O zaman **genel çekirdekli Abel denklemi** (Abel's equation with a general kernel) şudur:
$$ \int_0^t \frac{k(t, s)}{(t - s)^\alpha} \, u(s) \, ds = f(t) , \qquad 0 < t < T . $$ {#eq:abeq-general}
:::

“$\partial_1 k$, $\Delta$ üzerinde süreklidir” sözlerinin anlamı @sec:volt-first-kind kısmındakiyle aynıdır. $s < x$ için şöyle olsun:
$$ L(x, s) = \int_s^x \frac{k(t, s)}{(x - t)^{1 - \alpha} (t - s)^\alpha} \, dt = \int_0^1 k \big( s + (x - s) \tau, s \big) \, (1 - \tau)^{\alpha - 1} \tau^{-\alpha} \, d\tau . $$ {#eq:abeq-second-kernel}
$t = s + (x - s)\tau$ değişken değiştirmesi gereğince iki biçim eşittir. $k = 1$ için bu, @eq:abeq-reflection ifadesindeki $\frac{\pi}{\sin \pi\alpha}$ sabitidir. Genel olarak $x$ ve $s$'nin bir fonksiyonudur, ama artık tekil değildir. İki integral almayı @fig:abeq-triangle gösterir.

::: figure fig:abeq-triangle {fig=n24-abeq-triangle width=0.62}
İkinci integral alma. @eq:abeq-general denkleminin $t$'deki sol yanı, düşey bir doğru parçası üzerinden bir integraldir. $(x - t)^{\alpha - 1}$ ile çarpar ve 0'dan $x$'e $t$ üzerinden integral alırız. O zaman sabit bir $s$ için $t$ noktası, yatay doğru parçası boyunca, $s$'den $x$'e gider.
:::

::: theorem thm:abeq-general (Genel çekirdekli Abel denklemi) {lean="none: Mathlib has no Abel equation"}
$k$ ve $\alpha$, @def:abeq-general içindeki gibi, $f \in L^1(0, T)$ ve $g(x) = \int_0^x f(t) \, (x - t)^{\alpha - 1} \, dt$ olsun.

1. $L$ fonksiyonu $\Delta$ üzerinde, $L(s, s) = \frac{\pi}{\sin \pi\alpha} \, k(s, s)$ olan sürekli bir fonksiyona genişler ve $\partial_1 L$, $\Delta$ üzerinde süreklidir. Bir $u \in L^1(0, T)$ fonksiyonu @eq:abeq-general denklemini hemen her yerde ancak ve ancak şu geçerliyse çözer:
$$ \int_0^x L(x, s) \, u(s) \, ds = g(x) \qquad \text{şunların hemen hepsi için: } x . $$ {#eq:abeq-general-smooth}
2. $L^1(0, T)$ içinde en çok bir çözüm vardır. Çözüm ancak ve ancak $g$, $[0, T]$ üzerinde mutlak sürekli ve $G(0) = 0$ olan bir $G$ fonksiyonuna hemen her yerde eşitse vardır. Her mutlak sürekli $f$ için durum böyledir.
3. $f \in C^1[0, T]$ ve $f(0) = 0$ ise çözüm $[0, T]$ üzerinde süreklidir.
:::

::: proof
*Madde 1.* $B$, çekirdeği $k(t, s) (t - s)^{-\alpha}$ olan operatör olsun; o zaman @eq:abeq-general, $Bu = f$'dir. $m_1 = 1$, $m_2 = k$ ve $\alpha$ ile $1 - \alpha$ üsleriyle @lem:volt-weak-composition gereğince, $L^1(0, T)$ üzerindeki $\Gamma(\alpha) J^\alpha B$ operatörünün çekirdeği $L$'dir. @eq:volt-weak-factor gereğince $L$, $\Delta$ üzerinde süreklidir. $x = s$ için $k(s, s)$ çarpanı @eq:abeq-second-kernel integralinin dışına çıkar ve $B(\alpha, 1 - \alpha)$ kalır.

$Bu = f$ ise $\Gamma(\alpha) J^\alpha B u = \Gamma(\alpha) J^\alpha f$'dir ve bu, @eq:abeq-general-smooth denklemidir. Tersine, @eq:abeq-general-smooth hemen her yerde $J^\alpha (Bu - f) = 0$ olduğunu söyler. $J^{1 - \alpha}$'yı uygulayın: o zaman $J^1(Bu - f) = 0$'dır, dolayısıyla hemen her yerde $Bu = f$'dir.

Şimdi $L$'nin $x$'e göre türevini alırız. $k(s + (x + h - s)\tau, s) - k(s + (x - s)\tau, s)$ farkı, $\partial_1 k(\cdot, s)$'nin $|h| \tau$ uzunluğunda bir aralık üzerinden integralidir. Onu $h$'ye bölün. Fark bölümü $\tau \, \partial_1 k(s + (x - s)\tau, s)$'ye yakınsar ve büyüklüğü en çok $\max |\partial_1 k|$'dir. Demek ki baskın yakınsaklık (@thm:mct-dominated) gereğince şu geçerlidir:
$$ \partial_1 L(x, s) = \int_0^1 \partial_1 k \big( s + (x - s) \tau, s \big) \, (1 - \tau)^{\alpha - 1} \tau^{1 - \alpha} \, d\tau . $$ {#eq:abeq-second-derivative}
$x = s$ ve $x = T$'de bu, tek yanlı türevler için geçerlidir. $\partial_1 k$ fonksiyonu düzgün sürekli ve ağırlık integrallenebilir olduğundan $\partial_1 L$, $\Delta$ üzerinde süreklidir.

*Madde 2.* Madde 1 gereğince @eq:abeq-general-smooth, $L$ ve $\partial_1 L$'nin sürekli ve $L(s, s) \ne 0$ olduğu birinci tür bir denklemdir. Her $u \in L^1(0, T)$ için sol yanı, 0'da 0 değerini alan mutlak sürekli bir fonksiyondur (@thm:volt-first-kind teoreminin 3. maddesi). Demek ki $g$ üzerindeki koşul gereklidir. Koşul sağlanıyorsa tam olarak bir çözüm vardır (@thm:volt-first-kind teoreminin 2. maddesi). $f$ mutlak sürekliyse @cor:abeq-smooth-data sonucunun ispatı $g$'nin, $g(0) = 0$ ile mutlak sürekli olduğunu gösterir.

*Madde 3.* Aynı ispat $g' = \Gamma(\alpha) J^\alpha f'$ verir ve bu süreklidir. Demek ki $g(0) = 0$ ile $g \in C^1[0, T]$'dir ve @thm:volt-first-kind teoreminin 1. maddesi sürekli bir çözüm verir.
:::

İspat aynı zamanda bir yöntemdir. @eq:volt-first-to-second gereğince çözüm
$$ u(x) + \int_0^x \frac{\partial_1 L(x, s)}{L(x, x)} \, u(s) \, ds = \frac{G'(x)}{L(x, x)} , $$ {#eq:abeq-general-second-kind}
denklemini sağlar ve bu ikinci tür denklemin bir rezolvent çekirdeği vardır.

::: example ex:abeq-general (Büyüyen bir çekirdek)
$\int_0^t \frac{1 + t - s}{\sqrt{t - s}} \, u(s) \, ds = \sqrt t$ denklemini çözün. Burada $k(t, s) = 1 + t - s$ ve $\alpha = \frac12$'dir, dolayısıyla şu geçerlidir:
$$ L(x, s) = \int_0^1 \frac{1 + (x - s)\tau}{\sqrt{\tau (1 - \tau)}} \, d\tau = \pi + \frac\pi2 (x - s) , \qquad g(x) = \int_0^x \frac{\sqrt t}{\sqrt{x - t}} \, dt = \frac\pi2 x . $$
$B(\frac12, \frac12) = \pi$ ve $B(\frac12, \frac32) = \frac\pi2$ eşitliklerini kullandık. @eq:abeq-general-second-kind denklemi $u(x) + \frac12 \int_0^x u(s) \, ds = \frac12$'dir. Demek ki $u(0) = \frac12$, $u' = -\frac12 u$ ve $u(t) = \frac12 e^{-t/2}$'dir.

@alg:abeq-invert programı, $k$'nin her adımın ortasındaki değerlerini alır. $[0, 1]$ üzerinde en büyük hata 10 adım için $0.0115$, 20 için $0.0060$, 40 için $0.0031$ ve 80 için $0.0015$'tir. En büyük hata ilk adımdadır. Orada program $\frac{1}{2 + h}$ verir ve adımın ortasındaki kesin değer $\frac12 e^{-h/4}$'tür. Fark yaklaşık $\frac h8$'dir, dolayısıyla adımın yarısı hatanın yarısını verir.
:::

::: pitfall pit:abeq-corner (0'da pürüzsüz olmayan bir çekirdek)
$\int_0^t \frac{u(s)}{\sqrt{t^2 - s^2}} \, ds = f(t)$ denkleminde $\alpha = \frac12$ ve $k(t, s) = \frac{1}{\sqrt{t + s}}$'dir. Bu fonksiyon $\Delta$'nın $(0, 0)$ köşesinde sınırlı değildir, dolayısıyla @thm:abeq-general $[0, T]$ üzerinde uygulanamaz. $x = t^2$, $y = s^2$ değişken değiştirmesi işe yarar. Bu, $\frac{u(\sqrt y)}{2 \sqrt y}$ fonksiyonu için Abel denklemini verir.
:::

::: check chk:abeq-general
1. Bir $s$ için $\partial_1 k(s, s) = c$ olsun. $\partial_1 L(s, s)$'yi hesaplayın.
2. $u = 1$'in $\int_0^t \frac{t - cs}{\sqrt{t - s}} \, u(s) \, ds = 0$ denklemini çözdüğü $c$ sayısını bulun. @def:abeq-general içindeki hangi hipotez sağlanmaz?
3. $k(t, s) = e^{\lambda(t - s)}$ olsun. @eq:abeq-general denklemini, @thm:abeq-general olmadan, $e^{-\lambda t} f(t)$ fonksiyonuyla çözün.
:::
