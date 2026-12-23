---
title: Alıştırmalar
source: content/A1-linear-algebra/07-determinants/exercises.md
source_hash: "ea854831"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:det-two-by-two {level=1}
Her determinantı hesaplayın.

1. $\begin{vmatrix} 3 & 5 \\ 1 & 2 \end{vmatrix}$
2. $\begin{vmatrix} 4 & 6 \\ 6 & 9 \end{vmatrix}$
3. $\begin{vmatrix} \cos t & -\sin t \\ \sin t & \cos t \end{vmatrix}$
4. $\begin{vmatrix} a & b \\ ka & kb \end{vmatrix}$

Bu dört matristen hangileri tersinirdir? Üçüncü matris düzleme ne yapar ve determinantı neden bulduğunuz sayıdır?
:::

::: exercise exr:det-three-by-three {level=1}
$A = \begin{bmatrix} 1 & 2 & 0 \\ 3 & 1 & 4 \\ 0 & 2 & 1 \end{bmatrix}$ ve $B = \begin{bmatrix} 2 & 0 & 1 \\ 1 & 3 & 2 \\ 1 & 1 & 1 \end{bmatrix}$ matrislerinin determinantlarını iki yolla hesaplayın: @eq:det-three ile ve yok etme ile. $B$'nin satırlarının sıfır vektörünü veren bir doğrusal bileşimini bulun.
:::

::: exercise exr:triangle-area {level=1}
1. Köşeleri $(0, 0)$, $(4, 1)$ ve $(1, 3)$ olan üçgenin alanını bulun.
2. Köşeleri $(1, 2)$, $(3, 5)$ ve $(5, 8)$ olan üçgenin alanını bulun. Cevap bu üç nokta hakkında ne söylüyor?
3. Köşeleri $(0, 0, 0)$, $(1, 0, 0)$, $(0, 2, 0)$ ve $(1, 1, 3)$ olan dörtyüzlünün hacmini bulun. @pit:triangle-half uyarısını kullanın.
:::

::: exercise exr:row-operations-effect {level=1}
$3 \times 3$ bir $A$ matrisinin satırları $\mathbf{r}_1$, $\mathbf{r}_2$, $\mathbf{r}_3$ ve $\det A = 4$'tür. Satırları şunlar olan matrisin determinantını bulun:

1. $\mathbf{r}_2$, $\mathbf{r}_1$, $\mathbf{r}_3$;
2. $\mathbf{r}_1$, $3\mathbf{r}_2$, $\mathbf{r}_3$;
3. $\mathbf{r}_1$, $\mathbf{r}_2 + 5\mathbf{r}_1$, $\mathbf{r}_3$;
4. $2\mathbf{r}_3$, $\mathbf{r}_1$, $\mathbf{r}_2$.
:::

::: exercise exr:det-from-pivots {level=1}
Yok etme ile hesaplayın ve pivotları ile satır değiş tokuşlarını söyleyin.

1. $\begin{bmatrix} 1 & 1 & 1 & 1 \\ 1 & 2 & 2 & 2 \\ 1 & 2 & 3 & 3 \\ 1 & 2 & 3 & 4 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 1 & 2 \\ 3 & 4 & 5 \\ 6 & 7 & 9 \end{bmatrix}$
:::

::: exercise exr:singular-parameter {level=1}
$\begin{bmatrix} 1 & t & 0 \\ t & 1 & t \\ 0 & t & 1 \end{bmatrix}$ matrisi hangi $t$ sayıları için tekildir?
:::

::: exercise exr:block-triangular {level=2 lean=true}
$A$, $p \times p$; $D$, $q \times q$ ve $B$, $p \times q$ olsun. Şunu ispatlayın:
$$ \det \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \det A \det D . $$
Blok matrisi $\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix} \begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$ olarak yazın ve her çarpanın determinantını bulun.
:::

::: exercise exr:tridiagonal {level=2}
1. $\det K_n$ determinantını ilk satırı boyunca iki kez açarak $\det K_n = 2\det K_{n-1} - \det K_{n-2}$ olduğunu gösterin. $\det K_1 = 2$ ve $\det K_2 = 3$ ile $\det K_n$ değerini yeniden bulun.
2. $F_n$, köşegeninde 1, köşegenin hemen üstünde 1, hemen altında $-1$ ve başka her yerde 0 bulunan $n \times n$ matris olsun. $\det F_n = \det F_{n-1} + \det F_{n-2}$ olduğunu gösterin ve $\det F_1, \dots, \det F_7$ değerlerini bulun. Bunlar hangi sayılardır?
:::

::: exercise exr:cramer-two {level=2}
1. $3x - 2y = 1$, $4x + y = 6$ sistemini Cramer kuralıyla çözün.
2. $ad - bc \neq 0$ iken $ax + by = e$, $cx + dy = f$ sistemini Cramer kuralıyla çözün.
3. $x + y + z = 6$, $x - y + 2z = 5$, $2x + y - z = 1$ sistemini Cramer kuralıyla çözün.
:::

::: exercise exr:scalar-multiple {level=2 lean=true}
$n \times n$ bir $A$ matrisi için $\det(cA) = c^n \det A$ olduğunu üç kuraldan ispatlayın. $n$ tek sayı olduğunda $\det(-A) = -\det A$ olduğunu çıkarın. $n = 2$ için $\det(-A) = \det A \neq 0$ olan bir matris bulun.
:::

::: exercise exr:inverse-adjugate {level=2}
1. $A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix}$ için $\operatorname{adj} A$ ve $A^{-1}$ matrislerini bulun ve $A A^{-1} = I$ olduğunu kontrol edin.
2. Tersinir $n \times n$ bir matris için $\det(\operatorname{adj} A) = (\det A)^{n-1}$ olduğunu gösterin.
:::

::: exercise exr:sign-of-permutation {level=2}
1. $3, 1, 4, 2$ ve $2, 3, 4, 5, 1$ permütasyonlarının işaretlerini bulun.
2. $n, n - 1, \dots, 2, 1$ permütasyonunun inversiyonlarını sayın. Bu sayı hangi $n$ için çifttir?
3. $P_\sigma$, satırları $\mathbf{e}_{\sigma(1)}^{\mathsf T}, \dots, \mathbf{e}_{\sigma(n)}^{\mathsf T}$ olan permütasyon matrisi olsun. $\det P_\sigma = \operatorname{sgn} \sigma$ olmasının nedenini açıklayın. $P_\sigma P_\tau = P_\rho$ olduğunu, burada $\rho(i) = \tau(\sigma(i))$ olduğunu gösterin ve $\operatorname{sgn} \rho = \operatorname{sgn} \sigma \operatorname{sgn} \tau$ sonucunu çıkarın.
:::

::: exercise exr:vandermonde {level=3 lean=true}
$x_1, \dots, x_n$ sayılarının [Vandermonde matrisi]{.idx}nin satırları $(1, x_i, x_i^2, \dots, x_i^{n-1})$'dir. Determinantının şu olduğunu ispatlayın:
$$ \prod_{1 \le i < j \le n} (x_j - x_i) . $$
$n$ tane farklı $x_i$ sayısı ve herhangi $y_i$ değerleri için, $p(x_i) = y_i$ eşitliğini her $i$ için sağlayan, derecesi en çok $n - 1$ olan tek bir polinom bulunduğunu çıkarın.
:::

::: exercise exr:skew-symmetric-odd {level=3 lean=true}
Gerçek bir kare matris, $A^{\mathsf T} = -A$ ise çarpık simetriktir. Boyutu tek sayı olan çarpık simetrik bir matrisin $\det A = 0$ olduğunu ispatlayın. Bunun 2 boyutu için geçerli olmadığını bir örnekle gösterin.
:::

::: exercise exr:det-not-linear {level=3}
1. $2 \times 2$ matrisler için şunu gösterin:
$$ \det(A + B) = \det A + \det B + a_{11}b_{22} + a_{22}b_{11} - a_{12}b_{21} - a_{21}b_{12} . $$
2. Toplamı tersinir olan iki tekil $2 \times 2$ matris bulun. Demek ki tekil matrisler toplama altında kapalı değildir, oysa tekil bir matrisin her katı tekildir.
3. Bütün $A$ ve $B$ için $f(A + B) = f(A) + f(B)$ koşulunu sağlayan hiçbir $f$ kuralının, $2 \times 2$ matrislerin hepsinde $\det$ ile aynı olamayacağını gösterin.
:::

::: exercise exr:integer-inverse {level=3}
$A$, tam sayı elemanlı bir kare matris olsun. $A^{-1}$ matrisinin var olup tam sayı elemanlı olmasının ancak ve ancak $\det A = 1$ ya da $\det A = -1$ olduğunda gerçekleştiğini ispatlayın.
:::

::: exercise exr:dodgson-condensation {level=4 compute=true source=dodgson1867}
1866'da Charles Dodgson, bir determinantı yalnızca $2 \times 2$ determinantlarla hesaplamanın bir yolunu önerdi. $n \times n$ bir $A$ matrisinden, komşu elemanların $2 \times 2$ determinantlarından, yani $a_{ij}a_{i+1,j+1} - a_{i,j+1}a_{i+1,j}$ sayılarından, $(n - 1) \times (n - 1)$ bir matris oluşturun. Bundan sonra her adım, son matrisin komşu elemanlarının $2 \times 2$ determinantlarını oluşturur ve her birini, iki adım önceki matriste kendi bloğunun ortasındaki elemana böler. $n - 1$ adımdan sonra tek bir sayı kalır ve bu sayı $\det A$'dır.

1. Yöntemi $\begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 10 \end{bmatrix}$ için elle uygulayın ve sonucu yok etme ile kontrol edin.
2. Yöntem için bir program yazın ve sonuçlarını, $n \le 8$ için tam sayı elemanlı rastgele $n \times n$ matrislerde yok etme ile karşılaştırın.
3. Yöntem 0'a bölmek zorunda kaldığında başarısız olur. Bunun olduğu tersinir bir $3 \times 3$ matris bulun ve satırların sırasını değiştirmenin bunu nasıl önlediğini gösterin.

Yöntem şu özdeşliğe dayanır: $\det A \cdot \det A_{\mathrm{c}} = \det A_{11} \det A_{nn} - \det A_{1n} \det A_{n1}$. Burada $A_{\mathrm{c}}$, $A$ matrisinin ilk ve son satırları ile sütunları atılmış hâlidir ve $A_{ij}$, $A$ matrisinin $i$. satırı ile $j$. sütunu atılmış hâlidir.
:::

::: exercise exr:lindstrom-gessel-viennot {level=4 source=gessel1985}
Bir kafes yolu, tam sayı koordinatlı bir noktadan başka birine $(1, 0)$ ve $(0, 1)$ adımlarıyla gider. $P$'den $Q$'ya giden kafes yollarının sayısı $e(P, Q)$ olsun.

1. $Q - P = (a, b)$ ve $a, b \ge 0$ iken $e(P, Q) = \binom{a + b}{a}$ olduğunu gösterin.
2. $P_1 = (0, 1)$, $P_2 = (1, 0)$, $Q_1 = (2, 3)$ ve $Q_2 = (3, 2)$ olsun. $\det \begin{bmatrix} e(P_1, Q_1) & e(P_1, Q_2) \\ e(P_2, Q_1) & e(P_2, Q_2) \end{bmatrix}$ değerini hesaplayın.
3. Bu determinantın, biri $P_1$'den $Q_1$'e, biri $P_2$'den $Q_2$'ye giden ve hiç ortak noktası olmayan yol çiftlerini saydığını ispatlayın. İki yolun ilk ortak noktasından sonraki parçalarının yerini değiştirin. Bu, $P_1$'den $Q_1$'e ve $P_2$'den $Q_2$'ye giden ve kesişen çiftleri, $P_1$'den $Q_2$'ye ve $P_2$'den $Q_1$'e giden bütün çiftlerle eşler.

Aynı sonuç, noktaların konumları üzerine bir koşulla, $n$ başlangıç ve $n$ bitiş noktası için $n \times n$ bir determinantla da geçerlidir. Lindström bunu 1973'te buldu [@lindstrom1973] ve Gessel ile Viennot yol ailelerini saymak için kullandı.
:::

## Konuşalım

- Düzlemin bir dönüşümünün neden bütün alanları aynı çarpanla değiştirdiğini bir arkadaşınıza açıklayın. Bir ızgara, seçtiğiniz bir matris ve ızgaranın görüntüsünü çizin; bir çemberin içindeki kareleri önce ve sonra sayın.
- $3 \times 3$ bir determinantı hesaplamanın üç yolunu bir arkadaşınızla tartışın: yok etme, altı terim ve kofaktörlerle açılım. Elle hesaplarken en çok hangisine güvenirsiniz ve hangisini programlardınız?
- Bir determinantın işaretinin neden yararlı olduğunu bir aynayla açıklayın. Ayna bir saate ne yapar ve determinantı negatif olan bir dönüşüm bir üçgenin kenarlarının sırasına ne yapar?
- Küçük bir proje: @sec:cofactors kısmındaki kofaktör yönteminin süresini bilgisayarınızda $n = 5, 6, \dots, 11$ için ölçün ve ölçümlerinizden $n = 20$ için ne kadar süreceğini tahmin edin.
