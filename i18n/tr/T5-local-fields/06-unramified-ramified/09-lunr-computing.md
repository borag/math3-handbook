---
title: "Genişlemelerle hesap"
source: content/T5-local-fields/06-unramified-ramified/09-lunr-computing.md
source_hash: "ee2bb6aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:lunr-structure, $\mathbb{Q}_p$'nin sonlu bir $L$ genişlemesinin elemanları için bir veri tipi verir. Dallanmamış adımı, $p$ modülünde indirgenemez olan $f$ dereceli monik bir $A(z)$ polinomuyla saklıyoruz. İkinci adımı $K_f$ üzerinde $e$ dereceli bir $g(x)$ Eisenstein polinomuyla saklıyoruz. O zaman $\mathcal{O}_L$'nin bir elemanı şudur:
$$ x = \sum_{j = 0}^{e - 1} \sum_{i = 0}^{f - 1} c_{ij}z^i\Pi^j , \qquad c_{ij} \in \mathbb{Z}_p . $$ {#eq:lunr-digits}
$c_{ij}$'leri $p^N$ modülünde tutuyoruz. Demek ki $x$'i $\Pi^{eN}$ modülünde biliyoruz.

::: algorithm alg:lunr-arithmetic (İki adımda aritmetik)
Girdi: $p$, $N$, $A(z)$ ve $g(x)$ polinomları ve @eq:lunr-digits içindeki gibi $x, y \in \mathcal{O}_L$ elemanları.

1. *Toplam.* $c_{ij}$ sayılarını $p^N$ modülünde toplayın.
2. *Çarpım.* Katsayıları $\mathbb{Z}[z]/(A)$'da olan, $\Pi$'nin polinomları olarak çarpın. Sonra $d = 2e - 2, \dots, e$ için $\Pi^d$'nin yerine $\Pi^{d - e} \cdot (\Pi^e - g(\Pi))$ koyun.
3. *Değerleme.* $v_L(x) = \min_{i, j} \bigl( e\,v_p(c_{ij}) + j \bigr)$.
4. *Bir birimin tersi.* $q = p^f$ olmak üzere $y_0 = x^{q - 2}$ ile başlayın. $p^N$ modülünde $xy = 1$ oluncaya kadar $y \leftarrow y(2 - xy)$ adımını yineleyin.
:::

Değerleme neden doğrudur? $1, z, \dots, z^{f - 1}$'in sınıfları $\ell$'nin bir tabanıdır. Demek ki $\sum_i c_{ij}z^i$ satırının $p$'ye göre değerlemesi $\min_i v_p(c_{ij})$'dir. $\Pi^j$ ile çarpılan satırların değerlemeleri $e$ modülünde birbirinden farklıdır. Demek ki en küçüğü toplamın değerlemesidir. 4\. adımda $x^{q - 1} \equiv 1 \pmod \Pi$ ve $1 - xy(2 - xy) = (1 - xy)^2$'dir. Demek ki doğru basamakların sayısı her adımda iki katına çıkar. Birim olmayan bir eleman, bir $u$ birimiyle $\Pi^mu$'dur ve $u$'nun tersini alırız.

```go file=examples/T5/extensions/extensions.go region=mul
// Mul multiplies two elements: first as polynomials in Pi, then it replaces
// each power Pi^d with d >= E from the top down by the Eisenstein polynomial.
func (k *Field) Mul(x, y Elem) Elem {
    r := make(Elem, 2*k.E-1)
    for d := range r {
        r[d] = make([]int, k.F)
    }
    add := func(d, sign int, row []int) {
        for i, c := range row {
            r[d][i] = k.mod(r[d][i] + sign*c)
        }
    }
    for i := range x {
        for j := range y {
            add(i+j, 1, k.mulLow(x[i], y[j]))
        }
    }
    for d := 2*k.E - 2; d >= k.E; d-- {
        for j, g := range k.G {
            add(d-k.E+j, -1, k.mulLow(r[d], g))
        }
    }
    return r[:k.E]
}

// Val is the valuation v_L(x), at most E*N.
func (k *Field) Val(x Elem) int {
    v := k.E * k.N
    for j, row := range x {
        if low := k.low(row); low < k.N {
            v = min(v, k.E*low+j)
        }
    }
    return v
}
```

::: example ex:lunr-arithmetic (Üç küçük hesap)
$z^2 + z + 1 = 0$ ve $\Pi^3 = 2$ ile $L = \mathbb{Q}_2(z, \Pi)$ olsun. Demek ki $e = 3$, $f = 2$ ve $q = 4$'tür.

$x = 2z + \Pi^2$ elemanı için $c_{10} = 2$ ve $c_{02} = 1$'dir. Demek ki $v_L(x) = \min(3, 2) = 2$'dir.

$1 + z + \Pi$ elemanı bir birimdir, çünkü $1 + z$'nin $\mathbb{F}_4$'teki sınıfı $0$ değildir. $1 + z + z^2 + \Pi$ elemanı $\Pi$'dir.

$1 + \Pi$'nin tersi için $(1 + \Pi)(1 - \Pi + \Pi^2) = 1 + \Pi^3 = 3$ eşitliğini kullanıyoruz. Demek ki ters $\frac13(1 - \Pi + \Pi^2)$'dir ve $\mathbb{Z}_2$'de $\frac13 = \dots 10101011_2$'dir. Program aynı basamakları bulur.
:::

## Bir cisim listesi

Aynı dereceli iki $g(x)$ ve $h(x)$ Eisenstein polinomu ne zaman izomorf cisimler verir? Ancak ve ancak $h(x)$'in, $g(x)$'in $L$ cisminde bir kökü varsa. Bu köklerin sayısı daha fazlasını söyler: $h = g$ için bu, $L$'nin otomorfizmalarının sayısıdır. Demek ki $\mathcal{O}_L$'deki kökleri saymak için bir yöntem gerekir.

::: algorithm alg:lunr-roots (Tam sayılar halkasındaki kökler)
Girdi: $\mathbb{Z}_p$ üzerinde monik ayrılabilir bir $h(x)$ polinomu ve $L$. Çıktı: $h(x)$'in $\mathcal{O}_L$'deki köklerinin sayısı. $m = 1$ ile ve $\Pi$ modülündeki $q$ tane $t$ sınıfıyla başlayın.

1. $v_L(h(t)) < m$ ise sınıfta kök yoktur.
2. $v_L(h(t)) > 2v_L(h'(t))$ ve $m > v_L(h'(t))$ ise Newton yöntemiyle karar verin. $t$'nin $\Pi^m$ modülündeki sınıfı, $v_L(h(t)) - v_L(h'(t)) \geq m$ ise tek bir kök içerir, aksi hâlde hiç kök içermez.
3. Aksi hâlde sınıfın yerine onun $\Pi^{m + 1}$ modülündeki $q$ alt sınıfını koyun.
:::

1\. adım doğrudur, çünkü sınıftaki her $\xi$ için $h(\xi) \equiv h(t) \pmod{\Pi^m}$'dir. 2\. adımda @prop:lhen-newton, $v_L(\xi - t) > v_L(h'(t))$ olan tek bir $\xi$ kökü verir ve $v_L(\xi - t) = v_L(h(t)) - v_L(h'(t))$'dir. Sınıfın bütün noktaları eşitsizliği sağlar, çünkü $m > v_L(h'(t))$'dir. Algoritma durur, çünkü $h(x)$ ayrılabilirdir: bir kökün yakınında $v_L(h'(t))$ sabittir ve bütün köklerden uzakta $v_L(h(t))$ sınırlıdır.

::: example ex:lunr-roots-trace (Algoritma elle)
$L = \mathbb{Q}_2$ alın, dolayısıyla $\Pi = 2$ ve $q = 2$'dir.

*$h(x) = x^2 - 17$ polinomu.* $2$ modülündeki $t = 0$ sınıfı için $v(h(0)) = 0 < 1$'dir, dolayısıyla bu sınıfta kök yoktur. $t = 1$ için, değerlemeleri $4$ ve $1$ olan $h(1) = -16$ ve $h'(1) = 2$'dir. Burada $4 > 2 \cdot 1$'dir, ama $m = 1$, $1$'den büyük değildir. Demek ki $4$ modülündeki $1$ ve $3$ sınıflarıyla $m = 2$'ye geçiyoruz. $t = 1$ için fark $4 - 1 = 3 \geq 2$'dir, dolayısıyla bu sınıfta tek bir kök vardır. $t = 3$ için $h(3) = -8$ ve $h'(3) = 6$'dır ve fark $3 - 1 = 2 \geq 2$'dir. Demek ki bu sınıfta da tek bir kök vardır ve çıktı $2$'dir.

*$h(x) = x^2 - 5$ polinomu.* $m = 1$ için yine yalnızca $t = 1$ kalır. $m = 2$ için $h(1) = -4$ ve $h(3) = 4$'tür. İki değerleme de $2$'dir ve $2 > 2 \cdot 1$ yanlıştır. Demek ki $8$ modülündeki $1, 5, 3, 7$ sınıflarıyla $m = 3$'e geçiyoruz. $-4, 20, 4, 44$ değerlerinin hepsinin değerlemesi $2 < 3$'tür. Demek ki çıktı $0$'dır ve $5$, $\mathbb{Q}_2$'de bir kare değildir.

$m > v_L(h'(t))$ koşulu olmasaydı birinci polinomun $2$ modülündeki $t = 1$ sınıfı “tek bir kök” cevabını verirdi ve bu yanlıştır.
:::

$\mathbb{Q}_p$'nin $n$ dereceli tam dallanan genişlemelerini listelemek için, katsayıları $p^m$ modülünde olan Eisenstein polinomlarını dolaşıyoruz. Bir polinomu, daha önce elimizde olan bir cisimde kökü yoksa tutuyoruz. $m$'nin yeterince büyük ve listenin tam olduğunu nereden biliriz? Bu soruyu kütle formülü cevaplar. Liste üzerinden toplam $n$ ise hiçbir şey eksik değildir.

```go file=examples/T5/extensions/extensions.go region=list
// Class is a class of isomorphic totally ramified extensions of Q_p.
type Class struct {
    G      []int // an Eisenstein polynomial, lowest degree first, without the 1
    D      int   // the number d(L)
    Aut    int   // the number of automorphisms
    Number int   // how many polynomials of the search give this class
}

// List goes through the Eisenstein polynomials of degree n with coefficients
// modulo p^m and puts each into a class: g belongs to the class of L exactly
// if g has a root in L.
func List(p, n, m, prec int) ([]Class, error) {
    var classes []Class
    var fields []*Field
    for _, g := range eisenstein(p, n, m) {
        d, found := D(p, g), false
        for i := range classes {
            if classes[i].D != d {
                continue
            }
            r, err := fields[i].Roots(g)
            if err != nil {
                return nil, err
            }
            if r > 0 {
                classes[i].Number++
                found = true
                break
            }
        }
        if found {
            continue
        }
        rows := make([][]int, n)
        for j, c := range g {
            rows[j] = []int{c}
        }
        k, err := New(p, prec, []int{0}, rows)
        if err != nil {
            return nil, err
        }
        aut, err := k.Roots(g)
        if err != nil {
            return nil, err
        }
        classes, fields = append(classes, Class{g, d, aut, 1}), append(fields, k)
    }
    return classes, nil
}
```

::: example ex:lunr-cubic-three ($\mathbb{Q}_3$'ün kübik genişlemeleri)
Yalnız bir kübik genişleme dallanmamıştır. Tam dallananlar için $n = 3$ ve $27$ modülündeki katsayıları alıyoruz. $a_0$ için $6$ değer, $a_1$ ve $a_2$'nin her biri için $9$ değer, dolayısıyla $486$ polinom vardır. Program dokuz sınıf bulur.

| polinom | $d(L)$ | otomorfizmalar | alt cisimler | terimlerin toplamı | betimleme |
| --- | --- | --- | --- | --- | --- |
| $x^3 + 3x + 3$ | $3$ | $1$ | $3$ | $1$ | $\mathbb{Q}_3(\sqrt[3]2)$ |
| $x^3 + 6x + 3$ | $3$ | $1$ | $3$ | $1$ | kapanış $\sqrt3$'ü içerir |
| $x^3 + 3x^2 + 3$ | $4$ | $1$ | $3$ | $\frac13$ | kapanış $\sqrt{-1}$'i içerir |
| $x^3 - 3x^2 + 3$ | $4$ | $3$ | $1$ | $\frac19$ | devirli, $\mathbb{Q}_3(\zeta_9)$'un içinde |
| $x^3 - 3x^2 + 12$ | $4$ | $3$ | $1$ | $\frac19$ | devirli |
| $x^3 - 3x^2 + 21$ | $4$ | $3$ | $1$ | $\frac19$ | devirli |
| $x^3 - 3$ | $5$ | $1$ | $3$ | $\frac19$ | $\mathbb{Q}_3(\sqrt[3]3)$ |
| $x^3 - 6$ | $5$ | $1$ | $3$ | $\frac19$ | $\mathbb{Q}_3(\sqrt[3]6)$ |
| $x^3 - 12$ | $5$ | $1$ | $3$ | $\frac19$ | $\mathbb{Q}_3(\sqrt[3]{12})$ |

Terimlerin toplamı $1 + 1 + \frac13 + 3 \cdot \frac19 + 3 \cdot \frac19 = 3$'tür. Demek ki liste tamdır. Dallanmamış cisimle birlikte $\bar{\mathbb{Q}}_3$'ün on sınıfı ve $22$ alt cismi vardır.

Dördüncü ve beşinci sütun $d(L)$'den ve otomorfizmaların sayısından çıkar. Son sütun polinomun diskriminantından gelir. $L$'nin birim dönüşüm dışında otomorfizması yoksa kapanışın grubu $S_3$'tür ve kapanış, diskriminantın karekökünü içerir. Örneğin $x^3 + 3x^2 + 3$'ün diskriminantı $-567 = -7 \cdot 81$'dir ve $-7 \equiv -1 \pmod 3$'tür. Demek ki kapanış, dallanmamış kuadratik genişlemeyi üreten $\sqrt{-1}$'i içerir.

Bir kontrol daha vardır. T6, $3$ dereceli devirli genişlemelerin $\mathbb{Q}_3^\times$'in indeksi $3$ olan alt gruplarına karşılık geldiğini gösterir. $\mathbb{Q}_3^\times/\mathbb{Q}_3^{\times3}$ grubunun $9$ elemanı vardır, dolayısıyla böyle $4$ alt grup vardır. $3$ dallanmış devirli cisim ve bir dallanmamış devirli cisim bulduk.
:::

::: example ex:lunr-quartic-two ($\mathbb{Q}_2$'nin dördüncü dereceden tam dallanan genişlemeleri)
Bunlardan kaç tane vardır? Bir liste olmadan cevaplayabiliriz. Bir $d$ sayısını sabit tutalım ve $d(L) = d$ olan bütün cisimlerin @eq:lunr-share ile verilen paylarını toplayalım. $N_d$, $\bar{\mathbb{Q}}_2$'nin bu alt cisimlerinin sayısı ise bu $d$'ye sahip polinomların payı $\frac{N_d}4 \cdot 2^{-(d - 3)}$'tür. Demek ki $N_d$, bu payın $2^{d - 1}$ katıdır.

$v = v_2$ ile $g(x) = x^4 + a_3x^3 + a_2x^2 + a_1x + a_0$ olsun. @eq:lunr-d-formula gereğince $d$; $4v(a_1)$, $4v(a_2) + 5$, $4v(a_3) + 2$ ve $11$ sayılarının en küçüğüdür.

| $d$ | koşul | pay | $N_d$ alt cisim sayısı |
| --- | --- | --- | --- |
| $4$ | $v(a_1) = 1$ | $\frac12$ | $4$ |
| $6$ | $v(a_1) \geq 2$ ve $v(a_3) = 1$ | $\frac14$ | $8$ |
| $8$ | $v(a_1) = 2$ ve $v(a_3) \geq 2$ | $\frac18$ | $16$ |
| $9$ | $v(a_1) \geq 3$, $v(a_3) \geq 2$ ve $v(a_2) = 1$ | $\frac1{16}$ | $16$ |
| $10$ | $v(a_1) \geq 3$, $v(a_2) \geq 2$ ve $v(a_3) = 2$ | $\frac1{32}$ | $16$ |
| $11$ | $v(a_1) \geq 3$, $v(a_2) \geq 2$ ve $v(a_3) \geq 3$ | $\frac1{32}$ | $32$ |

Demek ki $92$ alt cisim vardır. Cisimleri listeleyen bir program, yalnızca aynı toplamı değil, her $d$ için aynı sayıyı bulmalıdır. $\mathbb{Q}_3$ üzerinde $3$ derecesi için aynı akıl yürütme, önceki örneğin tablosundaki gibi, $d(L) = 3, 4, 5$ olan $6$, $6$ ve $9$ alt cisim verir.
:::

::: check chk:lunr-computing
1. $L$, @ex:lunr-arithmetic örneğindeki gibi olsun. $v_L(4 + 2\Pi + 2z\Pi^2)$'yi ve tabanda $\Pi^2 \cdot \Pi^2$'yi hesaplayın.
2. $x^2 + x + 1$'in $\mathbb{Q}_2(\sqrt[3]2)$'deki ve $\mathbb{Q}_7$'deki köklerini @alg:lunr-roots ile sayın.
3. $\mathbb{Q}_3$'ün kübik genişlemeleri için $9$ modülünde bir arama, toplamı $\frac{25}9$ olan yalnızca yedi sınıf bulur. Eksik sınıflardan tam olarak birinde $d(L) = 5$'tir. Öteki eksik sınıflar için $d(L)$ nedir ve bunlardan kaç tane vardır?
:::
