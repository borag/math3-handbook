---
title: Smith normal biçimi
source: content/A4-rings/09-pid-modules/03-snf-smith.md
source_hash: "9423adb0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Biçim

$R$ bir esas ideal bölgesi olsun. $a \mid b$ ifadesinin, bir $c \in R$ için $b = ca$ demek olduğunu, her elemanın $0$'ı böldüğünü ve $0$'ın yalnızca $0$'ı böldüğünü hatırlayın.

::: definition def:snf-smith-form (Smith normal biçimi)
$R$ üzerinde $n \times k$ boyutlu bir $D$ matrisinde $i \neq j$ için $d_{ij} = 0$ ise ve $m = \min(n, k)$ olmak üzere $d_1 = d_{11}, \dots, d_m = d_{mm}$ köşegen elemanları şu koşulu sağlıyorsa $D$ matrisi **esas ideal bölgesi üzerinde Smith normal biçimi**ndedir (Smith normal form over a PID):
$$ d_1 \mid d_2 \mid \dots \mid d_m . $$
:::

::: lean def:snf-smith-form
:::

$0$ yalnızca $0$'ı böldüğü için köşegenin sıfır elemanları en sona gelir. Yani $D = \operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$ olur ve $d_1, \dots, d_r$ sıfırdan farklıdır. $r$ sayısına $D$'nin *rankı* deriz. Her $d_i$, $i$. satırı bir $u_i$ tersinir elemanıyla çarparak, ilişkili bir $u_i d_i$ elemanıyla değiştirilebilir. $\mathbb{Z}$ üzerinde $d_i$'leri pozitif yaparız ve A3'teki @def:fab-smith-form biçimini elde ederiz. $F[x]$ üzerinde onları monik yaparız ve A2'deki @def:rcf-smith-form biçimini elde ederiz.

## Bézout adımı

Bir Öklid bölgesinde A2 ve A3, bir elemanı büyüklüğü daha küçük bir kalanla değiştirir. Bir esas ideal bölgesinde kalanlı bölme olmayabilir ama en büyük ortak bölenler vardır ve bir en büyük ortak bölen, iki elemanın bir bileşimidir (@prop:ufd-pid-bezout). $2 \times 2$ boyutlu bir matrisle yapılan tek bir adım, en büyük ortak böleni yerine koyar.

::: lemma lem:snf-bezout-step (Bézout adımı)
$a, b \in R$, en az biri $0$'dan farklı elemanlar olsun ve $s, t \in R$ olmak üzere $g = sa + tb$, $a$ ile $b$'nin bir en büyük ortak böleni olsun. O zaman
$$ U = \begin{pmatrix} s & t \\ -b/g & a/g \end{pmatrix} \quad \text{için} \quad \det U = 1 \quad \text{ve} \quad U \begin{pmatrix} a \\ b \end{pmatrix} = \begin{pmatrix} g \\ 0 \end{pmatrix} . $$
:::

::: proof
$g$, $a$ ile $b$'yi böldüğü için $a/g$ ve $b/g$ elemanları $R$ içindedir. O zaman $\det U = s \cdot a/g + t \cdot b/g = (sa + tb)/g = 1$ olur. $U(a, b)$'nin ilk bileşeni $sa + tb = g$, ikincisi $-ba/g + ab/g = 0$'dır.
:::

::: lean lem:snf-bezout-step
:::

$U$'yu bir matrisin $i$ ve $j$ satırlarında kullanmak için birim matrisi alın ve $U$'nun elemanlarını $(i, i)$, $(i, j)$, $(j, i)$ ve $(j, j)$ yerlerine koyun. Sonucun determinantı $1$'dir, dolayısıyla tersinirdir. Soldan onunla çarpmak, $i$ ve $j$ satırlarını $s \cdot \text{satır } i + t \cdot \text{satır } j$ ve $-b/g \cdot \text{satır } i + a/g \cdot \text{satır } j$ bileşimleriyle değiştirir. Sütunlarda, $U$'nun $(a \ \ b)$ satırını $(g \ \ 0)$'a gönderen devriğiyle sağdan çarparız. @fig:snf-bezout-step, $\mathbb{Z}$ üzerinde bir Bézout adımı gösteriyor.

::: figure fig:snf-bezout-step {fig=a4-snf-bezout-step width=0.9}
$\mathbb{Z}$ üzerinde bir Bézout adımı. Solda: determinantı $1$ olan $U$ matrisi, $2 = (-1) \cdot 4 + 1 \cdot 6$ olduğu için $(4, 6)$ sütununu $(2, 0)$'a gönderir. Sağda: sayı doğrusunda $4$'ün ve $6$'nın katları işaretlenmiştir. $4s + 6t$ bileşimleri $2$'nin katlarıdır, yani $(4, 6) = (2)$ idealidir.
:::

En büyük ortak bölen bir elemanın yerine geçtiğinde azalan bir büyüklük ölçüsüne ihtiyacımız var. @thm:ufd-pid-ufd gereğince $R$ bir tek türlü çarpanlama bölgesidir. $a \neq 0$ için $\ell(a)$, $a$'nın katlılıklarıyla sayılan indirgenemez çarpanlarının sayısı olsun. Böylece ancak ve ancak $a$ tersinir ise $\ell(a) = 0$ olur. $b \mid a$ ise $\ell(b) \leq \ell(a)$ olur ve eşitlik yalnızca $b$ ile $a$ ilişkili elemanlar olduğunda gerçekleşir. $\mathbb{Z}$ üzerinde $12 = 2 \cdot 2 \cdot 3$ olduğu için $\ell(12) = 3$'tür.

## Varlık

::: theorem thm:snf-smith (Esas ideal bölgesi üzerinde Smith normal biçimi)
Bir $R$ esas ideal bölgesi üzerindeki her $n \times k$ boyutlu $A$ matrisi, Smith normal biçimindeki bir matrise denktir. $PAQ$ Smith normal biçiminde olacak şekilde $P$ ve $Q$ matrisleri, elemanter matrislerin ve Bézout adımı matrislerinin çarpımları olarak alınabilir.
:::

::: proof
$n + k$ üzerinden tümevarım kullanırız. $A = 0$ ise Smith normal biçimindedir. Değilse $A$'yı, her biri bir elemanter işlem ya da bir Bézout adımı olan şu adımlarla değiştiririz.

1. Sıfırdan farklı bir elemanı $(1, 1)$ yerine getirmek için satırların ve sütunların yerlerini değiştirin. Bu elemana $a$ köşesi deyin.
2. $a$, ilk sütunun bir $a_{i1}$ elemanını bölmüyorsa $1$ ve $i$ satırlarında bir Bézout adımı yapın. Yeni köşe, $a$ ile $a_{i1}$'in bir $g$ en büyük ortak bölenidir. $a \nmid a_{i1}$ olduğu için $g$, $a$ ile ilişkili değildir, dolayısıyla $\ell(g) < \ell(a)$ olur. İlk satırın bir $a_{1j}$ elemanı için aynısını sütunlarla yapın. $a$, ilk satırın ve ilk sütunun her elemanını bölene kadar tekrarlayın.
3. İlk sütunun ve ilk satırın geri kalanını $0$ yapmak için $1$. satırın katlarını diğer satırlardan, $1$. sütunun katlarını diğer sütunlardan çıkarın.
4. $a$, $i, j \geq 2$ için bir $a_{ij}$ elemanını bölmüyorsa $i$. satırı $1$. satıra ekleyin. İlk satır artık $(1, j)$ yerinde $a_{ij}$'yi taşır ve $a \nmid a_{ij}$'dir. 2. adıma dönün.

Her Bézout adımı köşenin $\ell$ değerini düşürür ve $\ell$ negatif olmayan bir tam sayıdır. Dolayısıyla sonlu sayıda Bézout adımı vardır ve iki Bézout adımı arasında sonlu sayıda başka adım vardır. Böylece süreç sona erer ve
$$ \begin{pmatrix} a & 0 \\ 0 & A' \end{pmatrix} $$
matrisi elde edilir. Burada $a \neq 0$, $(n - 1) \times (k - 1)$ boyutlu $A'$ matrisinin her elemanını böler. Tümevarım varsayımı gereğince $P'A'Q'$ Smith normal biçiminde olacak şekilde tersinir $P'$ ve $Q'$ vardır. $P'A'Q'$'nin her elemanı, $A'$ elemanlarının $R$ içindeki katsayılarla bir bileşimidir, dolayısıyla $a$'nın katıdır. Bu yüzden $\operatorname{diag}(a, P'A'Q')$ Smith normal biçimindedir ve $A$'ya denktir.
:::

Bézout adımı tek yeni araçtır. Bir Öklid bölgesinde ona gerek yoktur: Öklid algoritması iki eleman üzerinde 3. tip işlemlerle ve yer değiştirmelerle çalışır ve en büyük ortak böleni bir yerde, $0$'ı öbür yerde bırakarak biter. Öklid olmayan bir esas ideal bölgesinde $s$ ve $t$'yi bölmelerle nasıl bulacağımızı bilmiyoruz ve ispat yalnızca bunların var olduğunu kullanır. Teorem ilk kez tam sayı matrisleri için Smith [@smith1861] tarafından, tam sayı ve polinom matrisleri için Frobenius [@frobenius1879] tarafından ispatlanmıştır.

## Minörlerin en büyük ortak bölenleri

Bir matrisin *$k \times k$ minörü*, $k$ satırı ve $k$ sütununu tutarak elde ettiğimiz matrisin determinantıdır. $\Delta_k(A)$, $A$'nın bütün $k \times k$ minörlerinin bir en büyük ortak böleni olsun. Hepsi $0$ ise $\Delta_k(A) = 0$ olsun. Bir tersinir çarpan farkıyla tanımlıdır. $a$ ile $b$ ilişkili elemanlar olduğunda $a \sim b$ yazarız.

::: proposition prop:snf-minors (Minörlerden Smith normal biçimi)
$A$, $R$ üzerinde $n \times k$ boyutlu bir matris olsun.

1. $P$ ve $Q$ tersinir ise her $j$ için $\Delta_j(PAQ) \sim \Delta_j(A)$ olur.
2. $A$, $d_1, \dots, d_r \neq 0$ olan Smith normal biçimindeki $D = \operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$ matrisine denk ise $j \leq r$ için $d_1 d_2 \cdots d_j \sim \Delta_j(A)$ olur ve $j > r$ için $\Delta_j(A) = 0$ olur.

Yani $r$ rankı ve $d_1, \dots, d_r$ köşegen elemanları, tersinir elemanlar farkıyla $A$ tarafından belirlenir.
:::

::: proof
1\. madde. $PA$'nın her satırı, $A$'nın satırlarının $R$ içindeki katsayılarla bir bileşimidir. $PA$'nın bir $j \times j$ minörünü alın ve satırlarının her birini böyle bir bileşim olarak yazın. Determinant her satırda doğrusaldır, dolayısıyla minör, satırları $A$'nın seçilen $j$ sütuna kısıtlanmış satırları olan determinantların bir bileşimidir. Bunların her biri, bir satır tekrar ettiğinde $0$'dır, aksi hâlde işaret farkıyla $A$'nın bir $j \times j$ minörüdür. Yani $\Delta_j(A)$, $PA$'nın her $j \times j$ minörünü böler ve $\Delta_j(A) \mid \Delta_j(PA)$ olur. $A = P^{-1}(PA)$ olduğu için ayrıca $\Delta_j(PA) \mid \Delta_j(A)$ olur ve ikisi ilişkilidir. Aynı argüman sütunlarla $\Delta_j(AQ) \sim \Delta_j(A)$ verir.

2\. madde. 1. madde gereğince $\Delta_j(A) \sim \Delta_j(D)$ olur. $D$'nin bir $j \times j$ minörü, satırları ve sütunları aynı $i_1 < \dots < i_j$ indisleri değilse $0$'dır ve bu indisler olduğunda $d_{i_1} \cdots d_{i_j}$ olur. $j > r$ için böyle bir çarpım bir sıfır eleman içerir. $j \leq r$ için, her $l$ için $d_l \mid d_{i_l}$ olduğundan böyle her çarpım, kendisi de bir minör olan $d_1 \cdots d_j$'nin katıdır. Yani $\Delta_j(D) \sim d_1 \cdots d_j$ olur. O zaman $r$, $\Delta_j(A) \neq 0$ olan en büyük $j$'dir, $d_1 \sim \Delta_1(A)$ olur ve $R$ bir tamlık bölgesi olduğu için $2 \leq j \leq r$ için $d_j \sim \Delta_j(A)/\Delta_{j-1}(A)$ olur.
:::

Dolayısıyla bir matrisin Smith normal biçimi tersinir elemanlar farkıyla tektir. $d_i$'leri $\mathbb{Z}$ üzerinde pozitif ya da $F[x]$ üzerinde monik yaptığımızda tamamen tektir. $d_1, \dots, d_r$'ye *$A$ matrisinin değişmez çarpanları* deriz. @fig:snf-minors, @fig:snf-opening matrisi için hesabı gösteriyor. Minörler biçimi hiç satır işlemi yapmadan verir ama bir matrisin çok sayıda minörü vardır, bu yüzden bu bir yöntemden çok bir kontroldür.

::: figure fig:snf-minors {fig=a4-snf-minors width=0.95}
@fig:snf-opening içindeki $A$ matrisinin Smith normal biçiminin minörlerinden bulunması. Solda: en büyük ortak böleni $\Delta_1 = 1$ olan dokuz eleman. Ortada: en büyük ortak böleni $\Delta_2 = 2$ olan dokuz $2 \times 2$ minör. Sağda: determinant $-24$, yani $\Delta_3 = 24$. Aşağıda: $d_1 = 1$, $d_2 = 2/1 = 2$ ve $d_3 = 24/2 = 12$ oranları.
:::

## Bir Öklid bölgesi üzerinde algoritma

$\mathbb{Z}$ ve $F[x]$ için A2 ve A3'teki gibi kalanlı bölmeyle hesap yaparız. @thm:snf-smith teoreminin ispatı, bir elemanın büyüklüğünün mutlak değeri ya da derecesi olduğu şu algoritmaya dönüşür.

::: algorithm alg:snf-smith (Bir Öklid bölgesi üzerinde Smith normal biçimi)
Girdi: bir Öklid bölgesi üzerinde $n \times k$ boyutlu bir $A$ matrisi. Çıktı: Smith normal biçiminde bir $D$ ve $D = PAQ$ olacak şekilde tersinir $P$ ve $Q$.

1. $D \gets A$, $P \gets I_n$, $Q \gets I_k$
2. $t = 1, 2, \dots, \min(n, k)$ için
3. | $i, j \geq t$ olan $d_{ij}$ elemanlarının hepsi $0$ ise durun
4. | bunlardan büyüklüğü en küçük olan birini, iki satırın ve iki sütunun yerini değiştirerek $(t, t)$ yerine getirin
5. | her $i > t$ için: $d_{it} = q d_{tt} + r$ bölmesini yapın ve $i$. satırdan $t$. satırın $q$ katını çıkarın; $r \neq 0$ ise $t$ ve $i$ satırlarının yerini değiştirin ve 5. adımı tekrarlayın
6. | her $j > t$ için: aynısını $t$ ve $j$ sütunlarıyla ve $d_{tj}$ elemanıyla yapın
7. | $d_{tt}$, $i, j > t$ olan bir $d_{ij}$ elemanını bölmüyorsa $i$. satırı $t$. satıra ekleyin ve 5. adıma gidin
8. | $d_{tt}$'yi pozitif ya da monik yapmak için $t$. satırı bir tersinir elemanla çarpın
9. $D$, $P$ ve $Q$'yu döndürün
:::

$D$'nin satırlarında yapılan her işlem $P$'ye de, sütunlarında yapılan her işlem $Q$'ya da uygulanır. O zaman her aşamada $D = PAQ$ geçerlidir. 5. ya da 6. adımdaki bir kalan köşeden küçüktür ve bir 7. adım böyle bir kalana götürür. Dolayısıyla bir adım her geri dönüş yaptığında köşenin büyüklüğü azalır ve algoritma durur.

`examples/A4/smith` Go paketi, bir arayüzü gerçekleyen her Öklid bölgesi üzerinde algoritmayı çalıştırır. Taşma yapamayan `math/big` tam sayılarıyla $\mathbb{Z}$ halkasını ve rasyonel katsayılı $\mathbb{Q}[x]$ halkasını verir. Bölüm 10 ikincisini $xI - A$ matrisleri için kullanır.

```go file=examples/A4/smith/domain.go region=domain
// Domain is a Euclidean domain whose elements have the type T. DivMod(a, b)
// returns q and r with a = q b + r, where r is zero or Less(r, b): Less
// compares the Euclidean sizes, the absolute value over Z and the degree over
// Q[x]. Normal(a) returns a unit u such that u a is the chosen representative
// of the associates of a: positive over Z, monic over Q[x]. It returns One for
// a = 0. The functions do not change their arguments.
type Domain[T any] interface {
    Zero() T
    One() T
    IsZero(a T) bool
    Equal(a, b T) bool
    Add(a, b T) T
    Sub(a, b T) T
    Mul(a, b T) T
    DivMod(a, b T) (q, r T)
    Less(a, b T) bool
    Normal(a T) T
    String(a T) string
}
```

Algoritmanın kendisi şöyledir. Matrisler satır satır saklanır ve kitaptaki $t$. satır Go'da $t - 1$. satırdır.

```go file=examples/A4/smith/smith.go region=smith
// Smith returns the Smith normal form of a, with D = P a Q.
func Smith[T any](R Domain[T], a [][]T) Result[T] {
    n := len(a)
    k := 0
    if n > 0 {
        k = len(a[0])
    }
    d, p, q := clone(a), identity(R, n), identity(R, k)
    t := 0
    for ; t < n && t < k; t++ {
        // Move a nonzero entry of least size to the corner (t, t).
        bi, bj := -1, -1
        for i := t; i < n; i++ {
            for j := t; j < k; j++ {
                if !R.IsZero(d[i][j]) && (bi < 0 || R.Less(d[i][j], d[bi][bj])) {
                    bi, bj = i, j
                }
            }
        }
        if bi < 0 {
            break // the rest of the matrix is zero
        }
        d[t], d[bi] = d[bi], d[t]
        p[t], p[bi] = p[bi], p[t]
        colSwap(d, t, bj)
        colSwap(q, t, bj)
        for {
            // Clear column t and row t by division. A nonzero
            // remainder is smaller than the corner and replaces it.
            moved := false
            for i := t + 1; i < n && !moved; i++ {
                if R.IsZero(d[i][t]) {
                    continue
                }
                c, r := R.DivMod(d[i][t], d[t][t])
                rowSub(R, d, i, t, c)
                rowSub(R, p, i, t, c)
                if !R.IsZero(r) {
                    d[t], d[i] = d[i], d[t]
                    p[t], p[i] = p[i], p[t]
                    moved = true
                }
            }
            for j := t + 1; j < k && !moved; j++ {
                if R.IsZero(d[t][j]) {
                    continue
                }
                c, r := R.DivMod(d[t][j], d[t][t])
                colSub(R, d, j, t, c)
                colSub(R, q, j, t, c)
                if !R.IsZero(r) {
                    colSwap(d, t, j)
                    colSwap(q, t, j)
                    moved = true
                }
            }
            if moved {
                continue
            }
            // Row t and column t are clear. If the corner does not
            // divide some entry, add that row to row t and go on.
            bad := -1
            for i := t + 1; i < n && bad < 0; i++ {
                for j := t + 1; j < k; j++ {
                    if _, r := R.DivMod(d[i][j], d[t][t]); !R.IsZero(r) {
                        bad = i
                        break
                    }
                }
            }
            if bad < 0 {
                break
            }
            for j := range d[t] {
                d[t][j] = R.Add(d[t][j], d[bad][j])
            }
            for j := range p[t] {
                p[t][j] = R.Add(p[t][j], p[bad][j])
            }
        }
        u := R.Normal(d[t][t])
        for j := range d[t] {
            d[t][j] = R.Mul(u, d[t][j])
        }
        for j := range p[t] {
            p[t][j] = R.Mul(u, p[t][j])
        }
    }
    return Result[T]{D: d, P: p, Q: q, Rank: t}
}
```

Testler, $\mathbb{Z}$ ve $\mathbb{Q}[x]$ üzerinde yüzlerce rastgele matris için $PAQ = D$'yi, $\det P$ ve $\det Q$'nun tersinir olduğunu, $d_1 \mid d_2 \mid \dots$ zincirini ve @prop:snf-minors gereğince $d_1 \cdots d_j \sim \Delta_j(A)$'yı kontrol eder. Ayrıca $d_1 \cdots d_n$ mertebesini, Bölüm 8'deki `examples/A4/zmodule` paketinin bulduğu mertebeyle karşılaştırır. $\mathbb{Q}[x]$ üzerinde, $xI - A$'nın değişmez çarpanlarının çarpımının $\det(xI - A)$ olduğunu kontrol eder.

::: example ex:snf-run (Algoritmanın bir çalışması)
$\mathbb{Z}$ üzerinde $A = \begin{pmatrix} 4 & 6 & 2 \\ 6 & 4 & 8 \end{pmatrix}$ olsun. @fig:snf-steps çalışmayı gösteriyor. Büyüklüğü en küçük olan eleman $2$'dir, bu yüzden $1$ ve $3$ sütunlarının yerini değiştiririz. Köşe $8$, $6$ ve $4$'ü böler, dolayısıyla ilk satır ve sütun kalansız temizlenir. Geriye kalan $-20$ ve $-10$ elemanları $2$'nin katlarıdır. İkinci turda, $2$ ve $3$ sütunlarının yeri değiştirildikten sonra köşe $-10$'dur ve bir işaret değişikliği onu $10$ yapar. Böylece $D = \operatorname{diag}(2, 10)$ olur ve şunlar elde edilir:
$$ P = \begin{pmatrix} 1 & 0 \\ 4 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 0 & 1 & -2 \\ 0 & 0 & 1 \\ 1 & -2 & 1 \end{pmatrix}, \qquad PAQ = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 10 & 0 \end{pmatrix} . $$
Minörler uyuşur: elemanların en büyük ortak böleni $2$'dir ve $-20$, $20$ ve $40$ olan $2 \times 2$ minörlerin en büyük ortak böleni $20 = 2 \cdot 10$'dur. Yani $\mathbb{Z}^2 / A\mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/10$.
:::

::: figure fig:snf-steps {fig=a4-snf-steps width=1.0}
@alg:snf-smith algoritmasının $2 \times 3$ boyutlu bir tam sayı matrisi üzerindeki çalışması. Her çerçeve, üstüne yazılan işlemlerle bir öncekinden elde edilir: $C_i$, $i$. sütun ve $R_i$, $i$. satırdır. Gölgeli hücreler, köşegen dışında henüz $0$ olmayan elemanlardır.
:::

::: check chk:snf-smith
1. $\mathbb{Z}$ üzerinde $(a, b) = (10, 4)$ için bir Bézout adımının $U$ matrisini bulun ve $\det U = 1$ ile $U(10, 4) = (2, 0)$ olduğunu kontrol edin.
2. $\mathbb{Z}$ üzerinde $\operatorname{diag}(2, 3)$ matrisinin Smith normal biçimini bulun. @thm:snf-smith ispatının hangi adımı işi yapar?
3. $\begin{pmatrix} 6 & 4 & 0 \\ 0 & 10 & 15 \end{pmatrix}$ matrisinin Smith normal biçimini bulmak için @prop:snf-minors önermesini kullanın.
4. $F$ üzerindeki her $n \times n$ boyutlu $A$ matrisi için, $F[x]$ üzerinde $xI - A$'nın Smith normal biçiminin köşegeninde neden sıfır olmadığını açıklayın.
:::
