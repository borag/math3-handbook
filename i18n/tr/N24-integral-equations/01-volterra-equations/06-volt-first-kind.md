---
title: Birinci tür denklemler
source: content/N24-integral-equations/01-volterra-equations/06-volt-first-kind.md
source_hash: "fd362282"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bilinmeyen fonksiyon yalnızca integralin altında bulunur:
$$ \int_0^t k(t, s) \, u(s) \, ds = f(t) , \qquad 0 \le t \le T . $$ {#eq:volt-first-kind}
Bu bir [[volterra-first-kind|birinci tür Volterra denklemi]]dir. $k = 1$ için türev alır ve $u = f'$'yü buluruz. Köşegen üzerinde $k$ 0 değilse aynı düşünce başka çekirdekler için de işler.

$\partial_1 k$, $k(t, s)$'nin $t$'ye göre türevi olsun. $s < T$ olmak üzere $0 \le s \le t \le T$ için bu türev varsa ve $\Delta$ üzerinde sürekli bir fonksiyona genişliyorsa, onun $\Delta$ üzerinde sürekli olduğunu söyleriz. $t = s$'de bu sağdan türevdir, $t = T$'de ise soldan türevdir.

::: theorem thm:volt-first-kind (Birinci tür denklemler) {lean="none: Mathlib has no Volterra equations"}
$k$ ve $\partial_1 k$, $\Delta$ üzerinde sürekli olsun ve her $t \in [0, T]$ için $k(t, t) \ne 0$ olsun.

1. $f(0) = 0$ ile $f \in C^1[0, T]$ olsun. O zaman @eq:volt-first-kind denkleminin tam olarak bir $u \in C[0, T]$ çözümü vardır. Bu çözüm, şu ikinci tür denklemin çözümüdür:
$$ u(t) + \int_0^t \frac{\partial_1 k(t, s)}{k(t, t)} \, u(s) \, ds = \frac{f'(t)}{k(t, t)} . $$ {#eq:volt-first-to-second}
2. $f$, $f(0) = 0$ ile $[0, T]$ üzerinde mutlak sürekli olsun. O zaman @eq:volt-first-kind denkleminin tam olarak bir $u \in L^1(0, T)$ çözümü vardır. Bu, @eq:volt-first-to-second denkleminin $L^1(0, T)$'deki çözümüdür.
3. Her $u \in L^1(0, T)$ için $Ku$ fonksiyonu mutlak süreklidir ve $(Ku)(0) = 0$'dır. Demek ki 2. maddede $f$ üzerine konan koşullar gereklidir.
:::

::: proof
Önce $u \in L^1(0, T)$ için $Ku$'nun türevini alalım. $s \le t$ için $k(t, s) = k(s, s) + \int_s^t \partial_1 k(x, s) \, dx$'tir. Bunu $Ku$'ya koyun ve Fubini teoremiyle integrallerin sırasını değiştirin:
$$ (Ku)(t) = \int_0^t k(s, s) u(s) \, ds + \int_0^t \int_0^x \partial_1 k(x, s) \, u(s) \, ds \, dx = \int_0^t \Big( k(x, x) u(x) + (K_1 u)(x) \Big) \, dx , $$ {#eq:volt-differentiate}
burada $K_1$'in çekirdeği $\partial_1 k$'dir. Ayraç içindeki fonksiyon $L^1(0, T)$'dedir. Demek ki $Ku$ mutlak süreklidir, 0'da 0'dır ve hemen her $t$ için $(Ku)'(t) = k(t, t) u(t) + (K_1 u)(t)$'dir. Bu, 3. maddeyi ispatlar.

$f$, $f(0) = 0$ ile mutlak sürekli olsun. 0'da eşit olan iki mutlak sürekli fonksiyon, ancak ve ancak türevleri hemen her yerde eşitse eşittir (@thm:ldiff-ftc). Demek ki $u \in L^1(0, T)$ için $Ku = f$ denklemi, ancak ve ancak hemen her yerde $k(t, t) u + K_1 u = f'$ ise geçerlidir. $k(t, t)$ fonksiyonu süreklidir ve 0 olmaz, dolayısıyla ona bölebiliriz ve @eq:volt-first-to-second denklemini elde ederiz. Bu denklemin $-\partial_1 k(t, s) / k(t, t)$ çekirdeği $\Delta$ üzerinde süreklidir ve sağ tarafı $L^1(0, T)$'dedir. @thm:volt-resolvent gereğince denklemin $L^1(0, T)$'de tam olarak bir çözümü vardır. Bu, 2. maddedir. $f \in C^1[0, T]$ için sağ taraf süreklidir, dolayısıyla çözüm de süreklidir. Bu, 1. maddedir.
:::

::: example ex:volt-cosine (cos(t - s) çekirdeği)
$f \in C^1[0, T]$ ve $f(0) = 0$ ile $\int_0^t \cos(t - s) u(s) \, ds = f(t)$ denklemini çözün. Burada $k(t, t) = 1$ ve $\partial_1 k = -\sin(t - s)$'dir, dolayısıyla @eq:volt-first-to-second, $u(t) = f'(t) + \int_0^t \sin(t - s) \, u(s) \, ds$'dir. $\sin(t - s)$'nin rezolvent çekirdeği $r = t - s$'dir. Bunu kontrol etmek için $\int_0^y \sin(y - x) \, x \, dx = y - \sin y$'yi hesaplayın; bu, $r = k + k \circ r$'dir. Demek ki $u(t) = f'(t) + \int_0^t (t - s) f'(s) \, ds = f'(t) + \int_0^t f(s) \, ds$'dir. $f(t) = \sin t$ için bu, $\cos t + 1 - \cos t = 1$'dir ve $\int_0^t \cos(t - s) \, ds = \sin t$ doğrudur.
:::

## Köşegen sıfır olunca

$k(t, t) \ne 0$ koşulu olmadan hem varlık hem teklik geçerli olmayabilir.

*$f$ üzerinde daha çok koşul.* $k(t, s) = t - s$ olsun. @prop:volt-from-ode önermesinin ispatı gereğince $u \in C[0, T]$ için $(Ku)'' = u$ ve $(Ku)(0) = (Ku)'(0) = 0$'dır. Demek ki $Ku = f$'nin $C[0, T]$'de ancak ve ancak $f \in C^2[0, T]$ ve $f(0) = f'(0) = 0$ ise bir çözümü vardır. Çözüm $u = f''$'dür. 0'da bir koşul yerine iki koşul vardır ve bir $\varepsilon (1 - \cos nt)$ hatası için çözüm $\varepsilon n^2 \cos nt$'dir. @fig:volt-first-kind, bir $f$ için iki çekirdeği karşılaştırır.

::: figure fig:volt-first-kind {fig=n24-volt-first-kind width=1}
(a) $f(t) = \frac{t^2}{2} + 0.01 \sin^2 10t$ verisi. Dalgalanmanın yüksekliği 0.01'dir. (b) $k = 1$ için $Ku = f$'nin çözümü. Dalgalanmanın yüksekliği 0.1'dir. (c) $k(t, s) = t - s$ için çözüm, başka bir ölçekte. Dalgalanmanın yüksekliği 2'dir ve $\frac{t^2}{2}$'ye karşılık gelen 1 fonksiyonunu gizler.
:::

*Teklik yoktur.* $k(t, s) = t - 2s$ olsun, dolayısıyla $k(t, t) = 0$ yalnızca bir noktada, $t = 0$'da olur. O zaman her $t$ için $\int_0^t (t - 2s) \, ds = 0$'dır. Demek ki $u = 1$, $f = 0$ için bir çözümdür ve bu çekirdek için @eq:volt-first-kind denkleminin hiçbir çözümü tek değildir.

*Tekil bir çekirdek.* $0 < \alpha < 1$ ile $k(t, s) = (t - s)^{-\alpha}$ ise köşegen üzerinde değer yoktur. Abel bu denklemi başka bir düşünceyle çözdü ve Bölüm 4 onunla başlar.

::: check chk:volt-first-kind
1. $\int_0^t e^{t - s} u(s) \, ds = t$ denklemini çözün.
2. Hangi $f$'ler için $\int_0^t (1 + t - s) u(s) \, ds = f(t)$'nin bir $u \in L^1(0, T)$ çözümü vardır? İkinci tür denklemi yazın.
3. $k(t, s) = t - 2s$ için $k(t, t) u + K_1 u = f'$ denklemini yazın ve $k(t, t)$'ye bölün. @thm:volt-resolvent teoreminin hangi hipotezi sağlanmaz?
:::
