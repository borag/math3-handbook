---
title: Karşılaştırma
source: content/N24-integral-equations/01-volterra-equations/05-volt-comparison.md
source_hash: "881ea8f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çoğu zaman bir $v$ fonksiyonu için yalnızca bir eşitsizliğimiz vardır: $v(t)$, en çok $g(t)$ artı kendi geçmişinin bir integralidir. O zaman, çekirdek negatif değilse, $v$ en çok denklemin çözümü kadardır.

Bu kısımda $k$, @thm:volt-resolvent teoremindeki gibi ($\Delta$ üzerinde sürekli) ya da @thm:volt-weak-resolvent teoremindeki gibi (zayıf tekilliği olan) bir çekirdektir. $R$, çekirdeği $r$ rezolvent çekirdeği olan operatör olsun.

::: theorem thm:volt-comparison (Karşılaştırma) {lean="none: Mathlib has only the inequality of Gronwall in its differential form"}
$k$ ve $g, v \in L^1(0, T)$ gerçek olsun ve $k \ge 0$ olsun. Hemen her $t \in [0, T]$ için
$$ v(t) \le g(t) + \int_0^t k(t, s) v(s) \, ds $$ {#eq:volt-inequality}
ise hemen her yerde $v \le g + Rg$'dir. Demek ki $u$, $u = g + Ku$'nun çözümü olmak üzere $v \le u$'dur. $g$ ve $v$ sürekliyse $[0, T]$ üzerinde $v \le u$'dur.
:::

::: proof
$d = g + Kv - v$ olsun. Bu fonksiyon $L^1(0, T)$'dedir ve $d \ge 0$'dır. $d$'nin tanımı $v = (g - d) + Kv$ der. Demek ki $v$, $g - d$ sağ tarafı için çözümdür ve $v = (g - d) + R(g - d) = u - d - Rd$'dir. Bütün yinelenmiş çekirdekler $k$'nin çarpımlarının integralleridir, dolayısıyla $r = \sum k_n \ge 0$ ve $Rd \ge 0$'dır. Bu yüzden hemen her yerde $v \le u$'dur. Sürekli $g$ ve $v$ için $u$ fonksiyonu süreklidir ve eşitsizlik her yerde geçerlidir.
:::

Bu, **Volterra denklemleri için karşılaştırma ilkesi**dir (comparison principle for Volterra equations). $g \ge 0$ olmasını gerektirmez. Fark $d + Rd$'dir, dolayısıyla $r(t, s)$, $s$ anındaki bir farkın $t$ anında ne kadar eklediğini söyler. @fig:volt-comparison bir örnek gösterir.

::: figure fig:volt-comparison {fig=n24-volt-comparison width=0.72}
$u = e^t$ ile $g = 1$ ve $k = 1$ durumu. $v$ fonksiyonu $v \le g + Kv$ (kesikli) eşitsizliğini sağlar.
:::

::: pitfall pit:volt-negative-kernel (Negatif bir çekirdek)
$k = -1$ ve $g = 0$ olsun, dolayısıyla $u = 0$'dır. $v(t) = t - 1$ fonksiyonu $0 \le t \le \sqrt2$ için $v(t) \le -\int_0^t v(s) \, ds = t - \frac{t^2}{2}$ eşitsizliğini sağlar. Ama $t > 1$ için $v > 0 = u$'dur. Demek ki karşılaştırmadan önce $k$'nin işaretini kontrol edin.
:::

## Grönwall eşitsizliği

Basit bir çekirdek için $r$'yi hesaplayabiliriz.

::: corollary cor:volt-gronwall (Grönwall tipinde iki eşitsizlik) {lean="none: Mathlib has the differential form, as norm_le_gronwallBound_of_norm_deriv_right_le"}
$g$ ve $v$, $[0, T]$ üzerinde gerçek ve sürekli olsun.

1. Sürekli bir $b \ge 0$ fonksiyonuyla $v(t) \le g(t) + \int_0^t b(s) v(s) \, ds$ ise
$$ v(t) \le g(t) + \int_0^t b(s) \, g(s) \exp \Big( \int_s^t b(x) \, dx \Big) \, ds . $$ {#eq:volt-gronwall}
2. $c \ge 0$ ve $0 < \beta \le 1$ olsun ve $g \ge 0$ artan olsun, yani $s \le t$ için $g(s) \le g(t)$ olsun. $v(t) \le g(t) + c \int_0^t (t - s)^{\beta - 1} v(s) \, ds$ ise
$$ v(t) \le g(t) \, E_\beta \big( c \, \Gamma(\beta) \, t^\beta \big) . $$ {#eq:volt-weak-gronwall}
:::

::: proof
*Madde 1.* $k(t, s) = b(s)$ için $r(t, s) = b(s) \exp \int_s^t b(x) \, dx$ koyun. Sabit $s$ için $x \mapsto e^{\int_s^x b}$ fonksiyonunun türevi $b(x) e^{\int_s^x b}$'dir. Demek ki $\int_s^t b(x) r(x, s) \, dx = b(s) (e^{\int_s^t b} - 1) = r(t, s) - b(s)$ ve $r = k + k \circ r$'dir. @thm:volt-resolvent teoreminin 4. maddesi gereğince $r$ rezolvent çekirdeğidir ve @thm:volt-comparison iddiayı verir.

*Madde 2.* $k(t, s) = c (t - s)^{\beta - 1}$ olsun. Bu, $\lambda = c \Gamma(\beta)$ ile @prop:volt-mittag-leffler önermesinin çekirdeğidir ve $r \ge 0$'dır. $s \le t$ için $g(s) \le g(t)$ olduğundan $v(t) \le g(t) + \int_0^t r(t, s) g(s) \, ds \le g(t) (1 + \int_0^t r(t, s) \, ds)$'dir. Ayraç, sağ taraf 1 iken çözümdür; bu da $E_\beta(\lambda t^\beta)$'dır.
:::

Madde 1, N4'ün @thm:dep-gronwall teoremidir, ama başka bir ispatla. Sabit $g$ ve $b = L$ için $v \le g e^{Lt}$ der.

## Çözüm verilere nasıl bağlıdır

$g$ ve $k$ sık sık yalnızca bir hatayla bilinir. O zaman çözüm ne kadar yanlıştır? $[0, T]$ üzerindeki en büyük mutlak değer için $\lVert \cdot \rVert_\infty$ yazarız.

::: corollary cor:volt-stability (Verilerde küçük değişiklikler) {lean="none: Mathlib has no Volterra equations"}
$0 < \beta \le 1$ olsun, $\Delta$ üzerinde sürekli $m$ ve $\tilde m$ ile $k = m \cdot (t - s)^{\beta - 1}$ ve $\tilde k = \tilde m \cdot (t - s)^{\beta - 1}$ olsun ve $|m| \le M$ olsun. $u, \tilde u \in C[0, T]$, $g, \tilde g \in C[0, T]$ ile $u = g + Ku$ ve $\tilde u = \tilde g + \tilde K \tilde u$'nun çözümleri olsun. O zaman
$$ \lVert u - \tilde u \rVert_\infty \le \Big( \lVert g - \tilde g \rVert_\infty + \lVert \tilde u \rVert_\infty \max_{0 \le t \le T} \int_0^t |k(t, s) - \tilde k(t, s)| \, ds \Big) \, E_\beta \big( M \, \Gamma(\beta) \, T^\beta \big) . $$ {#eq:volt-stability}
$\beta = 1$ için, yani sürekli çekirdekler durumunda, son çarpan $e^{MT}$'dir.
:::

::: proof
Denklemleri birbirinden çıkarın: $u - \tilde u = (g - \tilde g) + (K - \tilde K) \tilde u + K(u - \tilde u)$. $\varepsilon$, @eq:volt-stability içindeki büyük ayraç olsun. O zaman $v = |u - \tilde u|$ süreklidir ve $v(t) \le \varepsilon + M \int_0^t (t - s)^{\beta - 1} v(s) \, ds$ eşitsizliğini sağlar. @cor:volt-gronwall sonucunun 2. maddesini sabit $g = \varepsilon$ ve $c = M$ ile uygulayın.
:::

::: example ex:volt-frozen (Fazlasıyla büyük bir sınır)
$u = 1 + \int_0^t u(s) \, ds$ olsun, dolayısıyla $u = e^t$ ve $M = 1$'dir. $\tilde u = 1 + 1.01 \int_0^t \tilde u(s) \, ds$ olsun, dolayısıyla $\tilde u = e^{1.01 t}$'dir. $T = 5$ için $|k - \tilde k|$'nin integrali en çok $0.05$'tir ve sınır $e^{5.05} \cdot 0.05 \cdot e^5 = 1158$'dir. Gerçek hata $e^{5.05} - e^5 = 7.6$'dır. Sınır doğrudur, ama hatayı, baştan beri en büyük değerindeymiş gibi ele alır.
:::

$E_\beta(M \Gamma(\beta) T^\beta)$ çarpanı $T$ ile hızla büyür. Uzun süreler için böyle sınırlar az şey söyler; @sec:volt-paley-wiener kısmı daha fazlasını söylemenin bir yolunu bulur.

::: check chk:volt-comparison
1. $v$, $v(t) \le 2 + 3 \int_0^t v(s) \, ds$ ile sürekli olsun. $v(t)$'yi sınırlayın.
2. @thm:volt-comparison teoremini, $k \ge 0$ ile $v \ge g + Kv$ eşitsizliği için ifade edin. Bunu teoremden nasıl ispatlarsınız?
3. $k \ge 0$ ve $k \le \tilde k$, ikisi de sürekli, ve $g \ge 0$ olsun. Çözümlerin $u \le \tilde u$ eşitsizliğini sağladığını gösterin.
:::
