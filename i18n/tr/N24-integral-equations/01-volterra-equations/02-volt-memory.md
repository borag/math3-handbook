---
title: Belleği olan denklemler
source: content/N24-integral-equations/01-volterra-equations/02-volt-memory.md
source_hash: "d0d5fab9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T > 0$ sayısını sabitleyin ve $\Delta = \{(t, s) : 0 \le s \le t \le T\}$ olsun.

::: definition def:volt-equation (Volterra denklemleri) {lean="none: Mathlib has no name for these equations"}
$k$, $\Delta$ üzerinde bir fonksiyon olsun. *Volterra çekirdeği* $k$ olan $K$ operatörü şudur:
$$ (Ku)(t) = \int_0^t k(t, s) \, u(s) \, ds , \qquad 0 \le t \le T . $$ {#eq:volt-operator}
$g$ ve $f$, $[0, T]$ üzerinde fonksiyonlar olsun. Bilinmeyen bir $u$ fonksiyonu için $u = g + Ku$ denklemine *ikinci tür Volterra denklemi* denir. $Ku = f$ denklemine ise **birinci tür Volterra denklemi** (Volterra equation of the first kind) denir.
:::

$s > t$ için $k(t, s) = 0$ koyarsak $K$, N7'deki gibi bir integral operatörü olur. $t$'yi zaman olarak düşünün. @fig:volt-triangle ile gösterildiği gibi $u(t)$ değeri geçmişe bağlıdır, geleceğe bağlı değildir. Köşegeninde ve köşegeninin üstünde sıfırlar olan bir matris buna benzer: bir kuvveti 0'dır.

::: figure fig:volt-triangle {fig=n24-volt-triangle width=0.5}
$\Delta$ üçgeni. $u(t_0)$ için integral kalın doğru parçası üzerinden alınır. Demek ki $u(t_0)$, $k$'nin yalnızca koyu üçgendeki değerlerine bağlıdır.
:::

Böyle denklemlerin üç kaynağı şunlardır.

*Bir nüfus.* $B(t)$, $t$ anındaki doğum hızı olsun. $m(x)$, $x$ yaşındaki bir kişinin çocuk sahibi olma hızı ile bu yaşa ulaşma olasılığının çarpımı olsun. O zaman $B(t) = g(t) + \int_0^t m(t - s) B(s) \, ds$'dir; burada $g$, başlangıçta var olan ebeveynlerden gelir. Açılış örneğinde her ampulün, bozulduğu anda, tam olarak bir çocuğu olur.

*Hatırlayan bir malzeme.* Gerinimi $\varepsilon(t)$ olan plastik bir çubuğun gerilmesi $\sigma(t) = E \varepsilon(t) - \int_0^t \rho(t - s) \varepsilon(s) \, ds$'dir, çünkü eski bir gerinimin gerilme üzerindeki etkisi gittikçe azalır. Gerilme biliniyorsa bu, $\varepsilon$ için, çekirdeği $\rho(t - s)/E$ olan ikinci tür bir denklemdir.

*Başlangıç değerleri verilmiş bir diferansiyel denklem.*

::: proposition prop:volt-from-ode (Bir başlangıç değer probleminden) {lean="none: Mathlib has the integral form only for equations of the first order"}
$p, q, f \in C[0, T]$ ve $u_0, u_1 \in \mathbb{C}$ olsun. Şu problemi ele alın:
$$ u'' + p u' + q u = f \ \text{, aralık: } [0, T] , \qquad u(0) = u_0 , \quad u'(0) = u_1 . $$ {#eq:volt-ivp}

1. $u \in C^2[0, T]$, @eq:volt-ivp problemini çözüyorsa $v = u''$, $v = g + Kv$ denklemini çözer; burada
$$ k(t, s) = -p(t) - q(t) (t - s) , \qquad g(t) = f(t) - u_1 p(t) - (u_0 + u_1 t) q(t) . $$ {#eq:volt-ode-kernel}
Tersine, $v \in C[0, T]$ bu denklemi çözüyorsa
$$ u(t) = u_0 + u_1 t + \int_0^t (t - s) v(s) \, ds $$ {#eq:volt-two-integrals}
$C^2[0, T]$'dedir, @eq:volt-ivp problemini çözer ve $u'' = v$'dir.
2. $p = 0$ olsun. O zaman $u \in C^2[0, T]$, ancak ve ancak $u \in C[0, T]$ ise ve şu eşitlik sağlanıyorsa @eq:volt-ivp problemini çözer:
$$ u(t) = u_0 + u_1 t + \int_0^t (t - s) f(s) \, ds - \int_0^t (t - s) q(s) u(s) \, ds . $$ {#eq:volt-ode-direct}
:::

::: proof
$v \in C[0, T]$ ve $w(t) = \int_0^t (t - s) v(s) \, ds = t \int_0^t v - \int_0^t s v(s) \, ds$ olsun. Çarpım kuralı $w'(t) = \int_0^t v$ ve $w'' = v$ verir; ayrıca $w(0) = w'(0) = 0$'dır. Demek ki @eq:volt-two-integrals içindeki $u$ fonksiyonu için $u'' = v$, $u(0) = u_0$ ve $u'(0) = u_1$'dir. $C^2[0, T]$'deki bir fonksiyonu $u''$, $u(0)$ ve $u'(0)$ belirler. Demek ki @eq:volt-two-integrals, bu başlangıç değerlerini alan her $u \in C^2[0, T]$ için, $v = u''$ ile geçerlidir.

*Madde 1.* $u$ ve $v$, @eq:volt-two-integrals ile bağlı olsun. O zaman $u'(t) = u_1 + \int_0^t v(s) \, ds$'dir ve
$$ f - p u' - q u = f - u_1 p - (u_0 + u_1 t) q - \int_0^t \big( p(t) + q(t)(t - s) \big) v(s) \, ds = g + Kv . $$
Diferansiyel denklem, $v$'nin sol tarafa eşit olduğunu söyler. Demek ki bu denklem ancak ve ancak $v = g + Kv$ ise geçerlidir.

*Madde 2.* $u \in C^2[0, T]$ problemi çözüyorsa @eq:volt-two-integrals içine $v = f - qu$ koyun. Bu, @eq:volt-ode-direct eşitliğidir. Tersine, $u \in C[0, T]$, @eq:volt-ode-direct eşitliğini sağlasın. O zaman @eq:volt-two-integrals, sürekli $v = f - qu$ fonksiyonuyla geçerlidir. Demek ki $u \in C^2[0, T]$'dir, başlangıç değerleri doğrudur ve $u'' = f - qu$'dur.
:::

Başlangıç değerleri artık denklemin bir parçasıdır; $g$'nin içindedirler.

::: example ex:volt-airy (Airy tipinde bir denklem)
$u(0) = 1$ ve $u'(0) = 0$ ile $u'' = t u$ olsun. Burada $q(t) = -t$ ve $f = 0$'dır, dolayısıyla @eq:volt-ode-direct şudur:
$$ u(t) = 1 + \int_0^t (t - s) \, s \, u(s) \, ds . $$ {#eq:volt-airy}
1 ile başlayın ve her sonucu yeniden sağ tarafa koyun. $\int_0^t (t - s) s^{m + 1} \, ds = \frac{t^{m+3}}{(m + 2)(m + 3)}$ olduğundan ilk adımlar şunu verir:
$$ 1 + \frac{t^3}{2 \cdot 3} + \frac{t^6}{(2 \cdot 3)(5 \cdot 6)} + \frac{t^9}{(2 \cdot 3)(5 \cdot 6)(8 \cdot 9)} + \cdots . $$
$t = 1$'de dört terim $1.1722994$ verir; kesin değer $1.1722999701 \ldots$'dir. @sec:volt-resolvent kısmı yöntemin her zaman yakınsadığını ispatlar.
:::

## Birinci tür farklıdır

$k = 1$ için $Ku = f$ denklemi $\int_0^t u(s) \, ds = f(t)$ der. Demek ki $u = f'$'dür ve $f(0) = 0$ ve $f$ mutlak sürekli olmadıkça çözüm yoktur. İkinci tür denklemin ise, göreceğimiz gibi, her sürekli $g$ için bir çözümü vardır.

İki tür, hatalara da farklı biçimlerde tepki verir. $f_n(t) = \frac{1}{\sqrt n} \sin nt$ olsun. Bu veriler 0'a düzgün yakınsar, $\int_0^t u = f_n$ denkleminin $f_n'(t) = \sqrt n \cos nt$ çözümleri ise sınırsız büyür. İkinci tür için @sec:volt-comparison kısmı, $u$'nun hatasını $g$'nin hatasının bir sabit katıyla sınırlar.

::: check chk:volt-memory
1. $u' = pu + f$, $u(0) = u_0$ problemini ikinci tür bir Volterra denklemi olarak yazın.
2. @prop:volt-from-ode önermesinde, $u(0) = u'(0) = 0$ ile $u'' + u' = 1$ için $k$ ve $g$'yi bulun. Sonra $v = e^{-t}$'nin $v = g + Kv$ denklemini çözdüğünü kontrol edin.
3. $k$, $\Delta$ üzerinde sürekli ve $u$ sürekli olsun. $(Ku)(0)$ nedir? Bu, birinci tür bir denklemin $f$ verisi hakkında ne söyler?
:::
