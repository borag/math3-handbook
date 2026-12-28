---
title: "Enerji"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/05-lagm-energy.md
source_hash: "53fed447"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1, kuvvetlerin bir potansiyeli olduğunda $T + U$'nun sabit olduğunu ispatladı. Bir Lagranjiyen sistemin yalnızca bir $L$ fonksiyonu vardır. Bu kısım enerjiyi $L$'nin içinde bulur.

## Enerji fonksiyonu

::: definition def:lagm-energy-function (Enerji fonksiyonu) {lean="none: math3-lean has this definition for a configuration space that is an open set of a vector space, not yet for every manifold"}
Bir $L$ Lagranjiyeninin enerji fonksiyonu, $TQ$ (ya da $TQ \times J$) üzerinde, her doğal haritada
$$ E(q, v, t) = \sum_{i=1}^n v^i\frac{\partial L}{\partial v^i}(q, v, t) - L(q, v, t) $$ {#eq:lagm-energy}
olan $E$ fonksiyonudur.
:::

Toplam, $s \mapsto L(p, sv, t)$'nin $s = 1$'deki türevidir. Bunun içinde koordinat yoktur, dolayısıyla $E$ her haritada aynı fonksiyondur.

::: theorem thm:lagm-energy (Enerjinin korunumu) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$(Q, L)$'nin her hareketi boyunca
$$ \frac{d}{dt}E(q, q', t) = -\frac{\partial L}{\partial t}(q, q', t) . $$ {#eq:lagm-energy-rate}
Demek ki $L$, $t$'ye bağlı değilse $E$ her hareket boyunca sabittir. Ayrıca $W$ matrisi $TQ$ üzerinde tersinirse, $E$, @prop:lagm-second-order-field önermesindeki $Z$ alanının bir [[first-integral|ilk integralidir]].
:::

::: proof
Bir hareket boyunca çarpım kuralı ve zincir kuralı şunu verir:
$$ \frac{dE}{dt} = \sum_i (q^i)''\frac{\partial L}{\partial v^i} + \sum_i (q^i)'\frac{d}{dt}\frac{\partial L}{\partial v^i} - \sum_i\frac{\partial L}{\partial q^i}(q^i)' - \sum_i\frac{\partial L}{\partial v^i}(q^i)'' - \frac{\partial L}{\partial t} . $$
Birinci ve dördüncü toplam birbirini götürür. İkinci ve üçüncü toplam, Lagrange denklemleri gereğince birbirini götürür. $Z$'nin her integral eğrisi bir hareketin yükseltmesidir, dolayısıyla $E$ onun boyunca sabittir.
:::

::: example ex:lagm-natural-energy (Doğal sistemler)
$T = \frac12\sum g_{ij}(q)v^i v^j$ ile $L = T - U$ olsun. O zaman $T(q, sv) = s^2T(q, v)$ olduğundan $\sum_i v^i\,\partial T/\partial v^i = 2T$'dir. Demek ki $E = 2T - (T - U) = T + U$'dur; bu, Bölüm 1'in toplam enerjisidir. $T \ge 0$ olduğundan, enerjisi $E$ olan bir hareket $U \le E$ olan yerde kalır. @fig:lagm-opening içindeki çift sarkaç durgun hâlden başlar, dolayısıyla enerjisi $E = -2\cos 2.5 - \cos 2 = 2.018434$'tür. Potansiyel enerjinin maksimumu, iki çubuğun da dik durduğu yerde $3$'tür. Demek ki hareket hiçbir zaman o konumun yakınına gelmez.
:::

::: example ex:lagm-one-degree (Bir serbestlik derecesi)
$n = 1$ ve $a > 0$ ile $L = \frac12 a(q)v^2 - U(q)$ olsun. Enerji bütün hareketi verir: $\frac12 a(q)q'^2 = E - U(q)$. $q' > 0$ olan yerde $q_1$'den $q_2$'ye geçen süre şudur:
$$ t_2 - t_1 = \int_{q_1}^{q_2}\sqrt{\frac{a(q)}{2(E - U(q))}} \, dq . $$ {#eq:lagm-quadrature}
$a = m$ için bu, Bölüm 1'in integralidir.
:::

::: pitfall pit:lagm-energy-not-t-plus-u (Enerji fonksiyonu $T + U$ olmak zorunda değildir)
Dönen halkadaki boncuk için @eq:lagm-hoop şunu verir:
$$ E = \tfrac12 mR^2\bigl( q'^2 - \Omega^2\sin^2 q \bigr) - mgR\cos q = (T + U) - mR^2\Omega^2\sin^2 q . $$ {#eq:lagm-hoop-energy}
$L$ fonksiyonu $t$'ye bağlı değildir, dolayısıyla $E$ sabittir. Ama $T + U = E + mR^2\Omega^2\sin^2 q$, $q$ ile değişir. @pit:lagm-moving-constraint içinde söylendiği gibi, motor boncuk üzerinde iş yapar. $E = T + U$ formülü, $v$'ye göre kuadratik bir kinetik enerji gerektirir.
:::

::: check chk:lagm-energy
1. $\mathbb{R}$ üzerinde $L = \frac12 v^2 + a(q)v - U(q)$'nun enerji fonksiyonunu bulun.
2. Bir sarkacın uzunluğu, bir elin değiştirdiği $\ell(t)$'dir. $\ell'' = 0$ olan bir anda, $L = \frac12 m(\ell^2v^2 + \ell'^2) + mg\ell\cos q$ için $\partial L/\partial t$'yi hesaplayın. $E$ ne zaman büyür?
3. $\mathbb{R}$ üzerindeki $L = \sqrt{1 + v^2}$ Lagranjiyeni $T - U$ biçiminde değildir. $E$'yi hesaplayın ve $q'$'nün sabit olduğu sonucuna varın.
:::
