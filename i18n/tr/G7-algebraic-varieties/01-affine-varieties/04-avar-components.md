---
title: "Bileşenler"
source: content/G7-algebraic-varieties/01-affine-varieties/04-avar-components.md
source_hash: "29084128"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{A}^3$'te $xz = 0$ ve $yz = 0$ denklemleri $z = 0$ iken, ayrıca $x = y = 0$ iken geçerlidir. Demek ki $V(xz, yz)$, bir düzlem ile gerçek resimde ona dik olan bir doğrunun birlikte oluşturduğu kümedir (@fig:avar-components). Uzayda iki denklem bir eğri vermek zorunda değildir ve bir varyetenin farklı boyutlarda parçaları olabilir.

::: figure fig:avar-components {fig=g7-avar-components width=0.62}
Uzayda $V(xz, yz)$ varyetesi. İndirgenemez bileşenleri, orijinde kesişen $z = 0$ düzlemi ve $x = y = 0$ doğrusudur.
:::

## Ayrışım

Her $X$ varyetesi bir Noether topolojik uzayıdır (@sec:avar-topology). Demek ki A7, @thm:prsp-components uygulanabilir: $X$'in sonlu sayıda $X_1, \dots, X_r$ indirgenemez bileşeni vardır ve
$$ X = X_1 \cup \dots \cup X_r . $$ {#eq:avar-components}
Bunlar $X$'in maksimal indirgenemez kapalı alt kümeleridir. Aynı teorem bir test verir. $X$, indirgenemez kapalı kümelerin sonlu bir birleşimi olarak yazılmışsa ve bunların hiçbiri bir başkasının içinde değilse, bu kümeler bileşenlerdir.

@thm:avar-dictionary sözlüğünde daha büyük indirgenemez kümeler daha küçük asallara aittir. Demek ki $X$'in bileşenleri, $k[X]$'in $\mathfrak{p}$ minimal asalları için $V(\mathfrak{p})$ kümeleridir. Bir polinom ancak ve ancak her bileşen üzerinde sıfır oluyorsa $X$ üzerinde sıfır olur, dolayısıyla
$$ I(X) = I(X_1) \cap \dots \cap I(X_r) . $$ {#eq:avar-components-ideal}

::: example ex:avar-plane-line (Bir düzlem ve bir doğru)
$X = V(xz, yz)$ olsun. $\mathbb{A}^3$'ün bir noktası ancak ve ancak $z = 0$ ya da $x = y = 0$ ise $X$'in üzerindedir, dolayısıyla $X = V(z) \cup V(x, y)$'dir. $k[x, y, z]$'nin $(z)$ ve $(x, y)$ idealleri asaldır, çünkü bölüm halkaları $k[x, y]$ ve $k[z]$'dir. Demek ki @thm:avar-dictionary gereğince iki küme de indirgenemezdir ve hiçbiri ötekini içermez. Bunlar $X$'in iki bileşenidir.

@eq:avar-components-ideal gereğince $X$'in ideali $(z) \cap (x, y)$'dir. $f = zg$, $(x, y)$'nin içinde olsun. Bu ideal asaldır ve $z$'yi içermez, dolayısıyla $g \in (x, y)$ ve $f \in (xz, yz)$'dir. O hâlde $I(X) = (xz, yz)$'dir ve yola çıktığımız iki denklem idealin tamamını üretir. $k[X]$ içinde, sıfırdan farklı $x$ ve $z$ fonksiyonlarının çarpımı $0$'dır: birincisi doğru üzerinde, ikincisi düzlem üzerinde sıfır olur.
:::

## Hiperyüzeyler

::: definition def:avar-hypersurface (Afin hiperyüzey)
$\mathbb{A}^n$ içinde, sabit olmayan bir $f \in k[x_1, \dots, x_n]$ polinomu için $V(f)$ varyetesine bir **afin hiperyüzey** (affine hypersurface) denir. $n = 2$ için ona afin düzlem eğrisi, $n = 3$ için $\mathbb{A}^3$ içinde bir yüzey denir.
:::

::: lean def:avar-hypersurface
:::

$k[x_1, \dots, x_n]$ halkası bir tek türlü çarpanlama bölgesidir (A4, @cor:pring-z-ufd). Demek ki bir $c \neq 0$ sabiti, $e_i \geq 1$ üsleri ve hiçbir ikisi sabit bir çarpan farkıyla aynı olmayan indirgenemez $f_i$ polinomları için $f = c\,f_1^{e_1} \cdots f_r^{e_r}$'dir.

::: proposition prop:avar-hypersurface (Bir hiperyüzeyin bileşenleri) {lean="none: the components of a hypersurface from the factorization of f need the Nullstellensatz for principal ideals and unique factorization in k[x_1, ..., x_n], which Mathlib does not combine"}
$f = c\,f_1^{e_1} \cdots f_r^{e_r}$ yukarıdaki gibi olsun.

1. $V(f)$'nin bileşenleri $V(f_1), \dots, V(f_r)$'dir. Bunlar birbirinden farklıdır ve $I(V(f_i)) = (f_i)$'dir.
2. $I(V(f)) = (f_1f_2 \cdots f_r)$.
3. Sabit olmayan iki polinom, ancak ve ancak indirgenemez çarpanları, sabit çarpanlar farkıyla, aynıysa aynı hiperyüzeyi tanımlar. Özel olarak, indirgenemez bir $V(f)$ hiperyüzeyi $f$'yi sabit bir çarpan ve bir üs farkıyla belirler.
:::

::: proof
1. Bir çarpım bir noktada ancak ve ancak bir çarpanı orada $0$ ise $0$'dır, dolayısıyla $V(f) = V(f_1) \cup \dots \cup V(f_r)$'dir. Bir tek türlü çarpanlama bölgesinde indirgenemez bir eleman bir asal ideal üretir. Demek ki $(f_i)$ asaldır, dolayısıyla radikaldir ve @thm:avar-dictionary, $V(f_i)$'nin indirgenemez olduğunu ve idealinin $(f_i)$ olduğunu gösterir. $V(f_i) \subseteq V(f_j)$ ise $(f_j) \subseteq (f_i)$'dir, dolayısıyla $f_i$, $f_j$'yi böler. İkisi de indirgenemez olduğundan sabit bir çarpan farkıyla aynıdırlar ve $i = j$'dir. Demek ki $V(f_i)$'ler bileşenlerdir.
2. @eq:avar-components-ideal gereğince ideal $(f_1) \cap \dots \cap (f_r)$'dir. $f_i$'ler farklı indirgenemez elemanlar olduğundan, bir polinom ancak ve ancak onların çarpımına bölünüyorsa her $f_i$'ye bölünür.
3. 1\. madde gereğince $V(f)$ kümesi $(f_i)$ ideallerini belirler, dolayısıyla $f_i$'leri sabit çarpanlar farkıyla belirler. Tersine, $f_i$'ler $V(f)$'yi belirler.
:::

Önerme $\mathbb{R}$ üzerinde geçerli değildir: orada $x^2 + y^2$ indirgenemezdir ve sıfır kümesi tek bir noktadır (@sec:avar-computing).

Örneğin $x^4 - y^4 = (x - y)(x + y)(x^2 + y^2)$, $\mathbb{C}$ üzerinde $\mathbb{A}^2$'de dört doğru tanımlar, çünkü $x^2 + y^2 = (x + iy)(x - iy)$'dir. Karakteristik $2$'de $x^4 - y^4 = (x - y)^4$'tür ve tek bir doğru vardır.

::: check chk:avar-components
1. $V(x^2y^3 - x^2y^2) \subseteq \mathbb{A}^2$'nin bileşenlerini ve bu varyetenin idealini bulun.
2. $V(xy - x, \; y^2 - y) \subseteq \mathbb{A}^2$'nin bileşenlerini bulun.
3. $f$ ve $g$, $k[x, y]$'de $g \notin (f)$ olan indirgenemez polinomlar olsun. $V(f) \cap V(g)$ ne kadar büyük olabilir?
:::
