---
title: Siklotomik polinomlar
source: content/A5-galois-theory/07-cyclotomic/02-cycl-polynomials.md
source_hash: "dca09fc3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\zeta_n$'nin minimal polinomunun bir kökü $\zeta_n$ olmalıdır ve her kökü $\zeta_n$'nin bir eşleniğidir. Doğal tahmin, $x - \zeta$ çarpanlarının bütün ilkel $n$. dereceden birim kökler $\zeta$ üzerinden çarpımıdır. Bu kısım bu çarpımı kurar ve katsayılarının tam sayı olduğunu gösterir.

## Tanım ve çarpım formülü

::: definition def:cycl-cyclotomic-polynomial (Siklotomik polinom)
$n \geq 1$ olsun. $n$. **siklotomik polinom** (cyclotomic polynomial) şudur:
$$ \Phi_n(x) = \prod_{\substack{1 \leq a \leq n \\ \gcd(a, n) = 1}} (x - \zeta_n^a) , $$
yani $\mathbb{C}$ içindeki ilkel $n$. dereceden birim kökler $\zeta$ üzerinden $x - \zeta$ çarpanlarının çarpımı.
:::

::: lean def:cycl-cyclotomic-polynomial
:::

Demek ki $\Phi_n$ monik ve derecesi $\varphi(n)$'dir. $p$ asal ise 1'den farklı her $p$. dereceden birim kök ilkeldir, dolayısıyla
$$ \Phi_p(x) = \frac{x^p - 1}{x - 1} = x^{p-1} + x^{p-2} + \dots + x + 1 . $$
Bu, A4'teki polinomdur (@prop:irrt-cyclotomic-prime). Ayrıca $\Phi_1 = x - 1$, $\Phi_2 = x + 1$ ve $\Phi_4 = (x - i)(x + i) = x^2 + 1$ olur.

::: proposition prop:cycl-product (Çarpım formülü)
Her $n \geq 1$ için
$$ x^n - 1 = \prod_{d \mid n} \Phi_d(x) . $$
:::

::: proof
$\mathbb{C}$ içinde $x^n - 1$, $n$ tane birim kök $a$ üzerinden $x - a$ çarpanlarının çarpımıdır. Her $a$ kökünün bir mertebesi $d$ vardır ve $d \mid n$ olur. O zaman $a$, ilkel bir $d$. dereceden birim köktür. Tersine, $d \mid n$ olan her ilkel $d$. dereceden kök bir $n$. dereceden köktür. $x - a$ çarpanlarını $a$'nın mertebesine göre gruplamak, $\Phi_d$ polinomlarının çarpımını verir.
:::

::: lean prop:cycl-product
:::

Dereceleri karşılaştırmak $\sum_{d \mid n} \varphi(d) = n$ verir. Bu, @prop:cos-phi-sum ile aynı sonuçtur. $n = 12$ için formül şöyle yazılır:
$$ x^{12} - 1 = \Phi_1\Phi_2\Phi_3\Phi_4\Phi_6\Phi_{12} = (x - 1)(x + 1)(x^2 + x + 1)(x^2 + 1)(x^2 - x + 1)(x^4 - x^2 + 1) . $$
@fig:cycl-divisors içindeki resim bu çarpanları 12'nin bölenleri üzerine yerleştirir. $d \mid 12$ için $x^d - 1$ polinomu, $d$'de ve $d$'nin altında bulunan çarpanların çarpımıdır.

::: figure fig:cycl-divisors {fig=a5-cycl-divisors width=0.9}
12'nin bölenleri, bölünebilirliğe göre sıralanmış ve her $d$ böleninde $\Phi_d$ ile gösterilmiş. $d$'de ve $d$'nin altında bulunan çarpanların çarpımı $x^d - 1$ eder. Örneğin $x^6 - 1 = \Phi_1\Phi_2\Phi_3\Phi_6$ olur; bu, 6'nın altındaki gölgeli kümedir.
:::

## Tam sayı katsayılar

$\Phi_n$ tanımı karmaşık sayıları kullanır, ama örneklerin katsayıları tam sayıdır. Çarpım formülü bunun nedenini açıklar.

::: theorem thm:cycl-integer-coeffs (Siklotomik polinomların katsayıları tam sayıdır)
Her $n \geq 1$ için $\Phi_n$, $\mathbb{Z}[x]$ içinde monik bir polinomdur.
:::

::: proof
$n$ üzerinden güçlü tümevarım kullanırız. $n = 1$ için $\Phi_1 = x - 1$ olur. $n > 1$ olsun ve her $d < n$ için $\Phi_d \in \mathbb{Z}[x]$ olduğunu varsayalım. @prop:cycl-product gereğince $x^n - 1 = \Phi_n g$ olur ve burada
$$ g = \prod_{d \mid n, \ d < n} \Phi_d . $$
Tümevarım gereğince $g$ monik ve katsayıları tam sayıdır. Monik bir polinoma bölmek katsayıların bölünmesini gerektirmez. Bu yüzden $x^n - 1 = qg + r$ ve $\deg r < \deg g$ olacak biçimde $q, r \in \mathbb{Z}[x]$ vardır. $\mathbb{C}[x]$ içinde bölüm ve kalan tektir ve $x^n - 1 = \Phi_n g + 0$ olur. Demek ki $\Phi_n = q$ ve bu, $\mathbb{Z}[x]$ içindedir.
:::

::: lean thm:cycl-integer-coeffs
:::

İspat bir algoritmadır. $x^n - 1$ ile başlayın ve $n$'nin her has böleni $d$ için, küçükten büyüğe doğru, $\Phi_d$'ye bölün. Her bölme tamdır ve $\mathbb{Z}[x]$ içinde kalır.

::: algorithm alg:cycl-phi (Bölme ile siklotomik polinomlar)
1. $f \gets x^n - 1$
2. $d < n$ olan, $n$'nin her böleni $d$ için:
3. | $\Phi_d$'yi bu algoritmayla hesaplayın ve $f$ yerine $f/\Phi_d$ bölümünü yazın
4. $f$'yi döndürün; bu, $\Phi_n$'dir
:::

```go file=examples/A5/cyclotomic/cyclotomic.go region=phi
var memo = map[int]zpoly.Poly{}

// Phi returns the cyclotomic polynomial Phi_n over Z. Since x^n - 1 is the
// product of Phi_d over the divisors d of n, Phi_n is x^n - 1 divided by
// Phi_d for each proper divisor d. Each Phi_d is monic, so each division
// is exact over Z and leaves integer coefficients.
func Phi(n int) zpoly.Poly {
    if f, ok := memo[n]; ok {
        return f
    }
    f := zpoly.Monomial(1, n).Sub(zpoly.New(1)) // x^n - 1
    for d := 1; d < n; d++ {
        if n%d == 0 {
            q, r, err := zpoly.DivModMonic(f, Phi(d))
            if err != nil || !r.IsZero() {
                panic("cyclotomic: inexact division")
            }
            f = q
        }
    }
    memo[n] = f
    return f
}
```

Fonksiyon her $\Phi_d$'yi bir tabloda tutar, böylece $\Phi_d$ bir kez hesaplanır. Katsayılar, A4'teki `zpoly` paketinden gelen büyük tam sayılardır. `TestTable` testi aşağıdaki tabloyu, `TestProduct` testi ise $n \leq 60$ için $\varphi(n)$ derecesini ve çarpım formülünü kontrol eder.

| $n$ | $\Phi_n(x)$ | $n$ | $\Phi_n(x)$ |
| --- | --- | --- | --- |
| 1 | $x - 1$ | 7 | $x^6 + x^5 + x^4 + x^3 + x^2 + x + 1$ |
| 2 | $x + 1$ | 8 | $x^4 + 1$ |
| 3 | $x^2 + x + 1$ | 9 | $x^6 + x^3 + 1$ |
| 4 | $x^2 + 1$ | 10 | $x^4 - x^3 + x^2 - x + 1$ |
| 5 | $x^4 + x^3 + x^2 + x + 1$ | 11 | $x^{10} + x^9 + \dots + x + 1$ |
| 6 | $x^2 - x + 1$ | 12 | $x^4 - x^2 + 1$ |

Tablodaki iki örüntü genel olarak doğrudur. Bir asal kuvvet için $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$ olur; $\Phi_8 = \Phi_2(x^4)$ ve $\Phi_9 = \Phi_3(x^3)$ bunun örnekleridir. $m > 1$ tek sayı ise $\Phi_{2m}(x) = \Phi_m(-x)$ olur; $\Phi_6$ ve $\Phi_{10}$ bunun örnekleridir. İkisi de kökleri karşılaştırarak çıkar; @exr:cycl-small-phi alıştırması bunu ister.

$n \geq 2$ olan her $\Phi_n$ bir palindromdur: katsayıları sondan başa doğru okununca da aynıdır. Çarpım formülünde $x = 0$ koyun: $-1 = \prod_{d \mid n} \Phi_d(0)$ ve $\Phi_1(0) = -1$. $n$ üzerinden tümevarım, $n \geq 2$ için $\Phi_n(0) = 1$ verir. O zaman ters çevrilmiş polinom $x^{\varphi(n)}\Phi_n(1/x)$'in baş katsayısı 1 olur ve kökleri ilkel köklerin tersleridir. Bunlar yine ilkel köklerdir, dolayısıyla ters çevrilmiş polinom $\Phi_n$'dir.

## Daha büyük katsayılar

Tabloda her katsayı $0$, $1$ ya da $-1$'dir. Bu örüntü uzun süre sürer (@fig:cycl-phi-table), sonra bozulur.

::: figure fig:cycl-phi-table {fig=a5-cycl-phi-table width=0.95}
$n \leq 30$ için $\Phi_n$'nin katsayıları; her $n$ için bir satır, sabit terim solda. Koyu hücreler $1$, açık hücreler $-1$, boş hücreler 0'dır. Altta, $x^7$'deki $-2$ işaretlenmiş olarak $\Phi_{105}$'in ilk katsayıları.
:::

::: proposition prop:cycl-phi105 (Mutlak değeri 2 olan bir katsayı) {lean="none: the statement is a computation of the coefficients of a polynomial of degree 48, which is left to a later pass"}
$\Phi_{105}$'in $x^7$ ve $x^{41}$ katsayılarının ikisi de $-2$'dir.
:::

::: proof
$N$, $m = 105, 3, 5, 7$ üzerinden $x^m - 1$ çarpımı olsun. $D$ ise $m = 1, 15, 21, 35$ üzerinden aynı çarpım olsun. @prop:cycl-product gereğince her $x^m - 1$, $d \mid m$ olan $\Phi_d$ polinomlarının çarpımıdır. 105'in 105'ten farklı her $d$ böleni, pay çarpanlarının kaçını bölüyorsa payda çarpanlarının da o kadarını böler. Örneğin $d = 3$, üstte 105'i ve 3'ü, altta 15'i ve 21'i böler. Dolayısıyla $\Phi_{105} = N/D$ olur.

Şimdi $x^8$ modülünde hesaplayın. Orada $m \geq 8$ için $x^m - 1 \equiv -1$ olur. İşaretler birbirini götürür ve
$$ \Phi_{105} \equiv \frac{(1 - x^3)(1 - x^5)(1 - x^7)}{1 - x} \equiv (1 - x^3 - x^5 - x^7)(1 + x + \dots + x^7) \pmod{x^8} . $$
Sağ taraftaki $x^7$ katsayısı $1 - 1 - 1 - 1 = -2$'dir. $\Phi_{105}$ derecesi $\varphi(105) = 48$ olan bir palindrom olduğundan, $x^{48 - 7} = x^{41}$ katsayısı da $-2$'dir.
:::

Aynı hesap $\Phi_{105} = 1 + x + x^2 - x^5 - x^6 - 2x^7 - \dots$ verir. $105 = 3 \cdot 5 \cdot 7$ sayısı, birbirinden farklı ve tek sayı olan üç asal çarpanı bulunan en küçük $n$ sayısıdır. `TestPhi105` testi, $n < 105$ olan her $\Phi_n$'nin katsayılarının $\{-1, 0, 1\}$ kümesinde olduğunu ve $\Phi_{105}$'in yalnızca $x^7$ ve $x^{41}$ terimlerinde $-2$ katsayısına sahip olduğunu kontrol eder.

::: check chk:cycl-polynomials
1. Çarpım formülünü kullanarak $x^{15} - 1$'den $\Phi_{15}$'i hesaplayın.
2. $n = 2, 3, 4, 6$ için $\Phi_n(1)$ kaçtır?
3. @thm:cycl-integer-coeffs ispatı, $g$ böleninin monik olmasını neden gerektirir?
:::
