---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/10-forms/exercises.md
source_hash: "a659f328"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:form-matrix-change {level=1}
$\mathbb{R}^2$ üzerinde $B(x, y) = x_1y_1 + 3x_1y_2 + x_2y_1 + 2x_2y_2$ olsun. $B$'nin standart tabandaki matrisi $A$'yı ve $w_1 = (1, 1)$, $w_2 = (1, -1)$ tabanındaki matrisini bulun. $B$ dejenere olmayan bir form mudur? $B$'yi simetrik bir form ile alterne bir formun toplamı olarak yazın.
:::

::: exercise exr:form-diagonalize {level=1}
$\mathbb{Q}^3$ üzerindeki her kuadratik form için simetrik yok etmeyle ortogonal bir taban ve köşegen matrisi bulun. Her birini gerçek bir form olarak düşünüp imzasını verin.

1. $Q(x) = x_1^2 + 2x_1x_2 + 2x_2^2 + 4x_2x_3 + 5x_3^2$
2. $Q(x) = x_1x_2 + x_2x_3 + x_1x_3$
:::

::: exercise exr:form-classify {level=1}
Her eğriyi ya da yüzeyi adlandırın.

1. $\mathbb{R}^2$ içinde $x^2 - 4xy + 4y^2 = 1$
2. $\mathbb{R}^2$ içinde $x^2 + 4xy + y^2 = 1$
3. $\mathbb{R}^3$ içinde $x^2 + 2xy + y^2 + z^2 = 1$
4. $\mathbb{R}^3$ içinde $xy + yz + zx = 1$
:::

::: exercise exr:form-mixed-hessian {level=1}
$f(x, y) = x^2 + 3xy + y^2$ ve $g(x, y) = x^2 - xy + y^2$ fonksiyonlarının orijindeki kritik noktasını sınıflandırın. İkisinde de $x^2$ ve $y^2$ katsayıları pozitiftir. Bu neden karar vermek için yetmez?
:::

::: exercise exr:form-hermitian-2 {level=1}
$\mathbb{C}^2$ üzerinde matrisleri $\begin{pmatrix} 2 & 1 + i \\ 1 - i & 1 \end{pmatrix}$ ve $\begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix}$ olan Hermitsel formların imzalarını bulun. Hangisi dejeneredir?
:::

::: exercise exr:form-perp-dim {level=2 lean=true}
$B$, sonlu boyutlu bir $V$ uzayı üzerinde dejenere olmayan, simetrik ya da alterne bir form olsun ve $W$ bir alt uzay olsun. $\dim W + \dim W^\perp = \dim V$ ve $(W^\perp)^\perp = W$ olduğunu ispatlayın. Ancak ve ancak $B$'nin $W$'ye kısıtlaması dejenere olmayan bir form ise $V = W \oplus W^\perp$ olduğunu gösterin.
:::

::: lean exr:form-perp-dim
:::

::: exercise exr:form-quadratic-polynomial {level=2}
Bir $Q : F^n \to F$ dönüşümünün, ancak ve ancak $F$ içindeki bazı $c_{ij}$ sayıları için $Q(x) = \sum_{i \le j} c_{ij}x_ix_j$ ise @def:form-quadratic-field anlamında bir kuadratik form olduğunu ispatlayın. İspatınız karakteristik 2'de de çalışmalıdır. $c_{ij}$ sayılarını $Q$ ve $B_Q$ cinsinden ifade edin.
:::

::: exercise exr:form-two-squares {level=2}
$p$, 2'den farklı bir asal sayı olsun. $\mathbb{F}_p$ içindeki $a^2$ biçimindeki karelerin kümesinin $(p + 1)/2$ elemanı olduğunu gösterin. Buradan, $\mathbb{F}_p$ içindeki her $c$ için $a^2 + b^2 = c$ olacak şekilde $a$ ve $b$ bulunduğunu çıkarın. Aynı şey $\mathbb{F}_2$ içinde de doğru mudur?
:::

::: exercise exr:form-jacobi-minors {level=2}
$A$, öncü esas minörleri $D_1, \dots, D_n$ hep sıfırdan farklı olan gerçek simetrik bir $n \times n$ matris olsun ve $D_0 = 1$ olsun. @alg:form-inertia algoritmasının onarıma ihtiyaç duymadığını ve pivotlarının $d_k = D_k/D_{k-1}$ olduğunu gösterin. Buradan $n_-$ sayısının $D_0, D_1, \dots, D_n$ dizisindeki işaret değişimlerinin sayısı olduğunu çıkarın. Bunu kullanarak $\begin{pmatrix} 2 & 1 & 0 \\ 1 & -1 & 1 \\ 0 & 1 & 3 \end{pmatrix}$ matrisinin imzasını bulun.
:::

::: exercise exr:form-parabola {level=2}
$x^2 - 2xy + y^2 - 2x - 2y = 0$ koniğini ele alın. Merkezinin olmadığını, yani $Ax_0 = -b$ denkleminin çözümünün bulunmadığını gösterin. Sonra $u = (x - y)/\sqrt2$ ve $v = (x + y)/\sqrt2$ koordinatlarını kullanarak bunun bir parabol olduğunu gösterin. Daha genel olarak, $A$ matrisinin imzası $(1, 0)$ olan ve merkezi bulunmayan bir koniğin parabol olduğunu gösterin.
:::

::: exercise exr:form-symplectic-4 {level=2 compute=true}
$B$, matrisi $A = \begin{pmatrix} 0 & 1 & 0 & 1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 1 \\ -1 & 0 & -1 & 0 \end{pmatrix}$ olan $F^4$ üzerindeki alterne form olsun. $F = \mathbb{Q}$ ve $F = \mathbb{F}_2$ için @alg:form-symplectic-basis algoritmasıyla bir simplektik taban bulun ve ikisini de `SymplecticBasis` ile kontrol edin. Pfaffian'ı hesaplayın ve rankın neden $\mathbb{Q}$ üzerinde 4, $\mathbb{F}_2$ üzerinde 2 olduğunu açıklayın.
:::

::: exercise exr:form-count-conic {level=2 compute=true}
$p < 100$ olan, 2'den farklı asal sayılar için $\mathbb{F}_p^2$ içinde $x^2 + y^2 = 1$ ve $x^2 + y^2 = 0$ denklemlerinin çözümlerini sayan bir program yazın. Birinci sayımı $p - (-1)^{(p-1)/2}$ ile karşılaştırın ve ikinci sayımı @fig:form-finite-conic içindeki izotrop doğrularla açıklayın.
:::

::: exercise exr:form-signature-stable {level=3}
$A$, $\det A \neq 0$ olan gerçek simetrik bir $n \times n$ matris olsun. Öyle bir $\varepsilon > 0$ bulunduğunu ispatlayın ki $\lVert A' - A \rVert < \varepsilon$ olan her gerçek simetrik $A'$ matrisinin imzası $A$'nınkiyle aynı olsun. $\det A = 0$ olduğunda bunun bozulduğunu bir örnekle gösterin.
:::

::: exercise exr:form-odd-skew {level=3 lean=true}
$F$, $1 + 1 \neq 0$ olan bir cisim olsun ve $A$, $n$ tek sayı olmak üzere, $F$ üzerinde $A^{\mathsf T} = -A$ koşulunu sağlayan bir $n \times n$ matris olsun. @thm:form-symplectic-basis teoremini kullanmadan $\det A = 0$ olduğunu ispatlayın. İddianın $\mathbb{F}_2$ üzerinde geçersiz olduğunu gösterin ve alterne $A$ için @thm:form-symplectic-basis teoreminin orada neden yine de $\det A = 0$ verdiğini açıklayın.
:::

::: lean exr:form-odd-skew
:::

::: exercise exr:form-trace-signature {level=3}
Gerçek $n \times n$ matrisler üzerinde $B(X, Y) = \operatorname{tr}(XY)$ olsun. $B$'nin simetrik ve dejenere olmayan bir form olduğunu ve imzasının $(n(n + 1)/2, n(n - 1)/2)$ olduğunu gösterin. Bunu $\operatorname{tr}(X^{\mathsf T}Y)$ formuyla karşılaştırın.
:::

::: exercise exr:form-hermitian-real-part {level=3}
$H$, $n$ boyutlu karmaşık bir $V$ uzayında imzası $(n_+, n_-)$ olan bir Hermitsel form olsun ve $S = \operatorname{Re}H$ ile $\omega = \operatorname{Im}H$, $V$ gerçek uzay olarak alındığında $V$ üzerindeki formlar olsun. $S$'nin imzasının $(2n_+, 2n_-)$ olduğunu, $\omega$'nın alterne olduğunu ve ancak ve ancak $H$ dejenere olmayan bir form ise $\omega$'nın da dejenere olmayan bir form olduğunu ispatlayın.
:::

::: exercise exr:form-witt-cancellation {level=4 source=witt1937}
$F$, $1 + 1 \neq 0$ olan bir cisim olsun. $V$ üzerinde dejenere olmayan bir $Q$ kuadratik formu ve $Q(v) \neq 0$ olan bir $v$ vektörü için yansıma $s_v(x) = x - \frac{2B(v, x)}{Q(v)}v$ ile tanımlanır. $s_v$'nin $Q$'yu koruduğunu gösterin. Sonra Witt sadeleştirme teoremini ispatlayın: $Q_1 \perp Q$, $Q_2 \perp Q$ ile denkse ve $Q_1$, $Q_2$, $Q$ formlarının üçü de dejenere olmayan formlarsa, $Q_1$, $Q_2$ ile denktir. Burada $\perp$, iki parçası ortogonal olan bir direkt toplam üzerindeki formların toplamıdır.
:::

::: exercise exr:form-finite-field {level=4 source=serre1973}
$q$ tek sayı olsun ve $F$, $q$ elemanlı cisim olsun. $F^n$ üzerindeki dejenere olmayan iki kuadratik formun, ancak ve ancak determinantlarından biri diğerinin sıfırdan farklı bir kareyle çarpımı ise denk olduğunu ispatlayın. Böylece her $n \ge 1$ için tam olarak iki sınıf vardır.
:::
