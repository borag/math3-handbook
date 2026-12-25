---
title: Çok değişkenli indeks
source: content/T8-diophantine-approximation/08-roth/02-drot-index.md
source_hash: "28e711ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 7, iki değişkenli bir polinomun sıfırını indeksiyle ölçtü (@def:dsie-index). Roth'un ispatı $m$ değişken ve bunların her biri için bir ağırlık gerektirir.

## Bölünmüş türevler

$K$, karakteristiği $0$ olan bir cisim olsun; bize $K = \mathbb{R}$ ve $K = \mathbb{Q}$ gerekiyor. $x = (x_1, \dots, x_m)$ yazarız ve $I = (i_1, \dots, i_m) \in \mathbb{Z}_{\geq0}^m$ için $x^I = x_1^{i_1}\cdots x_m^{i_m}$ ve $\lvert I\rvert = i_1 + \dots + i_m$ yazarız. $J = (j_1, \dots, j_m)$ için *bölünmüş türev* şudur:
$$ \partial_JP = \frac1{j_1!\cdots j_m!}\,\frac{\partial^{\lvert J\rvert}P}{\partial x_1^{j_1}\cdots\partial x_m^{j_m}} . $$ {#eq:drot-divided}
Bölünmüş türev bir tek terimliyi şuna gönderir (@eq:dsie-divided $m = 2$ durumunu içerir):
$$ \partial_Jx^I = \binom{i_1}{j_1}\cdots\binom{i_m}{j_m}\,x^{I-J} , $$ {#eq:drot-divided-monomial}
ve bu, bütün $h$ için $j_h \leq i_h$ olmadıkça $0$'dır. Bir $\beta \in K^m$ noktasında Taylor formülü şöyledir:
$$ P(x) = \sum_J\partial_JP(\beta)\,(x_1 - \beta_1)^{j_1}\cdots(x_m - \beta_m)^{j_m} . $$ {#eq:drot-taylor}
Bölüm 7'deki gibi $H(P)$, $P$'nin katsayılarının mutlak değerlerinin en büyüğü olsun ve her $h$ için $P$'nin $x_h$'ye göre derecesi en çok $d_h$ olsun.

1. $P$'nin katsayıları tam sayıysa, @eq:drot-divided-monomial gereğince $\partial_JP$'nin katsayıları da tam sayıdır.
2. $H(\partial_JP) \leq 2^{d_1+\dots+d_m}H(P)$ olur, çünkü $\binom{i_h}{j_h} \leq 2^{i_h} \leq 2^{d_h}$ sağlanır ve $P$'nin hiçbir iki tek terimlisi $\partial_JP$'nin aynı tek terimlisini vermez.

Olağan türevler $j_1!\cdots j_m!$ çarpanlarını verirdi ve $c^{d_1+\dots+d_m}$ biçimindeki hiçbir sınır bunları tutamaz.

## İndeks

::: definition def:drot-index (Çok değişkenli indeks)
$d_h > 0$ gerçek sayılar olmak üzere $d = (d_1, \dots, d_m)$ olsun ve $\beta \in K^m$ olsun. $K[x_1, \dots, x_m]$ içindeki bir $P \neq 0$ polinomunun $\beta$ noktasında $1/d_1, \dots, 1/d_m$ ağırlıklarıyla *indeksi* şudur:
$$ i_{(d;\beta)}(P) = \min\Bigl\{\frac{j_1}{d_1} + \dots + \frac{j_m}{d_m} : \partial_JP(\beta) \neq 0\Bigr\} . $$ {#eq:drot-index}
$0$ polinomunun indeksi $\infty$'dur. $d$ ve $\beta$ sabitse $\operatorname{ind}P$ yazarız.
:::

$m = 2$ için bu, @def:dsie-index içindeki [[index-of-polynomial|indeks]] ile aynıdır. $j_1/d_1 + \dots + j_m/d_m$ sayısına $J$'nin *ağırlığı* deriz. Demek ki indeks, sıfırdan farklı bir Taylor katsayısının en küçük ağırlığıdır ve ancak ve ancak $P(\beta) \neq 0$ ise $0$'dır. Büyük bir indeks, $P$'nin $\beta$ yakınında küçük olduğunu söyler: $0 < \delta < 1$ olmak üzere bütün $h$ için $\lvert x_h - \beta_h\rvert \leq \delta^{1/d_h}$ ise, @eq:drot-taylor içindeki $w$ ağırlıklı bir terim en çok $\lvert\partial_JP(\beta)\rvert\,\delta^w$ olur.

::: example ex:drot-index-box (Kutudaki düzlem)
$m = 3$, $d = (6, 4, 3)$ ve $\beta = (0, 0, 0)$ olsun. Dereceleri en çok $6$, $4$ ve $3$ olan bir polinomun $7 \cdot 5 \cdot 4 = 140$ katsayısı vardır: kutunun her $J$ noktası için bir tane. $\operatorname{ind}P \geq t$ olması için $\frac{j_1}6 + \frac{j_2}4 + \frac{j_3}3 < t$ koşulunu sağlayan katsayılar sıfır olmalıdır. $t = 1$ için bunlar, $(6, 0, 0)$, $(0, 4, 0)$ ve $(0, 0, 3)$ noktalarından geçen bir düzlemin altındaki $27$ noktadır. Orta değer olan $t = \frac32$ için bunlar $66$ noktadır: $66$ nokta o düzlemin yukarısında kalır, $8$ nokta da düzlemin üzerindedir.
:::

@fig:drot-index kutuyu ve $t = 1$ için düzlemi gösterir. Kısım 8.3, büyük $m$ için ortanın biraz altındaki bir düzlemin yalnızca küçük bir parça kestiğini gösterir.

::: figure fig:drot-index {fig=t8-drot-index width=0.8}
$0 \leq j_1 \leq 6$, $0 \leq j_2 \leq 4$, $0 \leq j_3 \leq 3$ kutusunun $140$ noktası ve $\frac{j_1}6 + \frac{j_2}4 + \frac{j_3}3 = 1$ düzlemi. Düzlemin altındaki $27$ noktanın içi boştur.
:::

## Kurallar

::: proposition prop:drot-index-rules (İndeks için kurallar) {lean="none: Mathlib does not have this index"}
$d$ ile $\beta$'yı sabit tutalım ve $P, Q \in K[x_1, \dots, x_m]$ olsun. $t + \infty = \infty$ kuralını kullanırız.

1. $\operatorname{ind}(P + Q) \geq \min(\operatorname{ind}P, \operatorname{ind}Q)$.
2. $\operatorname{ind}(PQ) = \operatorname{ind}P + \operatorname{ind}Q$.
3. $\operatorname{ind}(\partial_JP) \geq \operatorname{ind}P - \frac{j_1}{d_1} - \dots - \frac{j_m}{d_m}$.
4. $P \neq 0$ polinomunun her $h$ için $x_h$'ye göre derecesi en çok $d_h$ ise $\operatorname{ind}P \leq m$ olur.
:::

::: proof
Kural 1-3, $m = 2$ için @prop:dsie-index-rules önermesidir ve oradaki ispat bir değişiklikle her $m$ için geçerlidir. Kural 2'de, en küçük ağırlıklı üsler arasından sözlük sırasına göre en küçük olanı alırız. Bu sıra tamdır ve $e' + e'' = e_1 + e_2$ ile birlikte $e' \geq e_1$ ve $e'' \geq e_2$ olması $e' = e_1$ ve $e'' = e_2$ verir. Demek ki $PQ$'nun $e_1 + e_2$'deki katsayısı, önceki gibi, sıfırdan farklı katsayıların tek bir çarpımıdır.

Kural 4 için $\beta = 0$ alabiliriz, çünkü $P(x + \beta)$ aynı derecelere sahiptir. $J$, $P$'nin tek terimlilerinin üsleri arasında sözlük sırasına göre en büyüğü olsun. $P$'nin bir $x^I$ tek terimlisi için $\partial_Jx^I \neq 0$ ise, her koordinatta $I \geq J$ olur; bu yüzden sözlük sırasına göre $I \geq J$ ve $I = J$ olur. Dolayısıyla $\partial_JP$, $x^J$'nin sıfırdan farklı sabit katsayısıdır. Ağırlığı en çok $\frac{d_1}{d_1} + \dots + \frac{d_m}{d_m} = m$ olur.
:::

::: pitfall pit:drot-index-point (İndeks noktaya ve ağırlıklara bağlıdır)
$(x - 1)^2(y - 1)$ polinomunun $(1, 1)$ noktasındaki indeksi $d = (2, 1)$ için $2$, $d = (1, 1)$ için $3$ ve $d = (3, 3)$ için $1$'dir (@exr:drot-index-example). $(1, 2)$ noktasındaki indeksi $\frac2{d_1}$'dir.
:::

::: check chk:drot-index
1. $x_1x_2x_3 - 1$ polinomunun $(1, 1, 1)$ noktasında $d = (1, 1, 1)$ için indeksini bulun.
2. $P$'nin $x_h$'ye göre derecesi en çok $d_h$ olsun. $\operatorname{ind}P \geq \frac m2$ ve $J = (1, 0, \dots, 0)$ ise $\partial_JP$'nin indeksi en az kaçtır?
3. $x_h$'ye göre derecesi en çok $d_h$ olan bir $P \neq 0$ için $\operatorname{ind}P = m$ olmasının mümkün olduğunu gösterin.
:::
