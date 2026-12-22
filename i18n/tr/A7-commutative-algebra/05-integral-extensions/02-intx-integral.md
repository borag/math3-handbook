---
title: "Tam elemanlar"
source: content/A7-commutative-algebra/05-integral-extensions/02-intx-integral.md
source_hash: "0983c671"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım boyunca $A \subseteq B$ bir alt halkadır, dolayısıyla $B$ bir $A$-cebiridir. Aşağıdaki her şey, $A$ yerine $\varphi(A)$ ile, bir $\varphi : A \to B$ halka homomorfizması için de geçerlidir.

::: definition def:intx-integral (Tam eleman)
Bir $b \in B$ elemanına, monik bir $f \in A[x]$ polinomu için $f(b) = 0$ olduğunda, yani bir $n \ge 1$ ve bazı $a_1, \dots, a_n \in A$ için
$$ b^n + a_1 b^{n-1} + \dots + a_{n-1} b + a_n = 0 $$ {#eq:intx-integral-equation}
olduğunda $A$ üzerinde bir **tam eleman** (integral element) denir. $b$'nin $A$ üzerinde tam olduğunu da söyleriz ve @eq:intx-integral-equation eşitliğine bir tam bağımlılık denklemi deriz.
:::

::: lean def:intx-integral
:::

::: definition def:intx-integral-extension (Tam genişleme)
$B$'nin her elemanı $A$ üzerinde tam olduğunda $B$ halkası $A$ üzerinde tamdır. O zaman $A \subseteq B$'ye bir **tam genişleme** (integral extension) denir. Bir $\varphi : A \to B$ halka homomorfizması, $B$, $\varphi(A)$ üzerinde tam olduğunda tamdır.
:::

::: lean def:intx-integral-extension
:::

::: definition def:intx-finite-algebra (Sonlu cebir)
Bir $B$ $A$-cebirine, $B$ bir $A$-modülü olarak sonlu üreteçli olduğunda $A$ üzerinde bir **sonlu cebir** (finite algebra) denir.
:::

::: lean def:intx-finite-algebra
:::

Sonlu üreteçli bir $A$-modülüne sonlu $A$-modülü de deriz.

Bazı kitaplar, halka olarak sonlu üreteçli olan sonlu tipli bir cebirden farkı vurgulamak için sonlu yerine modül olarak sonlu der. $k[x]$ halkası $k$ üzerinde $x$ tarafından üretilen sonlu tipli bir cebirdir, ama $k$ üzerinde sonlu bir cebir değildir.

Her $a \in A$ tamdır, $x - a$'nın bir köküdür. $i$, $x^2 + 1$'in bir kökü olduğundan $\mathbb{Z}[i]$ halkası $\mathbb{Z}$ üzerinde tamdır ve tabanı $1, i$ olan sonlu bir cebirdir. $k[x, y]/(y^2 - x)$ halkası, $k[x]$ üzerinde tabanı $1, y$ olan sonlu bir cebirdir ve $y$, $T^2 - x$'in bir köküdür. Bir $K$ cismi üzerinde, bir genişleme cisminin bir elemanı ancak ve ancak cebirsel ise tamdır, çünkü sıfırdan farklı bir polinomu baş katsayısına bölebiliriz. Demek ki cisimlerin bir tam genişlemesi cebirsel bir genişlemedir.

$k[x, 1/x]$'in $1/x$ elemanı $k[x]$ üzerinde tam değildir. $b = 1/x$ için bir @eq:intx-integral-equation denklemi, $x^{n-1}$ ile çarpıldığında, şunu verirdi:
$$ \frac1x = -(a_1 + a_2 x + \dots + a_n x^{n-1}) \in k[x] , $$
bu ise yanlıştır. Geometrik olarak $xy = 1$ hiperbolü, @fig:lclz-hyperbola içindeki gibi, $0$ üzerinde bir noktası eksik olarak doğrunun üzerinde bulunur. @sec:intx-going-up, bir tam genişleme üzerinde hiçbir noktanın eksik olmadığını gösterir.

## Determinant hilesi

$b$ için monik bir denklem bir matristen gelir. Sıradaki lemma, üreteçler arasındaki doğrusal bir bağıntıyı böyle bir denkleme dönüştürür.

::: lemma lem:intx-determinant-trick (Determinant hilesi)
$M$, $m_1, \dots, m_n$ tarafından üretilen bir $A$-modülü, $I$, $A$'nın bir ideali ve $\theta : M \to M$, $\theta(M) \subseteq IM$ olan $A$-doğrusal bir dönüşüm olsun. O zaman $M \to M$ dönüşümü olarak
$$ \theta^n + a_1 \theta^{n-1} + \dots + a_{n-1}\theta + a_n = 0 $$ {#eq:intx-determinant-trick}
eşitliğini sağlayan $a_1, \dots, a_n \in I$ vardır.
:::

::: proof
$\theta(m_i) \in IM$ olduğundan ve $IM$, $c_j \in I$ olmak üzere $\sum_j c_j m_j$ toplamlarının kümesi olduğundan, $p_{ij} \in I$ olmak üzere $\theta(m_i) = \sum_j p_{ij} m_j$ yazabiliriz. $x$, $M$ üzerinde $\theta$ olarak etki etsin. $\theta$, $A$-doğrusal olduğundan bu, $M$'yi değişmeli $A[x]$ halkası üzerinde bir modül yapar. $P = (p_{ij})$ ve $Q = x I_n - P$ olsun; bu, $A[x]$ üzerinde bir $n \times n$ matristir. Bağıntılar, her $i$ için $\sum_j Q_{ij} m_j = 0$ olduğunu söyler. A6, @prop:talg-adjugate gereğince $\operatorname{adj}(Q) Q = \det(Q) I_n$, dolayısıyla her $l$ için
$$ \det(Q)\, m_l = \sum_i \operatorname{adj}(Q)_{li} \sum_j Q_{ij} m_j = 0 . $$
Demek ki $\det(Q)$, $M$ üzerinde sıfır olarak etki eder. Determinantı açmak $\det(Q) = x^n + a_1 x^{n-1} + \dots + a_n$ verir; burada $a_l$, $P$'nin $l$ elemanının çarpımlarının bir toplamıdır. Böyle her çarpım $I$'nın içindedir. $x$ yerine $\theta$ koymak @eq:intx-determinant-trick eşitliğini verir.
:::

::: lean lem:intx-determinant-trick
:::

$\det(xI_n - P)$ polinomu $P$'nin karakteristik polinomudur. $M = A^n$, tabanı $m_1, \dots, m_n$ olan serbest bir modül olduğunda, $I = A$ için lemma, $P$'nin devriği için Cayley-Hamilton teoremidir (A6, @thm:talg-cayley-hamilton) ve ispat onun arkasındaki ek matris argümanıdır. Lemmanın özü, $M$'nin serbest olmayabilmesidir (@fig:intx-determinant-trick).

::: figure fig:intx-determinant-trick {fig=a7-intx-determinant-trick width=0.9}
Determinant hilesi. $M$'nin $m_1, \dots, m_n$ üreteçleri $(\theta I_n - P)\,\mathbf{m} = 0$ matris denklemini sağlar. $\theta I_n - P$'nin ek matrisi onu çarparak $\det(\theta I_n - P)\,\mathbf{m} = 0$'a götürür, dolayısıyla $P$'nin karakteristik polinomunun $\theta$'daki değeri $M$'yi sıfırlar.
:::

Örneğin $M = \mathbb{Z}[\omega]$ üzerinde $\omega$ ile çarpma, $1, \omega$ üreteçlerini $\omega = 0 \cdot 1 + 1 \cdot \omega$'ya ve $\omega^2 = -1 \cdot 1 + 1 \cdot \omega$'ya gönderir. Demek ki
$$ P = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}, \qquad \det(x I_2 - P) = x(x - 1) + 1 = x^2 - x + 1 , $$
olur ve lemma @eq:intx-omega denklemini geri verir.

## Tam olma ve sonlu modüller

::: theorem thm:intx-integral-criteria (Tam elemanlar ve sonlu modüller)
$A \subseteq B$ ve $b \in B$ olsun. Aşağıdakiler denktir.

1. $b$ elemanı $A$ üzerinde tamdır.
2. $A[b]$ halkası sonlu üreteçli bir $A$-modülüdür.
3. $A[b]$ halkası, $B$'nin, sonlu üreteçli bir $A$-modülü olan bir $C$ alt halkasının içindedir.
4. Sadık olan ve $A$-modülü olarak sonlu üreteçli olan bir $M$ $A[b]$-modülü vardır. Sadık, $y \in A[b]$ için $yM = 0$ olmasının $y = 0$ olmasını gerektirmesi demektir.
:::

::: proof
(1), (2)'yi gerektirir. @eq:intx-integral-equation gereğince $b^n$, $N = A + Ab + \dots + Ab^{n-1}$ $A$-modülünün içindedir. $b^t \in N$ ise $b^{t+1} = b \cdot b^t$, $bN \subseteq N + Ab^n \subseteq N$ içindedir. Demek ki $b$'nin her kuvveti $N$'nin içindedir ve $A[b] = N$ olur.

(2), (3)'ü gerektirir. $C = A[b]$ alın.

(3), (4)'ü gerektirir. $M = C$ alın. $A[b] \subseteq C$ olduğundan bu bir $A[b]$-modülüdür. $yC = 0$ ise $y = y \cdot 1 = 0$ olur.

(4), (1)'i gerektirir. $\theta : M \to M$, $b$ ile çarpma olsun; bu, $\theta(M) \subseteq M = AM$ olan $A$-doğrusal bir dönüşümdür. @lem:intx-determinant-trick, $I = A$ ile, $(b^n + a_1 b^{n-1} + \dots + a_n) M = 0$ olan $a_1, \dots, a_n \in A$ verir. $M$ sadık olduğundan $b^n + a_1 b^{n-1} + \dots + a_n = 0$ olur.
:::

::: lean thm:intx-integral-criteria
:::

Yararlı olan 4. maddedir: bir denklem olmadan tam olmayı verir. Sıradaki önerme, tam elemanların toplamlarının ve çarpımlarının tam olduğunu göstermek için 3. maddeyi kullanır. @exr:intx-sqrt2-sqrt3 alıştırmasının gösterdiği gibi, bunların denklemlerini elle bulmak emek ister.

::: proposition prop:intx-tower (Tam elemanlar bir halka oluşturur ve kuleler)
$A \subseteq B \subseteq C$ halkalar olsun.

1. $B$, $A$ üzerinde sonlu bir cebir ise $B$, $A$ üzerinde tamdır.
2. $b_1, \dots, b_n \in B$, $A$ üzerinde tam ise $A[b_1, \dots, b_n]$, $A$ üzerinde sonlu bir cebirdir.
3. $B$'nin $A$ üzerinde tam olan elemanları, $B$'nin $A$'yı içeren bir alt halkasını oluşturur.
4. $B$, $A$ üzerinde tam ve $C$, $B$ üzerinde tam ise $C$, $A$ üzerinde tamdır.
:::

::: proof
1. $b \in B$ için @thm:intx-integral-criteria teoreminin 3. maddesinde $C = B$ alın.
2. $A_l = A[b_1, \dots, b_l]$ koyun. $b_l$ elemanı $A$ üzerinde, dolayısıyla $A_{l-1}$ üzerinde tamdır ve $A_l = A_{l-1}[b_l]$, $A_{l-1}$-modülü olarak bazı $y_1, \dots, y_s$ tarafından üretilir. $x_1, \dots, x_r$, $A_{l-1}$'i $A$-modülü olarak üretiyorsa $x_i y_j$ çarpımları $A_l$'yi $A$-modülü olarak üretir. $l$ üzerinde tümevarım ispatı bitirir.
3. $b, c \in B$ tam olsun. 2. madde gereğince $A[b, c]$ sonlu bir $A$-modülüdür ve $b + c$, $b - c$ ve $bc$'yi içerir. @thm:intx-integral-criteria teoreminin 3. maddesi bunların tam olduğunu gösterir.
4. $c \in C$, $c^n + b_1 c^{n-1} + \dots + b_n = 0$ ve $b_i \in B$ olsun. 2. madde gereğince $B' = A[b_1, \dots, b_n]$ sonlu bir $A$-modülüdür. $c$ elemanı $B'$ üzerinde tamdır, dolayısıyla $B'[c]$ sonlu bir $B'$-modülüdür ve 2. maddedeki gibi sonlu bir $A$-modülüdür. @thm:intx-integral-criteria teoreminin 3. maddesi $c$'nin $A$ üzerinde tam olduğunu gösterir.
:::

::: lean prop:intx-tower
:::

1\. ve 2. maddeler birlikte, sonlu tipli bir cebirin ancak ve ancak tam ise sonlu olduğunu söyler. $A = \mathbb{Z}$ ve $B = \mathbb{C}$ için 3. madde, $\mathbb{Z}$ üzerinde tam olan karmaşık sayıların bir halka oluşturduğunu söyler. Bu bölümün son kısmı buna geri döner.

::: check chk:intx-integral
1. $\mathbb{Z}[i]$ üzerinde $i$ ile çarpma için determinant hilesini $1, i$ üreteçleriyle uygulayın.
2. $\mathbb{Z}[\tfrac12]$'nin $\mathbb{Z}$ üzerinde, sonlu bir cebir olmayan sonlu tipli bir cebir olduğunu gösterin.
3. $b \in B$, @eq:intx-integral-equation eşitliğini sağlasın ve $a \in A$ olsun. $ab$ için ve $a + b$ için derecesi $n$ olan monik denklemler yazın.
:::
