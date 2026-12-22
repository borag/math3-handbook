---
title: Üreteçler ve bağıntılar
source: content/A4-rings/08-modules/08-modh-presentations.md
source_hash: "427d2232"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Sunumlar

$M$, $m_1, \dots, m_n$ tarafından gerilen sonlu üreteçli bir $R$-modül olsun. @prop:modh-quotient-of-free gereğince $\pi(e_i) = m_i$ olan $\pi: R^n \to M$ dönüşümü örtendir ve $K = \ker\pi$ için $M \cong R^n / K$ olur. $K$'nin bir $(r_1, \dots, r_n)$ elemanı, üreteçler arasında bir *bağıntıdır*: $r_1 m_1 + \dots + r_n m_n = 0$. $K$ sonlu sayıda bağıntı tarafından geriliyorsa bunları bir matrisin sütunları olarak yazarız.

::: definition def:modh-presentation (Sunum matrisi)
$A$, $R$ üzerinde $n \times k$ boyutlu bir matris olsun ve $AR^k$, $R^n$'nin $A$'nın sütunları tarafından gerilen alt modülü olsun. $A$ matrisine, $R^n / AR^k$ modülünün ve ona izomorf her modülün **sunum matrisi** (presentation matrix) denir.
:::

::: lean def:modh-presentation
:::

$R^n/AR^k$ modülünün $n$ üreteci vardır: $e_1, \dots, e_n$ elemanlarının sınıfları. $k$ bağıntısı vardır: $A$'nın sütunları. Bu modül, $R^k \to R^n$, $v \mapsto Av$ dönüşümünün koçekirdeğidir. Tam dizi biçiminde şöyle yazılır:
$$ R^k \xrightarrow{\ A\ } R^n \to M \to 0 . $$

::: example ex:modh-presentations (Tam sayılar üzerinde sunumlar)
1. $1 \times 1$ boyutlu $(n)$ matrisi $\mathbb{Z}/n$ modülünü sunar: bir $e$ üreteci ve bir $ne = 0$ bağıntısı.
2. $2 \times 1$ boyutlu $\binom{2}{0}$ matrisi $\mathbb{Z}/2 \oplus \mathbb{Z}$ modülünü sunar: iki üreteç ve bir $2e_1 = 0$ bağıntısı. İkinci üretecin bağıntısı yoktur, bu yüzden $\mathbb{Z}$'nin bir kopyasını gerer.
3. $\operatorname{diag}(d_1, \dots, d_n)$ köşegen matrisi $\mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$ modülünü sunar.
4. $\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$ matrisi, @ex:modh-quotient gereğince $\mathbb{Z}^2/N \cong \mathbb{Z}/6$ modülünü sunar. Köşegen olmayan bir matris, devirli bir modülü sunabilir.
:::

$\mathbb{Z}$ üzerinde her sonlu üreteçli modülün bir sunum matrisi vardır: $K$, $\mathbb{Z}^n$'nin bir alt grubudur ve A3'teki bir sonuç gereğince sonlu üreteçlidir (@cor:fab-subgroup-fg). Genel bir halkada $K$'nin sonlu üreteçli olması gerekmez (@exr:modh-not-finitely-generated). Bölüm 11, $R$ bir Noether halkası olduğunda $K$'nin sonlu üreteçli olduğunu gösterir.

## Sunumu değiştirmek

Farklı matrisler aynı modülü sunabilir. A1'deki satır ve sütun işlemleri matrisi değiştirir ama modülü korur.

::: proposition prop:modh-change-presentation (Denk matrisler aynı modülü sunar)
$A$, $R$ üzerinde $n \times k$ boyutlu bir matris olsun. $P$ ve $Q$ da $R$ üzerinde, sırasıyla $n \times n$ ve $k \times k$ boyutlu tersinir matrisler olsun. O zaman $R^n / AR^k \cong R^n / (PAQ)R^k$ olur.
:::

::: proof
$Q$ tersinir olduğundan $v \mapsto Qv$ dönüşümü $R^k$'yi $R^k$'ye örten biçimde götürür, dolayısıyla $(AQ)R^k = A(QR^k) = AR^k$ olur. $v \mapsto Pv$ dönüşümü $R^n$'nin bir otomorfizmasıdır ve $AR^k$'yi $PAR^k$'ye örten biçimde götürür. Bu yüzden, $R^n \to R^n/PAR^k$, $v \mapsto Pv + PAR^k$ dönüşümüne birinci izomorfizma teoremi uygulanarak bir $R^n/AR^k \to R^n/PAR^k$ izomorfizması elde edilir. Bunu $A$ yerine $AQ$ için uygulayın.
:::

::: lean prop:modh-change-presentation
:::

$\mathbb{Z}$ üzerinde tersinir matrisler, determinantı $\pm 1$ olanlardır (@prop:modh-free-matrices). Dolayısıyla A3, Bölüm 8'deki elemanter işlemlere izin verilir. Bu işlemler iki satırın ya da iki sütunun yerini değiştirir, bir satırın ya da sütunun tam sayı katını bir başkasına ekler, bir satırın ya da sütunun işaretini değiştirir. A3'teki Smith biçimi (@thm:fab-smith) bu işlemlerle $A$'yı köşegen yapar, sonra modül 3. örnekteki gibi okunur. Bölüm 9, aynı şeyi her esas ideal bölgesi üzerinde yapar.

Bir operatörün modülünün sunumu A2'de zaten vardır.

::: proposition prop:modh-operator-presentation (Bir operatörün modülü)
$A$, bir $F$ cismi üzerinde $n \times n$ boyutlu bir matris olsun ve $V_A$, $x$'in $A$ olarak etki ettiği $F[x]$-modül $F^n$ olsun. O zaman $xI - A$, $V_A$'nın bir sunum matrisidir: $V_A \cong F[x]^n / (xI - A)F[x]^n$.
:::

::: proof
Bu, A2'deki @lem:rcf-presentation sonucudur. $e_i \mapsto e_i$ olan $F[x]^n \to V_A$ dönüşümü örtendir ve çekirdeği $xI - A$'nın sütunları tarafından gerilir.
:::

Böylece A2'deki rasyonel biçim, $xI - A$ sunum matrisinin $F[x]$ üzerindeki Smith biçiminin bir modül olarak okunmasıdır. Bölüm 10 bu hikâyeyi Bölüm 9'daki teoriyle anlatır.

## Tam sayılar üzerinde bir modülün mertebesi

$A$, tam sayılardan oluşan $n \times k$ boyutlu bir matris ve $M = \mathbb{Z}^n / A\mathbb{Z}^k$ olsun. $M$ sonlu mudur ve kaç elemanı vardır? Bunu yanıtlamak için sütun işlemleri yeter. Bu işlemler, @prop:modh-change-presentation ispatında $P = I$ alınarak görüldüğü gibi, sütunların gerdiği $A\mathbb{Z}^k$ alt modülünü korur. İki sütun üzerinde Öklid algoritması, A3'te olduğu gibi bir satırın bir elemanını sıfır yapar. Böylece sütunlar basamak biçimine getirilebilir: sıfırdan farklı her sütunun ilk sıfırdan farklı elemanı, yani *pivotu*, pozitiftir ve pivotlar soldan sağa doğru satırlarda aşağı iner.

::: algorithm alg:modh-quotient-order (Tam sayılar üzerinde bir modülün mertebesi)
1. $c \gets 1$, yerleştirilecek sonraki sütun
2. $c \leq k$ olduğu sürece, $1$'den $n$'ye kadar her $i$ satırı için:
3. | her $j > c$ sütunu için:
4. | | $a_{ij} \neq 0$ olduğu sürece: $q$, $a_{ic}$'nin $a_{ij}$'ye bölümü olsun, $c$ sütunundan $j$ sütununun $q$ katını çıkarın ve $c$ ile $j$ sütunlarının yerini değiştirin
5. | $a_{ic} \neq 0$ ise:
6. | | $a_{ic} < 0$ ise $c$ sütununun işaretini değiştirin
7. | | $h_i = a_{ic}$ pivotunu kaydedin ve $c \gets c + 1$
8. bir satırın pivotu yoksa “sonsuz” döndürün
9. $h_1 h_2 \cdots h_n$ değerini döndürün
:::

4\. adımda $q$ bölümü, Go'nun tam sayı bölmesinde olduğu gibi, $a_{ic}/a_{ij}$ değerinin $0$'a doğru yuvarlanmış hâlidir. 4. adımın her turu $a_{ij}$ elemanını mutlak değeri daha küçük bir kalanla değiştirir, bu yüzden döngü durur ve $a_{ic}$, eski elemanların bir en büyük ortak böleni olur.

::: proposition prop:modh-quotient-order (Pivotlardan mertebe)
$H$, $A$'nın @alg:modh-quotient-order ile elde edilen basamak biçimi olsun. Her satırın pivotu varsa, $\mathbb{Z}^n/A\mathbb{Z}^k$'nin her elemanının, bütün $i$ için $0 \leq v_i < h_i$ olan tek bir $(v_1, \dots, v_n)$ temsilcisi vardır ve modülün $h_1 \cdots h_n$ elemanı vardır. Bir satırın pivotu yoksa modül sonsuzdur. Kare bir $A$ matrisi için modül ancak ve ancak $\det A \neq 0$ ise sonludur ve o zaman mertebesi $|\det A|$ olur.
:::

::: proof
$H$'nin sütunları $A\mathbb{Z}^k$'yi gerer. Her satırın pivotu olsun. O zaman pivot sütunları, köşegeninde $h_i$ olan alt üçgen bir $n \times n$ matris oluşturur ve diğer sütunlar sıfırdır. Bir $v$ verilsin. $v_1$'i $0 \leq v_1 < h_1$ aralığına getirmek için birinci sütunun $\lfloor v_1 / h_1 \rfloor$ katını çıkarın. Bu yalnızca $1$. ve daha aşağıdaki satırları değiştirir. Sonra aynısını $2$. satır ve ikinci sütunla yapın, böyle sürdürün. Bu, kutu içinde bir temsilci verir. Kutu içindeki, gerilen uzayın bir $\sum_i t_i H_i$ elemanı kadar farklı iki temsilcide $t_1 h_1 = v_1 - v'_1$ ve $|v_1 - v'_1| < h_1$ olur, yani $t_1 = 0$. Sonra aynı biçimde $t_2 = 0$ olur ve böyle devam eder. Demek ki temsilci tektir.

$i$ satırının pivotu olmasın. $t \in \mathbb{Z}$ için $te_i$ vektörlerinin farklı sınıflarda olduğunu gösterelim. $(t - t')e_i = \sum_j u_j H_j$ olsun; burada $H_j$, $H$'nin sütunlarıdır. Pivotları $i$ satırının üstünde olan sütunları sırayla alın. Birincisinin pivotu, diğer sütunların ve $e_i$'nin sıfır olduğu bir satırdadır, bu yüzden $u_j$ değeri $0$'dır. Aynısı ikincisi için de geçerlidir ve böyle sürer. Diğer sütunların pivotları $i$ satırının altındadır, bu yüzden $i$ satırında sıfırdır. $i$ satırı şimdi $t - t' = 0$ der. Demek ki modül sonsuzdur.

Kare bir $A$ için $H$'nin sıfır sütunlarını tutun, böylece $H$ matrisi $n \times n$ olur. Sütun işlemleri determinantın yalnızca işaretini değiştirebilir, dolayısıyla $|\det A| = |\det H|$. Her satırın pivotu varsa $H$ alt üçgendir, köşegeninde $h_i$ vardır ve $|\det A| = h_1 \cdots h_n$ olur. Yoksa $H$'nin sıfırdan farklı sütun sayısı $n$'den azdır, bu yüzden $\det A = \det H = 0$ olur.
:::

`examples/A4/zmodule` Go paketi algoritmayı uygular. Aşağıdaki liste sütunları basamak biçimine getirir. Matris satırlar hâlinde saklanır ve kitaptaki $i$ satırı Go'da $i - 1$ satırıdır.

```go file=examples/A4/zmodule/zmodule.go region=hermite
// HermiteForm brings the columns of a to echelon form by the column
// operations of Z: swap two columns, subtract a multiple of one column from
// another, change the sign of a column. Each operation keeps the subgroup
// spanned by the columns. Row i is cleared to the right of the next pivot
// column by Euclid's algorithm on the columns.
func HermiteForm(a Matrix) Hermite {
    n := len(a)
    m := 0
    if n > 0 {
        m = len(a[0])
    }
    h := make(Matrix, n)
    for i := range a {
        h[i] = append([]int64(nil), a[i]...)
    }
    subCol := func(k, j int, q int64) { // column k -= q * column j
        for i := range h {
            h[i][k] = add(h[i][k], -mul(q, h[i][j]))
        }
    }
    swapCol := func(k, j int) {
        for i := range h {
            h[i][k], h[i][j] = h[i][j], h[i][k]
        }
    }
    var pivot []int
    k := 0
    for i := 0; i < n && k < m; i++ {
        for j := k + 1; j < m; j++ {
            for h[i][j] != 0 {
                subCol(k, j, h[i][k]/h[i][j])
                swapCol(k, j)
            }
        }
        if h[i][k] == 0 {
            continue // no pivot in row i
        }
        if h[i][k] < 0 {
            subCol(k, k, 2) // column k -= 2 * column k changes its sign
        }
        pivot = append(pivot, i)
        k++
    }
    for i := range h {
        h[i] = h[i][:k]
    }
    return Hermite{Rows: n, H: h, Pivot: pivot}
}
```

Sonraki liste, @prop:modh-quotient-order ispatındaki gibi, bir vektörü kutudaki temsilcisine indirger. Bir vektör $A\mathbb{Z}^k$ içinde ancak ve ancak temsilcisi $0$ ise yer alır. İspat, bazı satırların pivotu olmasa bile indirgemenin aynı normal biçim olduğunu gösterir: indirgeme o satırları değiştirmez.

```go file=examples/A4/zmodule/zmodule.go region=reduce
// Reduce returns the normal form of b modulo the span of the columns of H.
// Row by row, a pivot row is brought into the range from 0 to the pivot
// minus 1 by subtracting a multiple of its column, and the other rows are
// left alone. Two vectors have the same normal form exactly when their
// difference lies in the span.
func (h Hermite) Reduce(b []int64) []int64 {
    if len(b) != h.Rows {
        panic("zmodule: the vector has the wrong length")
    }
    r := append([]int64(nil), b...)
    for k, i := range h.Pivot {
        q := floorDiv(r[i], h.H[i][k])
        for row := i; row < h.Rows; row++ {
            r[row] = add(r[row], -mul(q, h.H[row][k]))
        }
    }
    return r
}

// Contains reports whether b lies in the span of the columns of H.
func (h Hermite) Contains(b []int64) bool {
    for _, v := range h.Reduce(b) {
        if v != 0 {
            return false
        }
    }
    return true
}
```

Mertebe, pivotların çarpımıdır.

```go file=examples/A4/zmodule/zmodule.go region=order
// Order returns the number of elements of Z^n / A Z^m. The module is finite
// exactly when every row of the Hermite form has a pivot, and then its order
// is the product of the pivots. For a square matrix A this product is
// |det A|.
func Order(a Matrix) (order int64, finite bool) {
    h := HermiteForm(a)
    if len(h.Pivot) < h.Rows {
        return 0, false
    }
    order = 1
    for k, i := range h.Pivot {
        order = mul(order, h.H[i][k])
    }
    return order, true
}
```

::: example ex:modh-presentation-run (Algoritmanın bir çalışması)
$A = \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$ alın. $1$. satırda 4. adım, 1. sütundan 2. sütunun $2$ katını çıkarır ve bu iki sütunun yerini değiştirir. Sütunlar $(1, 3)$ ve $(0, -6)$ olur. $2$. satırda $-6$ pivotunun işareti değişir. Böylece $H = \begin{pmatrix} 1 & 0 \\ 3 & 6 \end{pmatrix}$ olur, mertebe $1 \cdot 6 = 6 = \det A$ olur ve temsilciler $(0, 0), (0, 1), \dots, (0, 5)$ olur. Modül devirlidir ve @ex:modh-quotient örneğinde elle bulunduğu gibi $e_2$ sınıfı tarafından üretilir. $(5, 7)$ vektörü $(0, 4)$'e indirgenir. @fig:modh-presentation içindeki resim üç aşamayı gösteriyor.
:::

::: figure fig:modh-presentation {fig=a4-modh-presentation width=0.9}
Bir sunumdan bir modüle. Solda: sütunları $(2, 0)$ ve $(1, 3)$ olan $A$ matrisi, iki üreteç üzerinde iki bağıntı. Ortada: pivotları $1$ ve $6$ olan basamak biçimi $H$. Sağda: $\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/6$'nın her elemanı için bir tane olmak üzere altı temsilci $(0, j)$.
:::

Paketin testleri algoritmayı bir kutu içinde yapılan aramayla karşılaştırır. Rastgele küçük matrisler alırlar ve küçük elemanlı her $v$ için $Av$ vektörünün $0$'a indirgendiğini kontrol ederler. Kare matrisler için mertebenin $|\det A|$ olduğunu ve elemanları $0$'dan mertebe eksi $1$'e kadar olan vektörlerin tam olarak o sayıda sınıfa dağıldığını kontrol ederler. Matrisin elemanları sütun işlemleri sırasında büyüyebilir. Paket 64 bitlik tam sayılar kullanır ve taşmada hata vererek durur, bu yüzden küçük örneklere uygundur. Bölüm 9 satır işlemlerini ekler ve Smith biçimini hesaplar.

::: check chk:modh-presentations
1. $\mathbb{Z}/4 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}$ için bir sunum matrisi yazın.
2. $A = \begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ için $\mathbb{Z}^2 / A\mathbb{Z}^2$ modülünün mertebesini bulmak üzere @prop:modh-quotient-order sonucunu kullanın.
3. @alg:modh-quotient-order algoritmasını $1 \times 2$ boyutlu $(4 \ \ 6)$ matrisi üzerinde çalıştırın. Bu matris hangi modülü sunar?
:::
