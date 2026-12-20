---
title: Ortogonal tabanlar
source: content/A2-advanced-linear-algebra/10-forms/02-form-orthogonal-bases.md
source_hash: "cbd41909"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Teorem

$v_1, \dots, v_n$ tabanı, $i \neq j$ için $B(v_i, v_j) = 0$ olduğunda $B$ için ortogonaldir. O zaman $B$'nin matrisi köşegendir ve $x$ ile $y$ koordinatlar olmak üzere,
$$ B(u, v) = d_1x_1y_1 + \dots + d_nx_ny_n, \qquad d_k = B(v_k, v_k) . $$
Böyle bir tabana yalnızca simetrik bir form sahip olabilir, çünkü köşegen bir matris simetriktir.

::: theorem thm:form-orthogonal-basis (Ortogonal tabanlar)
$F$, $1 + 1 \neq 0$ olan bir cisim olsun ve $B$, $F$ üzerinde sonlu boyutlu bir $V$ uzayı üzerinde simetrik bir çift doğrusal form olsun. O zaman $V$'nin $B$ için ortogonal bir tabanı vardır. Matrislerle: $F$ üzerindeki her simetrik matris köşegen bir matrise kongrüenttir.
:::

::: proof
$n = \dim V$ üzerinden tümevarım kullanırız. $n = 1$ için ispatlanacak bir şey yoktur. $B = 0$ ise her taban ortogonaldir. Değilse $B(v, v) \neq 0$ olan bir $v$ vektörü vardır. Bunu görmek için $B(u, w) \neq 0$ olan $u$ ve $w$ alın. $B(u, u)$ ile $B(w, w)$ değerlerinin ikisi de 0 ise
$$ B(u + w, u + w) = B(u, u) + 2B(u, w) + B(w, w) = 2B(u, w) \neq 0 , $$
çünkü $F$ içinde $2 \neq 0$ olur. $v_1 = v$ ve $d_1 = B(v_1, v_1)$ olsun. $V$ içindeki her $u$ şöyle ayrışır:
$$ u = \frac{B(v_1, u)}{d_1}v_1 + \left(u - \frac{B(v_1, u)}{d_1}v_1\right) , $$
ve ikinci parça $W = \{ w : B(v_1, w) = 0 \}$ içinde yer alır. Yani $V = \operatorname{span}(v_1) \oplus W$ ve $\dim W = n - 1$. Tümevarımla, $B$'nin $W$'ye kısıtlaması için $W$'nin ortogonal bir $v_2, \dots, v_n$ tabanı vardır. Bunların her biri $v_1$'e ortogonaldir, bu yüzden $v_1, \dots, v_n$, $V$'nin ortogonal bir tabanıdır.
:::

::: lean thm:form-orthogonal-basis
:::

$1 + 1 \neq 0$ koşulu, $F$'nin karakteristiğinin 2 olmadığını söyler (@def:fld-characteristic). Bu koşul gereklidir. $\mathbb{F}_2$ üzerinde $B(x, y) = x_1y_2 + x_2y_1$ formu için her $x$ için $B(x, x) = 2x_1x_2 = 0$ olur. Ortogonal bir taban, köşegeni sıfır olan bir köşegen matris verirdi, yani $B = 0$ olurdu ve bu yanlıştır.

$\mathbb{C}$ üzerinde bir adım daha ilerleyebiliriz. $d_k \neq 0$ olan her $v_k$ yerine $v_k/\sqrt{d_k}$ koyun. O zaman matris $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$ olur; $r$ rank olmak üzere bu matriste $r$ tane 1 vardır. Yani iki karmaşık simetrik matris ancak ve ancak rankları aynıysa kongrüenttir. $\mathbb{R}$ üzerinde yalnızca pozitif sayıların karekökü vardır ve ulaşabileceğimiz en iyi sonuç $1$, $-1$ ve $0$ elemanlarıdır. Bunların sayılarının tabana bağlı olmadığı @sec:form-inertia kısmında gösterilir.

## Simetrik yok etme

İspat bir algoritmadır ve matrislerde iki taraftan yapılan Gauss yok etmesidir. $a_{11} \neq 0$ olsun. $i$. satırdan 1. satırın $a_{i1}/a_{11}$ katını çıkarmak, elemanter bir $E$ matrisiyle $E^{\mathsf T}A$ çarpımıdır. Aynı işlemi sütunlara uygulamak, $A$'ya kongrüent ve simetrik olan $E^{\mathsf T}AE$ matrisini verir. Bunu her $i > 1$ için yaptıktan sonra, birinci satır ve sütun $a_{11}$ dışında sıfırdır. Sonra sağ alt blokta aynı işlemi yineleriz. Sıfır olan bir pivot, iki onarımdan birini gerektirir. Sonraki köşegen elemanlarından biri sıfırdan farklıysa iki taban vektörünün yerini değiştiririz. Hepsi sıfırsa ama bir $a_{kj} \neq 0$ varsa, ispattaki gibi $v_k$ yerine $v_k + v_j$ koyarız ve yeni pivot $2a_{kj}$ olur.

::: algorithm alg:form-inertia (Simetrik yok etme)
1. girdi: $1 + 1 \neq 0$ olan bir cisim üzerinde simetrik $n \times n$ matris $A$
2. $P \leftarrow I$
3. $k = 1, \dots, n$ için:
4. | bir $j > k$ için $a_{kk} = 0$ ve $a_{jj} \neq 0$ ise: $v_k$ ile $v_j$'nin yerini değiştirin
5. | değilse bir $j > k$ için $a_{kk} = 0$ ve $a_{kj} \neq 0$ ise: $v_k \leftarrow v_k + v_j$
6. | $a_{kk} \neq 0$ ise:
7. | | $i = k + 1, \dots, n$ için: $v_i \leftarrow v_i - (a_{ik}/a_{kk})v_k$
8. $d = (a_{11}, \dots, a_{nn})$ ve $P$'yi döndürün
:::

Bir taban vektörü üzerindeki her adım, $A$ üzerinde aynı satır ve sütun işlemiyle, $P$ üzerinde ise sütun işlemiyle etki eder. Sonunda $P^{\mathsf T}AP = \operatorname{diag}(d)$ olur. Maliyet, $F$ içinde $O(n^3)$ işlemdir. Onarım gerekmediğinde bu, $L = P^{-1}$ alt üçgen olmak üzere $A = LDL^{\mathsf T}$ ayrışımıdır. Pozitif tanımlı bir $A$ için pivotlar pozitiftir ve $LD^{1/2}$, A1'deki Cholesky çarpanıdır (@alg:cholesky).

Go paketi `forms`, Bölüm 1'deki `field` paketinin her cismi üzerinde çalışır, bu yüzden aynı kod $\mathbb{Q}$ üzerinde kesin kesirlerle ve $\mathbb{F}_p$ üzerinde çalışır.

```go file=examples/A2/forms/forms.go region=inertia
for k := 0; k < n; k++ {
    if f.IsZero(b[k][k]) {
        j := k + 1 // look for a later nonzero diagonal entry
        for j < n && f.IsZero(b[j][j]) {
            j++
        }
        if j < n {
            swap(b, p, k, j)
        } else {
            j = k + 1 // look for a nonzero entry in row k
            for j < n && f.IsZero(b[k][j]) {
                j++
            }
            if j == n {
                continue // v_k is orthogonal to v_k, ..., v_n
            }
            addMultiple(f, b, p, k, j, f.One()) // b_kk becomes 2 b_kj
            if f.IsZero(b[k][k]) {
                return nil, nil, ErrCharTwo
            }
        }
    }
    inv := f.Inv(b[k][k])
    for i := k + 1; i < n; i++ {
        if !f.IsZero(b[i][k]) {
            addMultiple(f, b, p, i, k, f.Neg(f.Mul(b[i][k], inv)))
        }
    }
}
```

Karakteristik 2'de “$v_k \leftarrow v_k + v_j$” adımı $2a_{kj} = 0$ pivotunu verir ve fonksiyon `ErrCharTwo` döndürür. Testler, çok sayıda sıfır köşegen elemanı içeren rastgele matrisler için $\mathbb{Q}$, $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerinde $P^{\mathsf T}AP = \operatorname{diag}(d)$ eşitliğini kontrol eder.

::: example ex:form-elimination (Elle simetrik yok etme)
$\mathbb{Q}$ üzerinde $A = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & 5 \\ 3 & 5 & 6 \end{pmatrix}$ olsun. İlk pivot 1'dir. 1. satırı ve sütunu temizlemek $\begin{pmatrix} 0 & -1 \\ -1 & -3 \end{pmatrix}$ bloğunu bırakır. Bu bloğun ilk köşegen elemanı 0, ikincisi $-3$'tür, bu yüzden $v_2$ ile $v_3$'ün yerini değiştiririz. Bu, $\begin{pmatrix} -3 & -1 \\ -1 & 0 \end{pmatrix}$ verir ve bir adım daha $0 - (-1)^2/(-3) = \frac13$ bırakır. Böylece $d = (1, -3, \frac13)$ olur. Kontrol edin: $1 \cdot (-3) \cdot \frac13 = -1$ çarpımı $\det A$'dır ve olması gereken de budur, çünkü burada $\det P = \pm1$'dir. @fig:form-elimination içindeki resim adımları gösterir.
:::

::: figure fig:form-elimination {fig=a2-form-elimination width=0.95}
@ex:form-elimination örneğindeki matris üzerinde simetrik yok etme. Her adım bir satır işlemi ve aynı sütun işlemini yapar, bu yüzden sıradaki her matris simetriktir ve $A$'ya kongrüenttir. Renkli: adımın pivotu. Gri: adımın sıfır yaptığı elemanlar. Son matrisin köşegeni $(1, -3, \frac13)$'tür.
:::

::: check chk:form-orthogonal-bases
$Q(x) = x_1^2 + 6x_1x_2 + 5x_2^2$ formu için $\mathbb{R}^2$'nin ortogonal bir tabanını ve bu tabanda köşegen matrisi bulun.
:::
