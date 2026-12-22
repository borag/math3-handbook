---
title: Çözümler
source: content/A1-linear-algebra/07-determinants/solutions.md
source_hash: "792fe4a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:volume
1. $(2, 5)$, $(1, 3)$ için $2 \cdot 3 - 5 \cdot 1 = 1$ olur. Diğer sırada $1 \cdot 5 - 3 \cdot 2 = -1$ olur.
2. $\mathbf{u} = (a, b)$ için $D(\mathbf{u}, 3\mathbf{u}) = a \cdot 3b - b \cdot 3a = 0$. Paralelkenar yassıdır: $\mathbf{u}$'nun doğrusu üzerinde bir doğru parçasıdır.
3. $(0, 2, 0) \times (1, 1, 3) = (6, 0, -2)$ ve karma çarpım $(1, 0, 0) \cdot (6, 0, -2) = 6$ olur. Hacim 6'dır.
:::

::: answer chk:three-rules
1. Satırlar $3\mathbf{e}_2$ ve $2\mathbf{e}_1$'dir. 1. kurala göre determinant $6\, D(\mathbf{e}_2, \mathbf{e}_1)$ olur ve $D(\mathbf{e}_2, \mathbf{e}_1) = -D(\mathbf{e}_1, \mathbf{e}_2) = -1$'dir. Yani sonuç $-6$'dır. Bu, $ad - bc = 0 - 6$ ile uyuşur.
2. $\det(2A) = 2^3 \cdot 5 = 40$, $\det(-A) = (-1)^3 \cdot 5 = -5$ olur ve yer değiştirme $-5$ verir.
3. 3\. satırdan 1. satırı ve 2. satırı çıkarın. Bu, determinantı değiştirmez ve 3. satırı sıfır yapar. Yani $\det A = 0$.
:::

::: answer chk:det-elimination
1. $R_2 \to R_2 - 2R_1$ ve $R_3 \to R_3 - R_1$ işlemleri $(0, 1, 1)$ ve $(0, 2, 6)$ verir. $R_3 \to R_3 - 2R_2$ işlemi $(0, 0, 4)$ verir. Determinant $1 \cdot 1 \cdot 4 = 4$'tür.
2. $(-1)^2 \cdot 3 \cdot (-1) \cdot 2 = -6$.
3. @prop:triangular-det gereğince determinant köşegen elemanlarının çarpımıdır ve çarpanlardan biri 0'dır. Resimde, satırlar üzerine kurulan paralelyüz yassıdır.
:::

::: answer chk:permutations
1. İnversiyonlar $2 > 1$, $4 > 1$ ve $4 > 3$'tür. Üç tane vardır, bu yüzden işaret $-1$'dir.
2. $3, 1, 2$ permütasyonu; iki inversiyonu $3 > 1$ ve $3 > 2$'dir. Terim $+a_{13}a_{21}a_{32}$'dir.
3. $1 \cdot 1 \cdot 1 + 0 \cdot 0 \cdot 0 + 2 \cdot 3 \cdot 2 - 1 \cdot 0 \cdot 2 - 0 \cdot 3 \cdot 1 - 2 \cdot 1 \cdot 0 = 13$.
:::

::: answer chk:cofactors
1. $M_{23} = \begin{vmatrix} 1 & 2 \\ 7 & 8 \end{vmatrix} = -6$ ve $C_{23} = (-1)^5 (-6) = 6$.
2. 1\. satır boyunca: $5 \cdot \begin{vmatrix} 2 & 3 \\ 0 & 1 \end{vmatrix} = 10$.
3. $C_{11} = d$ ve $C_{12} = -c$, bu yüzden $aC_{11} + bC_{12} = ad - bc$.
:::

::: answer chk:product-rule
1. $\det(AB) = -6$, $\det(A^{-1}B) = -\tfrac23$, $\det(A^{\mathsf T}B^2) = 3 \cdot 4 = 12$ ve $\det(2A) = 2^4 \cdot 3 = 48$.
2. $\det(A^{\mathsf T}A) = \det A^{\mathsf T} \det A = (\det A)^2 \ge 0$.
3. Hayır. Bu, $(\det A)^2 = \det(-I) = (-1)^3 = -1$ verirdi ve hiçbir gerçek sayı bunu sağlamaz.
:::

::: answer chk:cramer
1. $\det A = 1$, $\operatorname{adj} A = \begin{bmatrix} 1 & -3 \\ -1 & 4 \end{bmatrix}$ ve $A^{-1} = \operatorname{adj} A$.
2. $\det A = -1 - 6 = -7$, $x = \begin{vmatrix} 4 & 2 \\ 5 & -1 \end{vmatrix} / (-7) = 2$ ve $y = \begin{vmatrix} 1 & 4 \\ 3 & 5 \end{vmatrix} / (-7) = 1$.
3. $\det A \det(\operatorname{adj} A) = \det(2I) = 2^3$, bu yüzden $\det(\operatorname{adj} A) = 4$.
:::

::: answer chk:volume-scaling
1. Alan $|-3| \cdot 2 = 6$'dır. İşaret negatiftir, bu yüzden $A$ yönelimi tersine çevirir.
2. Elips, birim diskin $\begin{bmatrix} 2 & 0 \\ 0 & 3 \end{bmatrix}$ altındaki görüntüsüdür, bu yüzden alanı $6\pi$'dir.
3. Bu satırlara sahip matris $P_{23}$'tür ve determinantı $-1$'dir. Liste sağ elli değildir.
:::

## Alıştırmalar

::: solution exr:det-two-by-two
1. $6 - 5 = 1$.
2. $36 - 36 = 0$.
3. $\cos^2 t + \sin^2 t = 1$.
4. $akb - bka = 0$.

Birinci ve üçüncü matris tersinirdir. Üçüncü matris düzlemi $t$ açısı kadar döndürür. Bir dönme alanları ve kenarların sırasını korur, bu yüzden determinant $+1$'dir.
:::

::: solution exr:det-three-by-three
@eq:det-three gereğince $\det A = 1 + 0 + 0 - 8 - 6 - 0 = -13$. Yok etme ile, $R_2 \to R_2 - 3R_1$ işlemi $(0, -5, 4)$ verir ve $R_3 \to R_3 + \tfrac25 R_2$ işlemi $(0, 0, \tfrac{13}{5})$ verir. Pivotların çarpımı $1 \cdot (-5) \cdot \tfrac{13}{5} = -13$'tür.

@eq:det-three gereğince $\det B = 6 + 0 + 1 - 4 - 0 - 3 = 0$. Yok etme ile, $R_2 \to R_2 - \tfrac12 R_1$ ve $R_3 \to R_3 - \tfrac12 R_1$ işlemleri $(0, 3, \tfrac32)$ ve $(0, 1, \tfrac12)$ verir. $R_3 \to R_3 - \tfrac13 R_2$ işlemi sıfır bir satır verir. Adımları geriye doğru izlersek $\mathbf{r}_3 - \tfrac12\mathbf{r}_1 - \tfrac13(\mathbf{r}_2 - \tfrac12\mathbf{r}_1) = \mathbf{0}$ olur, yani $\mathbf{r}_1 + \mathbf{r}_2 - 3\mathbf{r}_3 = \mathbf{0}$. Kontrol: $(2 + 1 - 3, 0 + 3 - 3, 1 + 2 - 3) = (0, 0, 0)$.
:::

::: solution exr:triangle-area
1. $\tfrac12 |4 \cdot 3 - 1 \cdot 1| = \tfrac{11}{2}$.
2. $(1, 2)$ noktasından çıkan kenarlar $(2, 3)$ ve $(4, 6)$'dır ve $2 \cdot 6 - 3 \cdot 4 = 0$. Alan 0'dır: üç nokta aynı doğru üzerindedir.
3. $(1, 0, 0)$, $(0, 2, 0)$, $(1, 1, 3)$ üzerine kurulan paralelyüzün hacmi 6'dır (@chk:volume) ve dörtyüzlünün hacmi bunun altıda biridir: hacim 1.
:::

::: solution exr:row-operations-effect
1. Bir yer değiştirme: $-4$.
2. 1\. kural: $3 \cdot 4 = 12$.
3. Bir satırın katını ekleme: $4$.
4. $2$ çarpanı $2\det(\mathbf{r}_3, \mathbf{r}_1, \mathbf{r}_2)$ verir. İki yer değiştirme $\mathbf{r}_3, \mathbf{r}_1, \mathbf{r}_2$ listesini $\mathbf{r}_1, \mathbf{r}_2, \mathbf{r}_3$ listesine çevirir, bu yüzden işaret değişmez ve cevap $8$'dir.
:::

::: solution exr:det-from-pivots
1. 2, 3 ve 4. satırlardan 1. satırı, sonra 3 ve 4. satırlardan 2. satırı, sonra 4. satırdan 3. satırı çıkarın. Sonuç, pivotları $1, 1, 1, 1$ olan bir üst üçgen matristir ve hiç yer değiştirme olmamıştır. Determinant 1'dir.
2. 1\. ve 2. satırların yerini değiştirin. Sonra $R_3 \to R_3 - 2R_1$ işlemi $(0, -1, -1)$ verir ve $R_3 \to R_3 + R_2$ işlemi $(0, 0, 1)$ verir. Pivotlar bir yer değiştirmeyle $3, 1, 1$'dir, bu yüzden determinant $-3$'tür.
:::

::: solution exr:singular-parameter
1\. satır boyunca açılım $1 \cdot (1 - t^2) - t \cdot (t - 0) = 1 - 2t^2$ verir. Matris ancak ve ancak $t = \tfrac{1}{\sqrt 2}$ ya da $t = -\tfrac{1}{\sqrt 2}$ ise tekildir.
:::

::: solution exr:block-triangular
$\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix} \begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$ çarpımı, @prop:block-product gereğince $\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$ olur. $D$'nin satırlarının bir fonksiyonu olarak $\begin{bmatrix} I & 0 \\ 0 & D \end{bmatrix}$ matrisinin determinantı, $q$ boyutu için üç kuralı sağlar. $D$'nin her satırında doğrusaldır, $D$'nin iki eşit satırı büyük matriste iki eşit satır verir ve $D = I$ için sonuç $I$ olur. @thm:det-unique gereğince bu determinant $\det D$'dir. $\begin{bmatrix} A & B \\ 0 & I \end{bmatrix}$ matrisinde, $B$'yi sıfırlamak için ilk $p$ satırdan son $q$ satırın katlarını çıkarın. Bu, determinantı değiştirmez ve $\begin{bmatrix} A & 0 \\ 0 & I \end{bmatrix}$ matrisini bırakır. Bu matrisin determinantı, $A$'nın satırlarıyla aynı argümanla $\det A$'dır. Çarpım kuralı $\det D \det A$ verir.
:::

::: solution exr:tridiagonal
1. $K_n$'nin 1. satırı $(2, -1, 0, \dots, 0)$'dır, bu yüzden $\det K_n = 2M_{11} + M_{12}$ olur. Burada $M_{11} = \det K_{n-1}$'dir. $M_{12}$'nin matrisinin ilk sütunu $(-1, 0, \dots, 0)$'dır ve ilk satırı ile ilk sütunu atılınca $K_{n-2}$ olur. Bu sütun boyunca açılım $M_{12} = -\det K_{n-2}$ verir. Yani $\det K_n = 2\det K_{n-1} - \det K_{n-2}$. $\det K_{n-1} = n$ ve $\det K_{n-2} = n - 1$ ise $\det K_n = 2n - (n - 1) = n + 1$ olur ve tümevarımla her $n$ için $\det K_n = n + 1$'dir.
2. Aynı biçimde $\det F_n = 1 \cdot \det F_{n-1} - 1 \cdot M_{12}$ ve $M_{12} = -\det F_{n-2}$'dir. Yani $\det F_n = \det F_{n-1} + \det F_{n-2}$, ayrıca $\det F_1 = 1$ ve $\det F_2 = 1 + 1 = 2$'dir. Değerler $1, 2, 3, 5, 8, 13, 21$'dir: Fibonacci sayıları.
:::

::: solution exr:cramer-two
1. $\det A = 3 + 8 = 11$, $x = \begin{vmatrix} 1 & -2 \\ 6 & 1 \end{vmatrix} / 11 = \tfrac{13}{11}$ ve $y = \begin{vmatrix} 3 & 1 \\ 4 & 6 \end{vmatrix} / 11 = \tfrac{14}{11}$. Kontrol: $3 \cdot 13 - 2 \cdot 14 = 11$ ve $4 \cdot 13 + 14 = 66$.
2. $x = \dfrac{ed - bf}{ad - bc}$ ve $y = \dfrac{af - ce}{ad - bc}$.
3. $\det A = 7$ ve üç determinant $\det B_1, \det B_2, \det B_3$ sırasıyla $7$, $14$ ve $21$'dir. Yani $(x, y, z) = (1, 2, 3)$. Kontrol: $1 + 2 + 3 = 6$, $1 - 2 + 6 = 5$ ve $2 + 2 - 3 = 1$.
:::

::: solution exr:scalar-multiple
$cA$ matrisinin satırları $c\mathbf{r}_1, \dots, c\mathbf{r}_n$'dir. 1. kural, $n$ satırın her birinden $c$ çarpanını dışarı alır, bu yüzden $\det(cA) = c^n \det A$ olur. $c = -1$ ve $n$ tek sayı ise $(-1)^n = -1$'dir. $n = 2$ için $A = I$ alınırsa $\det(-I) = 1 = \det I$ olur.
:::

::: solution exr:inverse-adjugate
1. $\det A = 2 \cdot 3 - 1 \cdot 2 = 4$ ve $\operatorname{adj} A = \begin{bmatrix} 3 & -2 & 1 \\ -2 & 4 & -2 \\ 1 & -2 & 3 \end{bmatrix}$, bu yüzden $A^{-1} = \tfrac14 \operatorname{adj} A$. $A$'nın 1. satırı ile üç sütunun çarpımı $\tfrac14(6 - 2) = 1$, $\tfrac14(-4 + 4) = 0$ ve $\tfrac14(2 - 2) = 0$ verir. Öbür satırlar da aynı biçimde kontrol edilir.
2. @prop:adjugate ve çarpım kuralı gereğince $\det A \det(\operatorname{adj} A) = \det((\det A) I) = (\det A)^n$ olur. $\det A \neq 0$ ile bölün.
:::

::: solution exr:sign-of-permutation
1. $3, 1, 4, 2$ permütasyonunun inversiyonları $3 > 1$, $3 > 2$, $4 > 2$'dir, bu yüzden işareti $-1$'dir. $2, 3, 4, 5, 1$ permütasyonunun sondaki 1 ile dört inversiyonu vardır, bu yüzden işareti $+1$'dir.
2. $\binom n2 = n(n-1)/2$ ikilisinin her biri bir inversiyondur. Bu sayı ancak ve ancak $n$'nin 4'e bölümünden kalan 0 ya da 1 ise çifttir.
3. @thm:det-formula ispatı $D(\mathbf{e}_{\sigma(1)}, \dots, \mathbf{e}_{\sigma(n)}) = \operatorname{sgn} \sigma$ olduğunu gösterdi. $P_\sigma P_\tau$'nin $i$. satırı $\mathbf{e}_{\sigma(i)}^{\mathsf T} P_\tau$'dir. Bu, $P_\tau$'nin $\sigma(i)$. satırıdır, yani $\mathbf{e}_{\tau(\sigma(i))}^{\mathsf T}$'dir. Böylece $P_\sigma P_\tau = P_\rho$ olur ve çarpım kuralı $\operatorname{sgn} \rho = \operatorname{sgn} \sigma \operatorname{sgn} \tau$ verir.
:::

::: hint exr:vandermonde
$k = n - 1, n - 2, \dots, 1$ için $k + 1$. sütundan $k$. sütunun $x_1$ katını çıkarın. $i$. satır $(1, x_i - x_1, x_i(x_i - x_1), \dots, x_i^{n-2}(x_i - x_1))$ olur ve 1. satır $(1, 0, \dots, 0)$ olur. 1. satır boyunca açın, her satırdan $x_i - x_1$ çarpanını dışarı alın ve $n$ üzerinde tümevarım kullanın. Polinom için, $p$'nin $c_0, \dots, c_{n-1}$ katsayıları, matrisi Vandermonde matrisi olan bir sistemi çözer.
:::

::: hint exr:skew-symmetric-odd
$\det A = \det A^{\mathsf T} = \det(-A) = (-1)^n \det A$ eşitliğini kullanın. Boyut 2 için $\begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ matrisini deneyin.
:::

::: hint exr:det-not-linear
1. $(a_{11} + b_{11})(a_{22} + b_{22}) - (a_{12} + b_{12})(a_{21} + b_{21})$ ifadesini açın.
2. $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$ matrislerini deneyin.
3. Böyle bir kural, 2. maddedeki iki matrisiniz için $\det(A + B) = \det A + \det B$ verirdi.
:::

::: hint exr:integer-inverse
$\det A = \pm 1$ ise @eq:inverse-adjugate eşitliğini kullanın: kofaktörler tam sayı matrislerinin determinantlarıdır, bu yüzden @eq:det-formula gereğince tam sayıdırlar. $A^{-1}$'in elemanları tam sayı ise $\det A$ ve $\det A^{-1}$ çarpımı 1 olan tam sayılardır.
:::

::: hint exr:dodgson-condensation
1. İlk adım $\begin{bmatrix} -3 & -3 \\ -3 & 2 \end{bmatrix}$ verir. İkinci adım $(-6 - 9)/5 = -3$ verir. Burada 5, $A$'nın orta elemanıdır.
2. Elemanlar tam sayı olduğunda her bölme kalansızdır, bu yüzden tam sayı aritmetiği tam sonucu verir. Yuvarlamadan sonra yok etme ile karşılaştırın.
3. Orta elemanı 0 olan $\begin{bmatrix} 1 & 1 & 1 \\ 1 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix}$ matrisini deneyin ve son iki satırının yerini değiştirin; yer değiştirme sonucun işaretini değiştirir.
:::

::: hint exr:lindstrom-gessel-viennot
1. $P$'den $Q$'ya bir yol, $a$ tane $(1, 0)$ adımından ve $b$ tane $(0, 1)$ adımından oluşan bir kelimedir.
2. $e(P_1, Q_1) = e(P_2, Q_2) = \binom42 = 6$ ve $e(P_1, Q_2) = e(P_2, Q_1) = \binom41 = 4$, bu yüzden determinant $36 - 16 = 20$'dir.
3. $P_1$'den $Q_2$'ye giden bir yol ile $P_2$'den $Q_1$'e giden bir yol her zaman kesişir. İlk ortak noktadan sonraki parçaları değiş tokuş etmek o noktayı oynatmaz, bu yüzden bunu iki kez yapmak başlangıca geri getirir.
:::
