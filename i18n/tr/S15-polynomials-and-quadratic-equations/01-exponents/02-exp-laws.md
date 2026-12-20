---
title: Üs kuralları
source: content/S15-polynomials-and-quadratic-equations/01-exponents/02-exp-laws.md
source_hash: "78141f2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2^3 \cdot 2^4$ kaç eder? $8 \cdot 16 = 128$ diye hesaplayabiliriz. Ama çarpanları sayarak da bulabiliriz. $2^3$ kuvvetinde 3 tane 2 çarpanı, $2^4$ kuvvetinde 4 tane 2 çarpanı vardır. Birlikte $3 + 4 = 7$ tane 2 çarpanından oluşan bir çarpım yaparlar (@fig:exp-product). Demek ki $2^3 \cdot 2^4 = 2^7 = 128$ olur ve 8 ile 16'yı çarpmamız gerekmedi.

::: figure fig:exp-product {fig=s15-exp-product width=0.9}
$2^3 \cdot 2^4$ çarpımının açık yazılışı. $2^3$'ün 3 çarpanı ile $2^4$'ün 4 çarpanı $3 + 4 = 7$ çarpanlık tek bir sırada durur, bu yüzden çarpım $2^7$'dir.
:::

Bunun gibi kurallara **üs kuralları** denir. Beş üs kuralı vardır. Bu kısımda $m$ ve $n$ üsleri $m, n \ge 1$ olan doğal sayılardır, $a$ ve $b$ ise herhangi birer sayıdır. Her ispat çarpanları sayar ve çarpmanın değişme ve birleşme özelliklerini kullanır: birkaç çarpanlı bir çarpımda çarpanların sırasını ve parantezlerin yerini değiştirebiliriz.

## Çarpımlar ve kuvvetin kuvveti

::: proposition prop:exp-product (Tabanları aynı olan kuvvetlerin çarpımı)
$m, n \ge 1$ olan her $m$ ve $n$ doğal sayısı için
$$ a^m \cdot a^n = a^{m+n}. $$
:::

::: proof
@def:exp-power tanımına göre $a^m$, $m$ tane $a$ çarpanının çarpımıdır ve $a^n$, $n$ tane $a$ çarpanının çarpımıdır. Bu yüzden $a^m \cdot a^n$, önce $m$ tane $a$ çarpanı, sonra $n$ tane $a$ çarpanı olan bir çarpımdır. Birleşme özelliğine göre iki grubun çevresindeki parantezleri kaldırabiliriz ve $m + n$ tane $a$ çarpanından oluşan tek bir çarpım elde ederiz. Yine @def:exp-power tanımına göre bu çarpım $a^{m+n}$'dir.
:::

::: proposition prop:exp-power (Kuvvetin kuvveti)
$m, n \ge 1$ olan her $m$ ve $n$ doğal sayısı için
$$ \left(a^m\right)^n = a^{mn}. $$
:::

::: proof
$\left(a^m\right)^n$ kuvveti $n$ çarpanın çarpımıdır ve her çarpan $a^m$'dir, yani $m$ tane $a$ çarpanının çarpımıdır. $n$ grubu, her birinde $m$ tane $a$ çarpanı olan $n$ satır olarak yazın (@fig:exp-power-grid). Satırlarda toplam $n \cdot m$ tane $a$ çarpanı vardır ve birleşme özelliğine göre bütün çarpım $a^{mn}$'dir.
:::

::: figure fig:exp-power-grid {fig=s15-exp-power-grid width=0.9}
(a) $\left(a^4\right)^3$ kuvveti: üç satır var ve her satır bir $a^4$ çarpanıdır. Izgarada $3 \cdot 4 = 12$ tane $a$ çarpanı vardır. (b) $(ab)^3$ kuvveti: $a$ ve $b$ çarpanları çiftler hâlinde durur. $a$'ları bir satırda, $b$'leri başka bir satırda toplarız, böylece $(ab)^3 = a^3 b^3$ olur.
:::

::: proposition prop:exp-product-base (Çarpımın kuvveti)
$n \ge 1$ olan her $n$ doğal sayısı için
$$ (ab)^n = a^n b^n. $$
:::

::: proof
$(ab)^n$ kuvveti, $n$ tane $ab$ çarpanının çarpımıdır. İçinde $n$ tane $a$ ve $n$ tane $b$ çarpanı vardır. Değişme ve birleşme özelliklerine göre bütün $a$ çarpanlarını başa, bütün $b$ çarpanlarını onların arkasına koyarız (@fig:exp-power-grid, (b) kısmı). $n$ tane $a$ çarpanının çarpımı $a^n$, $n$ tane $b$ çarpanının çarpımı $b^n$'dir. Böylece $(ab)^n = a^n b^n$ olur.
:::

::: example ex:exp-laws-use
(a) @prop:exp-product gereği $x^5 \cdot x^3 = x^8$.

(b) @prop:exp-power gereği $\left(y^3\right)^4 = y^{12}$.

(c) @prop:exp-product-base gereği $(2x)^3 = 2^3 x^3 = 8x^3$.

(d) $\left(3a^2 b\right)^2 = 3^2 \left(a^2\right)^2 b^2 = 9a^4 b^2$. Burada önce $3$, $a^2$ ve $b$ çarpanları için @prop:exp-product-base, sonra @prop:exp-power kullanılır.

(e) $2^{10} \cdot 5^{10} = (2 \cdot 5)^{10} = 10^{10}$. @prop:exp-product-base içindeki kural sağdan sola doğru da işler.
:::

::: pitfall pit:exp-multiply-bases ($2^3 \cdot 2^4$, $4^7$'ye eşit midir?)
Hayır. $a^m \cdot a^n = a^{m+n}$ kuralında taban aynı kalır: $2^3 \cdot 2^4 = 2^7 = 128$, oysa $4^7 = 16\,384$. Ayrıca üsler toplanır, çarpılmaz: $2^3 \cdot 2^4$, $2^{12}$ değildir. Üsler yalnızca kuvvetin kuvvetinde çarpılır, örneğin $\left(2^3\right)^4 = 2^{12}$.
:::

## Bölümler

Tabanları aynı olan kuvvetleri bölmek için ortak çarpanları sadeleştiririz.

::: proposition prop:exp-quotient (Tabanları aynı olan kuvvetlerin bölümü)
$a \ne 0$ olsun ve $m > n \ge 1$ doğal sayılar olsun. O zaman
$$ \frac{a^m}{a^n} = a^{m-n}. $$
:::

::: proof
$m > n$ olduğundan $m - n$, $m - n \ge 1$ olan bir doğal sayıdır. @prop:exp-product gereği $a^{m-n} \cdot a^n = a^{(m-n)+n} = a^m$ olur. $a \ne 0$ olduğundan $a^n \ne 0$ da olur, çünkü 0'dan farklı sayıların çarpımı 0'dan farklıdır. Bu yüzden $a^{m-n} \cdot a^n = a^m$ eşitliğinin iki yanını $a^n$'ye bölebiliriz ve $a^{m-n} = \frac{a^m}{a^n}$ elde ederiz.
:::

İspat çarpanları saymaz ama @fig:exp-quotient aynı şeyi bir sayım olarak gösterir: paydadaki $n$ tane $a$ çarpanını paydaki $n$ çarpanla sadeleştiririz ve $m - n$ çarpan kalır.

::: figure fig:exp-quotient {fig=s15-exp-quotient width=0.8}
$\frac{2^5}{2^3}$ bölümü. Paydadaki 3 tane 2 çarpanının her biri paydaki bir 2 çarpanını sadeleştirir ve $5 - 3 = 2$ çarpan kalır: $\frac{2^5}{2^3} = 2^2$.
:::

::: proposition prop:exp-quotient-base (Bölümün kuvveti)
$b \ne 0$ olsun ve $n \ge 1$ bir doğal sayı olsun. O zaman
$$ \left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}. $$
:::

::: proof
$\left(\frac{a}{b}\right)^n$ kuvveti, $n$ tane $\frac{a}{b}$ kesrinin çarpımıdır. Kesirleri çarpmak için payları çarparız ve paydaları çarparız. Paylar $n$ tane $a$ çarpanı verir, bu da $a^n$'dir. Paydalar $n$ tane $b$ çarpanı verir, bu da $b^n$'dir. Böylece çarpım $\frac{a^n}{b^n}$ olur.
:::

::: example ex:exp-quotients
(a) $\frac{7^9}{7^7} = 7^2 = 49$.

(b) $x \ne 0$ için $\frac{x^{10}}{x^4} = x^6$.

(c) $\left(\frac{2}{5}\right)^3 = \frac{2^3}{5^3} = \frac{8}{125}$.

(d) $a, b \ne 0$ için $\frac{12 a^5 b^3}{4 a^2 b} = \frac{12}{4} \cdot \frac{a^5}{a^2} \cdot \frac{b^3}{b} = 3 a^3 b^2$.
:::

## Beş kural bir arada

Beş kuralı bir araya toplayalım. $m, n \ge 1$ olan doğal sayılar için:

| Kural | Ad | Koşul |
| --- | --- | --- |
| $a^m a^n = a^{m+n}$ | kuvvetlerin çarpımı | yok |
| $\left(a^m\right)^n = a^{mn}$ | kuvvetin kuvveti | yok |
| $(ab)^n = a^n b^n$ | çarpımın kuvveti | yok |
| $\frac{a^m}{a^n} = a^{m-n}$ | kuvvetlerin bölümü | $a \ne 0$, $m > n$ |
| $\left(\frac{a}{b}\right)^n = \frac{a^n}{b^n}$ | bölümün kuvveti | $b \ne 0$ |

Kuvvetlerle yapılan bir hesabın her adımı bu kurallardan birini kullanır. Sadeleştirirken, en azından ilk birkaç alıştırmada, kullandığınız kuralı yazın. Sonraki ispatta gerekçeleri ikinci bir sütuna yazıyoruz.

::: example ex:exp-two-column
$x \ne 0$ için $\frac{\left(2x^3\right)^2 \cdot x}{4x^5}$ ifadesini sadeleştirin.

| Adım | Gerekçe |
| --- | --- |
| $\left(2x^3\right)^2 = 2^2 \left(x^3\right)^2$ | çarpımın kuvveti |
| $= 4x^6$ | kuvvetin kuvveti, $3 \cdot 2 = 6$ |
| $4x^6 \cdot x = 4x^7$ | kuvvetlerin çarpımı, $x = x^1$ |
| $\frac{4x^7}{4x^5} = \frac{4}{4} \cdot \frac{x^7}{x^5} = x^2$ | kuvvetlerin bölümü, $7 - 5 = 2$ |

Böylece ifade, $x \ne 0$ olan her $x$ için $x^2$'ye eşittir.
:::

## İki yanlış kural

Hiçbir üs kuralı toplamlarla ilgili değildir. İşte kural gibi görünen iki yanlış kural.

::: pitfall pit:exp-sum-power ($(a + b)^2$, $a^2 + b^2$'ye eşit midir?)
Hayır. $(ab)^2 = a^2 b^2$ kuralı bir çarpımla ilgilidir. Toplam için yanlıştır: $a = 3$ ve $b = 4$ ile $(3 + 4)^2 = 49$ buluruz, ama $3^2 + 4^2 = 25$'tir. Bölüm 4, $(a + b)^2 = a^2 + 2ab + b^2$ olduğunu gösterir. Bir kuralın yanlış olduğunu göstermek için sayılarla tek bir örnek yeter. Böyle bir örneğe karşı örnek denir.
:::

::: pitfall pit:exp-sum-same-base ($2^3 + 2^4$, $2^7$'ye eşit midir?)
Hayır. $a^m a^n = a^{m+n}$ kuralı bir çarpımla ilgilidir. Burada $2^3 + 2^4 = 8 + 16 = 24$'tür ve $2^7 = 128$'dir. Doğru olan, dağılma özelliği gereği $2^3 + 2^4 = 2^3 + 2^3 \cdot 2 = 2^3(1 + 2) = 3 \cdot 2^3$ eşitliğidir.
:::

::: example ex:exp-sum-power-of-two
$n \ge 1$ olan her $n$ doğal sayısı için $2^n + 2^n = 2^{n+1}$ olduğunu gösterin. Dağılma özelliğine göre $2^n + 2^n = 2 \cdot 2^n$ olur. $2 = 2^1$ alınarak @prop:exp-product gereği bu, $2^{n+1}$'dir. Böylece $2^{10} + 2^{10} = 2^{11}$ olur. Burada kuvvetlerin toplamı bir kuvvettir, ama bunun tek nedeni iki kuvvetin eşit olmasıdır.
:::

::: check chk:exp-laws
1. Tek bir kuvvet olarak yazın: $a^4 \cdot a^6$, $\left(b^5\right)^3$, $\frac{c^{12}}{c^{4}}$ ($c \ne 0$ iken) ve $3^5 \cdot 3$.
2. $(-2a^3)^3$ ve $\left(\frac{x^2}{3}\right)^2$ ifadelerini sadeleştirin.
3. $5^7 \cdot 2^7 = 10^7$ olduğunu hangi kural söyler?
4. $3^2 + 3^2 + 3^2 = 3^3$ doğru mu? $3^2 + 3^2 = 3^4$ doğru mu?
:::
