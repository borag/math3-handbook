---
title: Çözümler
source: content/A1-linear-algebra/04-spaces/solutions.md
source_hash: "671d8301"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:axioms
1. $y = 2x$ doğrusu kapalıdır: $(a, 2a) + (b, 2b) = (a + b, 2(a + b))$ ve $c(a, 2a) = (ca, 2(ca))$. $y = 2x + 1$ doğrusu kapalı değildir: $(0, 1) + (0, 1) = (0, 2)$ doğrunun dışındadır, $0(0, 1) = (0, 0)$ da öyle.
2. Kural 1 ve 4'e göre $(-\mathbf{v}) + \mathbf{v} = \mathbf{v} + (-\mathbf{v}) = \mathbf{0}$. Yani $\mathbf{v}$, $-\mathbf{v}$ ile toplanınca $\mathbf{0}$ verir. @prop:zero-unique önermesinin 2. maddesini $-\mathbf{v}$ vektörüne uygularsak $\mathbf{v} = -(-\mathbf{v})$ bulunur.
3. Kural 1, 2, 5, 6 ve 7 geçerlidir. Her $(x, y) \oplus \mathbf{z}$ toplamının ikinci elemanı 0'dır, bu yüzden $y \neq 0$ iken sıfır vektörü yoktur: kural 3 ve 4 sağlanmaz. Kural 8 de sağlanmaz: $(1 + 1)(0, 1) = (0, 2)$ iken $1(0, 1) \oplus 1(0, 1) = (0, 0)$.
:::

::: answer chk:examples
1. $2 - 2x + 2x^3 - 3x + 3x^2 = 2 - 5x + 3x^2 + 2x^3$, katsayılar $(2, -5, 3, 2)$.
2. $\{a, b\}$ üzerindeki bir fonksiyon, değerlerinin $(f(a), f(b))$ ikilisidir ve işlemler her değere ayrı ayrı etki eder. Yani $\mathcal{F}(S)$, kılık değiştirmiş bir $\mathbb{R}^2$'dir.
3. $\alpha$ ve $\beta$ ağırlıklarıyla ilk iki terim $0\alpha + 2\beta = 1$ ve $\alpha + \beta = 3$ verir, buradan $\beta = \tfrac12$ ve $\alpha = \tfrac52$ bulunur. İki taraf da @eq:fibonacci-rule kuralına uyar ve ilk iki terimde aynıdır, bu yüzden bütün terimlerde aynıdır.
:::

::: answer chk:subspaces
1. $x + y + z = 0$ düzlemi bir alt uzaydır; $\begin{bmatrix} 1 & 1 & 1 \end{bmatrix}$ matrisinin sıfır uzayıdır. $x + y + z = 1$ düzlemi $\mathbf{0}$'ı içermez. $xyz = 0$ kümesi $(1, 1, 0)$ ve $(0, 0, 1)$'i içerir ama toplamları $(1, 1, 1)$'i içermez.
2. Evet. Sıfır matrisinin izi 0'dır, $A + B$'nin izi $\operatorname{tr} A + \operatorname{tr} B$, $cA$'nın izi $c \operatorname{tr} A$'dır.
3. $p(0) = p(1)$ koşulu $p(0) - p(1) = 0$ homojen denklemidir, bu yüzden bir alt uzay verir. $p(0) = 1$ koşulu vermez: sıfır polinomu bu koşulu sağlamaz.
:::

::: answer chk:span
1. $a(1, 0, 1) + b(0, 1, 1) = (a, b, a + b)$. $a = 1$ ve $b = 2$ için bu $(1, 2, 3)$ olur, yani evet.
2. Evet. $a(1 + x) + b(1 - x) = (a + b) + (a - b)x$ ifadesi, $a = \tfrac12(c_0 + c_1)$ ve $b = \tfrac12(c_0 - c_1)$ için $c_0 + c_1x$'e eşittir. Özel olarak $x = \tfrac12(1 + x) - \tfrac12(1 - x)$.
3. Doğrusal bileşimler $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$ biçimindedir, yani üç matris $2 \times 2$ simetrik matrisleri gerer.
:::

::: answer chk:column-null
1. $N(A)$, $\operatorname{span}((-1, 1))$ doğrusudur, yani $y = -x$. $C(A)$ ise $\operatorname{span}((1, 1))$ doğrusudur, yani $y = x$.
2. $A\mathbf{x} = \mathbf{0}$ için $\mathbf{x} = A^{-1}\mathbf{0} = \mathbf{0}$ olduğundan $N(A) = \{\mathbf{0}\}$. Her $\mathbf{b}$ için $\mathbf{x} = A^{-1}\mathbf{b}$, $A\mathbf{x} = \mathbf{b}$ denklemini çözdüğünden $C(A) = \mathbb{R}^n$.
3. Hayır: $2 - 3 + 4 = 3 \neq 0$.
:::

::: answer chk:sums
1. $x$ ekseni $z = 0$ düzlemindedir. Yani $U + W = W$ ve $U \cap W = U$. $U \cap W \neq \{\mathbf{0}\}$ olduğundan toplam direkt değildir.
2. Her $p$, $p(0) + (p - p(0))$ biçimindedir: bir sabit ile 0'daki değeri 0 olan bir polinomun toplamı. 0'da değeri 0 olan bir sabit $c$ sıfır polinomudur, bu yüzden $U \cap W = \{0\}$ ve $\mathcal{P}_2 = U \oplus W$.
3. $x = 3$, $y = 1$ için $(3, 1) = (x - y)(1, 0) + y(1, 1)$: parçalar $(2, 0)$ ve $(1, 1)$'dir.
:::

::: answer chk:fields
1. $(1, 1, 0) + (0, 1, 1) = (1, 0, 1)$ ve $(1, 0, 1) + (1, 0, 1) = (0, 0, 0)$.
2. $\{000, 111\}$ bir alt uzaydır: $000$'ı içerir ve $111 + 111 = 000$. $\{000, 100, 010\}$ kümesi alt uzay değildir, çünkü $100 + 010 = 110$ kümede yoktur.
3. Veri 3, 5, 6, 7. yerlere $0, 0, 0, 1$ olarak gider ve $c_1 = c_2 = c_4 = 1$ olur, bu yüzden kod kelimesi $1101001$'dir. 2. bit değişirse alınan $1001001$ kelimesinin 1'leri 1, 4, 7. yerlerdedir ve sendrom 1., 4. ve 7. sütunların toplamıdır, yani $(0, 1, 0)$, yani 2 sayısı.
:::

## Alıştırmalar

::: solution exr:which-subspaces
1. Alt uzaydır: $\begin{bmatrix} 1 & -2 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ matrisinin sıfır uzayıdır, yani $(2, 1, 0)$ ile gerilen doğrudur.
2. Alt uzay değildir. $y = x$ ve $y = -x$ doğrularının birleşimidir ve $(1, 1) + (1, -1) = (2, 0)$ ikisinde de değildir. Koşul 2 sağlanmaz.
3. Alt uzaydır: $\begin{bmatrix} 1 & -1 & 3 \end{bmatrix}$ matrisinin sıfır uzayı.
4. Alt uzay değildir. $(1, 0)$ ve $(0, -1)$'i içerir ama $(1, -1)$'i içermez. Koşul 2 sağlanmaz; koşul 1 ve 3 sağlanır.
5. Alt uzaydır. Her koşul katsayılarda homojen bir doğrusal denklemdir, bu yüzden her biri bir alt uzay verir ve küme bunların kesişimidir (@prop:sum-intersection).
:::

::: solution exr:span-membership
1. $a(1, 0, 1) + b(1, 1, 2) = (a + b, b, a + 2b)$. $(3, 1, 5)$ için ilk iki eleman $b = 1$, $a = 2$ verir ve o zaman $a + 2b = 4 \neq 5$, yani germede değildir. $(1, 2, 3)$ için $b = 2$, $a = -1$ ve $a + 2b = 3$: germededir, $-(1, 0, 1) + 2(1, 1, 2)$ olarak.
2. $a(1 + x) + b(x - x^2) + c(1 + x^2) = (a + c) + (a + b)x + (c - b)x^2$. $a + c = 2$, $a + b = 3$, $c - b = -1$ denklemlerinin çözümleri her $t$ için $a = t$, $b = 3 - t$, $c = 2 - t$'dir. Yani polinom germededir, örneğin $t = 0$ ile $3(x - x^2) + 2(1 + x^2)$ olarak. Ağırlıklar tek değildir, çünkü $1 + x^2 = (1 + x) - (x - x^2)$; Bölüm 5 bunu inceler.
3. $(x, y) = \tfrac12(x + y)(1, 1) + \tfrac12(x - y)(1, -1)$.
:::

::: solution exr:axioms-check
1. Toplama, sıfır ve negatifler $\mathbb{R}^2$'ninkilerdir, bu yüzden kural 1-4 geçerlidir; $1 \ge 0$ olduğundan kural 5 de geçerlidir. Kural 7 geçerlidir: $c < 0$ iken iki taraf da $\mathbf{0}$'dır. Kural 6 sağlanmaz: $((-1)(-1)) \odot \mathbf{v} = \mathbf{v}$ ama $(-1) \odot ((-1) \odot \mathbf{v}) = \mathbf{0}$. Kural 8 sağlanmaz: $(1 + (-1)) \odot \mathbf{v} = \mathbf{0}$ ama $1 \odot \mathbf{v} + (-1) \odot \mathbf{v} = \mathbf{v}$.
2. $x \oplus 1 = x$ olduğundan sıfır vektörü 1'dir ve $x \oplus (1/x) = 1$ olduğundan $x$'in negatifi $1/x$'tir. Pozitif sayıların $xy$ toplamı ve $x^c$ kuvveti pozitiftir. Sekiz kural $xy = yx$, $(xy)z = x(yz)$, $x \cdot 1 = x$, $x \cdot (1/x) = 1$, $x^1 = x$, $x^{cd} = (x^d)^c$, $(xy)^c = x^cy^c$ ve $x^{c+d} = x^cx^d$ kurallarıdır. Hepsi geçerlidir, bu yüzden $V$ bir vektör uzayıdır.
3. $x \oplus (-1) = x$ olduğundan sıfır vektörü $-1$'dir ve $x$'in negatifi $-x - 2$'dir. $\varphi(x) = x + 1$ olsun. O zaman $\varphi(x \oplus y) = \varphi(x) + \varphi(y)$ ve $\varphi(c \odot x) = c\varphi(x)$, yani yeni işlemler 1 kaydırıldıktan sonra olağan işlemlerdir. Her kural gerçek sayılardaki aynı kuraldan çıkar; örneğin $(c + d) \odot x = (c + d)x + c + d - 1 = (c \odot x) \oplus (d \odot x)$. Yani bir vektör uzayıdır.
:::

::: solution exr:null-column-small
1. $\operatorname{rref}(A) = \begin{bmatrix} 1 & 2 \\ 0 & 0 \end{bmatrix}$ ve $\mathbf{s} = (-2, 1)$. $C(A)$, $(1, 3)$'ten geçen doğrudur ve denklemi $3b_1 - b_2 = 0$'dır.
2. $A$ zaten indirgenmiştir, $x_3$ serbesttir ve $\mathbf{s} = (1, -2, 1)$. İki pivot vardır, bu yüzden $C(A) = \mathbb{R}^2$ ve denklem yoktur.
3. İki sütunda da pivot vardır, bu yüzden $N(A) = \{\mathbf{0}\}$ ve temel çözüm yoktur. $[A \mid \mathbf{b}]$ üzerinde yok etme son satırı $0 = b_1 - 2b_2 + b_3$ olarak bırakır, bu da $C(A)$ düzleminin denklemidir.
:::

::: solution exr:f2-arithmetic
1. $(1, 0, 1, 1) + (1, 1, 0, 1) = (0, 1, 1, 0)$. Germe $\{0000, 1100, 0110, 1010\}$ kümesidir.
2. Toplama: $0 + a = a$, $1 + 1 = 2$, $1 + 2 = 0$, $2 + 2 = 1$. Çarpma: $0a = 0$, $1a = a$, $2 \cdot 2 = 1$. Tersler $1^{-1} = 1$ ve $2^{-1} = 2$'dir. Diğer kurallar geçerlidir, çünkü tam sayılarda geçerlidirler ve bir toplamın ya da çarpımın kalanı, $\mathbb{F}_2$'de olduğu gibi, yalnızca kalanlara bağlıdır.
3. $3^2 = 9$ vektör. Orijinden geçen her doğru, sıfırdan farklı iki vektör içeren $\{\mathbf{0}, \mathbf{v}, 2\mathbf{v}\}$ kümesidir ve sıfırdan farklı 8 vektör $8/2 = 4$ doğruya ayrılır.
:::

::: solution exr:sum-intersection-small
1. $(x, y, z) = (x, y - z, 0) + z(0, 1, 1)$, yani $U + W = \mathbb{R}^3$. $U$'nun $t(0, 1, 1)$ vektöründe $t = 0$ olur, bu yüzden $U \cap W = \{\mathbf{0}\}$ ve $\mathbb{R}^3 = U \oplus W$.
2. $W'$, $x - y + z = 0$ düzlemidir. $U$'yu ve $(0, 1, 1)$'i içerdiği için $U + W' = \mathbb{R}^3$. $U \cap W'$, $z = 0$ ve $x = y$ ile verilir, yani $(1, 1, 0)$ ile gerilen doğrudur. Bu toplam direkt değildir.
:::

::: solution exr:null-column-space
1. $R_2 \to R_2 - 2R_1$, $R_3 \to R_3 - 3R_1$ ve $R_3 \to R_3 - R_2$ işlemleri $\operatorname{rref}(A) = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 0 & 0 & 1 & -2 \\ 0 & 0 & 0 & 0 \end{bmatrix}$ verir. Temel çözümler $\mathbf{s}_1 = (-2, 1, 0, 0)$ ve $\mathbf{s}_2 = (-3, 0, 2, 1)$'dir ve $N(A) = \operatorname{span}(\mathbf{s}_1, \mathbf{s}_2)$.
2. $C(A) = \operatorname{span}((1, 2, 3), (0, 1, 1))$, yani pivot sütunlarıdır. Aynı adımlar $[A \mid \mathbf{b}]$ üzerinde $0 = -b_1 - b_2 + b_3$ bırakır, bu yüzden $C(A)$, $b_1 + b_2 - b_3 = 0$ düzlemidir.
3. $(1, 3, 4)$ koşulu sağlar, çünkü $1 + 3 - 4 = 0$; $(1, 3, 5)$ sağlamaz. $(1, 3, 4)$ için indirgenmiş genişletilmiş matrisin son sütunu $(1, 1, 0)$'dır, bu yüzden algoritma $\mathbf{x} = (1, 0, 1, 0)$ verir ve $A\mathbf{x} = \mathbf{a}_1 + \mathbf{a}_3 = (1, 3, 4)$. Bütün çözümler $(1, 0, 1, 0) + c_1\mathbf{s}_1 + c_2\mathbf{s}_2$'dir.
:::

::: solution exr:recurrence-subspace
1. Sıfır dizisi kurala uyar. $\mathbf{a}$ ve $\mathbf{b}$ kurala uyarsa $a_{k+2} + b_{k+2} = (a_{k+1} + b_{k+1}) + 2(a_k + b_k)$ ve $ca_{k+2} = ca_{k+1} + 2ca_k$ olur. Yani $W$, @thm:subspace-test teoremine göre bir alt uzaydır.
2. $(1, r, r^2, \dots)$ için kural $r^{k+2} = r^{k+1} + 2r^k$ biçimindedir. $k = 0$ için bu $r^2 = r + 2$ olur, yani $r = 2$ ya da $r = -1$ ve sonra her denklem ilk denklemin $r^k$ katıdır.
3. $W$'nin bir dizisi $a_0$ ve $a_1$ ile belirlenir, çünkü kural diğer terimleri tek tek verir. $\alpha(2^k) + \beta((-1)^k)$ bileşiminde $a_0 = \alpha + \beta = 0$ ve $a_1 = 2\alpha - \beta = 3$ olur, yani $\alpha = 1$ ve $\beta = -1$. Dolayısıyla $a_k = 2^k - (-1)^k$ ve bu $0, 3, 3, 9, 15, \dots$ verir.
:::

::: solution exr:matrix-subspaces
$E_{ij}$, $(i, j)$ yerinde 1 ve başka her yerde 0 olan matris olsun.

1. Alt uzaydır, $E_{11}$, $E_{12} + E_{21}$ ve $E_{22}$ ile gerilir.
2. Alt uzaydır, çünkü iz toplamları ve katları korur. $E_{11} - E_{22}$, $E_{12}$ ve $E_{21}$ ile gerilir.
3. Alt uzaydır, $E_{11}$, $E_{12}$ ve $E_{22}$ ile gerilir.
4. Alt uzay değildir: sıfır matrisi tersinir değildir.
5. Alt uzay değildir: $E_{12}^2 = 0$ ve $E_{21}^2 = 0$ ama $(E_{12} + E_{21})^2 = I$.
6. Alt uzaydır: $AB = BA$ ve $A'B = BA'$ ise $(A + A')B = B(A + A')$ ve $(cA)B = B(cA)$. $B = I + E_{12}$ ile koşul $AE_{12} = E_{12}A$ olur, yani $\begin{bmatrix} 0 & a_{11} \\ 0 & a_{21} \end{bmatrix} = \begin{bmatrix} a_{21} & a_{22} \\ 0 & 0 \end{bmatrix}$. Böylece $a_{21} = 0$ ve $a_{11} = a_{22}$ olur ve alt uzay $I$ ve $E_{12}$ ile gerilir.
:::

::: solution exr:function-subspaces
1. Alt uzaydır: 0 noktasında $0 + 0 = 0$ ve $c \cdot 0 = 0$.
2. Alt uzay değildir: sıfır fonksiyonu koşulu sağlamaz.
3. Alt uzaydır: koşul doğrusaldır ve sıfır fonksiyonu ona uyar.
4. Alt uzay değildir: 1 sabiti kümededir ama $-1$ katı kümede değildir.
5. Alt uzaydır: toplam yalnızca $f$ ya da $g$'nin sıfırdan farklı olduğu noktalarda sıfırdan farklıdır ve bunlar sonlu sayıdadır.
6. Alt uzay değildir: 1 sabiti kümededir ama $2$ katı kümede değildir.
:::

::: solution exr:even-odd
1. $f$'nin çift kısmı $2x^2 + 5$, tek kısmı $x^3 - x$'tir. $g$ için $g(-x) = 1/(1 + x)$, bu yüzden çift kısım $\tfrac12\left(\frac{1}{1 - x} + \frac{1}{1 + x}\right) = \frac{1}{1 - x^2}$ ve tek kısım $\frac{x}{1 - x^2}$'dir.
2. $p = a_0 + a_1x + \dots + a_nx^n$ için $p(x) - p(-x) = 2\sum_{k \text{ tek}} a_kx^k$. Yani $p$ ancak ve ancak tek kuvvetlerinin katsayıları 0 ise çifttir ve o zaman çift kuvvetlerin bir bileşimidir. Aynı biçimde tek polinomlar tek kuvvetlerin bileşimleridir. Yalnızca 0 her ikisidir ve $p$, çift terimleriyle tek terimlerinin toplamıdır, bu yüzden $\mathcal{P}_n$ direkt toplamdır.
3. İki küme $N(P - I)$ ve $N(P + I)$'dir, bu yüzden alt uzaydırlar. Her $\mathbf{v}$, $\tfrac12(\mathbf{v} + P\mathbf{v}) + \tfrac12(\mathbf{v} - P\mathbf{v})$ biçimindedir ve $P^2 = I$ olduğundan $P$ ilk parçayı korur, ikincisinin işaretini değiştirir. $P\mathbf{v} = \mathbf{v} = -\mathbf{v}$ olan vektör $\mathbf{0}$'dır. $(1, 2, 3, 4)$ için parçalar $(2.5, 2.5, 2.5, 2.5)$ ve $(-1.5, -0.5, 0.5, 1.5)$'tir.
:::

::: solution exr:negatives-from-axioms
1. $c\mathbf{v} = \mathbf{0}$ ve $c \neq 0$ olsun. O zaman kural 5 ve 6 ile @prop:scalar-rules önermesine göre $\mathbf{v} = 1\mathbf{v} = (c^{-1}c)\mathbf{v} = c^{-1}(c\mathbf{v}) = c^{-1}\mathbf{0} = \mathbf{0}$.
2. Kural 8 ve @prop:scalar-rules önermesine göre $c\mathbf{v} + (-c)\mathbf{v} = (c + (-c))\mathbf{v} = 0\mathbf{v} = \mathbf{0}$, bu yüzden @prop:zero-unique önermesinin 2. maddesine göre $(-c)\mathbf{v} = -(c\mathbf{v})$. Kural 7 ve 4'e göre $c\mathbf{v} + c(-\mathbf{v}) = c(\mathbf{v} + (-\mathbf{v})) = c\mathbf{0} = \mathbf{0}$, bu yüzden $c(-\mathbf{v}) = -(c\mathbf{v})$ de geçerlidir.
3. İki tarafın sağına $-\mathbf{w}$ ekleyin. Kural 2, 4 ve 3'e göre sol taraf $\mathbf{u} + (\mathbf{w} + (-\mathbf{w})) = \mathbf{u} + \mathbf{0} = \mathbf{u}$ olur ve sağ taraf $\mathbf{v}$ olur.
4. $c\mathbf{v} = d\mathbf{v}$ eşitliğinin iki tarafına $-(d\mathbf{v}) = (-d)\mathbf{v}$ ekleyin: kural 8'e göre $(c - d)\mathbf{v} = \mathbf{0}$. $\mathbf{v} \neq \mathbf{0}$ olduğundan 1. madde $c - d = 0$ verir.
:::

::: hint exr:union-of-two
1\. madde için iki alt uzaydan hiçbirinin ötekini içermediğini varsayın ve $U$'da olup $W$'de olmayan bir $\mathbf{u}$, $W$'de olup $U$'da olmayan bir $\mathbf{w}$ alın. $\mathbf{u} + \mathbf{w}$ nerede olabilir? $U$'da olsaydı, $\mathbf{w} = (\mathbf{u} + \mathbf{w}) - \mathbf{u}$ de $U$'da olurdu. 2. madde için $V$'nin kendisi bir alt uzaydır, bu yüzden 1. madde uygulanır. 3. madde için @prop:sum-intersection önermesini kullanın. Lean kütüphanesi 1. ve 2. maddeyi `Math3.A1.union_isSubspace_iff` ve `Math3.A1.union_ne_univ` olarak ispatlar.
:::

::: hint exr:hamming-distance
1\. madde için $\mathbf{u} + \mathbf{v}$'nin bir yeri ancak ve ancak iki kelime orada farklıysa 1'dir. 2. madde için ağırlığı 1 olan bir $\mathbf{e}_j$ kelimesinde $H\mathbf{e}_j$, $j$. sütuna eşittir ve bu sıfır değildir; ağırlığı 2 olan bir $\mathbf{e}_i + \mathbf{e}_j$ kelimesi iki farklı sütunun toplamını verir. 3. madde için iki kod kelimesinin toplamı bir kod kelimesidir, çünkü kod bir alt uzaydır. 0, 3, 4 ve 7 ağırlıklı kod kelimelerinin sayıları sırasıyla 1, 7, 7 ve 1'dir.
:::

::: hint exr:same-null-space
1\. madde için $EA\mathbf{x} = \mathbf{0}$ eşitliğini $E^{-1}$ ile çarpın ve Bölüm 3'ten, elemanter matrislerin bir $E$ çarpımı için $\operatorname{rref}(A) = EA$ olduğunu hatırlayın. 2. madde için $AB\mathbf{x} = A(B\mathbf{x})$. 3. madde için 2. maddeyi $(AB)B^{-1}$ çarpımına uygulayın ve $A = I$ ile $B = 0$'ı deneyin. 4. madde için $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$ eşitliği $\lVert A\mathbf{x} \rVert^2 = 0$ verir.
:::

::: hint exr:subspaces-of-plane
1\. madde için @thm:subspace-test teoreminin 3. koşulunu kullanın. 2. madde için sütunları $\mathbf{v}$ ve $\mathbf{w}$ olan matris tersinirdir, bu yüzden her $\mathbf{b}$, $\mathbf{v}$ ve $\mathbf{w}$'nin bir bileşimidir ve bu bileşim $S$'dedir.
:::

::: hint exr:finite-union
$k$ üzerinde tümevarım kullanın. $k + 1$ tane $\mathbf{w} + t\mathbf{u}$ vektöründen ikisi, örneğin $\mathbf{w} + t\mathbf{u}$ ve $\mathbf{w} + t'\mathbf{u}$, aynı $U_i$'de yer alırsa farkları $(t - t')\mathbf{u}$ da orada yer alır, bu yüzden $\mathbf{u}$ vektörü $U_i$ içindedir ve sonra $\mathbf{w}$ da $U_i$ içindedir. $i = 1$ için ilk olgu sağlanmaz, $i \ge 2$ için ikincisi sağlanmaz. İspat $k + 1$ farklı skaler ister ve $\mathbb{F}_2$'de yalnızca iki tane vardır. $F^2$'de orijinden geçen her doğru sıfırdan farklı $q^2 - 1$ vektörün $q - 1$ tanesini içerir ve sıfırdan farklı her vektör tek bir doğru üzerindedir.
:::

::: hint exr:fibonacci-space
2\. madde için sayılar $r^2 = r + 1$ denkleminin kökleri olan $\varphi$ ve $\psi$'dir ve ağırlıklar $F_0 = 0$ ve $F_1 = 1$'den gelir. 3. madde için bir `float64` yaklaşık 16 anlamlı basamak tutar. Hesaplanan $\varphi^k / \sqrt5$ değerinin bağıl hatası $10^{-16}$ civarında kalır, bu yüzden mutlak hatası $F_k$ ile birlikte büyür ve $F_k$ yaklaşık 15 basamaklı olduğunda $\tfrac12$'yi aşar. Olağan kütüphane kuvvetiyle yuvarlanmış formül ilk kez $k = 71$'de yanılır: orada $F_{71} = 308061521170129$ ve formül bir fazlasını verir. 4. madde için $\lvert \psi \rvert < 1$, bu yüzden $\psi^k$, 0'a yaklaşır.
:::
