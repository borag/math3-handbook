---
title: "Programla eşit alt şemalar"
source: content/G13-schemes/07-proj/09-prj-computing.md
source_hash: "1d106d3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İlkel koordinatlar

Rasyonel bir noktanın birçok vektörü vardır ve bir program bir tanesini seçmelidir. O zaman iki nokta, ancak ve ancak vektörleri eşitse eşittir.

::: algorithm alg:prj-clear (İlkel tam sayı koordinatları)
*Girdi:* hepsi birden $0$ olmayan $a_0, \dots, a_n$ rasyonel sayıları. *Çıktı:* $(a_0 : \dots : a_n)$'nin, sıfırdan farklı ilk bileşeni pozitif olan ilkel tam sayı vektörü.

1. $d$, paydaların en küçük ortak katı ve $z_i = da_i$ olsun.
2. $g$, $z_i$'lerin en büyük ortak böleni olsun; işareti, sıfırdan farklı ilk $z_i$'nin işaretidir.
3. $(z_0/g, \dots, z_n/g)$'yi çıktı olarak verin.
:::

*Neden doğrudur.* $z_i/g$'ler ortak çarpanı olmayan tam sayılardır ve aynı noktayı verirler. Aynı noktanın iki ilkel vektörü bir $r \in \mathbb{Q}^\times$ çarpanıyla ayrılır. Her $p$ asalı için iki vektörün de $p$ ile aralarında asal olan bir bileşeni vardır, dolayısıyla $v_p(r) = 0$'dır. Bu yüzden $r = \pm 1$'dir ve işaret kuralı geriye yalnız bir vektör bırakır.

```go file=examples/G13/proj/proj.go region=clear
// Clear returns the primitive integer vector of the point (a[0] : ... : a[n]) over Q whose first nonzero entry is
// positive. Not all a[i] are 0.
func Clear(a []*big.Rat) []*big.Int {
    d := big.NewInt(1)
    for _, x := range a {
        g := new(big.Int).GCD(nil, nil, d, x.Denom())
        d.Mul(d, new(big.Int).Quo(x.Denom(), g)) // the least common multiple
    }
    z, g := make([]*big.Int, len(a)), new(big.Int)
    for i, x := range a {
        z[i] = new(big.Int).Mul(x.Num(), new(big.Int).Quo(d, x.Denom()))
        if g.Sign() == 0 {
            g.Set(z[i]) // the first nonzero entry gives the sign
        } else if s := g.Sign(); z[i].Sign() != 0 {
            g.GCD(nil, nil, new(big.Int).Abs(g), new(big.Int).Abs(z[i]))
            g.Mul(g, big.NewInt(int64(s)))
        }
    }
    for i := range z {
        z[i].Quo(z[i], g)
    }
    return z
}
```

$(2/3 : 5/7)$ için program $(14 : 15)$'i, $(-3/5 : 9/10)$ için ise $(2 : -3)$'ü verir.

## Bölüm idealleriyle doygunlaştırma

$k$ bir cisim ve $I$, $k[x_0, \dots, x_n]$'nin, sonlu sayıda formla verilen bir homojen ideali olsun. @thm:prj-saturation gereğince böyle iki ideal, ancak ve ancak doygunlaştırmaları eşitse $\mathbb{P}^n_k$'nin aynı kapalı alt şemasını tanımlar. @eq:prj-saturation-charts gereğince doygunlaştırma bir kesişimdir:
$$ I^{\mathrm{sat}} = \bigcap_{i = 0}^n (I : x_i^\infty) , \qquad (I : x_i^\infty) = \{ F : x_i^NF \in I \text{, şu üslerden biri için: } N \} . $$ {#eq:prj-quotients}
İki adım da, bölüm ideali ve kesişim, yeni bir $t$ değişkeninin yok edilmesidir (@thm:grob-elimination).

::: algorithm alg:prj-saturate (Doygunlaştırma ve eşit alt şemalar)
*Girdi:* $I$'yı üreten formlar. *Çıktı:* sözlük sırası için $I^{\mathrm{sat}}$'ın indirgenmiş Gröbner tabanı.

1. $i = 0, \dots, n$ için $(I, 1 - tx_i)$ idealinden $t$'yi yok edin. Bu, $Q_i = (I : x_i^\infty)$'u verir.
2. $J = Q_0$ olsun. $i = 1, \dots, n$ için $tJ + (1 - t)Q_i$'den $t$'yi yok edin ve $J$ sonuç olsun.
3. $J$'nin indirgenmiş Gröbner tabanını çıktı olarak verin.

$I$ ve $I'$'nün $\mathbb{P}^n_k$'nin aynı kapalı alt şemasını tanımlayıp tanımlamadığını test etmek için iki çıktıyı karşılaştırın.
:::

*Neden doğrudur.* $F \in k[x_0, \dots, x_n]$, $(I, 1 - tx_i)$'de olsun. $F$ için bir ifadede $t = 1/x_i$ koyun ve paydaları yok edin. Bu $x_i^NF \in I$'yı verir. Tersine $x_i^NF \in I$ ise
$$ F = t^N \cdot x_i^NF + (1 - t^Nx_i^N)F , $$ {#eq:prj-quotient-trick}
ve $1 - tx_i$, $1 - t^Nx_i^N$'yi böler. Demek ki 1. adım doğrudur. 2\. adım, @prop:grob-intersection gereğince $J \cap Q_i$ kesişimini hesaplar. Sabit tutulan bir sıralama için bir idealin yalnız bir indirgenmiş Gröbner tabanı vardır (@thm:grob-reduced), dolayısıyla karşılaştırma eşitliği belirler.

Program $\mathbb{Q}$ üzerinde çalışır ve A7'nin Gröbner tabanları paketini kullanır.

```go file=examples/G13/proj/proj.go region=saturate
// Quotient returns the reduced lex Gröbner basis of the ideal of all F such that x_i^N F is in the ideal of the
// polynomials fs in n variables for some N.
func Quotient(n int, fs []groebner.Poly, i int) []groebner.Poly {
    one := groebner.Poly{{C: big.NewRat(1, 1), E: make([]int, n)}}
    x := groebner.Poly{{C: big.NewRat(1, 1), E: make([]int, n)}}
    x[0].E[i] = 1
    gs := []groebner.Poly{append(times(-1, 1, x), times(1, 0, one)...)} // 1 - t x_i
    for _, f := range fs {
        gs = append(gs, times(1, 0, f))
    }
    return eliminate(gs)
}

// Intersect returns the reduced lex Gröbner basis of the intersection of the ideals of fs and gs.
func Intersect(fs, gs []groebner.Poly) []groebner.Poly {
    var hs []groebner.Poly
    for _, f := range fs {
        hs = append(hs, times(1, 1, f)) // t f
    }
    for _, g := range gs {
        hs = append(hs, append(times(-1, 1, g), times(1, 0, g)...)) // (1 - t) g
    }
    return eliminate(hs)
}

// Saturate returns the reduced lex Gröbner basis of the saturation of the ideal of the forms fs in n variables.
func Saturate(n int, fs []groebner.Poly) []groebner.Poly {
    sat := Quotient(n, fs, 0)
    for i := 1; i < n; i++ {
        sat = Intersect(sat, Quotient(n, fs, i))
    }
    return sat
}

// SameSubscheme reports whether the forms fs and gs in n variables define the same closed subscheme of P^(n-1) over Q.
func SameSubscheme(n int, fs, gs []groebner.Poly) bool {
    return slices.EqualFunc(Saturate(n, fs), Saturate(n, gs), equal)
}
```

::: example ex:prj-saturate (Üç ideal)
$k[x, y, z]$'de $I_1 = (x)$, $I_2 = (x^2, xy, xz)$ ve $I_3 = (x^2, xy)$ olsun. Elle: $I_2 = S_+I_1$'dir, dolayısıyla $I_2$'nin doygunlaştırması $(x)$'tir. $I_3$ ideali doygundur. Program aynı cevapları verir. Demek ki $I_1$ ve $I_2$, $x = 0$ doğrusunu tanımlar, $I_3$ ise farklı bir alt şemayı, $(0 : 0 : 1)$ noktasında nilpotent bir fonksiyonu olan doğruyu tanımlar. Bölüm halkalarının boyutları aynı şeyi gösterir:

| derece | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
|---|---|---|---|---|---|---|
| $k[x, y, z]/I_1$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
| $k[x, y, z]/I_2$ | $1$ | $3$ | $3$ | $4$ | $5$ | $6$ |
| $k[x, y, z]/I_3$ | $1$ | $3$ | $4$ | $5$ | $6$ | $7$ |

İlk iki satır, @thm:prj-saturation teoreminin 3. maddesinin söylediği gibi, $2$ derecesinden başlayarak uyuşur. Hilbert polinomları $d + 1$, $d + 1$ ve $d + 2$'dir.
:::

$\mathbb{P}^3$'teki iki kuadrik, denklemlerin istediğinizden fazlasını tanımlayabileceğini gösterir. $(xz - y^2, xw - yz)$ ideali için program $y^2w - yz^2 = y(yw - z^2)$ formunu ekler. Demek ki iki kuadriğin ortak sıfırlarında $y = 0$ ya da $yw = z^2$'dir. İkinci durum burulmuş kübiktir, birincisi ise $x = y = 0$ doğrusunu da verir.

Eşit Hilbert polinomları eşit alt şemalar için yetmez: $(x)$ ve $(y)$ ideallerininki aynıdır. $I \subseteq I'$ ise yeterler. O zaman bölüm halkalarının bütün büyük derecelerdeki boyutları aynıdır, dolayısıyla $I$ ve $I'$ orada uyuşur ve @thm:prj-saturation uygulanır.

::: check chk:prj-computing
1. $(0 : -6/5 : 4)$ için @alg:prj-clear algoritmasını izleyin.
2. $k[x, y]$'deki $I = (x^2, xy)$ için $(I : x^\infty)$ ve $(I : y^\infty)$'u, sonra da doygunlaştırmayı hesaplayın.
3. @alg:prj-saturate, $k[x, y]$'deki $(x^3, y^5)$ için ne verir ve neden?
4. $k[x, y, z]$'nin $I = (x, y)$, $(x^2, y)$ ve $(x)$ ideallerinden hangileri için, $I$'nın yerine $S_+I$ koyarsanız doygunlaştırma değişir?
:::
