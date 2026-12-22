---
title: Çift doğrusal formlar
source: content/A2-advanced-linear-algebra/10-forms/01-form-bilinear.md
source_hash: "75c3f021"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Formlar ve matrisleri

::: definition def:form-bilinear (Çift doğrusal form)
$V$, bir $F$ cismi üzerinde bir vektör uzayı olsun. $V$ üzerinde bir **çift doğrusal form** (bilinear form), diğer değişken sabit tutulduğunda her değişkende doğrusal olan bir $B : V \times V \to F$ dönüşümüdür:
$$ B(au + bu', v) = aB(u, v) + bB(u', v), \qquad B(u, av + bv') = aB(u, v) + bB(u, v') . $$
Her $u$ ve $v$ için $B(u, v) = B(v, u)$ ise form [simetrik]{.idx}, $B(u, v) = -B(v, u)$ ise çarpık simetriktir.
:::

::: lean def:form-bilinear
:::

İşte dört örnek.

- $F^n$ üzerinde $B(x, y) = x_1y_1 + \dots + x_ny_n$ standart iç çarpımı simetriktir.
- $\mathbb{R}^4$ üzerinde $B(x, y) = x_1y_1 + x_2y_2 + x_3y_3 - x_4y_4$ formu simetriktir ve $B(x, x)$ negatif olabilir. Fizik, uzay ve zamandaki aralıkları bu formla ölçer.
- $F^2$ üzerinde $B(u, v) = u_1v_2 - u_2v_1$ işaretli alanı çarpık simetriktir ve her $v$ için $B(v, v) = 0$ olur.
- $n \times n$ matrisler üzerinde $B(X, Y) = \operatorname{tr}(XY)$ simetriktir.

Hermitsel iç çarpım çift doğrusal değildir, çünkü birinci değişkende eşlenik doğrusaldır. Bu tür formlar @sec:form-hermitian kısmında ele alınır.

::: definition def:form-matrix (Çift doğrusal formun matrisi)
$v_1, \dots, v_n$, $V$'nin bir tabanı olsun. Bu tabanda $B$ için **formun matrisi** (matrix of the form), elemanları $a_{ij} = B(v_i, v_j)$ olan $n \times n$ türünden $A$ matrisidir.
:::

::: lean def:form-matrix
:::

$x$ ve $y$, sırasıyla $u$ ve $v$'nin koordinat vektörleriyse çift doğrusallık şunu verir:
$$ B(u, v) = \sum_{i,j} x_iy_jB(v_i, v_j) = x^{\mathsf T}Ay . $$ {#eq:form-matrix}
Böylece $F$ üzerindeki her $n \times n$ türünden $A$ matrisi $F^n$ üzerinde bir çift doğrusal form verir. $V$ üzerindeki her çift doğrusal form da verilen bir tabanda tek bir matristen gelir. Form ancak ve ancak $A^{\mathsf T} = A$ ise simetrik, ancak ve ancak $A^{\mathsf T} = -A$ ise çarpık simetriktir. İşaretli alanın standart tabandaki matrisi $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ matrisidir.

## Taban değişimi

$w_1, \dots, w_n$ ikinci bir taban olsun ve $w_j = \sum_i p_{ij}v_i$ olsun. Yani $P$'nin sütunları, yeni taban vektörlerinin eski koordinatlarıdır. O zaman
$$ B(w_i, w_j) = (Pe_i)^{\mathsf T}A(Pe_j) = (P^{\mathsf T}AP)_{ij} . $$
Yeni matris $P^{\mathsf T}AP$'dir. Bir doğrusal operatör için kural $P^{-1}AP$'dir. Bu yüzden, ikisinin de matrisi kare matris olsa bile, bir çift doğrusal form ile bir operatör farklı nesnelerdir.

::: definition def:form-congruent (Kongrüent matrisler)
$F$ üzerindeki iki $n \times n$ türünden $A$ ve $A'$ matrisi, tersinir bir $P$ matrisi için $A' = P^{\mathsf T}AP$ ise bu iki matrise **kongrüent matrisler** (congruent matrices) denir.
:::

::: lean def:form-congruent
:::

Kongrüentlik bir denklik bağıntısıdır. İki matris ancak ve ancak aynı çift doğrusal formun iki tabandaki matrisleri ise kongrüenttir. $P$ ve $P^{\mathsf T}$ tersinir olduğundan kongrüent matrislerin rankı aynıdır. Determinant değişebilir: $\det(P^{\mathsf T}AP) = (\det P)^2\det A$. Yani determinant, $F$'nin sıfırdan farklı bir karesiyle çarpılır. $\mathbb{R}$ üzerinde işareti değişmez, $\mathbb{C}$ üzerinde ise hiçbir bilgi taşımaz.

$P$ ortogonal olduğunda $P^{\mathsf T} = P^{-1}$ olur ve kongrüentlik aynı zamanda benzerliktir. Esas eksenlerin ortogonal bir $P$'den geldiği A1 durumu budur. Genel olarak $A$'nın özdeğerleri formun değişmezleri değildir. Örneğin $\operatorname{diag}(1, 1)$ ve $\operatorname{diag}(4, 9)$ matrisleri $P = \operatorname{diag}(2, 3)$ ile kongrüenttir.

@fig:form-congruence içindeki resim bir formu iki tabanda gösterir.

::: figure fig:form-congruence {fig=a2-form-congruence width=0.95}
$Q(x) = 2x_1^2 + 2x_1x_2 + x_2^2$ formu ve $Q = 1$ seviye eğrisi (renkli). Solda: matrisi $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ olan standart taban. Sağda: matrisin $\operatorname{diag}(2, \frac12)$ olduğu $w_1 = (1, 0)$, $w_2 = (-\frac12, 1)$ tabanı. $w_1$ ve $w_2$ vektörleri dik değildir ama $B(w_1, w_2) = 0$ olur. Elipsin iki eşlenik çapı üzerinde yer alırlar: birinin ucundaki teğet, diğerine paraleldir.
:::

## Radikal ve dejenere olmayan formlar

Bir çift doğrusal form, Bölüm 3'teki dual uzaya giden ve $\beta(u) = B(u, \cdot)$ ile tanımlanan doğrusal bir $\beta : V \to V^*$ dönüşümü verir. Dual tabanlarda bunun matrisi $A^{\mathsf T}$'dir.

::: definition def:form-nondegenerate (Dejenere olmayan form)
Simetrik ya da çarpık simetrik bir $B$ formunun **radikal**i (radical), $V$'deki her $v$ için $B(u, v) = 0$ olan $u$ vektörlerinin oluşturduğu $\operatorname{rad} B$ alt uzayıdır. $\operatorname{rad} B = 0$ ise $B$'ye **dejenere olmayan** (nondegenerate) form denir.
:::

::: lean def:form-nondegenerate
:::

Radikal, $\beta$'nın çekirdeğidir ve koordinatlarda aynı zamanda $A$'nın sıfır uzayıdır. Bu yüzden sonlu boyutlu $V$ için şunlar denktir: $B$ dejenere olmayan bir formdur, $\beta : V \to V^*$ bir izomorfizmadır ve $\det A \neq 0$ olur. Standart iç çarpım dejenere olmayan bir formdur. $F^2$ üzerindeki $x_1y_1$ formu dejeneredir ve radikali $(0, 1)$ tarafından gerilir. Formun rankı $A$'nın rankıdır, yani $n - \dim \operatorname{rad} B$'dir.

Dejenere olmayan bir form, her $W$ alt uzayına $W^\perp = \{ v : B(w, v) = 0 \text{ her } w \text{ için (} W \text{ uzayından alınan)} \}$ ortogonal uzayını verir ve $\dim W + \dim W^\perp = \dim V$ olur (@exr:form-perp-dim). Ama $W \cap W^\perp$ sıfırdan farklı olabilir. $x^2 - y^2$ için $(1, 1)$'den geçen doğru kendisine ortogonaldir. $B(v, v) = 0$ olan bir $v \neq 0$ vektörüne [izotrop vektör]{.idx} denir. @fig:form-opening içindeki gri doğrular izotrop vektörlerden oluşur.

::: check chk:form-bilinear
$\mathbb{R}^2$ üzerinde $B(x, y) = x_1y_2 + x_2y_1 + 3x_2y_2$ formunun matrisini bulun. $B$ simetrik midir? Dejenere olmayan bir form mudur? Formun $(1, 0)$, $(1, 1)$ tabanındaki matrisini bulun.
:::
