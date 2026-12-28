---
title: Normal denklemler
source: content/A1-linear-algebra/11-least-squares/02-normal-equations.md
source_hash: "cc8aead1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:lsq-opening içinde artığı, $C(A)$ düzleminin bir normal vektöründen bulduk. @eq:lsq-four-points içindeki dört nokta için sütun uzayı $\mathbb{R}^4$ içinde bir düzlemdir ve ortogonal tümleyeni de bir düzlemdir, bu yüzden kullanılacak tek bir normal vektör yoktur. Her $A$ için işleyen bir yola ihtiyacımız var. Artık, $A$'nın her sütununa ortogonal olmalıdır ve bu koşullar $\hat{\mathbf{x}}$ için $n$ tane doğrusal denklemdir.

## Denklemler

$A$'nın sütunları, $A^{\mathsf T}$'nin satırlarıdır. Bu yüzden $\mathbb{R}^m$ içindeki bir $\mathbf{r}$ vektörü için $A^{\mathsf T}\mathbf{r}$'nin $j$. elemanı, $j$. sütunun $\mathbf{r}$ ile iç çarpımı olan $\mathbf{a}_j \cdot \mathbf{r}$'dir. Dolayısıyla $\mathbf{r}$ ancak ve ancak $A^{\mathsf T}\mathbf{r} = \mathbf{0}$ ise her sütuna, dolayısıyla bütün $C(A)$'ya ortogonaldir. Bu, @prop:fundamental-orthogonality içindeki $C(A)^{\perp} = N(A^{\mathsf T})$ eşitliğidir.

::: theorem thm:normal-equations (Normal denklemler)
$A$ bir $m \times n$ matris ve $\mathbf{b}$, $\mathbb{R}^m$ içinde bir vektör olsun. $\mathbb{R}^n$ içindeki bir $\hat{\mathbf{x}}$ vektörü, ancak ve ancak şu eşitlik sağlandığında $A\mathbf{x} = \mathbf{b}$ için bir en küçük kareler çözümüdür:
$$ A^{\mathsf T}A\,\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b} . $$ {#eq:lsq-normal-equations}
:::

::: proof
@prop:lsq-projection gereğince $\hat{\mathbf{x}}$ ancak ve ancak $A\hat{\mathbf{x}}$, $\mathbf{b}$'nin $C(A)$ üzerindeki $\mathbf{p}$ ortogonal izdüşümü ise bir en küçük kareler çözümüdür. $A\hat{\mathbf{x}}$ vektörü her zaman $C(A)$ içindedir. Bu yüzden @def:orthogonal-projection ve izdüşümün tekliği gereğince $A\hat{\mathbf{x}} = \mathbf{p}$ eşitliği ancak ve ancak $\mathbf{b} - A\hat{\mathbf{x}}$ vektörü $C(A)^{\perp}$ içinde olduğunda sağlanır. Yukarıdaki açıklama gereğince bu, ancak ve ancak $A^{\mathsf T}(\mathbf{b} - A\hat{\mathbf{x}}) = \mathbf{0}$ ise doğrudur ve bu eşitlik @eq:lsq-normal-equations denklemidir.
:::

::: lean thm:normal-equations
:::

::: definition def:normal-equations (Normal denklemler)
$m \times n$ bir $A$ matrisi ve $\mathbb{R}^m$ içinde bir $\mathbf{b}$ vektörü için, $n \times n$ boyutundaki $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{b}$ sistemine $A\mathbf{x} = \mathbf{b}$ sisteminin **normal denklemler**i (normal equations) denir.
:::

::: lean def:normal-equations
:::

Ad, artığın sütun uzayına normal, yani ortogonal olduğunu söyler. Aynı denklemler @eq:orth-normal-equations içinde, bir izdüşümün katsayıları için denklemler olarak görünmüştü. Bunları $A\mathbf{x} = \mathbf{b}$ denkleminden elde etmek için iki tarafı soldan $A^{\mathsf T}$ ile çarpın. Yeni sistem karedir ve aşağıdaki @thm:least-squares-unique, $A\mathbf{x} = \mathbf{b}$'nin çözümü olmasa bile bu sistemin her zaman bir çözümü olduğunu gösterir.

::: example ex:lsq-normal-opening (Açılış örneği yeniden)
Sütunları $(1, 1, 0)$ ve $(0, 1, 1)$ olan $A$ ve $\mathbf{b} = (1, 0, 0)$ için
$$ A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} . $$
$2x_1 + x_2 = 1$, $x_1 + 2x_2 = 0$ sistemi $x_1 = -2x_2$ verir, sonra $-3x_2 = 1$ olur. Böylece @ex:lsq-opening içindeki gibi $\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$ bulunur. $\mathbf{r} = (\tfrac13, -\tfrac13, \tfrac13)$ artığı için $A^{\mathsf T}\mathbf{r} = (\tfrac13 - \tfrac13, -\tfrac13 + \tfrac13) = \mathbf{0}$ sağlanır.
:::

::: example ex:lsq-normal-line (Dört nokta)
@eq:lsq-four-points içindeki dört nokta için
$$ A^{\mathsf T}A = \begin{bmatrix} 4 & 6 \\ 6 & 14 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 1 + 2 + 2 + 4 \\ 0 + 2 + 4 + 12 \end{bmatrix} = \begin{bmatrix} 9 \\ 18 \end{bmatrix} . $$
$A^{\mathsf T}A$'nın elemanları nokta sayısı olan $4$, $\sum t_i = 6$ ve $\sum t_i^2 = 14$'tür. İkinci denklem $6c + 14d = 18$'den birinci denklem $4c + 6d = 9$'un $\tfrac32$ katını çıkarın: $5d = 4.5$ bulursunuz. Böylece $d = 0.9$ ve $c = (9 - 5.4)/4 = 0.9$ olur ve en iyi doğru $y = 0.9 + 0.9t$'dir. @sec:fitting bunu çizer.
:::

Normal denklemleri analizle de bulabilirsiniz. $E(\mathbf{x}) = \lVert \mathbf{b} - A\mathbf{x} \rVert^2$ kareler toplamı, $x_1, \dots, x_n$ değişkenlerinde 2. dereceden bir polinomdur ve en küçük değerinde her kısmi türev 0'dır. $x_j$'ye göre türev $-2\,\mathbf{a}_j \cdot (\mathbf{b} - A\mathbf{x})$'tir, bu yüzden koşullar yine $A^{\mathsf T}(\mathbf{b} - A\mathbf{x}) = \mathbf{0}$ olur. Analiz bu koşulların gerekli olduğunu gösterir. @thm:best-approximation ile gelen geometri daha fazlasını gösterir: her çözüm yalnızca bir durağan nokta değildir, en küçük değeri verir.

## Çözümün tek olduğu durum

Normal denklemlerin, @ex:lsq-not-unique içindeki gibi birçok çözümü olabilir. Bunun olup olmadığı yalnızca $A$'nın sütunlarına bağlıdır.

::: theorem thm:ata-invertible ($A^{\mathsf T}A$'nın rankı)
$A$ bir $m \times n$ matris olsun. O zaman $N(A^{\mathsf T}A) = N(A)$ ve $\operatorname{rank}(A^{\mathsf T}A) = \operatorname{rank} A$ olur. $n \times n$ boyutundaki $A^{\mathsf T}A$ matrisi ancak ve ancak $A$'nın sütunları doğrusal bağımsız ise tersinirdir.
:::

::: proof
$A\mathbf{x} = \mathbf{0}$ ise $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ olur. $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ ise
$$ 0 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x})^{\mathsf T}(A\mathbf{x}) = \lVert A\mathbf{x} \rVert^2 , $$
dolayısıyla $A\mathbf{x} = \mathbf{0}$ olur. Böylece @prop:orth-gram-invertible içindeki gibi $N(A^{\mathsf T}A) = N(A)$ bulunur. İki matrisin de $n$ sütunu vardır, bu yüzden @thm:rank-nullity gereğince rankları, $n$ eksi aynı sıfırlıktır. $A^{\mathsf T}A$ kare matrisi ancak ve ancak sıfır uzayı $\{\mathbf{0}\}$ ise, yani $N(A) = \{\mathbf{0}\}$ ise tersinirdir. @prop:independence-test gereğince bu, $A$'nın sütunlarının bağımsız olduğunu söyler.
:::

::: lean thm:ata-invertible
:::

::: theorem thm:least-squares-unique (En küçük kareler çözümlerinin kümesi)
$A$ bir $m \times n$ matris ve $\mathbf{b}$, $\mathbb{R}^m$ içinde bir vektör olsun. Normal denklemlerin her zaman bir çözümü vardır. $\hat{\mathbf{x}}$ bir çözümse, bütün en küçük kareler çözümlerinin kümesi $\hat{\mathbf{x}} + N(A)$'dır. $A$'nın sütunları bağımsızsa en küçük kareler çözümü tektir:
$$ \hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}, \qquad A\hat{\mathbf{x}} = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b} = \mathbf{p} . $$
:::

::: proof
@prop:lsq-projection gereğince bir en küçük kareler çözümü vardır ve @thm:normal-equations gereğince bu çözüm normal denklemleri sağlar. Şimdi $\hat{\mathbf{x}}$ bir çözüm olsun. Bir $\mathbf{x}$ vektörü ancak ve ancak $A^{\mathsf T}A(\mathbf{x} - \hat{\mathbf{x}}) = \mathbf{0}$ ise, yani @thm:ata-invertible gereğince $\mathbf{x} - \hat{\mathbf{x}}$ vektörü $N(A^{\mathsf T}A) = N(A)$ içinde ise bir başka çözümdür. Sütunlar bağımsızsa $N(A) = \{\mathbf{0}\}$ olur ve $A^{\mathsf T}A$ tersinirdir, bu da formülü verir. Son eşitlik @eq:orth-projection-matrix denklemidir.
:::

::: lean thm:least-squares-unique
:::

$P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ matrisi, @prop:orth-projection-matrix içindeki izdüşüm matrisidir. Teorem, en küçük kareler uydurmasının verdiği $A\hat{\mathbf{x}}$ vektörünün $P\mathbf{b}$ olduğunu ve artığın $(I - P)\mathbf{b}$ olduğunu söyler.

::: example ex:lsq-normal-dependent (Bağımlı sütunlar)
@ex:lsq-not-unique içinde sütunlar $(1, 1)$ ve $(1, 1)$, $\mathbf{b} = (1, 3)$'tür. Normal denklemler şunlardır:
$$ \begin{bmatrix} 2 & 2 \\ 2 & 2 \end{bmatrix}\mathbf{x} = \begin{bmatrix} 4 \\ 4 \end{bmatrix} , $$
ve çözümleri her $s$ için $(2, 0) + s(-1, 1)$'dir. Teoremin söylediği gibi $N(A)$ sıfır uzayı, $(-1, 1)$'den geçen doğrudur. Bu çözümler arasında uzunluğu en küçük olan $(1, 1)$'dir, çünkü $(-1, 1)$'e ortogonaldir. Bölüm 13, bu en kısa çözümü her $A$ için tekil değer ayrışımı ile bulur.
:::

::: example ex:lsq-through-origin (Orijinden geçen bir doğru)
$(t_1, y_1), \dots, (t_m, y_m)$ noktalarına, $t_i$'lerin en az biri $0$'dan farklı olmak üzere, $y = d\,t$ doğrusunu uydurun. Burada $A$, tek sütun olan $\mathbf{t} = (t_1, \dots, t_m)$ vektörüdür ve normal denklem $1 \times 1$ boyutundaki $(\mathbf{t} \cdot \mathbf{t})\,d = \mathbf{t} \cdot \mathbf{y}$ sistemidir. Böylece şu bulunur:
$$ \hat d = \frac{\mathbf{t} \cdot \mathbf{y}}{\mathbf{t} \cdot \mathbf{t}} = \frac{t_1 y_1 + \dots + t_m y_m}{t_1^2 + \dots + t_m^2} , $$
yani $\mathbf{y}$'nin $\mathbf{t}$'den geçen doğru üzerindeki izdüşümünün katsayısı. @eq:lsq-four-points içindeki dört nokta için $\hat d = 18/14 = 9/7$ bulunur.
:::

## Bir paralelotopun hacmi

$A^{\mathsf T}A$ matrisi, sütunların $\mathbf{a}_i \cdot \mathbf{a}_j$ iç çarpımlarını tutar, bu yüzden onların uzunluklarını ve açılarını bilir. Ayrıca gerdikleri kutunun hacmini de bilir. Bölüm 7'de $|\det A|$, $\mathbb{R}^n$ içindeki $n$ vektörün gerdiği hacmi ölçüyordu (@thm:det-volume). $m > n$ olmak üzere $\mathbb{R}^m$ içindeki $n$ vektör için kare matris yoktur ama $A^{\mathsf T}A$ karedir.

Ayrıtları $\mathbf{a}_1, \dots, \mathbf{a}_n$ olan paralelotopun $n$ boyutlu hacmi, tekrar tekrar taban çarpı yüksekliktir. 1 boyutlu hacmi $\lVert \mathbf{a}_1 \rVert$ uzunluğudur. Her yeni $\mathbf{a}_k$ ayrıtı hacmi kendi yüksekliğiyle çarpar; bu yükseklik, $\mathbf{a}_k$'nin $\mathbf{a}_1, \dots, \mathbf{a}_{k-1}$'e ortogonal olan $\mathbf{v}_k$ parçasının uzunluğudur. Gram-Schmidt yönteminde bu uzunluklar, $R$'nin $r_{kk} = \lVert \mathbf{v}_k \rVert$ köşegen elemanlarıdır (@thm:gram-schmidt). Böylece hacim $r_{11} r_{22} \cdots r_{nn}$ olur.

::: proposition prop:lsq-gram-determinant ($A^{\mathsf T}A$'dan hacim)
$A$, sütunları bağımsız $\mathbf{a}_1, \dots, \mathbf{a}_n$ vektörleri olan bir $m \times n$ matris olsun. O zaman $\det(A^{\mathsf T}A) > 0$ olur ve $\sqrt{\det(A^{\mathsf T}A)}$, ayrıtları $\mathbf{a}_1, \dots, \mathbf{a}_n$ olan paralelotopun $n$ boyutlu hacmidir, yani $r_{11} \cdots r_{nn}$'dir. $m = n$ iken bu, $|\det A|$'dır.
:::

::: proof
@thm:qr içindeki gibi $A = QR$ yazın. $Q$'nun sütunları ortonormaldir, bu yüzden $Q^{\mathsf T}Q = I$ olur ve şu eşitlik çıkar:
$$ A^{\mathsf T}A = R^{\mathsf T}Q^{\mathsf T}QR = R^{\mathsf T}R . $$
@thm:det-product ve @prop:det-transpose gereğince $\det(A^{\mathsf T}A) = (\det R)^2$'dir. $R$ üst üçgen bir matristir, bu yüzden $\det R = r_{11} \cdots r_{nn} > 0$ olur. $m = n$ iken $\det(A^{\mathsf T}A) = \det(A^{\mathsf T})\det A = (\det A)^2$'dir.
:::

::: lean prop:lsq-gram-determinant
:::

İki vektör için determinant $\lVert \mathbf{a}_1 \rVert^2 \lVert \mathbf{a}_2 \rVert^2 - (\mathbf{a}_1 \cdot \mathbf{a}_2)^2 = \lVert \mathbf{a}_1 \rVert^2 \lVert \mathbf{a}_2 \rVert^2 \sin^2\theta$'dır; bu, $\lVert \mathbf{a}_1 \rVert$ tabanı ile $\lVert \mathbf{a}_2 \rVert \sin\theta$ yüksekliğinin çarpımının karesidir.

::: example ex:lsq-area (Açılıştaki düzlemin alanı)
$(1, 1, 0)$ ve $(0, 1, 1)$ sütunları için $\det(A^{\mathsf T}A) = 2 \cdot 2 - 1 \cdot 1 = 3$'tür. Böylece gerdikleri paralelkenarın alanı $\sqrt3$'tür. Bölüm 1'deki vektörel çarpım da aynı sonucu verir: $(1, 1, 0) \times (0, 1, 1) = (1, -1, 1)$ vektörünün uzunluğu $\sqrt3$'tür. Vektörel çarpım yalnızca $\mathbb{R}^3$ içinde işler, ama $\sqrt{\det(A^{\mathsf T}A)}$ her $\mathbb{R}^m$ içinde işler.
:::

::: pitfall pit:lsq-no-inverse
$A$ kare değilken $(A^{\mathsf T}A)^{-1} = A^{-1}(A^{\mathsf T})^{-1}$ yazmayın. Kare olmayan bir matrisin tersi yoktur ve $(BC)^{-1} = C^{-1}B^{-1}$ kuralı, kare ve tersinir çarpanlar ister. Yine de uygularsanız hiçbir anlamı olmayan $\hat{\mathbf{x}} = A^{-1}\mathbf{b}$ sonucunu bulursunuz. $A$ kare ve tersinir olduğunda kural geçerlidir ve o zaman $\hat{\mathbf{x}} = A^{-1}\mathbf{b}$, artığı $\mathbf{0}$ olan olağan çözümdür.
:::

::: pitfall pit:lsq-normal-accuracy
Normal denklemler kesin aritmetikte doğrudur, ama $A^{\mathsf T}A$'yı oluşturan bir bilgisayar basamaklarının yarısını kaybedebilir. @sec:least-squares-qr bunun nasıl olduğunu ve QR ayrışımının bundan nasıl kaçındığını gösterir.
:::

::: check chk:normal-equations
1. $x_1 = 1$, $x_2 = 1$, $x_1 + x_2 = 0$ için normal denklemleri yazın ve çözün.
2. Her $A$ matrisi için $A^{\mathsf T}A$'nın simetrik olduğunu gösterin.
3. $5 \times 3$ boyutunda bir $A$ matrisinin rankı 2'dir. $A\mathbf{x} = \mathbf{b}$'nin en küçük kareler çözümleri kümesinin boyutu kaçtır?
4. $\mathbb{R}^4$ içinde ayrıtları $(1, 1, 1, 1)$ ve $(1, 0, 0, 1)$ olan paralelkenarın alanını bulun.
:::
