---
title: "Ayrışımları hesaplamak"
source: content/A7-commutative-algebra/04-primary-decomposition/07-pdec-computing.md
source_hash: "26d91b5e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k[x_1, \dots, x_n]$'nin tek terimli idealleri için bir ayrışım elle ya da kısa bir programla bulunabilir. Bütün işi bir tek özdeşlik yapar.

## Bir üreteci ayırmak

::: proposition prop:pdec-monomial (Bir tek terimliyi ayırmak)
$I$, $k[x_1, \dots, x_n]$'nin tek terimli bir ideali, $u$ ve $v$ ise ortak değişkeni olmayan tek terimliler olsun. $I + (u)$ ideali için $(I, u)$ yazın. O zaman
$$ (I, uv) = (I, u) \cap (I, v) . $$ {#eq:pdec-split}
:::

::: proof
$uv$ çarpımı sağdaki iki idealin de içindedir; bu, kapsamalardan birini verir. Üç idealin hepsi tek terimli ideallerdir. A4, @lem:noeth-monomial-membership gereğince bir polinom ancak ve ancak terimlerinin her biri tek terimli bir idealin içinde ise o idealin içindedir, dolayısıyla sağdaki iki idealin de içinde olan bir $w$ tek terimlisini test etmek yeter. $w \in I$ ise iş bitmiştir. Aksi hâlde, aynı lemmanın 1. maddesi gereğince $u$, $w$'yu böler ve $v$, $w$'yu böler. $u$ ile $v$'nin ortak değişkeni olmadığından $uv$, $w$'yu böler ve $w \in (I, uv)$ olur.
:::

::: lean prop:pdec-monomial
:::

@exr:pdec-monomial ayrıntıları sorar. Özdeşliği kullanmak için, $I$'nın iki ya da daha çok değişkenli minimal bir $m$ üretecini, $u = x_i^{a}$, $m$'nin bir değişkeninin tam kuvveti olmak üzere $m = uv$ olarak yazın. O zaman $I = (I, u) \cap (I, v)$ olur ve $u$ ile $v$, $m$'yi has olarak böldüğünden yeni ideallerin ikisi de $I$'dan büyüktür. Her yeni ideal üzerinde yineleyin. Ortaya çıkan her üreteç, $I$'nın üreteçlerinin $L$ en küçük ortak katını böler ve her adım ideale $L$'nin en az bir bölenini daha koyar. Demek ki bir dalda en çok $L$'nin bölenlerinin sayısı kadar adım vardır. Her adım iki ideal oluşturur, dolayısıyla sürecin tamamı durur. Süreç, değişkenlerin kuvvetlerinin ürettiği ideallerle biter.

::: lemma lem:pdec-monomial-pieces (Değişkenlerin kuvvetlerinin ürettiği idealler)
$A = k[x_1, \dots, x_n]$ içinde, değişkenler birbirinden farklı ve her $a_j \ge 1$ olmak üzere $\mathfrak{q} = (x_{i_1}^{a_1}, \dots, x_{i_s}^{a_s})$ olsun.

1. $\mathfrak{q}$ ideali primerdir ve radikali $\mathfrak{p} = (x_{i_1}, \dots, x_{i_s})$'dir.
2. $J_1, \dots, J_t$ tek terimli idealler ise ve hiçbir $J_l$, $\mathfrak{q}$'nun içinde değilse $J_1 \cap \dots \cap J_t$, $\mathfrak{q}$'nun içinde değildir.
:::

::: proof
Bir tek terimli ancak ve ancak bir $x_{i_j}$'nin üssü en az $a_j$ ise $\mathfrak{q}$'nun içindedir. 2. madde için, $\mathfrak{q}$'nun dışında $w_l \in J_l$ tek terimlilerini seçin. Bunların en küçük ortak katı her $J_l$'nin içindedir. $x_{i_j}$'nin ondaki üssü, $x_{i_j}$'nin $w_l$'lerdeki üslerinin en büyüğüdür ve bu, $a_j$'den küçüktür. Demek ki $\mathfrak{q}$'nun dışındadır.

1\. madde için, radikal her $x_{i_j}$'yi içerir ve $\mathfrak{p}$ asaldır, dolayısıyla $\operatorname{rad}(\mathfrak{q}) = \mathfrak{p}$ olur. $B$, öteki değişkenlerin polinom halkası olsun. Her $f$, $f_0 \in B$ ve $f_1 \in \mathfrak{p}$ olmak üzere $f_0 + f_1$'dir. Büyük $N$ için $\mathfrak{p}^N \subseteq \mathfrak{q}$ olduğundan $f_1$'in sınıfı $\mathfrak{q}$ modülünde nilpotenttir. $\mathfrak{p}$'nin değişkenlerinin $\mathfrak{q}$ dışındaki tek terimlileri, $B$-modülü olarak $A/\mathfrak{q}$'nun bir tabanını oluşturur. Demek ki $A/\mathfrak{q}$, $B$ tamlık bölgesi üzerinde serbesttir ve $f_0 \neq 0$ ise $f_0 g \in \mathfrak{q}$ olması $g \in \mathfrak{q}$ olmasını zorunlu kılar. Şimdi $f \notin \mathfrak{p}$, dolayısıyla $f_0 \neq 0$ olsun ve $fg \in \mathfrak{q}$ olsun. O zaman $f_0 g \equiv -f_1 g$, dolayısıyla $\mathfrak{q}$ modülünde $f_0^N g \equiv (-f_1)^N g \equiv 0$ ve $g \in \mathfrak{q}$ olur. Demek ki $\mathfrak{q}$ modülünde her sıfır bölen $\mathfrak{p}$'nin içindedir ve nilpotenttir.
:::

::: lean lem:pdec-monomial-pieces
:::

Yapraklardaki parçalar minimal olmayabilir. Bir yaprak başka bir yaprağı içerebilir ve birkaç yaprağın radikali aynı olabilir. Bu yüzden @sec:pdec-first-uniqueness kısmındaki gibi temizlik yaparız.

::: algorithm alg:pdec-monomial (Ayırarak minimal bir ayrışım)
Girdi: $A = k[x_1, \dots, x_n]$'nin, $I \neq 0$ ve $I \neq A$ olan tek terimli bir $I$ idealinin üreteçlerinin üs vektörleri. Çıktı: her bileşenin radikaliyle birlikte, $I$'nın bir minimal primer ayrışımı.

1. $I$'nın minimal üreteçlerini ayrılacak ideallerin listesine koyun.
2. Listeden bir $J$ ideali alın. $J$'nin her minimal üreteci yalnız bir değişkenin kuvveti ise $J$'yi yaprak olarak tutun.
3. Aksi hâlde $m$, iki ya da daha çok değişkenli minimal bir üreteç, $x_i$ onun ilk değişkeni, $u = x_i^{a}$ onun $x_i$'ye göre tam kuvveti ve $v = m/u$ olsun. $(J, u)$'nun ve $(J, v)$'nin minimal üreteçlerini listeye koyun. Liste boş olmadığı sürece 2. adıma gidin.
4. Başka bir yaprağı içeren her yaprağı atın, eşit yapraklardan bir kopya tutun.
5. Yaprakları, içlerinde geçen değişkenlere göre gruplayın ve her grubun kesişimini alın. Her kesişim, radikalini bu değişkenlerin ürettiği bir bileşendir.
:::

```go file=examples/A7/primdec/primdec.go region=monomial
todo := [][]Mono{Minimalize(I)}
var pieces [][]Mono
for len(todo) > 0 {
    J := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    k := slices.IndexFunc(J, func(g Mono) bool { return len(support([]Mono{g})) >= 2 })
    if k < 0 {
        pieces = append(pieces, J) // only powers of variables: J is a leaf
        continue
    }
    m := J[k]
    i := support([]Mono{m})[0] // the first variable of m
    u := make(Mono, len(m))    // u = x_i^{m_i}
    u[i] = m[i]
    v := slices.Clone(m) // v = m / u, prime to u
    v[i] = 0
    todo = append(todo, with(J, u), with(J, v)) // J = (J, u) ∩ (J, v)
}
```

Çıktı bir minimal primer ayrışımdır. @eq:pdec-split gereğince yaprakların kesişimi $I$'dır ve 4. adım kesişimi korur. Yapraklar @lem:pdec-monomial-pieces lemmasının 1. maddesi gereğince primerdir, dolayısıyla @lem:pdec-intersection gereğince her grubun kesişimi primer bir idealdir ve radikaller birbirinden farklıdır. Bir bileşenin ötekilerin kesişimini içerdiğini varsayalım. O zaman onun grubundaki her $\mathfrak{q}$ yaprağı, başka gruplardaki yaprakların bir kesişimini içerirdi. @lem:pdec-monomial-pieces lemmasının 2. maddesi gereğince $\mathfrak{q}$ bu yapraklardan birini içerirdi; 4. adım bunu olanaksız kılar.

::: algorithm alg:pdec-associated (Ayrışımdan ilişkili asallar)
Girdi: $I \neq 0$ ve $I \neq A$ olan tek terimli bir $I$ ideali. Çıktı: $A/I$'nın, her biri yalıtılmış ya da gömülü olarak işaretlenmiş ilişkili asalları.

1. @alg:pdec-monomial algoritmasını çalıştırın ve bileşenlerin radikallerini listeleyin.
2. Bir radikali, listedeki başka bir radikali kesin olarak içerdiğinde gömülü, aksi hâlde yalıtılmış olarak işaretleyin.
:::

```go file=examples/A7/primdec/primdec.go region=associated
comps := Decompose(I)
ass := make([]Prime, len(comps))
for j, c := range comps {
    ass[j].Vars = c.Prime // the radical of a component: these depend only on I
    for _, d := range comps {
        if len(d.Prime) < len(c.Prime) && subset(d.Prime, c.Prime) {
            ass[j].Embedded = true // it strictly contains another associated prime
        }
    }
}
return ass
```

@prop:pdec-ass-decomposition gereğince liste $\operatorname{Ass}(A/I)$'dır ve @prop:pdec-isolated-minimal gereğince yalıtılmış olanlar $I$'nın minimal asalları, yani @alg:prsp-components algoritmasının çıktısıdır.

## Üç örnek

::: example ex:pdec-three-examples (Üç tek terimli ideal)
1. $I = (x^2, xy)$. $xy$ üreteci $u = x$, $v = y$ olarak ayrılır ve $(x^2, xy, x) = (x)$ ile $(x^2, xy, y) = (x^2, y)$'yi verir. İkisi de yapraktır ve radikalleri $(x)$ ve $(x, y)$'dir. Bu @eq:pdec-opening eşitliğidir ve $(x, y)$ gömülü olmak üzere $\operatorname{Ass}(A/I) = \{(x), (x, y)\}$ olur.
2. $I = (x^2, xy, y^3)$. Aynı ayırma $(x, y^3)$ ve $(x^2, y)$ yapraklarını verir. Radikalleri aynıdır, $(x, y)$'dir, dolayısıyla 5. adım kesişimlerini alır ve sonuç $I$'nın kendisidir. Demek ki @prop:pdec-maximal-radical önermesinin öngördüğü gibi $I$ primerdir. İki yaprak indirgenemezdir, dolayısıyla $I$ iki indirgenemez idealin bir kesişimidir ama yalnız bir primer bileşeni vardır.
3. $k[x, y, z]$ içinde $I = (xy, xz, yz)$. $xy$'yi ayırmak $(x, yz)$ ve $(y, xz)$'yi verir. Bunlar yeniden $(x, y)$, $(x, z)$, $(x, y)$ ve $(y, z)$'ye ayrılır (@fig:pdec-tree). 4. adım $(x, y)$'nin ikinci kopyasını atar ve
$$ (xy, xz, yz) = (x, y) \cap (x, z) \cap (y, z) . $$ {#eq:pdec-three-lines}
Üç asalın hepsi yalıtılmıştır. Sıfır kümesi, üç koordinat ekseninin birleşimidir (@fig:pdec-three-lines).
:::

::: figure fig:pdec-tree {fig=a7-pdec-tree width=0.85}
$(xy, xz, yz)$'nin ayırma ağacı. $uv$ üreteci olan bir $J$ düğümü, her birinden fazlalık olan üreteçler atılmış olarak $(J, u)$ ve $(J, v)$ çocuklarına ayrılır. Dört yaprağı değişkenler üretir ve $(x, y)$ yaprağı iki kez ortaya çıkar.
:::

::: figure fig:pdec-three-lines {fig=a7-pdec-three-lines width=0.55}
$(xy, xz, yz)$'nin $\mathbb{R}^3$ içindeki sıfır kümesi: üç koordinat ekseni. Her eksen @eq:pdec-three-lines içindeki bir bileşenin sıfır kümesidir; örneğin $z$-ekseni $(x, y)$'nin sıfır kümesidir.
:::

@fig:pdec-staircase, $(x^2, xy)$'nin ayrılışını, orijindeki öteki seçenek olan $(x, y)^2$ ile birlikte, merdivenler üzerinde gösterir.

::: figure fig:pdec-staircase {fig=a7-pdec-staircase width=0.95}
$x^a y^b$ tek terimlisi $(a, b)$'de ve her idealin tek terimlileri boyalı olmak üzere $k[x, y]$ içindeki merdivenler. Soldan sağa: $(x)$, $(x^2, y)$, $(x, y)^2$ ve $(x^2, xy)$. Son bölge, birincinin ikinciyle ve ayrıca birincinin üçüncüyle örtüştüğü yerdir.
:::

## Tek terimlilerin ötesi

Tek terimli olmayan bir ideal için @eq:pdec-split geçersiz olabilir. $I = (x + y)$, $u = x$ ve $v = y$ için sol taraf $(x + y, x^2)$, sağ taraf ise $(x, y)$'dir. Demek ki bir ayrışım için daha çok araç gerekir. Bölüm 13, $k[x_1, \dots, x_n]$'nin ideallerinin kesişimlerini ve yok etme ideallerini Gröbner tabanlarıyla hesaplar. İdeal bölümleri bundan çıkar, çünkü $(I : f) = \{g : fg \in I \cap (f)\}$, $f \neq 0$ için, $I \cap (f)$ idealinin $f$'ye bölünmüşüdür. Tam ayrışım için algoritmalar bu adımların üzerine kurulur ve bu kitabın ötesindedir.

::: check chk:pdec-computing
1. $(x^2 y, y^2)$'yi @alg:pdec-monomial ile ayırın.
2. $\operatorname{Ass}(k[x, y]/(x^2 y, y^2))$'yi bulun ve gömülü asalları işaretleyin.
3. @eq:pdec-split neden $u = x$ ve $v = x$ için geçersizdir?
:::
