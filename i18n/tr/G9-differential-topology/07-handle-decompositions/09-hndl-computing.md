---
title: Hesaplama
source: content/G9-differential-topology/07-handle-decompositions/09-hndl-computing.md
source_hash: "33473eb5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$D_1, \dots, D_n$ matrisleri, kulpları olan bir manifoldun homolojisini içerir. Bir program bu homolojiyi kesin tam sayılarla hesaplar. Program ayrıca kulpların hangi bileşiminin bir üreteç olduğunu ve hangi kaydırmaların basit bir ayrışıma götürdüğünü de söyleyebilir.

## Üreteçleriyle homoloji

@thm:shom-snf-homology, grupları matrislerin Smith normal biçimlerinden verir. İspatı daha fazlasını verir: satır işlemlerini saklarsak grupları üreten devirler elde ederiz.

::: algorithm alg:hndl-homology (Bir kulp ayrışımının homolojisi ve devirleri)
Girdi: @eq:hndl-complex kompleksinin $D_1, \dots, D_n$ matrisleri; burada $D_0 = 0$ ve $D_{n+1} = 0$. Her $\lambda = 0, \dots, n$ için şunları yapın.

1. $U$ ve $V$ tersinir matrisler olmak üzere, Smith normal biçimi olan $U D_{\lambda+1} V = S$ matrisini hesaplayın. Her satır işleminin tersini, birim matris olarak başlayan bir $P$ matrisinin sütunlarına uygulayın; böylece $P = U^{-1}$ olur. $S$'nin sıfırdan farklı elemanları $d_1, \dots, d_r$ ve $P$'nin sütunları $e_1, \dots, e_c$ olsun.
2. $d_i > 1$ olan her $i \leq r$ için $\mathbb{Z}/d_i$ toplananını $e_i$ devriyle birlikte döndürün.
3. $P'$, sütunları $e_{r+1}, \dots, e_c$ olan matris olsun. $U' (D_\lambda P') V' = S'$ matrisini hesaplayın ve $r'$, $S'$ matrisinin sıfırdan farklı elemanlarının sayısı olsun.
4. $P'V'$ matrisinin ilk $r'$ sütunundan sonraki her sütunu için, devir olarak bu sütunla birlikte bir $\mathbb{Z}$ toplananı döndürün.
:::

*Neden doğrudur.* @thm:shom-snf-homology teoreminin ispatı gereğince $D_{\lambda+1}$ matrisinin görüntüsünün tabanı $d_1e_1, \dots, d_re_r$ olur. $D_\lambda$ matrisinin çekirdeği, $e_1, \dots, e_r$ elemanlarının germesi ile $e_{r+1}, \dots, e_c$ elemanlarının germesi içindeki çekirdeğin toplamıdır. İkinci çekirdek, $P'$ matrisinin $D_\lambda P'$ matrisinin çekirdeğine uygulanmasıyla elde edilir ve bu son çekirdeğin bir tabanı $V'$ matrisinin son sütunlarıdır.

`Smith` fonksiyonu $U$, $P$ ve $V$ matrislerini saklar. Pivot olarak mutlak değeri en küçük olan bir elemanı alır ve kalan bırakan bir geçiş en küçük değeri daha da küçültür. Bu yüzden fonksiyon sona erer.

```go file=examples/G9/handles/smith.go region=smith
// Form is the Smith normal form S = U D V of an integer matrix D. P is the
// inverse of U, and Rank is the number of entries of S that are not 0.
type Form struct {
    S, U, P, V *Matrix
    Rank       int
}

// Smith computes the normal form of d.
func Smith(d *Matrix) *Form {
    f := &Form{S: d.Copy(), U: Identity(d.Rows), P: Identity(d.Rows), V: Identity(d.Cols)}
    for {
        t := f.Rank
        r, c := f.S.least(t, nil, nil)
        if r < 0 {
            return f
        }
        f.S.swapRows(t, r)
        f.U.swapRows(t, r)
        f.P.swapCols(t, r)
        f.S.swapCols(t, c)
        f.V.swapCols(t, c)
        if f.clear(t) {
            f.Rank++
        }
    }
}

// row adds x times row j != i to row i of S and keeps S = U D V and U P = 1.
func (f *Form) row(i, j int, x *big.Int) {
    f.S.addRow(i, j, x)
    f.U.addRow(i, j, x)
    f.P.addCol(j, i, new(big.Int).Neg(x))
}

// clear uses the pivot at (t, t) on its column, its row and the block behind
// it. It returns false if an entry with a smaller absolute value appeared.
func (f *Form) clear(t int) bool {
    s, done := f.S, true
    for i := t + 1; i < s.Rows; i++ {
        f.row(i, t, minus(s.A[i][t], s.A[t][t]))
        done = done && s.A[i][t].Sign() == 0
    }
    for j := t + 1; j < s.Cols; j++ {
        q := minus(s.A[t][j], s.A[t][t])
        s.addCol(j, t, q)
        f.V.addCol(j, t, q)
        done = done && s.A[t][j].Sign() == 0
    }
    for i := t + 1; done && i < s.Rows; i++ {
        for j := t + 1; j < s.Cols; j++ {
            if new(big.Int).Rem(s.A[i][j], s.A[t][t]).Sign() != 0 {
                f.row(t, i, big.NewInt(1)) // the next pass finds a remainder in row t
                return false
            }
        }
    }
    if done && s.A[t][t].Sign() < 0 {
        x := big.NewInt(-2) // the factor 1 - 2 = -1, which is its own inverse
        s.addRow(t, t, x)
        f.U.addRow(t, t, x)
        f.P.addCol(t, t, x)
    }
    return done
}
```

$U$ ve $V$ matrislerinin elemanları büyüyebilir, bu yüzden program her büyüklükte tam sayı kullanır. İkinci fonksiyon algoritmayı izler.

```go file=examples/G9/handles/smith.go region=homology
// Group is a homology group: Z^Free and the cyclic groups of the orders in
// Torsion. Column i of Cycles is a cycle that generates the summand i, where
// the summands of finite order come first.
type Group struct {
    Free    int
    Torsion []*big.Int
    Cycles  *Matrix
}

// Homology returns the groups H_0, ..., H_n of the complex with the matrices
// d[1], ..., d[n]. The entry d[0] has no rows and one column for each 0-handle.
func Homology(d []*Matrix) []Group {
    groups := make([]Group, len(d))
    for k := range d {
        next := Zero(d[k].Cols, 0)
        if k+1 < len(d) {
            next = d[k+1]
        }
        f := Smith(next)
        rest := f.P.columns(f.Rank)
        g := Smith(d[k].Times(rest))
        free := rest.Times(g.V).columns(g.Rank)
        h := Group{Free: free.Cols, Cycles: free}
        for i := f.Rank - 1; i >= 0; i-- {
            if a := f.S.A[i][i]; a.Cmp(big.NewInt(1)) > 0 {
                h.Torsion = append([]*big.Int{a}, h.Torsion...)
                h.Cycles = before(f.P, i, h.Cycles)
            }
        }
        groups[k] = h
    }
    return groups
}
```

$L(5, 2)$ için $(0)$, $(5)$, $(0)$ matrisleriyle, @ex:hndl-lens-matrices örneğindeki gibi $\mathbb{Z}$, $\mathbb{Z}/5$, $0$, $\mathbb{Z}$ gruplarını döndürür. @ex:hndl-slide-klein örneğindeki Klein şişesi için $H_1 = \mathbb{Z}/2 \oplus \mathbb{Z}$ bulur. Mertebesi $2$ olan devir $e_1 = h_1 + h_2$'dir; bu, her iki şeritten birer kez geçen eğridir. Kapağın yapıştırma çemberi, $C_1$ içinde bu devrin iki katıdır.

## Kaydırmaların kaydı

Smith normal biçimi üç şeyi karıştırır: kaydırmalar, kulplar için yeni numaralar ve yeni yönlendirmeler. Şimdi yalnızca kaydırmaları kullanıyoruz ve $d_1 \mid d_2 \mid \cdots$ koşulunu istemiyoruz. Her satırında ve her sütununda sıfırdan farklı en çok bir eleman bulunan bir matriste duruyoruz.

::: algorithm alg:hndl-slides (Kaydırmalarla indirgeme)
Girdi: bir ayrışımın $D = D_{\lambda+1}$ matrisi. Satırları $\lambda$ indeksli $g_1, \dots, g_a$ kulplarına, sütunları $\lambda + 1$ indeksli $h_1, \dots, h_c$ kulplarına aittir.

1. İşaretlenmemiş satırlar ve sütunlar arasında, mutlak değeri en küçük olan bir $d_{rs} \neq 0$ elemanı bulun. Böyle bir eleman yoksa durun.
2. Her $j \neq s$ sütunu için $q$, $d_{rj}/d_{rs}$ bölümünün $0$'a doğru yuvarlanmış değeri olsun. $h_j$'yi $h_s$ üzerinde $-q$ kez kaydırın. Sütun $j$, sütun $j$ eksi $q$ çarpı sütun $s$ olur.
3. Her $i \neq r$ satırı için $q$, $d_{is}/d_{rs}$ bölümünün $0$'a doğru yuvarlanmış değeri olsun. $g_r$'yi $g_i$ üzerinde $q$ kez kaydırın. Satır $i$, satır $i$ eksi $q$ çarpı satır $r$ olur.
4. Satır $r$ ve sütun $s$ içindeki diğer bütün elemanlar $0$ ise bu satırı ve bu sütunu işaretleyin. Adım 1'e gidin.

Çıktı: matris ve kaydırmaların listesi.
:::

*Neden doğrudur.* Bir kaydırmanın matris üzerindeki etkisi @eq:hndl-slide-action ile verilir. Adım 3 için ayrıca @pit:hndl-slide-row uyarısına bakın. İşaretlenmiş bir satırda ve sütunda yalnızca pivot vardır, bu yüzden sonraki adımlar onları değiştirmez. Adım 2'de $s$ sütununun işaretlenmiş satırlardaki elemanı $0$'dır, adım 3'te de $r$ satırının işaretlenmiş sütunlardaki elemanı $0$'dır. Adım 4'teki bir eleman $0$ değilse mutlak değeri $|d_{rs}|$'den küçüktür. Böylece adım 1'deki en küçük mutlak değer, bir satır ve bir sütun işaretlenene kadar düşer. Algoritma sonlu sayıda adımdan sonra durur.

```go file=examples/G9/handles/slides.go region=slides
// Slide says that the handle From slides over the handle Over, M times with
// the sign of M. Upper tells which side of the matrix moves: the handles of
// the columns if it is true, the handles of the rows if it is false.
type Slide struct {
    Upper      bool
    From, Over int
    M          *big.Int
}

// Do changes the matrix as the slide does. For a column handle the column
// From changes. For a row handle the row Over changes, with the other sign.
func (s Slide) Do(d *Matrix) {
    if s.Upper {
        d.addCol(s.From, s.Over, s.M)
    } else {
        d.addRow(s.Over, s.From, new(big.Int).Neg(s.M))
    }
}

// Reduce finds slides after which each row and each column of d has at most
// one entry that is not 0. It returns the new matrix and the slides in order.
func Reduce(d *Matrix) (*Matrix, []Slide) {
    d = d.Copy()
    var list []Slide
    do := func(s Slide) {
        if s.M.Sign() != 0 {
            s.Do(d)
            list = append(list, s)
        }
    }
    rowDone, colDone := make([]bool, d.Rows), make([]bool, d.Cols)
    for {
        r, c := d.least(0, rowDone, colDone)
        if r < 0 {
            return d, list
        }
        zero := true
        for j := 0; j < d.Cols; j++ {
            if j != c {
                do(Slide{true, j, c, minus(d.A[r][j], d.A[r][c])})
                zero = zero && d.A[r][j].Sign() == 0
            }
        }
        for i := 0; i < d.Rows; i++ {
            if i != r {
                do(Slide{false, r, i, new(big.Int).Quo(d.A[i][c], d.A[r][c])})
                zero = zero && d.A[i][c].Sign() == 0
            }
        }
        rowDone[r], colDone[c] = zero, zero
    }
}
```

::: example ex:hndl-reduction (İki kulp üzerinde iki kulp)
İki $\lambda$-kulp $g_1$, $g_2$ ile iki $(\lambda+1)$-kulp $h_1$, $h_2$ için matris $\begin{pmatrix} 2 & 3 \\ 4 & 8 \end{pmatrix}$ olsun. Program şu listeyi döndürür:

| Adım | Kaydırma | Kaç kez | Yeni matris |
| --- | --- | --- | --- |
| 1 | $h_2$, $h_1$ üzerinde | $-1$ | $\begin{pmatrix} 2 & 1 \\ 4 & 4 \end{pmatrix}$ |
| 2 | $g_1$, $g_2$ üzerinde | $2$ | $\begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ |
| 3 | $h_1$, $h_2$ üzerinde | $-2$ | $\begin{pmatrix} 0 & 1 \\ -4 & 2 \end{pmatrix}$ |
| 4 | $g_1$, $g_2$ üzerinde | $2$ | $\begin{pmatrix} 0 & 1 \\ -4 & 0 \end{pmatrix}$ |

Böylece yedi kaydırmadan sonra, işaretleriyle sayıldığında, $h_2$ kulbu $g_1$ üzerinden bir kez, $h_1$ kulbu da $g_2$ üzerinden dört kez geçer. Koçekirdek $\mathbb{Z}/4$'tür ve bu, $16 - 12 = 4$ determinantıyla uyumludur.
:::

*Hangi listeler harekettir?* @prop:hndl-slide önermesinin 3. maddesi gereğince, $2 \leq \lambda$ ve $\lambda + 1 \leq n - 2$ ise ve üst sınırlar bağlantılıysa her adım kulpların gerçek bir hareketidir. Bu yüzden boyut en az $5$'tir. Düşük boyutlarda liste yalnızca cebirdir.

*İki farklı problem.* @ex:hndl-e8 örneğindeki $E_8$ matrisi için program ikinci bir yöntemle determinantı $1$ bulur ve indirgeme, listenin 25 satırından sonra sekiz tane $\pm 1$ elemanıyla biter. Demek ki koçekirdek $0$'dır. Burada program satırları ve sütunları birbirinden bağımsız olarak değiştirir. $W_L$ manifoldunun 2-kulplarının bir kaydırması ise @eq:hndl-slide-form gereğince ikisini birlikte değiştirir. Böyle adımlarla $E_8$ hiçbir zaman elemanları $\pm 1$ olan köşegen bir matrise dönüşmez: bütün $n_i$ köşegen elemanları çifttir ve $n_i + n_j \pm 2\operatorname{lk}(K_i, K_j)$ yine çifttir.

*Testler.* Test, $200$ rastgele matris için $U D V = S$ ve $UP = I$ çarpımlarını açıkça hesaplar. Dört gruplu $200$ rastgele kompleks için homolojiyi listenin her satırından sonra yeniden hesaplar. Bu, toplam 860 kez yapılır ve homoloji her seferinde aynıdır.

::: check chk:hndl-computing
1. $D_1 = 0$ ve $D_2 = \begin{pmatrix} 3 \\ 6 \end{pmatrix}$ için $H_1$ grubunu ve sonlu mertebeli bir üreteci elle bulun.
2. @alg:hndl-slides algoritmasının 3. adımında, $g_1$ kulbu $g_2$ üzerinde kayarsa hangi satır değişir? İşareti nedir?
3. İndirgenmiş matrisin bir $\pm 1$ elemanı var. Bu iki kulp standart bir çift midir?
:::
