---
title: Temsil edilebilirlik
source: content/F5-computability/09-incompleteness-theorems/03-ginc-representability.md
source_hash: "80ad7c49"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F2, her hesaplanabilir fonksiyonun $\mathsf{Q}$ içinde temsil edilebilir olduğunu belirtti (@prop:inc-representability) ve köşegen lemmasını bunun üzerine kurdu. Bu kısım bunu ispatlar. Grafiğin $\Sigma_1$ ile tanımı yeterli değildir: $\mathsf{Q}$, doğru $m$ için $\mathrm{Graph}_P(\bar{n}, \bar{m})$ cümlesini ispatlar, ama standart olmayan modellerin elemanları dahil olmak üzere başka her $y$'yi de dışlamalıdır. Çare, en küçük tanığı istemektir ve bunun için $\mathsf{Q}$ bir elemanı bir sayı terimiyle karşılaştırabilmelidir.

$x \preceq y$ yazımını $\exists v \, (v + x = y)$ formülü için kullanın. $\mathfrak{N}$ içinde bu formül $x \leq y$ der. $v$ değişkeni solda durur. Böylece @def:pa-robinson içindeki Q4 ve Q5 aksiyomları sağdaki sayı terimiyle hesap yapabilir: her $n$ için $\mathsf{Q} \vdash a + \bar{n} = S^n(a)$ olur. Bu, teorinin dışında $n$ üzerinden tümevarımla görülür.

::: lemma lem:ginc-order (Sayı terimleriyle karşılaştırma) {lean="none: Mathlib has no proof system for first order logic"}
Her $n \in \mathbb{N}$ için:

1. $\mathsf{Q} \vdash x \preceq \bar{n} \to (x = \bar{0} \vee x = \bar{1} \vee \dots \vee x = \bar{n})$;
2. $\mathsf{Q} \vdash x \preceq \bar{n} \vee \bar{n} \preceq x$.
:::

::: proof
$\mathsf{Q}$'nun bir modelinde çalışın ve $n$ üzerinden tümevarım kullanın. Birinci maddede $n = 0$ için $v + x = 0$ olsun. $x \neq 0$ ise Q3 gereğince $x = S(u)$ olur ve Q5 ile Q1 gereğince $v + S(u) = S(v + u) \neq 0$ çıkar. Tümevarım adımında $v + x = S(\bar{n})$ olsun. $x = 0$ ise işimiz biter. Değilse $x = S(u)$ olur, dolayısıyla $S(v + u) = S(\bar{n})$ ve Q2 gereğince $v + u = \bar{n}$ olur. Tümevarım varsayımı gereğince $u$, $\bar{0}, \dots, \bar{n}$ değerlerinden biridir, yani $x$, $\bar{1}, \dots, \overline{n + 1}$ değerlerinden biridir.

İkinci maddede $n = 0$ için Q4 gereğince $x + 0 = x$ olur, yani $\bar{0} \preceq x$. Tümevarım adımında $x \preceq \bar{n}$ olduğunu varsayın. O zaman 1. madde gereğince $k \leq n$ olmak üzere $x = \bar{k}$ olur ve @prop:pa-numerals gereğince $\overline{n + 1 - k} + \bar{k} = \overline{n + 1}$ olur. Aksi hâlde $v + \bar{n} = x$ olur. $v = 0$ ise $x = \bar{n}$ ve $\bar{1} + x = \overline{n + 1}$ olur. $v = S(u)$ ise $x = S^{n+1}(u) = u + \overline{n + 1}$ olur, yani $\overline{n + 1} \preceq x$.
:::

::: theorem thm:ginc-representability (Temsil edilebilirlik teoremi) {lean="none: Mathlib has no proof system for first order logic"}
Her tam hesaplanabilir $f : \mathbb{N}^k \to \mathbb{N}$ fonksiyonu $\mathsf{Q}$ içinde temsil edilebilir. Her karar verilebilir $R \subseteq \mathbb{N}^k$ kümesi de öyledir (@def:inc-representable).
:::

::: proof
$k = 1$ alın; daha çok girdi hiçbir şeyi değiştirmez. @prop:ginc-graph gereğince, sınırlı bir $\varphi(x, y, c, d, t)$ için ancak ve ancak $\mathfrak{N} \models \exists c \, \exists d \, \exists t \, \varphi[n, m]$ ise $f(n) = m$ olur. $\theta(x, y, w)$ şu formül olsun:
$$ y < S(w) \wedge \exists c < S(w) \, \exists d < S(w) \, \exists t < S(w) \; \varphi(x, y, c, d, t) . $$
Bu formül sınırlıdır ve ancak ve ancak bir $w$ için $\theta(n, m, w)$ sağlanıyorsa $f(n) = m$ olur; o zaman $\theta(n, m, w)$ her daha büyük $w$ için de sağlanır. Şunu tanımlayın:
$$ \psi(x, y) = \exists w \, \bigl( \theta(x, y, w) \wedge \forall z \, (z \preceq w \to \forall u \, (\theta(x, u, z) \to u = y)) \bigr) . $$
$n$'yi sabitleyin, $m = f(n)$ alın ve $w_0$, $\theta(n, m, w_0)$ formülünü sağlasın.

Birincisi, $\bar{w}_0$ tanığıyla $\mathsf{Q} \vdash \psi(\bar{n}, \bar{m})$ olur. $\theta(\bar{n}, \bar{m}, \bar{w}_0)$ cümlesi doğru ve sınırlıdır, bu yüzden $\mathsf{Q}$ onu ispatlar (@prop:pa-delta-zero-absolute). $z \preceq \bar{w}_0$ ise @lem:ginc-order gereğince $j \leq w_0$ olmak üzere $z = \bar{j}$ olur. $\theta(\bar{n}, u, \bar{j})$ sağlanıyorsa $u < S(\bar{j})$ olur, dolayısıyla @prop:pa-numerals gereğince $l \leq j$ olmak üzere $u = \bar{l}$ olur. $l \neq m$ için sınırlı $\theta(\bar{n}, \bar{l}, \bar{j})$ cümlesi yanlıştır ve $\mathsf{Q}$ onu çürütür. Demek ki $u = \bar{m}$.

İkincisi, $\mathsf{Q} \vdash \forall y \, (\psi(\bar{n}, y) \to y = \bar{m})$ olur. $\mathsf{Q}$'nun bir modelinde $\psi(\bar{n}, b)$ sağlansın ve tanık $a$ olsun. @lem:ginc-order gereğince $\bar{w}_0 \preceq a$ ya da $a \preceq \bar{w}_0$ olur. Birinci durumda $z = \bar{w}_0$ ve $u = \bar{m}$ alın: o zaman $\bar{m} = b$ olur. İkinci durumda bir $j \leq w_0$ için $a = \bar{j}$ olur. O zaman $\theta(\bar{n}, b, \bar{j})$ formülünden $l \leq j$ olmak üzere $b = \bar{l}$ çıkar ve $\theta(\bar{n}, \bar{l}, \bar{j})$ doğrudur, dolayısıyla $l = m$ olur.

Karar verilebilir bir $R$ için $\psi$, $\chi_R$ gösterge fonksiyonunu temsil etsin. $\mathsf{Q} \vdash \bar{0} \neq \bar{1}$ olduğundan $\psi(x, \bar{1})$, $R$'yi temsil eder.
:::

Böylece F2'nin köşegen lemması (@thm:inc-diagonal) ve orada onun üzerine kurulan her şey artık ispatlara dayanır. $\psi$ formülü, bir sonraki kısmın fikrini zaten içerir. Altında rakibi olmayan bir tanık ister ve @lem:ginc-order, $\mathsf{Q}$'nun bu ikisini karşılaştırmasını sağlar.

Kısmi hesaplanabilir bir fonksiyon için aynı $\psi$ daha azını verir. $f(n)$ tanımsız olduğunda $\mathsf{Q}$ hiçbir $\psi(\bar{n}, \bar{m})$ cümlesini ispatlamaz, ama onları çürütmeyebilir de.

::: check chk:ginc-representability
1. $\mathsf{Q}$ neden $a + \bar{2} = S(S(a))$ eşitliğini ispatlar? Aynı ispat $\bar{2} + a$ için neye ihtiyaç duyardı?
2. İspatta $\theta$ neden $y < S(w)$ bileşenini içerir?
3. @lem:ginc-order kullanarak $\mathsf{Q} \vdash x \preceq \bar{2} \vee \bar{3} \preceq x$ olduğunu gösterin.
:::
