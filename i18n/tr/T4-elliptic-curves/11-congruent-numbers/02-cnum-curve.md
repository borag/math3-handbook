---
title: "Üçgenler ve noktalar"
source: content/T4-elliptic-curves/11-congruent-numbers/02-cnum-curve.md
source_hash: "a925ba08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5, alanı $n$ olan bir üçgeni $y^2 = x^3 - n^2x$ eğrisinin bir noktasına gönderdi (@sec:tdsc-examples). Bu kısım ters yöndeki dönüşümü verir ve böylece “$n$ kongrüent midir?” sorusunu “bu eğrinin rankı pozitif midir?” sorusuna dönüştürür.

::: definition def:cnum-curve (Kongrüent sayı eğrisi)
$n \geq 1$ bir tam sayı olsun. $n$ sayısının **kongrüent sayı eğrisi** (congruent number curve) şudur:
$$ E_n : y^2 = x^3 - n^2x = (x + n)\,x\,(x - n) . $$
:::

Burada $a = -n^2$ ve $b = 0$ olur. Bu yüzden $4a^3 + 27b^2 = -4n^6 \neq 0$ olur ve $E_n$, $\mathbb{Q}$ üzerinde $j = 1728$ olan bir eliptik eğridir. Bölüm 3'teki gibi (@prop:tors-order-two), mertebesi 2 olan noktaları $T_1 = (0, 0)$, $T_2 = (n, 0)$ ve $T_3 = (-n, 0)$ noktalarıdır. Bir $k \neq 0$ rasyonel sayısı için $(x, y) \mapsto (k^2x, k^3y)$ ölçeklemesi, $E_n$ eğrisinden $y^2 = x^3 - n^2k^4x$ eğrisine izin verilebilir bir değişken dönüşümüdür (@def:glaw-change). Dolayısıyla $k$ tam sayı olduğunda bu, bir $E_n(\mathbb{Q}) \cong E_{nk^2}(\mathbb{Q})$ grup izomorfizmasıdır ve @sec:cnum-problem kısmındaki üçgen ölçeklemesine karşılık gelir.

## Birebir eşleme

$\mathcal{T}_n$, $a^2 + b^2 = c^2$ ve $ab = 2n$ koşullarını sağlayan $(a, b, c) \in \mathbb{Q}^3$ üçlülerinin kümesi olsun. İşaretlere izin verilir. Bu yüzden alanı $n$ olan ve dik kenarları $a \neq b$ olan bir üçgen sekiz üçlü verir: dik kenarları aynı işaretli olan $(\pm a, \pm b, \pm c)$ üçlüleri ve dik kenarların yeri değiştirilmiş hâlleri.

::: theorem thm:cnum-triangles-points (Üçgenler ve noktalar)
$n \geq 1$ bir tam sayı olsun.
$$ (a, b, c) \mapsto (x, y) = \left( \frac{nb}{c - a}, \ \frac{2n^2}{c - a} \right) $$ {#eq:cnum-to-point}
dönüşümü, $\mathcal{T}_n$ kümesinden $y \neq 0$ olan $(x, y) \in E_n(\mathbb{Q})$ noktalarının kümesine birebir örten bir dönüşümdür. Tersi şudur:
$$ (x, y) \mapsto (a, b, c) = \left( \frac{x^2 - n^2}{y}, \ \frac{2nx}{y}, \ \frac{x^2 + n^2}{y} \right) . $$ {#eq:cnum-to-triangle}
Üçlü, ancak ve ancak $y > 0$ ve $x > n$ ise pozitiftir. Ayrıca $2(x, y)$ noktasının $x$-koordinatı $c^2/4$'tür.
:::

::: proof
Dönüşüm tanımlıdır. $ab = 2n \neq 0$ olduğundan $b \neq 0$ olur, bu yüzden $c^2 - a^2 = b^2 \neq 0$ ve $c \neq a$ olur. $x$ ve $y$'yi @eq:cnum-to-point içindeki gibi alın. $b^2 = (c - a)(c + a)$ olduğundan
$$ x^2 - n^2 = n^2 \, \frac{b^2 - (c - a)^2}{(c - a)^2} = n^2 \, \frac{(c + a) - (c - a)}{c - a} = \frac{2an^2}{c - a} . $$
$ab = 2n$ kullanılırsa $x(x^2 - n^2) = 2abn^3/(c - a)^2 = 4n^4/(c - a)^2 = y^2$ bulunur. Nokta $E_n$ üzerindedir ve $y \neq 0$ olur.

Ters dönüşüm tanımlıdır. $y \neq 0$ olan bir $(x, y) \in E_n(\mathbb{Q})$ alın ve $(a, b, c)$'yi @eq:cnum-to-triangle ile tanımlayın. O zaman
$$ a^2 + b^2 = \frac{(x^2 - n^2)^2 + 4n^2x^2}{y^2} = \frac{(x^2 + n^2)^2}{y^2} = c^2 , \qquad ab = \frac{2nx(x^2 - n^2)}{y^2} = 2n . $$

İki dönüşüm birbirinin tersidir. $(x, y)$ ile başlayın. O zaman $c - a = 2n^2/y$ olur, bu yüzden $2n^2/(c - a) = y$ ve $nb/(c - a) = n \cdot (2nx/y) \cdot y/(2n^2) = x$ olur. Şimdi $(a, b, c)$ ve onun $(x, y)$ noktasıyla başlayın. İlk adım $x^2 - n^2 = 2an^2/(c - a) = ay$ vermişti, bu yüzden $(x^2 - n^2)/y = a$ olur. Sonra $2nx/y = 2n \cdot nb/(2n^2) = b$ olur. Son olarak $(x^2 + n^2)/y = a + 2n^2/y = a + (c - a) = c$ olur.

İşaretler. $y > 0$ ise $c > 0$ olur; $b > 0$ ancak ve ancak $x > 0$ ise, $a > 0$ ancak ve ancak $x^2 > n^2$ ise sağlanır. Bu yüzden üçü de ancak ve ancak $x > n$ ise pozitiftir. $a, b, c > 0$ ise $c > a$ olur, bu yüzden $y > 0$ olur.

İkiye katlama. $a = -n^2$ ve $b = 0$ alınarak uygulanan @eq:tors-double-x gereğince $2(x, y)$ noktasının $x$-koordinatı $(x^2 + n^2)^2/(4y^2) = c^2/4$ olur.
:::

Demek ki Bölüm 5'teki $(c^2/4, c(a^2 - b^2)/8)$ noktası, @eq:cnum-to-point noktasının iki katıdır. Yeni dönüşüm onu yarıya böler.

$n = 6$ alın. $(3, 4, 5)$ üçlüsü $(6 \cdot 4/2, \ 72/2) = (12, 36)$ noktasını verir. $(-3, -4, 5)$ üçlüsü $(-24/8, \ 72/8) = (-3, 9)$ noktasını, yani Bölüm 5'in girişindeki $P$ noktasını verir (@fig:tdsc-opening). 3, 4, 5 üçgeninin sekiz üçlüsü sekiz nokta verir:

| Üçlü | Nokta | Üçlü | Nokta |
| --- | --- | --- | --- |
| $(3, 4, 5)$ | $(12, 36)$ | $(3, 4, -5)$ | $(-3, -9)$ |
| $(4, 3, 5)$ | $(18, 72)$ | $(4, 3, -5)$ | $(-2, -8)$ |
| $(-3, -4, 5)$ | $(-3, 9)$ | $(-3, -4, -5)$ | $(12, -36)$ |
| $(-4, -3, 5)$ | $(-2, 8)$ | $(-4, -3, -5)$ | $(18, -72)$ |

@eq:glaw-short-add toplama formülleri $P + T_1 = (12, 36)$, $P + T_2 = (-2, -8)$ ve $P + T_3 = (18, -72)$ verir. Demek ki sekiz nokta $\pm P$ ve $\pm(P + T_i)$ noktalarıdır, yani $\pm P + E_6[2]$ yan kümesidir. @fig:cnum-bijection iki dönüşümü çizer.

::: figure fig:cnum-bijection {fig=t4-cnum-bijection width=0.95}
Solda: dik kenarları $a = 3$, $b = 4$ ve hipotenüsü $c = 5$ olan, alanı 6 olan üçgen. Sağda: $(12, 36)$ noktasıyla birlikte $y^2 = x^3 - 36x$ eğrisi. Üstteki ok @eq:cnum-to-point dönüşümüdür: $x = nb/(c - a)$ ve $y = 2n^2/(c - a)$. Alttaki ok, ters dönüşüm olan @eq:cnum-to-triangle dönüşümüdür.
:::

İlk altı karesiz kongrüent sayı, bir nokta ve onun verdiği üçgenin kenarlarıyla birlikte (mutlak değerler, kısa dik kenar önce):

| $n$ | $E_n$ eğrisinin noktası | Dik kenarlar | Hipotenüs |
| --- | --- | --- | --- |
| 5 | $(-4, 6)$ | $3/2$, $20/3$ | $41/6$ |
| 6 | $(-2, 8)$ | $3$, $4$ | $5$ |
| 7 | $(25, 120)$ | $35/12$, $24/5$ | $337/60$ |
| 13 | $(-36/25, 1938/125)$ | $780/323$, $323/30$ | $106921/9690$ |
| 14 | $(112, 1176)$ | $8/3$, $21/2$ | $65/6$ |
| 15 | $(60, 450)$ | $4$, $15/2$ | $17/2$ |

## Algoritma

::: algorithm alg:cnum-triangle (Üçgenler ve noktalar)
Girdi: bir $n \geq 1$ tam sayısı ve kesin rasyonel sayılarla verilmiş bir $(a, b, c)$ üçlüsü ya da bir $(x, y)$ noktası.
1. Noktaya: $a^2 + b^2 = c^2$, $ab = 2n$ ve $c \neq a$ koşullarını kontrol edin
2. | $(nb/(c - a), \ 2n^2/(c - a))$ döndürün
3. Üçgene: $y \neq 0$ koşulunu kontrol edin
4. | $((x^2 - n^2)/y, \ 2nx/y, \ (x^2 + n^2)/y)$ döndürün
:::

`examples/T4/congruent` paketi her ikisini de `math/big.Rat` ile yapar, bu yüzden yuvarlama olmaz.

```go file=examples/T4/congruent/congruent.go region=triangle
// Point maps a triple with a^2 + b^2 = c^2, ab = 2n and c != a to the point
// (nb/(c - a), 2n^2/(c - a)) of E_n.
func Point(n int64, t Triangle) (x, y *big.Rat, err error) {
    if !t.Valid(n) || t.A.Cmp(t.C) == 0 {
        return nil, nil, ErrNotTriangle
    }
    d := sub(t.C, t.A)
    return quo(mul(rat(n), t.B), d), quo(rat(2*n*n), d), nil
}

// ToTriangle maps a point (x, y) of E_n with y != 0 to the triple
// ((x^2 - n^2)/y, 2nx/y, (x^2 + n^2)/y).
func ToTriangle(n int64, x, y *big.Rat) (Triangle, error) {
    if y.Sign() == 0 {
        return Triangle{}, ErrNotTriangle
    }
    x2, n2 := mul(x, x), rat(n*n)
    return Triangle{quo(sub(x2, n2), y), quo(mul(rat(2*n), x), y), quo(add(x2, n2), y)}, nil
}

```

## Kongrüent sayılar ve rank

::: theorem thm:cnum-congruent-rank (Kongrüent sayılar ve rank)
$n \geq 1$ bir tam sayı olsun. $n$ ancak ve ancak $E_n(\mathbb{Q})$ grubunun [[rank-of-elliptic-curve|rankı]] pozitifse kongrüent bir sayıdır.
:::

::: proof
Rank pozitif olsun ve $P$ sonsuz mertebeli bir nokta olsun. O zaman $P$ ne $O$ ne de mertebesi 2 olan bir noktadır, bu yüzden $y \neq 0$ olmak üzere $P = (x, y)$ biçimindedir. @thm:cnum-triangles-points gereğince bir $(a, b, c) \in \mathcal{T}_n$ üçlüsü verir ve $|a|$, $|b|$, $|c|$ sayıları, alanı $|ab|/2 = n$ olan bir dik üçgenin kenarlarıdır.

Tersine, $n$ kongrüent olsun. $m$ karesiz olmak üzere $n = mk^2$ yazın. O zaman $m$ kongrüenttir ve $E_m(\mathbb{Q}) \cong E_n(\mathbb{Q})$ olur, bu yüzden $n$'nin karesiz olduğunu varsayabiliriz. $(a, b, c)$, alanı $n$ olan bir üçgen olsun. Paydaları yok edip bir en büyük ortak bölene bölersek, $q > 0$ rasyonel ve $(A, B, C)$ ilkel bir Pisagor üçlüsü olmak üzere $(a, b, c) = q(A, B, C)$ elde ederiz. İlkel bir üçlüde $C$ tek sayıdır ve $AB/2$ bir tam sayıdır (@thm:dio-pythagorean). $q = r/s$ sayısını en sade biçimde yazın. O zaman
$$ ns^2 = r^2 \cdot \frac{AB}{2} , $$
olur, bu yüzden $r^2$, $ns^2$ sayısını böler ve $\gcd(r, s) = 1$ olduğundan $r^2$, $n$ sayısını böler. $n$ karesiz olduğundan $r = 1$ ve $c = C/s$ olur.

$P$, $(a, b, c)$ üçlüsünün @thm:cnum-triangles-points ile verilen noktası olsun. O zaman $y(P) \neq 0$ olur, bu yüzden $2P \neq O$ ve $x(2P) = c^2/4 = C^2/(4s^2)$ olur. $C$ tek sayı olduğundan bu bir tam sayı değildir. Nagell-Lutz teoremi (@thm:tors-nagell-lutz) gereğince $y^2 = x^3 - n^2x$ üzerindeki sonlu mertebeli bir noktanın koordinatları tam sayıdır. Demek ki $2P$ sonsuz mertebelidir ve rank pozitiftir.
:::

Demek ki 5, 6 ve 7 pozitif ranklı eğriler verir. Öteki yönde, @prop:tdsc-x3-minus-x ve @prop:tdsc-n2-n3 önermeleri $n = 1$, 2, 3 için rank 0 verir. $n = 6$ için ispat, $x(2P) = 25/4$ olan bir $2P$ verir. Bu sayı bir tam sayı değildir ve bu, Bölüm 5'teki akıl yürütmenin tek satırlık hâlidir. @exr:cnum-congruent-rank-proof, bir sonraki kısmın burulma teoremiyle ikinci bir ispat verir.

::: check chk:cnum-curve
1. $(4, 3, 5)$ üçlüsünün verdiği $E_6$ noktasını bulun ve tabloyla karşılaştırarak kontrol edin.
2. $(-4, 6)$ noktası $E_5$ üzerindedir. Üçlüsünü bulun ve alanının 5 olduğunu kontrol edin.
3. $E_6$ eğrisinin $(-3, 9)$ tam sayı noktasını Nagell-Lutz neden doğrudan burulmanın dışında bırakmaz?
:::
