---
title: Üs yükseltme
source: content/T1-elementary-number-theory/12-olympiad-methods/02-oly-lte.md
source_hash: "1b1c4d2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ tek sayı iken $2^n + 1$ sayısında kaç tane 3 çarpanı vardır? $2^n + 1 = 2^n - (-1)^n$ yazın. Burada $3 = 2 - (-1)$ ve cevap $1 + v_3(n)$ çıkar. Burada $v_p(m)$, $p$'nin $m$ içindeki üssüdür (@def:cheb-valuation). @fig:oly-lte içindeki resim bunu $n \leq 40$ için kontrol ediyor. Genel kurala **üs yükseltme lemması** (lifting the exponent lemma) denir.

::: theorem thm:oly-lte (Üs yükseltme lemması)
$p$ tek sayı olan bir asal olsun, $a$ ve $b$ de $p \mid a - b$ ve $p \nmid ab$ koşullarını sağlayan tam sayılar olsun. O zaman her $n \geq 1$ için
$$
v_p(a^n - b^n) = v_p(a - b) + v_p(n) .
$$
:::

::: proof
$a^n - b^n = (a - b) S_n$ yazın; burada $S_n = a^{n-1} + a^{n-2} b + \cdots + b^{n-1}$. $v_p(S_n)$ değerini iki durumda buluruz.

$p \nmid n$ ise: $a \equiv b \pmod p$ olduğundan $S_n$'nin $n$ teriminin her biri $\equiv b^{n-1}$ olur. Bu yüzden $S_n \equiv n b^{n-1} \not\equiv 0 \pmod p$ ve $v_p(S_n) = 0$.

$n = p$ ise: $a = b + t$ yazın, burada $p \mid t$. Binom teoremi gereğince $a^j \equiv b^j + j t b^{j-1} \pmod{p^2}$ olur, çünkü öbür terimler $t^2$ içerir. $S_p$'nin $a^j b^{p-1-j}$ terimleri üzerinden toplayınca
$$
S_p \equiv p b^{p-1} + t b^{p-2} (0 + 1 + \cdots + (p - 1)) = p b^{p-1} + t b^{p-2} \cdot p \cdot \tfrac{p - 1}{2} \pmod{p^2} .
$$
$p$ tek sayı olduğu için $\frac{p-1}{2}$ bir tam sayıdır, bu yüzden son terim $pt$'nin ve $p^2$'nin katıdır. Dolayısıyla $S_p \equiv p b^{p-1} \pmod{p^2}$ ve $v_p(S_p) = 1$.

Böylece $p \nmid n$ ise $v_p(a^n - b^n) = v_p(a - b)$ olur, ayrıca $v_p(a^p - b^p) = v_p(a - b) + 1$ olur. Genel olarak $n = p^k m$ yazın, burada $p \nmid m$. $a^{p^j}, b^{p^j}$ ikilisi hipotezleri yine sağlar. Bu yüzden $j = 0, \dots, k - 1$ için $n = p$ durumunu, sonra da $p \nmid m$ durumunu uygulamak, $v_p(a - b)$ değerine $k = v_p(n)$ ekler.
:::

::: lean thm:oly-lte
:::

::: figure fig:oly-lte {fig=t1-oly-lte width=0.85}
Çubuklar, tam sayılardan hesaplanan $n = 1, \dots, 40$ için $v_3(2^n - (-1)^n)$ değerleridir. Noktalar $1 + v_3(n)$ değerleridir; lemma, $a = 2$, $b = -1$ ve $v_3(a - b) = 1$ ile bunu öngörür. $n = 27$ çubuğu 4'e ulaşır.
:::

$n = p$ adımı, @prop:ord-lift-step önermesinin başka bir biçimidir. $p = 2$ için lemma çalışmaz: $3^2 - 1 = 8$ sayısında üç tane 2 çarpanı vardır, oysa $v_2(3 - 1) + v_2(2) = 2$ olurdu. Çift durumda fazladan bir terim vardır.

::: theorem thm:oly-lte-two (Lemma, $p = 2$ için)
$a$ ve $b$ tek sayılar olsun. $n$ tek sayı ise $v_2(a^n - b^n) = v_2(a - b)$. $n$ çift ise
$$
v_2(a^n - b^n) = v_2(a - b) + v_2(a + b) + v_2(n) - 1 .
$$
:::

::: lean thm:oly-lte-two
:::

$n$'nin tek sayı olduğu durum, yukarıdaki ispattaki gibi çıkar, çünkü bu durumda $S_n$, her biri tek sayı olan $n$ terimin toplamıdır. @exr:oly-lte-two alıştırması, $n$ çift iken geçerli olan durumu $a^{2m} - b^{2m} = (a^m - b^m)(a^m + b^m)$ çarpanlara ayırmasından ispatlar. Örneğin tek sayı olan $n$ için $v_2(3^n - 1) = 1$, çift $n$ için $v_2(3^n - 1) = v_2(n) + 2$ olur.

## Lemmayı kullanmak

Lemma, bölünebilirlikle ilgili bir soruyu üslerin karşılaştırılmasına çevirir. $n$ basamağının hepsi 1 olan $R_n = 11\ldots1$ sayısı $(10^n - 1)/9$'dur. $a = 10$, $b = 1$ ve $v_3(10 - 1) = 2$ ile lemma $v_3(10^n - 1) = 2 + v_3(n)$ verir, yani $v_3(R_n) = v_3(n)$. Dolayısıyla ancak ve ancak $3^k \mid n$ ise $3^k \mid R_n$ olur. Örneğin $R_9 = 111\,111\,111 = 3^2 \cdot 37 \cdot 333\,667$.

Lemma, asal kuvvetlerin modülündeki mertebeleri de verir. $p$ tek sayı olsun, $p \nmid a$ olsun, $d$ sayısı $a$'nın $p$ modülündeki mertebesi olsun ve $s = v_p(a^d - 1)$ olsun. $p^k \mid a^n - 1$ olan bir $a^n$ kuvveti için $d \mid n$ gerekir ve bu durumda $v_p(a^n - 1) = s + v_p(n/d)$ olur. Bu yüzden $k \geq s$ için $a$'nın $p^k$ modülündeki mertebesi $d p^{k-s}$'dir. $a = 2$ ve $p = 3$ için $d = 2$ ve $s = v_3(3) = 1$ olur. Böylece 2'nin mertebesi $2 \cdot 3^{k-1} = \varphi(3^k)$ olur ve 2, 3'ün her kuvvetinin modülünde bir ilkel köktür.

Aşağıdaki Go fonksiyonu, @alg:oly-lte-check algoritmasındaki gibi, bütün küçük durumlar için lemmanın iki tarafını karşılaştırır. Test onu $p \leq 11$, $|a|, |b| \leq 20$ ve $n \leq 30$ için çalıştırır; bu 26 280 durumdur. $p = 2$ için de @thm:oly-lte-two biçimiyle çalıştırır.

::: algorithm alg:oly-lte-check (Lemmayı kontrol etmek)
1. girdi: $a$, $b$, $n$ için aralıklar ve tek sayı olan bir $p$ asalı
2. $p \mid a - b$ ve $p \nmid ab$ olan her $a$, $b$ için ve her $n$ için:
3. | $v_p(a^n - b^n)$ değerini, mümkün olduğu sürece $p$'ye bölerek hesaplayın
4. | $v_p(a - b) + v_p(n)$ değerinden farklıysa $(a, b, n, p)$ değerlerini bildirin
:::

```go file=examples/T1/olympiad/olympiad.go region=lte-check
// LTE compares the two sides of the lifting the exponent lemma for an odd
// prime p with p | a - b and p ∤ ab: it returns v_p(a^n - b^n) and
// v_p(a - b) + v_p(n). The lemma says that they are equal.
func LTE(a, b int64, n int, p int64) (left, right int) {
    left = V(diff(a, b, n), p)
    right = V(big.NewInt(a-b), p) + V(big.NewInt(int64(n)), p)
    return left, right
}

// LTETwo does the same for p = 2, with a and b odd and n even: the right
// side is v_2(a - b) + v_2(a + b) + v_2(n) - 1.
func LTETwo(a, b int64, n int) (left, right int) {
    left = V(diff(a, b, n), 2)
    right = V(big.NewInt(a-b), 2) + V(big.NewInt(a+b), 2) + V(big.NewInt(int64(n)), 2) - 1
    return left, right
}
```

::: check chk:oly-lte
1. $v_7(8^{49} - 1)$ ve $v_5(6^{100} - 1)$ değerlerini bulun.
2. $v_2(5^{12} - 1)$ değerini @thm:oly-lte-two ile bulun ve $5^{12} - 1 = 244\,140\,624$ sayısını çarpanlarına ayırarak kontrol edin.
3. @thm:oly-lte için neden $p \nmid ab$ gerekir? $p = 3$, $a = 6$, $b = 3$, $n = 3$ ile deneyin.
:::
