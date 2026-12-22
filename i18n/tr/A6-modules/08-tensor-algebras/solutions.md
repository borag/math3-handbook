---
title: Çözümler
source: content/A6-modules/08-tensor-algebras/solutions.md
source_hash: "8f16b3a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:talg-tensor-algebra
1. $(x + y)^2 = xx + xy + yx + yy$ ve $(x + y)^3$, uzunluğu $3$ olan $8$ kelimenin hepsinin toplamıdır.
2. $T^3(\mathbb{Z}^3)$'ün rankı $3^3 = 27$'dir. Toplamın rankı $1 + 3 + 9 + 27 = 40$'tır.
3. $F(yxy) = E_{21}E_{12}E_{21} = E_{22}E_{21} = E_{21}$ ve $F((xy)^5) = E_{11}^5 = E_{11}$.
:::

::: answer chk:talg-symmetric
1. Rank $4$: $x^3, x^2y, xy^2, y^3$. Rank $10$: $x^3, y^3, z^3$, $x^2y$ gibi altı eleman ve $xyz$.
2. $(x + y)^3 = x^3 + 3x^2y + 3xy^2 + y^3$. $8$ kelime, boyutları $1, 3, 3, 1$ olan sınıflara ayrılır.
3. @ex:talg-sym-z2 örneğindeki gibi, $\mathbb{Z}/3$ devirlidir, bu yüzden her $x \otimes y - y \otimes x$ elemanı $0$'dır. Bunların ürettiği $I$ ideali $0$'dır ve $S(\mathbb{Z}/3) \cong \mathbb{Z}[x]/(3x)$.
:::

::: answer chk:talg-exterior
1. $(e_1 + e_3) \wedge (e_2 - e_1) = e_{12} - e_{23} + e_{13}$, çünkü $e_3 \wedge e_2 = -e_{23}$ ve $e_3 \wedge e_1 = -e_{13}$. Sonra, $e_{13} \wedge e_2 = -e_{123}$, tek bir $(3, 2)$ çiftiyle.
2. $\binom{4}{2} = 6$. Çift kısmın rankı $1 + 6 + 1 = 8$'dir.
3. $\mathbb{Z}/6$ tek bir elemanla üretilir, bu yüzden $\Lambda^2(\mathbb{Z}/6) = 0$.
:::

::: answer chk:talg-determinants
1. İlk determinant $-5 = 1$'dir, bu yüzden ters matris ek matris olan $\begin{bmatrix} 1 & 4 \\ 3 & 1 \end{bmatrix}$'tir. İkinci determinant $3$'tür ve tersinir eleman değildir.
2. $\chi_A(x) = \det \begin{bmatrix} x & -1 \\ -t & x \end{bmatrix} = x^2 - t$ ve $A^2 = tI$.
3. $f(e_{i+1}) = e_i$, yani $f$ örtendir ve $f(e_1) = 0$. Modül sonlu üreteçli değildir.
:::

::: answer chk:talg-fitting
1. $\operatorname{Fitt}_0 = (60)$, $\operatorname{Fitt}_1 = (2)$ ve $\operatorname{Fitt}_2 = \mathbb{Z}$. Yani $d_1 = 2$, $d_2 = 30$ ve grup $\mathbb{Z}/2 \oplus \mathbb{Z}/30$'dur.
2. $\mathbb{Z}^2$: $0$, $0$, $\mathbb{Z}$. $\mathbb{Z} \oplus \mathbb{Z}/5$, $(0, 5)$ sütunuyla: $0$, $(5)$, $\mathbb{Z}$.
3. $R/(x^2)$: $(x^2)$ ve $R$. $R/(x) \oplus R/(x)$: $(x^2)$, $(x)$ ve $R$. $\operatorname{Fitt}_0$ idealleri aynıdır ama sıfırlayanlar olan $(x^2)$ ve $(x)$ aynı değildir.
:::

::: answer chk:talg-clifford
1. $e_{12} e_{23} = e_1 e_2 e_2 e_3 = -e_{13}$. $e_{123}^2$ için $N = 3$ ve $a_i$'lerin çarpımı $-1$'dir, bu yüzden $e_{123}^2 = 1$.
2. $(1 + e_1)^2 = 1 + 2e_1 + e_1^2 = 2(1 + e_1)$. $1 + e_1$ tersinir değildir, çünkü $(1 + e_1)(1 - e_1) = 1 - e_1^2 = 0$.
3. $q(e_1) = q(e_2) = 0$ ve $B_q(e_1, e_2) = q(1, 1) = 1$. Yani $e_1^2 = e_2^2 = 0$ ve $e_1 e_2 + e_2 e_1 = 1$.
:::

## Alıştırmalar

::: solution exr:talg-dimensions
1. $8$, $4$ ve $0$.
2. $\binom{n+1}{2} + \binom{n}{2} = \frac{n(n+1) + n(n-1)}{2} = n^2$.
:::

::: solution exr:talg-wedge
$(e_1 + e_2) \wedge (e_1 - e_2) = -e_1 \wedge e_2 + e_2 \wedge e_1 = -2e_{12}$. Sonra, $(e_1 + 2e_2) \wedge (3e_1 + 4e_2) = 4e_{12} + 6e_2 \wedge e_1 = -2e_{12}$. İki katsayı da koordinat matrislerinin determinantlarıdır.
:::

::: solution exr:talg-fitting-z4
$\mathbb{Z}/4$'ün matrisi $(4)$'tür, bu yüzden $\operatorname{Fitt}_0 = (4)$ ve $\operatorname{Fitt}_1 = \mathbb{Z}$. $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ için $(4)$, $(2)$ ve $\mathbb{Z}$ bulunur. $\mathbb{Z}$ için $0$ ve $\mathbb{Z}$ bulunur. İlk ikisini $\operatorname{Fitt}_1$ birbirinden ayırır.
:::

::: solution exr:talg-wedge-z2z2
1. $\Lambda^2(M)$, $e_i \wedge e_j$ elemanlarıyla gerilir. Burada $e_1 \wedge e_1 = e_2 \wedge e_2 = 0$ ve $e_2 \wedge e_1 = -e_1 \wedge e_2$. Üç üretecin çarpımında biri tekrar eder, bu yüzden çarpım $0$'dır.
2. $a$'yı $2$ kadar değiştirmek $ad - bc$'yi $2d$ kadar değiştirir, bu yüzden dönüşüm $2$ modülünde iyi tanımlıdır; $b$, $c$ ve $d$ için de aynı şekilde. Dönüşüm çift doğrusaldır ve $(x, x)$ üzerindeki değeri $0$'dır. Böylece $L(e_1 \wedge e_2) = 1$ olan bir doğrusal dönüşüm $L: \Lambda^2(M) \to \mathbb{Z}/2$ elde ederiz. Ayrıca $2(e_1 \wedge e_2) = (2e_1) \wedge e_2 = 0$. Yani $\Lambda^2(M) \cong \mathbb{Z}/2$.
3. Yine $e_1 \wedge e_2$ üretir ve $4(e_1 \wedge e_2) = 6(e_1 \wedge e_2) = 0$, bu yüzden $2(e_1 \wedge e_2) = 0$. $4$ ve $6$ çift olduğundan $ad - bc$ dönüşümü $2$ modülünde iyi tanımlıdır. Bu dönüşüm $e_1 \wedge e_2$'yi $1$'e götürür.
:::

::: solution exr:talg-sym-sum
İçerme dönüşümleri $S(M), S(N) \to S(M \oplus N)$ dönüşümlerini verir (@thm:talg-polynomials) ve @thm:tnsm-algebra, $\Phi(a \otimes b) = ab$ verir. Tersine, $(x, y) \mapsto x \otimes 1 + 1 \otimes y$ dönüşümü $\Psi$'ye genişler. İki bileşke de üreteçleri sabit bırakır. $M = N = R$ için bu @ex:tnsm-polynomials örneğidir.
:::

::: solution exr:talg-det-z6
1. Bu, @ex:talg-adjugate-zt örneğindeki matrisin $t = 1$ hâlidir. Yani $\det A = 2$ ve $\operatorname{adj}(A) = \begin{bmatrix} 1 & 5 & 1 \\ 1 & 1 & 5 \\ 5 & 1 & 1 \end{bmatrix}$ ($6$ modülünde). $2$, $\mathbb{Z}/6$'nın tersinir elemanı olmadığından $A$ tersinir değildir (@prop:talg-det-unit).
2. $A \cdot 3\operatorname{adj}(A) = 6I = 0$. $3\operatorname{adj}(A)$'nın ilk sütunu $v = (3, 3, 3)$'tür ve $Av = (6, 6, 6) = 0$.
3. $\mathbb{Z}/5$ ve $\mathbb{Z}/9$ üzerinde $2$ tersinir elemandır, bu yüzden $A$ ikisinde de tersinirdir.
:::

::: solution exr:talg-clifford-split
1. $T(\mathbb{R}) = \mathbb{R}[x]$ ve $J_q$, $a^2x^2 - a^2$ elemanlarıyla üretilir, bu yüzden $J_q = (x^2 - 1)$.
2. $f(a) = (a, -a)$ için $f(a)^2 = q(a) \cdot 1$, bu yüzden $f$, $\Phi$'ye genişler. $\Phi$, boyutu $2$ olan uzaylar arasında örtendir. İdempotentler $(1 \pm e)/2$'dir.
:::

::: solution exr:talg-presented-symmetric
$\pi: R^n \to M$ dönüşümü $e_i$'yi $i$. üretece götürsün. @thm:talg-polynomials gereğince bu, her $\ell_j$'yi sıfırlayan bir $R[x_1, \dots, x_n] \to S(M)$ dönüşümü verir, dolayısıyla $\Phi: R[x]/J \to S(M)$ elde edilir. Tersine, $\pi(v) \mapsto \sum_i v_i x_i + J$ iyi tanımlıdır, bu yüzden $\Psi$'ye genişler. İki bileşke de üreteçleri sabit bırakır. $\mathbb{Z}/2$ için $\mathbb{Z}[x]/(2x)$ bulunur. $\mathbb{Z} \oplus \mathbb{Z}/3$ için, $(0, 3)$ sütunuyla, $\mathbb{Z}[x_1, x_2]/(3x_2)$ bulunur.
:::

::: solution exr:talg-fitting-generators
1. $2a + xb = 0$ olsun. O zaman $x$, $2a$'yı böler ve $x$, tek türlü çarpanlama bölgesi $\mathbb{Z}[x]$ içinde asaldır, bu yüzden $a = xg$. Sonra $b = -2g$ ve $(a, b) = -g(-x, 2)$.
2. $(-x, 2)$ sütunuyla: $0$, $(2, x)$ ve $R$. $R/(2, x) \cong \mathbb{Z}/2$ olduğundan $\operatorname{Fitt}_1(I) \neq R$ ve $I$ için iki üreteç gerekir.
3. $R/I$'nın tek bir üreteci ve $\begin{bmatrix} 2 & x \end{bmatrix}$ matrisi vardır. Yani $\operatorname{Fitt}_0 = (2, x)$ ve $\operatorname{Fitt}_1 = R$.
:::

::: solution exr:talg-cayley-hamilton-two
1. $A^2 = \begin{bmatrix} a^2 + bc & ab + bd \\ ca + dc & cb + d^2 \end{bmatrix}$ ve $(a + d)A = \begin{bmatrix} a^2 + ad & ab + bd \\ ac + cd & ad + d^2 \end{bmatrix}$. Fark $(bc - ad)I$'dır.
2. $\chi_A(A) = 0$ eşitliğinden $A(A^{n-1} + c_{n-1}A^{n-2} + \dots + c_1 I) = -c_0 I$. Burada $c_0 = \chi_A(0) = \det(-A) = (-1)^n \det A$ tersinir elemandır. Yani $A^{-1} = -c_0^{-1}(A^{n-1} + c_{n-1}A^{n-2} + \dots + c_1 I)$.
:::

::: solution exr:talg-even-clifford
1. @eq:talg-blade eşitliğinden $e_S e_T$, $e_{S \triangle T}$'nin bir katıdır ve $|S \triangle T| = |S| + |T| - 2|S \cap T|$. $2^{n-1}$ tane, eleman sayısı çift olan alt küme vardır, çünkü $(1 + 1)^n + (1 - 1)^n$ bu sayının iki katıdır.
2. Taban $1, e_{12}$'dir ve $e_{12}^2 = -1$. Yani $a + b e_{12} \mapsto a + bi$, $\mathbb{C}$ üzerine bir izomorfizmadır.
:::

::: solution exr:talg-compute
1. Tablonun her hücresinde, @eq:talg-blade eşitliğindeki işaretle $e_S e_T = \pm e_{S \triangle T}$ vardır; burada her $a_i = -1$'dir.
2. Program, $8$ bıçağın hepsi için $e_S w = w e_S$ olduğunu, $w^2 = 1$ olduğunu ve $u^2 = (1 + 2w + w^2)/4 = u$ olduğunu doğrular. `TestCliffordThree` bu olguları kontrol eder.
3. Elemanlar $\operatorname{Fitt}_1 = (2)$ verir. Minörler $-8$, $48$ ve $32$'dir, bu yüzden $\operatorname{Fitt}_0 = (8)$. Yani $d_1 = 2$, $d_2 = 4$ ve grup $\mathbb{Z}/2 \oplus \mathbb{Z}/4$'tür.
:::

::: solution exr:talg-lean
$u + v$ için `ι_sq_zero` kullanın ve kareyi açın. Dört terimden ikisi karedir, bu yüzden sıfırlanırlar. Geri kalan $uv + vu = 0$ der.

```lean
example (u v : Fin 3 → ℚ) :
    ExteriorAlgebra.ι ℚ u * ExteriorAlgebra.ι ℚ v =
      -(ExteriorAlgebra.ι ℚ v * ExteriorAlgebra.ι ℚ u) := by
  have h := ExteriorAlgebra.ι_sq_zero (R := ℚ) (u + v)
  rw [map_add, add_mul, mul_add, mul_add, ExteriorAlgebra.ι_sq_zero,
    ExteriorAlgebra.ι_sq_zero, zero_add, add_zero] at h
  exact eq_neg_of_add_eq_zero_left h
```
:::

::: solution exr:talg-annihilator-power
1. İkinci kapsama @prop:talg-fitting-annihilator önermesidir. $a_i \in \operatorname{Ann}(M)$ için $\operatorname{diag}(a_1, \dots, a_n)$ matrisinin sütunları bağıntıdır, bu yüzden $a_1 \cdots a_n \in \operatorname{Fitt}_0(M)$.
2. $\operatorname{Ann}(M) = (2)$, $\operatorname{Ann}(M)^2 = (4)$ ve $\operatorname{Fitt}_0(M) = (4)$. İlk kapsama bir eşitliktir, ikincisi değildir.
3. $\operatorname{Ann}(M)^n$'yi içeren bir asal, $\operatorname{Ann}(M)$'yi de içerir. 1. maddeyi kullanın.
:::

::: solution exr:talg-block-det
Aktarımla: $\mathbb{Q}$ üzerinde ve $\det A \neq 0$ iken şu eşitlik vardır:
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} = \begin{bmatrix} A & 0 \\ 0 & I \end{bmatrix} \begin{bmatrix} I & A^{-1}B \\ 0 & D \end{bmatrix} , $$
Burada çarpım kuralı (@thm:det-product) uygulanır. Birinci çarpanın son sütunları boyunca açılım $\det A$ verir, ikincinin ilk sütunları boyunca açılım $\det D$ verir. Böylece değişken elemanların bir polinomu olan $g = \det \begin{bmatrix} X & Y \\ 0 & Z \end{bmatrix} - \det X \det Z$, $\det X \neq 0$ olan her tam sayı noktasında sıfırlanır. O zaman $g \cdot \det X$ bütün tam sayı noktalarında sıfırlanır, yani $0$'dır. Polinom halkası bir bölge olduğundan $g = 0$.

@eq:talg-det-top eşitliğinden: $N$ blok matrisi için $Ne_1 \wedge \dots \wedge Ne_p = \det A \, e_{1 \dots p}$. $j > p$ için $Ne_j$, son $s$ yerde $D$'nin bir sütunu artı $e_1, \dots, e_p$'nin gerdiği uzayda bir vektördür; bu vektör $e_{1 \dots p}$ ile dış çarpımda sıfır olur. Geriye $\det A \det D\, e_{1 \dots p+s}$ kalır.
:::

::: solution exr:talg-wedge-rank
@thm:talg-exterior-basis gereğince $\Lambda^n(R^m)$, rankı $\binom{m}{n}$ olan serbest bir modüldür; bu sayı $n > m$ için $0$, $n = m$ için $1$'dir.

1. Bir $R^m \to R^n$ izomorfizması $\Lambda^n(R^m) \cong \Lambda^n(R^n) \cong R \neq 0$ verir. Yani $n \leq m$ ve simetriyle $m \leq n$.
2. $g$ örten olsun. Her $y_1 \wedge \dots \wedge y_n$, $g(x_i) = y_i$ olan bazı $x_i$'ler için $\Lambda^n(g)(x_1 \wedge \dots \wedge x_n)$'dir, bu yüzden $\Lambda^n(g)$, $\Lambda^n(R^n) \cong R \neq 0$ üzerine örtendir. Yani $\Lambda^n(R^m) \neq 0$ ve $m \geq n$.
:::

::: solution exr:talg-clifford1878
1. Bir $e_i$ üreteci $e_{123}$'ün öteki iki çarpanıyla yer değiştirir, bu yüzden $e_i w = w e_i$ ve $w$ merkezîdir. @eq:talg-blade eşitliğinden $w^2 = (-1)^3(-1)^3 = 1$. Sonra $u_\pm^2 = (1 \pm 2w + 1)/4 = u_\pm$, $u_+ + u_- = 1$ ve $u_+ u_- = (1 - w^2)/4 = 0$.
2. $i^2 = e_{23}^2 = -1$, $j^2 = e_{13}^2 = -1$ ve $k^2 = -1$. Ayrıca $ij = e_2 e_3 e_3 e_1 = -e_2 e_1 = e_{12} = k$, bu yüzden $ijk = k^2 = -1$. Bu kurallar @eq:rng-hamilton-rules eşitliğini verir. Yani $a + bi + cj + dk \mapsto a + be_{23} + ce_3e_1 + de_{12}$ bir $\mathbb{H} \to C^0$ homomorfizmasıdır. $1, e_{23}, e_{13}, e_{12}$, $C^0$'ın tabanı olduğundan bu dönüşüm birebir ve örtendir.
3. $u_\pm$, $u_+ + u_- = 1$ olan merkezî idempotentler olduğundan dönüşüm bir cebir izomorfizmasıdır. $|S|$ tek sayı olan $e_S$ bıçakları, $|S|$ çift olan bıçakların $w$ ile çarpımının $\pm$ katlarıdır ve $wu_\pm = \pm u_\pm$, bu yüzden $x \mapsto xu_\pm$, $C^0$'ı $Cu_\pm$ üzerine götürür. Boyutlar en çok $4$'tür ve toplamları $8$'dir, bu yüzden $C^0 \cong Cu_\pm$ ve $C \cong \mathbb{H} \times \mathbb{H}$.
:::

::: solution exr:talg-fitting1936
1. $(1, 0)$ ve $(0, 1)$ üreteçleriyle bir bağıntı, $b \in (x, y)$ olan $(0, b)$'dir. Yani bağıntılar $(0, x)$ ve $(0, y)$ ile gerilir. $2 \times 2$ minör $0$'dır, bu yüzden $\operatorname{Fitt}_0 = 0$, $\operatorname{Fitt}_1 = (x, y)$ ve $\operatorname{Fitt}_2 = R$.
2. Bunlar @ex:talg-fitting-xy örneğindeki ideallerdir. $R \oplus R/(x, y)$ içinde $(0, 1) \neq 0$ elemanı için $x \cdot (0, 1) = 0$. $R$ bölgesinin $(x, y)$ idealinde ise $x$, $0$ dışında hiçbir elemanı sıfırlamaz. Yani modüller izomorf değildir.
3. @thm:snf-structure gereğince $M \cong R/(d_1) \oplus \dots \oplus R/(d_n)$ ve $d_1 \mid \dots \mid d_n$; burada $d_i = 1$ ve $d_i = 0$ olabilir. İki modül için de aynı $n$'yi, fazladan $d_i = 1$ ekleyerek kullanın. @eq:talg-fitting-pid eşitliğinden idealler, $d_1 \cdots d_r$ çarpımlarını tersinir bir çarpan farkıyla belirler. Sıfır olan $d_i$'ler sonda gelir, bu yüzden sayıları $n$ eksi $d_1 \cdots d_r \neq 0$ olan en büyük $r$'dir. Sıfırdan farklı $d_r$'ler bu çarpımların bölümleridir.
:::
