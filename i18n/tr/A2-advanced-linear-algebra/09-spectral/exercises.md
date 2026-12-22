---
title: Alıştırmalar
source: content/A2-advanced-linear-algebra/09-spectral/exercises.md
source_hash: "3e56256b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:spec-normal-check {level=1}
Bu matrislerden hangileri normaldir? Hangileri öz-eşleniktir, hangileri üniterdir?

1. $\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}$
2. $\begin{pmatrix} 1 & 1 \\ 0 & 2 \end{pmatrix}$
3. $\begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}$
4. $\begin{pmatrix} 2 & 1 + i \\ 1 - i & 3 \end{pmatrix}$
:::

::: exercise exr:spec-schur-2 {level=1}
$A = \begin{pmatrix} 1 & 2 \\ -2 & 5 \end{pmatrix}$ olsun. $A = QTQ^*$ olacak şekilde üniter bir $Q$ ve üst üçgen bir $T$ bulun. Sonra @eq:spec-schur-norm bağıntısını kontrol edin ve $A$'nın neden normal olmadığını açıklayın.
:::

::: exercise exr:spec-diagonalize {level=1}
$A = \begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$ olsun. $A = UDU^*$ olacak şekilde üniter bir $U$ ve köşegen bir $D$ bulun. $A$'yı @eq:spec-decomposition biçiminde yazın ve iki ortogonal izdüşümü verin.
:::

::: exercise exr:spec-sqrt-2 {level=1}
$P = \begin{pmatrix} 10 & 6 \\ 6 & 10 \end{pmatrix}$ matrisinin pozitif karekökünü bulun. $P$'nin kaç tane öz-eşlenik karekökü vardır?
:::

::: exercise exr:spec-polar-2 {level=1}
$T = \begin{pmatrix} 0 & -2 \\ 1 & 0 \end{pmatrix}$ matrisinin $T = UP$ biçimindeki kutupsal ayrışımını bulun ve $U$ ile $P$'yi sözle anlatın. $T$'nin tekil değerlerini verin.
:::

::: exercise exr:spec-normal-parts {level=2}
$A$ ve $B$ öz-eşlenik olmak üzere $T = A + iB$ olsun.

1. $T^*T - TT^* = 2i(AB - BA)$ olduğunu gösterin.
2. $T$'nin ancak ve ancak $AB = BA$ ise normal olduğu sonucunu çıkarın.
3. $T$ normal olsun. $T$'nin özdeğerlerinin, ortak bir özvektör üzerinde $A$ ve $B$'nin özdeğerleri olan $a_k$ ve $b_k$ için $a_k + ib_k$ sayıları olduğunu gösterin.
:::

::: exercise exr:spec-circulant {level=2 compute=true}
$C = c_0I + c_1S + \dots + c_{N-1}S^{N-1}$, mertebesi $N$ olan bir dolaşımlı matris olsun. Burada $(Sx)_j = x_{j+1}$ ve indisler $N$ modülünde alınır.

1. Her $f_k(j) = \omega^{jk}/\sqrt N$ Fourier vektörünün, $S$ için $\omega^k$ özdeğerine ait bir özvektör olduğunu gösterin.
2. $\hat c_k = \sum_j c_j\omega^{jk}$ için $Cf_k = \hat c_kf_k$ olduğu sonucunu çıkarın.
3. $N = 4$ ve $c = (1, 2, 0, 0)$ için dört özdeğeri bulun. Fourier matrisi $U$ için $U^*CU$ matrisini oluşturan bir programla kontrol edin.
:::

::: exercise exr:spec-positive-tests {level=2}
$P$ ve $Q$ pozitif operatörler olsun.

1. $P + Q$'nun pozitif olduğunu gösterin.
2. $\langle v, Pv \rangle = 0$ ise $Pv = 0$ olduğunu gösterin. İpucu: $\sqrt P$'yi kullanın.
3. $PQ = QP$ ise $PQ$'nun pozitif olduğunu gösterin.
4. $\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ matrisinin öz-eşlenik olmadığını gösterin. Demek ki madde 3 için $PQ = QP$ koşulu gerekir.
:::

::: exercise exr:spec-rotation-axis {level=2}
$Q$, $\det Q = 1$ olan gerçek bir ortogonal $3 \times 3$ matris olsun.

1. @cor:spec-real-normal-form sonucunu kullanarak $Q$'nun 1 özdeğerine sahip olduğunu gösterin. Demek ki $Q$, bir eksen etrafında $\theta$ açısıyla bir dönmedir.
2. $\operatorname{tr} Q = 1 + 2\cos\theta$ olduğunu gösterin.
3. $Q = \frac13\begin{pmatrix} 2 & -1 & 2 \\ 2 & 2 & -1 \\ -1 & 2 & 2 \end{pmatrix}$ için ekseni ve açıyı bulun.
:::

::: exercise exr:spec-skew {level=2}
$T^* = -T$ ise $T$ operatörüne çarpık eşlenik denir.

1. $T$'nin normal olduğunu ve özdeğerlerinin sanal eksen üzerinde bulunduğunu gösterin.
2. $T$, $n$ tek sayı olmak üzere gerçek bir çarpık simetrik $n \times n$ matris olsun. @cor:spec-real-normal-form sonucunu kullanarak $\det T = 0$ olduğunu gösterin.
3. $I - T$'nin tersinir olduğunu ve $(I + T)(I - T)^{-1}$ matrisinin üniter olduğunu gösterin.
:::

::: exercise exr:spec-newton-2 {level=2 compute=true}
@exr:spec-polar-2 alıştırmasındaki gibi $T = \begin{pmatrix} 0 & -2 \\ 1 & 0 \end{pmatrix}$ olsun.

1. @eq:spec-newton Newton yinelemesinin $X_1$ ve $X_2$ terimlerini elle hesaplayın.
2. $s_0 = 2$ ve $s_{k+1} = \frac12(s_k + 1/s_k)$ için $X_k = \begin{pmatrix} 0 & -s_k \\ 1 & 0 \end{pmatrix}$ olduğunu gösterin.
3. $T$ üzerinde $10^{-12}$ toleransıyla `polar.Decompose` çalıştırın. Kaç adım sürer?
:::

::: exercise exr:spec-normal-poly {level=3 lean=true}
$T$, sonlu boyutlu karmaşık bir iç çarpım uzayında normal bir operatör olsun.

1. Karmaşık katsayılı her $p$ polinomu için $p(T)$'nin normal olduğunu gösterin.
2. Bir $q$ polinomu için $T^* = q(T)$ olduğunu gösterin. İpucu: @eq:spec-decomposition bağıntısını ve her özdeğer için $q(\lambda_j) = \overline{\lambda_j}$ olan bir polinomu kullanın.
3. $T$ ile değişmeli olan her operatörün $T^*$ ile de değişmeli olduğu sonucunu çıkarın.
:::

::: lean exr:spec-normal-poly
:::

::: exercise exr:spec-schur-inequality {level=3 lean=true}
$A$, katlılıklarıyla sayılan $\lambda_1, \dots, \lambda_n$ özdeğerlerine sahip karmaşık bir $n \times n$ matris olsun. Schur eşitsizliğini ispatlayın:
$$ |\lambda_1|^2 + \dots + |\lambda_n|^2 \le \lVert A \rVert_F^2 , $$
ve eşitliğin ancak ve ancak $A$ normal ise sağlandığını gösterin.
:::

::: exercise exr:spec-polar-unique {level=3}
1. $T = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ olsun. $T = U\sqrt{T^*T}$ olan iki farklı üniter $U$ matrisi bulun.
2. Her operatörün $P' = \sqrt{TT^*}$ ve üniter $U'$ ile $T = P'U'$ biçiminde bir sol kutupsal ayrışımı da olduğunu gösterin.
3. $T$ tersinir ve $T = UP$ olsun. $T$'nin ancak ve ancak $UP = PU$ ise normal olduğunu gösterin.
:::

::: exercise exr:spec-go-normal {level=3 compute=true}
`normal.Diagonalize` fonksiyonu, $c = 0.618\dots$ için $H = A + cB$ matrisini kullanır.

1. $T = \operatorname{diag}(1 + i, 2)$ olsun. Hangi $c$ değerleri için $H$'nin tekrarlanan bir özdeğeri vardır?
2. $Q$ köşegen olmayan üniter bir matris olsun ve $T' = QTQ^*$ alın. Sabiti bu $c$ değerine değiştirin, $T'$ üzerinde `Diagonalize` çalıştırın ve sonucun yanlış olabileceğini gösterin. Hatayı açıklayın.
3. Sabit tutulan her $c$ değerinin neden bir normal matris için başarısız olduğunu ve rastgele bir normal matrisin yöntemi neden neredeyse hiçbir zaman başarısız kılmadığını açıklayın.
:::

::: exercise exr:spec-numerical-range-normal {level=4 source=toeplitz1918}
$T$, $\lambda_1$ ve $\lambda_2$ özdeğerlerine sahip, $\mathbb{C}^2$ üzerinde bir operatör olsun. @exr:cip-numerical-range alıştırması gereğince $W(T)$, odakları $\lambda_1$ ve $\lambda_2$, küçük ekseni $|c|$ olan dolu bir elipstir. Burada $c$, $T$'nin bir Schur biçimindeki köşegenin üstündeki elemandır.

1. @eq:spec-schur-norm bağıntısını kullanarak $|c|^2 = \lVert T \rVert_F^2 - |\lambda_1|^2 - |\lambda_2|^2$ olduğunu gösterin.
2. $W(T)$'nin ancak ve ancak $T$ normal ise $\lambda_1$'den $\lambda_2$'ye giden doğru parçası olduğu sonucunu çıkarın.
3. $T = \begin{pmatrix} 0 & 2 \\ 0 & 0 \end{pmatrix}$ için $W(T)$'yi bulun.
:::

::: exercise exr:spec-newton-converges {level=4 source=higham1986}
$T$ tersinir olsun, $T = UP$ kutupsal ayrışımına sahip olsun ve $X_k$, @eq:spec-newton yinelemesini izlesin.

1. $s_{k+1} = \frac12(s_k + 1/s_k)$ kuralı için $s_{k+1} - 1 = (s_k - 1)^2/(2s_k)$ olduğunu ve $k \ge 1$ için $s_k \ge 1$ olduğunu gösterin.
2. Tekil değer ayrışımını kullanarak $\lVert X_{k+1} - U \rVert_2 \le \frac12\lVert X_k^{-1} \rVert_2\lVert X_k - U \rVert_2^2$ olduğunu gösterin.
3. $\sigma_n$ küçük olduğunda hatanın başlangıçta neden hızlı düşmediğini ve $\mu_k = (\sigma_1\sigma_n)^{-1/2}$ ile ölçeklenmiş $X_{k+1} = \frac12(\mu_kX_k + \mu_k^{-1}X_k^{-*})$ adımının neden yardımcı olduğunu açıklayın.
:::
