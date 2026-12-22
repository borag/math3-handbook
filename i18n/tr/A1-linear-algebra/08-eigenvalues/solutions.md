---
title: Çözümler
source: content/A1-linear-algebra/08-eigenvalues/solutions.md
source_hash: "b33b20e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eig-eigenvectors
1. Evet. $\begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix}(1, -1) = (2, -2) = 2(1, -1)$, yani özdeğer 2'dir.
2. @prop:eig-powers gereğince, $A^4\mathbf{v} = 3^4\mathbf{v} = 81\mathbf{v}$ ve $(A - 5I)\mathbf{v} = (3 - 5)\mathbf{v} = -2\mathbf{v}$.
3. Yansıma, $x$ ekseninin her vektörünü korur, bu yüzden $(1, 0)$, 1 için bir özvektördür. $y$ ekseninin her vektörünü ters çevirir, bu yüzden $(0, 1)$, $-1$ için bir özvektördür. Matris $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$'dir.
:::

::: answer chk:eig-charpoly
1. İz 3, determinant $2 - 6 = -4$'tür. Bu yüzden $p(\lambda) = \lambda^2 - 3\lambda - 4 = (\lambda - 4)(\lambda + 1)$. Özdeğerler 4 ve $-1$'dir.
2. @thm:trace-det-eigenvalues gereğince iz $1 + 1 + 3 = 5$, determinant $1 \cdot 1 \cdot 3 = 3$'tür.
3. Matris üst üçgendir, bu yüzden @prop:eig-triangular gereğince özdeğerleri 2, $-1$ ve 5'tir.
:::

::: answer chk:eig-eigenspaces
1. $5I$ için $5I - 5I = 0$ matrisinin rankı 0'dır, yani $E_5 = \mathbb{R}^2$. $\begin{bmatrix} 5 & 1 \\ 0 & 5 \end{bmatrix}$ için $A - 5I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ matrisinin rankı 1'dir ve $E_5$, $x$ eksenidir.
2. Hayır. @prop:eig-union-independent gereğince özuzayların boyutlarının toplamı en çok 3'tür, oysa $2 + 2 + 2 = 6$.
3. Hayır. $A(\mathbf{u} + \mathbf{v}) = \mu(\mathbf{u} + \mathbf{v})$ ise $2\mathbf{u} + 7\mathbf{v} = \mu\mathbf{u} + \mu\mathbf{v}$ olur, yani $(2 - \mu)\mathbf{u} + (7 - \mu)\mathbf{v} = \mathbf{0}$. @thm:eigenvectors-independent gereğince iki katsayı da 0'dır, yani $\mu = 2$ ve $\mu = 7$ olur. Bu imkânsızdır.
:::

::: answer chk:eig-diagonalization
1. Özdeğerler 1 ve 3'tür. 1 için $A - I = \begin{bmatrix} 0 & 2 \\ 0 & 2 \end{bmatrix}$ matrisi $(1, 0)$ verir. 3 için $A - 3I = \begin{bmatrix} -2 & 2 \\ 0 & 0 \end{bmatrix}$ matrisi $(1, 1)$ verir. Böylece $P = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ ve $D = \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix}$. Kontrol: $AP = \begin{bmatrix} 1 & 3 \\ 0 & 3 \end{bmatrix} = PD$.
2. Evet. Üç farklı özdeğeri vardır, bu yüzden @cor:distinct-eigenvalues uygulanır.
3. $A^2 = PD^2P^{-1} = PIP^{-1} = I$.
:::

::: answer chk:eig-multiplicities
1. Tek özdeğer 3'tür ve cebirsel katlılığı 3'tür. $A - 3I$ matrisinin sıfırdan farklı tek satırı $(0, 1, 0)$'dır, bu yüzden rankı 1'dir ve geometrik katlılık 2'dir. $2 < 3$ olduğu için matris köşegenleştirilemez.
2. @thm:multiplicity-bound gereğince 1 ya da 2'dir.
3. Her $b$ için. 1 ve 4 özdeğerleri farklıdır, bu yüzden @cor:distinct-eigenvalues uygulanır.
:::

::: answer chk:eig-complex
1. İz 2, determinant 2'dir. Bu yüzden $\lambda^2 - 2\lambda + 2 = 0$ ve $\lambda = 1 \pm i$. Modül $\sqrt{2}$'dir, argümanlar $\pm 45^\circ$'dir. Matris, $45^\circ$ dönmenin $\sqrt{2}$ katıdır.
2. @prop:eig-conjugate gereğince üçüncü özdeğer $1 - i$'dir. İz $2 + (1 + i) + (1 - i) = 4$, determinant $2(1 + i)(1 - i) = 4$'tür.
3. Özdeğerler gerçek olmasaydı, çarpımı $\lambda\bar{\lambda} = |\lambda|^2 \ge 0$ olan bir $\lambda, \bar{\lambda}$ çifti olurlardı. Ama çarpım $\det A < 0$'dır. Demek ki gerçektirler ve çarpımları negatif olduğundan biri pozitif, biri negatiftir.
:::

::: answer chk:eig-recurrences
1. $\mathbf{u}_k = (a_{k+1}, a_k)$ ile $A = \begin{bmatrix} 3 & -2 \\ 1 & 0 \end{bmatrix}$ ve $p_A(\lambda) = \lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$. Özdeğerler 1 ve 2'dir.
2. $a_k = c_1 + c_2 2^k$, $c_1 + c_2 = 1$ ve $c_1 + 2c_2 = 3$. Böylece $c_2 = 2$, $c_1 = -1$ ve $a_k = 2^{k+1} - 1$. Kontrol: $a_2 = 3 \cdot 3 - 2 \cdot 1 = 7 = 2^3 - 1$.
3. Bu indirgeme bağıntısı, aynı $F$ matrisiyle Fibonacci kuralıdır. Bu yüzden büyümeyi $\varphi \approx 1.618$ belirler. Aslında $L_k = \varphi^k + \psi^k$.
:::

::: answer chk:eig-power
1. $A\mathbf{x}_0 = (2, 1)$, ölçeklenince $(1, 0.5)$. Sonra $A\mathbf{x}_1 = (2, 0.5)$, ölçeklenince $(1, 0.25)$. Yöntem, 2 özdeğerini $(1, 0)$ özvektörüyle bulur ve ikinci eleman her adımda $1/2$ oranıyla yarıya iner.
2. Oran $9/10$'dur ve $0.9^k = 10^{-3}$ eşitliği $k = 3/\log_{10}(10/9) \approx 66$ adımda sağlanır.
3. 2'ye yakın ama 2'ye eşit olmayan bir sayı, örneğin $\sigma = 1.9$. $\sigma = 2$ değeri $B - 2I$ matrisini tekil yapar ve 3. adımın sisteminin tek çözümü olmaz. $\sigma = 1.9$ ile 1, 2, 4 özdeğerlerine uzaklıklar 0.9, 0.1 ve 2.1'dir ve oran $0.1/0.9 \approx 0.11$'dir.
:::

## Alıştırmalar

::: solution exr:eig-find-two
1. $p(\lambda) = \lambda^2 - 4\lambda + 3 = (\lambda - 3)(\lambda - 1)$. 3 için: $(1, 1)$. 1 için: $(1, -1)$. Toplam $4 = \operatorname{tr} A$ ve çarpım $3 = \det A$'dır.
2. $p(\lambda) = \lambda^2 - 3\lambda + 2 = (\lambda - 1)(\lambda - 2)$. 1 için: $A - I = \begin{bmatrix} 4 & -2 \\ 6 & -3 \end{bmatrix}$ matrisi $(1, 2)$ verir ve $A(1, 2) = (1, 2)$. 2 için: $A - 2I = \begin{bmatrix} 3 & -2 \\ 6 & -4 \end{bmatrix}$ matrisi $(2, 3)$ verir ve $A(2, 3) = (4, 6)$. Toplam 3, çarpım 2'dir.
3. Yine $p(\lambda) = \lambda^2 - 3\lambda + 2$ ve özdeğerler 1 ile 2'dir. 1 için: $(1, 1)$ ve $A(1, 1) = (1, 1)$. 2 için: $(1, 2)$ ve $A(1, 2) = (2, 4)$.
:::

::: solution exr:eig-test-vectors
$A(1, 1, 0) = (3, 3, 0)$, yani $(1, 1, 0)$, 3 için bir özvektördür. $A(1, -1, 0) = (-1, 1, 0)$, $-1$ için bir özvektördür. $A(0, 0, 1) = (0, 0, 3)$, 3 için bir özvektördür. $A(1, 0, 0) = (1, 2, 0)$, $(1, 0, 0)$'ın katı değildir, bu yüzden özvektör değildir. $A - 3I = \begin{bmatrix} -2 & 2 & 0 \\ 2 & -2 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ matrisinin rankı 1'dir, bu yüzden $E_3$'ün boyutu 2'dir ve tabanı $(1, 1, 0)$, $(0, 0, 1)$'dir.
:::

::: solution exr:eig-charpoly-three
1. Matris üçgendir, bu yüzden $p(\lambda) = (\lambda - 1)(\lambda - 4)(\lambda - 6)$ ve özdeğerler 1, 4 ve 6'dır.
2. İz 6'dır. 2 boyutlu esas minörler $M_{11} = 0 \cdot 6 - (-11) \cdot 1 = 11$, $M_{22} = 0 \cdot 6 - 6 \cdot 0 = 0$ ve $M_{33} = 0 \cdot 0 - 0 \cdot 1 = 0$'dır, toplamları 11'dir. İlk satır boyunca $\det A = 6 \cdot (1 \cdot 1 - 0 \cdot 0) = 6$. Böylece $p(\lambda) = \lambda^3 - 6\lambda^2 + 11\lambda - 6 = (\lambda - 1)(\lambda - 2)(\lambda - 3)$ ve özdeğerler 1, 2 ve 3'tür. Bu matris, @sec:recurrences kısmındaki gibi, polinomun bir eşlik matrisidir.
:::

::: solution exr:eig-from-trace-det
1. $\lambda^2 - 5\lambda + 6 = (\lambda - 2)(\lambda - 3)$, yani özdeğerler 2 ve 3'tür.
2. Bir cevap $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$'dir. İzi 2, determinantı $-3$'tür, bu yüzden $p(\lambda) = \lambda^2 - 2\lambda - 3 = (\lambda - 3)(\lambda + 1)$.
3. $\operatorname{tr} A = 2 + 2 - 1 = 3$ ve $\det A = 2 \cdot 2 \cdot (-1) = -4$. $\det A \neq 0$ olduğu için matris tersinirdir.
:::

::: solution exr:eig-diagonalize-two
İz 2, determinant $-3$'tür, bu yüzden özdeğerler 3 ve $-1$'dir. 3 için $A - 3I = \begin{bmatrix} -2 & 4 \\ 1 & -2 \end{bmatrix}$ matrisi $(2, 1)$ verir. $-1$ için $A + I = \begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$ matrisi $(2, -1)$ verir. Böylece
$$ P = \begin{bmatrix} 2 & 2 \\ 1 & -1 \end{bmatrix} , \quad D = \begin{bmatrix} 3 & 0 \\ 0 & -1 \end{bmatrix} , \quad P^{-1} = \frac{1}{4}\begin{bmatrix} 1 & 2 \\ 1 & -2 \end{bmatrix} , $$
ve
$$ A^k = PD^kP^{-1} = \frac{1}{4}\begin{bmatrix} 2 \cdot 3^k + 2(-1)^k & 4 \cdot 3^k - 4(-1)^k \\ 3^k - (-1)^k & 2 \cdot 3^k + 2(-1)^k \end{bmatrix} . $$
$k = 3$ için bu $\begin{bmatrix} 13 & 28 \\ 7 & 13 \end{bmatrix}$ verir. Çarpımlarla: $A^2 = \begin{bmatrix} 5 & 8 \\ 2 & 5 \end{bmatrix}$ ve $A^3 = A^2A = \begin{bmatrix} 13 & 28 \\ 7 & 13 \end{bmatrix}$.
:::

::: solution exr:eig-complex-two
İz 4, determinant $3 + 2 = 5$'tir. Bu yüzden $\lambda^2 - 4\lambda + 5 = 0$ ve $\lambda = 2 \pm i$, modül $\sqrt{5}$'tir. $\lambda = 2 - i$ için $A - \lambda I = \begin{bmatrix} -1 + i & -2 \\ 1 & 1 + i \end{bmatrix}$ matrisinin ikinci satırı $v_1 = -(1 + i)v_2$ verir, yani $\mathbf{v} = (-1 - i, 1)$. Sonra $\mathbf{x} = (-1, 1)$, $\mathbf{y} = (-1, 0)$, $a = 2$, $b = 1$ ve
$$ P = \begin{bmatrix} -1 & -1 \\ 1 & 0 \end{bmatrix} , \qquad C = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix} . $$
$AP$ ve $PC$ ikisi de $\begin{bmatrix} -3 & -1 \\ 2 & -1 \end{bmatrix}$'e eşittir.
:::

::: solution exr:eig-polynomial
1. @prop:eig-powers gereğince her $j$ için $A^j\mathbf{v} = \lambda^j\mathbf{v}$ ve $I\mathbf{v} = \mathbf{v}$. Böylece $q(A)\mathbf{v} = \sum_j c_jA^j\mathbf{v} = \sum_j c_j\lambda^j\mathbf{v} = q(\lambda)\mathbf{v}$.
2. $q(t) = t^3 - 2t + 1$ ile $A$'nın $(1, 1)$ ve $(1, -2)$ özvektörleri $q(5) = 116$ ve $q(2) = 5$ özdeğerlerini verir. Kontrol: $A^3 - 2A + I = \begin{bmatrix} 79 & 37 \\ 74 & 42 \end{bmatrix}$ matrisinin izi $121 = 116 + 5$'tir.
3. $q(t) = t^2 - t$ olsun. O zaman $q(A) = A^2 - A = 0$. Bir $\mathbf{v}$ özvektörü için 1. madde $\mathbf{0} = q(A)\mathbf{v} = (\lambda^2 - \lambda)\mathbf{v}$ verir. $\mathbf{v} \neq \mathbf{0}$ olduğundan $\lambda^2 = \lambda$, yani $\lambda = 0$ ya da $\lambda = 1$.
:::

::: solution exr:eig-transpose
1. $\lambda I - A^{\mathsf T} = (\lambda I - A)^{\mathsf T}$ ve @prop:det-transpose gereğince iki matrisin determinantı aynıdır.
2. $A^{\mathsf T} = \begin{bmatrix} 4 & 2 \\ 1 & 3 \end{bmatrix}$. 5 için: $A^{\mathsf T} - 5I = \begin{bmatrix} -1 & 2 \\ 1 & -2 \end{bmatrix}$ matrisi $(2, 1)$ verir. 2 için: $A^{\mathsf T} - 2I = \begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$ matrisi $(1, -1)$ verir. Özdeğerler $A$'nınkilerle aynıdır ama özvektörler aynı değildir.
3. $(2, 1) \cdot (1, -2) = 0$. Genel olarak $A^{\mathsf T}\mathbf{w} = 5\mathbf{w}$ ve $A\mathbf{v} = 2\mathbf{v}$ olsun. O zaman $5\,\mathbf{w} \cdot \mathbf{v} = (A^{\mathsf T}\mathbf{w}) \cdot \mathbf{v} = \mathbf{w} \cdot A\mathbf{v} = 2\,\mathbf{w} \cdot \mathbf{v}$, yani $\mathbf{w} \cdot \mathbf{v} = 0$.
:::

::: solution exr:eig-nilpotent
1. $N\mathbf{v} = \lambda\mathbf{v}$ ve $\mathbf{v} \neq \mathbf{0}$ ise $\mathbf{0} = N^k\mathbf{v} = \lambda^k\mathbf{v}$, yani $\lambda = 0$. Ve 0 bir özdeğerdir, çünkü $(\det N)^k = \det N^k = 0$ olduğundan $N$ tekildir (@prop:eig-zero-singular).
2. $N = PDP^{-1}$ ise $D$'nin köşegen elemanları $N$'nin özdeğerleridir, bu yüzden 1. maddeden $D = 0$ ve $N = P0P^{-1} = 0$.
3. $N$ köşegeni sıfır olan bir üçgen matristir, bu yüzden $p_N(\lambda) = \lambda^3$. Sonra $N^2 = \begin{bmatrix} 0 & 0 & 3 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ ve $N^3 = N^2N = 0$.
:::

::: solution exr:eig-projection
1. $\mathbf{x} = P\mathbf{x} + (\mathbf{x} - P\mathbf{x})$ açıktır. Sonra $P(P\mathbf{x}) = P^2\mathbf{x} = P\mathbf{x}$ ve $P(\mathbf{x} - P\mathbf{x}) = P\mathbf{x} - P^2\mathbf{x} = \mathbf{0}$.
2. 1\. maddeden $E_1$ ve $E_0$ özuzayları birlikte $\mathbb{R}^n$'yi gerer (biri $\{\mathbf{0}\}$ ise öbürü $\mathbb{R}^n$'nin tamamıdır). Tabanları @prop:eig-union-independent gereğince bağımsız bir liste oluşturur, yani $\mathbb{R}^n$'nin bir tabanını verir ve $P$ köşegenleştirilebilirdir. O zaman $\operatorname{tr} P$ özdeğerlerin toplamıdır, yani $\dim E_1$. Her $P\mathbf{x}$, $E_1$ içindedir ve $E_1$ içindeki her $\mathbf{y}$, $P\mathbf{y}$'dir. Bu yüzden $E_1$, $P$'nin sütun uzayıdır ve $\dim E_1 = \operatorname{rank} P$.
3. İz $\frac{4}{5} + \frac{1}{5} = 1$'dir ve ikinci sütun birincinin yarısı olduğundan rank 1'dir.
:::

::: solution exr:eig-double-root
1. $a_k = r^k$ için: $p\,r^{k+1} + q\,r^k = r^k(2r^2 - r^2) = r^{k+2}$. $a_k = k\,r^k$ için: $p(k + 1)r^{k+1} + qk\,r^k = r^{k+2}(2k + 2 - k) = (k + 2)r^{k+2}$.
2. 1\. madde ve doğrusallık gereğince, her $c_1, c_2$ için $(c_1 + c_2 k)r^k$ bir çözümdür. $a_0$ ve $a_1$ verilince $c_1 = a_0$ ve $c_2 = a_1/r - a_0$ seçin, böylece ilk iki terim tutar. Bir çözüm, $k$ üzerinden tümevarımla, ilk iki terimiyle belirlenir. Bu yüzden çözüm $(c_1 + c_2 k)r^k$'ye eşittir.
3. Burada $r = 2$, $c_1 = 0$ ve $c_2 = \frac{1}{2}$, yani $a_k = k\,2^{k-1}$, @ex:eig-repeated-root içindeki gibi.
:::

::: solution exr:eig-two-state
1. $M(b, a) = ((1 - a)b + ab, ab + (1 - b)a) = (b, a)$, yani $(b, a)$, 1 için bir özvektördür. $M(1, -1) = (1 - a - b, a - 1 + b) = (1 - a - b)(1, -1)$, yani $(1, -1)$, $1 - a - b$ için bir özvektördür. İki özdeğerin toplamı da $2 - a - b$ izini verir.
2. $0 < a + b < 2$ olduğundan $-1 < 1 - a - b < 1$. $(1, 0) = \frac{1}{a + b}(b, a) + \frac{a}{a + b}(1, -1)$ yazın. @prop:eig-recurrence gereğince $M^k(1, 0) = \frac{1}{a + b}(b, a) + \frac{a}{a + b}(1 - a - b)^k(1, -1)$, bu da $\frac{1}{a + b}(b, a)$'ya yaklaşır.
3. Limit $\frac{1}{0.4}(0.3, 0.1) = (0.75, 0.25)$'tir.
:::

::: solution exr:eig-defective-family
Matris üçgendir, bu yüzden $p_A(t) = (t - 1)^2(t - 2)$. 2 özdeğerinin iki katlılığı da 1'dir. 1 özdeğeri için cebirsel katlılık 2'dir ve $A - I = \begin{bmatrix} 0 & a & b \\ 0 & 0 & c \\ 0 & 0 & 1 \end{bmatrix}$. $a = 0$ ise satırları $(0, 0, 1)$'in katlarıdır, rank 1'dir ve geometrik katlılık 2'dir. $a \neq 0$ ise $(0, a, b)$ ve $(0, 0, 1)$ satırları bağımsızdır, rank 2'dir ve geometrik katlılık 1'dir. @cor:eig-diagonalizable-multiplicities gereğince, her $b$ ve $c$ için $A$ ancak ve ancak $a = 0$ ise köşegenleştirilebilirdir.
:::

::: solution exr:eig-commuting
1. $A\mathbf{v} = \lambda\mathbf{v}$ olsun. O zaman $A(B\mathbf{v}) = BA\mathbf{v} = \lambda B\mathbf{v}$, yani $B\mathbf{v}$, $E_\lambda(A)$ içindedir.
2. $A$'nın her özdeğerinin cebirsel katlılığı 1'dir, bu yüzden @thm:multiplicity-bound gereğince $A$'nın her özuzayı bir doğrudur. $\mathbf{v}$, $A$'nın bir özvektörü ise 1. maddeden $B\mathbf{v}$, $\mathbf{v}$'nin doğrusu üzerindedir, yani bir $\mu$ sayısı için $B\mathbf{v} = \mu\mathbf{v}$. $\mathbf{v} \neq \mathbf{0}$ olduğundan, $\mathbf{v}$, $B$'nin de bir özvektörüdür ($\mu = 0$ olabilir).
3. $P$'nin sütunları $A$'nın özvektörlerinden oluşan bir taban olsun. 2. maddeden bunlar $B$'nin de özvektörleridir, bu yüzden @thm:diagonalizable-criterion gereğince $P^{-1}AP$ ve $P^{-1}BP$ ikisi de köşegendir.
:::

::: hint exr:eig-shifted-power
1. $\mathbf{x}_0 = \frac{1}{2}(1, 1) + \frac{1}{2}(1, -1)$ yazılırsa $\mathbf{x}_k$, $(1 + 0.9^k, 1 - 0.9^k)$'nın bir katıdır ve hata $2 \cdot 0.9^k/(1 + 0.9^k)$'dir. Hata 182 adımdan sonra $10^{-8}$'in altına düşer.
2. $G - 0.85I$'nın özdeğerleri 0.15 ve 0.05'tir, oranları $1/3$'tür ve özvektörler değişmez. Hata yaklaşık $2 \cdot 3^{-k}$'dir ve 18 adım yeter.
3. $G - 0.95I = 0.05\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrisinin özdeğerleri aynı büyüklükte olan $0.05$ ve $-0.05$'tir. Yinelemeler, @ex:eig-power-fail içindeki gibi, $(1, 0)$ ile $(0, 1)$ arasında gidip gelir.
:::

::: solution exr:eig-cayley-hamilton
1. $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ için $A^2 = \begin{bmatrix} a^2 + bc & ab + bd \\ ac + cd & bc + d^2 \end{bmatrix}$ ve $(a + d)A = \begin{bmatrix} a^2 + ad & ab + bd \\ ac + cd & ad + d^2 \end{bmatrix}$. Fark $(bc - ad)I = -(\det A)I$'dır.
2. 1\. madde $A\big((\operatorname{tr} A)I - A\big) = (\det A)I$ verir, yani $A^{-1} = \frac{1}{\det A}\big((\operatorname{tr} A)I - A\big)$. $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için bu $\frac{1}{10}\begin{bmatrix} 3 & -1 \\ -2 & 4 \end{bmatrix}$'dir ve $A$ çarpı bu matris $I$'dır.
3. $A = PDP^{-1}$ olsun. O zaman $A^j = PD^jP^{-1}$, yani $p_A(A) = P\,p_A(D)\,P^{-1}$. $p_A(D)$ matrisi, elemanları $p_A(d_i)$ olan köşegen bir matristir ve her $d_i$ bir özdeğer olduğundan bu elemanlar 0'dır. Böylece $p_A(A) = 0$. Bu önerme bütün kare matrisler için geçerlidir. Cayley-Hamilton teoremidir ve bu bölümün notları tarihçesini anlatır.
:::

::: hint exr:eig-gershgorin
1. $i$. satır $(\lambda - a_{ii})v_i = \sum_{j \neq i} a_{ij}v_j$ verir. Mutlak değerleri alın, $|v_j| \le |v_i|$ kullanın ve $|v_i| > 0$ ile bölün.
2. Diskler 10, 5, 1 merkezlidir ve yarıçapları 1, 2, 1'dir. Gerçek doğru üzerinde $[9, 11]$, $[3, 7]$ ve $[0, 2]$ aralıklarını kaplarlar ve kesişmezler. Hesaplanan özdeğerler yaklaşık $10.197$, $5.045$ ve $0.758$'dir, her diskte bir tane. Üçüncü diskin 0'a değdiğine dikkat edin, bu yüzden diskler tek başına matrisin tersinir olduğunu ispatlamaz.
3. Her $i$ için $|a_{ii}| > R_i$ ise 0 hiçbir diskte değildir, yani 0 bir özdeğer değildir. @prop:eig-zero-singular kullanın.
:::

::: hint exr:eig-ab-ba
1. Çarpın: iki taraf da $\begin{bmatrix} AB & ABA \\ B & BA \end{bmatrix}$'dir.
2. $S = \begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix}$ matrisinin tersi $\begin{bmatrix} I_m & -A \\ 0 & I_n \end{bmatrix}$'dir, bu yüzden iki blok matris benzerdir. Birincisi, köşegen blokları $AB$ ve $0_n$ olan blok alt üçgen bir matristir, dolayısıyla karakteristik polinomu $t^n p_{AB}(t)$'dir. @exr:block-triangular kullanmak için devriğini alın. İkincisi $t^m p_{BA}(t)$ verir.
3. $m = 1$, $A = \mathbf{w}^{\mathsf T}$ ve $B = \mathbf{u}$ alın. O zaman $AB = \mathbf{w} \cdot \mathbf{u}$, $1 \times 1$ boyutundadır ve $BA = \mathbf{u}\mathbf{w}^{\mathsf T}$, yani $p_{\mathbf{u}\mathbf{w}^{\mathsf T}}(t) = t^{n-1}(t - \mathbf{w} \cdot \mathbf{u})$. $p_{I + M}(t) = \det((t - 1)I - M) = p_M(t - 1)$ olduğundan, $I + \mathbf{u}\mathbf{w}^{\mathsf T}$ matrisinin özdeğerleri bu sayıların 1 fazlasıdır ve katlılıkları aynıdır. Bu yüzden @thm:trace-det-eigenvalues gereğince determinant $1^{n-1}(1 + \mathbf{w} \cdot \mathbf{u})$'dur.
:::
