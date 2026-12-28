---
title: Bir asal modülünde ilkel kökler
source: content/T1-elementary-number-theory/02-primitive-roots/03-ord-primitive-p.md
source_hash: "bd402ced"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuvvetleri bütün tersinir elemanları veren tersinir eleman en yararlı türdür. Bu kısım her asalın böyle bir elemanı olduğunu gösterir ve bir tane bulmak için hızlı bir test ile bir program verir.

::: definition def:ord-primitive-root (İlkel kök)
$n \geq 2$ olsun. $\gcd(g, n) = 1$ olan bir $g$ tam sayısı için $\operatorname{ord}_n(g) = \varphi(n)$ ise $g$'ye $n$ modülünde bir **ilkel kök** (primitive root) denir.
:::

::: lean def:ord-primitive-root
:::

$g$, $n$ modülünde bir ilkel kök ise $1, g, \dots, g^{\varphi(n)-1}$ biçimindeki $\varphi(n)$ kuvvet, @prop:ord-divides gereğince birbirinden farklı tersinir elemanlardır. Yalnızca $\varphi(n)$ tane tersinir eleman olduğu için her tersinir eleman $g$'nin bir kuvvetidir. 11 modülünde 2 bir ilkel köktür, 3 ise değildir.

::: theorem thm:ord-primitive-p (Bir asal modülünde ilkel kökler)
Her $p$ asalının bir ilkel kökü vardır. $p$ modülünde $1, \dots, p - 1$ arasında tam $\varphi(p - 1)$ tane ilkel kök vardır. $g$ bunlardan biriyse diğerleri, $1 \leq k < p - 1$ ve $\gcd(k, p - 1) = 1$ olan $g^k$ kuvvetleridir.
:::

::: proof
@prop:ord-count-of-order-d içinde $d = p - 1$ alın: mertebesi $p - 1$ olan $\varphi(p - 1) \geq 1$ tersinir eleman vardır. Her tersinir eleman, $0 \leq k < p - 1$ olmak üzere bir $g^k$ kuvvetidir ve @prop:ord-order-of-power gereğince mertebesi ancak ve ancak $\gcd(k, p - 1) = 1$ ise $p - 1$'dir.
:::

::: lean thm:ord-primitive-p
:::

11 modülünde $\varphi(10) = 4$ ilkel kök vardır: $2$, $2^3 = 8$, $2^7 \equiv 7$ ve $2^9 \equiv 6$. 13 modülünde de $\varphi(12) = 4$ tane vardır: 2, 6, 7 ve 11. İspat bize bir tanesini nasıl bulacağımızı söylemez. Onları sayar ve bu sayı, ilkel köklerin sık bulunduğunu gösterir. Bütün tersinir elemanlar içindeki payları $\varphi(p - 1)/(p - 1)$'dir; $p - 1$'in asal çarpanları yalnızca 2 ve 3 ise bu pay en az dörtte birdir.

## İlkel kökler için bir test

$g$'nin ilkel kök olduğunu bütün kuvvetlerini hesaplayarak kontrol etmek $p - 2$ çarpma ister. Birkaç kuvvet yeter.

::: proposition prop:ord-test (İlkel kökler için bir test)
$n \geq 2$ ve $\gcd(g, n) = 1$ olsun. O zaman ancak ve ancak $\varphi(n)$'yi bölen her $q$ asalı için
$$
g^{\varphi(n)/q} \not\equiv 1 \pmod n
$$
ise $g$, $n$ modülünde bir ilkel köktür.
:::

::: proof
$d = \operatorname{ord}_n(g)$ olsun; bu, $\varphi(n)$'nin bir bölenidir. $d = \varphi(n)$ ise $d$, $\varphi(n)/q$'yu bölmez, dolayısıyla @prop:ord-divides gereğince $g^{\varphi(n)/q} \not\equiv 1$ olur. $d < \varphi(n)$ ise $\varphi(n)/d > 1$ sayısının bir $q$ asal çarpanı vardır. Bu $q$, $\varphi(n)$'yi böler ve $d$, $\varphi(n)/q$'yu böler, dolayısıyla $g^{\varphi(n)/q} \equiv 1$ olur.
:::

::: example ex:ord-test-41 (41 modülünde en küçük ilkel kök)
Burada $p - 1 = 40 = 2^3 \cdot 5$ olduğundan $40/2 = 20$ ve $40/5 = 8$ üslerini test ederiz. $2^{10} = 1024 = 25 \cdot 41 - 1$ olduğu için $2^{20} \equiv 1$ çıkar ve 2 testi geçemez. $3^4 = 81 \equiv -1$ olduğu için $3^8 \equiv 1$ çıkar ve 3 testi geçemez. $4 = 2^2$ karesi de geçemez, çünkü $4^{20} = 2^{40}$. 5 için $5^4 = 625 \equiv 10$ ve $5^{20} = (5^4)^5 \equiv 10^5 \equiv 1$ olur, yani 5 de geçemez. 6 için $6^2 \equiv -5$, $6^4 \equiv 25$, $6^8 \equiv 625 \equiv 10$ ve $6^{20} = (6^4)^5 \equiv 25^5 \equiv -1$ olur. Demek ki 6, 41 modülünde en küçük ilkel köktür.
:::

Test, $\varphi(n)$'nin asal çarpanlarını gerektirir. Yüzlerce basamaklı bir $p$ asalı için $p - 1$'i çarpanlarına ayırmak zor olabilir. İlkel kök gereken programlar bu yüzden çoğu zaman $p$'yi, bir $q$ asalı için $p - 1 = 2q$ olacak biçimde seçer. O zaman $g$, ancak ve ancak $g^2 \not\equiv 1$ ve $g^q \not\equiv 1$ ise ilkel köktür.

## İki algoritma

Aynı fikir, herhangi bir tersinir elemanın mertebesini hesaplar. $k = \varphi(n)$ ile başlayın. $\varphi(n)$'nin her $q$ asalı için, $q \mid k$ ve $a^{k/q} \equiv 1$ olduğu sürece $k$'yi $q$'ya bölün.

::: algorithm alg:ord-order (phi(n)'nin asal çarpanlarından mertebe)
1. girdi: $n \geq 2$, bir $a$ tersinir elemanı ve $\varphi(n)$'yi bölen $q_1, \dots, q_r$ asalları
2. $k = \varphi(n)$ olsun
3. $i = 1, \dots, r$ için
4. | $q_i \mid k$ ve $a^{k/q_i} \equiv 1 \pmod n$ olduğu sürece
5. | | $k$ yerine $k/q_i$ koyun
6. $\operatorname{ord}_n(a)$'ya eşit olan $k$'yi döndürün
:::

Her adımda $a^k \equiv 1$ olur, dolayısıyla mertebe $k$'yi böler. $q_i$ için döngü bittiğinde $k$ içindeki $q_i$ üssü, mertebedeki üsse eşittir ve sonraki adımlar bunu değiştirmez. Böylece sonuç mertebedir. `modarith` paketindeki Go fonksiyonu `Order` bu algoritmayı izler; $\varphi(n)$ ve onun asal çarpanları deneme bölmesiyle bulunur.

```go file=examples/T1/modarith/order.go region=order
    k := Phi(n) // a^k ≡ 1 by Euler's theorem
    qs, _ := Factor(k)
    for _, q := range qs {
        for k%q == 0 && PowMod(a, k/q, n) == 1 {
            k /= q // a^(k/q) ≡ 1 too, so the order divides k/q
        }
    }
    return k, true
```

$p$ modülünde en küçük ilkel kökü bulmak için @prop:ord-test testiyle $g = 2, 3, \dots$ değerlerini deneyin.

::: algorithm alg:ord-primitive-root (p modülünde en küçük ilkel kök)
1. girdi: tek sayı olan bir $p$ asalı ve $p - 1$'i bölen $q_1, \dots, q_r$ asalları
2. $g = 2, 3, \dots$ için
3. | $i = 1, \dots, r$ için $g^{(p-1)/q_i} \not\equiv 1 \pmod p$ ise $g$'yi döndürün
:::

```go file=examples/T1/modarith/order.go region=primroot
    qs, _ := Factor(p - 1)
    for g := uint64(2); ; g++ {
        ok := true
        for _, q := range qs {
            if PowMod(g, (p-1)/q, p) == 1 {
                ok = false // the order of g divides (p-1)/q
                break
            }
        }
        if ok {
            return g
        }
    }
```

Döngü, @thm:ord-primitive-p gereğince sona erer. 100'den küçük asalların en küçük ilkel kökleri şunlardır:

$$
\begin{array}{c|ccccccccccccc} p & 3 & 5 & 7 & 11 & 13 & 17 & 19 & 23 & 29 & 31 & 37 & 41 & 43 \\ g & 2 & 2 & 3 & 2 & 2 & 3 & 2 & 5 & 2 & 3 & 2 & 6 & 3 \\ \hline p & 47 & 53 & 59 & 61 & 67 & 71 & 73 & 79 & 83 & 89 & 97 & & \\ g & 5 & 2 & 2 & 2 & 2 & 7 & 5 & 3 & 2 & 3 & 5 & & \end{array}
$$

@fig:ord-least-root içindeki resim, 1000'den küçük her asalın en küçük ilkel kökünü gösterir. En küçük ilkel kök genellikle küçüktür ve bu aralıktaki en büyük değer, $p = 409$ için 21'dir. Bunun için bilinen bir formül yoktur ve 2'den farklı her $p$ için $\log p$'nin sabit bir kuvvetinden küçük olduğunun hakem değerlendirmesinden geçmiş bir ispatı Aralık 2026 itibarıyla bilinmemektedir.

::: figure fig:ord-least-root {fig=t1-ord-least-root width=0.95}
$p < 1000$ olan her $p$ asalının en küçük ilkel kökü $g(p)$. Değerlerin çoğu 2, 3, 5 ya da 6'dır. En büyüğü $g(409) = 21$'dir (turuncu).
:::

::: check chk:ord-primitive-p
1. 7 modülünde bütün ilkel kökleri bulun.
2. @prop:ord-test testini kullanarak 2'nin 29 modülünde bir ilkel kök olduğunu gösterin.
3. 3'ün 17 modülünde bir ilkel kök olduğu biliniyor. 17 modülündeki bütün ilkel kökleri listeleyin.
:::
