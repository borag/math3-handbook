---
title: Parametrik biçim
source: content/T8-diophantine-approximation/09-subspace-theorem/03-dsub-parametric.md
source_hash: "3ff1a8ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İspat, $Q$ parametresine bağlı bir dışbükey cisimler ailesine ve bunların $\mathbb{Z}^n$ için ardışık minimumlarına bakar (@def:dgeo-successive-minima). Bu kısımda $L_1, \dots, L_n$, $n$ değişkenli bağımsız gerçek formlardır, $M$ bunların katsayılarının matrisidir, yani $L(x) = Mx$ olur, ve $D = \det M$'dir.

## Cisimler

::: definition def:dsub-parametric-body (Parametrik cisim) {lean="none: Mathlib has no successive minima of a lattice"}
$c = (c_1, \dots, c_n) \in \mathbb{R}^n$ ve $c_1 + \dots + c_n = 0$ olsun, ayrıca $Q \geq 1$ olsun. *Parametrik cisim* şudur:
$$ \Pi_c(Q) = \{x \in \mathbb{R}^n : \lvert L_i(x)\rvert \leq Q^{c_i} \text{ şu değerler için: } i = 1, \dots, n\} . $$
Bu cismin $\lambda_i(Q) = \lambda_i(\Pi_c(Q), \mathbb{Z}^n)$ minimumlarına *$Q$'daki ardışık minimumlar* denir.
:::

Cisim, bir kutunun $M^{-1}$ altındaki görüntüsüdür, bu yüzden bir paralelyüzdür. Normu $\lvert x\rvert_{\Pi_c(Q)} = \max_i\lvert L_i(x)\rvert Q^{-c_i}$ olur, hacmi de bütün $Q$ değerleri için $2^n\prod_iQ^{c_i}/\lvert D\rvert = 2^n/\lvert D\rvert$ olur. @thm:dgeo-second-theorem içindeki madde 1 ve @cor:dgeo-second-general şunu verir:
$$ \frac{\lvert D\rvert}{n!} \leq \lambda_1(Q)\cdots\lambda_n(Q) \leq \frac{C_n}{2^n}\,\lvert D\rvert . $$ {#eq:dsub-product}
$n = 3$ için bu iki sabit $\frac16$ ve $C_3/8 = 9.923\ldots$ olur. $\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$ koşulunu sağlayan bir $x$ noktası $\lvert L_1(x)\cdots L_n(x)\rvert \leq Q^{-n\delta}$ eşitsizliğini sağlar.

@fig:dsub-body, $n = 2$, $x_1$ ve $\sqrt2\,x_1 - x_2$ formları ve $c = (1, -1)$ için cisimleri gösterir.

::: figure fig:dsub-body {fig=t8-dsub-body width=0.9}
$Q = 3, 8, 20$ için $\lvert x_1\rvert \leq Q$, $\lvert\sqrt2\,x_1 - x_2\rvert \leq 1/Q$ paralelkenarları. Bunlar $x_1/Q$ ve $Q(\sqrt2\,x_1 - x_2)$ koordinatlarında çizilmiştir ve bu koordinatlarda her biri $\lvert u\rvert \leq 1$ karesidir. $(2, 3)$, $(5, 7)$ ve $(12, 17)$ noktaları $\frac23$, $\frac58$ ve $\frac35$ birinci minimumlarına ulaşır.
:::

::: example ex:dsub-minima (Uzayda bir cismin minimumları)
$x_0$, $\sqrt2\,x_0 - x_1$, $\sqrt3\,x_0 - x_2$ formlarını ve $c = (1, -\frac12, -\frac12)$ vektörünü alın. Burada $\lvert D\rvert = 1$ olur. Cisim, iki sayı için Dirichlet teoremindeki gibi $\lvert q\rvert \leq Q$, $\lvert q\sqrt2 - p_1\rvert \leq Q^{-1/2}$, $\lvert q\sqrt3 - p_2\rvert \leq Q^{-1/2}$ ile verilir. Bir program, minimumları ve bunlara ulaşan vektörleri bulur.

| $Q$ | $\lambda_1$ | $\lambda_2$ | $\lambda_3$ | çarpım |
| --- | --- | --- | --- | --- |
| $10$ | $0.7$, vektör $(7, 10, 12)$ | $0.7672\ldots$, vektör $(3, 4, 5)$ | $0.9920\ldots$, vektör $(8, 11, 14)$ | $0.5328\ldots$ |
| $100$ | $0.41$, vektör $(41, 58, 71)$ | $0.9618\ldots$, vektör $(75, 106, 130)$ | $1.1269\ldots$, vektör $(22, 31, 38)$ | $0.4444\ldots$ |
| $1000$ | $0.5453\ldots$, vektör $(41, 58, 71)$ | $0.8150\ldots$, vektör $(280, 396, 485)$ | $1.142$, vektör $(1142, 1615, 1978)$ | $0.5075\ldots$ |

Bütün çarpımlar, @eq:dsub-product eşitsizliğinin söylediği gibi, $\frac16$ ile $9.92$ arasındadır.
:::

Bir $x$ vektörü için $t \mapsto \log\lvert x\rvert_{\Pi_c(e^t)} = \max_i(\log\lvert L_i(x)\rvert - c_it)$ fonksiyonu, doğrusal fonksiyonların maksimumudur. Bu yüzden $\log\lambda_i(e^t)$, $t$'ye göre bir kırık çizgidir ve @eq:dsub-product gereğince $n$ kırık çizginin toplamı sınırlıdır. @fig:dsub-minima-graph bunları @ex:dsub-minima için gösterir.

::: figure fig:dsub-minima-graph {fig=t8-dsub-minima-graph width=0.95}
@ex:dsub-minima içindeki cisim için $\log\lambda_1(Q)$, $\log\lambda_2(Q)$ ve $\log\lambda_3(Q)$ sayıları, $\log Q$ değerine karşı, $1 \leq Q \leq 10^4$ için. Her grafik bir kırık çizgidir. Kesikli çizilen toplamları $\log\frac16$ ile $\log 9.92$ arasında kalır.
:::

Kutupsal cisim @sec:dsub-three kısmında gereklidir. $L^*_i(y) = (M^{-\mathsf T}y)_i$ *dual formlar* olsun; böylece $y \cdot x = \sum_iL^*_i(y)L_i(x)$ olur. @prop:dgeo-polar içindeki madde 2 gereğince $\Pi_c(Q)$ cisminin kutupsalı, $\lvert u_i\rvert \leq Q^{c_i}$ kutusunun kutupsalının $M^{\mathsf T}$ katıdır. Madde 4 gereğince bu kutupsal, $\frac1n\Pi^\dagger$ ile $\Pi^\dagger$ arasındadır; burada $\Pi^\dagger$, $L^*_i$ formlarının $-c$ üsleriyle parametrik cismidir. $\mathbb{Z}^n$ kafesinin dual kafesi $\mathbb{Z}^n$'dir. $\mu_i(Q)$, $\Pi^\dagger$ cisminin minimumları olsun. O zaman $\mu_i \leq \lambda_i^* \leq n\mu_i$ olur ve @thm:dgeo-dual-minima şunu verir:
$$ \frac1n \leq \lambda_i(Q)\,\mu_{n+1-i}(Q) \leq c(n) , \qquad c(3) = 10.94\ldots . $$ {#eq:dsub-dual-minima}

## Parametrik teorem

::: theorem thm:dsub-parametric (Parametrik alt uzay teoremi) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
$L_1, \dots, L_n$ gerçek cebirsel katsayılı bağımsız formlar olsun, $\sum c_i = 0$ olmak üzere $c \in \mathbb{R}^n$ olsun ve $\delta > 0$ olsun. $\mathbb{Q}^n$ uzayının öyle sonlu sayıda öz alt uzayı vardır ki bunlar, $x \neq 0$ olan ve $\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$ eşitsizliğini en az bir $Q \geq 1$ için sağlayan her $x \in \mathbb{Z}^n$ noktasını içerir.
:::

Bu teoreme **parametrik alt uzay teoremi** (parametric subspace theorem) denir. Bir $A$ sabiti için $\lvert x\rvert \leq AQ^{\max c_i}$ olduğundan, istenen sonuç @thm:dsub-subspace teoreminden çıkar. $n = 3$ için ispat öbür yönde ilerler.

::: proposition prop:dsub-reduction (Parametrik teoremden teoreme) {lean="none: Mathlib has no successive minima of a lattice"}
$L_1, \dots, L_n$ gerçek cebirsel katsayılı bağımsız formlar olsun. @thm:dsub-parametric bu formlar için, her $c$ ve her $\delta > 0$ için geçerliyse, @thm:dsub-subspace da bu formlar için geçerlidir.
:::

::: proof
$x \neq 0$, @eq:dsub-subspace eşitsizliğini sağlasın. $K$ katsayıların ürettiği cisim, $d = [K : \mathbb{Q}]$ olsun ve $b \geq 1$, her katsayının $b$ katı bir cebirsel tam sayı olacak şekilde bir tam sayı olsun.

*En az bir $i$ için $L_i(x) = 0$ olan noktalar.* $L_i = 0$ gerçek hiperdüzleminin tam sayı noktaları $\mathbb{Q}^n$ uzayının bir $V_i$ alt uzayını gerer. Bu alt uzay özdür, çünkü $V_i \otimes \mathbb{R}$ hiperdüzlemin içindedir. Bu, $n$ alt uzay verir.

*Formların büyüklüğü.* Bütün $i$ değerleri için $L_i(x) \neq 0$ olsun. $L_i(x) \in K$ sayısının $b$'yi bölen bir paydası vardır ve eşlenikleri en çok $B\lvert x\rvert$ olur; burada $B$, bir katsayının en büyük eşleniğinin $n$ katıdır. Liouville eşitsizliği (@lem:dgsc-liouville) $\lvert L_i(x)\rvert \geq b^{-d}(B\lvert x\rvert)^{-(d-1)}$ verir. Bu yüzden, yalnızca formlara bağlı bir $Q_0 \geq 2$ ile, $\lvert x\rvert \geq Q_0$ için şu geçerlidir:
$$ \lvert x\rvert^{-d} \leq \lvert L_i(x)\rvert \leq \lvert x\rvert^2 \qquad (i = 1, \dots, n) . $$
$\lvert x\rvert < Q_0$ koşulunu sağlayan noktalar sonlu sayıdadır ve her biri gerdiği doğrunun üzerindedir.

*Üsler.* $\lvert x\rvert \geq Q_0$, $Q = \lvert x\rvert$ ve $a_i = \log\lvert L_i(x)\rvert/\log Q$ olsun; böylece $a_i \in [-d, 2]$ olur. @eq:dsub-subspace gereğince $s = a_1 + \dots + a_n < -\delta$ olur. $c_i = a_i - s/n$ alalım. O zaman $\sum c_i = 0$ olur ve şu geçerlidir:
$$ \lvert L_i(x)\rvert = Q^{c_i + s/n} < Q^{c_i - \delta/n} . $$
Demek ki $x$, $Q^{-\delta/n}\Pi_c(Q)$ içindedir.

*Kompaktlık.* $c$ üsleri $H = \{c : \sum c_i = 0, \lvert c_i\rvert \leq d + 2\}$ kompakt kümesindedir. $H$ kümesini, supremum normunda, merkezleri $c' \in H$ olan sonlu sayıda $\lvert c - c'\rvert \leq \delta/(2n)$ yuvarıyla örtelim. $c$, $c'$ çevresindeki yuvarın içindeyse $\lvert L_i(x)\rvert < Q^{c'_i - \delta/(2n)}$ olur, bu yüzden $x$, $Q^{-\delta/(2n)}\Pi_{c'}(Q)$ içindedir. Sonlu sayıdaki $c'$ merkezlerinin her biri için @thm:dsub-parametric, $\frac{\delta}{2n}$ ile, sonlu sayıda alt uzay verir.
:::

$R > 0$ için $\Pi_c(Q) = \Pi_{c/R}(Q^R)$ ve $Q^{-\delta} = (Q^R)^{-\delta/R}$ olur. Bu yüzden $c$ ve $\delta$ için @thm:dsub-parametric, $c/R$ ve $\delta/R$ için olan teoremdir ve bütün $i$ değerleri için $\lvert c_i\rvert \leq 1$ olduğunu varsayabiliriz.

::: check chk:dsub-parametric
1. @ex:dsub-minima içindeki $\Pi_c(Q)$ cisminin hacmini formların matrisinden hesaplayın.
2. @prop:dsub-reduction ispatında $a_i$ üsleri neden alttan sınırlıdır?
3. $n = 2$ için @eq:dsub-product içinde $9.92$ yerine hangi sabit gelir?
:::
