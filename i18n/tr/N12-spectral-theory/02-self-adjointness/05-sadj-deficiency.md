---
title: "Eksiklik indeksleri"
source: content/N12-spectral-theory/02-self-adjointness/05-sadj-deficiency.md
source_hash: "9eef0628"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Temel ölçüt, kapalı simetrik bir operatörün, $A^* \mp i$'nin iki çekirdeği $0$ olduğunda öz-eşlenik olduğunu söyler. $0$ olmadıklarında büyüklükleri, $A$'nın öz-eşlenik olmaktan ne kadar uzak olduğunu ölçer.

::: definition def:sadj-deficiency-indices (Eksiklik indeksleri)
$A$ simetrik olsun. $A$'nın **eksiklik alt uzayları** şunlardır:
$$ K_+ = \ker(A^* - i) = \operatorname{ran}(A + i)^\perp , \qquad K_- = \ker(A^* + i) = \operatorname{ran}(A - i)^\perp , $$ {#eq:sadj-deficiency}
$A$'nın **eksiklik indeksleri** (deficiency indices) ise bunların boyutlarının $(n_+, n_-)$ çiftidir; burada $n_\pm = \dim K_\pm \in \{0, 1, 2, \dots, \infty\}$'dur.
:::

$K_\pm$'nin iki betimlemesi @prop:sadj-sum-product ve @prop:sadj-kernel-range gereğince aynıdır. $(\bar A)^* = A^*$ olduğundan $A$ ve $\bar A$ operatörlerinin indeksleri aynıdır. @thm:sadj-basic-criterion ve @cor:sadj-essential-criterion gereğince $A$, ancak ve ancak $n_+ = n_- = 0$ ise esasen öz-eşleniktir.

::: example ex:sadj-momentum-indices (Üç aralık üzerinde momentum)
$I$, $(0, 1)$, $(0, \infty)$ ya da $\mathbb{R}$ olsun ve $C_c^\infty(I)$ üzerinde $A_c = -i \frac{d}{dx}$ olsun. @ex:sadj-momentum-adjoint örneğindeki akıl yürütme, $I$ içindeki her sınırlı aralığa uygulanınca, $A_c^*$'ın, $I$ içindeki her sınırlı kapalı aralıkta mutlak sürekli olan ve $v' \in L^2(I)$ olan $v \in L^2(I)$ fonksiyonları üzerindeki $-i \frac{d}{dx}$ olduğunu gösterir. $A_c^* u = i u$ denklemi, çözümleri $c e^{-x}$ olan $u' = -u$'dur; $A_c^* u = -i u$'nun çözümleri ise $c e^{x}$'tir.

1. $(0, 1)$ üzerinde ikisi de karesi integrallenebilirdir ve indeksler $(1, 1)$'dir.
2. $(0, \infty)$ üzerinde yalnızca $e^{-x}$ karesi integrallenebilirdir (@fig:sadj-deficiency) ve indeksler $(1, 0)$'dır.
3. $\mathbb{R}$ üzerinde hiçbiri karesi integrallenebilir değildir ve indeksler $(0, 0)$'dır. Demek ki $C_c^\infty(\mathbb{R})$ üzerindeki $-i \frac{d}{dx}$ esasen öz-eşleniktir ve kapanışı, @sec:sadj-examples kısmındaki $P$ operatörüdür.

$(-\infty, 0)$ üzerinde indeksler $(0, 1)$'dir (@exr:sadj-half-line-indices).
:::

::: figure fig:sadj-deficiency {fig=n12-sadj-deficiency width=0.85}
$-i u' = \pm i u$'nun $[0, \infty)$ üzerindeki $e^{-x}$ ve $e^{x}$ çözümleri. $e^{-2x}$'in altındaki boyalı alan $\int_0^\infty e^{-2x} \, dx = \frac{1}{2}$'dir, dolayısıyla $e^{-x}$, $L^2(0, \infty)$'dadır; $e^{x}$ değildir. Yarı doğru üzerindeki momentumun eksiklik indeksleri $(1, 0)$'dır.
:::

## Von Neumann formülü

Kapalı simetrik bir $A$ için $A^*$'ın tanım kümesi, $D(A)$ artı iki eksiklik alt uzayıdır. $D(A^*)$'a $\langle x, y \rangle_* = \langle x, y \rangle + \langle A^* x, A^* y \rangle$ grafik iç çarpımını verin. $A^*$ kapalı olduğundan $D(A^*)$ bu iç çarpımla bir Hilbert uzayıdır. $D(A)$ üzerinde bu, $A$'nın grafik iç çarpımıdır, dolayısıyla $D(A)$ kapalı bir alt uzaydır; $K_\pm$ de, üzerlerinde $\langle u, w \rangle_* = 2 \langle u, w \rangle$ olan kapalı alt uzaylardır.

::: theorem thm:sadj-von-neumann-formula (Von Neumann formülü)
$A$ kapalı ve simetrik olsun. O zaman $D(A)$, $K_+$ ve $K_-$, $\langle \cdot, \cdot \rangle_*$'a göre ortogonaldir ve şu geçerlidir:
$$ D(A^*) = D(A) \oplus K_+ \oplus K_- , \qquad A^*(x + u_+ + u_-) = A x + i u_+ - i u_- . $$ {#eq:sadj-von-neumann-formula}
Özel olarak $\dim D(A^*) / D(A) = n_+ + n_-$'dir.
:::

::: proof
$x \in D(A)$ ve $u \in K_+$ olsun. $\langle A x, u \rangle = \langle x, A^* u \rangle = i \langle x, u \rangle$ olduğundan $\langle x, u \rangle_* = \langle x, u \rangle + \langle A x, i u \rangle = \langle x, u \rangle + i \cdot i \langle x, u \rangle = 0$'dır. Aynı biçimde $D(A) \perp K_-$'dir. $u \in K_+$ ve $w \in K_-$ için $\langle u, w \rangle_* = \langle u, w \rangle + \langle i u, -i w \rangle = \langle u, w \rangle - \langle u, w \rangle = 0$'dır.

Üç alt uzay kapalı ve ortogonaldir, dolayısıyla toplamları kapalıdır. Geriye, üçüne de ortogonal olan bir $y \in D(A^*)$'ın $0$ olduğunu göstermek kalıyor. $D(A)$'ya ortogonallik, bütün $x \in D(A)$ için $\langle A^* y, A x \rangle = - \langle y, x \rangle$ olduğunu söyler. @eq:sadj-adjoint gereğince $A^* y \in D(A^*)$ ve $A^* A^* y = -y$'dir. Buradan $(A^* - i)(A^* + i) y = A^* A^* y + y = 0$, dolayısıyla $(A^* + i) y \in K_+$ çıkar. $u \in K_+$ için ortogonallik $0 = \langle u, y \rangle + \langle i u, A^* y \rangle = \langle u, y \rangle - i \langle u, A^* y \rangle = -i \langle u, (A^* + i) y \rangle$ verir. Demek ki $(A^* + i) y$ hem $K_+$'dadır hem de $K_+$'ya ortogonaldir ve $(A^* + i) y = 0$'dır. Böylece $y \in K_-$'dir ve $y \perp K_-$, $y = 0$ verir. $A^*$ için formül $A^* u_\pm = \pm i u_\pm$'den çıkar.
:::

$(0, 1)$ üzerindeki momentum için formül $H^1(0, 1) = H^1_0(0, 1) \oplus \mathbb{C} e^{-x} \oplus \mathbb{C} e^{x}$ olduğunu söyler. Fazladan iki boyut, $u(0)$ ve $u(1)$ sınır değerleridir: $e^{-x}$ ve $e^{x}$'in $0$ ve $1$'deki değerlerinin matrisinin determinantı $e - e^{-1} \ne 0$'dır.

## Cayley dönüşümü

N5'in $t \mapsto \frac{t - i}{t + i}$ [[cayley-transform|Cayley dönüşümü]] üst yarı düzlemi birim disk üzerine, gerçek doğruyu ise $1$ noktası çıkarılmış birim çember üzerine götürür (@fig:sadj-cayley). Tersi $w \mapsto i \frac{1 + w}{1 - w}$'dur. Von Neumann onu operatörlere uyguladı ve böylece simetrik operatörlerin incelenmesini izometrilerin incelenmesine dönüştürdü.

::: definition def:sadj-cayley (Cayley dönüşümü)
$A$ simetrik olsun. $A$ gibi bir **simetrik operatörün Cayley dönüşümü** (Cayley transform of a symmetric operator) şu operatördür:
$$ V = (A - i)(A + i)^{-1} , \qquad D(V) = \operatorname{ran}(A + i) . $$
:::

Burada $(A + i)^{-1}$ vardır, çünkü @eq:sadj-norm-identity gereğince $A + i$ birebirdir.

::: proposition prop:sadj-cayley (Cayley dönüşümü bir izometridir)
$A$ simetrik ve Cayley dönüşümü $V$ olsun.

1. $V$, $\operatorname{ran}(A + i)$'den $\operatorname{ran}(A - i)$ üzerine bir izometridir.
2. $1 - V$ birebirdir, görüntüsü $D(A)$'dır ve $A = i (1 + V)(1 - V)^{-1}$'dir.
3. $A$ kapalıysa $A$, ancak ve ancak $V$, $\mathcal{H}$ üzerinde üniterse öz-eşleniktir.
:::

::: proof
$x \in D(A)$ olmak üzere $y = (A + i) x$ olsun. O zaman $V y = (A - i) x$'tir ve @eq:sadj-norm-identity gereğince $\lVert V y \rVert = \lVert y \rVert$'dir. $x$, $D(A)$'yı dolaşırken $V y$, $\operatorname{ran}(A - i)$'yi dolaşır. Bu, 1. maddedir.

Çıkarma ve toplama ile $(1 - V) y = 2 i x$ ve $(1 + V) y = 2 A x$ elde edilir. $(1 - V) y = 0$ ise $x = 0$ ve $y = 0$'dır, dolayısıyla $1 - V$ birebirdir ve görüntüsü $D(A)$'dır. $y = 2 i (1 - V)^{-1} x$'ten $A x = \frac{1}{2} (1 + V) y = i (1 + V)(1 - V)^{-1} x$ elde ederiz. Bu, 2. maddedir.

Bir izometri, tanım kümesi ve görüntüsü $\mathcal{H}$ olduğunda $\mathcal{H}$ üzerinde üniterdir. Madde 1 gereğince bu, $\operatorname{ran}(A + i) = \operatorname{ran}(A - i) = \mathcal{H}$ demektir ve bu, @thm:sadj-basic-criterion teoremindeki koşuldur.
:::

Demek ki eksiklik alt uzayları, $V$'nin tanım kümesinin ve görüntüsünün ortogonal tümleyenleridir: $K_+ = D(V)^\perp$ ve $K_- = (\operatorname{ran} V)^\perp$. $V$ izometrisi üniter olmaktan $n_+$ ve $n_-$ boyutları kadar uzaktır.

::: example ex:sadj-cayley-momentum (Momentumun Cayley dönüşümü)
$\theta = 0$ olan $A_\theta$ için $e^{2\pi i k x}$ özvektörü $V e^{2\pi i k x} = \frac{2\pi k - i}{2\pi k + i} e^{2\pi i k x}$ eşitliğini sağlar. Üniter $V$'nin $k = 0$ için $-1$ özdeğeri vardır ve özdeğerleri $|k| \to \infty$ iken $1$'de yığılır (@fig:sadj-cayley). $1$ noktasının kendisi, @prop:sadj-cayley önermesinin 2. maddesinin gerektirdiği gibi, bir özdeğer değildir. Minimal $\bar A_c$ operatörü için $V$, koboyutu $1$ olan iki alt uzay arasında, $\{e^{-x}\}^\perp$'den $\{e^{x}\}^\perp$ üzerine bir izometridir.
:::

::: figure fig:sadj-cayley {fig=n12-sadj-cayley width=0.85}
Gerçek doğrudan birim çembere $t \mapsto \frac{t - i}{t + i}$ Cayley dönüşümü. Periyodik momentumun $k = -3, \dots, 3$ için $2\pi k$ özdeğerleri çemberin $\frac{2\pi k - i}{2\pi k + i}$ noktalarına gider; $0$, $-1$'e gider ve büyük $|t|$'ler $1$'in yakınına gider.
:::

::: check chk:sadj-deficiency
1. Öz-eşlenik bir operatörün ve $C_c^\infty(\mathbb{R}^n)$ üzerindeki $-\Delta$'nın eksiklik indeksleri nedir?
2. $(0, 1)$ üzerindeki $\bar A_c$ için von Neumann formülünde $1 = x + u_+ + u_-$ olan $u_+$, $u_-$ ve $x \in H^1_0(0, 1)$'i bulun.
:::
