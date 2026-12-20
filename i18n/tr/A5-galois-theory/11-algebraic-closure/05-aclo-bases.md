---
title: Aşkınlık tabanları ve aşkınlık derecesi
source: content/A5-galois-theory/11-algebraic-closure/05-aclo-bases.md
source_hash: "5b7c44c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör uzayının tabanı, uzayı geren bağımsız bir kümedir. Bir aşkınlık tabanı ise cebirsel bağımsız bir kümedir ve bütün cisim bu küme üzerinde cebirseldir. Bu kısımda böyle bir tabanın var olduğunu, bütün tabanların aynı büyüklükte olduğunu ispatlıyor ve bu büyüklüğü örneklerde hesaplıyoruz.

## Aşkınlık tabanları

::: definition def:aclo-basis (Aşkınlık tabanı ve aşkınlık derecesi)
$L/K$ bir genişleme olsun. $K$ üzerinde cebirsel bağımsız olan ve $L$ cismi $K(B)$ üzerinde cebirsel olacak biçimde seçilen bir $B \subseteq L$ alt kümesine $L/K$ genişlemesinin bir **aşkınlık tabanı** (transcendence basis) denir. Bir aşkınlık tabanının kardinalitesine $L/K$ genişlemesinin **aşkınlık derecesi** (transcendence degree) denir ve bu sayı $\operatorname{trdeg}_K L$ ile gösterilir.
:::

Aşkınlık derecesinin tanımı ancak @thm:aclo-degree-invariant sonrasında anlam kazanır, çünkü bu teorem bütün aşkınlık tabanlarının aynı büyüklükte olduğunu gösterir. Bir aşkınlık tabanı genişlemeyi iki parçaya ayırır (@fig:aclo-tower): rasyonel fonksiyonlar cismine izomorf olan saf aşkın bir parça $K(B)/K$ (@def:aclo-pure) ve cebirsel bir parça $L/K(B)$.

::: figure fig:aclo-tower {fig=a5-aclo-tower width=0.8}
Bir $B$ aşkınlık tabanı için $K \subseteq K(B) \subseteq L$ kulesi. Solda: genel durum. Sağda: $B = \{x, y\}$ ile $L = \mathbb{Q}(x, y, \sqrt{x^2 + y^2})$; burada $L$'nin $\mathbb{Q}(x, y)$ üzerindeki derecesi 2'dir.
:::

@lem:aclo-adjoin gereğince, cebirsel bağımsız bir $B$ kümesi, ancak ve ancak ona yeni bir eleman eklenemiyorsa aşkınlık tabanıdır: her $t \in L$ elemanı $K(B)$ üzerinde cebirseldir. Yani aşkınlık tabanı, maksimal cebirsel bağımsız bir kümedir.

::: theorem thm:aclo-degree-invariant (Aşkınlık tabanları vardır ve aynı büyüklüktedir)
$L/K$ bir genişleme olsun.

1. $S \subseteq T \subseteq L$ olsun; $S$, $K$ üzerinde cebirsel bağımsız olsun ve $L$, $K(T)$ üzerinde cebirsel olsun. O zaman $S \subseteq B \subseteq T$ olacak şekilde bir $B$ aşkınlık tabanı vardır. Özel olarak $L/K$ genişlemesinin bir aşkınlık tabanı vardır.
2. $L/K$ genişlemesinin herhangi iki aşkınlık tabanının kardinalitesi aynıdır.
:::

::: proof
1. $P$, $S \subseteq A \subseteq T$ olan cebirsel bağımsız $A$ kümelerinin, kapsama ile sıralanmış kümesi olsun. $P$, $S$'yi içerir. $P$'deki bir zincirin birleşimi bağımsızdır, çünkü elemanlarının her sonlu listesi zincirin tek bir üyesinde yer alır. Zorn lemması (@thm:fld-zorn) gereğince $P$'nin bir $B$ maksimal elemanı vardır. $B$'nin maksimalliği ve @lem:aclo-adjoin gereğince her $t \in T \setminus B$ elemanı $K(B)$ üzerinde cebirseldir. $K(B)$ üzerinde cebirsel olan $L$ elemanları, @thm:fext-algebraic-subfield gereğince bir cisim oluşturur. Bu cisim $T$'yi içerir, dolayısıyla $K(T)$'yi de içerir ve $K(T)$, $K(B)$ üzerinde cebirseldir. $L$, $K(T)$ üzerinde cebirsel olduğundan @thm:fext-algebraic-tower gereğince $L$, $K(B)$ üzerinde cebirseldir. Son cümle için $S = \emptyset$ ve $T = L$ alın.

2. Önce $B = \{b_1, \dots, b_n\}$ sonlu bir aşkınlık tabanı olsun ve $c_1, \dots, c_m$, cebirsel bağımsız bir $C$ kümesinin farklı elemanları olsun. $m \leq n$ olduğunu gösteriyoruz.

$k \leq \min(m, n)$ üzerinden tümevarımla, $b_i$'ler yeniden numaralandırıldıktan sonra $B_k = \{c_1, \dots, c_k, b_{k+1}, \dots, b_n\}$ kümesinin bir aşkınlık tabanı olduğunu ispatlıyoruz. $k = 0$ için bu küme $B$'dir. Önermenin $k < \min(m, n)$ için doğru olduğunu varsayalım. @lem:aclo-adjoin gereğince $c_{k+1}$ elemanı $K(B_k)$ üzerinde cebirseldir ve $K(c_1, \dots, c_k)$ üzerinde aşkındır. $D \subseteq \{b_{k+1}, \dots, b_n\}$, $c_{k+1}$'in $K(c_1, \dots, c_k, D)$ üzerinde cebirsel olduğu en küçük küme olsun. $D$ boş değildir. $b_{k+1} \in D$ olacak şekilde yeniden numaralandırın. $D$'nin seçimi gereğince $c_{k+1}$, $K(c_1, \dots, c_k, D \setminus \{b_{k+1}\})$ üzerinde aşkındır. @prop:aclo-exchange gereğince $b_{k+1}$, $K(B_{k+1})$ üzerinde cebirseldir.

Böylece $B_k$'nin her elemanı $K(B_{k+1})$ üzerinde cebirseldir ve 1. maddedeki akıl yürütmeyle $L$, $K(B_{k+1})$ üzerinde cebirseldir. $B_{k+1}$'in bağımsız olduğunu göstermek kalıyor. $R = B_{k+1} \setminus \{c_{k+1}\} = B_k \setminus \{b_{k+1}\}$ olsun. $R$, $B_k$'nin alt kümesi olduğundan bağımsızdır. $c_{k+1}$, $K(R)$ üzerinde cebirsel olsaydı, $K(R \cup \{c_{k+1}\})$ üzerinde cebirsel olan $b_{k+1}$ elemanı $K(R)$ üzerinde cebirsel olurdu; bu, $B_k$'nin bağımsızlığına aykırıdır. Demek ki $c_{k+1}$, $K(R)$ üzerinde aşkındır ve @lem:aclo-adjoin gereğince $B_{k+1} = R \cup \{c_{k+1}\}$ bağımsızdır.

$m > n$ ise tümevarım $k = n$'ye ulaşır ve $B_n = \{c_1, \dots, c_n\}$ bir aşkınlık tabanıdır. O zaman $c_{n+1}$ elemanı $K(c_1, \dots, c_n)$ üzerinde cebirseldir; bu, $C$'nin bağımsızlığına aykırıdır. Yani $m \leq n$. Dolayısıyla her bağımsız küme en çok $n$ elemanlıdır. O zaman diğer her $C$ aşkınlık tabanı sonludur ve $|C| \leq n$ olur; simetri gereğince $n \leq |C|$ elde edilir.

Şimdi $B$ ve $C$ sonsuz aşkınlık tabanları olsun. Her $b \in B$ elemanı $K(C)$ üzerinde cebirseldir, dolayısıyla $C$'nin bir sonlu $C_b \subseteq C$ alt kümesi için $K(C_b)$ üzerinde cebirseldir. $C' = \bigcup_{b \in B} C_b$ olsun. O zaman $B \subseteq \operatorname{cl}(C')$ olur, yani $L$, $K(C')$ üzerinde cebirseldir. Bir $c \in C$ elemanı $C'$ içinde olmasaydı, $c$ elemanı $K(C')$ üzerinde cebirsel olurdu; bu, $C$'nin bağımsızlığına aykırıdır. Demek ki $C = C'$, $|B|$ tane sonlu kümenin birleşimidir ve @thm:crd-union-bound gereğince $|C| \leq |B| \cdot \aleph_0$ olur. $B$ sonsuz olduğundan $|B| \cdot \aleph_0 = |B|$ (@prop:crd-max), yani $|C| \leq |B|$. Simetri gereğince $|B| \leq |C|$ ve Schröder-Bernstein teoremi (@thm:schroeder-bernstein) gereğince $|B| = |C|$.
:::

Teoremin 1. maddesi varlıktan fazlasını söyler. Her cebirsel bağımsız küme bir aşkınlık tabanına genişler ve $L$'nin üzerinde cebirsel olduğu her küme bir aşkınlık tabanı içerir. Bunlar, vektör uzayları için @thm:fld-basis-exists içindeki sonucun iki yarısıdır.

## Derecenin hesaplanması

::: example ex:aclo-trdeg (Aşkınlık dereceleri)
1. $\{x_1, \dots, x_n\}$ tabanıyla $\operatorname{trdeg}_K K(x_1, \dots, x_n) = n$.
2. Ancak ve ancak $\operatorname{trdeg}_K L = 0$ ise $L/K$ cebirseldir; taban boş kümedir. Yani $\operatorname{trdeg}_{\mathbb{Q}} \overline{\mathbb{Q}} = 0$ ve $\operatorname{trdeg}_{\mathbb{F}_p} \overline{\mathbb{F}}_p = 0$.
3. $L = \mathbb{Q}(x, y, z)$ ve $z = \sqrt{x^2 + y^2}$ olsun. $z$, $\mathbb{Q}(x, y)$ üzerinde $Z^2 - x^2 - y^2$ polinomunun köküdür, dolayısıyla $\{x, y\}$ bir aşkınlık tabanıdır. Yani $\operatorname{trdeg}_{\mathbb{Q}} L = 2$. $y$, $Y^2 - (z^2 - x^2)$ polinomunun kökü olduğundan $\{x, z\}$ başka bir tabandır; $\{y, z\}$ de öyledir.
4. $\mathbb{Q}(e, e^2) = \mathbb{Q}(e)$ cisminin aşkınlık derecesi 1'dir, çünkü @prop:aclo-hermite-lindemann gereğince $e$ aşkındır.
5. $\mathbb{Q}(e, \pi)$ cisminin aşkınlık derecesi 1 ya da 2'dir ve hangisi olduğunu kimse bilmiyor.
6. Çemberin fonksiyon cismi (@prop:aclo-circle), $x$ aşkın ve $y^2 = 1 - x^2$ olmak üzere $\mathbb{Q}(x, y)$ cismidir. Aşkınlık derecesi 1'dir ve taban $\{x\}$'tir.
:::

Üçüncü örnek birçok biçimde karşımıza çıkar. $L$, $n$ elemanla üretiliyorsa ve aşkınlık derecesi $n$ ise, teoremin 1. maddesi gereğince bu $n$ eleman bir tabandır. $L$, $n$ elemanla üretiliyorsa aşkınlık derecesi en çok $n$'dir.

Karakteristik 0'da pratik bir test vardır. $f_1, \dots, f_m \in K[x_1, \dots, x_n]$ polinomları, ancak ve ancak $J = (\partial f_i/\partial x_j)$ Jacobi matrislerinin $K(x_1, \dots, x_n)$ üzerindeki rankı $m$ ise cebirsel bağımsızdır.

::: remark rem:aclo-jacobian (Jacobi ölçütü)
$K$'nin karakteristiği 0 olsun ve $f_1, \dots, f_m \in K[x_1, \dots, x_n]$ olsun. O zaman $\operatorname{trdeg}_K K(f_1, \dots, f_m)$, $J$ Jacobi matrisinin $K(x_1, \dots, x_n)$ üzerindeki rankına eşittir. Bunu burada ispatlamıyoruz. Bir yön zincir kuralından çıkar. Sıfırdan farklı, en küçük dereceli bir $F$ için $F(f_1, \dots, f_m) = 0$ olsun. O zaman $(\partial F/\partial y_i)(f_1, \dots, f_m)$ vektörü sıfırdan farklıdır ve $J$ bu vektörle soldan çarpıldığında sıfır olur. $J$'nin bir noktadaki rankı, $K(x_1, \dots, x_n)$ üzerindeki rankını aşmaz ve has bir hiperyüzeyin dışındaki her noktada eşitlik sağlanır. Bu yüzden birkaç rastgele noktadaki en büyük rank, yüksek olasılıkla dereceyi verir.
:::

Paket, rankı $\mathbb{Q}$ üzerinde, beş sabit noktada kesin olarak hesaplar.

```go file=examples/A5/transcend/transcend.go region=jacobian
// Term is a monomial c x_1^e_1 ... x_n^e_n.
type Term struct {
    Coef int64
    Exp  []int
}

// MPoly is a polynomial in n variables with integer coefficients, a sum
// of terms.
type MPoly []Term

// Diff returns the partial derivative of f by the variable j.
func (f MPoly) Diff(j int) MPoly {
    var g MPoly
    for _, t := range f {
        if t.Exp[j] == 0 {
            continue
        }
        e := append([]int(nil), t.Exp...)
        e[j]--
        g = append(g, Term{t.Coef * int64(t.Exp[j]), e})
    }
    return g
}

// Eval returns the value of f at the rational point x.
func (f MPoly) Eval(x []*big.Rat) *big.Rat {
    s := new(big.Rat)
    for _, t := range f {
        v := new(big.Rat).SetInt64(t.Coef)
        for j, e := range t.Exp {
            for range e {
                v.Mul(v, x[j])
            }
        }
        s.Add(s, v)
    }
    return s
}

// TrDeg returns the transcendence degree over Q of the field generated by
// the polynomials fs in n variables. In characteristic 0 it is the rank of
// the Jacobian matrix (d f_i / d x_j) over Q(x_1, ..., x_n), and the rank at
// a point is at most that rank, with equality off a proper hypersurface.
// TrDeg takes the largest rank at a few fixed points.
func TrDeg(fs []MPoly, n int) int {
    best := 0
    seed := int64(7)
    for range 5 {
        x := make([]*big.Rat, n)
        for j := range x {
            seed = (seed*1103515245 + 12345) % 2147483648
            x[j] = big.NewRat(seed%97+2, seed%13+1)
        }
        m := make([][]*big.Rat, len(fs))
        for i, f := range fs {
            m[i] = make([]*big.Rat, n)
            for j := range n {
                m[i][j] = f.Diff(j).Eval(x)
            }
        }
        best = max(best, rank(m))
    }
    return best
}

// rank returns the rank of a matrix over Q by Gaussian elimination.
func rank(m [][]*big.Rat) int {
    r := 0
    if len(m) == 0 {
        return 0
    }
    for c := 0; c < len(m[0]) && r < len(m); c++ {
        piv := -1
        for i := r; i < len(m); i++ {
            if m[i][c].Sign() != 0 {
                piv = i
                break
            }
        }
        if piv < 0 {
            continue
        }
        m[r], m[piv] = m[piv], m[r]
        for i := r + 1; i < len(m); i++ {
            if m[i][c].Sign() == 0 {
                continue
            }
            k := new(big.Rat).Quo(m[i][c], m[r][c])
            for j := c; j < len(m[i]); j++ {
                m[i][j] = new(big.Rat).Sub(m[i][j], new(big.Rat).Mul(k, m[r][j]))
            }
        }
        r++
    }
    return r
}
```

::: example ex:aclo-jacobian (Jacobi rankından dereceler)
1. $\mathbb{Q}(x, y)$ içinde $x + y$, $xy$ ve $x^2 + y^2$: $J$'nin satırları $(1, 1)$, $(y, x)$ ve $(2x, 2y)$'dir. $x - y \neq 0$ olduğundan rank 2'dir, yani $\operatorname{trdeg} = 2$. Gerçekten $x^2 + y^2 = (x + y)^2 - 2xy$.
2. $x$ ve $x^2$: satırlar $(1)$ ve $(2x)$'tir, rank 1'dir.
3. Üç değişkenli temel simetrik polinomlar $e_1, e_2, e_3$: rank 3'tür ve $J$'nin determinantı $\pm(x_1 - x_2)(x_1 - x_3)(x_2 - x_3)$'tür.
4. Üç değişkenli kuvvet toplamları $p_1, p_2, p_3, p_4$: üç sütun olduğundan rank en çok 3'tür ve ilk üçünün, yani $p_1, p_2, p_3$ polinomlarının rankı zaten 3'tür. Newton özdeşlikleri (@prop:splf-newton-identities), $p_4$'ü $p_1$, $p_2$ ve $p_3$ cinsinden bir polinom olarak yazar.
5. $x^2 + y^2 - z^2$, $x$ ve $y$: rank 3'tür. Gerçekten, $z^2 = x^2 + y^2 - (x^2 + y^2 - z^2)$ olduğundan $\mathbb{Q}(x, y, z)$, bu üçünün ürettiği cisim üzerinde cebirseldir. $\mathbb{Q}[x, y, z]/(x^2 + y^2 - z^2)$ halkasında ilk polinom 0 olur ve kesirler cisminin aşkınlık derecesi 2'dir (@exr:aclo-cone).
:::

::: pitfall pit:aclo-jacobian-char-p (Jacobi testi p karakteristiğinde geçersizdir)
$\mathbb{F}_p(x)$ cisminde $x^p$ elemanı $\mathbb{F}_p$ üzerinde aşkındır ama türevi $px^{p-1}$ sıfırdır. Dolayısıyla tek bir $x^p$ polinomunun Jacobi matrisinin rankı 0'dır, oysa $\operatorname{trdeg} \mathbb{F}_p(x^p) = 1$. Ölçüt karakteristik 0'ı, ya da en azından ayrılabilir bir genişlemeyi gerektirir.
:::

## Aynı dereceli cebirsel kapalı cisimler

Cebirsel kapalı bir cisim iki sayıyla belirlenir: karakteristiği ve asal cisim üzerindeki aşkınlık derecesi. Bu, Steinitz'in 1910 tarihli teoremidir [@steinitz1910].

::: proposition prop:aclo-closed-isomorphic (Cebirsel kapalı cisimlerin sınıflandırılması)
$L$ ve $L'$ aynı karakteristikli cebirsel kapalı cisimler olsun ve $k$ ortak asal cisimleri, yani $\mathbb{Q}$ ya da $\mathbb{F}_p$ olsun. $\operatorname{trdeg}_k L = \operatorname{trdeg}_k L'$ ise $L \cong L'$ olur.
:::

::: proof
$B$ ve $B'$ sırasıyla $L/k$ ve $L'/k$ genişlemelerinin aşkınlık tabanları olsun ve $\beta \colon B \to B'$ bir bire bir örten dönüşüm olsun. $B$ ve $B'$ cebirsel bağımsız olduğundan, @def:aclo-independent sonrasındaki tartışmadaki gibi $\beta$, bir $\sigma \colon k(B) \to k(B')$ izomorfizmasına genişler. $L$, $k(B)$ üzerinde cebirsel ve cebirsel kapalıdır, dolayısıyla $k(B)$'nin bir cebirsel kapanışıdır. Aynı biçimde $L'$, $k(B')$'nin ve $\sigma$ aracılığıyla $k(B)$'nin bir cebirsel kapanışıdır. @thm:aclo-uniqueness gereğince $\sigma$, bir $L \to L'$ izomorfizmasına genişler.
:::

$\mathbb{C}$ için $\mathbb{Q}$ üzerindeki aşkınlık derecesi, $\mathbb{R}$'nin kardinalitesidir. Bir $B$ aşkınlık tabanı sayılabilir olamaz: o zaman $\mathbb{Q}(B)$ sayılabilir olurdu ve @prop:aclo-countable ispatı gereğince onun üzerinde cebirsel elemanlar da sayılabilir olurdu. $\mathbb{Q}(B)$'nin $\mathbb{C}$ içindeki cebirsel kapanışı bütün $\mathbb{C}$'dir, dolayısıyla $B$ sayılamazdır. Aynı türden daha keskin bir sayım $|B| = |\mathbb{R}|$ verir.

::: example ex:aclo-automorphisms-c (Karmaşık sayıların vahşi otomorfizmaları)
$\{\pi\}$'yi $\mathbb{C}/\mathbb{Q}$ genişlemesinin bir $B$ aşkınlık tabanına, $\{e\}$'yi bir $B'$ tabanına genişletin. $B \setminus \{\pi\}$ ve $B' \setminus \{e\}$ kümelerinin ikisinin de kardinalitesi $\mathbb{R}$'ninkine eşittir, dolayısıyla $\pi$'yi $e$'ye gönderen bir $B \to B'$ bire bir örten dönüşümü vardır. @prop:aclo-closed-isomorphic ispatı bunu, $\sigma(\pi) = e$ olan bir $\sigma$ otomorfizmasına dönüştürür. Böyle bir $\sigma$ sürekli değildir, çünkü $\mathbb{C}$'nin sürekli otomorfizmaları yalnızca birim dönüşüm ve karmaşık eşlenik almadır ve ikisi de $\pi$'yi sabit bırakır. Böyle bir $\sigma$ ancak Zorn lemması sayesinde vardır ve kimse onu açıkça yazamaz.
:::

::: check chk:aclo-bases
1. $\mathbb{Q}(x, y, z, xy/z)$ cisminin $\mathbb{Q}$ üzerinde bir aşkınlık tabanını ve aşkınlık derecesini bulun.
2. $\mathbb{Q}(x, y)$ içinde $x^2 - y^2$ ve $x - y$ polinomlarının Jacobi matrisini hesaplayın. Bu iki polinom bağımsız mı?
3. $\mathbb{C}$ neden $\mathbb{Q}(t)$'nin bir cebirsel kapanışına izomorf değildir?
:::
