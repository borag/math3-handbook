---
title: Kiriş-teğet kuralı
source: content/T4-elliptic-curves/01-plane-cubics/05-cubc-chord-tangent.md
source_hash: "fc2cc75c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tekil olmayan bir kübik üzerinde, iki noktadan geçen her doğrunun üçüncü bir noktası vardır. $\mathbb{Q}$ üzerinde bu nokta rasyonel kalır ve $O$ ile birlikte bir toplama verir. Bölüm 2 bunun bir grup işlemi olduğunu ispatlar.

## Üçüncü nokta

::: lemma lem:cubc-no-line (Tekil olmayan bir kübik doğru içermez)
$C : F = 0$, $K$ üzerinde tekil olmayan bir düzlem kübiği olsun. O zaman $C$ içinde hiçbir doğru yer almaz ve $F$'nin $\overline{K}$ üzerinde derecesi 1 olan bir çarpanı yoktur.
:::

::: proof
$Z = 0$ doğrusunun, $\overline{K}$ üzerinde bir koordinat değişiminden sonra, $C$ içinde yer aldığını varsayalım. Bu değişim $C$ eğrisini tekil olmayan bir eğri olarak bırakır, çünkü gradyan tersinir bir matrisle dönüşür. O zaman $F(X, Y, 0)$, $\mathbb{P}^1(\overline{K})$ sonsuz kümesinde sıfır olur; yani $F(X, Y, 0)$ sıfır polinomudur ve $F = ZG$ yazılır, burada $G$'nin derecesi 2'dir. $Z = 0$ doğrusu $G = 0$ koniğini $\overline{K}$ üzerinde bir $R$ noktasında keser: ya doğru koniğin içinde yer alır ya da @thm:cubc-line-cubic iki nokta verir. $R$ noktasında çarpım kuralı $\nabla F(R) = G(R)\nabla Z + Z(R)\nabla G(R) = 0$ verir, yani $R$, $C$'nin bir tekil noktasıdır.
:::

$P$ ve $Q$, tekil olmayan bir $C$ kübiğinin noktaları olsun. $L$ de bu noktalardan geçen doğru olsun, $P = Q$ ise $P$ noktasındaki teğet olsun. Lemma ve @thm:cubc-line-cubic gereğince $L$, $C$'yi katlılıklarıyla sayılmış üç noktada keser ve $P$ ile $Q$ bunlardan ikisini tüketir.

::: definition def:cubc-chord-tangent (Kiriş-teğet kuralı)
$C$ tekil olmayan bir düzlem kübiği olsun. $L$, $C$ üzerindeki $P$ ve $Q$ noktalarından geçen doğru olsun, $P = Q$ ise $P$ noktasındaki teğet doğru olsun. $L$'nin $C$'yi $\overline{K}$ üzerinde kestiği noktaları, her birini kesişim katlılığı kadar yineleyerek, $P$, $Q$, $R$ diye sıralayın. $P * Q$ noktası üçüncü nokta olan $R$'dir. $C$, $O = [0 : 1 : 0]$ noktasıyla bir Weierstrass kübiğiyse $P + Q = O * (P * Q)$ olur. $P * Q$ ve $P + Q$ noktalarını bu yolla bulmaya **kiriş-teğet kuralı** (chord-and-tangent rule) denir.
:::

Doğru $P$ noktasında teğetse ve $Q \neq P$ ise $P * Q = P$ olur. $P$ bir bükümse $P * P = P$ olur. İşlem simetriktir, yani $P * Q = Q * P$ olur; ayrıca $P * (P * Q) = Q$ olur, çünkü aynı doğru üç noktanın hepsinden geçer.

## Rasyonel noktalar rasyonel kalır

::: theorem thm:cubc-rational-third (Üçüncü nokta rasyoneldir)
$C$, $K$ üzerinde tekil olmayan bir düzlem kübiği olsun. $P$ ve $Q$, koordinatları $K$ içinde olan $C$ noktaları olsun. O zaman $P * Q$ noktasının koordinatları $K$ içindedir. $C$ bir Weierstrass kübiğiyse $P + Q$ noktasının koordinatları da $K$ içindedir.
:::

İspat @exr:cubc-rational-third-proof alıştırmasındadır. Denklemi $K$ üzerinde olan doğruya kısıtlandığında $F$, $K$ üzerinde bilinen iki köke sahip ikili bir kübiktir; bu köklerin çarpanlarına bölünce geriye $K$ üzerinde bir doğrusal çarpan kalır. Böylece $K = \mathbb{Q}$ için kural, $C(\mathbb{Q})$ üzerinde bir işlemdir.

## Weierstrass kübikleri için formüller

$K$, $2 \neq 0$ olan bir cisim olsun. $C : y^2 = x^3 + ax + b$ ve $-4a^3 - 27b^2 \neq 0$ olsun. $P = (x_1, y_1)$ ve $Q = (x_2, y_2)$, $C$'nin afin noktaları olsun.

@ex:cubc-weierstrass-infinity gereğince $O$ ile $(x_0, y_0)$ noktasından geçen doğru, $x = x_0$ düşey doğrusudur. Böylece $O * (x_0, y_0) = (x_0, -y_0)$ olur, bu da $x$ eksenine göre yansımadır. @ex:cubc-o-flex gereğince $O * O = O$ olur. Şimdi afin durumlara bakalım.

1. $x_1 = x_2$ ve $y_1 = -y_2$ ise $P$ ile $Q$ noktalarından geçen doğru düşeydir. $P = Q$ ve $y_1 = 0$ ise teğet düşeydir. O zaman $P * Q = O$ ve $P + Q = O * O = O$ olur.
2. Aksi durumda $\lambda$ doğrunun eğimi olsun: $x_1 \neq x_2$ ise $\lambda = (y_2 - y_1)/(x_2 - x_1)$, $P = Q$ ise $\lambda = (3x_1^2 + a)/(2y_1)$ olsun. O zaman şunlar sağlanır:
$$ x_3 = \lambda^2 - x_1 - x_2 , \qquad y_3 = y_1 + \lambda(x_3 - x_1) , $$
ve $P * Q = (x_3, y_3)$, $P + Q = (x_3, -y_3)$ bulunur.

İkinci durumda $y = \lambda x + \nu$ doğrusu $x^3 + ax + b - (\lambda x + \nu)^2$ ifadesini verir ve bu ifadenin köklerinin toplamı $\lambda^2$'dir. Teğetin eğimi $-f_x/f_y$'dir (@thm:cubc-singular-test).

Böylece $P + O = O * (O * P) = P$ olur. $-P = O * P$ için $P + (-P) = O * O = O$ olur.

$y^2 + a_1xy + a_3y = x^3 + a_2x^2 + a_4x + a_6$ genel denklemi için aynı akıl yürütme $x_3 = \lambda^2 + a_1\lambda - a_2 - x_1 - x_2$, aynı $y_3$ ve $O * (x_0, y_0) = (x_0, -y_0 - a_1x_0 - a_3)$ sonucunu verir.

::: example ex:cubc-e4-multiples (Dördüncü eğri üzerinde katlar)
$y^2 + y = x^3 - x$ üzerinde $P = (0, 0)$ olsun. $P$ noktasında $f_x = f_y = 1$ olduğundan teğet $y = -x$ doğrusudur ve $\lambda = -1$ olur. Böylece $x_3 = 1$, $y_3 = -1$ ve $(x_0, y_0) \mapsto (x_0, -y_0 - 1)$ yansımasıyla $2P = O * (1, -1) = (1, 0)$ bulunur. $P = (0, 0)$ ve $2P = (1, 0)$ noktalarından geçen kiriş $y = 0$ doğrusudur ve eğriyi $x^3 - x = 0$ olan yerlerde keser. Böylece $P * 2P = (-1, 0)$ ve $3P = O * (-1, 0) = (-1, -1)$ olur. @exr:cubc-e4-multiples alıştırması $4P = (2, -3)$ ve $5P = (1/4, -5/8)$ noktalarına kadar devam eder.
:::

$y^2 = x^3 + 17$ üzerinde $(-2, 3)$ ve $(-1, 4)$ noktaları $\lambda = 1$, $x_3 = 1 + 2 + 1 = 4$ ve $y_3 = 3 + 6 = 9$ verir (@fig:cubc-chord-tangent).

::: figure fig:cubc-chord-tangent {fig=t4-cubc-chord-tangent width=0.8}
$y^2 = x^3 + 17$ üzerinde kiriş-teğet kuralı. $P = (-2, 3)$ ve $Q = (-1, 4)$ noktalarından geçen doğru eğriyi $P * Q = (4, 9)$ noktasında yeniden keser. $P * Q$ noktasından geçen düşey doğru $O$ noktasından da geçer ve eğriyi $P + Q = (4, -9)$ noktasında keser.
:::

## Üçüncü noktayı hesaplamak

Paket üçüncü noktayı, eğim kullanmadan, kirişler ve teğetler için tek bir kuralla hesaplar.

::: algorithm alg:cubc-third (Bir doğrunun bir kübikle kesiştiği üçüncü nokta)
1. girdi: $\mathbb{Q}$ üzerinde bir $f(x, y)$ kübiği ve üzerindeki $P$, $Q$ afin noktaları
2. $P \neq Q$ ise $d = Q - P$ olsun; değilse $d = (-f_y(P), f_x(P))$ olsun ve $d = 0$ ise hata vererek durun
3. $g(t) = f(P + td)$ değerini $t = 0, 1, 2, 3$ için hesaplayın
4. bu dört değerin farklarından $g$ içinde $t^3$ ile $t^2$'nin katsayıları olan $c_3$ ve $c_2$ değerlerini bulun
5. $c_3 = c_2 = 0$ ise doğru eğrinin içinde yer aldığından hata vererek durun; yalnızca $c_3 = 0$ ise üçüncü nokta sonsuzdaki $[d_1 : d_2 : 0]$ noktasıdır
6. değilse kiriş için $t_3 = -c_2/c_3 - 1$, teğet için $t_3 = -c_2/c_3$ olsun
7. $P + t_3 d$ noktasını döndürün
:::

$g$'nin üçüncü kökü, $-c_2/c_3$ değerinden bilinen köklerin, yani 0 ve 1'in ya da iki kez 0'ın çıkarılmasıyla bulunur. Değerler kesin `math/big.Rat` değerleridir:

```go file=examples/T4/cubic/cubic.go region=third
// Third returns the third point P * Q in which the line through the affine
// points P and Q, or the tangent at P if P = Q, meets the curve f = 0.
func Third(f Cubic, P, Q Point) (Point, error) {
    if P.IsInf() || Q.IsInf() {
        return Point{}, ErrInfinite
    }
    for _, R := range []Point{P, Q} {
        if v, _, _ := f.at(R.X, R.Y); v.Sign() != 0 {
            return Point{}, ErrOnCurve
        }
    }
    tangent := P.Equal(Q)
    var dx, dy *big.Rat
    if tangent {
        _, fx, fy := f.at(P.X, P.Y)
        if fx.Sign() == 0 && fy.Sign() == 0 {
            return Point{}, ErrSingular
        }
        dx, dy = new(big.Rat).Neg(fy), fx // the tangent f_x(x - a) + f_y(y - b) = 0
    } else {
        dx, dy = new(big.Rat).Sub(Q.X, P.X), new(big.Rat).Sub(Q.Y, P.Y)
    }
    var g [4]*big.Rat // g(0), g(1), g(2), g(3)
    for t := range 4 {
        x := new(big.Rat).Add(P.X, new(big.Rat).Mul(rat(int64(t)), dx))
        y := new(big.Rat).Add(P.Y, new(big.Rat).Mul(rat(int64(t)), dy))
        g[t], _, _ = f.at(x, y)
    }
    // finite differences: 6 c3 = g(3) - 3g(2) + 3g(1) - g(0), 2 c2 + 6 c3 = g(2) - 2g(1) + g(0)
    d3 := new(big.Rat).Sub(g[3], new(big.Rat).Mul(rat(3), g[2]))
    d3.Add(d3, new(big.Rat).Mul(rat(3), g[1])).Sub(d3, g[0])
    d2 := new(big.Rat).Sub(g[2], new(big.Rat).Mul(rat(2), g[1]))
    d2.Add(d2, g[0])
    c3 := new(big.Rat).Quo(d3, rat(6))
    c2 := new(big.Rat).Quo(new(big.Rat).Sub(d2, d3), rat(2))
    if c3.Sign() == 0 {
        if c2.Sign() == 0 {
            return Point{}, ErrLine // g has the roots 0, 1 or 0, 0 and degree < 2
        }
        return Point{dx, dy, rat(0)}, nil // the third point is at infinity
    }
    t3 := new(big.Rat).Neg(new(big.Rat).Quo(c2, c3)) // the sum of the roots
    if !tangent {
        t3.Sub(t3, rat(1))
    }
    x := new(big.Rat).Add(P.X, new(big.Rat).Mul(t3, dx))
    y := new(big.Rat).Add(P.Y, new(big.Rat).Mul(t3, dy))
    return Affine(x, y), nil
}
```

Testler, ilk eğri üzerinde $(3, 5)$ noktasındaki teğetin $(129/100, 383/1000)$ noktasını verdiğini ve resimdeki $(4, 9)$ noktasını kontrol eder. `Add`, `Third` ile $O * R$ işlemini bileştirir. $+$ işlemi, sıfırı $O$ olan değişmeli bir işlemdir. Bu işlem birleşmelidir de; bu, Bölüm 2'nin teoremidir.

::: check chk:cubc-chord-tangent
1. $y^2 = x^3 + 1$ üzerinde $(0, 1) * (2, 3)$ ve $(0, 1) + (2, 3)$ noktalarını bulun.
2. $y^2 = x^3 - x$ üzerinde $(0, 0) + (0, 0)$ ve $(1, 0) + (-1, 0)$ noktalarını bulun.
3. $P$ ile $Q \neq P$ noktalarından geçen doğru eğriye $P$ noktasında teğetse $P * Q = P$ olduğunu gösterin.
:::
