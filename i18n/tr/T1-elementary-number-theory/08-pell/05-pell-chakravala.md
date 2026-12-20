---
title: Chakravala yöntemi
source: content/T1-elementary-number-theory/08-pell/05-pell-chakravala.md
source_hash: "99b5642b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

II. Bhaskara, $x^2 - 61y^2 = 1$ denklemini Avrupa'dan beş yüzyıl önce, sürekli kesirler kullanmadan çözdü. Onun **chakravala yöntemi** (chakravala method), yani devirli yöntem, her adımda elindeki üçlüyü iyi seçilmiş küçük bir üçlüyle bileştirir.

## Adım

$\gcd(a, b) = 1$ olmak üzere $a^2 - d b^2 = k$ olsun. Her $m$ tam sayısı için $(m, 1, m^2 - d)$ üçlüsü de kendi denkleminin bir çözümüdür ve bileştirme (@prop:pell-composition) şunu verir:
$$
(am + db)^2 - d(a + bm)^2 = k(m^2 - d) .
$$
$k$, $a + bm$'yi bölüyorsa her şey $k^2$'ye bölünebilir. Bhaskara, $|m^2 - d|$ olabildiğince küçük olacak şekilde böyle bir $m > 0$ seçti [@oconnor2002pe].

::: proposition prop:pell-chakravala (Chakravala adımı)
$\gcd(a, b) = 1$ olmak üzere $a^2 - d b^2 = k \neq 0$ olsun ve $m$ de $k \mid a + bm$ koşulunu sağlayan bir tam sayı olsun. O zaman
$$
a' = \frac{am + db}{|k|}, \qquad b' = \frac{a + bm}{|k|}, \qquad k' = \frac{m^2 - d}{k}
$$
sayıları tam sayıdır ve $a'^2 - d b'^2 = k'$ ile $\gcd(a', b') = 1$ sağlanır.
:::

::: proof
$b$'yi ve $k = a^2 - db^2$'yi bölen bir asal $a$'yı da böler, bu yüzden $\gcd(b, k) = 1$ olur. $a \equiv -bm$ ve $a^2 \equiv d b^2 \pmod k$ olduğundan $b^2 (m^2 - d) \equiv 0 \pmod k$ elde ederiz. Buradan $k \mid m^2 - d$ çıkar ve $k'$ bir tam sayıdır. Sonra $am + db = m(a + bm) - b(m^2 - d)$ ifadesi $k$'ye bölünür, bu yüzden $a'$ bir tam sayıdır. Bileştirmeyle elde edilen özdeşliği $k^2$'ye bölmek $a'^2 - d b'^2 = k'$ verir. Son olarak $a b' - b a' = (a^2 - d b^2)/|k| = \pm 1$ olduğundan $\gcd(a', b') = 1$ olur.
:::

$k \mid a + bm$ koşulu $m$'yi $|k|$ modülünde belirler: $\gcd(b, k) = 1$ olduğundan bu koşul $m \equiv -a b^{-1} \pmod{|k|}$ demektir. Bu sınıf içinde $|m^2 - d|$ değerini en küçük yapan $m$, ya $\sqrt d$'nin altındaki en büyük olandır ya da üstündeki en küçük olandır. Yöntem, $b = 1$ ile $\sqrt d$'ye en yakın $a$ tam sayısından başlar ve $k = 1$ olana kadar adımı yineler.

::: algorithm alg:pell-chakravala (Chakravala yöntemi)
1. girdi: tam kare olmayan bir $d > 0$
2. $a$, $\sqrt d$'ye en yakın tam sayı, $b = 1$ ve $k = a^2 - d$ olsun
3. $k \neq 1$ olduğu sürece:
4. | $m \equiv -a b^{-1} \pmod{|k|}$ koşulunu sağlayan ve $|m^2 - d|$ değerini en küçük yapan $m > 0$ sayısını bulun
5. | $(a, b, k)$ yerine $((am + db)/|k|, (a + bm)/|k|, (m^2 - d)/k)$ koyun
6. $(a, b)$ ikilisini döndürün
:::

## İki örnek

$d = 67$ için $a = 8$ ile başlayın: $64 - 67 = -3$. Aşağıdaki tablo her üçlüyü ve ona götüren $m$ değerini verir.

| adım | $m$ | $a$ | $b$ | $k$ |
| --- | --- | --- | --- | --- |
| 0 | | 8 | 1 | $-3$ |
| 1 | 7 | 41 | 5 | 6 |
| 2 | 5 | 90 | 11 | $-7$ |
| 3 | 9 | 221 | 27 | $-2$ |
| 4 | 9 | 1899 | 232 | $-7$ |
| 5 | 5 | 3577 | 437 | 6 |
| 6 | 7 | 9053 | 1106 | $-3$ |
| 7 | 8 | 48 842 | 5967 | 1 |

Adım 1'de $3 \mid 8 + m$ koşulu $m \equiv 1 \pmod 3$ verir ve $m = 7$, $|m^2 - 67| = 18$ değerini en küçük yapar. Sonra $a' = (56 + 67)/3 = 41$, $b' = (8 + 7)/3 = 5$ ve $k' = -18/(-3) = 6$ olur. Son satır esas çözümü verir: $48\,842^2 - 67 \cdot 5967^2 = 1$.

Bhaskara daha erken durdu. Adım 3'te $k = -2$ olunca Brahmagupta'nın kuralı işi tek hamlede bitirir: $(221, 27)$ ikilisini kendisiyle bileştirmek normu $4$ olan bir çözüm verir, bunu 2'ye bölmek de normu 1 olan bir çözüm verir (@exr:pell-brahmagupta-two). $d = 61$ için yöntem 13 adım sürer ve $k = 3, -4, -5, 5, 4, -3, -1, -3, 4, 5, -5, -4, 3, 1$ değerlerinden geçerek $(1\,766\,319\,049, 226\,153\,980)$ ikilisine ulaşır.

## Sürekli kesirlerle ilişki

$d = 61$ için chakravala yönteminin her $(a, b)$ ikilisi $\sqrt{61}$'in bir yakınsayanıdır: ilk olanlar $8/1$, $39/5$, $164/21$, $453/58$, $1523/195$, $5639/722$, $29\,718/3805$'tir. $7/1$, $125/16$ ve $1070/137$ gibi bazı yakınsayanlar atlanır. Demek ki chakravala yakınsayanlar boyunca daha uzun adımlarla ilerler. @fig:pell-chakravala içindeki resim, $d \leq 200$ için iki adım sayısını karşılaştırır.

::: figure fig:pell-chakravala {fig=t1-pell-chakravala width=0.75}
Tam kare olmayan her $d \leq 200$ için, esas çözüme kadar olan yakınsayan sayısına karşı chakravala adım sayısı. Kesikli köşegenin üstünde hiçbir nokta yoktur, yani chakravala hiçbir zaman daha çok adım atmaz. $d = 61$ için 22'ye karşı 13 adım atar.
:::

Go fonksiyonu `Chakravala`, büyük tam sayılarla @alg:pell-chakravala algoritmasını izler. Testlerin inceleyebilmesi için bütün üçlüleri saklar.

```go file=examples/T1/pell/pell.go region=chakravala
// Chakravala runs Bhaskara's cyclic method for d > 0 not a square. It starts
// from the integer a nearest to the square root of d, with b = 1 and
// k = a^2 - d. Each step picks m > 0 with k | a + bm and |m^2 - d| least,
// and replaces (a, b, k) by ((am + db)/|k|, (a + bm)/|k|, (m^2 - d)/k).
// It stops at k = 1 and returns all the triples.
func Chakravala(d int64) []Step {
    r, _ := contfrac.Sqrt(d)
    a := r
    if (r+1)*(r+1)-d < d-r*r {
        a = r + 1
    }
    steps := []Step{{big.NewInt(a), big.NewInt(1), a*a - d}}
    D := big.NewInt(d)
    for steps[len(steps)-1].K != 1 {
        s := steps[len(steps)-1]
        k := s.K
        ak := abs(k)
        K := big.NewInt(ak)
        // m = -a b^(-1) mod |k|; b and k are coprime
        res := big.NewInt(0)
        if ak > 1 {
            inv := new(big.Int).ModInverse(new(big.Int).Mod(s.B, K), K)
            res.Mul(inv, s.A).Neg(res).Mod(res, K)
        }
        rm := res.Int64()
        m := r - ((r-rm)%ak+ak)%ak // largest m <= r in the class of rm
        if m <= 0 || abs(m*m-d) > abs((m+ak)*(m+ak)-d) {
            m += ak
        }
        M := big.NewInt(m)
        na := new(big.Int).Mul(s.A, M)
        na.Add(na, new(big.Int).Mul(D, s.B)).Quo(na, K)
        nb := new(big.Int).Mul(s.B, M)
        nb.Add(nb, s.A).Quo(nb, K)
        steps = append(steps, Step{na, nb, (m*m - d) / k})
    }
    return steps
}
```

Testler, $d \leq 2000$ olan her $d$ için yöntemin durduğunu, esas çözüme ulaştığını, her üçlünün $a^2 - d b^2 = k$ koşulunu sağladığını ve her $(a, b)$ ikilisinin $\sqrt d$'nin bir yakınsayanı olduğunu kontrol eder. Yöntemin her zaman bittiğini burada ispatlamıyoruz. Bhaskara bunu deneyimden biliyordu ve testler $d \leq 2000$ için bunu doğruluyor.

::: check chk:pell-chakravala
1. $d = 13$ için chakravala yöntemini $a = 4$ ile başlatarak çalıştırın. Kaç adım sürer?
2. $d = 67$ için 2. adımda $m = 5$ seçiminin doğru olduğunu kontrol edin.
3. Adımın anlamlı olması için $k$ ve $b$ neden aralarında asal olmalıdır?
:::
