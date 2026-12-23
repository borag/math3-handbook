---
title: "Düz aileler"
source: content/A7-commutative-algebra/12-flatness/08-flt-families.md
source_hash: "22e81874"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlüğün kolayca test edildiği yere, doğru üzerindeki ailelere dönüyoruz.

::: proposition prop:flt-pid (Bir esas ideal bölgesi üzerinde düzlük)
$A$ bir esas ideal bölgesi ve $M$ bir $A$-modülü olsun.

1. $M$ ancak ve ancak $0$ dışında burulma elemanı yoksa düzdür. Her indirgenemez $\pi \in A$ için $\pi$ ile çarpmanın $M$ üzerinde birebir olduğunu kontrol etmek yeter.
2. $M$ sonlu üreteçli ise $M$ ancak ve ancak serbest ise düzdür.
:::

::: proof
1. İlk cümle A6, @thm:injf-flat-torsion-free teoremidir. $a \neq 0$, $m \ne 0$ olmak üzere $am = 0$ ise $a$'yı bir tersinir eleman çarpı indirgenemez elemanların bir $\pi_1\pi_2 \cdots$ çarpımı olarak yazın. $i$, $\pi_i\pi_{i - 1} \cdots \pi_1 m = 0$ olan en küçük indis olsun. O zaman $\pi_i$, sıfırdan farklı $\pi_{i - 1} \cdots \pi_1 m$ elemanını sıfırlar.
2. Burulması olmayan sonlu üreteçli bir modül serbesttir (A4, @cor:snf-torsion-free) ve serbest modüller düzdür.
:::

::: lean prop:flt-pid
:::

$k[t]$ üzerinde düz olmayan en basit modül $k[t]/(t)$'dir. Bu, $t = 0$ üzerinde bir noktadır ve doğrunun geri kalanı üzerinde hiçbir şey yoktur (@fig:flt-torsion). Burulma, ailenin, tabanın tek tek noktaları üzerinde duran ve yayılmayan bir parçasıdır.

::: figure fig:flt-torsion {fig=a7-flt-torsion width=0.85}
Solda: $t = 0$ üzerinde tek bir nokta olarak $k[t]/(t)$ modülü; başka yerlerde lifler boştur. Sağda: $k[x, t]/(xt)$ ailesi. Lifi $t \neq 0$ için $x = 0$ noktası, $t = 0$'da ise doğrunun tamamıdır ve bu doğru burulmadır: $t \cdot x = 0$.
:::

$\mathbb{Z}$ ya da $\mathbb{Q}[t]$ üzerinde sonlu üreteçli bir modül için kararı Smith normal biçimi verir (A4, @thm:snf-smith). $M$'nin $l$ satırlı ve Smith biçimi, bütün $d_i \ne 0$ olmak üzere $\operatorname{diag}(d_1, \dots, d_r)$ olan bir sunum matrisi varsa $M \cong A/(d_1) \oplus \dots \oplus A/(d_r) \oplus A^{l - r}$ olur. $M$ ancak ve ancak bütün $d_i$'ler tersinir ise serbesttir.

::: algorithm alg:flt-pid ($\mathbb{Z}$ ya da $\mathbb{Q}[t]$ üzerinde sonlu sunumlu bir modül düz müdür?)
Girdi: $A = \mathbb{Z}$ ya da $A = \mathbb{Q}[t]$ üzerinde, sütunları $M$'nin bağıntıları olan bir $l \times m$ matris. Çıktı: $M$'nin düz olup olmadığı, serbest rankı ve, varsa, ne $0$ ne de tersinir olan bir değişmez çarpan.

```go file=examples/A7/flatness/flatness.go region=pid
// Flat decides whether the module with the presentation matrix a is flat.
// The rows of a are the generators and its columns the relations.
func Flat[T any](R smith.Domain[T], a [][]T) Verdict[T] {
    s := smith.Smith(R, a)
    v := Verdict[T]{Flat: true, Rank: len(a) - s.Rank}
    for _, d := range s.Diagonal() {
        if !R.IsZero(d) && !R.Equal(d, R.One()) {
            v.Flat, v.Torsion = false, d // A/(d) is a summand
            break
        }
    }
    return v
}
```
:::

`examples/A7/flatness` içindeki testler arasında üç küçük modül vardır. Satırları $(2, 0)$ ve $(0, 0)$ olan matris, düz olmayan $\mathbb{Z}/2 \oplus \mathbb{Z}$'yi sunar. $(1, 2)$ sütunu rankı $1$ olan serbest bir modülü sunar. $\mathbb{Q}[t]$ üzerindeki, $1 \times 1$ büyüklüğündeki $(t)$ matrisi, düz olmayan $\mathbb{Q}[t]/(t)$'yi sunar. $\mathbb{Z}$ üzerindeki rastgele matrislerde yanıt, @prop:flt-projective önermesindeki Fitting idealleriyle uyuşur.

## Eğri aileleri

::: example ex:flt-families (Bir doğru üzerinde dört aile)
1. $f \in k[x, y]$ sabit olmayan bir polinom olsun ve $t$'yi $f$'ye gönderin. O zaman $k[t] \to k[x, y]$ düzdür. Gerçekten de $k[x, y]$ bir tamlık bölgesidir ve $f$, $k$ üzerinde aşkın olduğundan $k[t] \to k[x, y]$ birebirdir. Demek ki burulma yoktur. Lifler $f = c$ eğrileridir. $f = xy$ için bu, @sec:flt-opening kısmındaki ailedir.
2. $k[x] \to k[x, y]/(xy)$ homomorfizması düz değildir, çünkü $x \cdot y = 0$ ve $y \neq 0$'dır. $x = a$ üzerindeki lif $k[y]/(ay)$'dir; bu, $a \neq 0$ için tek bir nokta, $a = 0$ için bir doğrudur. İki eksen, düz olan $xy = t$ ailesinin bir üyesidir, ama $x$-ekseni üzerinde düz bir aile değildir.
3. $k[t] \to k[x, t]/(x^2 - t)$ ailesinde halka, tabanı $1, x$ olan serbest bir modüldür. $t = c$ üzerindeki lif $k[x]/(x^2 - c)$'dir. Karakteristik $2$'den farklı ve $k$ cebirsel kapalı iken bu lif $c \ne 0$ için iki noktadan oluşur. $c = 0$ için, lif halkası $k[x]/(x^2)$ olan tek bir noktadır; bu halkanın $k$ üzerindeki boyutu yine $2$'dir. Karakteristik $2$ iken $x^2 - c = (x - \sqrt{c})^2$ olduğundan her lif bu türdendir. Düz bir aile, noktalar bir araya geldiğinde bu sayıyı korur.
4. Patlatmanın @eq:flt-blow-up haritasının tabanının boyutu $2$'dir. Burada burulma bir test değildir: $k[x, u]$, $k[x, xu]$'yu içeren bir tamlık bölgesidir, dolayısıyla $k[x, y]$ üzerinde burulmasızdır. Yine de boyut formülü gereğince düz değildir (@ex:flt-dimension).
:::

Dönüşüm tek terimlilerle verildiğinde bir lifin boyutu makineyle hesaplanabilir.

::: algorithm alg:flt-fibres (Tek terimlilerle verilen bir dönüşümün rasyonel bir nokta üzerindeki lifi)
Girdi: $y_1, \dots, y_l$'nin görüntüleri olan, $x_1, \dots, x_m$'nin $x^{e_1}, \dots, x^{e_l}$ tek terimlileri ve bir $c \in \mathbb{Q}^l$ noktası. Çıktı: lifin $x^{e_j} = c_j$ denklemleri ve lifin, $\mathbb{Q}$'nun bir cebirsel kapanışı üzerindeki boyutu ya da lif boş ise $-1$.

```go file=examples/A7/flatness/flatness.go region=fibres
// FibreOf returns the fibre over the point c of the map given by the monomials
// with the exponents e[j] in m variables. It panics when a relation between the
// monomials needs a power c[j]^n with c[j] not 1 and |n| > 1000.
func FibreOf(m int, e [][]int64, c []*big.Rat) Fibre {
    f := Fibre{Equations: equations(e, c), Dim: -1}
    for z := range 1 << m { // the variables in the set z are 0, the others not
        if !zerosFit(e, c, z) {
            continue // some monomial is 0 and c[j] is not, or the other way
        }
        if rank, ok := solvable(e, c); ok {
            f.Dim = max(f.Dim, m-bits.OnesCount(uint(z))-rank)
        }
    }
    return f
}

// solvable looks at the equations with c[j] not 0, in nonzero variables. It
// returns the rank of their exponents, and whether each relation between the
// monomials also holds between the numbers c[j].
func solvable(e [][]int64, c []*big.Rat) (int, bool) {
    var rows [][]int64
    var values []*big.Rat
    for j := range e {
        if c[j].Sign() != 0 {
            rows, values = append(rows, e[j]), append(values, c[j])
        }
    }
    s := smith.Smith(smith.Int{}, smith.Ints(rows))
    for _, relation := range s.P[s.Rank:] { // these rows of P kill the exponents
        product := big.NewRat(1, 1)
        for j, n := range relation {
            product.Mul(product, power(values[j], n)) // panics if n is too large
        }
        if product.Cmp(big.NewRat(1, 1)) != 0 {
            return s.Rank, false
        }
    }
    return s.Rank, true
}
```
:::

Sıfır olan değişkenlerin her kümesi için, kalan denklemler öteki değişkenlerin sıfırdan farklı değerleriyle çözülür. Bunların ancak ve ancak tek terimliler arasındaki her çarpımsal bağıntı $c_j$'ler arasında da geçerli ise bir çözümü vardır. O zaman çözüm kümesinin boyutu, sıfırdan farklı değişkenlerin sayısı eksi üslerin rankıdır.

Bunu görmek için $E$, her $c_j \neq 0$ için bir satırı ve sıfırdan farklı her değişken için bir sütunu olan üs matrisi olsun. $PEQ = D$, rankı $r$ olan Smith biçimi olsun. $Q$, $\mathbb{Z}$ üzerinde tersinir olduğundan sıfırdan farklı yeni $z_i$ koordinatlarını verir. $P$ tersinir olduğundan satırları, denklemleri denk bir sistemde birleştirir: $c'_i = \prod_j c_j^{P_{ij}}$ olmak üzere $i \le r$ için $z_i^{d_i} = c'_i$ ve $i > r$ için $1 = c'_i$. Program $1 = c'_i$ denklemlerini test eder. İlk $r$ denklemin sonlu sayıda ve en az bir çözümü vardır ve öteki $z_i$'ler sıfırdan farklı herhangi sayılar olabilir.

$P_{ij}$'ler, üsler büyük olmadığında bile büyük olabilir. Program, $c_j \neq 1$ ve $\lvert P_{ij} \rvert > 1000$ olan bir $c_j^{P_{ij}}$ kuvvetine ihtiyaç duyduğunda bir iletiyle durur.

$y_1 = x$, $y_2 = xu$ için program $(0, 0)$ üzerinde bir doğru, $(1, 2)$ üzerinde bir nokta ve $(0, 1)$ üzerinde boş bir lif bulur. Hem kaynağın hem tabanın boyutu $2$'dir, dolayısıyla @eq:flt-height gereğince düz bir homomorfizmanın boyutu $1$ olan lifi olmazdı.

## Hilbert polinomları

Projektif ailelerin boyuttan daha ince değişmezleri vardır. $A$ bir Noether bölgesi ve $J$ homojen bir ideal, her $x_i$'nin derecesi $1$ olmak üzere $S = A[x_0, \dots, x_m]/J$ olsun. $A$'nın bir $\mathfrak{p}$ asalı için $S(\mathfrak{p}) = S \otimes_A k(\mathfrak{p})$ halkası, $k(\mathfrak{p})$ cismi üzerinde, $\mathfrak{p}$ üzerindeki lifi betimleyen dereceli bir cebirdir. @thm:hsam-hilbert gereğince bunun bir $P_{\mathfrak{p}}$ Hilbert polinomu vardır.

::: proposition prop:flt-hilbert (Düz dereceli halkaların Hilbert fonksiyonları sabittir)
$A$, $J$ ve $S$ yukarıdaki gibi olsun.

1. $S$, $A$ üzerinde düz ise her $n$ için $\dim_{k(\mathfrak{p})} S(\mathfrak{p})_n$ sayısı $A$'nın bütün $\mathfrak{p}$ asalları için aynıdır.
2. $A$ bir esas ideal bölgesi ise ve bu sayılar her $n$ için bütün $\mathfrak{p}$'lerde aynı ise $S$, $A$ üzerinde düzdür.
:::

::: proof
Derecesi $n$ olan $S_n$ parçası, derecesi $n$ olan tek terimlilerin gerdiği sonlu üreteçli bir $A$-modülüdür ve $S = \bigoplus_n S_n$'dir.

1. $S_n$, $S$'nin bir direkt toplam terimidir, dolayısıyla düzdür. @thm:flt-local-free gereğince $(S_n)_{\mathfrak{p}}$ bir $r_{\mathfrak{p}}$ rankıyla serbesttir ve $S(\mathfrak{p})_n = S_n \otimes_A k(\mathfrak{p})$'nin boyutu $r_{\mathfrak{p}}$'dir. $(0) \subseteq \mathfrak{p}$ asalında daha ileri yerelleştirin. Bu, $r_{\mathfrak{p}} = r_{(0)}$ olduğunu gösterir.
2. $S_n$, serbest bir $A^r$ modülünün ve $d_i$ ne $0$ ne de tersinir olmak üzere sonlu sayıda $A/(d_i)$ modülünün direkt toplamıdır. Bir $d_1$ varsa, $d_1$'i içeren bir $\mathfrak{p}$ asalı üzerindeki lifin boyutu, $(0)$ üzerindeki lifin $r$ olan boyutundan daha büyüktür. Demek ki böyle bir eleman yoktur ve $S_n$ serbesttir.
:::

::: lean prop:flt-hilbert
:::

Geometrik ifade daha azını ister. Her $i$ için, $S_{x_i}$ yerelleştirmesinde derecesi $0$ olan elemanlar düz bir $A$-modülü oluşturuyorsa $S$'nin $X$ projektif ailesi $A$ üzerinde düzdür. Aşağıdaki teorem, [@hartshorne1977, Teorem III.9.9] teoremidir. Onu, G13'te kullanılmak üzere, ispatsız ifade ediyoruz.

::: theorem thm:flt-hilbert-polynomial (Düz ailelerde Hilbert polinomları)
$A$ bir Noether bölgesi ve $J$ homojen olmak üzere $S = A[x_0, \dots, x_m]/J$ olsun. $S$'nin projektif ailesi ancak ve ancak liflerin $P_{\mathfrak{p}}$ Hilbert polinomları $A$'nın bütün $\mathfrak{p}$ asalları için aynı ise $A$ üzerinde düzdür.
:::

::: lean thm:flt-hilbert-polynomial
:::

Bunu $A = k[t]$ üzerindeki iki aile üzerinde kontrol ediyoruz. Birincisi, $xy = t$'nin projektif biçimi olan $S = k[t][x, y, z]/(xy - tz^2)$'dir. $t$'nin değeri ne olursa olsun her lif halkası, üç değişkenli bir polinom halkasının, derecesi $2$ olan sıfırdan farklı bir forma göre bölüm halkasıdır. @eq:hsam-hypersurface-series gereğince Hilbert serisi $(1 + T)/(1 - T)^2$'dir, dolayısıyla her $\mathfrak{p}$ için $P_{\mathfrak{p}}(n) = 2n + 1$ olur. @prop:flt-hilbert gereğince $S$ düzdür, dolayısıyla aile de düzdür. $t \ne 0$ için lif pürüzsüz bir koniktir, $t = 0$ için bir doğru çiftidir ve ikisinin polinomu aynıdır.

İkincisi $S = k[t][x, y]/(tx)$'tir. $(t)$ üzerindeki lif, $P(n) = n + 1$ olan projektif doğrudur ve öteki bütün lifler $k(\mathfrak{p})[x, y]/(x)$, yani $P(n) = 1$ olan bir noktadır. Polinomlar farklıdır. Aile düz değildir: $S_y$'nin derecesi $0$ olan parçasında $x/y$ elemanı $0$ değildir ve $t \cdot x/y = 0$'dır.

::: check chk:flt-families
1. $k[t] \to k[x, y, t]/(x^2 - ty)$ düz müdür? Hangi lif indirgenmiş değildir?
2. Hangi $n$ tam sayıları için $\mathbb{Z}[x]/(nx - 1)$, $\mathbb{Z}$ üzerinde düzdür? Hangileri için sadık düzdür?
3. Bir $\mathbb{Z}$-modülünün $3$ satırlı ve Smith biçimi $\operatorname{diag}(1, 1)$ olan bir sunum matrisi vardır. Modül düz müdür ve rankı nedir?
:::
