---
title: Hesaplama
source: content/G9-differential-topology/04-oriented-intersection/09-oint-computing.md
source_hash: "9041791f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayarın yuvarlanmış sayılarla bulduğu bir tam sayı bir tahmindir. Bu kısmın iki sayısı da tam sayıların ya da kesirlerin işaretlerinden gelir, bu yüzden cevaplar kesindir.

## İşaretli geçitler

İki ayrık $K$ ve $L$ eğrisine yukarıdan bakın. Diyagramlarında geçitler görürüz ve her geçitte bir eğri öbürünün üstünden geçer. *Bir geçidin işareti*, şu vektörün $z$ bileşeninin işaretidir:
$$ (\text{üstteki eğrinin yönü}) \times (\text{alttaki eğrinin yönü}) . $$ {#eq:oint-crossing-sign}
Pozitif bir geçit sağ ellidir: alttaki okun yönünü elde etmek için üstteki oku saat yönünün tersine, $\pi$'den küçük bir açıyla döndürün. @fig:oint-crossings iki işareti de gösteriyor.

::: figure fig:oint-crossings {fig=g9-oint-crossings width=1}
(a) Pozitif bir geçit. (b) Negatif bir geçit. (c) Whitehead halkasının bir diyagramı. $K$ ile $L$ arasında iki pozitif ve iki negatif geçit vardır.
:::

::: proposition prop:oint-crossings (Bir diyagramdan kenetlenme sayısı) {lean="none: Mathlib has no degree of maps between manifolds"}
$K$ ve $L$, $\mathbb{R}^3$ içinde ayrık, kapalı, yönlendirilmiş eğriler olsun. $-\mathbf{e}_3$'ün, @def:oint-linking-number içindeki $\lambda$ dönüşümünün bir regüler değeri olduğunu varsayalım. O zaman $\operatorname{lk}(K, L)$, $K$'nin $L$'nin üstünden geçtiği geçitlerin işaretlerinin toplamıdır. $\mathbf{e}_3$ bir regüler değerse, bu sayı aynı zamanda $L$'nin $K$'nin üstünden geçtiği geçitler üzerinden alınan toplamdır. Dolayısıyla her ikisi de regüler değer olduğunda, bu sayı $K$'nin $L$ ile bütün geçitleri üzerinden alınan toplamın yarısıdır.
:::

::: proof
$\lambda(x, y) = -\mathbf{e}_3$ eşitliği, ancak ve ancak $x$ düşey bir doğru üzerinde $y$'nin yukarısında ise geçerlidir. @eq:oint-gauss hesabında olduğu gibi, noktanın işareti şu sayının işaretidir:
$$ \det(-\mathbf{e}_3, -x', y') = \det(\mathbf{e}_3, x', y') = (x' \times y')_z . $$
Burada $K$ üstteki eğridir, bu yüzden bu, geçidin işaretidir. $\mathbf{e}_3$ üzerindeki bir noktada üstteki eğri $L$'dir ve işaret, $\det(\mathbf{e}_3, -x', y') = \det(\mathbf{e}_3, y', x') = (y' \times x')_z$ sayısının işaretidir. Bu da yine geçidin işaretidir. Derece, her regüler değer için, o değerin ters görüntüleri üzerinden alınan toplamdır.
:::

$K$'nin $K$ ile geçitleri sayılmaz. Düşey bir teğeti olan, bir köşesi bir kenarın üzerine gelen ya da bir noktasında üç eğri bulunan bir diyagramın açık seçik geçitleri yoktur. Bir çokgen için bundan @alg:mint-ray-parity algoritmasındaki gibi kaçınırız: $\mathbf{w} = (\varepsilon, \varepsilon^2, -1)$ yönü bütün küçük $\varepsilon > 0$ için iyidir ve yalnızca işaretler gerekir.

$ab$, $K$'nin bir kenarı ve $cd$, $L$'nin bir kenarı olsun. $x \in ab$ ve $y \in cd$ için $y - x$ farkları bir paralelkenarı doldurur. Bu paralelkenarın köşeleri şunlardır:
$$ \mathbf{p}_0 = c - a , \quad \mathbf{p}_1 = c - b , \quad \mathbf{p}_2 = d - b , \quad \mathbf{p}_3 = d - a , $$ {#eq:oint-parallelogram}
burada köşelerin sırası $ab \times cd$'nin yönlendirmesinin sırasıdır. $\lambda$'nın derecesi, $\mathbf{0}$'dan $\mathbf{w}$ yönünde çıkan ışının rastladığı bu paralelkenarların işaretleriyle alınan sayısıdır.

::: algorithm alg:oint-linking (İki çokgenin kenetlenme sayısı)
Girdi: $\mathbb{R}^3$ içinde, köşeleri tam sayı koordinatlı, ayrık, kapalı $K$ ve $L$ çokgenleri.

1. $K$'nin her $ab$ kenarı ve $L$'nin her $cd$ kenarı için $\mathbf{p}_0, \dots, \mathbf{p}_3$ vektörlerini ve $\det(\mathbf{p}_0, \mathbf{p}_1, \mathbf{p}_2)$ determinantının $\sigma$ işaretini hesaplayın.
2. $\mathbf{w} \cdot (\mathbf{p}_i \times \mathbf{p}_{i+1})$ sayısının işaretini $i = 0, 1, 2, 3$ için, $\mathbf{p}_4 = \mathbf{p}_0$ alarak hesaplayın. $\mathbf{n} = (n_1, n_2, n_3)$ için $\mathbf{w} \cdot \mathbf{n}$ sayısının işareti, $-n_3, n_1, n_2$ listesinde $0$ olmayan ilk sayının işaretidir.
3. Dört işaretin hepsi $\sigma$ ise ve $\sigma \neq 0$ ise, toplama $\sigma$ ekleyin.

Çıktı: toplam, yani $\operatorname{lk}(K, L)$.
:::

*Neden doğrudur.* $\sigma \neq 0$ olsun. O zaman paralelkenar, $\mathbf{0}$'ı içermeyen bir düzlemde bulunur. Bu yüzden hiçbir $\mathbf{p}_i \times \mathbf{p}_{i+1}$ çarpımı $\mathbf{0}$ değildir ve adım 2'deki işaret, bütün küçük $\varepsilon > 0$ için geçerli olan işarettir. Paralelkenar üzerindeki koni, dört $\mathbf{v} \cdot (\mathbf{p}_i \times \mathbf{p}_{i+1})$ sayısının işareti $\sigma$ olan ya da kendisi $0$ olan $\mathbf{v}$ vektörlerinin kümesidir. Dolayısıyla adım 3, ışının rastladığı paralelkenarları bulur ve ışın onlara iç bölgelerinde rastlar. $\sigma = 0$ ise düzlem $\mathbf{0}$'ı içerir ya da $ab$ ve $cd$ kenarları paraleldir. O zaman paralelkenar $\mathbf{0}$'dan geçen bir düzlemde bulunur ve küçük $\varepsilon$ için $\mathbf{w}$ bu düzlemde değildir. Bir çokgenin köşeleri vardır, ama onları küçük komşuluklarda yuvarlayabiliriz. Bu, ne kenetlenme sayısını ne de ışınla kesişmeleri değiştirir. Paralelkenarın yönlendirmesi $\lambda$'nınkiyle uyuşur, çünkü $\det(\mathbf{p}_0, \mathbf{p}_1, \mathbf{p}_2) = \det(\mathbf{p}_0, a - b, d - c)$ determinantı $\det(r, \partial_s r, \partial_t r)$'dir.

```go file=examples/G9/index/linking.go region=linking
// down returns the sign of the product w.(p x q) for the direction
// w = (e, e*e, -1), for all small e > 0.
func down(p, q Vec) int {
    n := p.cross(q)
    switch {
    case n[2] != 0:
        return -sign(n[2])
    case n[0] != 0:
        return sign(n[0])
    }
    return sign(n[1])
}

// crossing returns the sign with which the segment ab passes over the
// segment cd, seen from above, and 0 if it does not pass over it.
func crossing(a, b, c, d Vec) int {
    p := [4]Vec{c.sub(a), c.sub(b), d.sub(b), d.sub(a)}
    s := sign(p[0].cross(p[1]).dot(p[2]))
    for i := range p {
        if down(p[i], p[(i+1)%4]) != s {
            return 0
        }
    }
    return s
}

// Linking returns the linking number of two disjoint closed polygons.
func Linking(k, l Polygon) (int, error) {
    if err := check(k, l); err != nil {
        return 0, err
    }
    sum := 0
    for i, a := range k {
        for j, c := range l {
            sum += crossing(a, k[(i+1)%len(k)], c, l[(j+1)%len(l)])
        }
    }
    return sum, nil
}
```

`check` fonksiyonu, çokgenlerin ayrık olduğunu ve koordinatların en çok $2^{19}$ olduğunu test eder. O zaman farklar en çok $2^{20}$, determinantlar en çok $6 \cdot 2^{60} < 2^{63}$ olur, bu yüzden 64 bitlik tam sayılar yeterlidir. Süre, kenar sayılarının çarpımıyla orantılıdır. Bir simit üzerinde, simidi uzun yoldan bir kez, kısa yoldan $n$ kez dolanan, sağ elli bir vida gibi iki paralel eğri alın. Test, $n = 1, \dots, 10$ için kenetlenme sayısını $n$ olarak bulur; eğrilerden biri yönünü değiştirirse $-n$ bulur.

::: example ex:oint-whitehead (Whitehead halkası)
@fig:oint-crossings (c) içinde $L$'yi izleriz. $L$, şekildeki işaretlerle, $K$'nin altından, $K$'nin üstünden, $K$'nin üstünden ve $K$'nin altından geçer. $K$'nin üstte olduğu iki geçidin işaretleri $+1$ ve $-1$'dir, $L$'nin üstte olduğu iki geçidinkiler de öyledir. Dolayısıyla $\operatorname{lk}(K, L) = 0$. Bu konumdaki bir çokgen için program da $0$ verir. Ama iki eğri çekilerek birbirinden ayrılamaz. Kenetlenme sayısı bunu görmez ve bir ispat, dereceden daha ince bir değişmez gerektirir. Onu burada vermiyoruz.
:::

*İntegral.* @eq:oint-gauss integrali için yamuk kuralı, yuvarlanmış sayılarla yapılan ikinci bir testtir. @ex:oint-hopf-link örneğindeki Hopf halkası için şunları elde ederiz:

| Her eğrideki nokta sayısı | 8 | 16 | 32 | 64 |
| --- | --- | --- | --- | --- |
| Değer | $-1.016089793938$ | $-1.000061891856$ | $-1.000000000938$ | $-1.000000000000$ |

## Bir polinom alanının indisi

$V = (P, Q)$, düzlemde katsayıları tam sayı olan bir alan ve $R$, köşeleri rasyonel olan bir dikdörtgen olsun. $V$'nin $\partial R$ üzerinde sıfırı yoksa, @lem:oint-direction gereğince $V$'nin $\partial R$ boyunca dolanım sayısı, $R$ içindeki sıfırların indislerinin toplamıdır. Bir sıfırın çevresindeki küçük bir $R$ için bu sayı, o sıfırın indisidir.

Dönüşleri saymak için $V(\partial R)$ eğrisinin pozitif $x$ eksenini, yani $P > 0$ ve $Q = 0$ olan yeri nasıl kestiğini izleyin. $Q$ negatiften pozitife değişiyorsa eğri ekseni yukarı doğru keser ve bu $+1$ sayılır. Öbür yöndeki bir değişim $-1$ sayılır. Bu yüzden $\partial R$'yi öyle parçalara böleriz ki her parça üzerinde $P$ ya da $Q$ tek bir işarete sahip olur. O zaman şu eşitlik geçerlidir:
$$ 2 \cdot (\text{dolanım sayısı}) = \sum_{\text{şu koşullu parçalar: } P > 0} \bigl( \operatorname{sign} Q(\text{son}) - \operatorname{sign} Q(\text{baş}) \bigr) . $$ {#eq:oint-half-turns}
$P > 0$ olan ardışık parçalar boyunca toplam teleskopik olarak sadeleşir. Bu parça dizisinin iki ucunda da $Q$, $0$ değildir, çünkü orada sıradaki parça, üzerinde $Q$'nun tek bir işarete sahip olduğu bir parçadır.

*Bir polinom bir doğru parçası üzerinde ne zaman tek bir işarete sahiptir?* Polinomu $t \in [0, 1]$ parametresiyle $\sum_i b_i \binom{n}{i} t^i (1 - t)^{n-i}$ biçiminde yazın. Bütün $b_i$ katsayıları pozitifse polinom pozitiftir. De Casteljau algoritması, parçanın iki yarısı için katsayıları yalnızca toplamalarla ve $2$'ye bölmelerle verir. Tekrar tekrar ikiye böldüğümüzde katsayılar, küçük parçalar üzerindeki değerlere yaklaşır. Dolayısıyla $\partial R$ üzerinde $V \neq \mathbf{0}$ ise arama sona erer.

::: algorithm alg:oint-planar-index (Bir polinom alanının dolanım sayısı)
Girdi: tam sayı katsayılı $P$, $Q$ polinomları ve köşeleri rasyonel olan bir dikdörtgen.

1. Saat yönünün tersine giderek her kenar için, $P$'nin ve $Q$'nun bu kenar üzerindeki $b_i$ katsayılarını kesir olarak hesaplayın.
2. $P$'nin bütün $b_i$ katsayıları pozitifse $\operatorname{sign} Q(1) - \operatorname{sign} Q(0)$ döndürün. Bunların hepsi negatifse ya da $Q$'nun bütün $b_i$ katsayıları aynı işarete sahipse $0$ döndürün.
3. Öbür durumlarda parçayı ikiye bölün, iki yarıya da adım 2'yi uygulayın ve sonuçları toplayın. Çok fazla adımdan sonra, $V$'nin sınır üzerinde ya da sınırın yakınında bir sıfırı olduğunu bildirin.

Çıktı: dört kenar üzerinden alınan toplamın yarısı.
:::

```go file=examples/G9/index/planar.go region=planar
// Winding returns the winding number of the field (p, q) along the boundary
// of the box, counterclockwise. If the field has finitely many zeros in the
// box and none on its boundary, this is the sum of their indices.
func Winding(p, q Poly, b Box) (int, error) {
    corners := [5][2]*big.Rat{{b.X0, b.Y0}, {b.X1, b.Y0}, {b.X1, b.Y1}, {b.X0, b.Y1}, {b.X0, b.Y0}}
    sum := 0
    for i := 0; i < 4; i++ {
        n := max(p.degree(), q.degree())
        s, err := halfTurns(p.side(corners[i], corners[i+1], n), q.side(corners[i], corners[i+1], n), 0)
        if err != nil {
            return 0, err
        }
        sum += s
    }
    return sum / 2, nil
}

// halfTurns adds the changes of the sign of q over the parts of a segment on
// which p is positive. The arguments are Bernstein coefficients.
func halfTurns(p, q []*big.Rat, depth int) (int, error) {
    if s := oneSign(p); s > 0 {
        return q[len(q)-1].Sign() - q[0].Sign(), nil
    } else if s < 0 || oneSign(q) != 0 {
        return 0, nil
    }
    if depth == MaxDepth {
        return 0, ErrZero
    }
    p0, p1 := halves(p)
    q0, q1 := halves(q)
    s0, err := halfTurns(p0, q0, depth+1)
    if err != nil {
        return 0, err
    }
    s1, err := halfTurns(p1, q1, depth+1)
    return s0 + s1, err
}

// oneSign returns 1 or -1 if all coefficients have this sign, and else 0.
func oneSign(c []*big.Rat) int {
    s := c[0].Sign()
    for _, x := range c {
        if x.Sign() != s {
            return 0
        }
    }
    return s
}

// halves is the algorithm of de Casteljau for the parameter 1/2.
func halves(c []*big.Rat) (left, right []*big.Rat) {
    n := len(c)
    row := append([]*big.Rat{}, c...)
    left, right = make([]*big.Rat, n), make([]*big.Rat, n)
    half := big.NewRat(1, 2)
    for k := 0; k < n; k++ {
        left[k], right[n-1-k] = row[0], row[n-1-k]
        for i := 0; i < n-1-k; i++ {
            m := new(big.Rat).Add(row[i], row[i+1])
            row[i] = m.Mul(m, half)
        }
    }
    return left, right
}
```

$z^k$ ve $\bar{z}^k$ için, $k \leq 5$ iken, test @ex:oint-powers örneğindeki indisleri simetrik olmayan bir dikdörtgen üzerinde bulur. Ayrıca $(x^2, y)$ alanının $0$ olan indisini de bulur.

::: example ex:oint-cubic (Dokuz sıfır)
$(x^3 - x, \, y^3 - y)$ alanının dokuz sıfırı vardır: $x, y \in \{-1, 0, 1\}$ olan $(x, y)$ noktaları. Türev köşegendir ve köşegen elemanları $3x^2 - 1$ ile $3y^2 - 1$'dir. Dolayısıyla indis, merkezde ve dört köşede $1$, öbür dört noktada $-1$'dir. Program aynı dokuz sayıyı küçük karelerden bulur ve toplamları $1$'dir. $[-2, 2]^2$ karesinin sınırında alan dışarıyı gösterir ve program orada da dolanım sayısını $1$ bulur.
:::

::: check chk:oint-computing
1. @fig:oint-crossings (a) içindeki iki eğrinin de yönünü değiştirin. Yeni işaret nedir? Yalnızca bir yönü değiştirirseniz ya da geçide aşağıdan bakarsanız ne olur?
2. Bir diyagramda iki kapalı eğri arasındaki geçitlerin sayısı neden çifttir?
3. @alg:oint-planar-index algoritmasının 2. adımında, bir parça üzerinde hem $P$ hem $Q$ pozitiftir. Bu adım hangi katkıyı verir ve bu neden doğrudur?
:::
