---
title: "Bir matris grubunun kutupsal ayrışımı"
source: content/G12-lie-groups/03-closed-subgroups/08-gsub-polar.md
source_hash: "c6540009"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A2 her tersinir matrisi, $U$ üniter ve $P$ pozitif tanımlı olmak üzere, yalnız bir biçimde $A = UP$ olarak yazar (@thm:spec-polar). Birçok matris grubu için iki çarpan da grupta kalır. O zaman grubun topolojisi kompakt bir grubun topolojisidir.

::: theorem thm:gsub-polar (Bir matris grubunun kutupsal ayrışımı) {lean="none: Mathlib has no polar decomposition of matrices"}
$S$, bir $n \times n$ matrisin elemanlarının gerçek ve sanal kısımlarının gerçek katsayılı polinomlarından oluşan bir küme olsun. $G = \{ A \in GL(n, \mathbb{C}) : p(A) = 0 \text{, şu polinomların her biri için: } p \in S \}$'nin bir grup olduğunu ve her $A \in G$ için $A^* \in G$ olduğunu varsayın. Şunları alalım:
$$ K = G \cap U(n) , \qquad \mathfrak{p} = \{ X \in \mathfrak{g} : X^* = X \} . $$ {#eq:gsub-kp}

1. $K \times \mathfrak{p} \to G$, $(k, X) \mapsto k \, e^X$ dönüşümü bir difeomorfizmadır.
2. $K$ kompakt bir alt gruptur ve $G$'nin ondan daha büyük hiçbir alt grubu kompakt değildir. $\mathfrak{k}$ Lie cebiri, $X^* = -X$ olan $X \in \mathfrak{g}$ elemanlarından oluşur ve $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$'dir.
:::

::: proof
$G$, $GL(n, \mathbb{C})$ içinde kapalıdır, dolayısıyla bir Lie grubudur. $\operatorname{Herm}(n)$, Hermitsel matrislerin gerçek vektör uzayı olsun.

*Adım 1: $G = GL(n, \mathbb{C})$.* Bir $X$ Hermitsel matrisi, $V$ üniter ve $a_i$ gerçek olmak üzere $V\operatorname{diag}(a_1, \dots, a_n)V^{-1}$'dir. Demek ki $e^X$ pozitif tanımlıdır ve her pozitif tanımlı $P$, yalnız bir $X$ Hermitsel matrisi için $e^X$'tir. $X \mapsto e^X$'in $X$'teki diferansiyeli $Y$'yi şuna götürür:
$$ \int_0^1 e^{uX} \, Y \, e^{(1-u)X} \, du , $$
bunu, $e^{(1-u)X}e^{u(X + sY)}$'nin türevini $u$ üzerinden integralleyip $s$'ye bölerek ve $s \to 0$ alarak görürüz. $V$'nin sütunlarının tabanında $Y_{ij}$ elemanını $\int_0^1 e^{ua_i + (1-u)a_j} \, du > 0$ ile çarpar. Demek ki birebirdir. Dolayısıyla $X \mapsto e^X$, $\operatorname{Herm}(n)$'den, $\operatorname{Herm}(n)$ içindeki pozitif tanımlı matrislerin açık kümesi üzerine bir difeomorfizmadır. $(U, X) \mapsto Ue^X$ dönüşümü, @thm:spec-polar gereğince birebir örten bir $U(n) \times \operatorname{Herm}(n) \to GL(n, \mathbb{C})$ dönüşümüdür. Tersi pürüzsüzdür: $A = Ue^X$'ten $A^*A = e^{2X}$ elde ederiz, dolayısıyla $X$, $A$'nın pürüzsüz bir fonksiyonudur ve $U = Ae^{-X}$'tir.

*Adım 2: $e^{2X} \in G$ ise bütün gerçek $s$ için $e^{sX} \in G$'dir.* $X$ Hermitsel olsun, $V$ ve $a_i$ de yukarıdaki gibi olsun. $p \in S$ için $e^{2sX} = V\operatorname{diag}(e^{2sa_i})V^{-1}$'in elemanları $e^{2sa_i}$'lerin doğrusal bileşimleridir, dolayısıyla şu geçerlidir:
$$ p(e^{2sX}) = \sum_j c_j e^{b_js} $$ {#eq:gsub-exp-poly}
Burada $b_1 > b_2 > \cdots$ birbirinden farklı gerçek sayılardır ve $c_j$'ler gerçektir. $e^{2X} \in G$ ise $s = 1, 2, 3, \dots$ için $e^{2sX} \in G$'dir ve toplam bu $s$ değerleri için $0$'dır. $e^{b_1s}$'ye bölün ve tam sayılar içinde $s \to \infty$ alın: $c_1 = 0$. Aynı biçimde bütün $c_j$'ler $0$'dır. Demek ki bütün gerçek $s$ için $p(e^{2sX}) = 0$'dır.

*Adım 3: $G$'ye kısıtlama.* $U$ üniter ve $X$ Hermitsel olmak üzere $A = Ue^X \in G$ olsun. O zaman $e^{2X} = A^*A \in G$'dir. Adım 2 gereğince her $s$ için $e^{sX} \in G$'dir. Demek ki $X \in \mathfrak{g}$, buradan $X \in \mathfrak{p}$ ve $U = Ae^{-X} \in K$ olur. Bu yüzden Adım 1'deki difeomorfizma, $K \times \mathfrak{p}$ kapalı altmanifoldunu $G$ kapalı altmanifoldu üzerine götürür. Bunlar arasında bir dönüşüm olarak iki yönde de pürüzsüzdür (@thm:sie-immersed-smooth). Bu, 1. maddedir.

*Adım 4: 2. madde.* $K$ kapalı ve sınırlıdır, dolayısıyla kompakttır. Lie cebiri $\mathfrak{g} \cap \mathfrak{u}(n)$'dir. $e^{tX^*} = (e^{tX})^*$ olduğundan $\mathfrak{g}$ uzayı $X \mapsto X^*$ altında kapalıdır. Demek ki $X = \frac12(X - X^*) + \frac12(X + X^*)$ eşitliği $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$ verir. $L \supseteq K$, $G$'nin kompakt bir alt grubu olsun ve $k \in K$, $X \in \mathfrak{p}$ olmak üzere $ke^X \in L$ olsun. O zaman $e^X \in L$ ve her $m$ tam sayısı için $e^{mX} \in L$ olur. $X$'in bir $a \ne 0$ özdeğeri olsaydı $e^{ma}$ özdeğerleri sınırsız olurdu. Demek ki $X = 0$ ve $L = K$'dir.
:::

$A = ke^X$ yazılışına **matris grubunun kutupsal ayrışımı** (polar decomposition of a matrix group) diyoruz. $K$ grubu maksimal bir kompakt alt gruptur. $\mathfrak{p}$ uzayı bir vektör uzayıdır, dolayısıyla $0$'a büzülebilir. @thm:fgrp-homotopy-invariance gereğince $G$ ve $K$ gruplarının bileşenleri ve temel grubu aynıdır.

**Varsayımlar.** $GL(n, \mathbb{C})$ için $S = \emptyset$ alın. $\det A \ne 0$ koşulu bir polinom denklemi değildir, ama teorem polinomları yalnızca tersinir matrislerde test eder. $GL(n, \mathbb{R})$ için $S$ kümesi elemanların sanal kısımlarını içerir. $A^{\mathsf{T}}I_{p,q}A = I_{p,q}$ ise tersleri almak $AI_{p,q}A^{\mathsf{T}} = I_{p,q}$ verir. Demek ki $O(p, q)$, $A \mapsto A^{\mathsf{T}}$ altında kapalıdır. $Sp(2n, \mathbb{R})$ için aynısı $J_n^{-1} = -J_n$ ile yürür.

::: example ex:gsub-polar-hypotheses (Sonucun geçersiz olduğu gruplar)
$\{ 2^mI : m \in \mathbb{Z} \}$ grubu kapalıdır ve $A \mapsto A^*$ altında değişmez. Polinom denklemleriyle verilmez. Burada $K = \{I\}$ ve $\mathfrak{p} = 0$'dır, dolayısıyla $K \times \mathfrak{p}$ tek bir noktadır ve sonuç geçersizdir.

$x \in \mathbb{R}$ olmak üzere $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$ matrislerinin grubu polinom denklemleriyle verilir, ama $A \mapsto A^*$ altında değişmez değildir. Yine $K = \{I\}$ ve $\mathfrak{p} = 0$'dır.
:::

| $G$ | $K$ | $\dim \mathfrak{p}$ |
| --- | --- | --- |
| $GL(n, \mathbb{C})$ | $U(n)$ | $n^2$ |
| $SL(n, \mathbb{C})$ | $SU(n)$ | $n^2 - 1$ |
| $GL(n, \mathbb{R})$ | $O(n)$ | $n(n + 1)/2$ |
| $SL(n, \mathbb{R})$ | $SO(n)$ | $n(n + 1)/2 - 1$ |
| $O(p, q)$ | $O(p) \times O(q)$ | $pq$ |

::: corollary cor:gsub-components (Bileşenler ve temel gruplar) {lean="none: the proof needs the polar decomposition of a matrix group, which Mathlib does not have"}
1. $p, q \ge 1$ olsun. O zaman $O(p, q)$'nun $4$ bileşeni, $SO(p, q)$'nun $2$ bileşeni vardır.
2. $SL(2, \mathbb{R})$, $S^1 \times \mathbb{R}^2$'ye difeomorftur ve $\pi_1(SL(2, \mathbb{R})) \cong \mathbb{Z}$'dir.
:::

::: proof
1\. $A \in O(p, q) \cap O(p + q)$ olsun. $A^{\mathsf{T}}I_{p,q}A = I_{p,q}$ ve $A^{\mathsf{T}} = A^{-1}$ eşitliklerinden $I_{p,q}A = AI_{p,q}$ elde ederiz. Demek ki $B \in O(p)$ ve $C \in O(q)$ olmak üzere $A = \operatorname{diag}(B, C)$'dir ve böyle her matris $K$ içindedir. $O(p)$ ve $O(q)$'nun ikişer bileşeni vardır, bunları determinant belirler. Demek ki $O(p) \times O(q)$'nun dört bileşeni, $\det B\det C = 1$ olan alt grubun ise iki bileşeni vardır.

2\. $K = SO(2)$ bir çemberdir ve $\mathfrak{p}$, izi $0$ olan simetrik $2 \times 2$ matrislerin uzayıdır; bunun boyutu $2$'dir (@fig:gsub-polar).
:::

::: figure fig:gsub-polar {fig=g12-gsub-polar width=1.0}
Çember çarpı disk olarak $SL(2, \mathbb{R})$. (a) $R(\theta)e^X$ matrisi, açısı $\theta$ olan ve $X \in \mathfrak{p}$'si diskin içinde çizilen noktadır. $\mathfrak{p}$ düzlemi açık bir diske küçültülmüştür, dolayısıyla sınır grupta değildir. Ortadaki çember $K = SO(2)$'dir. (b) Bir disk: $X = \begin{pmatrix} x & y \\ y & -x \end{pmatrix}$'in $x, y$ koordinatlarıyla $\mathfrak{p}$ ve $\operatorname{tr} e^X = 2\cosh\sqrt{x^2 + y^2} = 3$, $6$ ve $12$ eğrileri.
:::

::: example ex:gsub-lorentz (Lorentz grubu)
$SO(1, 3)$'ün $2$ bileşeni vardır. Maksimal kompakt alt grubu $S(O(1) \times O(3))$'tür, yani $B \in O(3)$ ve $\varepsilon = \det B = \pm 1$ olmak üzere $\operatorname{diag}(\varepsilon, B)$ matrislerinin grubudur. Demek ki $B \mapsto \operatorname{diag}(\det B, B)$, $O(3)$'ten onun üzerine bir izomorfizmadır. $B = -I$ için eleman, zamanı ve uzayı tersine çeviren $-I$'dır. $SO(1, 3)$'ün birim bileşeninin temel grubu $SO(3)$'ünkidir, yani $\mathbb{Z}/2$'dir. $\mathfrak{p}$ uzayının boyutu $3$'tür. Bu uzay, her yön için bir tane olmak üzere, boost dönüşümlerinin üreteçlerinden oluşur.
:::

::: check chk:gsub-polar
1. $\begin{pmatrix} 0 & 2 \\ 2 & 0 \end{pmatrix}$'nin $GL(2, \mathbb{R})$ içindeki kutupsal ayrışımını bulun.
2. $SL(n, \mathbb{C})$'nin basit bağlantılı olduğunu gösterin.
3. Hangi kompakt grubun temel grubu $U(1, 1)$'inkiyle aynıdır? $\pi_1(U(1, 1))$'i bulun.
:::
