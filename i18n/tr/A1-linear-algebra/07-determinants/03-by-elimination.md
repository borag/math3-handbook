---
title: Yok etmeyle hesaplama
source: content/A1-linear-algebra/07-determinants/03-by-elimination.md
source_hash: "44863821"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:det-unique ispatı bir determinantı satır işlemleriyle hesaplar. İndirgenmiş basamak biçimine ihtiyaç duymaz. Bir basamak biçimi yeterlidir, çünkü bir üçgen matrisin determinantı köşegen elemanlarının çarpımıdır.

::: proposition prop:triangular-det (Üçgen matrisler)
$A$ üst üçgen ya da alt üçgen ise $\det A = a_{11} a_{22} \cdots a_{nn}$ olur.
:::

::: proof
$A$ üst üçgen olsun. Önce hiçbir köşegen elemanın 0 olmadığını varsayalım. $n$. satırın katlarını üstündeki satırlardan çıkararak $n$. sütunu köşegenin üstünde sıfırlayın. Sonra $n - 1$. satırı kullanarak $n - 1$. sütunu köşegenin üstünde sıfırlayın ve bunu 2. satıra kadar sürdürün. Bu işlemler determinantı değiştirmez (@prop:axiom-consequences) ve köşegeni de değiştirmez, çünkü $k$. satırın $a_{kk}$ elemanının solunda sıfırlar vardır. Sonuç, köşegeninde $a_{11}, \dots, a_{nn}$ bulunan köşegen matristir. 1. kural ile her $k$. satırdan $a_{kk}$ çarpanını dışarı alın. Geriye $\det I = 1$ kalır.

Şimdi $a_{kk} = 0$ olan son yer $k$ olsun. $k$. satırın 1. sütundan $k$. sütuna kadar elemanları sıfırdır. Altındaki satırların köşegen elemanları sıfırdan farklıdır ve yukarıdaki gibi, $k$. satırın $k + 1, \dots, n$ sütunlarındaki elemanlarını soldan başlayarak her seferinde bir sütun sıfırlar. Bunu determinantı değiştirmeden yaparlar. $k$. satır sıfır olur ve $\det A = 0$ çıkar. Bu da köşegen elemanlarının çarpımıdır. Alt üçgen bir matris için aynı akıl yürütme, alttaki satırların yerine üstteki satırlarla yürür.
:::

::: lean prop:triangular-det
:::

Böylece $\det \begin{bmatrix} 2 & 7 & -1 \\ 0 & 3 & 5 \\ 0 & 0 & 4 \end{bmatrix} = 2 \cdot 3 \cdot 4 = 24$ olur ve köşegenin üstündeki elemanların hiçbir rolü yoktur. Özellikle bir köşegen matrisin determinantı köşegeninin çarpımıdır ve Bölüm 3'ün elemanter matrisleri için şunlar geçerlidir:
$$ \det P_{ij} = -1, \qquad \det D_i(c) = c, \qquad \det E_{ij}(c) = 1 . $$ {#eq:det-elementary}
Birincisi, @prop:axiom-consequences önermesinin 2. maddesinin $I$'ya uygulanmasıdır. Diğer ikisi üçgendir.

## Pivotların çarpımı

Yok etme, satırların yerlerini değiştirerek ve satırların katlarını ekleyerek bir kare matrisi üst üçgen bir $U$ matrisine götürür. Her satır yer değiştirmesi işareti değiştirir, eklemeler hiçbir şeyi değiştirmez. Yani $A$'nın determinantı, $U$'nun determinantının işaretli hâlidir.

::: theorem thm:det-elimination (Yok etmeyle determinant)
Satır işlemleri $n \times n$ boyutlu $A$ matrisini üst üçgen bir $U$ matrisine götürsün. İşlemler $s$ satır yer değiştirmesi yapsın ve satırları sıfırdan farklı $c_1, \dots, c_k$ sayılarıyla çarpsın, diğer işlemler satırların katlarını eklesin. O zaman
$$ \det A = \frac{(-1)^s}{c_1 c_2 \cdots c_k}\, u_{11} u_{22} \cdots u_{nn} . $$
Özellikle yok etme yalnızca yer değiştirme ve ekleme kullanıyorsa $\det A$, $U$'nun köşegen elemanlarının çarpımının $(-1)^s$ katıdır.
:::

::: proof
@prop:axiom-consequences ve 1. kural gereğince her yer değiştirme determinantı $-1$ ile, her $R_i \to c_jR_i$ işlemi $c_j$ ile, her ekleme ise 1 ile çarpar. Yani $\det U = (-1)^s c_1 \cdots c_k \det A$ olur. $(-1)^s c_1 \cdots c_k \neq 0$ ile bölün ve $\det U$ için @prop:triangular-det önermesini kullanın.
:::

::: lean thm:det-elimination
:::

$A$ tersinirse $U$'nun köşegen elemanları $n$ tane [[pivot|pivot]]tur ve teorem, determinantın pivotların çarpımı olduğunu, işaretin de $(-1)^s$ olduğunu söyler. $A$ tersinir değilse $U$'nun bir köşegen elemanı 0'dır ve $\det A = 0$ olur.

::: example ex:det-elimination (Değiş tokuşsuz yok etme)
$A = \begin{bmatrix} 2 & 1 & 1 \\ 4 & -6 & 0 \\ -2 & 7 & 2 \end{bmatrix}$ olsun. $R_2 \to R_2 - 2R_1$ ve $R_3 \to R_3 + R_1$ adımları $(0, -8, -2)$ ve $(0, 8, 3)$ satırlarını verir. Sonra $R_3 \to R_3 + R_2$ adımı $(0, 0, 1)$ verir. Pivotlar $2$, $-8$ ve $1$'dir ve
$$ \det A = 2 \cdot (-8) \cdot 1 = -16 . $$
:::

::: example ex:det-exchange (Değiş tokuşlu yok etme)
$A = \begin{bmatrix} 0 & 2 & 1 \\ 1 & 1 & 1 \\ 2 & 0 & 3 \end{bmatrix}$ olsun. $(1, 1)$ elemanı 0'dır, bu yüzden 1. ve 2. satırların yerini değiştirin. Sonra $R_3 \to R_3 - 2R_1$ adımı $(0, -2, 1)$ verir ve $R_3 \to R_3 + R_2$ adımı $(0, 0, 2)$ verir. Köşegen $1, 2, 2$'dir ve bir yer değiştirme $-1$ işaretini verir: $\det A = -4$.
:::

@sec:lu kısmındaki ikinci fark matrisi $K_n$'nin pivotları $2, \tfrac32, \tfrac43, \dots, \tfrac{n+1}{n}$'dir ve yok etme yer değiştirme gerektirmez. Çarpım teleskopik olarak sadeleşir:
$$ \det K_n = \frac{2}{1} \cdot \frac{3}{2} \cdot \frac{4}{3} \cdots \frac{n+1}{n} = n + 1 . $$ {#eq:det-second-difference}
Bu, Bölüm 3'ün @exr:second-difference-lu alıştırmasında bulunan sayıdır.

## Şekil değişimi olarak yok etme

Bir satırın katını eklemek, satırlar üzerindeki paralelyüzün bir kaymasıdır. Hacmi korur ve bir ayrıtı, başka bir ayrıta paralel bir doğru boyunca oynatır. Önce aşağı, sonra yukarı yapılan tam bir yok etme, paralelyüzü ayrıtları eksenler boyunca uzanan ve uzunlukları pivotlar olan bir kutuya dönüştürür. @fig:elimination-volume, $2 \times 2$ bir matris için iki adımı gösteriyor.

::: figure fig:elimination-volume {fig=a1-elimination-volume width=1.0}
Determinantı 5 olan bir matrisin $(2, 1)$ ve $(1, 3)$ satırları için iki kayma olarak yok etme. (a) Satırlar üzerindeki paralelkenar. (b) $R_2 \to R_2 - \tfrac12 R_1$ işleminden sonra ikinci kenar $(0, \tfrac52)$ olur ve uç nokta birinci kenara paralel bir doğru boyunca oynamıştır. (c) $R_1 \to R_1 - \tfrac25 R_2$ işleminden sonra birinci kenar $(2, 0)$ olur. Dikdörtgenin kenarları pivotlar olan $2$ ve $\tfrac52$'dir ve alanı her adımda $5$'tir.
:::

## Yöntem ve maliyeti

::: algorithm alg:det-elimination (Yok etmeyle determinant)
1. $U = A$ ve $d = 1$ olsun
2. $k = 1, 2, \dots, n$ için
3. | $p \ge k$ satırları arasından $|u_{pk}|$ değeri en büyük olanı seçin
4. | $u_{pk} = 0$ ise $0$ döndürün
5. | $p \neq k$ ise $U$'nun $p$. ve $k$. satırlarının yerini değiştirin ve $d = -d$ yapın
6. | $d = d \cdot u_{kk}$ yapın
7. | $i = k + 1, \dots, n$ için $U$ içinde $R_i \to R_i - (u_{ik}/u_{kk}) R_k$ uygulayın
8. $d$ değerini döndürün
:::

3\. adım, @sec:lu kısmındaki kısmi pivotlamadır: yuvarlama hatasını küçük tutmak için pivot olarak en büyük elemanı seçer. Aynı adımlar Go ile şöyledir:

```go file=examples/A1/det/det.go region=pivots
n := len(a)
u := clone(a)
d := 1.0
for k := 0; k < n; k++ {
    p := k // the row with the largest entry in column k
    for i := k + 1; i < n; i++ {
        if math.Abs(u[i][k]) > math.Abs(u[p][k]) {
            p = i
        }
    }
    if u[p][k] == 0 {
        return 0 // no pivot in column k: the matrix is singular
    }
    if p != k {
        u[k], u[p] = u[p], u[k] // a row exchange changes the sign
        d = -d
    }
    d *= u[k][k] // the pivot is a factor of det A
    for i := k + 1; i < n; i++ {
        f := u[i][k] / u[k][k]
        for j := k + 1; j < n; j++ {
            u[i][j] -= f * u[k][j] // adding a multiple of a row changes nothing
        }
    }
}
return d
```

İş, sağ taraf olmadan @prop:elimination-count önermesindeki ileri yok etmedir: yaklaşık $\tfrac23 n^3$ işlem. $n = 1000$ için bu, $10^9$'dan az işlemdir ve bir dizüstü bilgisayarda saniyenin küçük bir kesridir. Büyük matrislerin determinantlarını hesaplayan her program bunu bu yolla yapar ya da önceden hesapladığı bir $LU$ ayrışımından yapar. $PA = LU$ ise $\det A$, $U$'nun köşegen elemanlarının çarpımının $\det P = \pm 1$ katıdır.

::: pitfall pit:scaled-rows
Yok etme sırasında pivotu 1 yapmak için bir satırı pivotuna bölerseniz determinantı bir sayıyla çarpmış olursunuz. Çarpanı @thm:det-elimination teoremindeki gibi tutun ya da satırları hiç ölçeklemeyin.
:::

::: pitfall pit:small-det
Küçük bir determinant, bir matrisin tekil bir matrise yakın olduğu anlamına gelmez. Boyutu 100 olan $0.1\, I$ matrisi için $\det = 10^{-100}$'dür ama bu, $I$'nın zararsız bir katıdır ve tersi $10\, I$'dır. Bir determinant, matrisin ölçeğiyle değişir; @pit:det-scalar bunu gösterir. Bölüm 13, tekil bir matrise yakınlığı koşul sayısıyla ölçer.
:::

::: check chk:det-elimination
1. $\det \begin{bmatrix} 1 & 2 & 3 \\ 2 & 5 & 7 \\ 1 & 4 & 9 \end{bmatrix}$ değerini yok etmeyle hesaplayın.
2. $A$ üzerindeki yok etme iki satır yer değiştirmesi gerektirir ve $3$, $-1$, $2$ pivotlarını verir. $\det A$ değerini bulun.
3. Köşegeninde bir sıfır bulunan üst üçgen bir matrisin determinantı neden 0'a eşittir?
:::
