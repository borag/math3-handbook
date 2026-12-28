---
title: Legendre formülü
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/02-cheb-legendre-formula.md
source_hash: "9abc519a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün sınırları, $n!$ ve binom katsayılarının asal çarpanlara ayrılmasından gelir. Bir asalın üssü için bir ada ihtiyacımız var.

::: definition def:cheb-valuation (p-adik değerleme)
$p$ bir asal ve $n$ sıfırdan farklı bir tam sayı olsun. $p^k \mid n$ koşulunu sağlayan en büyük $k \geq 0$ tam sayısına $n$'nin **p-adik değerleme**si (p-adic valuation) denir ve bu sayı $v_p(n)$ ile gösterilir.
:::

::: lean def:cheb-valuation
:::

Yani $v_2(24) = 3$ ve $v_3(24) = 1$ olur, $p \nmid n$ olduğunda da $v_p(n) = 0$ olur. Aritmetiğin temel teoremi (@thm:fundamental-theorem-arithmetic) gereğince $n = \pm \prod_p p^{v_p(n)}$ ve $v_p(mn) = v_p(m) + v_p(n)$ eşitlikleri geçerlidir. Ayrıca ancak ve ancak her $p$ asalı için $v_p(m) \leq v_p(n)$ ise $m \mid n$ olur.

## Bir asalın bir faktöriyeldeki üssü

$30!$ kaç tane 2 çarpanı içerir? 30'a kadar olan sayılar arasında 2'nin katı olan 15 sayı vardır ve her biri bir çarpan verir. Bunlardan 7'si 4'ün katıdır ve ikinci bir çarpan verir, 3'ü 8'in katıdır ve üçüncü bir çarpan verir, 1'i de 16'nın katıdır ve dördüncü bir çarpan verir. Böylece $v_2(30!) = 15 + 7 + 3 + 1 = 26$ olur. @fig:cheb-legendre-formula içindeki resim bu sayımı gösteriyor.

::: figure fig:cheb-legendre-formula {fig=t1-cheb-legendre-formula width=0.85}
$m \leq 30$ olan her sayı, $v_2(m)$ kareden oluşan bir yığın taşır. Satırlar $15$, $7$, $3$ ve $1$ kare içerir. Bunlar $2$, $4$, $8$ ve $16$'nın katlarının sayılarıdır, bu yüzden $v_2(30!) = 26$ olur.
:::

$p$ bir asal ve $n \geq 0$ bir tam sayı olsun. $s_p(n)$, $n$'nin $p$ tabanındaki basamaklarının toplamı olsun (@prop:base-representation-unique). Örneğin $30 = 11110_2$ olduğundan $s_2(30) = 4$ olur.

::: theorem thm:cheb-legendre-formula (Legendre formülü)
$p$ bir asal ve $n \geq 1$ olsun. O zaman
$$
v_p(n!) = \sum_{k \geq 1} \left\lfloor \frac{n}{p^k} \right\rfloor = \frac{n - s_p(n)}{p - 1} .
$$
:::

::: proof
$1 \leq m \leq n$, $k \geq 1$ ve $p^k \mid m$ koşullarını sağlayan $(m, k)$ ikililerini sayalım. Sabit bir $m$ için bunlardan $v_p(m)$ tane vardır, bu yüzden ikililerin sayısı $\sum_{m \leq n} v_p(m) = v_p(n!)$ olur. Sabit bir $k$ için bunlardan $\lfloor n/p^k \rfloor$ tane vardır, $p^k$'nin $n$'ye kadar olan her katı için bir tane. Bu, birinci eşitliği ispatlar. Toplam sonludur, çünkü $p^k > n$ için terimler sıfır olur.

İkinci eşitlik için $n = \sum_{i=0}^{r} a_i p^i$ yazalım, burada basamaklar $0 \leq a_i < p$ koşulunu sağlar. O zaman $\lfloor n/p^k \rfloor = \sum_{i \geq k} a_i p^{i - k}$ olur, çünkü $k$ konumunun altındaki basamakların toplamı $p^k$'den küçüktür. $k \geq 1$ üzerinden toplarsak şunu buluruz:
$$
\sum_{k \geq 1} \left\lfloor \frac{n}{p^k} \right\rfloor = \sum_{i=1}^{r} a_i (p^{i-1} + \cdots + p + 1) = \sum_{i=0}^{r} a_i \frac{p^i - 1}{p - 1} = \frac{n - s_p(n)}{p - 1} .
$$
:::

::: lean thm:cheb-legendre-formula
:::

Bu teorem, Legendre'ın Essai adlı eserinin ikinci basımından gelen **Legendre formülü**dür (Legendre formula) [@legendre1808]. Kontrol edin: $(30 - 4)/(2 - 1) = 26$. Bir sayı, $v_2$ ve $v_5$ değerlerinden küçüğü kadar sıfırla biter. $v_5(100!) = 20 + 4 = 24$ olduğundan $100!$ sayısı 24 sıfırla biter. İkinci biçim, $v_p(n!) < n/(p - 1)$ sınırını verir. Aşağıdaki Go fonksiyonu ikinci biçimi hesaplar:

```go file=examples/T1/primes/primes.go region=legendre
// FactorialExponent returns v_p(n!), the exponent of the prime p in n!, by
// Legendre's formula in the form (n - s_p(n)) / (p - 1), where s_p(n) is the
// sum of the digits of n in base p.
func FactorialExponent(n, p int) int {
    s := 0
    for m := n; m > 0; m /= p {
        s += m % p
    }
    return (n - s) / (p - 1)
}
```

## Kummer teoremi

Bir binom katsayısındaki $p$ üssü, çıkarma yoluyla bulunur. $\binom{m + n}{m} = (m + n)!/(m!\, n!)$ olduğundan Legendre formülü şunu verir:
$$
v_p \binom{m + n}{m} = \frac{s_p(m) + s_p(n) - s_p(m + n)}{p - 1} .
$$
$m$ ve $n$ sayılarını $p$ tabanında okuldaki yöntemle toplayın. Bir konumda basamakların toplamı en az $p$ ise o konumda toplamın $p$ eksiği kalır ve sonraki konuma 1 elde olarak aktarılır. Yani her elde, toplam basamak toplamını $p - 1$ azaltır. Bu, bir sonraki önermeyi ispatlar.

::: proposition prop:cheb-kummer (Kummer teoremi)
$p$ bir asal ve $m, n \geq 0$ olsun. O zaman $v_p \binom{m + n}{m}$, $m$ ve $n$ sayılarının $p$ tabanında toplanmasındaki elde sayısıdır.
:::

::: lean prop:cheb-kummer
:::

Bu, Kummer'in 1852 tarihli karşılıklılık yasaları makalesinden gelen **Kummer teoremi**dir (Kummer's theorem) [@kummer1852]. Örneğin $\binom{30}{10}$ için: 2 tabanında $10 = 01010_2$ ve $20 = 10100_2$ elde olmadan toplanır, bu yüzden $\binom{30}{10}$ tek sayıdır. Öte yandan 3 tabanında $10 + 10 = 20$ işlemi $101_3 + 101_3 = 202_3$ olur ve elde yoktur, bu yüzden $3 \nmid \binom{20}{10}$ olur.

Bir $\binom{n}{k}$ binom katsayısı, $k$ ve $n - k$ sayıları 2 tabanında elde olmadan toplanıyorsa tek sayıdır. Bu, $k$'nin 1 olan her ikili basamağı $n$'nin 1 olan bir konumunda bulunduğunda olur. @fig:cheb-kummer içindeki resim sonucu gösteriyor: 2 modülünde Pascal üçgeni, üçgenlerden oluşan bir üçgendir.

::: figure fig:cheb-kummer {fig=t1-cheb-kummer width=0.7}
Pascal üçgeninin $n = 0, \dots, 31$ satırları; tek sayı olan elemanlar doldurulmuştur. Kummer teoremi gereğince $\binom{n}{k}$, ancak ve ancak $k$'nin ikili basamakları $n$'ninkilerin arasında ise tek sayıdır.
:::

::: check chk:cheb-legendre-formula
1. $v_3(100!)$ değerini Legendre formülünün her iki biçimiyle hesaplayın.
2. $1000!$ kaç sıfırla biter?
3. Kummer teoremini kullanarak $v_2\binom{32}{16}$ ve $v_3\binom{18}{9}$ değerlerini bulun.
:::
