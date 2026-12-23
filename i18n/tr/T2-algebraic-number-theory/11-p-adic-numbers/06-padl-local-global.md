---
title: "Yerel ve global"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/06-padl-local-global.md
source_hash: "e1bd84bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her yerde bir konik

$\mathbb{Q}$ üzerindeki bir denklemin $\mathbb{Q}$'da bir çözümü varsa $\mathbb{R}$'de ve her $\mathbb{Q}_p$'de de vardır, çünkü bu cisimler $\mathbb{Q}$'yu içerir. Tamlamalardaki çözümlere *yerel*, $\mathbb{Q}$'dakilere *global* diyoruz. Yerel soru daha kolaydır, çünkü onu işaretler ve denklikler belirler. Konikler için yerel cevaplar birlikte global cevabı verir.

::: theorem thm:padl-ternary (Konikler) {lean="none: the proof uses the theorem of Legendre on ternary quadratic equations, which Mathlib does not have"}
$a$, $b$, $c$ sıfırdan farklı rasyonel sayılar olsun.
$$ ax^2 + by^2 + cz^2 = 0 $$ {#eq:padl-conic}
denkleminin, $x, y, z$'nin hepsi birden sıfır olmamak üzere, ancak ve ancak $\mathbb{R}$'de ve her $p$ asalı için $\mathbb{Q}_p$'de böyle bir çözümü varsa $\mathbb{Q}$'da bir çözümü vardır.
:::

::: proof
Bir yön yukarıda gösterildi. Şimdi $\mathbb{R}$'de ve her $\mathbb{Q}_p$'de sıfırdan farklı çözümler olduğunu varsayın.

*İndirgeme.* Aşağıdaki adımlar ne yerel ne de global soruyu değiştirir.

- Denklemi ortak bir paydayla çarpın. Demek ki $a, b, c$ tam sayıdır.
- $d^2$, $a$'yı bölüyorsa $a$ yerine $a/d^2$ ve $x$ yerine $dx$ koyun. $b$ ve $c$ için de aynısını yapın. Demek ki $a, b, c$ karesizdir.
- Bir $p$ asalı $a$, $b$ ve $c$'yi bölüyorsa denklemi $p$'ye bölün.
- $p$, $a$ ve $b$'yi bölüyor ama $c$'yi bölmüyorsa $z$ yerine $pz$ koyun ve $p$'ye bölün. Yeni katsayılar $a/p$, $b/p$ ve $pc$'dir. Bunlar karesizdir ve $\lvert abc \rvert$, $p$'de birine iner. Öteki çiftler için de aynısı işler.

Sonlu sayıda adımdan sonra $a$, $b$, $c$ karesiz ve ikişer ikişer aralarında asal tam sayılardır.

*Legendre'ın koşulları.* $\mathbb{R}$'deki çözüm, $a$, $b$, $c$'nin hepsinin işaretinin aynı olmadığını gösterir. $p$, $a$'yı bölen bir asal ve $(x, y, z)$, $\mathbb{Q}_p$'de sıfırdan farklı bir çözüm olsun. Onu $p$'nin bir kuvvetiyle, $\max(\lvert x \rvert_p, \lvert y \rvert_p, \lvert z \rvert_p) = 1$ olacak biçimde çarpıyoruz. O zaman $by^2 + cz^2 \equiv 0 \pmod p$'dir ve $p$, $bc$'yi bölmez.

$p$'nin $z$'yi böldüğünü varsayın. O zaman $y$'yi böler, dolayısıyla $p^2$, $ax^2 = -by^2 - cz^2$'yi böler. $a$ karesiz olduğundan $p$, $x$'i böler ve maksimum $1$ değildir. Demek ki $z$ bir birimdir ve $-bc \equiv (by/z)^2 \pmod p$ olur. Dolayısıyla $-bc$, $\lvert a \rvert$'nın her asal çarpanı modülünde bir karedir. $a$ karesiz olduğundan Çin kalan teoremi, $-bc$'nin $\lvert a \rvert$ modülünde bir kare olduğunu gösterir. Aynı biçimde $-ca$, $\lvert b \rvert$ modülünde ve $-ab$, $\lvert c \rvert$ modülünde bir karedir. @thm:qfld-legendre gereğince tam sayılarda sıfırdan farklı bir çözüm vardır.
:::

İspat, $\mathbb{R}$'deki ve indirgenmiş $abc$ çarpımını bölen $p$ asalları için $\mathbb{Q}_p$'deki çözümleri kullanır. $p = 2$ için koşul boştur, çünkü her tam sayı $2$ modülünde bir karedir. Demek ki test yalnızca $\mathbb{R}$'yi ve $abc$'yi bölen, tek sayı olan asalları gerektirir.

::: algorithm alg:padl-legendre (Bir koniğin hiçbir noktasının olmadığı yerler) {lean="none: the specification of the algorithm is the local criterion for conics, whose proof uses the theorem of Legendre that Mathlib does not have"}
Girdi: sıfırdan farklı, karesiz ve ikişer ikişer aralarında asal $a$, $b$, $c$ tam sayıları. Çıktı: tek sayı olan ve @eq:padl-conic denkleminin $\mathbb{Q}_p$'de yalnızca sıfır çözümünün olduğu $p$ asalları ve, bu $\mathbb{R}$'de geçerliyse, $0$. Denklemin ancak ve ancak liste boşsa sıfırdan farklı bir rasyonel çözümü vardır.

```go file=examples/T2/padic/padic.go region=legendre
// Fails returns the places of Q where a x^2 + b y^2 + c z^2 = 0 has only the
// zero solution. The place 0 is the real field, and the place 2 is left out.
// The coefficients are nonzero, squarefree and pairwise coprime.
func Fails(a, b, c int64) []int64 {
    var bad []int64
    if (a > 0) == (b > 0) && (b > 0) == (c > 0) {
        bad = append(bad, 0)
    }
    for _, t := range [][2]int64{{a, -b * c}, {b, -c * a}, {c, -a * b}} {
        for _, p := range oddPrimes(t[0]) {
            if !isSquare(t[1], p) {
                bad = append(bad, p)
            }
        }
    }
    return bad
}
```
:::

Liste doğrudur. $a$'yı bölen $p$ için ispat, koşulun gerekli olduğunu gösterir. $-bc$, $p$ modülünde bir kareyse @prop:padl-squares gereğince $x = 0$ ve $y^2/z^2 = -c/b$ bir çözüm verir. $abc$'yi bölmeyen, tek sayı olan bir $p$ asalı için her zaman bir çözüm vardır. Gerçekten, $ax^2$ ve $-c - by^2$'nin her biri $p$ modülünde $(p + 1)/2$ değer alır, dolayısıyla ortak bir değerleri vardır. Bu, $p$ modülünde $z = 1$ olan ve $x$'in ya da $y$'nin birim olduğu bir çözüm verir ve @thm:padl-hensel onu yükseltir.

Örneğin $3x^2 + 5y^2 - 7z^2 = 0$'ın listesi $3, 7$'dir. $3$ modülünde $5 \cdot 7 = 35 \equiv 2$'nin, $5$ modülünde $21 \equiv 1$'in, $7$ modülünde $-15 \equiv 6$'nın bir kare olması gerekir. Yalnızca ikincisi geçerlidir. $5x^2 + 7y^2 - 3z^2 = 0$ denkleminin listesi boştur ve $(1, 1, 2)$ çözümü vardır. Bir program, $\lvert a \rvert, \lvert b \rvert, \lvert c \rvert \leq 20$ olan bütün katsayılar için bir aramayla @thm:padl-ternary teoremini doğrular.

## Genel ilke

Bütün yerlerdeki çözümlerin bir global çözüm vermesi gerektiği düşüncesine *yerel-global ilkesi*, ayrıca *Hasse ilkesi* denir. Kuadratik formlar için herhangi bir sayıda değişkende doğrudur.

::: theorem thm:padl-hasse-minkowski (Hasse ve Minkowski, ifade edildi) {lean="none: the theorem of Hasse and Minkowski needs the theory of quadratic forms over the p-adic numbers, which Mathlib does not have"}
$a_{ij} = a_{ji} \in \mathbb{Q}$ ile $Q(x_1, \dots, x_n) = \sum_{i, j} a_{ij}x_ix_j$ olsun. $Q(x_1, \dots, x_n) = 0$ denkleminin ancak ve ancak $\mathbb{R}^n$'de ve her $p$ asalı için $\mathbb{Q}_p^n$'de sıfırdan farklı bir çözümü varsa $\mathbb{Q}^n$'de sıfırdan farklı bir çözümü vardır.
:::

Buna **Hasse-Minkowski teoremi** (Hasse-Minkowski theorem) denir. $\mathbb{Q}$ üzerindeki her kuadratik form uygun koordinatlarda bir $\sum a_iX_i^2$ toplamıdır, dolayısıyla hiçbir $a_i$, $0$ değilse @thm:padl-ternary, $n = 3$ durumudur. Bir $a_i$, $0$ ise her yerde bir çözüm vardır. $n = 2$ için teorem, bir rasyonel sayının, her yerde bir kareyse bir kare olduğunu söyler ve bu, $\lvert x \rvert_p = p^{-v_p(x)}$'ten ve işaretten çıkar. $n \geq 4$ olduğunda ispat için bkz. [@serre1973]. O ispat, aritmetik dizilerdeki asallar üzerine Dirichlet teoremini kullanır.

Başka denklemler için ilke geçersiz olabilir. Önce tek bir değişken alıyoruz.

::: example ex:padl-three-quadratics (Her yerde bir kök ve $\mathbb{Q}$'da hiç kök)
$221 = 13 \cdot 17$ olmak üzere $f(x) = (x^2 - 13)(x^2 - 17)(x^2 - 221)$ olsun. $\mathbb{R}$'de bir kökü vardır. $p$, $2, 13, 17$ dışında bir asal olsun. $p$ modülünde kare olmayan iki sayının çarpımı $p$ modülünde bir karedir, dolayısıyla $13, 17, 221$'den biri $p$ modülünde bir karedir. @prop:padl-squares gereğince o sayı $\mathbb{Q}_p$'de bir karedir. $p = 2$ için $17 \equiv 1 \pmod 8$'dir. $p = 13$ için $17 \equiv 2^2$ ve $p = 17$ için $13 \equiv 8^2$'dir. Demek ki $f(x)$'in her yerde bir kökü vardır. $\mathbb{Q}$'da hiçbir kökü yoktur, çünkü $13$, $17$ ve $221$ kare değildir.
:::

Bu polinom indirgenebilirdir. Bir eğriyle bir örnek Selmer'indir. $3x^3 + 4y^3 + 5z^3 = 0$ denkleminin $\mathbb{R}$'de ve her $\mathbb{Q}_p$'de sıfırdan farklı bir çözümü vardır, ama $\mathbb{Q}$'da hiç yoktur [@selmer1951]. Bunu ispatsız ifade ediyoruz.

::: check chk:padl-local-global
1. $6x^2 + 10y^2 - 15z^2 = 0$ denklemini karesiz ve ikişer ikişer aralarında asal katsayılara indirgeyin.
2. Hangi yerlerde $x^2 + y^2 = 3z^2$'nin yalnızca sıfır çözümü vardır?
:::
