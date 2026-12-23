---
title: "Sıçramayan aileler"
source: content/A7-commutative-algebra/12-flatness/01-flt-opening.md
source_hash: "47d6cd3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm boyunca halkalar değişmelidir ve $1$ içerir; $k$ bir cisimdir. Sıfır halkasına izin verilir. $A$-modüllerinin her birebir $N' \to N$ dönüşümü birebir bir $N' \otimes_A M \to N \otimes_A M$ dönüşümü veriyorsa $M$ $A$-modülü düzdür (A6, @def:injf-flat). Tensör çarpımı sağdan tam olduğundan $- \otimes_A M$ bu durumda her tam diziyi tam bırakır.

::: definition def:flt-flat-hom (Düz halka homomorfizması)
$\varphi : A \to B$ bir halka homomorfizması olsun. $ab = \varphi(a)b$ ile $B$ düz bir $A$-modülü ise $\varphi$'ye **düz halka homomorfizması** (flat ring homomorphism) denir. $B$, $A$ üzerinde düzdür de deriz.
:::

::: lean def:flt-flat-hom
:::

$A \to S^{-1}A$ yerelleştirmeleri düzdür (A6, @prop:injf-localization-exact). $A \to A[x_1, \dots, x_n]$ de öyledir, çünkü tek terimliler bir taban oluşturur ve serbest modüller düzdür (A6, @prop:injf-projective-flat).

## Düz olan bir aile

$A = k[t]$ ve $B = k[x, y, t]/(xy - t)$ olsun. $c \in k$ olmak üzere $(t - c)$ noktası üzerindeki lif, $xy = c$ eğrisinin halkası olan $B \otimes_A A/(t - c) = k[x, y]/(xy - c)$'dir. $B$ içinde $t$'yi $xy$ olarak yazabiliriz, dolayısıyla $B = k[x, y]$'dir ve $k[t]$ bunun içine $t \mapsto xy$ ile gider. Her $x^a y^b$ tek terimlisi, tek bir biçimde, $t^b x^{a - b}$ ya da $t^a y^{b - a}$'dır; $a \ge b$ iken birincisi, $a < b$ iken ikincisidir. Demek ki
$$ B = \bigoplus_{i \ge 0} k[t]\, x^i \oplus \bigoplus_{j \ge 1} k[t]\, y^j , $$ {#eq:flt-xy-basis}
olur ve bu, serbest bir $k[t]$-modülüdür. O hâlde, herhangi bir karakteristikteki her $k$ cismi için $k[t] \to B$ düzdür. $x^i$ ve $y^j$ elemanları aynı anda her lifin bir tabanını verir. $c = 0$ için bu, $k[x, y]/(xy)$'nin alışılmış tabanıdır.

## Sıçrayan bir aile

Düzlemin patlatmasının, halka homomorfizması şu olan bir haritası vardır:
$$ \varphi : A = k[x, y] \to B = k[x, u], \qquad x \mapsto x, \quad y \mapsto xu . $$ {#eq:flt-blow-up}
$a \ne 0$ olan bir $(a, b)$ noktası üzerinde lif halkası $B/(x - a, xu - b) \cong k$, yani tek bir noktadır. Orijin üzerinde $B/(x) = k[u]$, yani bir doğrudur (@fig:kpit-fibre).

Bu homomorfizma düz değildir. $A$ üzerinde
$$ 0 \longrightarrow A \xrightarrow{\ h \mapsto (yh, -xh)\ } A^2 \xrightarrow{\ (f, g) \mapsto xf + yg\ } A $$ {#eq:flt-koszul}
dizisi tamdır: $xf = -yg$ ise tek türlü çarpanlama gereğince $y$, $f$'yi böler. $B$ düz olsaydı, $y$'nin yerine $xu$ konarak, $B$ üzerindeki aynı dizi tam olurdu. Ama $(u, -1)$, $x \cdot u + xu \cdot (-1) = 0$ eşitliğini sağlar ve $(xu, -x)$'in bir katı değildir. $x$ ve $y$'nin görüntüleri olan $x$ ve $xu$, $B$ içinde, $A$'dan gelmeyen bir bağıntıyı sağlar. @sec:flt-equational bu testi bir teoreme dönüştürür ve @sec:flt-going-down boyutla ikinci bir ispat verir.

@fig:flt-map bölümün kavramlarının birbiriyle nasıl ilişkili olduğunu gösterir.

::: figure fig:flt-map {fig=a7-flt-map width=0.95}
Bu bölümün ispatladığı gerektirmeler. Üst sıra: sonlu sunumlu bir modül için projektif, yerel serbest ve düz olmak aynıdır. Alt sıra: sadık düz bir halka homomorfizması düzdür ve düz bir homomorfizmanın aşağı inme özelliği vardır. Yerel Noether halkaları için aşağı inme boyut formülünü verir. Düz bir yerel homomorfizma sadık düzdür.
:::

::: check chk:flt-opening
1. $n \ge 2$ için $\mathbb{Z} \to \mathbb{Z}/n$ düz müdür? Ya $n = 1$ için?
2. $x^2y^5 + 3x^4y$'yi @eq:flt-xy-basis tabanında yazın.
3. @eq:flt-blow-up homomorfizmasının $(0, 1)$ noktası üzerindeki lif halkasını bulun.
:::
