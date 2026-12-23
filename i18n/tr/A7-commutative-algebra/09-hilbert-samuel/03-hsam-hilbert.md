---
title: "Hilbert teoremi"
source: content/A7-commutative-algebra/09-hilbert-samuel/03-hsam-hilbert.md
source_hash: "67d3fce0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Konideki $2n + 1$ sayısı $n$'ye göre bir polinomdur. Hilbert bunun bir rastlantı olmadığını ispatladı. Parçaları boyutla değil uzunlukla ölçüyoruz; böylece $0$ dereceli parça $A/\mathfrak{m}^2$ gibi bir Artin halkası olabilir ve bir cisim olması gerekmez. Bir $k$ cismi üzerinde uzunluk, $k$ üzerindeki boyuttur (A6, @prop:flen-vector-space).

::: definition def:hsam-hilbert-function (Hilbert fonksiyonu ve Hilbert serisi)
$S$, $S_0$'ı Artin halkası olan bir dereceli Noether halkası ve $M$ sonlu üreteçli bir dereceli $S$-modülü olsun. $M$'nin **Hilbert fonksiyonu** (Hilbert function), $n \ge 0$ için $H_M(n) = \ell_{S_0}(M_n)$'dir. $M$'nin **Hilbert serisi** (Hilbert series), $\operatorname{HS}_M(t) = \sum_{n \ge 0} H_M(n) t^n$ kuvvet serisidir.
:::

::: lean def:hsam-hilbert-function
:::

Uzunluklar sonludur. @prop:hsam-graded-noetherian gereğince her $M_n$, $S_0$ Artin halkası üzerinde sonlu üreteçlidir, dolayısıyla A6, @cor:flen-finitely-generated ve @thm:flen-finite-length gereğince sonlu uzunlukludur.

## Polinomların farkları

$n \ge 0$ tam sayıları üzerindeki bir fonksiyon, yeterince büyük her $n$ için $\mathbb{Q}[n]$'nin bir polinomuyla çakıştığında, ona büyük $n$ için bir polinom denir. O zaman bu polinom biriciktir, çünkü sonsuz sayıda noktada çakışan iki polinom eşittir. Sıfır polinomunun derecesini $-\infty$ olarak alıyoruz.

::: lemma lem:hsam-difference (Bir polinomu toplamak)
$h$, $n \ge 0$ tam sayılarından $\mathbb{Z}$'ye bir fonksiyon olsun ve $h(n + 1) - h(n)$'nin büyük $n$ için derecesi $e$ olan bir polinom olduğunu varsayalım. O zaman $h$ büyük $n$ için bir polinomdur. Derecesi, $e \ge 0$ ise $e + 1$'dir, $e = -\infty$ ise en çok $0$'dır.
:::

::: proof
$\binom{n}{j} = n(n - 1) \cdots (n - j + 1)/j!$ yazın; bu, $n$'ye göre derecesi $j$ olan bir polinomdur. $\binom{n}{0}, \dots, \binom{n}{e}$ polinomlarının dereceleri birbirinden farklı $0, \dots, e$ sayılarıdır. Demek ki fark, büyük $n$ için, $b_j \in \mathbb{Q}$ ve $b_e \ne 0$ olmak üzere $\sum_{j \le e} b_j \binom{n}{j}$'dir. Pascal kuralı gereğince $\binom{n + 1}{j + 1} - \binom{n}{j + 1} = \binom{n}{j}$ olur. Demek ki $h(n) - \sum_j b_j \binom{n}{j + 1}$ büyük $n$ için sabittir; bu, iddiayı verir.
:::

::: lean lem:hsam-difference
:::

## Teorem

::: theorem thm:hsam-hilbert (Hilbert teoremi)
$S$, $S_0$'ı Artin halkası olan ve $S_0$-cebiri olarak $S_1$'in $r$ elemanıyla üretilen bir dereceli halka olsun. $M$ sonlu üreteçli bir dereceli $S$-modülü olsun.

1. $\operatorname{HS}_M(t) = \dfrac{N(t)}{(1 - t)^r}$ olan bir $N \in \mathbb{Z}[t]$ polinomu vardır.
2. $H_M(n) = P_M(n)$ eşitliğini yeterince büyük her $n$ için sağlayan biricik bir $P_M \in \mathbb{Q}[n]$ polinomu vardır ve $P_M \ne 0$ ise $\deg P_M \le r - 1$ olur.
3. $P_M \ne 0$ ise, $g(1) \ne 0$ olmak üzere $\operatorname{HS}_M(t) = g(t)/(1 - t)^c$ yazmak için $1 - t$ çarpanlarını sadeleştirin. O zaman $c \ge 1$, $\deg P_M = c - 1$ olur ve $P_M$'nin baş katsayısı $g(1)/(c - 1)!$'dir.
:::

::: proof
$S$ halkası @prop:hsam-graded-noetherian gereğince Noether halkasıdır, çünkü bir Artin halkası @thm:nart-akizuki gereğince Noether halkasıdır.

*Madde 1.* $r$ üzerinde tümevarım yapıyoruz. $r = 0$ ise $S = S_0$ olur. Sonlu sayıda homojen eleman $M$'yi $S_0$ üzerinde üretir, dolayısıyla büyük $n$ için $M_n = 0$ olur ve seri bir polinomdur.

$r \ge 1$ olsun, $x \in S_1$, $r$ üretecin sonuncusu olsun ve $x$ ile çarpın. $K$, $x \colon M \to M$'nin çekirdeği ve $L = M/xM$ olsun. Her $n \ge 0$ için
$$ 0 \longrightarrow K_n \longrightarrow M_n \xrightarrow{\ x\ } M_{n + 1} \longrightarrow L_{n + 1} \longrightarrow 0 $$ {#eq:hsam-four-term}
dizisi tamdır ve $L_0 = M_0$ olur. $K$ da $L$ de sonlu üreteçli dereceli $S$-modülleridir; $K$ için bunun nedeni $S$'nin Noether halkası olmasıdır. $x$ bunların üzerinde sıfır olarak etki ettiğinden bunlar $S/xS$ üzerinde modüllerdir; bu halkayı $1$. dereceden $r - 1$ eleman, $S_0$'ın bir bölüm halkası üzerinde üretir. $xS$'nin $0$ dereceli parçası olmadığından bu bölüm halkası $S_0$'ın kendisidir. Uzunluğun toplamsallığı gereğince (A6, @thm:flen-length-additive) şu elde edilir:
$$ H_M(n + 1) - H_M(n) = H_L(n + 1) - H_K(n) . $$ {#eq:hsam-difference}
$t^{n + 1}$ ile çarpın, $n \ge 0$ üzerinden toplayın ve $H_M(0) = H_L(0)$'ı ekleyin. Sonuç şudur:
$$ (1 - t)\operatorname{HS}_M(t) = \operatorname{HS}_L(t) - t\operatorname{HS}_K(t) . $$
Tümevarım gereğince sağ taraf, bir polinomun $(1 - t)^{r - 1}$'e bölünmüşüdür ve 1. madde çıkar.

*Madde 2 ve 3.* Çarpanları 3. maddedeki gibi sadeleştirin. $c \le 0$ ya da $g = 0$ ise seri bir polinomdur, dolayısıyla büyük $n$ için $H_M(n) = 0$ ve $P_M = 0$ olur. $c \ge 1$ ve $g(1) \ne 0$ olmak üzere $g = \sum_j g_j t^j$ olsun. @eq:hsam-free-series eşitliğinden şu elde edilir:
$$ H_M(n) = \sum_j g_j \binom{n - j + c - 1}{c - 1} \qquad \text{şu değerler için: } n \ge \deg g . $$ {#eq:hsam-expansion}
Her binom katsayısı, $n$'ye göre derecesi $c - 1$ ve baş katsayısı $1/(c - 1)!$ olan bir polinomdur. Demek ki toplam, $n^{c - 1}$'in katsayısı $\sum_j g_j/(c - 1)! = g(1)/(c - 1)! \ne 0$ olan bir polinomdur. Son olarak $c \le r$ olur.
:::

::: lean thm:hsam-hilbert
:::

$P_M$ polinomuna $M$'nin **Hilbert polinomu** (Hilbert polynomial) denir. $P_M \ne 0$ olduğunda baş katsayısı pozitiftir, çünkü $H_M(n)$ değerleri negatif değildir. Küçük $n$ için $H_M(n)$ ve $P_M(n)$ değerleri farklı olabilir. $i$'ye göre $\binom{i + c - 1}{c - 1}$ polinomu $-c < i < 0$ için sıfırdır. Demek ki @eq:hsam-expansion, bunların her $n > \deg g - c$ için çakıştığını gösterir.

Üreteçlerin derecesi hakkındaki varsayım gereklidir. $S = k[x]$, $x$'in derecesi $2$ olacak biçimde derecelendirilirse Hilbert fonksiyonu $1, 0, 1, 0, \dots$ olur; bu, büyük $n$ için bir polinom değildir.

## Üç örnek

*Bir hiperyüzey.* $f \in k[x_1, \dots, x_r]$, derecesi $s \ge 1$ olan, sıfırdan farklı bir form ve $S = k[x_1, \dots, x_r]/(f)$ olsun. $f$ ile çarpma birebirdir ve dereceleri $s$ artırır. Demek ki $(f)$ içindeki, derecesi $n$ olan formların boyutu, derecesi $n - s$ olan formlarınkiyle aynıdır ve
$$ \operatorname{HS}_S(t) = \frac{1 - t^s}{(1 - t)^r} = \frac{1 + t + \dots + t^{s - 1}}{(1 - t)^{r - 1}} . $$ {#eq:hsam-hypersurface-series}
olur. Koni için $r = 3$ ve $s = 2$'dir ve $(1 + t)/(1 - t)^2$'nin açılımı $\sum_n (2n + 1)t^n$'dir. @fig:hsam-series bu kesri okur.

::: figure fig:hsam-series {fig=a7-hsam-series width=0.75}
Bir rasyonel fonksiyon olarak koninin Hilbert serisi. Kutbun $2$ mertebesi, Hilbert polinomunun $1$ derecesini, payın $t = 1$'deki $2$ değeri ise baş katsayısını verir.
:::

*Burulmuş kübik.* $S = k[x, y, z, w]/I$ olsun; burada $I$, $\begin{pmatrix} x & y & z \\ y & z & w \end{pmatrix}$ matrisinin boyutu $2$ olan üç minörüyle üretilir. Bunlar $y^2 = xz$, $yz = xw$ ve $z^2 = yw$ bağıntılarını verir. Bir bağıntının her kullanımı $y$ ve $z$'ye göre toplam dereceyi düşürür. Demek ki $x^a w^b$, $x^a y w^b$ ve $x^a z w^b$ tek terimlileri $S$'yi gerer. $n$. derecede bunlardan $(n + 1) + n + n = 3n + 1$ tane vardır. $x \mapsto u^3$, $y \mapsto u^2 v$, $z \mapsto uv^2$, $w \mapsto v^3$ dönüşümü bağıntılara uyar ve bunları $u$'nun kuvvetleri çarpı $v^{3b}$, $v^{3b + 1}$ ve $v^{3b + 2}$'ye gönderir. Bunlar $u, v$'nin derecesi $3n$ olan farklı tek terimlileridir. Demek ki bağımsızdırlar ve her $n \ge 0$ için $H_S(n) = 3n + 1$ olur.

*Fazladan bir noktası olan bir doğru.* $S = k[x, y]/(x^2, xy)$ olsun. $0$. derecenin tabanı $1$, $1$. dereceninki $x, y$, her $n \ge 2$ derecesininki ise $y^n$'dir. Demek ki $H_S$, $1, 2, 1, 1, \dots$'dir ve $P_S = 1$, $n = 1$'de $H_S$'den farklıdır. Seri $1 + 2t + t^2/(1 - t) = (1 + t - t^2)/(1 - t)$'dir. @fig:hsam-hilbert-plots üç fonksiyonun grafiğini çizer.

::: figure fig:hsam-hilbert-plots {fig=a7-hsam-hilbert-plots width=0.9}
Koninin, burulmuş kübiğin ve $k[x, y]/(x^2, xy)$'nin Hilbert fonksiyonları noktalar, Hilbert polinomları ise doğrular olarak. Üçüncü grafikte $n = 1$'deki içi boş nokta doğrunun dışındadır.
:::

## Makineyle saymak

Tek terimlilerle üretilen bir $I$ ideali için, $I$'nın dışındaki tek terimliler $k[x_1, \dots, x_r]/I$'nın bir tabanını verir (A4, @prop:noeth-standard-basis), dolayısıyla Hilbert fonksiyonu bir sayımdır.

::: algorithm alg:hsam-monomial (Tek terimli bir idealin Hilbert fonksiyonu)
Girdi: bir $r \ge 1$ değişken sayısı, $I$'yı üreten tek terimlilerin üsleri ve bir $n \ge 0$ derecesi. Çıktı: $k[x_1, \dots, x_r]/I$ için $H(n)$, yani hiçbir üretecin bölmediği, derecesi $n$ olan tek terimlilerin sayısı.

```go file=examples/A7/hilbert/hilbert.go region=monomial
// divides reports whether the monomial a divides the monomial b.
func divides(a, b Monomial) bool {
    for i := range a {
        if a[i] > b[i] {
            return false
        }
    }
    return true
}

// Function counts the monomials of degree n >= 0 in r >= 1 variables that
// no generator divides.
func Function(r int, gens []Monomial, n int) int {
    m, count := make(Monomial, r), 0
    var fill func(i, left int)
    fill = func(i, left int) {
        m[i] = left
        if i == r-1 {
            for _, g := range gens {
                if divides(g, m) {
                    return
                }
            }
            count++
            return
        }
        for a := 0; a <= left; a++ {
            m[i] = a
            fill(i+1, left-a)
        }
    }
    fill(0, n)
    return count
}
```
:::

Bu, her $I$ homojen idealini kapsar. Tek terimliler üzerinde çarpımların uyduğu bir tam sıralamayı sabit tutalım: $m > m'$, her $p$ tek terimlisi için $mp > m'p$ olmasını gerektirir. $J$, $I$'daki sıfırdan farklı formların baş tek terimlileriyle üretilsin. $m$, bir $F \in I$ formunun baş tek terimlisi ise $mp$, $Fp \in I$'nın baş tek terimlisidir. Demek ki $J$ içindeki her tek terimli, $I$ içindeki bir formun baş tek terimlisidir.

$J$'nin dışındaki, derecesi $n$ olan tek terimliler, $I$'ya göre bölüm halkasının $n$ dereceli parçasının bir tabanını verir. Bunlar bağımsızdır, çünkü sıfırdan farklı bir bileşimlerinin baş tek terimlisi $J$'nin dışındadır, dolayısıyla bileşim $I$ içinde değildir. Bunlar gerer. Bunu görmek için derecesi $n$ olan bir form alın ve $m$, onun $J$ içindeki en büyük tek terimlisi olsun. $I$ içinde baş tek terimlisi $m$ olan bir formun bir katını çıkarın. $J$ içindeki en büyük tek terimli küçülür ya da geriye böyle bir tek terimli kalmaz. Derecesi $n$ olan sonlu sayıda tek terimli vardır, dolayısıyla bu işlem sona erer. O hâlde $I$'ya ve $J$'ye göre bölüm halkalarının Hilbert fonksiyonu aynıdır.

Koni ve burulmuş kübik için önce $y$ ve $z$'ye göre toplam dereceyi, sonra sözlük sırasını karşılaştırın. Koninin $y^2 - xz$ üretecinin baş tek terimlisi $y^2$'dir. Burulmuş kübiğin $y^2 = xz$, $yz = xw$ ve $z^2 = yw$ bağıntılarının baş tek terimlileri $y^2$, $yz$ ve $z^2$'dir. $n$. derecede $(y^2)$ ideali, @eq:hsam-cone-basis ile verilen $2n + 1$ tek terimliyi, $(y^2, yz, z^2)$ ise ikinci örneğin $3n + 1$ tek terimlisini bırakır. Bunlar, $I$'ya göre bölüm halkaları için daha önce bulunan boyutlardır. Daha büyük bir $J$ daha az tek terimli bırakırdı, dolayısıyla koni için $J = (y^2)$ ve burulmuş kübik için $J = (y^2, yz, z^2)$ olur. Bölüm 13 bunu bir yönteme dönüştürür.

Seri bir özyinelemeden gelir. $R = k[x_1, \dots, x_r]$, $J$ bir tek terimli ideal ve $m$ derecesi $s$ olan bir tek terimli olsun. O zaman $(J : m)$, $am \in J$ olan $a$'ların idealidir ve $m$ ile çarpma, $R/(J : m)$'den $R/J$'ye ve oradan $R/(J + (m))$'ye bir tam dizi verir. İlk dönüşüm birebirdir ve dereceleri $s$ artırır. Demek ki $(1 - t)^r$ üzerindeki paylar şu eşitliği sağlar:
$$ N_{J + (m)}(t) = N_J(t) - t^s N_{(J : m)}(t) . $$ {#eq:hsam-numerator}
$m_i$ tek terimlileri $J$'yi üretiyorsa $m_i/\gcd(m_i, m)$ tek terimlileri $(J : m)$'yi üretir. Demek ki sağdaki iki idealin her ikisinin de $J + (m)$ için olan listeden bir eksik üreteci vardır ve özyineleme sona erer.

::: algorithm alg:hsam-series (Hilbert serisinin payı)
Girdi: $I$'yı üreten tek terimlilerin üsleri. Çıktı: $N(t)/(1 - t)^r$, $k[x_1, \dots, x_r]/I$'nın Hilbert serisi olmak üzere $N(t)$'nin katsayıları.

```go file=examples/A7/hilbert/hilbert.go region=series
// Numerator returns the coefficients of N(t), where N(t)/(1-t)^r is the
// Hilbert series of the quotient by the ideal of the generators.
func Numerator(gens []Monomial) []int {
    if len(gens) == 0 {
        return []int{1}
    }
    last, rest := gens[len(gens)-1], gens[:len(gens)-1]
    degree := 0
    for _, a := range last {
        degree += a
    }
    colon := make([]Monomial, len(rest)) // the ideal (rest : last)
    for i, g := range rest {
        colon[i] = make(Monomial, len(g))
        for j := range g {
            colon[i][j] = max(g[j]-last[j], 0)
        }
    }
    p, q := Numerator(rest), Numerator(colon)
    out := make([]int, max(len(p), len(q)+degree))
    copy(out, p)
    for i, c := range q {
        out[i+degree] -= c
    }
    return out
}
```
:::

::: check chk:hsam-hilbert
1. Derecesi $3$ olan bir $f \ne 0$ formu için $k[x, y, z]/(f)$'nin Hilbert serisini ve Hilbert polinomunu bulun.
2. @eq:hsam-numerator özyinelemesini $(x^2, xy)$ için elle çalıştırın ve üçüncü örnekle karşılaştırın.
3. $S = k[x, y]/(x^2, y^2)$ olsun. $H_S$'yi, $P_S$'yi ve kutbun $c$ mertebesini bulun.
:::
