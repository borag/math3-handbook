---
title: $\mathbb{R}^n$ içinde diziler
source: content/N2-multivariable-calculus/02-open-sets-continuity/02-top-sequences.md
source_hash: "57bc7323"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki noktalardan oluşan bir $(\mathbf{x}_k)$ dizisi, her $k \ge 1$ için bir $\mathbf{x}_k$ noktası verir. Her noktanın $n$ koordinatı vardır, bu yüzden dizi yan yana duran $n$ sayı dizisidir. $\mathbf{x}_k = (x_{k,1}, \dots, x_{k,n})$ yazarız. Limitin tanımı, mutlak değerin yerine normu koyarak N1'dekini aynen alır.

::: definition def:top-sequence-limit ($\mathbb{R}^n$ içinde bir dizinin limiti)
Her $\varepsilon > 0$ için, her $k \ge N$ için $\lVert \mathbf{x}_k - \mathbf{a} \rVert < \varepsilon$ olacak biçimde bir $N$ varsa $\mathbb{R}^n$ içindeki noktalardan oluşan $(\mathbf{x}_k)$ dizisi $\mathbf{a} \in \mathbb{R}^n$ noktasına yakınsar ve $\mathbf{x}_k \to \mathbf{a}$ yazarız.
:::

::: lean def:top-sequence-limit
:::

Sözle söylersek, $\lVert \mathbf{x}_k - \mathbf{a} \rVert$ uzaklığı 0'a yakınsar ve noktalar bir yerden itibaren her $B(\mathbf{a}, \varepsilon)$ yuvarının içindedir. N1'deki ispat (@thm:limit-unique) limitin tek olduğunu gösterir: $\mathbf{a}$ ve $\mathbf{b}$ iki limitse $\lVert \mathbf{a} - \mathbf{b} \rVert \le \lVert \mathbf{a} - \mathbf{x}_k \rVert + \lVert \mathbf{x}_k - \mathbf{b} \rVert \to 0$ olur. @thm:norms-equivalent gereğince maksimum normu ya da 1-normu aynı yakınsak dizileri ve aynı limitleri verir.

::: proposition prop:coordinatewise-convergence (Koordinat koordinat yakınsama)
$\mathbb{R}^n$ içindeki bir $(\mathbf{x}_k)$ dizisi ancak ve ancak her $i = 1, \dots, n$ koordinatı için $x_{k,i} \to a_i$ ise $\mathbf{a}$ noktasına yakınsar.
:::

::: proof
Her $i$ için @eq:rn-coordinate-bound eşitsizliği $|x_{k,i} - a_i| \le \lVert \mathbf{x}_k - \mathbf{a} \rVert$ verir. Bu yüzden $\mathbf{x}_k \to \mathbf{a}$ ise sıkıştırma teoremi (@thm:squeeze) gereğince her koordinat yakınsar. Tersine, Öklid normu en çok 1-normu kadardır (@eq:rn-norm-inequalities), dolayısıyla şu geçerlidir:
$$ \lVert \mathbf{x}_k - \mathbf{a} \rVert \le |x_{k,1} - a_1| + \dots + |x_{k,n} - a_n| . $$
Her koordinat yakınsıyorsa sağ taraf 0'a yakınsayan $n$ dizinin toplamıdır, dolayısıyla 0'a yakınsar ve sıkıştırma teoremi gereğince $\mathbf{x}_k \to \mathbf{a}$ olur.
:::

::: lean prop:coordinatewise-convergence
:::

::: example ex:top-sequence-limits ($\mathbb{R}^3$ içinde limitler)
$\mathbf{x}_k = \big( 1/k, \ k/(k + 1), \ 2^{-k} \big)$ dizisi $(0, 1, 0)$ noktasına yakınsar, çünkü üç koordinat sırasıyla 0, 1 ve 0'a yakınsar. $\mathbb{R}^2$ içindeki $\mathbf{y}_k = \big( 1/k, (-1)^k \big)$ dizisi ıraksar: ikinci koordinatının limiti yoktur. Noktaları, biri $(0, 1)$ yakınında, öbürü $(0, -1)$ yakınında olan iki yığın arasında sıçrar.
:::

@prop:coordinatewise-convergence sayesinde N1'deki limit kuralları (@thm:limit-algebra) buraya aktarılır. $\mathbf{x}_k \to \mathbf{a}$, $\mathbf{y}_k \to \mathbf{b}$ ve $\mathbb{R}$ içinde $c_k \to c$ ise $\mathbf{x}_k + \mathbf{y}_k \to \mathbf{a} + \mathbf{b}$, $c_k \mathbf{x}_k \to c\mathbf{a}$ ve $\mathbf{x}_k \cdot \mathbf{y}_k \to \mathbf{a} \cdot \mathbf{b}$ olur. Bu dizilerin her koordinatı, yakınsak sayı dizilerinin bir toplamı ya da çarpımıdır.

## Kapalı kümeler ve limitler

Kapalı kümeler için dizilerle bir test vardır ve uygulamada en çok kullanılan test budur.

::: proposition prop:top-closed-sequences (Kapalı kümeler limitlerini içerir)
$A \subseteq \mathbb{R}^n$ olsun.

1. Bir $\mathbf{a}$ noktası ancak ve ancak $A$'nın noktalarından oluşan bir dizinin limitiyse $\overline{A}$ kapanışındadır.
2. $A$ kümesi ancak ve ancak $A$'nın noktalarından oluşan her yakınsak dizinin limiti $A$ içindeyse kapalıdır.
:::

::: proof
1. $\mathbf{a} \in \overline{A}$ ise her $B(\mathbf{a}, 1/k)$ yuvarı $A$'nın bir $\mathbf{x}_k$ noktasını içerir ve $\lVert \mathbf{x}_k - \mathbf{a} \rVert < 1/k$ olduğundan $\mathbf{x}_k \to \mathbf{a}$ olur. Tersine, $\mathbf{x}_k \in A$ ve $\mathbf{x}_k \to \mathbf{a}$ ise her $B(\mathbf{a}, r)$ yuvarı büyük $k$ için $\mathbf{x}_k$ noktalarını içerir, dolayısıyla $A$ ile kesişir ve $\mathbf{a} \in \overline{A}$ olur.
2. Madde 1 gereğince $A$'nın noktalarından oluşan yakınsak dizilerin limitleri tam olarak $\overline{A}$'nın noktalarıdır. Bunların hepsi ancak ve ancak $\overline{A} \subseteq A$, yani $A = \overline{A}$ ise $A$ içindedir. @prop:top-interior-closure gereğince bu, $A$'nın kapalı olması demektir.
:::

::: lean prop:top-closed-sequences
:::

Örneğin $\{\mathbf{x} : \lVert \mathbf{x} \rVert = 1\}$ birim küresi kapalıdır. $\lVert \mathbf{x}_k \rVert = 1$ ve $\mathbf{x}_k \to \mathbf{a}$ ise ters üçgen eşitsizliği (@exr:rn-reverse-triangle) gereğince $\lVert \mathbf{x}_k \rVert \to \lVert \mathbf{a} \rVert$ olur, dolayısıyla $\lVert \mathbf{a} \rVert = 1$ bulunur. Aynı biçimde her $\{\mathbf{x} : \mathbf{a} \cdot \mathbf{x} = b\}$ kümesi kapalıdır, yani hiperdüzlemler kapalıdır. $\{(x, y) : 0 < x \le 1\}$ kümesi kapalı değildir: $(1/k, 0)$ noktaları bu kümededir, limitleri $(0, 0)$ ise kümede değildir.

## Cauchy dizileri

Her $\varepsilon > 0$ için, her $k, l \ge N$ için $\lVert \mathbf{x}_k - \mathbf{x}_l \rVert < \varepsilon$ olacak biçimde bir $N$ varsa $\mathbb{R}^n$ içindeki $(\mathbf{x}_k)$ dizisine bir [Cauchy dizisi]{.idx} denir. Tanım bir limitin adını anmaz ve yararı da buradadır: onu yalnızca dizinin terimleriyle test edebiliriz.

::: proposition prop:top-cauchy-complete (Cauchy dizileri yakınsar)
$\mathbb{R}^n$ içindeki her Cauchy dizisi yakınsar.
:::

::: proof
@eq:rn-coordinate-bound gereğince $|x_{k,i} - x_{l,i}| \le \lVert \mathbf{x}_k - \mathbf{x}_l \rVert$ olur, dolayısıyla her $(x_{k,i})_k$ koordinat dizisi sayılardan oluşan bir Cauchy dizisidir. N1'deki Cauchy ölçütü (@thm:cauchy-criterion) gereğince bu dizi bir $a_i$ sayısına yakınsar. @prop:coordinatewise-convergence gereğince $\mathbf{x}_k \to (a_1, \dots, a_n)$ olur.
:::

::: lean prop:top-cauchy-complete
:::

Bölüm 8 bu önermeyi, bir dönüşümün tersini limiti önceden bilmeden bir yaklaşımlar dizisinin limiti olarak bulmak için kullanır.

::: check chk:top-sequences
1. $\mathbf{x}_k = \big( (k + 1)/(2k), \ (1 - 1/k)^2 \big)$ dizisinin limitini bulun.
2. $\{(x, y) : x^2 + y^2 < 1\}$ kümesinin kapalı olmadığını dizilerle gösterin.
:::
