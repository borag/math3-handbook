---
title: Doğrusallaştırma
source: content/N4-ordinary-differential-equations/09-linearization/02-lzn-linearization.md
source_hash: "e4bfc0e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $\mathbf{p}$ denge noktasının yakınında $\mathbf{f}$ alanı küçüktür ve onun en iyi doğrusal yaklaşımı Jacobi matrisiyle verilir. $\mathbf{y} = \mathbf{x} - \mathbf{p}$ koordinatında sistem, bir doğrusal sistem ile küçük bir hatanın toplamı olur. Bu kısım doğrusal sistemi tanımlar ve onun, sabit tutulan her zaman için $\mathbf{p}$ yakınındaki akışı betimlediğini gösterir.

## Bir denge noktasında Jacobi matrisi

$\mathbf{p}$, @eq:lzn-system için bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$, $\mathbf{f}$'nin $\mathbf{p}$ noktasındaki Jacobi matrisi olsun (@def:jacobian-matrix). @thm:jacobian-represents-derivative ve $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ ile,
$$ \mathbf{f}(\mathbf{p} + \mathbf{y}) = A \mathbf{y} + \mathbf{r}(\mathbf{y}) , \qquad \frac{|\mathbf{r}(\mathbf{y})|}{|\mathbf{y}|} \to 0 \quad \text{şu durumda: } \mathbf{y} \to \mathbf{0} . $$ {#eq:lzn-remainder}
Böylece $\mathbf{x} = \mathbf{p} + \mathbf{y}$, @eq:lzn-system denklemini ancak ve ancak $\mathbf{y}' = A\mathbf{y} + \mathbf{r}(\mathbf{y})$ ise çözer. Küçük $\mathbf{y}$ için $\mathbf{r}(\mathbf{y})$ terimi $A\mathbf{y}$ yanında küçüktür.

::: definition def:lzn-linearization (Doğrusallaştırma)
$\mathbf{p}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin bir denge noktası olsun ve $\mathbf{f}$, $C^1$ sınıfından olsun. Şu doğrusal sisteme
$$ \mathbf{y}' = A \mathbf{y} , \qquad A = D\mathbf{f}(\mathbf{p}) , $$ {#eq:lzn-linear}
sistemin $\mathbf{p}$ noktasındaki **doğrusallaştırma**sı (linearization) denir.
:::

::: lean def:lzn-linearization
:::

Düzlemde doğrusallaştırmanın türü, @thm:lsys-classification ile $A$'nın izinden ve determinantından çıkar. Bölümün geri kalanı, bu türün $\mathbf{p}$ yakınında doğrusal olmayan sistemin de türü olup olmadığını sorar.

::: example ex:lzn-pendulum-linear (Sarkaç, doğrusallaştırılmış)
@eq:lzn-pendulum sarkacı için,
$$ D\mathbf{f}(x_1, x_2) = \begin{pmatrix} 0 & 1 \\ -\cos x_1 & -c \end{pmatrix} . $$
$(0, 0)$ noktasında matrisin izi $T = -c$ ve determinantı $D = 1$'dir. $0 < c < 2$ için $D > T^2/4$ ve $T < 0$ olur, dolayısıyla doğrusallaştırma kararlı bir odaktır. $c = \frac12$ için özdeğerler $-\frac14 \pm i\frac{\sqrt{15}}{4}$'tür. $(\pi, 0)$ noktasında matris $\begin{pmatrix} 0 & 1 \\ 1 & -c \end{pmatrix}$'dir ve $D = -1 < 0$ olur. Bu, her $c$ için bir eyerdir ve özdeğerleri $\frac12 \big( -c \pm \sqrt{c^2 + 4} \big)$'tür. Bunlar @fig:lzn-opening içindeki resmin orta ve sağ panelleridir.
:::

::: example ex:lzn-competition-linear (Rekabet eden türler, doğrusallaştırılmış)
@eq:lzn-competition için,
$$ D\mathbf{f}(x, y) = \begin{pmatrix} 3 - 2x - 2y & -2x \\ -y & 2 - x - 2y \end{pmatrix} . $$
$(0, 0)$ noktasında bu matris $\operatorname{diag}(3, 2)$'dir, yani kararsız bir düğümdür. $(3, 0)$ noktasında $\begin{pmatrix} -3 & -6 \\ 0 & -1 \end{pmatrix}$'dir. Özdeğerleri $-3$ ve $-1$'dir, yani kararlı bir düğümdür. $(0, 2)$ noktasında $\begin{pmatrix} -1 & 0 \\ -2 & -2 \end{pmatrix}$'dir. Özdeğerleri $-1$ ve $-2$'dir, yine kararlı bir düğümdür. $(1, 1)$ noktasında $\begin{pmatrix} -1 & -2 \\ -1 & -1 \end{pmatrix}$'dir ve $D = -1$ olur. Bu, özdeğerleri $-1 \pm \sqrt2$ olan bir eyerdir. Bu türler @fig:lzn-competition içindeki resimle uyuşur.
:::

SIR modeli için $(S, I) \mapsto (-\beta S I, \beta S I - \gamma I)$ dönüşümünün bir $(S_0, 0)$ denge noktasındaki Jacobi matrisi şudur:
$$ \begin{pmatrix} 0 & -\beta S_0 \\ 0 & \beta S_0 - \gamma \end{pmatrix} , $$
Özdeğerleri $0$ ile $\beta S_0 - \gamma$'dır. $0$ özdeğeri, denge noktaları doğrusunun yönüne aittir. Öbür özdeğer ancak ve ancak eşiğin üstünde, yani $S_0 > \rho$ ise pozitiftir. $0$ özdeğerli bir doğrusallaştırma, @thm:lsys-classification içindeki dört türden biri değildir ve bu bölümün teoremleri onu kapsamaz.

## Akışın türevi

@eq:lzn-system akışı $\varphi_t$, $C^1$ sınıfındandır ve türevi $D\varphi_t(\boldsymbol{\xi})$, $\boldsymbol{\xi}$ noktasından geçen çözüm boyunca varyasyonel denklemi çözer (@thm:dep-differentiable). Bir denge noktasında bu çözüm sabittir ve varyasyonel denklemin katsayıları sabittir.

::: proposition prop:lzn-flow-derivative (Bir denge noktasında akışın türevi)
$\mathbf{p}$, @eq:lzn-system için bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$ olsun. Her $t \in \mathbb{R}$ için $\varphi_t$ zaman-$t$ dönüşümü, $\mathbf{p}$'nin bir komşuluğunda tanımlıdır, $C^1$ sınıfındandır ve şu eşitlik geçerlidir:
$$ D\varphi_t(\mathbf{p}) = e^{tA} . $$
Dolayısıyla sabit tutulan her $t$ için $\mathbf{y} \to \mathbf{0}$ iken $\varphi_t(\mathbf{p} + \mathbf{y}) = \mathbf{p} + e^{tA} \mathbf{y} + o(|\mathbf{y}|)$ olur.
:::

::: proof
$\mathbf{p}$'den geçen çözüm sabittir ve her $t$ için vardır, bu yüzden $(t, \mathbf{p})$ akışın tanım kümesi $\Omega$ içinde yer alır. Bu küme @prop:dep-flow-continuous gereğince açıktır ve akış bu küme üzerinde @thm:dep-differentiable gereğince $C^1$ sınıfındandır. Böylece $\varphi_t$, $\mathbf{p}$'nin bir komşuluğunda tanımlıdır ve $C^1$ sınıfındandır. Aynı teoremle $X(t) = D\varphi_t(\mathbf{p})$, $t \mapsto \varphi_t(\mathbf{p}) = \mathbf{p}$ boyunca @eq:dep-variational varyasyonel denklemini çözer, yani $X' = D\mathbf{f}(\mathbf{p}) X = A X$ ve $X(0) = I$ olur. Bu doğrusal sistemin çözümü @thm:lsys-exp-solution ile $X(t) = e^{tA}$'dır. Son ifade türevin tanımıdır.
:::

Demek ki birinci mertebeden, $\mathbf{p}$ yakınındaki akış doğrusallaştırmanın akışıdır. @fig:lzn-zoom bunun, sönümlü sarkacın $(\pi, 0)$ eyerinde ne anlama geldiğini gösteriyor. Geniş bir pencerede, eyere yakınsayan ya da eyerden gelen noktaların eğrileri özvektör doğrularından uzağa doğru bükülür. Giderek küçülen pencerelerde doğrusal olmayan portre, @fig:lzn-opening içindeki doğrusal eyere gitgide daha çok benzer.

::: figure fig:lzn-zoom {fig=n4-lzn-zoom width=1.0}
$c = \frac12$ ile sönümlü sarkaç @eq:lzn-pendulum, $(\pi, 0)$ eyerinin yakınında, $(x_1 - \pi, x_2)$ koordinatlarında, yarı genişliği $3$, $0.6$ ve $0.1$ olan pencerelerde. Vurgu renkli eğriler eyere yakınsayan (düz çizgi) ve eyerden ayrılan (kesikli çizgi) yörüngelerdir. Soluk kesikli çizgiler doğrusallaştırmanın özvektör doğrularıdır. En küçük pencerede iki resim birbirinden ayırt edilemez.
:::

Önerme her seferinde tek bir $t$ için geçerli bir ifadedir. $o(|\mathbf{y}|)$ hatası $t$'ye bağlıdır ve bir eyer için $t$ ile büyür, çünkü $e^{tA}$ de büyür. Bu yüzden önerme tek başına, bir çözümün $t \to \infty$ iken nereye gittiğini söylemez. Bunun için tüm $t \ge 0$ değerlerinde birden geçerli tahminlere ihtiyacımız var. Sonraki kısım, $A$'nın bütün özdeğerlerinin gerçek kısmı negatif olduğunda bunları verir.

::: check chk:lzn-linearization
1. $x' = \sin x + y$, $y' = x y - y$ sisteminin orijindeki doğrusallaştırmasını bulun.
2. $c = 3$ olan sarkaçta, $(0, 0)$ noktasındaki doğrusallaştırmanın türü nedir?
3. $x' = -x$, $y' = y + x^2$ için @prop:lzn-flow-derivative ile $D\varphi_t(\mathbf{0})$ değerini hesaplayın.
:::
