---
title: İspatın sonu
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/05-dlwt-proof.md
source_hash: "adf4dbc1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $J_i$ küçüktür ve her $J_i$, cebirsel tam sayılardan oluşan bir halkada $(p-1)!$ çarpanını içerir. Henüz bir çelişki yoktur: sıfırdan farklı bir cebirsel tam sayı küçük olabilir. Örneğin $(\sqrt2 - 1)^{10}$ yaklaşık $0.00015$'tir. $J_i$ yerine hangi tam sayıyı alırız? Hepsinin çarpımını alırız.

::: proposition prop:dlwt-product ($J_i$ sayılarının çarpımı) {lean="none: a step of the proof on paper"}
$C$ ve $J_1, \dots, J_n$ sayıları @def:dlwt-integrals içindeki gibi olsun ve $\operatorname{ev}(C) = 0$ olduğunu varsayalım. $D_i$ sayıları @lem:dlwt-divisible içindeki sayılar olmak üzere $D = D_1 \cdots D_n$ olsun; ayrıca $b = \beta_1 \cdots \beta_n$ ve $N = J_1 \cdots J_n$ olsun.

1. $D$ ve $b$ sıfırdan farklı tam sayılardır.
2. $N$ bir tam sayıdır, $((p-1)!)^n$ sayısı $N$'yi böler ve şu denklik sağlanır:
$$ \frac{N}{((p-1)!)^n} \equiv (-1)^n\,l^{np}\,b\,D^p \pmod p . $$ {#eq:dlwt-congruence}

Dolayısıyla $p$ asalı $l$, $b$ ve $D$ sayılarından hiçbirini bölmüyorsa $N \neq 0$ ve $\lvert N\rvert \geq ((p-1)!)^n$ olur.
:::

Kaçınılacak asallar sonlu bir küme oluşturur: $l\,b\,D$ sayısının asal bölenleri. Bu küme $p$'ye bağlı değildir, çünkü $l$, $b$ ve $D$ de $p$'ye bağlı değildir.

::: proof
*Permütasyon.* $G$, $K$'nin Galois grubu olsun ve $\sigma \in G$ olsun. $\sigma(\alpha_i)$ sayısı $\alpha_i$'nin bir eşleniğidir. $C$ tam olduğundan bu sayı üslerden biridir; $\sigma(\alpha_i) = \alpha_{\tau(i)}$ ve $\beta_{\tau(i)} = \beta_i$ diyelim. $\sigma$ dönüşümü birebirdir, bu yüzden $\tau$, $1, \dots, n$ sayılarının bir permütasyonudur. Bu permütasyon $\sigma$'ya bağlıdır.

$\sigma$'yı $f_i$'nin katsayılarına uygulayın. $(x - \alpha_1) \cdots (x - \alpha_n)$ çarpımı değişmez, çünkü yalnızca çarpanlarının yerleri değişir. $x - \alpha_i$ böleni $x - \alpha_{\tau(i)}$ olur. Böylece $f_i$, $f_{\tau(i)}$ olur ve $F_i$, $F_{\tau(i)}$ olur. Bu nedenle $\sigma(F_i(\alpha_k)) = F_{\tau(i)}(\alpha_{\tau(k)})$ elde edilir. @lem:dlwt-values ve $\beta_k = \beta_{\tau(k)}$ gereğince şu bulunur:
$$ \sigma(J_i) = -\sum_k\beta_{\tau(k)}F_{\tau(i)}(\alpha_{\tau(k)}) = J_{\tau(i)} . $$ {#eq:dlwt-permutation}
Aynı şekilde $\sigma(D_i) = \prod_{k \neq i}(l\alpha_{\tau(i)} - l\alpha_{\tau(k)}) = D_{\tau(i)}$ olur.

*Madde 1.* Son formül gereğince $\sigma$, $D$'nin çarpanlarını permütasyona uğratır, bu yüzden her $\sigma \in G$ için $\sigma(D) = D$ olur. Demek ki $D$ rasyoneldir (@thm:ftgt-galois-equiv). $D$ bir cebirsel tam sayıdır, dolayısıyla $D \in \mathbb{Z}$ olur (@prop:nfld-fractions). Hiçbir $D_i$ sıfır değildir. $b$ sayısı, sıfırdan farklı tam sayıların bir çarpımıdır.

*Madde 2.* @lem:dlwt-divisible gereğince öyle $\theta_i \in K$ cebirsel tam sayıları vardır ki şu eşitlik sağlanır:
$$ J_i = (p-1)!\,\bigl(-\beta_i\,l^pD_i^p + p\,\theta_i\bigr) . $$
Bu eşitlikleri çarpın. $N = ((p-1)!)^nM$ elde ederiz; burada $M$ şudur:
$$ M = (-1)^n\,b\,l^{np}D^p + p\,\theta , $$
ve $\theta$ sayısı, cebirsel tam sayılar olan $\theta_i$ ve $D_i$ sayılarının tam sayı katsayılı bir polinomudur. Demek ki $M$ ve $\theta$ cebirsel tam sayılardır. @eq:dlwt-permutation gereğince $N$ çarpımı $G$ altında sabit kalır, bu yüzden $N$ ve $M$ rasyoneldir. Dolayısıyla $M \in \mathbb{Z}$ olur. O hâlde $\theta = \frac1p\bigl(M - (-1)^nb\,l^{np}D^p\bigr)$ de rasyoneldir ve o da bir tam sayıdır. Bu, @eq:dlwt-congruence ile verilen denkliktir.

$p$ sayısı $l$, $b$ ve $D$ sayılarından hiçbirini bölmüyorsa $p$, $M$'yi bölmez. Özel olarak $M \neq 0$ olur, dolayısıyla $\lvert M\rvert \geq 1$ olur.
:::

Artık bütün parçalar hazırdır.

::: proof
*@thm:dlwt-linear için ispat.* Farklı $\alpha_i$ cebirsel sayıları ve hepsi birden sıfır olmayan cebirsel katsayılar için $\beta_1e^{\alpha_1} + \dots + \beta_ne^{\alpha_n} = 0$ olduğunu varsayalım. @prop:dlwt-reduction gereğince $\operatorname{ev}(C) = 0$ olan ve en az iki terimi bulunan bir tam biçimsel toplam $C$ vardır. Bundan sonra $n$, $\alpha_i$ ve $\beta_i$, @eq:dlwt-complete-sum içindeki gibi $C$'ye aittir. $p$, $l\,b\,D$ sayısını bölmeyen bir asal olsun. @prop:dlwt-product ve @lem:dlwt-small gereğince şu sağlanır:
$$ ((p-1)!)^n \leq \lvert J_1 \cdots J_n\rvert \leq c^{np}, \quad\text{dolayısıyla}\quad (p-1)! \leq c^p . $$
$c$ sayısı $p$'ye bağlı değildir ve $c^p/(p-1)! \to 0$ olur. Sonsuz sayıda asal vardır ve bunların yalnızca sonlu tanesi $l\,b\,D$ sayısını böler. Demek ki $p$'yi, son eşitsizlik yanlış olacak şekilde seçebiliriz. Bu bir çelişkidir.
:::

@prop:dlwt-equivalent gereğince bu, @thm:dlwt-independence için de bir ispattır.

## Yanlış bir bağıntı, adım adım

::: example ex:dlwt-false-relation (İki artı iki üstel terim)
$C = 2 + [\sqrt2] + [-\sqrt2]$ biçimsel toplamı tamdır. Değeri şudur: $6.3563\ldots$ Bu değerin $0$ olduğunu varsayarız ve ispatı bozulduğu yere kadar izleriz. Veriler $n = 3$, $(\alpha_i) = (0, \sqrt2, -\sqrt2)$, $(\beta_i) = (2, 1, 1)$, $l = 1$ ve $b = 2$ biçimindedir. Burada $D_1 = -2$ ve $D_2 = D_3 = 4$ olur, dolayısıyla $D = -32$ olur. Kaçınılacak yalnız bir asal vardır, o da $2$'dir.

$p = 3$ için polinomlar, @fig:dlwt-polynomials içindeki $f_1$, $f_2$ ile $f_3(x) = -f_2(-x)$ polinomudur. Varsayılan bağıntı şunu verir:
$$ J_1 = -(2F_1(0) + F_1(\sqrt2) + F_1(-\sqrt2)) = -230560, \qquad J_2, J_3 = -238592 \mp 29136\sqrt2 . $$
$\sqrt2 \mapsto -\sqrt2$ otomorfizması $J_1$'i sabit bırakır, $J_2$ ile $J_3$'ün yerlerini değiştirir. Çarpım şudur:
$$ N = -12733443643064320 = (2!)^3 \cdot (-1591680455383040) . $$
Son çarpan $1$'e denktir (modül $3$). Denklik, $(-1)^3 \cdot 2 \cdot (-32)^3 = 65536 \equiv 1$ olacağını öngörür.

İntegraller başka bir şey söyler. Sayısal integrasyonla bulunan değerleri $-1.852$, $2.840$, $-1.648$, çarpımları ise $8.67$'dir. $p = 5$ için bağıntı $N = (4!)^3 \cdot (-10565327879477146247374815625216)$ verir ve integrallerin çarpımı $5.90$'dır. Ama $(4!)^3 = 13824$ sayısının sıfırdan farklı bir katı $5.90$ olamaz. Demek ki bağıntı yanlıştır.
:::

Bu akıl yürütme için sayısal integrasyona ihtiyacımız vardır. İspattaki sınır bunu sayısal integrasyon olmadan yapar: $[-\sqrt2, \sqrt2]$ üzerinde $\lvert x(x^2-2)\rvert \leq 1.0887$ olur ve bu, $\lvert J_1J_2J_3\rvert \leq 32\,\bigl(2\sqrt2\,e^{\sqrt2}\bigr)^3 \cdot 1.0887^{3(p-1)}$ sınırını verir. $p = 7$ için bu, $240000$'den küçüktür ve $(6!)^3 = 373248000$ olur. @lem:dlwt-small içindeki kaba sabit daha büyük bir asal gerektirir. @fig:dlwt-size bu türden bir sınırı gösterir.

::: figure fig:dlwt-size {fig=t8-dlwt-size width=0.85}
@ex:dlwt-false-relation içindeki $\lvert N\rvert$ için iki sınır, logaritmik ölçekte. Üstten sınır, her çarpan için $\lvert x - \alpha_m\rvert \leq 2\sqrt2$ eşitsizliğini kullanır. Bu sınır $((p-1)!)^3$ değerinin altındadır; bu durum $p = 67$'den itibaren geçerlidir.
:::

$J_i$ sayıları $\mathbb{Q}(\sqrt2)$ içindedir. Başka üsler için cismin derecesi büyük olabilir. Bir program bu cisimden kaçınabilir. $g(x) = \prod_i(x - \alpha_i)$ olsun; bu, rasyonel katsayılı bir polinomdur. O hâlde rasyonel katsayılı bir $\Psi$ polinomu için, her $i$'de aynı $\Psi$ ile, $J_i = \Psi(\alpha_i)$ olur ve $\prod_i\Psi(\alpha_i)$, $\Psi$ ile çarpmanın $\mathbb{Q}[y]/(g)$ üzerindeki determinantıdır. Aşağıdaki fonksiyon bu determinantı hesaplar.

```go file=examples/T8/hermite/dlwt_product.go region=norm
// NormMod returns the product of psi(a) over the zeros a of g, as the
// determinant of the multiplication by psi on Q[y]/(g). Index i belongs to y^i.
// The leading coefficient of g is 1, and psi has len(g)-1 coefficients.
func NormMod(psi, g []*big.Rat) *big.Rat {
    n := len(g) - 1
    m := mulRows(psi, g) // row i is y^i psi modulo g
    det := big.NewRat(1, 1)
    for c := range n {
        r := c
        for r < n && m[r][c].Sign() == 0 {
            r++
        }
        if r == n {
            return new(big.Rat)
        }
        if r != c {
            m[r], m[c] = m[c], m[r]
            det.Neg(det)
        }
        det.Mul(det, m[c][c])
        for r := c + 1; r < n; r++ {
            q := new(big.Rat).Quo(m[r][c], m[c][c])
            for j := c; j < n; j++ {
                m[r][j].Sub(m[r][j], new(big.Rat).Mul(q, m[c][j]))
            }
        }
    }
    return det
}
```

::: check chk:dlwt-proof
1. $C = 1 - 2[2]$ için $D_1$, $D_2$, $D$ ve $b$ değerlerini hesaplayın. İspat hangi asallardan kaçınır?
2. @ex:dlwt-false-relation içinde $J_1$ neden rasyoneldir de $J_2$ değildir?
3. İspat, eşlenik üslerin katsayılarının eşit olduğunu nerede kullanır?
:::
