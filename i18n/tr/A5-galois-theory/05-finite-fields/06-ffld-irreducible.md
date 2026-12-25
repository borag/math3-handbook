---
title: İndirgenemez polinomlar
source: content/A5-galois-theory/05-finite-fields/06-ffld-irreducible.md
source_hash: "6f8b01c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A4, $x^{p^n} - x$ polinomunun, derecesi $n$'yi bölen ve $\mathbb{F}_p$ üzerinde tanımlı monik indirgenemez polinomların çarpımı olduğunu ispatladı (@prop:irrt-frobenius-product) ve bunları saydı. $\mathbb{F}_{p^n}$ cismi elimizdeyken çarpım formülü birkaç satırda çıkar. Aynı fikir, indirgenemezlik için hızlı bir test de verir.

## x^(p^n) − x polinomunun çarpanları

::: theorem thm:ffld-factor-xq (x^(p^n) − x polinomunun çarpanlara ayrılışı)
$p$ bir asal sayı ve $n \geq 1$ olsun. $\mathbb{F}_p[x]$ içinde
$$ x^{p^n} - x = \prod g , $$
olur. Burada $g$, derecesi $n$'yi bölen ve $\mathbb{F}_p$ üzerinde tanımlı monik indirgenemez polinomların her birini bir kez alarak dolaşır.
:::

::: proof
@prop:ffld-roots-xq gereğince $x^{p^n} - x$, $a \in \mathbb{F}_{p^n}$ için $x - a$ çarpanlarının çarpımıdır. Çarpanları, $a$'nın $\mathbb{F}_p$ üzerindeki minimal polinomuna göre gruplayın. @prop:ffld-conjugates gereğince her grup, derecesi $n$'yi bölen monik indirgenemez bir $g$ polinomudur ve gruplar ayrıktır. Böylece $x^{p^n} - x$, bu türden farklı $g$ polinomlarının çarpımıdır.

Tersine, $g$, derecesi $n$'yi bölen bir $d$ sayısı olan monik indirgenemez bir polinom olsun. O zaman $\mathbb{F}_p[x]/(g)$, $p^d$ elemanlı bir cisimdir. $x$'in sınıfı orada $x^{p^d} = x$ eşitliğini sağlar, bu yüzden $g$, $x^{p^d} - x$ polinomunu böler. @thm:ffld-subfields teoreminin ispatındaki gibi $x^{p^d} - x$, $x^{p^n} - x$ polinomunu böler. Böylece $g$ çarpımda yer alır.
:::

::: lean thm:ffld-factor-xq
:::

Dereceleri karşılaştırmak, @thm:irrt-count teoremindeki Gauss formülü $\sum_{d \mid n} d\,N_p(d) = p^n$ eşitliğini verir. Burada $N_p(d)$, $d$ dereceli monik indirgenemez polinomların sayısıdır. Möbius ters çevirme formülü bunu çözer:
$$ N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d)\, p^{n/d} . $$
Burada $\mu$ Möbius fonksiyonudur: $d$'nin 1'den farklı bir kare çarpanı varsa $\mu(d) = 0$, $d$ birbirinden farklı $k$ asalın çarpımıysa $\mu(d) = (-1)^k$ olur. $p = 2$ ve $n = 10$ için $\mu(d) \neq 0$ olan bölenler 1, 2, 5 ve 10'dur, bu yüzden $N_2(10) = (2^{10} - 2^5 - 2^2 + 2)/10 = 99$. $p = 3$ ve $n = 5$ için $N_3(5) = (3^5 - 3)/5 = 48$. Ana terim $p^n/n$ baskındır ve @fig:ffld-irreducible-count içindeki resim diğer terimlerin ne kadar hızlı küçüldüğünü gösterir.

::: figure fig:ffld-irreducible-count {fig=a5-ffld-irreducible-count width=0.95}
$\mathbb{F}_2$ üzerinde $n$ dereceli monik indirgenemez polinomların sayısı $N_2(n)$, $n = 1, \dots, 20$ için. Solda: $\log_2 N_2(n)$ noktalarla, $\log_2(2^n/n)$ eğrisine karşı. Sağda: $nN_2(n)/2^n$ oranı; bu oran $n = 2$ için $1/2$'dir ve 1'e yakınsar. Örneğin $N_2(10) = 99$ ve $N_2(20) = 52\,377$.
:::

$n$ dereceli monik polinomların yaklaşık $n$ tanesinden biri indirgenemezdir. Bu yüzden $n$ dereceli bir indirgenemez polinomu rastgele aramak, her deneme için hızlı bir test varsa yaklaşık $n$ deneme gerektirir.

## Daha büyük bir cisim üzerinde

Teorem, $\mathbb{F}_p$ yerine herhangi bir sonlu cisim için aynı ispatla geçerlidir. $\mathbb{F}_{p^m}$ üzerinde $x^{p^{mk}} - x$ polinomu, derecesi $k$'yi bölen ve $\mathbb{F}_{p^m}$ üzerinde tanımlı monik indirgenemez polinomların çarpımıdır.

::: example ex:ffld-x16-over-f4 (Dört elemanlı cisim üzerinde x^16 − x polinomunun çarpanları)
$\mathbb{F}_2$ üzerinde $x^{16} - x$ polinomunun @fig:ffld-xq-factor içindeki altı çarpanı vardır. $\mathbb{F}_4$ üzerinde ise bu polinom, $\mathbb{F}_4$ üzerinde 1 ve 2 dereceli monik indirgenemez polinomların çarpımıdır. 1 dereceli 4 tane, 2 dereceli $(16 - 4)/2 = 6$ tane vardır ve $4 + 12 = 16$ eder. $\mathbb{F}_2$ üzerindeki her dördüncü dereceden polinom, $\mathbb{F}_4$ üzerinde iki ikinci dereceden polinoma ayrılır. Örneğin $x^4 + x + 1 = (x^2 + x + \alpha)(x^2 + x + \alpha + 1)$ olur; burada $\mathbb{F}_4$ içinde $\alpha^2 = \alpha + 1$'dir.
:::

## Rabin testi

$n$ dereceli bir $f$ polinomu, ancak ve ancak derecesi 1 ile $n/2$ arasında olan bir çarpanı yoksa indirgenemezdir. Bütün bu çarpanlara deneme bölmesi yapmak üstel zaman alır. Teorem daha iyi bir yol verir: $f$'nin derecesi $k$'yi bölen çarpanları, $\gcd(f, x^{p^k} - x)$ polinomunun çarpanlarıdır. $x^{p^k}$'yi $f$ modülünde hesaplamak ise $k$ kez $p$. kuvvet almayı gerektirir ve her biri $f$ modülünde birkaç çarpmadır.

::: proposition prop:ffld-rabin (Rabin testi)
$f \in \mathbb{F}_p[x]$, $n \geq 1$ dereceli monik bir polinom olsun. O zaman $f$ ancak ve ancak şu koşullar sağlanırsa indirgenemezdir:

1. $f$, $x^{p^n} - x$ polinomunu böler ve
2. $n$'yi bölen her $\ell$ asalı için $\gcd(f, x^{p^{n/\ell}} - x) = 1$.
:::

::: proof
$f$ indirgenemez olsun. 1. koşul @thm:ffld-factor-xq gereğince sağlanır. 2. koşul için, en büyük ortak bölen $f$'yi böler, bu yüzden 1 ya da $f$'dir. $f$ olsaydı $f$, $x^{p^{n/\ell}} - x$ polinomunu bölerdi ve teorem gereğince $n$, $n/\ell$'yi bölerdi. Bu imkânsızdır.

Tersine, 1. ve 2. koşullar sağlansın. 1. koşula ve teoreme göre $f$, dereceleri $n$'yi bölen farklı indirgenemez polinomların çarpımıdır. Bunlardan birinin, örneğin $g$'nin, derecesinin $d < n$ olduğunu varsayalım. O zaman $n/d > 1$'in bir $\ell$ asal çarpanı vardır ve $d$, $n/\ell$'yi böler. Böylece $g$, $x^{p^{n/\ell}} - x$ polinomunu ve $f$'yi böler. Bu, 2. koşula aykırıdır. Demek ki her çarpanın derecesi $n$'dir ve $f$ indirgenemezdir.
:::

::: lean prop:ffld-rabin
:::

::: algorithm alg:ffld-rabin (İndirgenemezlik için Rabin testi)
1. $h \gets x^{p^n} \bmod f$, $f$ modülünde $n$ kez $p$. kuvvet alarak
2. $h \neq x$ ise: “indirgenebilir” döndürün
3. $n$'yi bölen her $\ell$ asalı için:
4. | $h \gets x^{p^{n/\ell}} \bmod f$
5. | $\gcd(f, h - x) \neq 1$ ise: “indirgenebilir” döndürün
6. “indirgenemez” döndürün
:::

```go file=examples/A5/gf/gf.go region=rabin
if !frobPow(f, n).Sub(x).Mod(f).IsZero() {
    return false // f does not divide x^(p^n) - x
}
for _, l := range PrimeFactors(n) {
    h := frobPow(f, n/l).Sub(x) // x^(p^(n/l)) - x, modulo f
    if fpoly.GCD(f, h).Deg() > 0 {
        return false // f has a factor of degree dividing n/l
    }
}
return true
```

İki koşul da gereklidir. $\mathbb{F}_2$ üzerinde $x^4 + x = x(x + 1)(x^2 + x + 1)$ polinomu $x^{16} - x$ polinomunu böler, yani 1. koşulu geçer, ama $\gcd(x^4 + x, x^4 - x) = x^4 + x$ olur. $x^4 + 1 = (x + 1)^4$ polinomu 1. koşulu geçemez: $f$ modülünde $x^4 = 1$ olduğundan $x^{16} = 1 \neq x$.

::: example ex:ffld-rabin-quartic (Dördüncü dereceden bir polinomda Rabin testi)
$\mathbb{F}_2$ üzerinde $f = x^4 + x^3 + x^2 + x + 1$ olsun. Bu durumda $n = 4$ ve tek asal $\ell = 2$'dir. $f$ modülünde $x^5 = 1$ olduğundan $x^{16} = x$ olur ve 1. koşul sağlanır. Sonra $f$ modülünde $x^4 = x^3 + x^2 + x + 1$ olur, bu yüzden $h - x = x^3 + x^2 + 1$. Öklid algoritması sırasıyla $x^2 + 1$, $x$ ve $1$ kalanlarını verir, yani en büyük ortak bölen 1'dir. Böylece $f$ indirgenemezdir.
:::

`gf` paketi, $\mathbb{F}_2$ üzerinde derecesi en çok 8 olan her monik polinom üzerinde testi çalıştırır ve sonucu A4'teki testle karşılaştırır. $\mathbb{F}_2$ üzerinde 10 dereceli 99 indirgenemez polinomu ve $\mathbb{F}_3$ üzerinde 5 dereceli 48 indirgenemez polinomu bulur.

::: check chk:ffld-irreducible
1. Möbius formülüyle $N_2(6)$ ve $N_3(4)$ değerlerini hesaplayın.
2. $\mathbb{F}_2$ üzerinde $x^{64} - x$ polinomunun hangi çarpanlarının derecesi 3'tür? Her dereceden kaç çarpan vardır?
3. Rabin testi neden $n$'nin her has böleni için değil de yalnızca $n$'yi bölen $\ell$ asalları için yapılır?
:::
