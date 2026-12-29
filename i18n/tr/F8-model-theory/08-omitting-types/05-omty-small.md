---
title: Sayılabilir doygun modeller
source: content/F8-model-theory/08-omitting-types/05-omty-small.md
source_hash: "1db72e6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Asal model en küçük sayılabilir modeldir. Öbür uçta, sayılabilir doygun bir model en büyüğüdür: @thm:mtyp-homogeneous-universal gereğince evrenseldir, dolayısıyla teorinin her sayılabilir modeli onun içine elemanter olarak gömülür. Bu kısım böyle bir modelin, ancak ve ancak teorinin sayılabilir çoklukta tipi varsa var olduğunu gösterir.

::: definition def:omty-small-theory (Küçük teori)
$\mathcal{L}$ sayılabilir bir dil olsun. Tam bir $T$ $\mathcal{L}$-teorisi, her $n \geq 1$ için $S_n(T)$ sayılabilirse bir **küçük teori**dir (small theory).
:::

“Küçük” sözcüğünün bu anlamının, @def:mtyp-big-model tanımındaki küçük kümelerle bir bağı yoktur.

İlk adım sonlu kümeler üzerindeki tipleri sayar. $\mathfrak{M} \models T$ ve $A = \{a_1, \dots, a_k\} \subseteq M$ olsun ve $a = (a_1, \dots, a_k)$ yazın. $p(y) \in S_1(A)$ için $p^\flat$, $\psi(a, y) \in p$ olan $\psi(x_1, \dots, x_k, y)$ $\mathcal{L}$-formüllerinin kümesi olsun. $c$, $\mathfrak{M}$'nin bir elemanter genişlemesinde $p$'yi gerçekliyorsa $p^\flat = \operatorname{tp}(a, c) \in S_{k+1}(T)$ olur. İki $p \neq p'$ tipi bir $\psi(a, y)$'de ayrılır, dolayısıyla $p^\flat \neq p'^\flat$ olur. Demek ki $p \mapsto p^\flat$ birebirdir ve $\lvert S_1(A) \rvert \leq \lvert S_{k+1}(T) \rvert$ olur.

::: theorem thm:omty-small (Sayılabilir doygun modeller)
$\mathcal{L}$ sayılabilir bir dil ve $T$, sonsuz modelleri olan tam bir $\mathcal{L}$-teorisi olsun. O zaman $T$'nin, ancak ve ancak $T$ küçükse sayılabilir doygun bir modeli vardır.
:::

::: proof
$\mathfrak{M}$ sayılabilir doygun bir model olsun. Sonsuzdur ve $\aleph_0$-doygundur. $A = \emptyset$ ile @lem:mtyp-one-variable gereğince $\mathfrak{M}$, $S_n(T)$'deki her tipi gerçekler. Bir sıralı bir tek tipi gerçekler ve $M^n$ sayılabilirdir, dolayısıyla $S_n(T)$ sayılabilirdir.

Tersine, $T$ küçük olsun. @cor:mstr-each-size gereğince $T$'nin sayılabilir sonsuz bir $\mathfrak{M}_0$ modeli vardır. $\mathfrak{M}_k$ sayılabilir olsun. Sayılabilir çoklukta sonlu alt kümesi vardır ve yukarıdaki sayım gereğince bunların her biri üzerinde sayılabilir çoklukta $1$-tipi vardır. @prop:mtyp-realize önermesinin 2. maddesi gereğince $\mathfrak{M}_k$'nin sayılabilir bir $\mathfrak{M}_{k+1}$ elemanter genişlemesi bütün bu tipleri gerçekler. @thm:mstr-elementary-chain gereğince zincirin $\mathfrak{M}$ birleşimi her $\mathfrak{M}_k$'nin bir elemanter genişlemesidir ve sayılabilir sonsuzdur.

$A \subseteq M$ sonlu ve $p \in S_1(A)$ olsun. O zaman bir $k$ için $A \subseteq M_k$ olur. Bölüm 7'nin belirttiği gibi, $A$ üzerindeki tipler bir elemanter genişlemede değişmez. Demek ki $p$, $\mathfrak{M}_k$ içinde $A$ üzerinde bir tiptir, dolayısıyla onu $\mathfrak{M}_{k+1}$ içinde bir $c \in M_{k+1}$ gerçekler; $\mathfrak{M}_{k+1} \preccurlyeq \mathfrak{M}$ olduğundan $c$ onu $\mathfrak{M}$ içinde de gerçekler. Demek ki $\mathfrak{M}$ $\aleph_0$-doygundur. Sayılabilir sonsuz ve $\aleph_0$-doygun bir yapı doygundur.
:::

$T$ küçük olsun ve sonsuz modelleri olsun. @cor:omty-no-prime-many gereğince bir $\mathfrak{M}_{\mathrm{pr}}$ asal modeli, teorem gereğince de sayılabilir bir $\mathfrak{M}_{\mathrm{sat}}$ doygun modeli vardır. @thm:omty-prime-atomic ve @thm:mtyp-saturated-unique gereğince ikisi de izomorfizma farkıyla tektir. Doygun bir model evrensel olduğundan $T$'nin her sayılabilir $\mathfrak{K}$ modeli bunların arasındadır:
$$ \mathfrak{M}_{\mathrm{pr}} \longrightarrow \mathfrak{K} \longrightarrow \mathfrak{M}_{\mathrm{sat}} , $$
burada oklar elemanter gömmelerdir. Kısım 8.6, iki ucun ancak ve ancak $T$'nin tek bir sayılabilir modeli varsa izomorf olduğunu gösterir.

::: example ex:omty-acf-models (Sayılabilir cebirsel kapalı cisimler)
$T = \operatorname{ACF}_0$ olsun. @prop:mtyp-prime-ideals gereğince bir modelin $\mathbb{Q}$ asal cismi üzerindeki $n$-tipleri $\mathbb{Q}[x_1, \dots, x_n]$'nin asal idealleriyle eşleşir. Her rasyonel sayı parametresiz tanımlanabilirdir, dolayısıyla bu tipler $S_n(T)$'deki tiplerdir. Her ideali sonlu sayıda polinom üretir (@thm:noeth-hilbert-basis) ve halka sayılabilirdir, dolayısıyla $T$ küçüktür.

Karakteristiği $0$ olan cebirsel kapalı bir cismi, $\mathbb{Q}$ üzerindeki aşkınlık derecesi izomorfizma farkıyla belirler (@prop:aclo-closed-isomorphic). Sayılabilir bir cismin aşkınlık tabanı sayılabilirdir. Demek ki $T$'nin sayılabilir modelleri $K_d$ cisimleridir: $d = 0, 1, 2, \dots$ için $\mathbb{Q}(t_1, \dots, t_d)$'nin, $d = \aleph_0$ için ise $\mathbb{Q}(t_1, t_2, \dots)$'nin cebirsel kapanışları. Bunlardan $\aleph_0$ tane vardır. Kısım 8.4'teki gibi asal model $K_0 = \overline{\mathbb{Q}}$'dur. Doygun model $K_{\aleph_0}$'dır, çünkü cebirsel kapalı bir cisim ancak ve ancak aşkınlık derecesi sonsuzsa doygundur (@prop:mtyp-acf-saturated). Sonlu $d$ için $K_d$ cismi, $d + 1$ bağımsız aşkın elemanın tipini atlar ve $d \geq 1$ için $d$ tanesinin tipini gerçekler.
:::

::: check chk:omty-small

1. $\operatorname{Th}(\mathfrak{N})$ doğru aritmetiğinin küçük olmadığını gösterin. Bir elemanı bölen asal sayıların kümelerini kullanın.
2. Boş dilde sonsuz bir kümenin teorisinin asal modelini ve sayılabilir doygun modelini bulun.
3. $T$ küçük olsun ve sonsuz modelleri olsun. $T$'nin her sayılabilir modeli neden $\mathfrak{M}_{\mathrm{sat}}$'ın bir kopyasının elemanter alt yapısıdır?
:::
