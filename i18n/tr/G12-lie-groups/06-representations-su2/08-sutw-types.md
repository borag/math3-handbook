---
title: "Gerçek ve kuaterniyonik temsiller"
source: content/G12-lie-groups/06-representations-su2/08-sutw-types.md
source_hash: "492c3cc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$'ün dönmeleri gerçek matrislerdir. $\mathbb{C}^2$'nin, $SU(2)$'nin bütün elemanlarının da gerçek matrisler olduğu bir tabanını seçebilir miyiz? Hayır: gerçek $2 \times 2$ matrislerden oluşan kompakt bir grup, boyutu $1$ olan $O(2)$'nin içine eşleniktir, $SU(2)$'nin boyutu ise $3$'tür. Öteki temsiller için çift doğrusal formlar kullanırız.

::: definition def:sutw-type (Tip)
$V$, bir $G$ grubunun sonlu boyutlu, indirgenemez bir karmaşık temsili olsun. $V$ ile verilen **öz-dual temsilin tipi** (type of a self-dual representation) şudur:

- $V$ üzerinde değişmez simetrik bir $b \ne 0$ çift doğrusal formu varsa *gerçek*;
- $V$ üzerinde değişmez alterne bir $b \ne 0$ çift doğrusal formu varsa *kuaterniyonik*.

Değişmez bir $b \ne 0$ çift doğrusal formu yoksa $V$ öz-dual değildir ve tipi *karmaşıktır*.
:::

::: lean def:sutw-type
:::

Burada $b$, $b(gv, gw) = b(v, w)$ ise değişmezdir. Değişmez bir $b$, bir $V \to V^*$, $v \mapsto b(v, \cdot)$ $G$-dönüşümüyle aynı şeydir. $V^*$ duali de indirgenemezdir. @prop:sutw-schur gereğince bir $b \ne 0$ dönüşümü birebir örtendir, dolayısıyla $V \cong V^*$ [öz-dual]{.idx}dir ve $b$ bir çarpan farkıyla biriciktir. $b'(v, w) = b(w, v)$ formu da değişmezdir, dolayısıyla $b' = cb$'dir ve $b'' = b$, $c = \pm1$ verir. O hâlde her $V$'nin yalnız bir tipi vardır.

::: proposition prop:sutw-structure (Tipler ne anlama gelir) {lean="none: the proof is long and is left to a later pass"}
$G$ kompakt bir Lie grubu ve $V$ indirgenemez olsun.

1. $V$ ancak ve ancak, bütün $g$'lerin gerçek matris olduğu bir tabanı varsa gerçek tiplidir.
2. $V$ ancak ve ancak, $G$ ile değişmeli olan ve $J^2 = -1$ eşitliğini sağlayan eşlenik doğrusal (yani $J(cv) = \bar cJv$ olan) bir $J \colon V \to V$ dönüşümü varsa kuaterniyonik tiplidir. O zaman $\dim V$ çift sayıdır.
:::

::: proof
$\langle \, , \rangle$ değişmez bir iç çarpım ve $b \ne 0$ değişmez bir çift doğrusal form olsun. $J$'yi $b(v, w) = \langle Jv, w \rangle$ ile tanımlayın. İç çarpım birinci yerde eşlenik doğrusal olduğundan $J(cv) = \bar cJv$'dir. İki form da değişmez olduğundan $J$, $G$ ile değişmelidir. Demek ki $J^2$ doğrusal bir $G$-dönüşümüdür ve $c \in \mathbb{C}$ olmak üzere $J^2 = c$'dir. $\varepsilon = \pm1$ olmak üzere $b(w, v) = \varepsilon b(v, w)$ olsun. O zaman
$$ \bar c\,|v|^2 = \langle J(Jv), v \rangle = b(Jv, v) = \varepsilon\,b(v, Jv) = \varepsilon\,|Jv|^2 . $$ {#eq:sutw-structure}
Demek ki $c$ gerçektir ve işareti $\varepsilon$'dur. $b$'yi $\sqrt{|c|}$'ye böler ve $J^2 = \varepsilon$ elde ederiz.

$\varepsilon = 1$ ise $V_{\mathbb{R}} = \{v : Jv = v\}$, $G$'nin koruduğu bir gerçek uzaydır. Her $v$, $\frac12(v + Jv) + i\,\frac{1}{2i}(v - Jv)$'dir; $v + Jv$ ve $\frac1i(v - Jv)$ terimlerinin ikisi de $V_{\mathbb{R}}$'dedir ve $V_{\mathbb{R}} \cap iV_{\mathbb{R}} = 0$'dır. Demek ki $V_{\mathbb{R}}$'nin bir tabanı $V$'nin bir tabanıdır ve onda matrisler gerçektir. Tersine, kompakt bir grubun gerçek matrisleri gerçek bir iç çarpımı korur (@thm:lhaa-averaging) ve bunun karmaşık çift doğrusal genişlemesi simetrik ve değişmezdir.

$\varepsilon = -1$ ise $J$, 2. maddedeki dönüşümdür. Tersine, $J^2 = -1$ olan bir $J$'den değişmez $b(v, w) = \langle Jv, w \rangle \ne 0$ formunu elde ederiz. Bu form simetrik ya da alternedir ve @eq:sutw-structure, $\varepsilon = -1$ verir. Dejenere olmayan bir alterne form yalnızca boyut çift sayı olduğunda vardır.
:::

2\. maddede $V$, $J$, $j$ ile çarpma olmak üzere, kuaterniyonlar üzerinde bir vektör uzayıdır.

::: proposition prop:sutw-types ($SU(2)$ ve $SO(3)$) {lean="none: the statement uses the representations V_m of SU(2), which this library has not defined yet"}
$V_m$, $m$ çift sayıysa gerçek tipli, $m$ tek sayıysa kuaterniyonik tiplidir. Demek ki $SO(3)$'ün bütün indirgenemez temsilleri gerçek tiplidir.
:::

::: proof
@thm:sutw-clebsch-gordan gereğince $V_m$ üzerindeki $b(p, q) = \Omega^m\big( p(z)q(w) \big)$ formu değişmezdir ve $0$ değildir. $z$ ile $w$'nin yerlerini değiştirmek $\Omega$'nın işaretini değiştirir. Demek ki $b(q, p) = (-1)^mb(p, q)$'dur.
:::

$m = 2l$ için $V_{2l}$ uzayı $\mathcal{H}_l$'dir ve gerçek harmonik polinomlar gerçek formdur.

## Gösterge

::: theorem thm:sutw-indicator ($\chi(g^2)$'nin integrali) {lean="none: the proof needs the orthogonality of characters for compact groups, which Mathlib does not have"}
$G$, toplam kütlesi $1$ olan $dg$ ölçüsüyle kompakt bir Lie grubu, $V$ de sonlu boyutlu bir indirgenemez karmaşık temsil olsun. O zaman
$$ \int_G \chi_V(g^2) \, dg = \begin{cases} 1 & \text{gerçek tip için,} \\ 0 & \text{karmaşık tip için,} \\ -1 & \text{kuaterniyonik tip için.} \end{cases} $$ {#eq:sutw-indicator}
:::

::: proof
@eq:sutw-squares gereğince $\chi_V(g^2) = \chi_{\operatorname{Sym}^2 V}(g) - \chi_{\Lambda^2 V}(g)$'dir. @eq:lhaa-trace gereğince bir temsilin karakterinin integrali, değişmez vektörlerinin uzayının boyutudur. Demek ki integral, $s = \dim(\operatorname{Sym}^2 V)^G$ ve $a = \dim(\Lambda^2 V)^G$ olmak üzere $s - a$'dır. Bu bir gerçek sayıdır. $\chi_{V^*} = \overline{\chi_V}$ olduğundan $V^*$ için integral aynıdır. $\operatorname{Sym}^2 V^*$ ve $\Lambda^2 V^*$'ın elemanları, $V$ üzerindeki simetrik ve alterne çift doğrusal formlardır. $b$ bir çarpan farkıyla biricik olduğundan $V^*$ için $(s, a)$ ikilisi $(1, 0)$, $(0, 0)$ ya da $(0, 1)$'dir.
:::

Teorem sonlu grupları da kapsar; onlar için integral bir ortalama değerdir. $V_m$ için $\chi_m(d(t)^2) = \sum_j e^{2i(m-2j)t}$'dir ve $\sin^2 t = \frac12(1 - \cos 2t)$ ile @eq:sutw-integration, olması gerektiği gibi, $(-1)^m$ verir.

::: example ex:sutw-types ($0$ değeri)
Bütün $V_m$'ler öz-dualdir, dolayısıyla $0$ değeri başka bir grup gerektirir. $G = U(1)$ ve $e^{it}$'nin etkisiyle $V = \mathbb{C}$ için integral $\frac{1}{2\pi}\int_0^{2\pi} e^{2it}dt = 0$'dır. $G = SU(3)$ ve $V = \mathbb{C}^3$ için $\omega = e^{2\pi i/3}$ skaleri $G$'dedir. Her çift doğrusal formu $\omega^2 \ne 1$ ile çarpar, dolayısıyla değişmez bir $b \ne 0$ formu yoktur. @fig:sutw-types üç durumu bir araya getirir.
:::

::: figure fig:sutw-types {fig=g12-sutw-types width=1.0}
Değişmez formları, $J$ dönüşümü, integralin değeri ve örneklerle üç tip.
:::

::: check chk:sutw-types
1. $SU(2)$'nin boyutu $4$ olan temsilinin tipi nedir? Boyutu $5$ olanınki nedir?
2. $V$ kuaterniyonik tipli olsun. $V \oplus V$'nin, bütün $g$'lerin gerçek matris olduğu bir tabanı var mıdır?
3. $U(1)$'in $e^{it} \mapsto e^{ikt}$ temsilinin tipini her $k \in \mathbb{Z}$ için bulun.
:::
