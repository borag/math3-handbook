---
title: "Projektif varyeteler tamdır"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/05-mrat-complete.md
source_hash: "e74ddf85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kompaktlığın yerine geçen bir özellik

Zariski topolojisinde her varyete, $\mathbb{A}^1$ bile, açık örtüler anlamında kompakttır. Demek ki bu kavram $\mathbb{A}^1$'i $\mathbb{P}^1$'den ayırmaz. Topolojide kompakt uzayların başka bir betimlemesi vardır: $K$, ancak ve ancak her $Y$ uzayı için $K \times Y \to Y$ izdüşümü kapalı kümeleri kapalı kümelere gönderiyorsa kompakttır. Bu, varyeteler için işler.

::: definition def:mrat-complete (Tam varyete) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, which the definition of a complete variety needs"}
Her kuazi projektif $Y$ varyetesi için $X \times Y \to Y$ izdüşümü kapalı kümeleri kapalı kümelere gönderiyorsa kuazi projektif $X$ varyetesine **tam varyete** (complete variety) denir.
:::

$\mathbb{A}^1$ doğrusu tam değildir. $xy = 1$ hiperbolü $\mathbb{A}^1 \times \mathbb{A}^1$ içinde kapalıdır ve $(x, y) \mapsto y$ altındaki görüntüsü $\mathbb{A}^1 \setminus \{ 0 \}$'dır; bu ise kapalı değildir. Hiperbolün $y = 0$ üzerindeki noktası, sonsuza gittiği için eksiktir. $\mathbb{P}^1 \times \mathbb{A}^1$ içinde bu nokta vardır (@fig:mrat-elimination). Denklem $xy = x_0$ olur ve $y = 0$ üzerinde $[x_0 : x] = [0 : 1]$ çözümü vardır.

::: figure fig:mrat-elimination {fig=g7-mrat-elimination width=0.95}
$y$ koordinatlı doğru üzerindeki iki kapalı küme ve bunların doğru üzerindeki görüntüleri. Solda $\mathbb{C}$ üzerinde, gerçek $x$ için çizilen $y = x^2 - 1$ parabolü doğrunun her noktasına ulaşır. Sağda $\mathbb{A}^1 \times \mathbb{A}^1$ içindeki $xy = 1$ hiperbolü $0$ noktasına ulaşmaz. Oklar eksik noktanın nerede olduğunu gösterir: sonsuzda.
:::

## Teorem

::: theorem thm:mrat-complete (Projektif varyeteler tamdır) {lean="none: Mathlib has no product of quasi-projective varieties and no elimination theory, which the main theorem of elimination needs"}
$X$ projektif bir varyete ve $Y$ kuazi projektif bir varyete olsun. $Z \subseteq X \times Y$ kapalı ise $X \times Y \to Y$ izdüşümü altındaki görüntüsü $Y$ içinde kapalıdır.
:::

::: proof
*İndirgemeler.* $X \subseteq \mathbb{P}^n$ olsun. O zaman $X \times Y$, $\mathbb{P}^n \times Y$ içinde kapalıdır, dolayısıyla $X = \mathbb{P}^n$ olduğunu varsayabiliriz. $Y$'nin bir alt kümesi, bir açık örtünün her kümesiyle kesişimi orada kapalıysa kapalıdır. Demek ki @prop:mrat-affine-basis gereğince $Y$'nin bir $\mathbb{A}^m$'nin kapalı bir alt kümesi olduğunu varsayabiliriz. O zaman $Z$, şu polinomların $\mathbb{P}^n \times Y$ içindeki ortak sıfır kümesidir:
$$ F_1(x, y), \dots, F_r(x, y) , \qquad F_j \text{ homojen, derecesi } d_j \text{, değişkenler: } x = (x_0, \dots, x_n) , $$
burada katsayılar $k[Y]$ içindedir. Bu, @prop:mrat-product önermesinin 4. maddesidir ve Hilbert taban teoremi gereğince sonlu sayıda denklem yeter.

*Görüntünün dışındaki bir nokta.* $q \in Y$'yi sabit tutun. $S = k[x_0, \dots, x_n]$ içindeki $F_1(x, q), \dots, F_r(x, q)$ formlarının $\mathbb{P}^n$ içinde ancak ve ancak $q$ görüntünün içindeyse bir ortak sıfırı vardır. Projektif Nullstellensatz gereğince (@thm:pvar-nullstellensatz) $q$, ancak ve ancak bir $d$ için şu geçerliyse görüntünün içinde *değildir*:
$$ S_d \subseteq \bigl( F_1(x, q), \dots, F_r(x, q) \bigr) . $$ {#eq:mrat-all-forms}
$d \ge 0$ için $W_d \subseteq Y$, @eq:mrat-all-forms koşulunu sağlayan $q$ noktalarının kümesi olsun. Görüntünün tümleyeni bütün $W_d$'lerin birleşimidir. Demek ki her $W_d$'nin açık olduğunu göstermek yeter.

*Bir matrisin rankı.* @eq:mrat-all-forms içindeki idealin $d$ dereceli kısmı, $x^\alpha$ derecesi $d - d_j$ olan bir tek terimli olmak üzere, $x^\alpha F_j(x, q)$ çarpımlarıyla gerilir. Bu çarpımların katsayılarını, $d$ dereceli her tek terimli için bir sütunu olan bir $A_d(q)$ matrisinin satırları olarak yazın. Bunun elemanları $k[Y]$'deki fonksiyonlardır. $q$ noktası, ancak ve ancak satırlar $S_d$'yi geriyorsa, yani $A_d(q)$'nun rankı $N = \dim S_d$ ise $W_d$'nin içindedir. Bu, $A_d(q)$'nun bir $N \times N$ minörünün $0$ olmadığı anlamına gelir. Her minör $k[Y]$'nin bir elemanıdır, dolayısıyla $W_d$ esas açık kümelerin bir birleşimidir.
:::

::: example ex:mrat-rank-matrix (İki doğrusal formun matrisi)
$X = \mathbb{P}^1$ ve $Y$, koordinatı $y$ olan $\mathbb{A}^1$ olsun ve $Z$, $F_1 = yx_0 - x_1$ ve $F_2 = x_0 - yx_1$ ile verilsin. $d = 1$ için matrisin satırları, $F_1$ ve $F_2$'nin $x_0$ ve $x_1$'deki katsayılarıdır:
$$ A_1(y) = \begin{pmatrix} y & -1 \\ 1 & -y \end{pmatrix} , \qquad \det A_1(y) = 1 - y^2 . $$
Demek ki $W_1$, $y^2 \ne 1$ açık kümesidir. $y = \pm 1$ için formların $[1 : y]$ ortak sıfırı vardır. Bu nedenle $Z$'nin görüntüsü, determinantın sıfır kümesi olan $\{ 1, -1 \}$'dir.
:::

İspat bir yok etme yöntemidir. Görüntü, bütün $A_d$ matrislerinin bütün $N \times N$ minörlerinin ortak sıfır kümesidir. $n = 1$ ve iki $F$ ve $G$ formu için tek bir matris yeter. Bu, determinantı resültant olan Sylvester matrisidir (@exr:mrat-resultant).

## Sonuçlar

::: corollary cor:mrat-image (Bir projektif varyetenin görüntüsü) {lean="none: Mathlib has no completeness of projective varieties, so the closed image of a projective variety has no statement there"}
$X$ projektif bir varyete ve $\varphi : X \to Y$, kuazi projektif bir varyeteye giden bir morfizma olsun. O zaman $\varphi(X)$, $Y$ içinde kapalıdır.
:::

::: proof
@prop:mrat-graph gereğince $\varphi$'nin grafiği $X \times Y$ içinde kapalıdır ve $\varphi(X)$ bunun $Y$ içindeki görüntüsüdür.
:::

::: corollary cor:mrat-constant (Bir projektif varyete üzerindeki regüler fonksiyonlar) {lean="none: Mathlib has no regular functions on projective varieties and no completeness theorem, so their constancy has no statement there"}
$X$ projektif bir varyete ve $f \in \mathcal{O}_X(X)$ olsun. $X$ indirgenemezse, hatta yalnızca bağlantılıysa, $f$ sabittir. Genel olarak $f$, $X$'in her bağlantılı bileşeni üzerinde sabittir.
:::

::: proof
$f$'yi bir $X \to \mathbb{A}^1 \subseteq \mathbb{P}^1$ morfizması olarak görün. @cor:mrat-image gereğince görüntü $\mathbb{P}^1$ içinde kapalıdır ve sonsuzdaki noktayı içermez. $\mathbb{P}^1$'in, $\mathbb{P}^1$ dışındaki kapalı alt kümeleri sonludur, dolayısıyla görüntü sonludur. $X$ bağlantılı ise görüntü bağlantılıdır, dolayısıyla tek bir noktadır. İndirgenemez bir uzay bağlantılıdır. Son ifade için bunu bağlantılı bileşenlere uygulayın. Her biri, sonlu sayıdaki indirgenemez bileşenden bazılarının birleşimidir, dolayısıyla $X$ içinde kapalıdır ve projektiftir.
:::

::: corollary cor:mrat-affine-projective (Afin ve projektif) {lean="none: Mathlib has no completeness of projective varieties and no morphisms to affine varieties as sets of points, so this corollary has no statement there"}
İndirgenemez bir projektif varyeteden bir afin varyeteye giden bir morfizma sabittir. Hem projektif hem afin olan kuazi projektif bir varyete sonlu bir kümedir.
:::

::: proof
Morfizmanın koordinatları regüler fonksiyonlardır, dolayısıyla @cor:mrat-constant gereğince sabittir. İkinci ifade için birincisini, her indirgenemez bileşenin afin varyeteye içerme dönüşümüne uygulayın.
:::

::: check chk:mrat-complete
1. $\{ ([x_0 : x_1], y) : x_1y = x_0 \} \subseteq \mathbb{P}^1 \times \mathbb{A}^1$ kümesi kapalıdır. $\mathbb{A}^1$ içindeki görüntüsü nedir?
2. Hangi $(a, b, c, e) \in \mathbb{A}^4$ için $as + bt$ ve $cs + et$ doğrusal formlarının $\mathbb{P}^1$ içinde bir ortak sıfırı vardır? İspattaki $A_1$ matrisi nedir?
3. $\{ [1 : 0], [0 : 1] \} \subseteq \mathbb{P}^1$ projektif varyetesi üzerinde sabit olmayan bir regüler fonksiyon verin.
:::
