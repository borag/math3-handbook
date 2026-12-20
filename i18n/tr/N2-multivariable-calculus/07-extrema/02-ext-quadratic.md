---
title: Kuadratik formlar
source: content/N2-multivariable-calculus/07-extrema/02-ext-quadratic.md
source_hash: "49a8f351"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $\mathbf{a}$ kritik noktasının yakınında ikinci mertebeden Taylor formülü (@thm:taylor-second-order-rn) şunu verir:
$$ f(\mathbf{a} + \mathbf{h}) = f(\mathbf{a}) + \tfrac12 \, \mathbf{h}^{\mathsf T} H_f(\mathbf{a}) \, \mathbf{h} + o(\lVert \mathbf{h} \rVert^2) , $$ {#eq:ext-taylor-critical}
çünkü $\nabla f(\mathbf{a}) \cdot \mathbf{h}$ doğrusal terimi sıfırdır. Bu yüzden küçük $\mathbf{h}$ için $f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a})$ farkının işareti önce $\mathbf{h}^{\mathsf T} H \mathbf{h}$ kuadratik formunun işaretine bağlıdır. Bu kısım, bir kuadratik formun işaretlerinin A1'deki gibi nasıl bulunduğunu hatırlatır ve analizden bir olgu ekler.

## Dört tür

Simetrik bir $n \times n$ $A$ matrisi $Q(\mathbf{h}) = \mathbf{h}^{\mathsf T} A \mathbf{h}$ kuadratik formunu verir (@def:quadratic-form). A1'de, her $\mathbf{h} \ne \mathbf{0}$ için $Q(\mathbf{h}) > 0$ ise $A$ matrisine pozitif tanımlı (@def:positive-definite), her $\mathbf{h}$ için $Q(\mathbf{h}) \ge 0$ ise pozitif yarı tanımlı (@def:positive-semidefinite) denir. $-A$ pozitif tanımlı ya da pozitif yarı tanımlı ise $A$ negatif tanımlı ya da negatif yarı tanımlıdır. $Q$ hem pozitif hem negatif değerler alıyorsa $A$ belirsizdir.

A1 birkaç test verir (@thm:positive-definite-tests). Simetrik bir matris, ancak ve ancak bütün özdeğerleri pozitifse pozitif tanımlıdır. Aynı şekilde, ancak ve ancak bütün öncü minörleri $\det A_1, \dots, \det A_n$ pozitifse pozitif tanımlıdır. Burada $A_k$, $A$'nın sol üst $k \times k$ bloğudur. Spektral teorem (@thm:spectral-real) gereğince $A$'nın, gerçek $\lambda_1, \dots, \lambda_n$ özdeğerlerine karşılık gelen ortonormal bir $\mathbf{q}_1, \dots, \mathbf{q}_n$ özvektör tabanı vardır. $\mathbf{h} = c_1 \mathbf{q}_1 + \dots + c_n \mathbf{q}_n$ ise şu olur:
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} = \lambda_1 c_1^2 + \dots + \lambda_n c_n^2 . $$ {#eq:ext-form-eigen}
Yani $A$'nın türünü özdeğerlerin işaretleri belirler. Bütün $\lambda_i > 0$ ise pozitif tanımlıdır, bütün $\lambda_i < 0$ ise negatif tanımlıdır, bazı $\lambda_i > 0$ ve bazı $\lambda_j < 0$ ise belirsizdir. $\lambda_i$ değerlerinin hepsi aynı işaretteyse ve bazı $\lambda_i = 0$ ise yarı tanımlıdır ama tanımlı değildir. Negatif tanımlı bir matriste öncü minörlerin işareti, $\det A_1 < 0$ ile başlayarak değişir (@pit:sym-minors-negative).

## Düzgün bir sınır

Tek değişkende $f''(a) > 0$ tek bir pozitif sayıdır. $\mathbb{R}^n$ içinde form her yönde pozitiftir ve bütün yönler için aynı anda geçerli bir sınıra ihtiyacımız vardır. Bu sınırı kompaktlık verir.

::: lemma lem:ext-definite-bound (Pozitif tanımlı bir form alttan sınırlıdır)
$A$, simetrik ve pozitif tanımlı bir $n \times n$ matris olsun. O zaman öyle bir $m > 0$ vardır ki
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} \ge m \lVert \mathbf{h} \rVert^2 \qquad \text{şu değerlerin her biri için: } \mathbf{h} \in \mathbb{R}^n . $$
Böyle $m$ değerlerinin en büyüğü $A$'nın en küçük özdeğeridir.
:::

::: proof
$S = \{\mathbf{u} : \lVert \mathbf{u} \rVert = 1\}$ birim küresi kapalı ve sınırlıdır, dolayısıyla @thm:heine-borel gereğince kompakttır. $Q(\mathbf{u}) = \mathbf{u}^{\mathsf T} A \mathbf{u}$ fonksiyonu koordinatların bir polinomudur, bu yüzden süreklidir. @thm:extreme-value-rn gereğince $Q$, $S$ üzerinde bir en küçük değer $m = Q(\mathbf{u}_0)$ alır. $\mathbf{u}_0 \ne \mathbf{0}$ olduğundan $m > 0$ olur. $\mathbf{h} \ne \mathbf{0}$ için $\mathbf{h} = \lVert \mathbf{h} \rVert \mathbf{u}$ yazın; burada $\mathbf{u} \in S$. O zaman $Q(\mathbf{h}) = \lVert \mathbf{h} \rVert^2 Q(\mathbf{u}) \ge m \lVert \mathbf{h} \rVert^2$ olur. $\mathbf{h} = \mathbf{0}$ için iki taraf da 0'dır.

Son iddia için @eq:ext-form-eigen kullanın. $\lVert \mathbf{h} \rVert^2 = c_1^2 + \dots + c_n^2$ olduğundan form en az $\lambda_{\min} \lVert \mathbf{h} \rVert^2$ kadardır ve $\lambda_{\min}$ değerinin bir özvektöründe eşitlik sağlanır. Bu yüzden daha büyük hiçbir $m$ bu eşitsizliği sağlamaz.
:::

## $2 \times 2$ matrisler

İki değişkende simetrik bir matrisin türü, determinantından ve bir elemanından çıkar. Şöyle yazın:
$$ A = \begin{bmatrix} a & b \\ b & c \end{bmatrix}, \qquad Q(h, k) = ah^2 + 2bhk + ck^2, \qquad D = \det A = ac - b^2 . $$

::: proposition prop:ext-two-by-two-forms ($2 \times 2$ simetrik bir matrisin türü)
1. $D > 0$ ve $a > 0$ ise $A$ pozitif tanımlıdır.
2. $D > 0$ ve $a < 0$ ise $A$ negatif tanımlıdır.
3. $D < 0$ ise $A$ belirsizdir.
4. $D = 0$ ise $A$ yarı tanımlıdır ama tanımlı değildir.
:::

::: proof
$a \ne 0$ için tam kareye tamamlarız:
$$ a \, Q(h, k) = a^2 h^2 + 2abhk + ack^2 = (ah + bk)^2 + D k^2 . $$ {#eq:ext-complete-square}
$D > 0$ olsun. O zaman $ac > b^2 \ge 0$ olur, bu yüzden $a \ne 0$ olur. $(h, k) \ne (0, 0)$ için @eq:ext-complete-square eşitliğinin sağ tarafı pozitiftir: $k \ne 0$ ise $Dk^2 > 0$ olur, $k = 0$ ise $h \ne 0$ olur ve $(ah)^2 > 0$ olur. Yani $Q(h, k)$ değeri $a$'nın işaretini taşır. Bu, 1. ve 2. maddeleri verir.

$D < 0$ olsun. $a \ne 0$ ise $a Q(1, 0) = a^2 > 0$ ve $a Q(-b, a) = 0 + D a^2 < 0$ olur, bu yüzden $Q$ iki işareti de alır. $a = 0$ ise $D = -b^2 < 0$ olduğundan $b \ne 0$ olur ve $h$, $\mathbb{R}$ üzerinde dolaşırken $Q(h, 1) = 2bh + c$ iki işareti de alır.

$D = 0$ olsun. $a \ne 0$ ise $aQ(h, k) = (ah + bk)^2 \ge 0$ olur, bu yüzden $Q$, $a$'nın işaretini taşır ya da 0'dır ve $Q(-b, a) = 0$ olur. $a = 0$ ise $b = 0$ olur, bu yüzden $Q = ck^2$ tek işaretlidir ve $(1, 0)$ noktasında 0'dır.
:::

::: lean prop:ext-two-by-two-forms
:::

Özdeğerler de aynı sonucu verir. @thm:trace-det-eigenvalues gereğince $A$'nın iki özdeğerinin çarpımı $D$, toplamı ise $a + c$ olan izdir. $D > 0$ ise ikisi de aynı işaretlidir; bu işaret izin işaretidir ve $a$'nın da işaretidir. $D < 0$ ise zıt işaretlidirler.

::: example ex:ext-three-forms (Üç form ve düzey eğrileri)
$x^2 + xy + y^2$ formunun matrisinde $a = c = 1$ ve $b = \tfrac12$ olduğundan $D = \tfrac34 > 0$ ve $a > 0$ olur. Form pozitif tanımlıdır ve düzey eğrileri elipslerdir. $x^2 + 3xy + y^2$ formunda $b = \tfrac32$ ve $D = 1 - \tfrac94 = -\tfrac54 < 0$ olur. Form belirsizdir ve düzey eğrileri hiperbollerdir. $(x + y)^2 = x^2 + 2xy + y^2$ formunda $D = 1 - 1 = 0$ olur. Form pozitif yarı tanımlıdır, $x + y = 0$ doğrusu üzerinde sıfırdır ve düzey eğrileri paralel doğru çiftleridir. @fig:ext-contour-classification içindeki resim üç durumu gösterir.
:::

::: figure fig:ext-contour-classification {fig=n2-contour-classification width=0.95}
Üç kuadratik formun düzey eğrileri. (a) Pozitif tanımlı $x^2 + xy + y^2$ formu: orijin çevresinde elipsler. (b) Belirsiz $x^2 + 3xy + y^2$ formu: hiperboller; 0 düzeyi orijinden geçen iki doğrudan oluşur. (c) Yarı tanımlı $(x + y)^2$ formu: paralel doğrular; 0 düzeyi $x + y = 0$ doğrusu üzerindedir.
:::

::: example ex:ext-three-by-three (Negatif tanımlı $3 \times 3$ bir matris)
Şu matrisi alın:
$$ A = \begin{bmatrix} -2 & 1 & 0 \\ 1 & -2 & 1 \\ 0 & 1 & -2 \end{bmatrix} . $$
Öncü minörleri $\det A_1 = -2$, $\det A_2 = 4 - 1 = 3$ ve $\det A = -2(4 - 1) - 1(-2 - 0) = -4$ değerleridir. İşaretler $-, +, -$ biçimindedir, bu yüzden $-A$ matrisinin minörleri $2, 3, 4$ olur ve $-A$ pozitif tanımlıdır. Yani $A$ negatif tanımlıdır. Form şudur:
$$ \mathbf{h}^{\mathsf T} A \mathbf{h} = -2h_1^2 - 2h_2^2 - 2h_3^2 + 2h_1h_2 + 2h_2h_3 = -h_1^2 - (h_1 - h_2)^2 - (h_2 - h_3)^2 - h_3^2 , $$
Son ifade $\mathbf{h} = \mathbf{0}$ olmadıkça negatiftir.
:::

::: check chk:ext-quadratic
Her matrisin türünü bulun.

1. $\begin{bmatrix} 2 & 3 \\ 3 & 5 \end{bmatrix}$
2. $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$
3. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$
:::
