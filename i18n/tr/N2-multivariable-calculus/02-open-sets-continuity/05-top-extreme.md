---
title: Uç değerler ve düzgün süreklilik
source: content/N2-multivariable-calculus/02-open-sets-continuity/05-top-extreme.md
source_hash: "2daabe43"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'in uç değer teoremi (@thm:extreme-value), kapalı ve sınırlı bir aralıkta sürekli olan bir fonksiyonun bir en büyük ve bir en küçük değeri olduğunu söyler. $\mathbb{R}^n$ içinde kapalı ve sınırlı aralığın yerini kompakt küme alır ve ispat dizilerle aynı biçimde ilerler.

::: theorem thm:extreme-value-rn ($\mathbb{R}^n$ içinde uç değer teoremi)
$K \subseteq \mathbb{R}^n$ kompakt ve boş olmayan bir küme olsun ve $f \colon K \to \mathbb{R}$ sürekli olsun. O zaman her $\mathbf{x} \in K$ için $f(\mathbf{p}) \le f(\mathbf{x}) \le f(\mathbf{q})$ olacak biçimde $\mathbf{p}, \mathbf{q} \in K$ noktaları vardır.
:::

::: proof
Önce, $f$ fonksiyonu $K$ üzerinde üstten sınırlıdır. Değilse $f(\mathbf{x}_k) > k$ olacak biçimde $\mathbf{x}_k \in K$ noktaları vardır. $K$ kompakt olduğu için bir $\mathbf{x}_{k_j}$ alt dizisi bir $\mathbf{x} \in K$ noktasına yakınsar. Süreklilikten $f(\mathbf{x}_{k_j}) \to f(\mathbf{x})$ olur, oysa $f(\mathbf{x}_{k_j}) > k_j \to \infty$; bu bir çelişkidir.

$M = \sup_{K} f$ olsun. Her $k$ için $f(\mathbf{x}_k) > M - 1/k$ olacak biçimde bir $\mathbf{x}_k \in K$ vardır. Bir alt dizi bir $\mathbf{q} \in K$ noktasına yakınsar ve o zaman $f(\mathbf{q}) = \lim f(\mathbf{x}_{k_j}) \ge M$ olur. Yani $f(\mathbf{q}) = M$ bulunur. $\mathbf{p}$ noktasını bulmak için bunu $-f$ fonksiyonuna uygulayın.
:::

::: lean thm:extreme-value-rn
:::

::: example ex:top-extreme-sphere (Birim küre üzerinde uç değerler)
$S = \{\mathbf{x} \in \mathbb{R}^n : \lVert \mathbf{x} \rVert = 1\}$ birim küresi olsun. Bu küme @prop:top-preimages gereğince kapalıdır ve sınırlıdır, bu yüzden @thm:heine-borel gereğince kompakttır. Her sürekli $f \colon S \to \mathbb{R}$ fonksiyonunun $S$ üzerinde bir en büyük ve bir en küçük değeri vardır. $\overline{B}(\mathbf{0}, 1)$ kapalı birim yuvarı da kompakttır. Bu yüzden $m \times n$ boyutlu bir $A$ matrisi için $\mathbf{x} \mapsto \lVert A\mathbf{x} \rVert$ fonksiyonunun bu yuvar üzerinde bir en büyük değeri vardır. Bu değer, Bölüm 1'deki $\lVert A \rVert$ operatör normudur ve teorem, bu normun tanımındaki supremuma ulaşıldığını gösterir.

Bölüm 1'deki @exr:rn-norms-compact alıştırması küreyi aynı biçimde kullanır: bir $\nu$ normu süreklidir, dolayısıyla $S$ üzerinde bir en küçük değeri vardır ve bu değer pozitiftir. Bu, $\mathbb{R}^n$ üzerindeki bütün normların denk olduğunun (@thm:norms-equivalent) ikinci bir ispatını verir.
:::

@thm:extreme-value-rn teoremindeki iki koşulun ikisi de gereklidir. @fig:top-compact-not içindeki resim, bunlardan biri olmadığında neyin bozulduğunu gösterir.

::: figure fig:top-compact-not {fig=n2-compact-not width=0.9}
En büyük değeri olmayan iki sürekli fonksiyon. (a) Sınırlı olmayan $\{(x, y) : x \ge 0, \ 0 \le y \le 1\}$ kapalı şeridi üzerinde $x / (1 + x)$ fonksiyonu, işaretli noktalarda $1/2, 2/3, 3/4, 4/5$ değerlerini alır. Değerleri sağa doğru uzaklaştıkça 1'e yaklaşır ama hiçbir zaman 1'e ulaşmaz. (b) Kapalı olmayan açık birim disk üzerinde $f(x, y) = x$ fonksiyonu sınırın $(1, 0)$ noktası yakınında 1'e yakın değerler alır, ama bu nokta diskte değildir.
:::

## Düzgün süreklilik

N1'deki düzgün süreklilik tanımı (@def:uniformly-continuous) normlarla aktarılır. Her $\varepsilon > 0$ için, $\lVert \mathbf{x} - \mathbf{y} \rVert < \delta$ koşulunu sağlayan her $\mathbf{x}, \mathbf{y} \in D$ için $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert < \varepsilon$ olacak biçimde, bütün noktalar için ortak bir $\delta > 0$ varsa $\mathbf{f} \colon D \to \mathbb{R}^m$ fonksiyonu $D$ üzerinde düzgün süreklidir. Süreklilikten farkı şudur: $\delta$, $\varepsilon$'a bağlıdır ama noktaya bağlı değildir. Doğrusal dönüşümler düzgün süreklidir, çünkü $\lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} - \mathbf{y} \rVert$ olur.

::: theorem thm:uniform-continuity-rn ($\mathbb{R}^n$ içinde Heine-Cantor teoremi)
Kompakt bir $K \subseteq \mathbb{R}^n$ kümesi üzerinde sürekli olan bir $\mathbf{f} \colon K \to \mathbb{R}^m$ fonksiyonu $K$ üzerinde düzgün süreklidir.
:::

::: proof
Düzgün sürekli olmadığını varsayalım. O zaman öyle bir $\varepsilon > 0$ vardır ki her $k$ için $\lVert \mathbf{x}_k - \mathbf{y}_k \rVert < 1/k$ ve $\lVert \mathbf{f}(\mathbf{x}_k) - \mathbf{f}(\mathbf{y}_k) \rVert \ge \varepsilon$ olan $\mathbf{x}_k, \mathbf{y}_k \in K$ noktaları vardır. Bir $\mathbf{x}_{k_j}$ alt dizisi bir $\mathbf{a} \in K$ noktasına yakınsar. O zaman $\mathbf{y}_{k_j} \to \mathbf{a}$ da olur, çünkü $\lVert \mathbf{y}_{k_j} - \mathbf{a} \rVert \le 1/k_j + \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert$. $\mathbf{a}$ noktasındaki süreklilikten, hem $\mathbf{f}(\mathbf{x}_{k_j})$ hem de $\mathbf{f}(\mathbf{y}_{k_j})$ dizisi $\mathbf{f}(\mathbf{a})$'ya yakınsar, dolayısıyla aralarındaki uzaklık 0'a yakınsar. Bu, $\ge \varepsilon$ sınırıyla çelişir.
:::

::: lean thm:uniform-continuity-rn
:::

Bu, N1'de @thm:heine-cantor için verilen ispatın aynısıdır. Teorem, Bölüm 10'da kapalı bir kutu üzerinde sürekli olan fonksiyonların integrallenebilir olduğunu ispatlamak için kullanılır.

::: example ex:top-xy-not-uniform (Düzgün sürekli olmayan bir sürekli fonksiyon)
$\mathbb{R}^2$ üzerinde $f(x, y) = xy$ olsun. Bir polinom olduğu için süreklidir. $\mathbf{x}_k = (k, 0)$ ve $\mathbf{y}_k = (k, 1/k)$ alın. O zaman $\lVert \mathbf{x}_k - \mathbf{y}_k \rVert = 1/k \to 0$ olur, ama her $k$ için $f(\mathbf{y}_k) - f(\mathbf{x}_k) = 1$ bulunur. Yani $\varepsilon = 1$ için hiçbir $\delta$ işe yaramaz ve $f$, $\mathbb{R}^2$ üzerinde düzgün sürekli değildir. Her $\overline{B}(\mathbf{0}, R)$ kapalı yuvarı üzerinde ise @thm:uniform-continuity-rn gereğince düzgün süreklidir.
:::

::: check chk:top-extreme
1. $f(x, y) = x^2 + y^2$ fonksiyonunun $[0, 1]^2$ kapalı karesi üzerinde bir en büyük değeri var mıdır? $(0, 1)^2$ açık karesi üzerinde var mıdır?
2. $f(x, y) = \sin(x + y)$ fonksiyonu $\mathbb{R}^2$ üzerinde düzgün sürekli midir? $|\sin s - \sin t| \le |s - t|$ eşitsizliğini kullanın.
:::
