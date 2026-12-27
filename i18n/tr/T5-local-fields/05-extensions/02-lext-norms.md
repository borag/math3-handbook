---
title: "Bir vektör uzayı üzerindeki normlar"
source: content/T5-local-fields/05-extensions/02-lext-norms.md
source_hash: "3b740d9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$, Arşimetçi olan ya da olmayan değerlemeli bir cisim ve $V$, $K$ üzerinde bir vektör uzayı olsun. N3'teki gibi, $V$ üzerinde bir [[norm]], $V$'den gerçek sayılara giden, $x \neq 0$ için $\lVert x \rVert > 0$ olan ve bütün $x, y \in V$ ve $c \in K$ için şunu sağlayan bir $x \mapsto \lVert x \rVert$ fonksiyonudur:
$$ \lVert cx \rVert = \lvert c \rvert \lVert x \rVert , \qquad \lVert x + y \rVert \leq \lVert x \rVert + \lVert y \rVert . $$
$a, b > 0$ sabitleriyle bütün $x \in V$ için $a\lVert x \rVert \leq \lVert x \rVert' \leq b\lVert x \rVert$ ise iki norma [[equivalent-norms|denk]] denir. O zaman yakınsak dizileri aynıdır ve Cauchy dizileri aynıdır.

$V$'nin bir $e_1, \dots, e_n$ tabanı için *maksimum normu* şudur:
$$ \Bigl\lVert \sum x_ie_i \Bigr\rVert_{\max} = \max_i \lvert x_i \rvert . $$ {#eq:lext-max-norm}
$K$ tam ise $V$ maksimum normu için tamdır, çünkü bir dizi ancak ve ancak bütün koordinatları birer Cauchy dizisi ise bir Cauchy dizisidir. $K$'nin bir $L$ genişlemesinin, $K$'ninkini genişleten bir mutlak değeri varsa bu mutlak değer, $K$-vektör uzayı olan $L$ üzerinde bir normdur.

::: theorem thm:lext-norms (Sonlu boyutta normlar)
$K$ değerlemeli tam bir cisim ve $V$, $K$ üzerinde sonlu boyutlu bir vektör uzayı olsun. O zaman $V$ üzerindeki herhangi iki norm denktir ve $V$ her norm için tamdır.
:::

::: proof
Bir $\lVert x \rVert$ normunu, bir $e_1, \dots, e_n$ tabanının maksimum normuyla karşılaştırıyoruz. Bir yön hiçbir varsayım gerektirmez: $b = \sum_i \lVert e_i \rVert$ ile $\lVert x \rVert \leq b\lVert x \rVert_{\max}$'tır. Öteki yön için $n$ üzerinde tümevarım kullanıyoruz. $n = 0$ için ispatlanacak bir şey yoktur.

$n \geq 1$ olsun ve $W_i$, tabanı $\{e_j : j \neq i\}$ olan alt uzay olsun. Tümevarım gereğince $W_i$, $\lVert x \rVert$ normu için tamdır. Demek ki $W_i$, $V$'de kapalı bir kümedir (@thm:cmpl-closed-subspace) ve $e_i + W_i$ de öyledir, çünkü bir öteleme uzaklıkları korur. $e_i + W_i$ kümesi $0$'ı içermez. Dolayısıyla şunu sağlayan bir $\rho > 0$ vardır:
$$ \lVert e_i + w \rVert \geq \rho \quad \text{şunların her biri için: } w \in W_i \text{ ve bütün } i . $$ {#eq:lext-distance}

Şimdi $x = \sum x_ie_i \neq 0$ olsun ve $x_j$, mutlak değeri en büyük olan bir koordinat olsun. O zaman $x_j^{-1}x \in e_j + W_j$'dir. Demek ki $\lVert x \rVert \geq \rho\lvert x_j \rvert = \rho\lVert x \rVert_{\max}$ olur.

Demek ki her norm maksimum normuna denktir ve $V$ onun için tamdır.
:::

::: lean thm:lext-norms
:::

$K = \mathbb{R}$ ise kompakt birim küreyle daha kısa bir ispat vardır (@prop:nsp-norms-equivalent). Bizim $K$'mizin yerel kompakt olması gerekmez ve ispat yalnızca $K$'nin tam olmasını kullanır.

@fig:lext-norms, $K = \mathbb{Q}_3$ için $K^2$ üzerinde iki norm gösterir. Bunlar maksimum normu ve şu normdur:
$$ \lVert (x, y) \rVert' = \max(\lvert x \rvert, 3\lvert x - y \rvert) , \qquad \lVert (x, y) \rVert_{\max} \leq \lVert (x, y) \rVert' \leq 3\lVert (x, y) \rVert_{\max} . $$

::: figure fig:lext-norms {fig=t5-lext-norms width=0.8}
$3$ modülündeki sınıfların $81$ kareye böldüğü $\frac13\mathbb{Z}_3 \times \frac13\mathbb{Z}_3$ karesi. Maksimum normunun birim yuvarı $\mathbb{Z}_3 \times \mathbb{Z}_3$'tür ve $9$ karesi vardır. $\lVert (x, y) \rVert'$ normunun birim yuvarı, $x \in \mathbb{Z}_3$ ve $x \equiv y \pmod 3$ olan $3$ kareden oluşur. Bu yuvar, maksimum normunun $3\mathbb{Z}_3 \times 3\mathbb{Z}_3$ yuvarını (sol alttaki kareyi) içerir.
:::

::: corollary cor:lext-unique (En çok bir genişleme) {lean="none: Mathlib has the uniqueness of the spectral norm among power-multiplicative norms, but not the form of the corollary for absolute values on any extension"}
$K$ değerlemeli tam bir cisim ve $L$, $K$'nin sonlu bir genişlemesi olsun.

1. $L$ üzerinde $K$'ninkini genişleten en çok bir mutlak değer vardır ve $L$ onun için tamdır.
2. $M$, $K$'nin, $K$'ninkini genişleten bir mutlak değeri olan herhangi bir genişlemesi olsun ve $L \subseteq M$ olsun. O zaman $L$, $M$'de kapalı bir kümedir.
:::

::: proof
1. Böyle her mutlak değer, $K$-vektör uzayı olan $L$ üzerinde bir normdur, dolayısıyla $L$ tamdır. $\lvert x \rvert_1$ ve $\lvert x \rvert_2$ bunlardan ikisi olsun. Bunlar norm olarak denktir, dolayısıyla öyle bir $b > 0$ vardır ki bütün $x \in L$ için $\lvert x \rvert_1 \leq b\lvert x \rvert_2$ olur. $x$ yerine $x^m$ koyup $m$-inci kökü alın. Bu, bütün $m \geq 1$ için $\lvert x \rvert_1 \leq b^{1/m}\lvert x \rvert_2$, dolayısıyla $\lvert x \rvert_1 \leq \lvert x \rvert_2$ verir. Simetri gereğince ikisi eşittir.
2. 1\. madde gereğince $L$ cismi tamdır, dolayısıyla $M$'de kapalıdır (@thm:cmpl-closed-subspace).
:::

::: example ex:lext-norms-q (Tam olmayan bir cisim)
$K = \mathbb{Q}$, alışılmış mutlak değerle ve $V = \mathbb{Q}(\sqrt2) \subset \mathbb{R}$ olsun. $\mathbb{R}$'nin alışılmış mutlak değerini $1, \sqrt2$ tabanının maksimum normuyla karşılaştırıyoruz. $\sqrt2 - 1$'in kuvvetleri şunlardır:
$$ 3 - 2\sqrt2 , \quad -7 + 5\sqrt2 , \quad 17 - 12\sqrt2 , \quad \dots $$
Bunlar $\mathbb{R}$'de $0$'a yakınsar, ama maksimum normları olan $3, 7, 17, \dots$ sonsuza ıraksar. Demek ki iki norm denk değildir. İspat, kapalı bir alt uzaya gerek duyduğu yerde bozulur: $\mathbb{Q}$, alışılmış mutlak değer için $V$'de yoğundur.
:::

::: check chk:lext-norms
1. $\lVert (x, y) \rVert'$ için verilen eşitsizlikleri doğrulayın ve her birinin eşitlik olduğu noktalar bulun.
2. $K$ tam olsun. Sonlu boyutlu normlu $K$-vektör uzayları arasındaki her doğrusal dönüşüm neden süreklidir?
3. $L$, tam bir $K$ cisminin sonlu bir genişlemesi olsun. $a_m, b_m \in K$ ve $\alpha \in L$, $\alpha \notin K$ olmak üzere $a_m + b_m\alpha$ dizisi $L$'de yakınsar. $a_m$ ve $b_m$ yakınsar mı?
:::
