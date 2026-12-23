---
title: "Denklem ölçütü"
source: content/A7-commutative-algebra/12-flatness/03-flt-equational.md
source_hash: "6838407f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:flt-opening kısmında yeni bir $x \cdot u + xu \cdot (-1) = 0$ bağıntısı, patlatmanın düz olmadığını gösterdi. Denklem ölçütü, düzlüğün bozulabileceği biricik yolun bu olduğunu söyler.

::: definition def:flt-trivial-relation (Aşikâr bağıntı)
$M$ bir $A$-modülü, $a_1, \dots, a_n \in A$ ve $x_1, \dots, x_n \in M$, $\sum_i a_i x_i = 0$ olacak biçimde olsun. Aşağıdaki eşitlikleri sağlayan $y_1, \dots, y_q \in M$ ve $b_{ij} \in A$ varsa bu bağıntıya **aşikâr bağıntı** (trivial relation) denir:
$$ x_i = \sum_{j = 1}^{q} b_{ij} y_j \ \text{ şu değerlerin her biri için: } i, \qquad \sum_{i = 1}^{n} a_i b_{ij} = 0 \ \text{ şu değerlerin her biri için: } j . $$ {#eq:flt-trivial}
:::

::: lean def:flt-trivial-relation
:::

İkinci denklem takımı $A$ içindedir ve $M$ ile hiçbir ilgisi yoktur. $\sum_i a_i x_i = \sum_j \bigl(\sum_i a_i b_{ij}\bigr) y_j = 0$ olmasını zorunlu kılar. Matris biçiminde, $a = (a_i)$ satırı ve $x = (x_i)$, $y = (y_j)$ sütunlarıyla, $ax = 0$ bağıntısı $aB = 0$ olmak üzere $x = By$ olduğunda aşikârdır (@fig:flt-equational). $M = A$ içinde her bağıntı, $q = 1$, $y_1 = 1$ ve $b_{i1} = x_i$ ile aşikârdır. $\mathbb{Z}$ üzerinde $M = \mathbb{Z}/2$ içinde $2 \cdot \bar 1 = 0$ bağıntısı aşikâr değildir. $2 b_{1j} = 0$ ve $\bar 1 = \sum_j b_{1j} y_j$ olan $b_{1j} \in \mathbb{Z}$ gerekirdi, dolayısıyla bütün $b_{1j}$'ler $0$ ve $\bar 1 = 0$ olurdu.

::: figure fig:flt-equational {fig=a7-flt-equational width=0.9}
$M$ içinde bir $ax = 0$ bağıntısı ve $aB = 0$ olmak üzere $x = By$ çarpanlara ayrılışı. $a$ ve $B$'nin elemanları $A$ içinde, $x$ ve $y$'ninkiler $M$ içindedir. Sayılar $M = \mathbb{Z}$ içinde, $x = (4, 6)$, $B = (2, 3)$ ve $y = 2$ ile, $6x_1 - 4x_2 = 0$'ı gösterir.
:::

::: theorem thm:flt-equational (Denklem ölçütü)
Bir $M$ $A$-modülü için aşağıdakiler denktir.

1. $M$ düzdür.
2. $M$ içindeki her bağıntı aşikârdır.
3. Sonlu sayıda bağıntı birlikte aşikârdır: $P$, $A$ üzerinde bir $m \times n$ matris ve $x \in M^n$, $Px = 0$ olan bir sütun ise, $A$ üzerinde, $PB = 0$ olan, $n \times q$ büyüklüğünde bir $B$ matrisi ve bir $y \in M^q$ için $x = By$ olur.
:::

::: proof
*1, 3'ü gerektirir.* $K$, $P : A^n \to A^m$'nin çekirdeği olsun. $0 \to K \to A^n \to A^m$ dizisi tamdır, dolayısıyla $M$ ile tensörlemek şu tam diziyi verir:
$$ 0 \longrightarrow K \otimes_A M \longrightarrow M^n \xrightarrow{\ P\ } M^m . $$ {#eq:flt-kernel}
$Px = 0$ olduğundan $x$ elemanı, $b_j \in K$ ve $y_j \in M$ olmak üzere bir $\sum_{j = 1}^q b_j \otimes y_j$'nin görüntüsüdür. $B$, sütunları $b_1, \dots, b_q$ olan matris olsun. O zaman $PB = 0$ ve $x = \sum_j b_j y_j = By$ olur.

*3, 2'yi gerektirir.* Bu, $m = 1$ durumudur.

*2, 1'i gerektirir.* @thm:flt-ideal-criterion gereğince her $I$ ideali için $\mu_I$'nın birebir olduğunu göstermek yeter. $z = \sum_i a_i \otimes x_i \in I \otimes_A M$, $\sum_i a_i x_i = 0$ olacak biçimde olsun. @eq:flt-trivial ile şu elde edilir:
$$ z = \sum_i a_i \otimes \sum_j b_{ij} y_j = \sum_j \Bigl(\sum_i a_i b_{ij}\Bigr) \otimes y_j = 0 , $$
çünkü $b_{ij}$'ler $A$ içindedir ve tensör işaretinin öbür yanına geçer.
:::

::: lean thm:flt-equational
:::

Buna **düzlük için denklem ölçütü** (equational criterion for flatness) denir. Düzlüğü sonlu doğrusal denklem sistemlerinin bir özelliğine dönüştürür: $M$ içindeki her çözüm, $A$ içindeki çözümlerin bir bileşimidir. 3. madde, tensör çarpımları olmadan, elle de 2. maddeden çıkarılabilir (@exr:flt-equational).

## Düz modüller kurmak

Düz modüllerin direkt toplamları ve bunların direkt toplam terimleri düzdür (A6, @prop:injf-projective-flat). Ölçüt bunlara direkt limitleri ekler. $(M_i)$, bir yönlendirilmiş kümeyle, yani herhangi iki indisin bir üçüncünün altında bulunduğu bir kümeyle indislenmiş modüller olsun ve $i \le j$ için, bileşkeleri olması gerektiği gibi olan $M_i \to M_j$ dönüşümleri verilsin. Bunların $M$ direkt limiti, $M_i \to M_j$ dönüşümleriyle uyuşan $M_i \to M$ dönüşümleri olan bir modüldür. $M$'nin her elemanı bir $M_i$'nin bir elemanının görüntüsüdür ve $M_i$'nin bir elemanı $M$ içinde yalnızca, bir $M_j$ içinde zaten $0$'a gidiyorsa $0$'a gider. Herhangi ikisi bir üçüncünün içinde bulunan bir alt modüller ailesinin birleşimi bir örnektir.

::: proposition prop:flt-limits (Kurarak elde edilen düz modüller)
1. Düz $A$-modüllerinin bir direkt limiti düzdür.
2. $M$ düz bir $A$-modülü ve $S \subseteq A$ çarpımsal bir küme ise $S^{-1}M$ düz bir $A$-modülüdür.
:::

::: proof
1. $M$ direkt limiti içinde, sonlu sayıda $x_i$ ile, $\sum_i a_i x_i = 0$ olsun. Bunlar ortak bir $M_j$'nin $x_i'$ elemanlarından gelir. $\sum_i a_i x_i'$ elemanı $M$ içinde $0$'a gider, dolayısıyla daha büyük bir indise geçildikten sonra $M_j$ içinde $0$'dır. $M_j$ düz olduğundan bu bağıntı aşikârdır. @eq:flt-trivial içindeki $y$ elemanlarının $M$ içindeki görüntüleri, aynı $b_{ij}$'lerle, $\sum_i a_i x_i = 0$'ın aşikâr olduğunu gösterir.
2. $S^{-1}M$ içinde, ortak bir paydayla, $\sum_i a_i (x_i/s) = 0$ olsun. O zaman bir $u \in S$ için $M$ içinde $\sum_i a_i (u x_i) = 0$ olur. Bu bağıntı aşikârdır, dolayısıyla $\sum_i a_i b_{ij} = 0$ olmak üzere $u x_i = \sum_j b_{ij} y_j$ olur. O hâlde $x_i/s = \sum_j b_{ij}\, y_j/(us)$'dir ve $S^{-1}M$ içindeki bağıntı aşikârdır.
:::

::: lean prop:flt-limits
:::

Örneğin $\mathbb{Q}$, $\frac{1}{n!}\mathbb{Z}$ serbest gruplarının birleşimidir, dolayısıyla $\mathbb{Z}$ üzerinde düzdür; oysa projektif değildir (A6, @prop:injf-q-not-projective). Lazard 1. maddenin bir karşıtını ispatladı: her düz modül, sonlu üreteçli serbest modüllerin bir direkt limitidir [@lazard1969]. Bunu kullanmıyoruz.

::: check chk:flt-equational
1. $M = \mathbb{Z}$ içindeki $4 \cdot 3 - 6 \cdot 2 = 0$ bağıntısını aşikâr bir bağıntı olarak yazın.
2. $k = k[x]/(x)$ $k[x]$-modülündeki $x \cdot \bar 1 = 0$ bağıntısının aşikâr olmadığını gösterin.
3. $k[x, y]$'nin $(x, y)$ idealinde, üreteçler arasında $y \cdot x - x \cdot y = 0$ bağıntısı vardır. Bu bağıntı aşikâr mıdır?
:::
