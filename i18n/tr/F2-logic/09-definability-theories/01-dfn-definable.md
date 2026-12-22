---
title: Tanımlanabilir kümeler
source: content/F2-logic/09-definability-theories/01-dfn-definable.md
source_hash: "a24a08ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Serbest değişkenli bir formül, elemanlar hakkında bir şey söyler. Sabit bir yapıda formül, kendisinin doğru olduğu demetleri seçer. Bu kısım, bu yolla ortaya çıkan kümeleri inceler. Bu bölümde $\mathcal{L}$ birinci mertebeden bir dildir ve $\varphi(x_1, \dots, x_n)$ diye yazılan bir formülün serbest değişkenleri $x_1, \dots, x_n$ arasındadır.

## Tanım

::: definition def:dfn-definable (Tanımlanabilir küme)
$\mathfrak{A}$ bir $\mathcal{L}$-yapısı, $n \geq 1$ ve $B \subseteq A$ olsun. Bir $\varphi(x_1, \dots, x_n, y_1, \dots, y_m)$ formülü ve $b_1, \dots, b_m \in B$ elemanları için aşağıdaki eşitlik sağlanıyorsa, $X \subseteq A^n$ kümesine $\mathfrak{A}$ içinde $B$'den parametrelerle **tanımlanabilir küme** (definable set) denir:
$$
X = \{ (a_1, \dots, a_n) \in A^n : \mathfrak{A} \models \varphi[a_1, \dots, a_n, b_1, \dots, b_m] \} .
$$
$b_j$ elemanları *parametrelerdir*. Bu $m = 0$ ile sağlanıyorsa $X$ kümesi *parametresiz* tanımlanabilirdir. O zaman $X$ için $\varphi(\mathfrak{A})$ yazarız. $\{a\}$ kümesi tanımlanabilirse $a$ elemanı tanımlanabilirdir.
:::

::: lean def:dfn-definable
:::

$A$'nın kendisinden alınan parametrelerle her sonlu küme tanımlanabilirdir: $b_1, \dots, b_k$ parametreleriyle $x = y_1 \vee \dots \vee x = y_k$ formülü $\{b_1, \dots, b_k\}$ kümesini tanımlar. Bu yüzden ilginç soru, hangi kümelerin parametresiz ya da az parametreyle tanımlanabilir olduğudur.

Tanımlanabilir kümeler, bağlaçların ve niceleyicilerin ifade ettiği küme işlemleri altında kapalıdır. $\varphi$ formülü $X$'i, $\psi$ formülü $Y$'yi tanımlıyorsa $\neg \varphi$ formülü $A^n \setminus X$'i, $(\varphi \wedge \psi)$ formülü $X \cap Y$'yi, $(\varphi \vee \psi)$ formülü $X \cup Y$'yi tanımlar. $\varphi(x_1, \dots, x_{n + 1})$ formülü $X \subseteq A^{n + 1}$ kümesini tanımlıyorsa $\exists x_{n + 1} \, \varphi$ formülü, $X$'in ilk $n$ koordinata izdüşümünü tanımlar.

## Örnekler

::: example ex:dfn-n-order (Sıralamalı doğal sayılarda tanımlanabilir kümeler)
$\mathfrak{A} = (\mathbb{N}, <)$ olsun. $\delta_0(x) = \neg \exists y \, (y < x)$ formülü $\{0\}$ kümesini tanımlar.
$$
\operatorname{succ}(x, y) = (x < y \wedge \neg \exists z \, (x < z \wedge z < y))
$$
$(n, n + 1)$ ikililerinin kümesini tanımlar. $\delta_{k + 1}(x) = \exists y \, (\delta_k(y) \wedge \operatorname{succ}(y, x))$ olsun. $k$ üzerinde tümevarımla $\delta_k$, $\{k\}$ kümesini tanımlar. Böylece her sayı parametresiz tanımlanabilirdir; $\mathbb{N}$'nin her sonlu alt kümesi ve bunların her tümleyeni de öyledir.

Ama $\mathbb{N}$'nin alt kümelerinin çoğu tanımlanabilir değildir. $\{<\}$ dili sayılabilirdir, bu yüzden @lem:henk-formulas-countable lemmasındaki gibi sayılabilir çoklukta formül vardır. Parametre seçimleri de sayılabilir çoklukta olduğundan, parametrelerle bile $\mathbb{N}$'nin sayılabilir çoklukta alt kümesi tanımlanabilirdir. $\mathcal{P}(\mathbb{N})$ kümesi sayılamazdır (@cor:card-power-nat-uncountable).
:::

::: example ex:dfn-z-plus (Toplamayla tam sayılar)
$\mathfrak{A} = (\mathbb{Z}, +)$ olsun. $x + x = x$ formülü $\{0\}$ kümesini tanımlar. $\exists y \, (x = y + y)$ formülü çift sayıların kümesini tanımlar. Toplam $(y + y) + y$ diye okunmak üzere $\exists y \, (x = y + y + y)$ formülü $3$'ün katlarını tanımlar.
:::

::: example ex:dfn-reals (Gerçek sayılar cismi)
$\mathfrak{A} = (\mathbb{R}, +, \cdot, 0, 1)$ olsun. Sıralama parametresiz tanımlanabilirdir:
$$
x \leq y \quad \text{ancak ve ancak} \quad \mathfrak{A} \models \exists z \, (y = x + z \cdot z) [x, y] ,
$$
çünkü $y - x \geq 0$ olan sayılar tam olarak karelerdir. Bu yüzden gerçek sayılar cismi hakkındaki formüllerde $\leq$ ve $<$ işaretlerini kısaltma olarak kullanabiliriz. Düzlemde kapalı birim disk $\exists z \, (x \cdot x + y \cdot y + z \cdot z = 1)$ ile, parabol $y = x \cdot x$ ile, köşegenin altındaki yarı düzlem $y \leq x$ ile tanımlanır. @fig:dfn-definable-sets üç kümeyi gösteriyor.
:::

::: figure fig:dfn-definable-sets {fig=f2-dfn-definable-sets width=0.95}
$\mathbb{R}^2$'nin gerçek sayılar cisminde parametresiz tanımlanabilen üç alt kümesi. Solda: $\exists z \, (x \cdot x + y \cdot y + z \cdot z = 1)$ ile tanımlanan kapalı birim disk. Ortada: $y = x \cdot x$ parabolü. Sağda: $\exists z \, (x = y + z \cdot z)$ ile tanımlanan $y \leq x$ yarı düzlemi. Her formül yalnızca $+$, $\cdot$, $0$ ve $1$ sembollerini kullanır.
:::

## Otomorfizmalar

Bir kümenin tanımlanabilir olmadığını nasıl gösteririz? Sonsuz çoklukta formül vardır ve hepsini deneyemeyiz. Yapı bize bir araç verir. $\mathfrak{A}$'nın bir *otomorfizması*, @def:fol-isomorphism anlamında $\mathfrak{A}$'dan $\mathfrak{A}$'ya bir izomorfizmadır.

::: theorem thm:dfn-automorphism (Otomorfizmalar tanımlanabilir kümeleri korur)
$\pi$, $\mathfrak{A}$'nın bir otomorfizması olsun. $X \subseteq A^n$ kümesi $B$'den parametrelerle tanımlanabilir olsun ve her $b \in B$ için $\pi(b) = b$ olsun. O zaman her $a_1, \dots, a_n \in A$ için
$$
(a_1, \dots, a_n) \in X \quad \text{ancak ve ancak} \quad (\pi(a_1), \dots, \pi(a_n)) \in X .
$$
Yani $\pi$, $X$'i $X$'in üzerine taşır.
:::

::: proof
$\varphi(x_1, \dots, x_n, y_1, \dots, y_m)$ ve $b_1, \dots, b_m \in B$, $X$'i tanımlasın. $s$, $s(x_i) = a_i$ ve $s(y_j) = b_j$ olan bir atama olsun. @thm:fol-isomorphism-invariance gereğince ancak ve ancak $\mathfrak{A} \models \varphi[\pi \circ s]$ ise $\mathfrak{A} \models \varphi[s]$ olur. $\pi \circ s$ ataması $x_i$'yi $\pi(a_i)$'ye, $y_j$'yi $\pi(b_j) = b_j$'ye gönderir. Böylece ancak ve ancak $(\pi(a_1), \dots, \pi(a_n)) \in X$ ise $(a_1, \dots, a_n) \in X$ olur. O zaman $\pi(X) \subseteq X$ olur ve her $c \in X$, $a = \pi^{-1}(c)$ için $\pi(a)$'dır; $a$ da aynı denklik gereğince $X$'tedir. Yani $\pi(X) = X$.
:::

::: lean thm:dfn-automorphism
:::

::: example ex:dfn-n-in-z (Tam sayılar içinde doğal sayılar)
$(\mathbb{Z}, +)$ içinde $\pi(x) = -x$ dönüşümü birebir örtendir ve $\pi(x + y) = -x - y = \pi(x) + \pi(y)$ olur. Yani $\pi$ bir otomorfizmadır. $\pi$, $1 \in \mathbb{N}$ elemanını $-1 \notin \mathbb{N}$ elemanına gönderir. @thm:dfn-automorphism gereğince $\mathbb{N}$, $(\mathbb{Z}, +)$ içinde parametresiz tanımlanabilir değildir. @fig:dfn-automorphism dönüşümü gösteriyor. Aynı şekilde $(\mathbb{Z}, +)$ içinde $0$ dışında hiçbir eleman tanımlanabilir değildir.
:::

::: figure fig:dfn-automorphism {fig=f2-dfn-automorphism width=0.9}
$(\mathbb{Z}, +)$'nın $x \mapsto -x$ otomorfizması. $0$'ı sabit tutar ve $n$ ile $-n$'nin yerini değiştirir. Dolu noktalarla çizilen $\mathbb{N}$ kümesi kendi üzerine taşınmaz, bu yüzden hiçbir parametresiz formül onu tanımlamaz. Çift sayıların kümesi kendi üzerine taşınır; olması gereken de budur, çünkü $\exists y \, (x = y + y)$ onu tanımlar.
:::

::: example ex:dfn-q-order (Sıralamasıyla rasyonel sayılar)
$(\mathbb{Q}, <)$ içinde her $a, b \in \mathbb{Q}$ için $x \mapsto x + (b - a)$ dönüşümü, $a$'yı $b$'ye gönderen bir otomorfizmadır. Parametresiz tanımlanabilen bir $X \subseteq \mathbb{Q}$ kümesi, $a$'yı içerir içermez $b$'yi de içerir. Yani $X = \emptyset$ ya da $X = \mathbb{Q}$ olur. Bir $c$ parametresiyle daha çok küme ortaya çıkar; örneğin $\{c\}$ ve $x < c$ olan $x$'lerin aralığı. @sec:dfn-quantifier-elimination, $\mathbb{Q}$'nun tanımlanabilir bütün alt kümelerini bulur.
:::

Yöntemin sınırları vardır. Bir yapının birim dönüşümden başka otomorfizması olmayabilir; $(\mathbb{N}, <)$ böyledir ve o zaman teorem hiçbir şey söylemez. $(\mathbb{N}, <)$ içinde her sayının tanımlanabilir olduğunu bulduk ama bu, her alt kümenin tanımlanabilir olduğu anlamına gelmez. Bu tür yapılar için başka araçlara ihtiyacımız vardır: @sec:dfn-ef-games kısmındaki oyunlar ve @sec:dfn-quantifier-elimination kısmındaki niceleyici eleme.

::: check chk:dfn-definable
1. $(\mathbb{N}, <)$ içinde parametresiz $\{1\}$ kümesini tanımlayan bir formül verin.
2. $\{0\}$ kümesi $(\mathbb{Z}, +)$ içinde parametresiz tanımlanabilir mi? $\{1\}$ kümesi?
3. $\mathfrak{A}$, evreni $A$ sayılamaz olan ve sayılabilir bir dil için bir yapı olsun. $A$'nın en az bir elemanının parametresiz tanımlanabilir olmadığını gösterin.
:::
