---
title: Sütun uzayı ve sıfır uzayı
source: content/A1-linear-algebra/04-spaces/05-column-and-null-space.md
source_hash: "da78b210"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her matris iki alt uzay taşır. Biri $\mathbf{b}$ sağ taraflarının uzayında yaşar ve hangi $A\mathbf{x} = \mathbf{b}$ sistemlerinin çözümü olduğunu söyler. Öbürü $\mathbf{x}$ bilinmeyenlerinin uzayında yaşar ve kaç çözüm olduğunu söyler. Bölüm 2 ikisiyle de adsız olarak karşılaştı. Bu kısım onlara ad verir ve yok etme ile hesaplar.

::: definition def:column-space (Sütun uzayı)
$A$, sütunları $\mathbf{a}_1, \dots, \mathbf{a}_n$ olan $m \times n$ boyutlu bir matris olsun. $A$'nın **sütun uzayı** (column space), sütunlarının germesidir,
$$ C(A) = \operatorname{span}(\mathbf{a}_1, \dots, \mathbf{a}_n), $$
ve $\mathbb{R}^m$'nin bir alt kümesidir.
:::

::: lean def:column-space
:::

::: definition def:null-space (Sıfır uzayı)
$A$, $m \times n$ boyutlu bir matris olsun. $A$'nın **sıfır uzayı** (null space), $A\mathbf{x} = \mathbf{0}$ denkleminin çözümlerinin kümesidir,
$$ N(A) = \{\, \mathbf{x} \in \mathbb{R}^n : A\mathbf{x} = \mathbf{0} \,\}, $$
ve $\mathbb{R}^n$'nin bir alt kümesidir.
:::

::: lean def:null-space
:::

@eq:matrix-vector gereğince $A\mathbf{x} = x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n$, sütunların $\mathbf{x}$'in elemanlarıyla ağırlıklandırılmış doğrusal bileşimidir. $\mathbf{x}$, $\mathbb{R}^n$ üzerinde dolaşırken ağırlıklar $n$ sayılık bütün listeleri dolaşır, dolayısıyla
$$ C(A) = \{\, A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n \,\}. $$ {#eq:column-space-image}
Sözle söylersek, sütun uzayı $A$'nın bütün çıktılarının kümesidir. $A\mathbf{x} = \mathbf{b}$ sisteminin çözümü, ancak ve ancak $\mathbf{b}$ bu çıktılardan biri olduğunda vardır:
$$ A\mathbf{x} = \mathbf{b} \text{ sisteminin çözümü vardır} \iff \mathbf{b} \in C(A). $$ {#eq:solvable-column-space}

::: theorem thm:null-space-subspace (Bir matrisin iki alt uzayı)
$A$, $m \times n$ boyutlu bir matris olsun. Sıfır uzayı $N(A)$, $\mathbb{R}^n$'nin bir alt uzayıdır ve sütun uzayı $C(A) = \{A\mathbf{x} : \mathbf{x} \in \mathbb{R}^n\}$, $\mathbb{R}^m$'nin bir alt uzayıdır.
:::

::: proof
$A\mathbf{0} = \mathbf{0}$ olduğundan sıfır uzayı $\mathbf{0}$'ı içerir ve @prop:homogeneous-closed gereğince toplamlar ve katlar altında kapalıdır. Dolayısıyla @thm:subspace-test gereğince bir alt uzaydır. Sütun uzayı bir germedir, bu yüzden @thm:span-smallest gereğince bir alt uzaydır. Doğrudan: $\mathbf{0} = A\mathbf{0}$ içindedir ve @prop:mulvec-linear gereğince $A\mathbf{x} + A\mathbf{y} = A(\mathbf{x} + \mathbf{y})$ ile $c(A\mathbf{x}) = A(c\mathbf{x})$ olur.
:::

İki alt uzay, bir sistemle ilgili iki soruyu yanıtlar. @eq:solvable-column-space gereğince $C(A)$, hangi $\mathbf{b}$ sağ taraflarının çözüm verdiğini söyler. @thm:solution-structure gereğince $\mathbf{x}_p$, $A\mathbf{x} = \mathbf{b}$ sisteminin bir çözümüyse bütün çözümler, $N(A)$ içindeki $\mathbf{x}_h$ vektörleriyle $\mathbf{x}_p + \mathbf{x}_h$ biçimindedir. Dolayısıyla $N(A)$, çözümün tek olmaktan ne kadar uzak olduğunu söyler: çözüm ancak ve ancak $N(A) = \{\mathbf{0}\}$ olduğunda tektir.

## İki alt uzayı hesaplamak

Yok etme iki alt uzayı aynı anda bulur. @eq:free-example içindeki $A$ matrisini yeniden alalım,
$$ A = \begin{bmatrix} 1 & 3 & 0 & 2 \\ 2 & 6 & 1 & 7 \\ 1 & 3 & 2 & 8 \end{bmatrix}. $$

::: example ex:four-columns (3'e 4'lük bir matrisin iki alt uzayı)
Sıfır uzayı $\mathbb{R}^4$'ün bir alt uzayıdır. @sec:row-reduction kısmında $\mathbf{s}_1 = (-3, 1, 0, 0)$ ve $\mathbf{s}_2 = (-2, 0, -3, 1)$ temel çözümleri bulundu ve @thm:rank-nullity gereğince $A\mathbf{x} = \mathbf{0}$ denkleminin her çözümü bunların bir bileşimidir. Yani
$$ N(A) = \operatorname{span}(\mathbf{s}_1, \mathbf{s}_2). $$
Sütun uzayı $\mathbb{R}^3$'ün bir alt uzayıdır. @sec:homogeneous kısmında temel çözümler $\mathbf{a}_2 = 3\mathbf{a}_1$ ve $\mathbf{a}_4 = 2\mathbf{a}_1 + 3\mathbf{a}_3$ olarak okundu. İki kez kullanılan @eq:span-extra gereğince $\mathbf{a}_2$ ve $\mathbf{a}_4$'ü listeden atabiliriz:
$$ C(A) = \operatorname{span}(\mathbf{a}_1, \mathbf{a}_2, \mathbf{a}_3, \mathbf{a}_4) = \operatorname{span}(\mathbf{a}_1, \mathbf{a}_3), \qquad \mathbf{a}_1 = (1, 2, 1), \ \mathbf{a}_3 = (0, 1, 2). $$
Bu düzlemin denklemini bulmak için $[A \mid \mathbf{b}]$ matrisini, genel bir $\mathbf{b} = (b_1, b_2, b_3)$ ile satır indirgeyin. $R_2 \to R_2 - 2R_1$, $R_3 \to R_3 - R_1$ ve $R_3 \to R_3 - 2R_2$ adımları şunu verir:
$$ \left[\begin{array}{rrrr|c} 1 & 3 & 0 & 2 & b_1 \\ 0 & 0 & 1 & 3 & b_2 - 2b_1 \\ 0 & 0 & 0 & 0 & 3b_1 - 2b_2 + b_3 \end{array}\right]. $$
Son satır $0 = 3b_1 - 2b_2 + b_3$ der. Yani $\mathbf{b}$, ancak ve ancak $3b_1 - 2b_2 + b_3 = 0$ olduğunda $C(A)$ içindedir. $(1, 4, 5)$ vektörü $3 - 8 + 5 = 0$ ile geçer, $(1, 4, 6)$ vektörü ise $3 - 8 + 6 = 1$ ile geçemez. Bunlar @sec:general-solution kısmındaki iki sağ taraftır.
:::

Örnek, her alt uzayı iki biçimde tarif eder. Sıfır uzayı bir denklem çözümleri kümesidir ve temel çözümler onu gerer. Sütun uzayı bir germedir ve yok etme uygulanmış $[A \mid \mathbf{b}]$ matrisinin sıfır satırları onun için denklemler verir. Bölüm 5, temel çözümlerin ve pivot sütunlarının mümkün olan en kısa geren listeler olduğunu gösterir. Verilen tek bir $\mathbf{b}$'nin $C(A)$ içinde olup olmadığına karar vermek için yok etme boyunca genel bir $\mathbf{b}$ taşımak gerekmez.

::: algorithm alg:column-space-test (Sütun uzayına üyelik)
1. $n + 1$ sütunlu $[A \mid \mathbf{b}]$ genişletilmiş matrisini oluşturun
2. @alg:gauss-jordan ile $R = \operatorname{rref}([A \mid \mathbf{b}])$ matrisini ve pivot sütunları $p_1, \dots, p_r$'yi hesaplayın
3. $n + 1$. sütun bir pivot sütunuysa
4. | “$\mathbf{b}$, $C(A)$ içinde değildir” sonucunu döndürün
5. $\mathbb{R}^n$ içinde $\mathbf{x} = \mathbf{0}$ olsun
6. $i = 1, \dots, r$ için $x_{p_i} = r_{i, n+1}$ olsun
7. “$\mathbf{b}$, $C(A)$ içindedir” sonucunu ve $\mathbf{x}$'i döndürün
:::

Son sütundaki bir pivot, @cor:consistency içindeki gibi $0 = 1$ satırıdır. Aksi hâlde 5. ve 6. adımlar bütün serbest değişkenleri 0 alan çözümü verir ve $A\mathbf{x} = \mathbf{b}$, $\mathbf{b}$'yi sütunların $x_1, \dots, x_n$ ağırlıklı bir bileşimi olarak yazar. Go fonksiyonu `InColumnSpace` aynı işi @sec:row-reduction kısmındaki `RREF` fonksiyonuyla yapar. Bölüm 2'deki gibi, hangi elemanların 0 sayılacağına bir tolerans karar verir. Testi, @ex:four-columns içindeki matrisi iki sağ tarafla çalıştırır.

```go file=examples/A1/rref/colspace.go region=member
aug := make(Matrix, m) // the m by (n+1) matrix [a | b]
for i := range a {
    aug[i] = append(append([]float64(nil), a[i]...), b[i])
}
r, pivots := RREF(aug, tol)
if len(pivots) > 0 && pivots[len(pivots)-1] == n {
    return false, nil // a pivot in the last column: 0 = 1
}
x := make([]float64, n) // free variables 0
for i, p := range pivots {
    x[p] = r[i][n] // row i reads x_p + (free terms) = r[i][n]
}
return true, x
```

@fig:column-space, $\mathbb{R}^3$ içinde bir düzlem olan bir sütun uzayını gösteriyor. Matrisin iki sütunu $\mathbf{a}_1 = (1, 1, 0)$ ve $\mathbf{a}_2 = (0, 1, 1)$'dir ve gerdikleri düzlem $x - y + z = 0$'dır. $\mathbf{b} = (1, 2, 1)$ vektörü $\mathbf{a}_1 + \mathbf{a}_2$'dir, bu yüzden $A\mathbf{x} = \mathbf{b}$ sisteminin çözümü $\mathbf{x} = (1, 1)$'dir. $\mathbf{c} = (1, 0, 0)$ vektöründe $1 - 0 + 0 = 1$ olur, yani düzlemin dışındadır ve $A\mathbf{x} = \mathbf{c}$ sisteminin çözümü yoktur. Bölüm 11, en yakına gelen $\mathbf{x}$'i bulur.

::: figure fig:column-space {fig=a1-column-space width=0.7}
$A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 0 & 1 \end{bmatrix}$ matrisinin sütun uzayı, sütunlarının gerdiği $x - y + z = 0$ düzlemidir. $\mathbf{b} = \mathbf{a}_1 + \mathbf{a}_2$ noktası bu düzlemdedir. İçi boş nokta olan $\mathbf{c}$ düzlemin dışında, yukarısında durur ve kesikli doğru parçası $\mathbf{c}$'yi düzlemin en yakın noktasına bağlar.
:::

## Sıfır uzayı ve satırlar

Sıfır uzayının kendine ait bir resmi vardır. $A\mathbf{x}$'in $i$. elemanı, $A$'nın $i$. satırının $\mathbf{x}$ ile iç çarpımıdır. Yani $A\mathbf{x} = \mathbf{0}$, $\mathbf{x}$'in $A$'nın her satırına ortogonal olduğunu (@def:orthogonal) söyler:
$$ N(A) = \{\, \mathbf{x} \in \mathbb{R}^n : \mathbf{x} \text{, şu matrisin her satırına ortogonal: } A \,\}. $$
$1 \times 3$ boyutlu $A = \begin{bmatrix} 1 & 2 & -1 \end{bmatrix}$ matrisi için sıfır uzayı @fig:null-plane içindeki $x + 2y - z = 0$ düzlemidir ve $\mathbf{r} = (1, 2, -1)$ satırı bu düzlemin bir normal vektörüdür. @fig:null-space-plane düzlemi, üzerinde duran satırla birlikte çizer.

::: figure fig:null-space-plane {fig=a1-null-space-plane width=0.6}
$A = \begin{bmatrix} 1 & 2 & -1 \end{bmatrix}$ matrisinin sıfır uzayı, orijinden geçen ve $\mathbf{r} = (1, 2, -1)$ satırına ortogonal olan düzlemdir. $\mathbf{s}_1 = (-2, 1, 0)$ ve $\mathbf{s}_2 = (1, 0, 1)$ temel çözümleri onu gerer.
:::

::: example ex:rank-one-spaces (Rankı bir olan bir matris)
$A = \begin{bmatrix} 1 & 2 & -1 \\ 2 & 4 & -2 \end{bmatrix}$ olsun. İkinci satırı birincinin iki katıdır, dolayısıyla birinci satıra ortogonal bir vektör ikinciye de ortogonaldir ve $N(A)$ yukarıdaki aynı $x + 2y - z = 0$ düzlemidir. $(1, 2)$, $(2, 4)$ ve $(-1, -2)$ sütunlarının hepsi $(1, 2)$'nin katlarıdır, bu yüzden $C(A)$, $\mathbb{R}^2$ içinde $(1, 2)$'den geçen doğrudur. Sıfır uzayı $\mathbb{R}^3$ içinde bir düzlemdir, sütun uzayı ise $\mathbb{R}^2$ içinde bir doğrudur. İki alt uzay farklı uzaylarda yaşar ve burada farklı büyüklüklere sahiptir.
:::

::: pitfall pit:row-ops-column-space
Satır işlemleri sıfır uzayını değiştirmez ama sütun uzayını değiştirir. @thm:row-operations-preserve gereğince $A$ ve $\operatorname{rref}(A)$ aynı $A\mathbf{x} = \mathbf{0}$ çözümlerine sahiptir, yani $N(A) = N(\operatorname{rref}(A))$. Sütun uzayları genelde farklıdır. @fig:singular-collapse içindeki matris olan $A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ için $R_2 \to R_2 - 2R_1$ adımı $R = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$ verir. Burada $C(A)$, $(1, 2)$'den geçen doğru, $C(R)$ ise $(1, 0)$'dan geçen doğrudur. $R$'nin pivot sütunları $A$'nın hangi sütunlarının $C(A)$'yı gerdiğini söyler, ama $R$'nin sütunları genelde $C(A)$ içinde değildir.
:::

Bu kitabın Lean kütüphanesi $C(A)$'yı `A`'nın sütunlarının Mathlib germesi olarak, $N(A)$'yı da `A *ᵥ x = 0` olan `x`'lerin kümesi olarak tanımlar. @eq:column-space-image ve @eq:solvable-column-space eşitliklerini etiketsiz teoremler olarak, ayrıca aşağıdaki bağlı teoremi ispatlar.

::: lean thm:null-space-subspace
:::

::: check chk:column-null
1. $A = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ için $N(A)$ ve $C(A)$'yı bulun. İkisini de düzlemde çizin.
2. Tersinir bir $n \times n$ matris $A$ için $N(A)$ ve $C(A)$ nedir?
3. $(2, 3, 4)$, @fig:column-space içindeki matrisin sütun uzayında mıdır? Düzlemin denklemini kullanın.
:::
