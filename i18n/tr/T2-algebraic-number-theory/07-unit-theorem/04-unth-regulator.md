---
title: "Temel birimler ve regülatör"
source: content/T2-algebraic-number-theory/07-unit-theorem/04-unth-regulator.md
source_hash: "62b608d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Temel birimler sistemleri

Dirichlet teoremi $\Lambda_K$'nin bir tabanını verir. Birimler diliyle bu şunu söyler.

::: corollary cor:unth-fundamental (Temel birimler vardır)
$K$'nin öyle $\varepsilon_1, \dots, \varepsilon_r$ birimleri vardır ki $K$'nin her $u$ birimi tek bir biçimde şöyle yazılır:
$$ u = \zeta\,\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}, \qquad \zeta \in \mu_K, \quad k_1, \dots, k_r \in \mathbb{Z} . $$
$\varepsilon_1, \dots, \varepsilon_r$ birimlerinin bu özelliği ancak ve ancak $\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$, $\Lambda_K$'yi üretiyorsa vardır.
:::

::: lean cor:unth-fundamental
:::

İspat @exr:unth-fundamental alıştırmasıdır. Böyle birimlere $K$'nin bir **temel birimler sistemi** (system of fundamental units) denir. $r = 1$ ve gerçek gömmesi olan bir cisim için tam olarak dört seçim vardır: $\pm\varepsilon$ ve $\pm\varepsilon^{-1}$. Bir gerçek gömmeyi sabit tutar ve bunlardan $1$'den büyük olan biricik birime cismin *temel birimi* deriz. Bu, $1$'den büyük en küçük birimdir. $r \geq 2$ için sonsuz sayıda sistem vardır: $\varepsilon_1, \varepsilon_2$ ile birlikte $\varepsilon_1\varepsilon_2^k, \varepsilon_2$ de bir sistemdir.

Bu yüzden bütün sistemlerin paylaştığı bir sayı ararız. Bir kafes için bu, bir hücrenin hacmidir (@prop:geon-bases). Burada kafes $\mathbb{R}^r$'de değil $H$'dedir, dolayısıyla bir koordinatı dışarıda bırakırız. Bir sonraki ifade, hangisi olduğunun önemi olmadığını söyler.

::: proposition prop:unth-regulator (Bütün sistemler için tek bir sayı)
$r \geq 1$ olsun, $\varepsilon_1, \dots, \varepsilon_r$, $K$'nin birimleri olsun ve $M$, satırları $\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$ olan $r \times (r + 1)$ matris olsun.

1. $M$'nin bir sütununu silersek kalan $r \times r$ matrisin determinantının mutlak değeri sütuna bağlı değildir.
2. Bir temel birimler sistemi için bu sayı pozitiftir ve bütün sistemler için aynıdır.
3. Bu sayı, $H$ Öklid uzayında $\operatorname{Log}_K(\varepsilon_1), \dots, \operatorname{Log}_K(\varepsilon_r)$'nin hücresinin hacminin $1/\sqrt{r+1}$ katıdır.
:::

::: lean prop:unth-regulator
:::

İspat @exr:unth-regulator alıştırmasıdır. 1\. madde yalnızca her satırın toplamının $0$ olduğunu kullanır. @fig:unth-regulator 2. maddeyi gösterir.

::: definition def:unth-regulator (Regülatör)
Bir temel birimler sistemi için @prop:unth-regulator önermesinin 2. maddesindeki sayıya $K$ **sayı cisminin regülatörü** (regulator of a number field) denir ve bu sayı $R_K$ diye yazılır. $r = 0$ için $R_K = 1$ koyarız.
:::

::: lean def:unth-regulator
:::

::: figure fig:unth-regulator {fig=t2-unth-regulator width=0.72}
$a^3 + a^2 - 2a - 1 = 0$ cismi için, rankı $2$ olan bir birim kafesi, ilk iki koordinatın düzleminde. İki hücre $a, 1 + a$ ve $a, a(1 + a)$ sistemlerine aittir. Biçimleri farklı, alanları aynıdır; bu alan $0.525\ldots$ regülatörüdür.
:::

Regülatör birimlerin ne kadar büyük olduğunu ölçer. Bir gerçek kuadratik cisim için $\log\varepsilon$'dur, örneğin $\mathbb{Q}(\sqrt2)$ için $0.881\ldots$'dir. Alt grupları da ölçer. $\eta_1, \dots, \eta_r$ birimler ve bir sütunu silinmiş olarak logaritmalarının determinantı $D \neq 0$ ise bu birimler ve $\mu_K$, $\mathcal{O}_K^{\times}$'in, indeksi sonlu olan ve şununla verilen bir alt grubunu üretir:
$$ [\mathcal{O}_K^{\times} : \mu_K\langle\eta_1, \dots, \eta_r\rangle] = \frac{\lvert D\rvert}{R_K} . $$ {#eq:unth-index}
@exr:unth-finite-index alıştırması ispatı ister. Demek ki $R_K$ için bir alt sınır, indeks için bir üst sınır verir. Birimlerin temel olduğunu ispatlamanın alışılmış yolu budur.

::: algorithm alg:unth-regulator (Bir birimler sisteminin determinantı)
Girdi: $\mathbb{Z}[x]$'in, bir kökü $a$ olan, monik ve indirgenemez bir $f$ polinomu ve $\mathbb{Q}(a)$'nın, $a$'nın polinomları olarak verilen $r$ birimi. Çıktı: kayan noktalı bir sayı olarak, @prop:unth-regulator önermesindeki determinantın mutlak değeri. Birimler temel olduğunda $R_K$'dir, bağımlı olduklarında ise yuvarlama farkıyla $0$'dır.

```go file=examples/T2/units/units.go region=regulator
// Log returns the logarithmic embedding of the element u(a) of Q(a), where a
// is a root of f. The real embeddings come first.
func Log(f, u []int64) []float64 {
    var v []float64
    re, im := Roots(f)
    for _, x := range re {
        v = append(v, math.Log(cmplx.Abs(eval(u, complex(x, 0)))))
    }
    for _, z := range im {
        v = append(v, 2*math.Log(cmplx.Abs(eval(u, z))))
    }
    return v
}

// Regulator returns the absolute value of the determinant of the logarithms
// of r units, without the last coordinate. Here r is the unit rank.
func Regulator(f []int64, units ...[]int64) float64 {
    r, d := len(units), 1.0
    m := make([][]float64, r)
    for i, u := range units {
        m[i] = Log(f, u)
    }
    for c := range r { // elimination with the largest pivot
        p := c
        for i := c; i < r; i++ {
            if math.Abs(m[i][c]) > math.Abs(m[p][c]) {
                p = i
            }
        }
        m[c], m[p] = m[p], m[c]
        if m[c][c] == 0 {
            return 0
        }
        d *= m[c][c]
        for i := c + 1; i < r; i++ {
            q := m[i][c] / m[c][c]
            for j := c; j < r; j++ {
                m[i][j] -= q * m[c][j]
            }
        }
    }
    return math.Abs(d)
}
```
:::

::: lean alg:unth-regulator
:::

Program son gömmeyi dışarıda bırakır. $f$'nin gerçek olan $a_1, \dots, a_{r_1}$ köklerini, sonra her karmaşık kök çiftinden yalnız birini kullanır.

## İki temel birimi olan bir kübik cisim

::: example ex:unth-real-cubic (Diskriminantı 49 olan cisim)
$a$, $f = x^3 + x^2 - 2x - 1$'in bir kökü ve $K = \mathbb{Q}(a)$ olsun. Kökler $a_1 = 1.246\ldots$, $a_2 = -0.445\ldots$ ve $a_3 = -1.801\ldots$'dir. $f$'nin diskriminantı $49$'dur, dolayısıyla $\mathcal{O}_K = \mathbb{Z}[a]$'dır ya da indeks $7$'dir; ikinci durumda $d_K$, @thm:geon-ramified-prime teoremine aykırı olarak $1$ olurdu. Demek ki $d_K = 49$'dur.

$a$ ve $1 + a$ birimlerinin logaritmaları şunlardır:
$$ \begin{aligned} \operatorname{Log}_K(a) &= (0.220\ldots, -0.809\ldots, 0.588\ldots), \\ \operatorname{Log}_K(1 + a) &= (0.809\ldots, -0.588\ldots, -0.220\ldots) . \end{aligned} $$
Aynı sayılar ortaya çıkar ve bu bir rastlantı değildir. $a^2 - 2$ sayısı da $f$'nin bir köküdür, dolayısıyla $\sigma(a) = a^2 - 2$, $K$'nin bir $\sigma$ otomorfizmasını tanımlar. Kökleri devirli olarak permüte eder: $a_1 \mapsto a_2 \mapsto a_3 \mapsto a_1$. $(1 + a)(a^2 - 2) = a^3 + a^2 - 2a - 2 = -1$'den şunu elde ederiz:
$$ 1 + a = -1/\sigma(a), \qquad \operatorname{Log}_K(1 + a) = -\operatorname{Log}_K(\sigma(a)) . $$
Üçüncü sütunu silinmiş determinant $(0.220\ldots)(-0.588\ldots) + (0.809\ldots)^2 = 0.525\ldots$'dir. $a$ ve $1 + a$ temel birimlerse bu, $R_K$'dir.
:::

Bunlar temel birimlerdir ve simetri bir ispat verir. $\sigma$ otomorfizması $\operatorname{Log}_K$'nin üç koordinatını bir devirle permüte eder. $H$ düzleminde bu, $120^\circ$'lik bir $\rho$ dönmesidir. Demek ki birim kafesinin üç katlı bir simetrisi vardır ve @fig:unth-lattice bunu gösterir.

::: figure fig:unth-lattice {fig=t2-unth-lattice width=0.72}
Diskriminantı $49$ olan kübik cismin birim kafesi, $H$ düzleminde. $120^\circ$'lik bir dönme onu kendisine götürür. En kısa altı vektör $\pm a$, $\pm(1 + a)$, $\pm a(1 + a)^{-1}$ ve bunların terslerine aittir. Boyalı hücrenin alanı, $R_K = 0.525\ldots$ olmak üzere $\sqrt3R_K$'dir.
:::

::: proposition prop:unth-real-cubic ($a$ ve $1 + a$ birimleri temeldir) {lean="none: the proof that the two units are fundamental needs the bound of Artin and explicit numerics, which Mathlib does not have"}
@ex:unth-real-cubic örneğindeki $K$ cisminin her birimi, $k, l \in \mathbb{Z}$ olmak üzere $\pm a^k(1 + a)^l$'dir. Demek ki $R_K = 0.525\ldots$'dir.
:::

::: proof
$v$, $\Lambda_K$'nin sıfırdan farklı en kısa vektörlerinden biri olsun. $v$ ve $\rho v$ vektörleri, $H$'yi, kenarı $\lvert v\rvert$ olan eşkenar üçgenlere bölen bir $\Lambda' \subseteq \Lambda_K$ kafesini üretir. $H$'nin her noktasının, üçgeninin bir köşesine uzaklığı en çok $\lvert v\rvert/\sqrt3 < \lvert v\rvert$'dir. $\Lambda_K$'nin bir vektörü $\Lambda'$'nde olmasaydı onun böyle bir köşeden farkı, $\Lambda_K$'nin $v$'den kısa, sıfırdan farklı bir vektörü olurdu. Demek ki $\Lambda_K = \Lambda'$'dür ve hücresinin alanı $\frac{\sqrt3}2\lvert v\rvert^2$'dir.

Şimdi $w = \operatorname{Log}_K(a)$ olsun. $\operatorname{Log}_K(a)$ ve $\operatorname{Log}_K(1 + a) = -\operatorname{Log}_K(\sigma(a))$ vektörleri, $w$'nin ve onun dönmesinin kafesini üretir; hücresinin alanı $\frac{\sqrt3}2\lvert w\rvert^2$'dir. @prop:geon-index gereğince onun $\Lambda_K$'deki indeksi $m = \lvert w\rvert^2/\lvert v\rvert^2$'dir. Yukarıdaki logaritmalar $\lvert w\rvert^2 = 1.050\ldots$ verir. $m \geq 2$ olduğunu varsayın. O zaman $\lvert v\rvert^2 \leq 0.526$ olmak üzere, bir $\eta$ birimi için $v = \operatorname{Log}_K(\eta)$ olur.

$v \neq 0$ olduğundan $\eta$, $\pm1$ değildir. Demek ki $\eta$ rasyonel değildir ve derecesi $3$'tür. $\mathbb{Z}[\eta]$'nın diskriminantı $d_K$'nin pozitif bir katıdır (@thm:nrmd-index), dolayısıyla en az $49$'dur. Bunun için fazla küçük olduğunu gösteririz. $\eta_1, \eta_2, \eta_3$ eşlenikler ve $l_i = \log\lvert\eta_i\rvert$ olsun. Eşleniklerden ikisinin işareti aynıdır; bunlar $\eta_1$ ve $\eta_2$ olsun. O zaman şu geçerlidir:
$$ \lvert\eta_1 - \eta_2\rvert = 2e^{(l_1+l_2)/2}\Bigl\lvert\sinh\frac{l_1-l_2}2\Bigr\rvert, \qquad \lvert\eta_i - \eta_3\rvert \leq 2e^{(l_i+l_3)/2}\cosh\frac{l_i-l_3}2 \quad (i = 1, 2) . $$
Üç üstel sayının çarpımı $e^{l_1+l_2+l_3} = 1$'dir. Ayrıca $(l_i - l_j)^2 \leq 2(l_i^2 + l_j^2) \leq 2\lvert v\rvert^2$, dolayısıyla $t = \sqrt{0.526/2} = 0.512\ldots$ ile $\frac12\lvert l_i - l_j\rvert \leq t$ olur. Buradan
$$ 49 \leq \prod_{i<j}(\eta_i - \eta_j)^2 \leq 64\sinh^2t\,\cosh^4t = 30.4\ldots , $$
çıkar, bu ise bir çelişkidir. Demek ki $m = 1$'dir ve $\operatorname{Log}_K(a)$, $\operatorname{Log}_K(1 + a)$, $\Lambda_K$'yi üretir. Geri kalanı @cor:unth-fundamental sonucudur, çünkü $\mu_K = \{1, -1\}$'dir.
:::

::: check chk:unth-regulator
1. Temel birimi $2 + \sqrt3$ olan $\mathbb{Q}(\sqrt3)$'ün regülatörünü bulun. $\{\pm(7 + 4\sqrt3)^k\}$ grubunun birimlerdeki indeksi nedir?
2. $\varepsilon_1, \varepsilon_2$ temel birimler olsun. Hangi $k, l$ tam sayıları için $\varepsilon_1^k\varepsilon_2, \varepsilon_1^l\varepsilon_2$ bir temel birimler sistemidir?
3. @ex:unth-real-cubic örneğinde $\operatorname{Log}_K(a)$, $\operatorname{Log}_K(1 + a)$'nın, birinci sütunu silinmiş determinantını hesaplayın.
:::
