---
title: "İndirgenemez kümeler ve jenerik noktalar"
source: content/A7-commutative-algebra/01-prime-spectrum/05-prsp-irreducible.md
source_hash: "937a69d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A = k[x, y]/(xy)$, yani iki eksenin halkası olsun. Spektrumu $V(\bar{x})$ ve $V(\bar{y})$ kapalı kümelerinin, yani $y$-ekseni ile $x$-ekseninin birleşimidir. Bir doğru bu biçimde parçalanmaz ve bu kısım aradaki farkı asallarda bulur.

::: definition def:prsp-irreducible (İndirgenemez uzay ve indirgenemez bileşen)
Bir $X$ topolojik uzayı boş değilse ve $X$, her ikisi de $X$'ten farklı olan iki kapalı alt kümenin birleşimi değilse $X$'e **indirgenemez topolojik uzay** (irreducible topological space) denir. $X$'in bir alt kümesi, alt küme topolojisiyle indirgenemez olduğunda indirgenemezdir. $X$'in, daha büyük hiçbir indirgenemez alt kümenin içinde yer almayan indirgenemez bir alt kümesine $X$'in bir **indirgenemez bileşen**i (irreducible component) denir.
:::

::: lean def:prsp-irreducible
:::

Tümleyenlere geçersek $X$, ancak ve ancak $X \ne \emptyset$ ise ve $X$'in boş olmayan herhangi iki açık kümesi kesişiyorsa indirgenemezdir. O zaman boş olmayan her açık küme yoğundur. Tek bir nokta indirgenemezdir. $\mathbb{R}^2$ düzlemi alışılmış topolojisiyle indirgenemez değildir, çünkü iki küçük disk birbiriyle kesişmez.

Bütün kısım boyunca iki olgu kullanılır.

1. $Y$ indirgenemez ise $\overline{Y}$ kapanışı da indirgenemezdir. Gerçekten, $F_1$ ve $F_2$ kapalı olmak üzere $\overline{Y} = F_1 \cup F_2$ olsun. O zaman $Y = (Y \cap F_1) \cup (Y \cap F_2)$'dir, dolayısıyla $Y$ örneğin $F_1$'in içindedir ve o zaman $\overline{Y} \subseteq F_1$'dir.
2. İndirgenemez alt kümelerin boş olmayan bir $(Y_j)$ zincirinin birleşimi indirgenemezdir. $F_1$ ve $F_2$ kapalı olmak üzere $\bigcup_j Y_j \subseteq F_1 \cup F_2$ olsun. Her $Y_j$, $F_1$'in ya da $F_2$'nin içindedir. Bir $Y_k \not\subseteq F_1$ ise her $Y_j \supseteq Y_k$, $F_2$'nin içindedir ve her $Y_j \subseteq Y_k$ de öyledir. Dolayısıyla birleşim $F_1$'in ya da $F_2$'nin içindedir.

2\. olgu ve Zorn lemması gereğince her indirgenemez alt küme bir indirgenemez bileşenin içindedir, dolayısıyla $X$ bileşenlerinin birleşimidir. 1. olgu gereğince her bileşen kapalıdır.

::: definition def:prsp-generic-point (Jenerik nokta)
$Z$, bir topolojik uzayın kapalı bir alt kümesi olsun. Bir $z \in Z$ noktası için $\{z\}$'nin kapanışı $Z$ ise $z$'ye $Z$'nin bir **jenerik nokta**sı (generic point) denir.
:::

::: lean def:prsp-generic-point
:::

Jenerik noktası olan bir küme, 1. olgu gereğince indirgenemezdir. $\mathbb{R}^2$ içinde yalnızca tek noktalı kümelerin jenerik noktası vardır. Bir spektrumda her indirgenemez kapalı kümenin bir jenerik noktası, yalnız bir jenerik noktası vardır.

::: theorem thm:prsp-irreducible (Asallar ve indirgenemez kapalı kümeler)
$A$ bir halka olsun. $\operatorname{Spec} A$'nın kapalı bir $Z$ alt kümesi, ancak ve ancak bir $\mathfrak{p}$ asal ideali için $Z = V(\mathfrak{p})$ ise indirgenemezdir. O zaman $\mathfrak{p} = I(Z)$'dir ve $\mathfrak{p}$, $Z$'nin biricik jenerik noktasıdır. Dolayısıyla $\mathfrak{p} \mapsto V(\mathfrak{p})$, $\operatorname{Spec} A$'dan $\operatorname{Spec} A$'nın indirgenemez kapalı alt kümelerinin kümesine bir birebir eşlemedir.
:::

::: proof
@eq:prsp-closure-point gereğince $V(\mathfrak{p})$, $\mathfrak{p}$ noktasının kapanışıdır, dolayısıyla 1. olgu gereğince indirgenemezdir ve $\mathfrak{p}$ onun bir jenerik noktasıdır.

Tersine, $Z$ indirgenemez bir kapalı küme olsun ve $P = I(Z)$ diyelim. $Z \neq \emptyset$ olduğundan $P \neq A$'dır. $fg \in P$ olsun. $Z$'nin her noktası $fg$'yi içerir, dolayısıyla @prop:prsp-closed-sets gereğince $Z \subseteq V(fg) = V(f) \cup V(g)$'dir. Dolayısıyla $Z$, $Z \cap V(f)$ ve $Z \cap V(g)$ kapalı kümelerinin birleşimidir. $Z$ indirgenemez olduğundan bunlardan biri $Z$'dir; diyelim ki $Z \subseteq V(f)$. O zaman $f$, $Z$ üzerinde sıfır olur, dolayısıyla $f \in P$'dir. Demek ki $P$ asaldır. $Z$ kapalı olduğundan @thm:prsp-correspondence gereğince $Z = V(I(Z)) = V(P)$'dir.

$\mathfrak{q}$, $Z = V(\mathfrak{p})$'nin bir jenerik noktası ise $V(\mathfrak{q}) = V(\mathfrak{p})$'dir. Her ikisi de radikal idealdir, dolayısıyla @thm:prsp-correspondence gereğince $\mathfrak{q} = \mathfrak{p}$'dir. Bu, biricikliği ve $\mathfrak{p} = I(Z)$ eşitliğini ispatlar; birebir eşleme bundan çıkar.
:::

::: lean thm:prsp-irreducible
:::

Yani $\operatorname{Spec} A$'nın bir noktası, indirgenemez bir kapalı küme ile aynı şeydir. $\operatorname{Spec}\mathbb{Z}[x]$'in $(p)$ noktası $p$ üzerindeki lifin, $(x^2 + 1)$ noktası eğrinin, $(0)$ ise bütün yüzeyin yerini tutar.

## Minimal asallar

$A$'nın bir $\mathfrak{p}$ asal idealinin içinde, ondan farklı hiçbir asal ideal yer almıyorsa $\mathfrak{p}$'ye **minimal asal ideal** (minimal prime ideal) denir. Daha genel olarak bir asal, $I$'yı içeriyorsa ve daha küçük hiçbir asal $I$'yı içermiyorsa bir $I$ ideali üzerinde minimaldir. $I$ üzerinde minimal olan asallar, $A/I$'nın $A$'da geri okunan minimal asallarıdır.

::: proposition prop:prsp-minimal-exist (Her asal bir minimal asal içerir)
$I$, $A$'nın bir ideali ve $\mathfrak{p}$, $I$'yı içeren bir asal olsun. O zaman $\mathfrak{p}$, $I$ üzerinde minimal olan bir asal içerir. Özel olarak $A$'nın her asalı $A$'nın bir minimal asalını içerir.
:::

::: proof
$\Sigma$, $I \subseteq \mathfrak{q} \subseteq \mathfrak{p}$ olan $\mathfrak{q}$ asallarının, ters kapsamayla sıralanmış kümesi olsun. $\mathfrak{p}$'yi içerir. $(\mathfrak{q}_j)$, $\Sigma$ içinde boş olmayan bir zincir ve $\mathfrak{q} = \bigcap_j \mathfrak{q}_j$ olsun. Bu, $I$'yı içerir ve $1$'i içermez. $ab \in \mathfrak{q}$ ve $a \notin \mathfrak{q}$ olsun; diyelim ki $a \notin \mathfrak{q}_k$. O zaman $b \in \mathfrak{q}_k$'dir, dolayısıyla $b$, her $\mathfrak{q}_j \supseteq \mathfrak{q}_k$'nin içindedir. Her $\mathfrak{q}_j \subseteq \mathfrak{q}_k$, $a$'yı içermez, dolayısıyla $b$'yi içerir. Demek ki $b \in \mathfrak{q}$'dur ve $\mathfrak{q}$ asaldır. $\mathfrak{q}$, zincir için $\Sigma$ içinde bir sınırdır. Zorn lemması gereğince $\Sigma$'nın ters sıralamaya göre bir maksimal elemanı, yani $\mathfrak{p}$'nin içinde $I$ üzerinde minimal bir asal vardır.
:::

::: lean prop:prsp-minimal-exist
:::

::: corollary cor:prsp-minimal-components (Minimal asallar ve indirgenemez bileşenler)
$\operatorname{Spec} A$'nın indirgenemez bileşenleri, $A$'nın $\mathfrak{p}$ minimal asalları için $V(\mathfrak{p})$ kümeleridir ve bunların jenerik noktaları minimal asallardır. Aynı biçimde $V(I)$'nın indirgenemez bileşenleri, $I$ üzerinde minimal olan $\mathfrak{p}$ asalları için $V(\mathfrak{p})$ kümeleridir.
:::

::: proof
Bileşenler kapalı ve indirgenemezdir, dolayısıyla @thm:prsp-irreducible gereğince her biri bir $\mathfrak{p}$ asalı için $V(\mathfrak{p})$'dir. Ancak ve ancak $\mathfrak{q} \subseteq \mathfrak{p}$ ise $V(\mathfrak{p}) \subseteq V(\mathfrak{q})$ olduğundan, $V(\mathfrak{p})$ kümesi ancak ve ancak $\mathfrak{p}$ minimal ise indirgenemez kapalı kümeler arasında maksimaldir. Her indirgenemez küme, indirgenemez olan kapanışının içindedir. Dolayısıyla maksimal indirgenemez kümeler, maksimal indirgenemez kapalı kümelerdir. $V(I)$ için bunu @prop:prsp-functorial ile $A/I$'ya uygulayın.
:::

::: lean cor:prsp-minimal-components
:::

Her asal bir minimal asal içerdiğinden @cor:prsp-radical-primes, $\mathfrak{p}$ minimal asalları üzerinden $\operatorname{nil}(A) = \bigcap \mathfrak{p}$ verir.

::: example ex:prsp-axes (İki eksen)
$A = k[x, y]/(xy)$ olsun. Asalları, $k[x, y]$'nin $xy$'yi içeren asallarının, yani $x$'i ya da $y$'yi içeren asalların görüntüleridir. Böyle her asal $(x)$'i ya da $(y)$'yi içerir ve her ikisi de asaldır. Dolayısıyla $A$'nın minimal asalları $(\bar{x})$ ve $(\bar{y})$'dir. $\operatorname{Spec} A$'nın bileşenleri $V(\bar{x})$, yani $y$-ekseni, ve $V(\bar{y})$, yani $x$-eksenidir; jenerik noktaları $(\bar{x})$ ve $(\bar{y})$'dir (@fig:prsp-axes). Nilradikal, $(xy)$ modülünde $(x) \cap (y) = (xy)$'dir ve bu $0$'dır, dolayısıyla $A$ indirgenmiştir.
:::

::: figure fig:prsp-axes {fig=a7-prsp-axes width=0.85}
Gerçek noktalarıyla çizilen $\operatorname{Spec} k[x, y]/(xy)$. İki indirgenemez bileşeni vardır: $y$-ekseni $V(\bar{x})$ ve $x$-ekseni $V(\bar{y})$. Bunların jenerik noktaları $(\bar{x})$ ve $(\bar{y})$, doğrular boyunca bulutlar olarak çizilmiştir. Bileşenler $(\bar{x}, \bar{y})$ kapalı noktasında kesişir.
:::

Aynı yöntem, tek terimlilerle üretilen her ideal için işler. $k[x, y, z]$ içinde $I = (xy, xz)$ olsun. Bir asal ancak ve ancak $x$'i içeriyorsa ya da $y$ ile $z$'yi içeriyorsa $xy$ ve $xz$'yi içerir. Dolayısıyla $I$ üzerinde minimal olan asallar $(x)$ ve $(y, z)$'dir, yani bir düzlem ve bir doğrudur ve $\operatorname{rad}(I) = (x) \cap (y, z) = (xy, xz)$'dir.

## Bir tek terimli idealin minimal asalları

$I$, $k[x_1, \dots, x_n]$ içinde hiçbiri $1$ olmayan $m_1, \dots, m_r$ tek terimlileriyle üretilsin. $m_j$'nin desteği, içinde geçen değişkenlerin kümesidir. Bir $T$ değişkenler kümesi için $(x_i : i \in T)$ ideali asaldır, çünkü ona göre bölüm halkası öteki değişkenlerin polinom halkasıdır, yani bir tamlık bölgesidir.

Bir $\mathfrak{p}$ asalı, ancak ve ancak $m_j$'nin desteğinden bir değişken içeriyorsa $m_j$'yi içerir. Dolayısıyla $\mathfrak{p} \supseteq I$ ise $\mathfrak{p}$'deki değişkenlerin $T$ kümesi her destekle kesişir ve $(x_i : i \in T) \subseteq \mathfrak{p}$'dir. Demek ki $I$ üzerinde minimal olan asallar, her destekle kesişen ve bu özelliğe göre minimal olan $T$ kümeleri için $(x_i : i \in T)$ idealleridir. Bu kümeler, ayrıtları destekler olan hiperçizgenin minimal köşe örtüleridir.

::: algorithm alg:prsp-components (Bir tek terimli idealin minimal asalları)
Girdi: $n$ değişkenli $m_1, \dots, m_r$ tek terimlilerinin üs vektörleri. Çıktı: $I = (m_1, \dots, m_r)$ üzerinde minimal olan asallar, $T$ değişken kümeleri olarak.

1. Bir $j$ için $m_j = 1$ ise $I = (1)$ olduğundan hiçbir asal döndürmeyin.
2. Her $m_j$'nin desteğini hesaplayın.
3. $\{1, \dots, n\}$'nin $T$ alt kümelerini büyüklük sırasıyla dolaşın. $T$ her destekle kesişiyorsa ve daha önce tutulan hiçbir kümeyi içermiyorsa $T$'yi tutun.
4. Tutulan kümeleri döndürün.
:::

$T$'nin içindeki daha küçük bir örtü daha önce gelirdi, dolayısıyla tutulan kümeler minimal örtülerdir. Çalıştırma $2^n$ alt kümeyi test eder; bu, küçük $n$ için uygundur. Program değişken kümelerini bit maskeleri olarak saklar.

```go file=examples/A7/spec/spec.go region=components
var supports []uint
for _, m := range gens {
    var s uint // the variables that occur in the generator m
    for i, e := range m {
        if e > 0 {
            s |= 1 << i
        }
    }
    if s == 0 {
        return nil // a generator 1: the ideal is the whole ring
    }
    supports = append(supports, s)
}
var kept []uint
for size := 0; size <= n; size++ {
    for S := uint(0); S < 1<<n; S++ {
        if bits.OnesCount(S) != size {
            continue
        }
        covers := true // (x_i : i in S) contains every generator
        for _, s := range supports {
            if s&S == 0 {
                covers = false
                break
            }
        }
        smaller := false // S contains a cover found before, so its prime is not minimal
        for _, T := range kept {
            if T&S == T {
                smaller = true
                break
            }
        }
        if covers && !smaller {
            kept = append(kept, S)
        }
    }
}
```

Testler $(xy, xz)$, $(xy)$, $(x^2, xy)$ ve $(xy, yz, xz)$'yi kontrol eder. Sonuncusunun üç minimal asalı $(x, y)$, $(x, z)$ ve $(y, z)$, yani uzayın üç koordinat ekseni vardır.

@fig:prsp-spec-plane, cebirsel kapalı bir $k$ cismi için $\operatorname{Spec} k[x, y]$'nin noktalarını bir araya toplar: kapalı noktalar, indirgenemez eğrilerin jenerik noktaları ve düzlemin $(0)$ jenerik noktası. Bölüm 6 başka nokta olmadığını ispatlar.

::: figure fig:prsp-spec-plane {fig=a7-prsp-spec-plane width=0.85}
Cebirsel kapalı bir $k$ cismi için $\operatorname{Spec} k[x, y]$. $(x - a, y - b)$ kapalı noktaları düzlemin noktalarıdır. Her $f = 0$ indirgenemez eğrisinin, eğri boyunca bir bulut olarak çizilen bir $(f)$ jenerik noktası vardır. Düzlemin $(0)$ jenerik noktası hiçbir has kapalı kümenin içinde değildir.
:::

::: pitfall
Gerçek resimler yanıltabilir. $\mathbb{R}[x, y]$ içinde $V(x^2 + y^2)$ kümesi, jenerik noktası $(x^2 + y^2)$ olmak üzere indirgenemezdir, ama biricik gerçek noktası orijindir. $(x - 1, y^2 + 1)$ gibi kapalı noktalar da içerir. $V(x^2 + y^2 + 1)$'in ise hiç gerçek noktası yoktur, yine de boş değildir.
:::

::: check chk:prsp-irreducible
1. $\operatorname{Spec}\mathbb{Z}/12$ indirgenemez midir? Bileşenlerini bulun.
2. $k[x, y]$ içinde $(x^2 y, x y^3)$ üzerinde minimal olan asalları bulun.
3. $\operatorname{Spec}\mathbb{C}[x, y]$ içinde $V(y - x^2)$'nin jenerik noktasını ve bir kapalı noktasını bulun.
:::
