---
title: "Birinci teklik teoremi"
source: content/A7-commutative-algebra/04-primary-decomposition/03-pdec-first-uniqueness.md
source_hash: "fc78355e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ayrışım fazlalık taşıyabilir. $(x^2, xy)$ ideali aynı zamanda $(x) \cap (x^2, y) \cap (x, y)^2$'dir ve üçüncü parça hiçbir şey eklemez. Önce fazlalığı atıyoruz, sonra da geriye kalanın radikallerini idealin belirlediğini gösteriyoruz.

## Minimal ayrışımlar

::: definition def:pdec-minimal-decomposition (Minimal primer ayrışım)
$I$, bir $A$ halkasının bir ideali olsun. $I$'nın bir primer ayrışımı, her $\mathfrak{q}_i$'si primer olan bir $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ ifadesidir. Şu iki koşul sağlanıyorsa buna **minimal primer ayrışım** (minimal primary decomposition) denir:

1. $\operatorname{rad}(\mathfrak{q}_1), \dots, \operatorname{rad}(\mathfrak{q}_r)$ radikalleri birbirinden farklıdır ve
2. hiçbir $\mathfrak{q}_i$, ötekilerin $r = 1$ için $A$ olan $\bigcap_{j \neq i} \mathfrak{q}_j$ kesişimini içermez.
:::

::: lean def:pdec-minimal-decomposition
:::

Her primer ayrışım minimal yapılabilir. @lem:pdec-intersection gereğince radikali aynı olan parçaların kesişimi, radikali yine aynı olan primer bir idealdir, dolayısıyla onların yerine kesişimlerini koyarız. Sonra, ötekilerin kesişimini içeren bir parça bulunduğu sürece, böyle bir parçayı atarız. Kesişim her adımda $I$ olarak kalır ve radikaller birbirinden farklı kalır. A4, @thm:noeth-lasker-noether ile bu şunu verir:

::: proposition prop:pdec-minimal-exists (Minimal ayrışımlar vardır)
Bir Noether halkasında her $I \neq A$ idealinin bir minimal primer ayrışımı vardır.
:::

::: lean prop:pdec-minimal-exists
:::

Demek ki $(x^2, xy) = (x) \cap (x^2, y)$ minimaldir: $(x)$ ve $(x, y)$ radikalleri farklıdır, $x \notin (x^2, y)$ ve $y \notin (x)$ olur. $\mathbb{Z}$ içinde, A4, @sec:noeth-primary kısmındaki $(360) = (8) \cap (9) \cap (5)$ ayrışımı minimaldir. Genel olarak, A4, @prop:noeth-primary-z gereğince $\mathbb{Z}$'nin sıfırdan farklı primer idealleri, $p$ asal ve $e \ge 1$ olmak üzere $(p^e)$'lerdir. Böyle ideallerin, $p$'leri birbirinden farklı olan sonlu bir kesişimini $p^e$'lerin çarpımı üretir. Demek ki $n \ge 2$ için $(n)$'nin minimal ayrışımı, kılık değiştirmiş $n = p_1^{e_1} \cdots p_r^{e_r}$ çarpanlara ayrılışıdır. @exr:pdec-integers bunu $n = 12$ için yapar.

## Radikaller belirlidir

@eq:pdec-colon ile verilen $(I : x)$ ideal bölümleri radikalleri saptar. Bir ayrışımda $x$'e göre ideal bölümünün radikali, $x \notin \mathfrak{q}_i$ olan $\mathfrak{p}_i$'lerin kesişimidir.

::: theorem thm:pdec-first-uniqueness (Birinci teklik teoremi)
$I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$, $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$ olan bir minimal primer ayrışım olsun. O zaman $\mathfrak{p}_1, \dots, \mathfrak{p}_r$, tam olarak, $x \in A$ için $\operatorname{rad}(I : x)$ idealleri arasındaki asal ideallerdir. Demek ki $\{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$ kümesi ve $r$ sayısı yalnızca $I$'ya bağlıdır.
:::

::: proof
Bir $a$ elemanı ancak ve ancak her $i$ için $ax \in \mathfrak{q}_i$ ise $ax \in I$'yı sağlar. Demek ki $(I : x) = \bigcap_i (\mathfrak{q}_i : x)$ olur. Sonlu bir kesişimin radikali radikallerin kesişimidir ve @lem:pdec-colon-primary her $(\mathfrak{q}_i : x)$'in radikalini verir. Dolayısıyla
$$ \operatorname{rad}(I : x) = \bigcap_{i \,:\, x \notin \mathfrak{q}_i} \mathfrak{p}_i . $$ {#eq:pdec-radical-colon}
Burada boş bir kesişim $A$ demektir.

$\operatorname{rad}(I : x) = \mathfrak{p}$'nin asal olduğunu varsayalım. O zaman $\mathfrak{p} \neq A$ olur, dolayısıyla @eq:pdec-radical-colon içindeki kesişim bir $T \neq \emptyset$ kümesi üzerindendir. $\mathfrak{p}$, $i \in T$ olan hiçbir $\mathfrak{p}_i$'yi içermeseydi her $i \in T$ için bir $a_i \in \mathfrak{p}_i \setminus \mathfrak{p}$ seçebilirdik. Bunların çarpımı $i \in T$ olan her $\mathfrak{p}_i$'nin, dolayısıyla $\mathfrak{p}$'nin içindedir ve bu, $\mathfrak{p}$'nin asal olmasıyla çelişir. Demek ki bir $i \in T$ için $\mathfrak{p} \supseteq \mathfrak{p}_i$ olur. Ayrıca $\mathfrak{p} \subseteq \mathfrak{p}_i$, dolayısıyla $\mathfrak{p} = \mathfrak{p}_i$ olur.

Tersine, $i$'yi sabit tutalım. @def:pdec-minimal-decomposition tanımının 2. maddesi gereğince $x_i \notin \mathfrak{q}_i$ olan bir $x_i \in \bigcap_{j \neq i} \mathfrak{q}_j$ vardır. @eq:pdec-radical-colon içinde yalnızca $i$ indisi kalır, dolayısıyla $\operatorname{rad}(I : x_i) = \mathfrak{p}_i$ olur.
:::

::: lean thm:pdec-first-uniqueness
:::

@exr:pdec-first-uniqueness adımları ayrıntılı yazar. İspat hiçbir zincir koşulu kullanmaz. Minimallik önemlidir: yukarıdaki fazlalıklı ayrışımda $(x, y)$ radikali iki kez geçer.

Bu, A4, @sec:noeth-primary kısmında verilen sözü tutar. @eq:pdec-opening-a eşitliğinin gösterdiği gibi parçaların kendileri belirli olmayabilir. $\mathfrak{p}_i$ asallarına *$I$'ya ait* asallar denir. Bir Noether halkası üzerinde @sec:pdec-associated onları $A/I$ modülünün ilişkili asalları olarak bulur.

::: example ex:pdec-colon-xy ($(x^2, xy)$'nin ideal bölümleri)
$k[x, y]$ içinde $I = (x^2, xy)$ olsun. Bir $m = x^a y^b$ tek terimlisi için ideal bölümü şudur:
$$ (I : m) = \begin{cases} I & \text{eğer } a = b = 0, \\ (x) & \text{eğer } a = 0, \ b \ge 1, \\ (x, y) & \text{eğer } a = 1, \ b = 0, \\ A & \text{eğer } a \ge 2 \text{ ya da } a, b \ge 1 . \end{cases} $$
Radikaller $(x)$, $(x)$, $(x, y)$ ve $A$'dır. Bunların arasındaki asallar, @eq:pdec-opening içindeki radikaller olan $(x)$ ve $(x, y)$'dir. @fig:pdec-colon, derecesi en çok $3$ olan tek terimliler için ideal bölümlerini gösterir.
:::

::: figure fig:pdec-colon {fig=a7-pdec-colon width=0.7}
$x^a y^b$ tek terimlisi $(a, b)$ noktasında durur ve $I = (x^2, xy)$ için $(I : x^a y^b)$'nin radikaline göre renklendirilmiştir. $(x)$ radikali düşey eksen üzerinde, $(x, y)$ ise $(x^2, y)$ bileşeni için ispattaki $x_i$ elemanı olan $x$ noktasında ortaya çıkar. Öteki her tek terimli $I$ içindedir ve $A$'yı verir.
:::

$\mathbb{Z}$ içinde $I = (12) = (4) \cap (3)$ alın. O zaman $\operatorname{rad}(12 : 3) = \operatorname{rad}(4) = (2)$ ve $\operatorname{rad}(12 : 4) = (3)$ olur, $\operatorname{rad}(12 : 1) = (6)$ ise asal değildir.

## Tek terimlilere göre ideal bölümleri

Tek terimli bir ideal için tek terimlilere göre ideal bölümleri tek terimli ideallerdir ve kolayca hesaplanır. $I = (g_1, \dots, g_s)$, $k[x_1, \dots, x_n]$'nin tek terimli bir ideali (A4, @def:noeth-monomial-ideal) ve $m$ bir tek terimli olsun. A4, @lem:noeth-monomial-membership gereğince bir $u$ tek terimlisi ancak ve ancak bir $g_j$, $um$'yi bölüyorsa $um \in I$'yı sağlar. Bu, $g_j / \gcd(g_j, m)$, $u$'yu böldüğünde geçerlidir. Aynı lemmanın 2. maddesi gereğince bir $f$ polinomu ancak ve ancak terimlerinin her biri $(I : m)$ içinde ise $(I : m)$ içindedir. Demek ki
$$ (I : m) = \left( \frac{g_1}{\gcd(g_1, m)}, \dots, \frac{g_s}{\gcd(g_s, m)} \right) . $$ {#eq:pdec-monomial-colon}

::: algorithm alg:pdec-colon (Bir tek terimliye göre ideal bölümü)
Girdi: tek terimli bir $I$ idealinin $g_1, \dots, g_s$ üreteçlerinin ve bir $m$ tek terimlisinin üs vektörleri. Çıktı: $(I : m)$'nin minimal üreteçleri.

1. Her $j$ için $h_j = g_j / \gcd(g_j, m)$'yi oluşturun: $x_i$'nin $h_j$'deki üssü, $0$ ile, $x_i$'nin $g_j$'deki üssünden $m$'deki üssünün çıkarılmasıyla elde edilen sayıdan büyük olanıdır.
2. A4, @alg:noeth-minimal-generators algoritmasındaki gibi, başka bir $h_l$'nin böldüğü her $h_j$'yi atın, eşit olanlardan bir kopya tutun.
3. Geriye kalanları döndürün. Yalnızca $1$ üretecinin kalması $m \in I$ ve $(I : m) = A$ demektir.
:::

```go file=examples/A7/primdec/primdec.go region=colon
q := make([]Mono, len(I))
for j, g := range I {
    h := make(Mono, len(g))
    for i := range g {
        h[i] = max(g[i]-m[i], 0) // the exponent of x_i in g / gcd(g, m)
    }
    q[j] = h
}
return Minimalize(q) // a generator 1 means that m lies in I and (I : m) = (1)
```

Paketin testi, @thm:pdec-first-uniqueness teoremini bir kontrol olarak kullanır. Üreteçlerin en küçük ortak katını bölen $m$ tek terimlileri için $\operatorname{rad}(I : m)$'ler arasındaki asalları tutar. Bunlar @sec:pdec-computing kısmındaki ayrışımın asallarıdır ve @exr:pdec-monomial-witness bu $m$'lerin yettiğini gösterir.

::: check chk:pdec-first-uniqueness
1. $(12) = (4) \cap (6)$, $\mathbb{Z}$ içinde bir primer ayrışım mıdır?
2. $((x^3, y) : x^2)$'yi ve radikalini bulun.
3. $(x) \cap (x^2, y) \cap (x^2, y + x)$'i minimal yapın.
:::
