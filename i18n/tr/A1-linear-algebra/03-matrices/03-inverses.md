---
title: Tersler
source: content/A1-linear-algebra/03-matrices/03-inverses.md
source_hash: "e12739e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$90^\circ$ dönme, düzlemi çeyrek tur döndürür. $-90^\circ$ dönme onu geri döndürür, bu yüzden iki matrisin çarpımı $I$ olur. Bu şekilde geri alınabilen bir matris tersinirdir ve onu geri alan matris onun tersidir.

::: definition def:inverse-matrix (Ters matris)
$A$ bir $n \times n$ matris olsun. Bir $n \times n$ $B$ matrisi, şu eşitlikler sağlandığında $A$'nın bir **ters**idir (inverse):
$$ AB = I \quad \text{ve} \quad BA = I . $$
$A$'nın bir tersi varsa $A$ [tersinir]{.idx} bir matristir ve tersini $A^{-1}$ ile gösteririz. Tersi olmayan bir kare matris [tekil]{.idx} bir matristir.
:::

::: lean def:inverse-matrix
:::

Bir matrisin en fazla bir tersi vardır. $B$ ve $C$'nin ikisi de $A$'nın tersiyse
$$ B = BI = B(AC) = (BA)C = IC = C , $$
olur; bu, @prop:product-rules gereğidir. Bu yüzden $A^{-1}$ adı yerindedir. @fig:inverse-undo içindeki resim bir matrisi ve tersini art arda gösteriyor.

::: figure fig:inverse-undo {fig=a1-inverse-undo width=1.0}
Izgara üzerinde bir matris ve tersi. (a) Dönüşümden önce ızgara ve bir ev. (b) $A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ uygulandıktan sonra. (c) Her noktayı yerine geri getiren $A^{-1} = \begin{bmatrix} 1 & -1 \\ -1 & 2 \end{bmatrix}$ uygulandıktan sonra.
:::

## İkiye iki matrisler

$2 \times 2$ bir matris için bir formül vardır. Şu matrisleri alın:
$$ A = \begin{bmatrix} a & b \\ c & d \end{bmatrix} \quad \text{ve} \quad C = \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}. $$
Bunları çarpın: $AC = CA = (ad - bc) I$. Yani $ad - bc \neq 0$ ise ters, $C$'nin $ad - bc$'ye bölümüdür:
$$ A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}. $$ {#eq:inverse-two}
$ad - bc$ sayısı $A$'nın [[determinant>|determinantıdır]]; determinant Bölüm 7'nin konusudur. $ad - bc = 0$ ise $AC = 0$ olur ve $A$'nın tersi yoktur. Bir $B$ tersi olsaydı $C = (BA)C = B(AC) = 0$ olurdu, yani $a = b = c = d = 0$ olurdu, sıfır matrisinin ise tersi yoktur.

::: example ex:inverse-two (İkiye iki bir matrisin tersi)
$A = \begin{bmatrix} 2 & 1 \\ 5 & 3 \end{bmatrix}$ için $ad - bc = 6 - 5 = 1$, dolayısıyla $A^{-1} = \begin{bmatrix} 3 & -1 \\ -5 & 2 \end{bmatrix}$. Bir çarpımı kontrol edin: $AA^{-1}$'in ilk satırı $(2 \cdot 3 + 1 \cdot (-5), \; 2 \cdot (-1) + 1 \cdot 2) = (1, 0)$'dır.
:::

$\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ matrisi için $ad - bc = 4 - 4 = 0$ olur. İkinci sütunu birincinin iki katıdır, bu yüzden her vektörü $(1, 2)$'nin bir katına gönderir. Düzlemi bir doğruya yassılaştırır ve hiçbir matris düzlemi bir doğrudan geri getiremez. @fig:singular-collapse içindeki resim bu çöküşü gösteriyor.

::: figure fig:singular-collapse {fig=a1-singular-collapse width=0.95}
Tekil bir matris. (a) Izgara ve işaretli üç nokta. (b) $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ matrisi bütün düzlemi $(1, 2)$'den geçen doğrunun üzerine gönderir. İşaretli üç nokta aynı $x + 2y = 2$ doğrusu üzerindedir ve üçü de aynı $(2, 4)$ noktasına gider.
:::

## Tersler ve sistemler

$A$ tersinirse $A\mathbf{x} = \mathbf{b}$ sisteminin her $\mathbf{b}$ için tek bir çözümü vardır, o da $\mathbf{x} = A^{-1}\mathbf{b}$'dir. Bu bir çözümdür, çünkü $A(A^{-1}\mathbf{b}) = I\mathbf{b} = \mathbf{b}$. Tek çözüm budur, çünkü $A\mathbf{x} = \mathbf{b}$ eşitliğinden $\mathbf{x} = A^{-1}A\mathbf{x} = A^{-1}\mathbf{b}$ çıkar. Özellikle $A\mathbf{x} = \mathbf{0}$ sisteminin tek çözümü $\mathbf{x} = \mathbf{0}$'dır.

Sonraki teorem, bir kare matris için tanımın yarısının yettiğini söyler. Bu, çarpımlar hakkında biçimsel bir olgu değildir. @cor:more-unknowns içindeki sayımı kullanır ve kare olmayan matrisler için geçerli değildir: $1 \times 2$ boyutlu $A = \begin{bmatrix} 1 & 0 \end{bmatrix}$ matrisi ve $2 \times 1$ boyutlu $B = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$ matrisi için $AB = I_1$ olur, ama $BA \neq I_2$'dir.

::: theorem thm:one-sided-inverse (Tek taraflı ters bir terstir)
$A$ ve $B$, $AB = I$ olan $n \times n$ matrisler olsun. O zaman $BA = I$ olur, yani $A$ ve $B$ tersinirdir ve $B = A^{-1}$'dir.
:::

::: proof
Önce, $B\mathbf{x} = \mathbf{0}$ sisteminin tek çözümü $\mathbf{x} = \mathbf{0}$'dır, çünkü $B\mathbf{x} = \mathbf{0}$ eşitliğinden $\mathbf{x} = I\mathbf{x} = AB\mathbf{x} = \mathbf{0}$ çıkar. Yani $B\mathbf{x} = \mathbf{0}$ homojen sisteminin serbest değişkeni yoktur ve $B$'nin $n$ sütununun her birinde bir pivot vardır. @def:reduced-echelon-form gereğince $n$ pivotu olan bir kare matrisin indirgenmiş basamak biçimi $I$'dır. Yani her $\mathbf{b}$ için $B\mathbf{x} = \mathbf{b}$ sistemi $I\mathbf{x} = \mathbf{c}$ sistemine indirgenir ve @cor:consistency gereğince bir çözümü vardır. $\mathbf{c}_j$, $B\mathbf{x} = \mathbf{e}_j$ sisteminin bir çözümü olsun ve $C$, sütunları $\mathbf{c}_1, \dots, \mathbf{c}_n$ olan matris olsun. O zaman $BC = I$ olur. Şimdi
$$ A = AI = A(BC) = (AB)C = IC = C , $$
dolayısıyla $BA = BC = I$.
:::

::: lean thm:one-sided-inverse
:::

::: proposition prop:inverse-product (Bir çarpımın tersi)
$A$ ve $B$ tersinir $n \times n$ matrislerse $AB$ tersinirdir ve
$$ (AB)^{-1} = B^{-1} A^{-1} . $$
:::

::: proof
@prop:product-rules gereğince $(AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = AIA^{-1} = AA^{-1} = I$. @thm:one-sided-inverse gereğince bu tek çarpım yeterlidir.
:::

::: lean prop:inverse-product
:::

Çorap ve ayakkabıda olduğu gibi sıra tersine döner: önce çorapları, sonra ayakkabıları giyersiniz, çıkarırken ise önce ayakkabıları çıkarırsınız. Önce $B$ sonra $A$ uygulamasını geri almak için önce $A$'yı, sonra $B$'yi geri alın.

## Gauss-Jordan ile ters alma

@thm:one-sided-inverse ispatı aynı zamanda bir yöntemdir. $A^{-1}$'i bulmak için $n$ tane $A\mathbf{x} = \mathbf{e}_j$ sistemini çözün. Hepsinin matrisi aynı $A$ matrisidir, bu yüzden onları birlikte indirgeriz: $n \times 2n$ boyutlu $[\,A \mid I\,]$ matrisini yazın ve satır indirgeme uygulayın. Sol yarı $I$ olursa sağ yarı $A^{-1}$'dir. Sol yarıda $n$'den az pivot varsa $A$ tekildir.

::: algorithm alg:inverse (Gauss-Jordan ile ters)
1. $n \times 2n$ boyutlu $[\,A \mid I\,]$ matrisini kurun
2. onu @alg:gauss-jordan ile indirgeyin
3. sol yarı $I$ ise
4. | $A^{-1}$ olan sağ yarıyı döndürün
5. değilse $A$'nın tekil olduğunu bildirin
:::

::: example ex:gauss-jordan-inverse (Üçe üç bir matrisin tersi)
$A = \begin{bmatrix} 1 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$ olsun. 2. satırdan 1. satırı, sonra 3. satırdan 2. satırı çıkarın:
$$ \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 1 & 2 & 1 & 0 & 1 & 0 \\ 0 & 1 & 2 & 0 & 0 & 1 \end{array}\right] \to \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 1 & -1 & 1 & 0 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right]. $$
Şimdi pivotların üstünü temizleyin: 2. satırdan 3. satırı, sonra 1. satırdan 2. satırı çıkarın:
$$ \to \left[\begin{array}{rrr|rrr} 1 & 1 & 0 & 1 & 0 & 0 \\ 0 & 1 & 0 & -2 & 2 & -1 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right] \to \left[\begin{array}{rrr|rrr} 1 & 0 & 0 & 3 & -2 & 1 \\ 0 & 1 & 0 & -2 & 2 & -1 \\ 0 & 0 & 1 & 1 & -1 & 1 \end{array}\right]. $$
Yani $A^{-1} = \begin{bmatrix} 3 & -2 & 1 \\ -2 & 2 & -1 \\ 1 & -1 & 1 \end{bmatrix}$. Kontrol: $A$'nın 1. satırı çarpı $A^{-1}$'in 1. sütunu $3 - 2 + 0 = 1$'dir, $A$'nın 2. satırı çarpı 1. sütun ise $3 - 4 + 1 = 0$'dır.
:::

Go listesi, @sec:row-reduction kısmındaki `RREF` fonksiyonunu $[\,A \mid I\,]$ matrisine uygular.

```go file=examples/A1/rref/inverse.go region=gaussjordan
n := len(a)
aug := make(Matrix, n) // the n by 2n matrix [a | I]
for i := range a {
    aug[i] = make([]float64, 2*n)
    copy(aug[i], a[i])
    aug[i][n+i] = 1
}
r, pivots := RREF(aug, tol)
if len(pivots) < n || pivots[n-1] != n-1 {
    return nil, ErrSingular // a pivot is missing on the left
}
inv := make(Matrix, n)
for i := range r {
    inv[i] = r[i][n:] // the left half is I, the right half is the inverse
}
return inv, nil
```

Maliyet, $n$ satır ve $2n$ sütun üzerinde satır indirgemenin maliyetidir: yaklaşık $2n^3$ işlem, yani tek bir yok etmenin maliyetinin üç katı. Tek bir $A\mathbf{x} = \mathbf{b}$ sistemini çözmek için $A^{-1}$'i, sonra da $A^{-1}\mathbf{b}$'yi hesaplamayın: $[\,A \mid \mathbf{b}\,]$ üzerinde yok etme daha ucuzdur ve daha az basamak kaybettirir. @sec:lu, tek bir yok etmeyle birçok sistemin nasıl çözüleceğini gösterir.

::: pitfall pit:inverse-sum
Bir toplamın tersi, terslerin toplamı değildir. Örneğin $I$ ve $-I$ tersinirdir, ama $I + (-I) = 0$ tersinir değildir. $A + B$ tersinir olduğunda bile $(A + B)^{-1}$ genel olarak $A^{-1} + B^{-1}$ değildir: $A = B = I$ için sol taraf $\tfrac12 I$, sağ taraf $2I$'dır.
:::

::: pitfall pit:inverse-order
$(AB)^{-1}$, $B^{-1}A^{-1}$'dir, $A^{-1}B^{-1}$ değildir. İkisi ancak $A^{-1}$ ve $B^{-1}$ değişmeli olduğunda eşittir.
:::

::: check chk:inverses
1. $\begin{bmatrix} 4 & 7 \\ 1 & 2 \end{bmatrix}$ matrisinin tersini @eq:inverse-two ile bulun ve kontrol edin.
2. Hangi $t$ sayıları için $\begin{bmatrix} 1 & t \\ t & 4 \end{bmatrix}$ tekildir?
3. $A^2 = I$ ise $A^{-1}$ nedir? $A^2 = I$ olan, $\pm I$'dan farklı bir matris verin.
:::
