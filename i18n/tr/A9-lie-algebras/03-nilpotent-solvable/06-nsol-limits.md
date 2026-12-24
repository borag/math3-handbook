---
title: "Teoremlerin durduğu yer"
source: content/A9-lie-algebras/03-nilpotent-solvable/06-nsol-limits.md
source_hash: "8b67ea29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, $\mathbb{C}$'nin @sec:nsol-lie kısmında kullanılan iki özelliğinden hiçbirinin atılamayacağını ve Engel teoreminin bir taban hakkında değil, her eleman hakkında bir koşul istediğini gösterir.

$k$'nin karakteristiği $p > 0$ olsun. $V = k^p$'nin tabanını $e_0, e_1, \dots, e_{p-1}$ olarak numaralayın ve indisleri $p$ modülünde okuyun. $x$ devirli kaydırma, $y$ de köşegen dönüşüm olsun:

$$
x e_i = e_{i+1}, \qquad y e_i = i\, e_i \qquad (i = 0, 1, \dots, p - 1).
$$

$p = 3$ için, sütunlar $e_0, e_1, e_2$'nin görüntülerini vermek üzere, matrisler şöyledir:

$$
x = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \qquad y = \begin{pmatrix} 0 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{pmatrix}, \qquad yx - xy = \begin{pmatrix} 0 & 0 & -2 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}.
$$

$\mathbb{Q}$ üzerinde köşedeki eleman $-2$'dir. $3$ modülünde bu $1$'dir ve o zaman $[y, x] = x$ olur (@fig:nsol-char-p).

::: figure fig:nsol-char-p {fig=a9-nsol-char-p width=0.9}
$p = 3$ için, bir çember üzerine yerleştirilmiş $e_0, e_1, e_2$ tabanında $x$ ve $y$ dönüşümleri. $x$'in okları çemberi bir kez dolanır, $y$ ise $e_i$'yi $i$ ile çarpar. $[y, x]$ parantezi, $i = 0, 1$ için $e_i$'yi $(i + 1 - i)e_{i+1}$'e, $e_2$'yi ise $3$ modülünde $-2 = 1$ olduğundan $(0 - 2)e_0 = e_0$'a gönderir. Demek ki $[y, x] = x$'tir.
:::

::: proposition prop:nsol-char-p (Ortak özvektörü olmayan çözülebilir bir cebir) {lean="none: an explicit example in characteristic p; Mathlib has no such example"}
$k$ karakteristiği $p > 0$ olan bir cisim, $x$ ve $y$ de $V = k^p$ üzerindeki yukarıdaki dönüşümler olsun. O zaman $[y, x] = x$'tir, dolayısıyla $x$ ve $y$'nin gerdiği $L$, $\mathfrak{gl}(V)$'nin $2$ boyutlu çözülebilir bir alt cebiridir. Ama $x$ ve $y$'nin ortak özvektörü yoktur.
:::

::: proof
$i = 0, \dots, p - 2$ için $[y, x] e_i = y e_{i+1} - x(i e_i) = (i + 1) e_{i+1} - i e_{i+1} = e_{i+1}$ olur. $i = p - 1$ için, $k$'de $p = 0$ olduğundan, $[y, x] e_{p-1} = y e_0 - (p - 1) e_0 = (1 - p) e_0 = e_0$ olur. Demek ki her $i$ için $[y, x] e_i = x e_i$, yani $[y, x] = x$ olur. O zaman $[L, L] = kx$ ve $[kx, kx] = 0$'dır, dolayısıyla $L$ çözülebilirdir. $y$ köşegen olduğundan ve $x$ olmadığından $x$ ve $y$ dönüşümleri bağımsızdır.

$y$'nin $0, 1, \dots, p - 1$ özdeğerleri $k$'nin birbirinden farklı elemanlarıdır. Demek ki $y$'nin her özvektörü, $e_i$'lerden birinin sıfırdan farklı bir katıdır. Ama $p \ge 2$ olduğundan $x e_i = e_{i+1}$, $e_i$'nin bir katı değildir. Demek ki $y$'nin hiçbir özvektörü $x$'in bir özvektörü değildir.
:::

@thm:nsol-lie teoreminin ispatı lemmada bozulur. Burada $K = [L, L] = kx$'tir. $x^p = 1$ olduğundan $x$'in karakteristik polinomu $t^p - 1 = (t - 1)^p$'dir ve özvektörleri $u = e_0 + e_1 + \dots + e_{p-1}$'in katlarıdır. Demek ki $W = ku$'dur. Ama $yu = e_1 + 2e_2 + \dots + (p - 1)e_{p-1}$, $W$'nin içinde değildir. @lem:nsol-invariance lemmasının ispatında, $w = u$ ve $x$'in rolünde $y$ ile, $u, yu, \dots, y^{p-1}u$ vektörleri $V$'yi gerer. Demek ki $m = p$'dir ve $k$'de $m\lambda([x, y]) = p \cdot (-1) = 0$ hiçbir bilgi vermez.

`CommonEigenvectorsMod` Go fonksiyonu $p = 2, 3, 5, 7$ için $\mathbb{F}_p^p$'nin bütün doğrularını dener. $y$'nin $p$ tane özdoğrusunu, $x$'in yalnız bir özdoğrusunu bulur, ortak olan hiçbir özdoğru bulmaz.

$\mathbb{R}$ üzerinde özdeğerler var olmayabilir. $J$ çeyrek dönüşünün gerçek katları

$$
L = \mathbb{R} J, \qquad J = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix},
$$

$\mathfrak{gl}_2(\mathbb{R})$'nin değişmeli, dolayısıyla çözülebilir bir alt cebirini oluşturur. $J$'nin karakteristik polinomu, gerçek kökü olmayan $t^2 + 1$'dir, dolayısıyla $L$'nin $\mathbb{R}^2$'de ortak özvektörü yoktur. $\mathbb{C}$ üzerinde $J$'nin $(1, -i)$ ve $(1, i)$ özvektörleri vardır.

::: example ex:nsol-sl2-nilpotent-basis (Nilpotent matrislerden oluşan bir taban)
$k$'nin karakteristiği $2$'den farklı olsun. $\mathfrak{sl}_2$'de şunları alın:

$$
e = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \qquad f = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}, \qquad h + e - f = \begin{pmatrix} 1 & 1 \\ -1 & -1 \end{pmatrix}.
$$

Her birinin karesi $0$'dır: üçüncüsü için çarpımın elemanları $1 - 1$, $1 - 1$, $-1 + 1$ ve $-1 + 1$'dir. $h = (h + e - f) - e + f$ olduğundan üçü bağımsızdır, dolayısıyla $\mathfrak{sl}_2$'nin bir tabanını oluştururlar. @lem:nsol-ad-of-nilpotent gereğince her biri ad-nilpotent bir elemandır. Yine de @ex:nsol-solvable-examples gereğince $\mathfrak{sl}_2$ nilpotent değildir, çözülebilir bile değildir. $h$ elemanı ad-nilpotent değildir: $\operatorname{ad} h$'nin özdeğerleri $2$, $0$ ve $-2$, özvektörleri de $e$, $h$ ve $f$'dir.
:::

::: check chk:nsol-limits
1. $p = 2$ için $x$ ve $y$'yi yazın ve $\mathbb{F}_2$ üzerinde $[y, x] = x$ olduğunu kontrol edin.
2. $\mathbb{R}J$ cebirine birim matrisi eklersek cebirin $\mathbb{R}^2$'de bir ortak özvektörü olur mu?
3. $e + f$ nilpotent bir matris midir? $\mathfrak{sl}_2(\mathbb{C})$'nin ad-nilpotent bir elemanı mıdır?
:::
