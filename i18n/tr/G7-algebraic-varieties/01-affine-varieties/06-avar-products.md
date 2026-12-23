---
title: "Çarpımlar"
source: content/G7-algebraic-varieties/01-affine-varieties/06-avar-products.md
source_hash: "931fae87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlem iki doğrunun çarpımıdır. $X \subseteq \mathbb{A}^n$ ve $Y \subseteq \mathbb{A}^m$ varyeteleri için, ikililerin $X \times Y$ kümesi $\mathbb{A}^{n + m}$'nin içindedir ve yine bir varyetedir.

## Çarpım ve halkası

::: definition def:avar-product (Varyetelerin çarpımı)
$X \subseteq \mathbb{A}^n$ ve $Y \subseteq \mathbb{A}^m$ afin varyeteler olsun. $p \in X$ ve $q \in Y$ olan $(p, q) \in \mathbb{A}^{n + m}$ noktalarının, $\mathbb{A}^{n + m}$'nin Zariski topolojisiyle birlikte, $X \times Y$ kümesine **varyetelerin çarpımı** (product of varieties) denir.
:::

::: lean def:avar-product
:::

$\mathbb{A}^n$'nin koordinatları $x_1, \dots, x_n$, $\mathbb{A}^m$'ninkiler $y_1, \dots, y_m$ olsun. $X \times Y$ kümesi $\mathbb{A}^{n + m}$'de kapalıdır: $I(X)$'in $x_i$'lere göre yazılan polinomlarının ve $I(Y)$'nin $y_j$'lere göre yazılan polinomlarının sıfır kümesidir. $X$'e ve $Y$'ye izdüşümler polinom dönüşümleridir. Bir $Z$ varyetesinden $X \times Y$'ye bir polinom dönüşümü, bir $Z \to X$ ve $Z \to Y$ polinom dönüşümleri çiftiyle aynı şeydir, çünkü koordinatları bu iki dönüşümün koordinatlarıdır.

$X \times Y$ üzerinde hangi fonksiyonlar yaşar? $f \in k[X]$ ve $g \in k[Y]$'den $(p, q) \mapsto f(p)g(q)$ fonksiyonunu elde ederiz. Böyle fonksiyonların toplamları bütün polinom fonksiyonlarını verir, çünkü $x_i$ ve $y_j$'lerin bir tek terimlisi, $x_i$'lerin bir tek terimlisi ile $y_j$'lerin bir tek terimlisinin çarpımıdır. Bu toplamlar tensör çarpımını oluşturur.

::: proposition prop:avar-product-ring (Bir çarpımın koordinat halkası) {lean="none: Mathlib has no coordinate ring of a product of affine varieties as sets of points, so the isomorphism with the tensor product has no statement there"}
$X$ ve $Y$ afin varyeteler olsun. $k$-cebirlerinin şu izomorfizması vardır:
$$ \tau : k[X] \otimes_k k[Y] \to k[X \times Y] , \qquad \tau(f \otimes g)(p, q) = f(p)\,g(q) . $$ {#eq:avar-product-ring}
:::

::: proof
İki izdüşüm, $k$-cebirlerinin $k[X] \to k[X \times Y]$ ve $k[Y] \to k[X \times Y]$ homomorfizmalarını verir. A6, @thm:tnsm-algebra gereğince, $f \otimes g$'yi $f$ ile $g$'nin görüntülerinin çarpımına gönderen yalnız bir $\tau$ $k$-cebiri homomorfizması vardır. Örtendir, çünkü $k[X \times Y]$, $x_i = \tau(x_i \otimes 1)$ ve $y_j = \tau(1 \otimes y_j)$ koordinat fonksiyonları tarafından üretilir. $\tau$'nun birebir olduğu, @exr:avar-product-ring alıştırmasıdır.
:::

Demek ki $k[X] \otimes_k k[Y]$ bir fonksiyonlar halkasıdır ve $0$ dışında nilpotent elemanı yoktur.

## İndirgenemez çarpımlar

::: theorem thm:avar-product (İndirgenemez varyetelerin çarpımları) {lean="none: Mathlib has no irreducibility of a product of affine varieties in the Zariski topology of k^(n + m), which is not the product topology"}
$X$ ve $Y$ indirgenemez afin varyeteler olsun. O zaman $X \times Y$ indirgenemezdir.
:::

::: proof
Çarpım boş değildir. $Z_1$ ve $Z_2$ kapalı alt kümeleriyle $X \times Y = Z_1 \cup Z_2$ olsun.

1. *$X$'in her kopyası iki kümeden birinin içindedir.* $q \in Y$ olsun. $X \to X \times Y$, $p \mapsto (p, q)$ dönüşümü bir polinom dönüşümüdür, dolayısıyla süreklidir. O hâlde $X$, $\{p : (p, q) \in Z_1\}$ ve $\{p : (p, q) \in Z_2\}$ kapalı kümelerinin birleşimidir. $X$ indirgenemez olduğundan bunlardan biri $X$'tir. Demek ki $X \times \{q\} \subseteq Z_1$ ya da $X \times \{q\} \subseteq Z_2$'dir.
2. *Her türden $q$ noktaları kapalı bir küme oluşturur.* $i = 1, 2$ için $Y_i = \{ q \in Y : X \times \{q\} \subseteq Z_i \}$ olsun. O zaman
$$ Y_i = \bigcap_{p \in X} \{ q \in Y : (p, q) \in Z_i \} . $$
$p$'yi sabit tutalım; $Y \to X \times Y$, $q \mapsto (p, q)$ dönüşümü süreklidir. Demek ki kesişimdeki her küme kapalıdır ve $Y_i$ kapalıdır.
3. *Bir tür yeter.* 1\. adım gereğince $Y = Y_1 \cup Y_2$'dir. $Y$ indirgenemez olduğundan bir $i$ için $Y = Y_i$'dir. O zaman $X \times Y \subseteq Z_i$'dir.
:::

::: corollary cor:avar-tensor-domain (Tamlık bölgelerinin tensör çarpımları) {lean="none: Mathlib does not have that the tensor product of two finitely generated domains over an algebraically closed field is a domain"}
$k$ cebirsel kapalı olmak üzere $A$ ve $B$, tamlık bölgesi olan sonlu üreteçli $k$-cebirleri olsun. O zaman $A \otimes_k B$ bir tamlık bölgesidir.
:::

::: proof
@sec:avar-maps kısmındaki gibi, @thm:avar-dictionary gereğince indirgenemez olan $X$ ve $Y$ afin varyeteleri için $A \cong k[X]$ ve $B \cong k[Y]$'dir. @prop:avar-product-ring ve @thm:avar-product gereğince $A \otimes_k B \cong k[X \times Y]$ bir tamlık bölgesidir.
:::

Sonuç $\mathbb{R}$ üzerinde geçerli değildir: $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ halkası $\mathbb{C} \times \mathbb{C}$'ye izomorftur (A6, @prop:tnsm-cc), dolayısıyla sıfır bölenleri vardır.

$X$ ve $Y$ indirgenebilirse ve bileşenleri $X_i$ ve $Y_j$ ise $X \times Y$, $X_i \times Y_j$ kapalı kümelerinin birleşimidir. Bunlar teorem gereğince indirgenemezdir ve hiçbiri bir başkasını içermez. Demek ki bunlar $X \times Y$'nin bileşenleridir.

## Bir çarpımın topolojisi

İki topolojik uzayın çarpımı üzerinde çarpım topolojisi vardır; orada $U$ ve $W$ açık olmak üzere $U \times W$ kümeleri bir taban oluşturur (G1, @def:spq-product). $X \times Y$ üzerindeki Zariski topolojisi bu kümeleri içerir, çünkü $U \times W$, $U$ ile $W$'nin izdüşümler altındaki ters görüntülerinin kesişimidir. Demek ki çarpım topolojisinden daha incedir. $\mathbb{A}^2 = \mathbb{A}^1 \times \mathbb{A}^1$ için kesin olarak daha incedir.

$\mathbb{A}^1$'in boş olmayan bir açık alt kümesi, sonlu sayıda noktası çıkarılmış doğrudur. Demek ki çarpım topolojisinin bir $U \times W$ taban açık kümesi, sonlu sayıda düşey ve yatay doğrusu çıkarılmış düzlemdir. $\Delta = V(x - y) \subseteq \mathbb{A}^2$ köşegeni Zariski topolojisinde kapalıdır. Çarpım topolojisinde kapalı olsaydı, $\Delta$'nın dışındaki her noktanın çevresinde $\Delta$ ile kesişmeyen bir $U \times W$ kümesi bulunurdu. @fig:avar-product ne olduğunu gösterir, @exr:avar-diagonal ise çarpım topolojisinin bütün kapalı kümelerini bulur.

::: figure fig:avar-product {fig=g7-avar-product width=0.95}
Solda: $x = y$ köşegeni ve onun dışında bir $p$ noktası. Sağda: çarpım topolojisinin $p$'yi içeren bir taban açık kümesi, kesikli doğruları çıkarılmış düzlemdir. Köşegenin yalnızca sonlu sayıda noktasını (içi boş noktalar) dışarıda bırakır.
:::

Köşegen her $X \subseteq \mathbb{A}^n$ varyetesi için yararlıdır. $\Delta_X = \{(p, p)\} \subseteq X \times X$ kümesi, $x_i = y_i$ denklemleriyle, kapalıdır. Bir topolojik uzay ancak ve ancak köşegeni çarpım topolojisinde kapalıysa Hausdorff'tur (G1, @exr:spq-hausdorff-product). Burada $X$ nadiren Hausdorff'tur, ama köşegeni daha ince topolojide kapalıdır.

::: proposition prop:avar-agree (Yoğun bir küme üzerinde aynı olan dönüşümler) {lean="none: Mathlib has no polynomial maps between affine varieties as sets of points with the Zariski topology, so the closed set where two maps agree has no statement there"}
$\varphi, \psi : X \to Y$ polinom dönüşümleri olsun. $\varphi(p) = \psi(p)$ olan $p \in X$ noktalarının kümesi $X$'te kapalıdır. Demek ki $\varphi$ ile $\psi$, $X$'in yoğun bir alt kümesi üzerinde aynıysa $\varphi = \psi$'dir.
:::

::: proof
$X$'ten $Y \times Y$'ye giden $p \mapsto (\varphi(p), \psi(p))$ dönüşümü bir polinom dönüşümüdür ve bu küme, kapalı $\Delta_Y$ kümesinin ters görüntüsüdür. Yoğun bir alt kümenin kapanışı $X$'tir.
:::

::: check chk:avar-products
1. $V(xy) \times \mathbb{A}^1$'in koordinat halkasını ve bileşenlerini bulun.
2. $Z \subseteq X$ ve $W \subseteq Y$ kapalı alt kümeler olsun. $Z \times W$, $X \times Y$'nin çarpım topolojisinde kapalı mıdır?
3. $x^2 - y^3$ polinomu $k[x, y]$'de indirgenemezdir. Bu, $k[x, y]/(x^2 - y^3) \otimes_k k[z, w]/(z^2 - w^3)$'ün bir tamlık bölgesi olduğunu neden gösterir?
:::
