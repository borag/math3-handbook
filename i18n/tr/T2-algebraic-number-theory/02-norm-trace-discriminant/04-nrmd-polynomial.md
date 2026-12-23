---
title: "Bir polinomun diskriminantı"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/04-nrmd-polynomial.md
source_hash: "672d2e04"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayı cisimlerinin çoğu bir polinomla verilir. $f(x)$, katsayıları tam sayı olan, derecesi $n$ olan ve $\mathbb{Q}$ üzerinde indirgenemez monik bir polinom, $a$, $f(x)$'in bir kökü ve $K = \mathbb{Q}(a)$ olsun. O zaman $1, a, \dots, a^{n-1}$, $K$'nin tam sayılarından oluşan bir tabanıdır. Diskriminantı $f(x)$'ten okunabilir, dolayısıyla her hesabın ilk adımı cisme hiç ihtiyaç duymaz.

## Kuvvetlerin tabanı

A5, kökleri $a_1, \dots, a_n$ olan monik bir polinomun diskriminantını, $i < j$ olan bütün $(a_i - a_j)^2$'lerin çarpımı olarak tanımlar (A5, @def:cgal-discriminant). Onu $\operatorname{disc} f$ ile yazarız. $\operatorname{disc}(1, a, \dots, a^{n-1})$ için $\operatorname{disc}\mathbb{Z}[a]$ da yazarız; @prop:nrmd-change buna izin verir.

::: proposition prop:nrmd-power-basis (Kuvvetlerden oluşan bir tabanın diskriminantı)
$f(x)$, $a$'nın, katsayıları tam sayı ve derecesi $n$ olan minimal polinomu olsun. O zaman şu geçerlidir:
$$ \operatorname{disc}(1, a, \dots, a^{n-1}) = \prod_{i < j} (a_i - a_j)^2 = \operatorname{disc} f = (-1)^{n(n-1)/2} \operatorname{N}\bigl(f'(a)\bigr) . $$ {#eq:nrmd-power-basis}
:::

::: proof
Gömmeler $\sigma_i(a) = a_i$ ile verilir (@prop:nfld-embeddings). Demek ki @prop:nrmd-square önermesindeki matrisin $i$ satırı ve $j$ sütunundaki elemanı $a_i^{\,j-1}$'dir. Bu, determinantı $\prod_{i<j}(a_j - a_i)$ olan bir Vandermonde matrisidir ve bunun karesi $\operatorname{disc} f$'dir.

Son eşitlik için, $f(x) = \prod_j (x - a_j)$ ifadesi $f'(a_i) = \prod_{j \ne i}(a_i - a_j)$ verir. @eq:nrmd-absolute gereğince $\operatorname{N}(f'(a)) = \prod_i f'(a_i)$, $a_i - a_j$'lerin bütün sıralı $i \neq j$ çiftleri üzerinden çarpımıdır. Bir çiftin iki sırası $-(a_i - a_j)^2$ verir ve $n(n-1)/2$ çift vardır.
:::

::: lean prop:nrmd-power-basis
:::

$n = 2$ ve $f(x) = x^2 + bx + c$ için diskriminant, bilinen $b^2 - 4c$'dir. $n = 3$ ve $x^3 + ax^2 + bx + c$ için A5, @prop:cgal-cubic-formula $a^2b^2 - 4b^3 - 4a^3c - 27c^2 + 18abc$ verir.

::: example ex:nrmd-minus-23 (Üç kökün farkları)
$f(x) = x^3 - x - 1$ olsun. $1$ ve $-1$ kök olmadığından indirgenemezdir. @fig:nrmd-roots içinde kökler yaklaşık $1.3247$ ve $-0.6624 \pm 0.5623i$'dir. İki uzun farkın her birinin uzunluğu $2.0651$'dir ve iki karmaşık kökün farkı $1.1246i$'dir. Karelerin çarpımı negatiftir, çünkü $1.1246i$'nin karesi negatiftir ve öteki iki kare birbirinin karmaşık eşleniğidir. Sayılar yaklaşık $-2.0651^4 \cdot 1.1246^2$, yani $-23.0$ verir. Kesin değer $x^3 + px + q$ için olan formülden çıkar:
$$ -4p^3 - 27q^2 = -4 \cdot (-1) - 27 = -23 . $$
Norm aynı sayıyı verir. Bir $a$ kökü için $a f'(a) = 3a^3 - a = 3(a + 1) - a = 2a + 3$ ve $\operatorname{N}(a) = 1$ olur. Demek ki $\operatorname{N}(f'(a)) = \operatorname{N}(2a + 3) = -8 f(-\tfrac32) = -8 \cdot (-\tfrac{23}{8}) = 23$'tür ve @eq:nrmd-power-basis eşitliğindeki işaret $(-1)^3$'tür.
:::

::: figure fig:nrmd-roots {fig=t2-nrmd-roots width=0.62}
$x^3 - x - 1$'in karmaşık düzlemdeki üç kökü ve farklarının uzunlukları. Üç uzunluğun çarpımı $\sqrt{23}$, yaklaşık $4.796$'dır. Diskriminant $-23$'tür.
:::

Son hesap, işi azaltan bir olguyu kullanır. $v \neq 0$ olan rasyonel $u$ ve $v$ için şu geçerlidir:
$$ \operatorname{N}(u - va) = \prod_i (u - va_i) = v^n f(u/v) . $$ {#eq:nrmd-norm-linear}
Demek ki $a$'ya göre doğrusal ifadelerin normları $f(x)$'in değerleridir. Aynı yöntem bu biçimdeki her üç terimlinin diskriminantını verir.

::: proposition prop:nrmd-trinomial (Bir üç terimlinin diskriminantı) {lean="none: Mathlib has no closed formula for the discriminant of a trinomial, and the proof through the norm of the derivative at a root is long"}
$n \ge 2$ için şu geçerlidir:
$$ \operatorname{disc}(x^n + ax + b) = (-1)^{n(n-1)/2}\bigl( n^n b^{n-1} + (-1)^{n-1}(n-1)^{n-1}a^n \bigr) . $$ {#eq:nrmd-trinomial}
:::

@exr:nrmd-trinomial bir ispat ister. Bu formülde $a$ ve $b$ katsayılardır. $n = 2$ için $a^2 - 4b$ verir.

::: example ex:nrmd-2869 (Derecesi 5 olan bir cisim)
$x^5 - x - 1$ polinomu indirgenemezdir, çünkü 5 modülünde indirgenemezdir. Gerçekten, her $c$ için $c^5 - c = 0$ olduğundan $x^5 - x - 1$'in 5 modülünde kökü yoktur ve A5, @prop:kumm-artin-schreier uygulanır. $n = 5$ ve $a = b = -1$ ile işaret $(-1)^{10} = 1$'dir ve şu geçerlidir:
$$ \operatorname{disc}(x^5 - x - 1) = 5^5 - 4^4 = 3125 - 256 = 2869 = 19 \cdot 151 . $$
İzlerle yapılan bir hesap, büyüklüğü 5 olan bir determinant gerektirirdi.
:::

Bu kısmın iki diskriminantı da, yani $-23$ ve $2869$, karesizdir. Bir sonraki kısımda bu, iki $\mathbb{Z}[a]$ halkasını $\mathcal{O}_K$'ye eşit kılar.

## Bir programla diskriminant

Bir programın köklere de yaklaşık değerlere de ihtiyacı yoktur. Çarpımların izleri tam sayılardır ve tam sayı elemanlı bir matrisin determinantı, her bölmenin kalansız olduğu bir yok etmeyle hesaplanabilir.

::: algorithm alg:nrmd-discriminant (İz formundan diskriminant)
Girdi: derecesi $n$ olan bir `K` cismi ve $K$'nin, $K$'nin tam sayılarından oluşan bir `w` tabanı. Çıktı: $\operatorname{disc}(w_1, \dots, w_n)$ tam sayısı.

```go file=examples/T2/disc/disc.go region=discriminant
m := make([][]*big.Int, len(w))
for i := range w {
    for j := range w {
        t := K.Trace(K.Mul(w[i], w[j])) // an integer
        m[i] = append(m[i], t.Num())
    }
}
return Det(m)
```
:::

::: lean alg:nrmd-discriminant
:::

Bir $c_0 + c_1a + \dots + c_{n-1}a^{n-1}$ elemanının izi $\sum_i c_i\operatorname{Tr}(a^i)$'dir, dolayısıyla program kuvvetlerin $n$ izini bir kez hesaplar. Testler $-23$'ü, $2869$'u ve bu bölümün öteki diskriminantlarını verir.

::: check chk:nrmd-polynomial
1. $\operatorname{disc}(x^3 - 10)$'u @eq:nrmd-trinomial formülünden hesaplayın.
2. $a$, $f(x) = x^3 - x - 1$'in bir kökü olsun. $\operatorname{N}(a - 2)$ ve $\operatorname{N}(a + 1)$'i bulun. $a + 1$ bir birim midir?
3. $\mathbb{Z}[a]$ ile $\mathbb{Z}[a + 5]$'in diskriminantı neden aynıdır?
:::
