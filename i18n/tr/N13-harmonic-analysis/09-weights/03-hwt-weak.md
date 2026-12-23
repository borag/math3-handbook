---
title: "Zayıf sınır"
source: content/N13-harmonic-analysis/09-weights/03-hwt-weak.md
source_hash: "f5deaa55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:hwt-necessary gereğince $A_p$ koşulu @eq:hwt-question sınırı için gereklidir. Bu koşulun zayıf tipten sınıra denk olduğunu ispatlarız. Sonraki bütün ispatlar koşulu şu biçimde kullanır.

::: proposition prop:hwt-means (Ortalamalar ve ağırlıklı ortalamalar) {lean="none: it is Hölder's inequality for the pair of a weight and its dual"}
$1 \le p < \infty$ ve $w \in A_p$ olsun. Her $Q$ küpü ve her ölçülebilir $f \ge 0$ için
$$ (f_Q)^p \le \frac{[w]_{A_p}}{w(Q)} \int_Q f^p \, w \, dx . $$ {#eq:hwt-mean}
Özel olarak, her ölçülebilir $E \subseteq Q$ kümesi için
$$ \Big( \frac{|E|}{|Q|} \Big)^p \le [w]_{A_p} \, \frac{w(E)}{w(Q)} . $$ {#eq:hwt-share}
:::

::: proof
$p > 1$ olsun. $f = f w^{1/p} \cdot w^{-1/p}$ için Hölder eşitsizliği, $w^{-p'/p} = v$ ile, şunu verir:
$$ (f_Q)^p \le \frac{1}{|Q|^p} \int_Q f^p \, w \, dx \cdot \Big( \int_Q v \, dx \Big)^{p - 1} = \frac{(v_Q)^{p-1}}{|Q|} \int_Q f^p \, w \, dx . $$
$(v_Q)^{p-1} \le \frac{[w]_{A_p}}{w_Q}$ ve $w_Q |Q| = w(Q)$ olduğundan bu, @eq:hwt-mean eşitsizliğidir. $p = 1$ için @eq:hwt-a1 gereğince $Q$ üzerinde hemen her yerde $1 \le \frac{[w]_{A_1}}{w_Q} w$'dir. $f$ ile çarpın ve integral alın. $f = 1_E$ ile @eq:hwt-share eşitsizliğini elde ederiz.
:::

Demek ki $w \in A_p$ ise $L^p(w)$'deki bir fonksiyon yerel integrallenebilirdir. @eq:hwt-share içinde, bir kümenin küpteki payı küçük değilse ağırlığı da küçük olamaz.

::: theorem thm:hwt-weak (Ağırlıklı zayıf sınır) {lean="none: new; Mathlib has no weighted bound of a maximal function"}
$w$ bir ağırlık ve $1 \le p < \infty$ olsun. Şunlar denktir.

1. $w \in A_p$.
2. Öyle bir $C$ sabiti vardır ki bütün ölçülebilir $f$'ler ve bütün $\alpha > 0$ için
$$ w(\{Mf > \alpha\}) \le \frac{C}{\alpha^p} \int |f|^p \, w \, dx . $$ {#eq:hwt-weak}

Madde 1 geçerliyse, $N_n$, @thm:hmx-radon teoremindeki sayı olmak üzere, $C = N_n \, (2^n / \omega_n)^p \, [w]_{A_p}$ alabiliriz. Madde 2 geçerliyse $[w]_{A_p} \le (\omega_n n^{n/2})^p \, C$'dir.
:::

1'den 2'ye yön için $M$'yi her noktada $d\mu = w \, dx$ ölçüsünün $M_\mu$ maksimal fonksiyonuyla karşılaştırırız. Bunun her Radon ölçüsü için, ortak bir sabitle, bir zayıf sınırı vardır.

::: proof
*1'den 2'ye.* Sağdaki integralin sonlu olduğunu varsayabiliriz. $\mu = w \, dx$ olsun. $B$, $x$ merkezli bir yuvar, $Q$, merkezi $x$ ve kenarı $B$'nin çapı olan küp olsun. O zaman $B \subset Q$ ve $|Q| = \frac{2^n}{\omega_n} |B|$'dir. @eq:hwt-mean eşitsizliğini $|f| 1_B$ fonksiyonu için ve $\mu(B) \le \mu(Q)$'yu kullanırız:
$$ \Big( \frac{1}{|B|} \int_B |f| \, dy \Big)^p = \Big( \frac{2^n}{\omega_n} \Big)^p \big( (|f| 1_B)_Q \big)^p \le \Big( \frac{2^n}{\omega_n} \Big)^p \frac{[w]_{A_p}}{\mu(B)} \int_B |f|^p \, d\mu . $$
$x$ merkezli bütün $B$ yuvarları üzerinden supremum her noktada şunu verir:
$$ (Mf)^p \le \Big( \frac{2^n}{\omega_n} \Big)^p [w]_{A_p} \, M_\mu(|f|^p) . $$ {#eq:hwt-pointwise}
Burada $M_\mu$, $\mu$ Radon ölçüsünün merkezli maksimal fonksiyonudur ve $|f|^p \in L^1(\mu)$'dür. Demek ki @thm:hmx-radon teoreminin 2. maddesi $\mu\{Mf > \alpha\}$'yı $N_n (2^n/\omega_n)^p [w]_{A_p} \, \alpha^{-p} \int |f|^p \, d\mu$ ile sınırlar.

*2'den 1'e, $p > 1$.* $Q$ bir küp ve $\varepsilon > 0$ olsun. $f = (w + \varepsilon)^{1 - p'} 1_Q$ alın. Bu, Kısım 9.1'in fonksiyonudur, ama şimdi sınırlıdır, dolayısıyla $0 < f_Q < \infty$'dur. $p(1 - p') = -p'$ olduğundan $Q$ üzerinde $f^p w \le (w + \varepsilon)^{1 - p'} = f$'dir. $c = (\omega_n n^{n/2})^{-1}$ ve $0 < \alpha < c f_Q$ olsun. @eq:hwt-lower gereğince $Q$ üzerinde $Mf > \alpha$'dır. Demek ki @eq:hwt-weak, $\alpha^p \, w(Q) \le C \, |Q| \, f_Q$ verir. $\alpha \to c f_Q$ yaparız, $|Q| f_Q$'ya böleriz ve $w_Q (f_Q)^{p-1} \le c^{-p} C$ elde ederiz. $\varepsilon \to 0$ iken $f$ fonksiyonları artarak $v 1_Q$'ya yakınsar. Monoton yakınsaklık gereğince $w_Q (v_Q)^{p-1} \le c^{-p} C$'dir.

*2'den 1'e, $p = 1$.* $m$, $w$'nin $Q$ üzerindeki esas infimumu olsun, $\varepsilon > 0$ olsun ve $E = \{x \in Q : w(x) < m + \varepsilon\}$ olsun. O zaman $|E| > 0$'dır. $f = 1_E$ ve $\alpha < c \frac{|E|}{|Q|}$ için aynı biçimde $c \, \frac{|E|}{|Q|} \, w(Q) \le C \, w(E) \le C (m + \varepsilon) |E|$ elde ederiz. Demek ki $w_Q \le \frac Cc (m + \varepsilon)$'dur ve $\varepsilon \to 0$, @eq:hwt-a1 eşitsizliğini $\frac Cc$ ile verir.
:::

$p = 1$ için ikinci bir ispat vardır. @thm:hmx-weighted gereğince her ağırlık için $w(\{Mf > \alpha\}) \le \frac C\alpha \int |f| \, Mw \, dx$'tir ve $w \in A_1$ için $Mw \le C w$'dir.

$w \in A_p$ için zayıf sınır ve $\lVert Mf \rVert_\infty \le \lVert f \rVert_\infty$, @thm:hip-marcinkiewicz gereğince, $M$'nin her $q > p$ için $L^q(w)$ üzerinde sınırlı olduğunu verir, ama bunu $q = p$ için vermez. Bunun için $w$'nin bir $q < p$ için $A_q$'da da olması gerekir.

::: check chk:hwt-weak
1. $[w]_{A_2} = 4$ olan $w \in A_2$ alın ve $E$, bir $Q$ küpünün yarısı olsun. $E$'nin $w(Q)$'daki payı en az ne kadardır?
2. İspat neden $\mu$'nün, $x$'i içeren bütün yuvarlar üzerindeki maksimal fonksiyonunu değil de merkezli yuvarlarla $M_\mu$'yü kullanır?
3. Doğru üzerinde $w = |x|$ olsun. @eq:hwt-weak zayıf sınırı hangi $p$'ler için geçerlidir?
:::
