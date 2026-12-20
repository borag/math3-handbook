---
title: Nagell-Lutz teoremi
source: content/T4-elliptic-curves/03-torsion/03-tors-nagell-lutz.md
source_hash: "50a2f346"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölme polinomları, verilen bir mertebedeki burulma noktalarını bulur. Hangi mertebelerin deneneceğini söylemezler. $\mathbb{Q}$ üzerinde Nagell ve Lutz teoremi bunu çözer: tamamı tam sayı koordinatlı, sonlu bir aday nokta listesi bırakır.

## Teoremin ifadesi

::: theorem thm:tors-nagell-lutz (Nagell-Lutz teoremi)
$a, b \in \mathbb{Z}$ ve $D = 4a^3 + 27b^2 \neq 0$ olmak üzere $E : y^2 = x^3 + ax + b$ olsun. $P = (x, y) \in E(\mathbb{Q})$ sonlu mertebeli bir nokta olsun. O zaman $x$ ve $y$ tam sayıdır ve ya $y = 0$ ya da $y^2$, $D$'yi böler.
:::

Bu teoreme **Nagell-Lutz teoremi** (Nagell-Lutz theorem) denir. $E$'nin diskriminantı $\Delta = -16D$ olduğundan, $D \neq 0$ koşulu $E$'nin eliptik eğri olduğunu söyler. İspat @sec:tors-proof kısmındadır. İspatın dört adımı şunlardır:

1. Bir rasyonel noktada, en sade biçimde ve aynı $e$ ile, $x = m/e^2$ ve $y = n/e^3$ olur.
2. Her $p$ asalı için $p \mid e$ olan noktalar $O$ ile birlikte, $O$ dışında burulma noktası içermeyen bir $E(p)$ alt grubu oluşturur.
3. Bu yüzden bir burulma noktasında $e = 1$ olur: koordinatları tam sayıdır.
4. $P$ burulma noktası ve $y \neq 0$ ise $2P$ de burulma noktasıdır ve $2P \neq O$ olur. Bu yüzden $x(2P)$ de tam sayıdır ve polinomlar arasındaki bir özdeşlik bu durumda $y^2 \mid D$ olmasını zorunlu kılar.

Adım 4 şu özdeşliğe dayanır:
$$ (3x^2 + 4a)(x^4 - 2ax^2 - 8bx + a^2) - (3x^3 - 5ax - 27b)(x^3 + ax + b) = 4a^3 + 27b^2 , $$ {#eq:tors-identity}
bu özdeşlik $\mathbb{Z}[a, b, x]$ içinde geçerlidir ve açılım yapılarak kontrol edilebilir. İlk çarpımda $x^4 - 2ax^2 - 8bx + a^2$ çarpanı, @eq:tors-double-x gereğince $4y^2x(2P)$'dir. İkinci çarpımda $x^3 + ax + b$ çarpanı $y^2$'dir.

Her varsayım önemlidir. Katsayılar tam sayı olmalıdır. $y^2 = x^3 + 1$ eğrisinin $(2, 3)$ noktasının mertebesi 6'dır ve $x = 4x'$, $y = 8y'$ yerine koyması eğriyi $y'^2 = x'^3 + \tfrac{1}{64}$ eğrisine dönüştürür. Bu eğride aynı nokta $(\tfrac12, \tfrac38)$ olur.

Kısa biçim de önemlidir. Tam sayı katsayılı genel Weierstrass denkleminde bir burulma noktasının paydalarında 2 bulunabilir ve ifadenin değiştirilmesi gerekir [@silverman2009, Kısım VIII.7].

Teoremin karşıtı doğru değildir. Testi geçen bir adayın sonlu mertebeli olması gerekmez; bunu bir sonraki örnek gösterir.

## Teoremi kullanmak

Teorem sonlu bir aday listesi verir: $y = 0$ ve $y^2 \mid D$ olan $y > 0$ tam sayıları ve her biri için $x^3 + ax + b - y^2$ polinomunun tam sayı kökleri $x$. Bir aday, ancak ve ancak katları aday kalıp $O$'ya ulaşıyorsa burulma noktasıdır. Bir $kP \neq O$ katı aday değilse $kP$ burulma noktası değildir, dolayısıyla $P$ de burulma noktası değildir.

::: proposition prop:tors-x3-plus-1 (y^2 = x^3 + 1 eğrisinin burulma alt grubu)
$y^2 = x^3 + 1$ eğrisinde $E(\mathbb{Q})$'nun burulma alt grubu, @prop:glaw-e1-z6 içindeki, $(2, 3)$ tarafından üretilen ve mertebesi 6 olan devirli gruptur.
:::

::: proof
Burada $a = 0$ ve $b = 1$ olduğundan $D = 27$ olur. $y = 0$ olan ya da $y^2 \mid 27$ koşulunu sağlayan $y \geq 0$ tam sayıları 0, 1 ve 3'tür. $x^3 = y^2 - 1$ denkleminin bu üç değer için tam sayı çözümleri $x = -1$, $x = 0$ ve $x = 2$'dir. Dolayısıyla adaylar $(-1, 0)$, $(0, \pm 1)$ ve $(2, \pm 3)$'tür. $O$ ile birlikte bunlar @prop:glaw-e1-z6 içindeki altı noktadır ve hepsi sonlu mertebelidir.
:::

@fig:tors-nagell-lutz bu ispattaki $y = 0, \pm 1, \pm 3$ doğrularını ve üzerlerindeki tam sayı koordinatlı noktaları gösterir.

::: figure fig:tors-nagell-lutz {fig=t4-tors-nagell-lutz width=0.62}
$D = 27$ olan $y^2 = x^3 + 1$ eğrisinde Nagell-Lutz testi. Adayların yükseklikleri $y = 0$ ile $y^2 \mid 27$ koşulunu sağlayan $y = \pm 1, \pm 3$ değerleridir. Bu doğrular üzerindeki tam sayı koordinatlı noktalar, sonlu mertebeli beş afin noktadır.
:::

::: example ex:tors-x3-plus-8 (Sonsuz mertebeli bir aday)
$D = 27 \cdot 64 = 1728 = 2^6 \cdot 3^3$ olan $y^2 = x^3 + 8$ eğrisini alın. $y^2 \mid D$ olan $y > 0$ değerleri 1, 2, 3, 4, 6, 8, 12 ve 24'tür. Her birini deneyince $x^3 + 8 = y^2$ denkleminin tam sayı çözümleri yalnızca $y = 3$ ve $y = 4$ için vardır ve bunlar $x = 1$ ve $x = 2$'dir. $y = 0$ ve $x = -2$ ile birlikte adaylar $(-2, 0)$, $(1, \pm 3)$ ve $(2, \pm 4)$'tür.

$(-2, 0)$ noktasının mertebesi 2'dir. $(1, 3)$ için teğetin eğimi $3/6 = 1/2$ olduğundan $x(2P) = \tfrac14 - 2 = -\tfrac74$ olur ve bu bir tam sayı değildir. $(2, 4)$ için eğim $12/8 = 3/2$'dir ve yine $x(2P) = \tfrac94 - 4 = -\tfrac74$ bulunur. Böylece $(1, \pm 3)$ ve $(2, \pm 4)$ noktalarının dördünün de mertebesi sonsuzdur ve $E(\mathbb{Q})_{\mathrm{tors}} = \{O, (-2, 0)\}$ olur.
:::

Burada $9 \mid 1728$ ve $16 \mid 1728$ olduğu hâlde $(1, 3)$ ve $(2, 4)$ noktalarının mertebesi sonsuzdur. $y^2 \mid D$ koşulu gereklidir ama yeterli değildir.

## Algoritma

::: algorithm alg:tors-nagell-lutz (Nagell-Lutz ile burulma)
Girdi: $D = 4a^3 + 27b^2 \neq 0$ olan $a$, $b$ tam sayıları.
1. $T \gets \{O\}$
2. $y = 0$ olan ya da $y^2 \mid D$ koşulunu sağlayan her $y \geq 0$ tam sayısı için:
3. $x^3 + ax + b - y^2$ polinomunun her tam sayı kökü $x$ için ve her $P \in \{(x, y), (x, -y)\}$ için:
4. $Q \gets P$; $k \gets 1$
5. $Q \neq O$ olduğu ve $Q$'nun koordinatları tam sayı olup $y(Q) = 0$ ya da $y(Q)^2 \mid D$ sağlandığı sürece: $Q \gets Q + P$; $k \gets k + 1$
6. $Q = O$ ise: $P$'yi $k$ mertebesiyle $T$'ye ekleyin
7. $T$'yi döndürün
:::

Adım 5'teki döngü durur. Adaylar sonlu bir küme oluşturur, dolayısıyla $P$'nin her katı bir adaysa bunlardan ikisi eşittir ve $P$ sonlu mertebelidir. @thm:tors-nagell-lutz gereğince bir burulma noktasının her katı bir adaydır, bu yüzden algoritma her burulma noktasını bulur. Adım 3'teki tam sayı kökler $b - y^2$'nin bölenleridir ya da $b = y^2$ olduğunda 0 ve $-a$'nın tam sayı karekökleridir.

```go file=examples/T4/torsion/torsion.go region=nagell-lutz
// NagellLutz returns the affine points of finite order of y^2 = x^3 + ax + b,
// ordered by x and then by y, for a curve with 4a^3 + 27b^2 != 0. The
// candidates are the integer points with y = 0 or y^2 | 4a^3 + 27b^2. A
// candidate P has finite order when its multiples reach O while every
// multiple is again a candidate; a multiple that is not a candidate shows
// that P has infinite order.
func NagellLutz(a, b int64) []Point {
    E := ellcurve.NewQ(0, 0, 0, a, b)
    D := Disc(a, b)
    var out []Point
    for _, y := range candidateY(D) {
        for _, x := range intRoots(a, b-y*y) {
            for _, s := range signs(y) {
                P := E.PointInt(x, s)
                if n := order(E, P, D); n > 0 {
                    out = append(out, Point{x, s, n})
                }
            }
        }
    }
    sort.Slice(out, func(i, j int) bool {
        if out[i].X != out[j].X {
            return out[i].X < out[j].X
        }
        return out[i].Y < out[j].Y
    })
    return out
}

// order follows P, 2P, 3P, ... and returns the first k with kP = O, or 0 as
// soon as a multiple breaks the conditions of the Nagell-Lutz theorem.
func order(E *ellcurve.Curve[*big.Rat], P ellcurve.Point[*big.Rat], D *big.Int) int {
    R := P
    for k := 1; ; k++ {
        if R.Inf {
            return k
        }
        if !candidate(R, D) {
            return 0
        }
        var err error
        if R, err = E.Add(R, P); err != nil {
            return 0
        }
    }
}
```

Testler, $E(\mathbb{Q})_{\mathrm{tors}}$ grubunun mertebesini on bir eğri için kontrol eder. Bunların arasında $y^2 = x^3 + 1$, $x^3 + 8$, $x^3 - x$ ve $x^3 + 4x$ eğrileri vardır ve mertebeleri sırasıyla 6, 2, 4 ve 4'tür. $y^2 = x^3 + 4x$ eğrisinde $(2, 4)$ noktasının mertebesi 4'tür, çünkü $2(2, 4) = (0, 0)$'dır.

::: check chk:tors-nagell-lutz
1. $y^2 = x^3 - 2$ eğrisinde teoremin izin verdiği $y$ değerlerini listeleyin.
2. Teorem neden $a$ ve $b$'nin tam sayı olduğunu varsaymak zorundadır?
3. $y^2 = x^3 + 8$ eğrisinde $(1, 3)$ noktası $y^2 \mid D$ testini geçer. Sonlu mertebeli midir?
:::
