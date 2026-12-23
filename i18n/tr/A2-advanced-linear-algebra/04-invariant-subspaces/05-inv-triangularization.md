---
title: Üçgenleştirme
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/05-inv-triangularization.md
source_hash: "960ec2ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her operatörün özvektörlerden oluşan bir tabanı yoktur. Ama karmaşık sayılar üzerinde her operatörün bir üst üçgen matrisi vardır ve özdeğerler bu matrisin köşegeninde görünür. Üst üçgen bir matris, her boyuttan birer tane olmak üzere değişmez alt uzaylardan oluşan bir zincirden gelir.

::: definition def:inv-flag (Bayrak) {lean="none: Mathlib has flags only as maximal chains of an order, without the condition that V_j has dimension j"}
$\dim V = n$ olsun. Her $j$ için $\dim V_j = j$ olan bir $\{0\} = V_0 \subset V_1 \subset \dots \subset V_n = V$ alt uzay zincirine $V$ içinde bir **bayrak** (flag) denir.
:::

Bir $v_1, \dots, v_n$ tabanı $V_j = \operatorname{span}(v_1, \dots, v_j)$ bayrağını verir. Her bayrak bu biçimde bir tabandan gelir: $v_j$ vektörünü $V_j$ içinden, ama $V_{j-1}$ dışından seçin. O zaman A1, @prop:add-vector gereğince $v_1, \dots, v_j$ bağımsızdır, yani $V_j$ için bir tabandır. @fig:inv-flag içindeki resim, $\mathbb{R}^3$ içinde bir bayrağı gösteriyor.

::: figure fig:inv-flag {fig=a2-inv-flag width=0.6}
$\mathbb{R}^3$ içinde bir bayrak: $0$ noktası, $v_1$'den geçen $V_1$ doğrusu, $v_1$ ve $v_2$'den geçen $V_2$ düzlemi ve $V_3 = \mathbb{R}^3$ uzayı. Her $V_j$, $T$ altında değişmez olduğunda, $T$'nin $v_1, v_2, v_3$ tabanındaki matrisi üst üçgendir.
:::

::: proposition prop:inv-triangular-flag (Üçgen matrisler ve bayraklar) {lean="none: the statement uses flags with the condition that V_j has dimension j, which Mathlib does not have"}
$\mathcal{B} = (v_1, \dots, v_n)$, $V$ için bir taban olsun. $[T]_{\mathcal{B}}$ matrisi, ancak ve ancak her $V_j = \operatorname{span}(v_1, \dots, v_j)$ alt uzayı $T$ altında değişmez olduğunda üst üçgendir.
:::

::: proof
$[T]_{\mathcal{B}}$ matrisinin $j$. sütununda köşegenin altındaki elemanlar, ancak ve ancak $Tv_j$ vektörü $V_j$ içindeyse sıfırdır. Her $V_j$ değişmezse $Tv_j$ vektörü $V_j$ içindedir. Her $Tv_i$ vektörü $V_i$ içindeyse, $i \leq j$ için $V_i \subseteq V_j$ içindedir, yani $V_j$ değişmezdir.
:::

::: definition def:inv-triangularizable (Üçgenleştirilebilir) {lean="none: Mathlib has no triangularizable operators in the sense of a basis with an upper triangular matrix"}
Sonlu boyutlu bir uzaydaki bir $T$ operatörüne, bir taban ona üst üçgen bir matris veriyorsa **üçgenleştirilebilir** (triangularizable) denir. Bir kare matris, üst üçgen bir matrise benzerse üçgenleştirilebilirdir.
:::

Bir polinom, $F$ üzerinde, tüm $\lambda$ değerleri $F$ içinde olan $x - \lambda$ çarpanlarının çarpımı olduğunda parçalanır. Bir cisim, üzerindeki derecesi en az $1$ olan her polinomun kendi içinde bir kökü varsa cebirsel kapalıdır. Böyle bir cisim üzerinde her polinom parçalanır: bir $\lambda$ kökü için bir $x - \lambda$ çarpanını ayırın ve işlemi yineleyin. Cebirin temel teoremi gereğince $\mathbb{C}$ cismi cebirsel kapalıdır. $\mathbb{R}$ cismi değildir, çünkü $x^2 + 1$ polinomunun gerçek kökü yoktur.

::: theorem thm:inv-triangularization (Üçgenleştirme) {lean="none: Mathlib has the generalized eigenspaces that span V when the characteristic polynomial splits, but not a basis with an upper triangular matrix"}
$T$, $F$ üzerinde $1 \leq \dim V < \infty$ olan bir $V$ vektör uzayında bir operatör olsun. O zaman $T$, ancak ve ancak karakteristik polinomu $F$ üzerinde parçalanıyorsa üçgenleştirilebilirdir. $T$'nin bir üçgen matrisinin köşegeni, $T$'nin özdeğerlerini, her birini cebirsel katlılığı kadar sayıda içerir. $\mathbb{C}$ üzerinde ya da herhangi bir cebirsel kapalı cisim üzerinde her operatör üçgenleştirilebilirdir.
:::

::: proof
$\chi_T$ karakteristik polinom olsun. $[T]_{\mathcal{B}}$ matrisinin köşegeni $t_{11}, \dots, t_{nn}$ olan bir üst üçgen matris olduğunu varsayın. O zaman $xI - [T]_{\mathcal{B}}$ üst üçgendir ve determinantı köşegeninin çarpımıdır (A1, @prop:triangular-det). Yani $\chi_T = (x - t_{11}) \cdots (x - t_{nn})$ olur. Bu polinom parçalanır ve $t_{jj}$ değerleri, katlılıklarıyla birlikte $\chi_T$'nin kökleridir.

Karşıt yön için $n = \dim V$ üzerinden tümevarım kullanırız. $n = 1$ için her matris üçgendir. $n > 1$ ve $\chi_T = (x - \lambda_1) \cdots (x - \lambda_n)$ olsun. $\lambda_1$ kökü bir özdeğerdir, dolayısıyla $T$'nin bir $v_1$ özvektörü vardır ve $U = \operatorname{span}(v_1)$ değişmezdir. @cor:inv-charpoly-factors gereğince $\chi_T = (x - \lambda_1) \chi_{T/U}$ olur. İki yandaki $x - \lambda_1$ çarpanını sadeleştirirsek $\chi_{T/U} = (x - \lambda_2) \cdots (x - \lambda_n)$ buluruz ve bu polinom parçalanır. $V/U$ uzayının boyutu $n - 1$'dir. Tümevarım hipotezi gereğince bu uzayın, $T/U$'nun matrisinin üst üçgen olduğu bir $c_2, \dots, c_n$ tabanı vardır. $V$ içinden $v_j + U = c_j$ olacak biçimde $v_j$ vektörlerini seçin.

$v_1, \dots, v_n$ vektörleri $V$ için bir tabandır. $a_1 v_1 + \dots + a_n v_n = 0$ ise $a_2 c_2 + \dots + a_n c_n = 0 + U$ olur, dolayısıyla $a_2 = \dots = a_n = 0$ ve sonra $a_1 = 0$ bulunur. Bunlar, boyutu $n$ olan bir uzayda $n$ bağımsız vektördür. $j \geq 2$ için $Tv_j + U = (T/U)(c_j)$ ifadesi $c_2, \dots, c_j$ vektörlerinin bir bileşimidir, yani $Tv_j$ vektörü, $v_2, \dots, v_j$ vektörlerinin bir bileşimi artı $U$'dan bir vektördür. Böylece $Tv_j$ vektörü $\operatorname{span}(v_1, \dots, v_j)$ içindedir ve matris üst üçgendir.
:::

Matris biçiminde: $n \times n$ boyutlu her karmaşık $A$ matrisi için, $A = QTQ^{-1}$ olacak biçimde tersinir bir $Q$ ve üst üçgen bir $T$ vardır. Bölüm 9, $Q$'nun üniter seçilebileceğini gösterir. Bu, özdeğer programlarının standart çıktısı olan Schur biçimidir.

::: example ex:inv-triangularize-2 (İkiye iki bir matris)
$A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$ olsun. O zaman $\chi_A = x^2 - 4x + 4 = (x - 2)^2$ olur ve $A - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ matrisinin rankı $1$'dir. Dolayısıyla tek özvektörler $v_1 = (1, -1)$ vektörünün katlarıdır ve $A$ köşegenleştirilemez. $v_2 = (1, 0)$ alın. O zaman $Av_2 = (3, -1) = v_1 + 2v_2$ olur ve
$$ Q = \begin{bmatrix} 1 & 1 \\ -1 & 0 \end{bmatrix}, \qquad Q^{-1} A Q = \begin{bmatrix} 2 & 1 \\ 0 & 2 \end{bmatrix} . $$
:::

İspat bir algoritmadır ve deflasyon adını alır: bir özvektör bulun, onu tabanda ilk sıraya koyun ve sağ alt bloğla devam edin. Kayan noktalı hesapta her adımın özvektörü bir yinelemeden gelir. Kodumuz rastgele başlangıçlardan Rayleigh bölümü yinelemesini kullanır ve Bölüm 14 bu tür yöntemlere geri döner. Algoritma $v$ özvektörünü ilk sıraya koyar ve tabanın geri kalanını, $v_j$, $v$'nin en büyük elemanı olmak üzere, $i \neq j$ için $e_i$ standart vektörleriyle doldurur. Böylece yeni taban matrisi $P$'nin determinantı $\pm v_j \neq 0$ olur.

::: algorithm alg:inv-triangularize (Deflasyonla üçgenleştirme)
1. $T = A$ ve $Q = I$ alın
2. $k = 1, \dots, n - 1$ için
3. | $C$, $T$'nin $n - k + 1$ boyutlu sağ alt bloğu olsun
4. | $C$ için bir $\lambda$ özdeğeri ve bir $v$ özvektörü bulun
5. | $j$, $v$'nin mutlak değerce en büyük elemanının indeksi olsun
6. | $P$'nin sütunları $v$ ve $i \neq j$ için $e_i$ olsun ve $\hat{P} = \operatorname{diag}(I_{k-1}, P)$ alın
7. | $T$ yerine $\hat{P}^{-1} T \hat{P}$, $Q$ yerine $Q\hat{P}$ koyun
8. | $k$. sütunun köşegen altındaki elemanlarını $0$ yapın
9. $T$ ve $Q$'yu döndürün, burada $AQ = QT$

:::

Listedeki adım, $T$'nin $k, \dots, n$ satırlarını ve sütunlarını değiştirir. $P$, $I$'dan yalnızca bir sütunda farklı olduğu için $\hat{P}^{-1} T \hat{P}$ çarpımı bir ters gerektirmez. Her adım $Q^{-1} A Q = T$ eşitliğini korur ve $P^{-1} C P e_1 = P^{-1} C v = \lambda e_1$ olduğundan yeni $k$. sütun, yuvarlama hatası farkıyla $\lambda e_k$'dir.

```go file=examples/A2/proj/triangular.go region=deflate
// b is the lower right block of t, and b v = lambda v.
_, v, err := Eigenpair(block(t, k))
if err != nil {
    return nil, nil, err
}
j := largest(v) // v_j is not zero, so P is invertible
// left multiplication by P^-1 changes the rows k to n-1
for c := 0; c < n; c++ {
    col := make([]complex128, n-k)
    for i := range col {
        col[i] = t[k+i][c]
    }
    col = solveExchange(v, j, col)
    for i := range col {
        t[k+i][c] = col[i]
    }
}
for _, m := range []CMatrix{t, q} { // right multiplication by P
    for r := range m {
        m[r] = mulExchange(m[r], k, v, j)
    }
}
for i := k + 1; i < n; i++ { // P^-1 b P has the first column lambda e_1
    t[i][k] = 0
}
```

Testler algoritmayı $2$ ile $6$ arası boyutlardaki rastgele gerçek ve karmaşık matrislerde, bir dönmede ve tek özdeğeri olup özvektörleri yetersiz kalan bir matriste çalıştırır. $T$'nin üst üçgen olduğunu, $AQ = QT$ eşitliğini ve $A$'nın izi ile determinantının $T$ köşegeninin toplamı ve çarpımı olduğunu kontrol ederler (A1, @thm:trace-det-eigenvalues).

$\mathbb{R}$ üzerinde teorem şunu söyler: bir gerçek matris, ancak ve ancak tüm özdeğerleri gerçekse $\mathbb{R}$ üzerinde üçgenleştirilebilirdir. Düzlemin bir dönmesi böyle değildir. Ama her gerçek operatörün yine de küçük bir değişmez alt uzayı vardır.

::: proposition prop:inv-real-invariant (Gerçek operatörler) {lean="none: the proof needs a complex eigenvalue of the complexification of T and its real and imaginary parts, and it is long"}
$1 \leq \dim V < \infty$ olan bir gerçek vektör uzayı $V$ üzerindeki her $T$ operatörünün, boyutu $1$ ya da $2$ olan bir değişmez alt uzayı vardır.
:::

::: proof
$A$, $T$'nin bir tabandaki matrisi olsun. Cebirin temel teoremi gereğince karakteristik polinomunun karmaşık bir $\lambda = a + bi$ kökü vardır. $b = 0$ ise $\lambda$ gerçek bir özdeğerdir ve bir özvektör değişmez bir doğruyu gerer. $b \neq 0$ ise $x, y$, $\mathbb{R}^n$ içinde olmak üzere karmaşık bir $z = x + iy$ özvektörü alın. $Az = (a + bi)(x + iy)$ eşitliğinin gerçek ve sanal kısımları şunu verir:
$$ Ax = ax - by, \qquad Ay = bx + ay . $$
Dolayısıyla $\operatorname{span}(x, y)$ alt uzayı $A$ altında değişmezdir. $z \neq 0$ olduğu için bu alt uzay $\{0\}$ değildir ve boyutu $1$ ya da $2$'dir. $V$ içinde koordinatları $\operatorname{span}(x, y)$ içinde olan vektörler, $T$'nin değişmez alt uzayını oluşturur.
:::

Açılıştaki matris için $\lambda = 1 + i$ değerinin özvektörü $(1, -i, 0)$'dır, yani $x = (1, 0, 0)$ ve $y = (0, -1, 0)$ olur. Bunlar $z = 0$ değişmez düzlemini gerer. @thm:inv-triangularization ispatını, özvektör yerine bu önermeyi kullanarak yineleyin. Sonuç, $T$'nin matrisinin boyutu $1$ ya da $2$ olan köşegen bloklarla blok üst üçgen olduğu bir tabandır.

::: check chk:inv-triangularization
$\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ dönme matrisi $\mathbb{R}$ üzerinde üçgenleştirilebilir mi? $\mathbb{C}$ üzerinde? Üçgenleştirilebiliyorsa köşegende hangi sayılar vardır?
:::
