---
title: Çarpan teoremi
source: content/S17-functions-and-graphs/08-remainder-factor/02-rft-factor.md
source_hash: "30477c95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki $p(x) = x^3 - 4x^2 + x + 6$ polinomunun 2'deki değeri 0'dır: $p(2) = 8 - 16 + 2 + 6 = 0$. Kalan teoremine göre $p$'nin $x - 2$'ye bölümünden kalan 0'dır, yani $x - 2$, $p$'nin bir çarpanıdır. $x - 2$'ye Horner yöntemiyle bölmek alt satır olarak $1, -2, -3, 0$ değerlerini verir, dolayısıyla
$$ x^3 - 4x^2 + x + 6 = (x - 2)\left(x^2 - 2x - 3\right) = (x - 2)(x - 3)(x + 1). $$
Bir kök, birinci dereceden bir çarpan verdi ve geriye çarpanlarına ayırabildiğimiz ikinci dereceden bir ifade kaldı. Bu kısımda her kökün bu biçimde bir çarpan verdiğini ve her $x - a$ çarpanının bir kök verdiğini ispatlayacağız.

## Teorem

Bölüm 7'den hatırlayın: bir $q$ polinomu için $p = d\,q$ ise $d$, $p$'nin bir *çarpanı*dır (@def:pdiv-quotient). Başka bir deyişle $p$'nin $d$'ye bölümünden kalan 0'dır.

::: theorem thm:rft-factor (Çarpan teoremi)
$p$ bir polinom ve $a$ bir sayı olsun. O zaman $x - a$, ancak ve ancak $p(a) = 0$ ise, yani $a$, $p$'nin bir kökü ise $p$'nin bir çarpanıdır. Bu ifadeye **çarpan teoremi** denir.
:::

::: proof
İki yön vardır.

$x - a$'nın $p$'nin bir çarpanı olduğunu varsayalım, yani bir $q$ polinomu için $p(x) = (x - a)\,q(x)$ olsun. $x = a$ yazarız: $p(a) = (a - a)\,q(a) = 0$. Demek ki $a$ bir köktür.

Şimdi $p(a) = 0$ olduğunu varsayalım. Kalan teoremine (@thm:rft-remainder) göre $p(x) = (x - a)\,q(x) + p(a) = (x - a)\,q(x)$. Demek ki $x - a$, $p$'nin bir çarpanıdır.
:::

Teorem, bir polinoma bakmanın iki yolunu birleştirir. Kök, bir değerle ilgilidir: $p(a) = 0$'dır ve grafik $a$ noktasında $x$ eksenini keser ya da ona değer. Çarpan ise ifadenin yazılışıyla ilgilidir: $p$ bir çarpım olarak yazılır. $p$'nin her kökü bir çarpan verir ve her $x - a$ çarpanı bir kök verir.

$a \ne 0$ olmak üzere $ax - b$ çarpanı için teorem aynı sonucu verir: $ax - b$, ancak ve ancak $p\left(\frac{b}{a}\right) = 0$ ise $p$'nin bir çarpanıdır. Nedeni $ax - b = a\left(x - \frac{b}{a}\right)$ eşitliğidir; bu yüzden iki bölenin katları aynıdır.

## Köklerle çarpanlarına ayırma

Çarpan teoremi, bir polinomu çarpanlarına ayırmak için bir yöntem verir. Bir $a$ kökü tahmin edin, $p(a) = 0$ olduğunu kontrol edin ve $x - a$'ya bölün. Bölümün derecesi daha küçüktür ve işlemi yineleriz. Köklerin nerede aranacağını Bölüm 9 gösterir. Burada küçük tam sayıları deneriz.

::: example ex:rft-factor-cubic
$p(x) = x^3 - 6x^2 + 11x - 6$ polinomunu çarpanlarına ayırın. $x = 1$ deneyin: $p(1) = 1 - 6 + 11 - 6 = 0$. Demek ki $x - 1$ bir çarpandır. $x - 1$'e Horner yöntemiyle bölmek alt satır olarak $1, -5, 6, 0$ değerlerini verir, dolayısıyla
$$ p(x) = (x - 1)\left(x^2 - 5x + 6\right) = (x - 1)(x - 2)(x - 3). $$
@fig:rft-cubic-factors grafiği gösteriyor. Grafik $x$ eksenini 1, 2 ve 3'te keser ve bu köklerin her biri bir çarpan verir.
:::

::: figure fig:rft-cubic-factors {fig=s17-rft-cubic-factors width=0.8}
$y = x^3 - 6x^2 + 11x - 6$ grafiği. Her $a$ kökü $x - a$ çarpanını verir ve üç çarpan $(x - 1)(x - 2)(x - 3)$ ifadesini verir.
:::

Bölme uzun olduğunda da teorem, bir polinomun bir çarpanı olduğunu gösterebilir.

::: example ex:rft-powers
(a) Her $n \ge 1$ doğal sayısı ve her $a$ sayısı için $x^n - a^n$ polinomunun bir kökü $a$'dır. Demek ki $x - a$, $x^n - a^n$'nin bir çarpanıdır. $a = 1$ için bu, $x^n - 1$ polinomudur (@fig:rft-powers (a)) ve şu eşitlik sağlanır:
$$ x^n - 1 = (x - 1)\left(x^{n-1} + x^{n-2} + \cdots + x + 1\right). $$
(b) $n$ tek sayı olsun. O zaman $(-1)^n = -1$ olduğundan $x^n + 1$ polinomunun bir kökü $-1$'dir ve $x + 1$, $x^n + 1$'in bir çarpanıdır. Örneğin $x^3 + 1 = (x + 1)\left(x^2 - x + 1\right)$. $n$ çift ise $-1$'deki değer 2'dir ve $x + 1$ bir çarpan değildir (@fig:rft-powers (b)).
:::

::: figure fig:rft-powers {fig=s17-rft-powers width=1}
(a) $n = 2, 3, 4, 5$ için $y = x^n - 1$ grafiklerinin hepsi $(1, 0)$ noktasından geçer, dolayısıyla $x - 1$ her birinin çarpanıdır. (b) $y = x^n + 1$ grafikleri: tek $n$ için $(-1, 0)$ noktasından geçerler, çift $n$ için $x$ ekseninin yukarısında kalırlar.
:::

\(a) maddesindeki formülü çarparak kontrol ederiz. $(x - 1)\left(x^{n-1} + \cdots + x + 1\right)$ çarpımı $\left(x^n + x^{n-1} + \cdots + x\right) - \left(x^{n-1} + \cdots + x + 1\right)$ olur ve $x^n - 1$ dışında bütün terimler birbirini götürür.

## Birkaç kök

$p$'nin $a$ ve $b$ gibi iki farklı kökü varsa $x - a$ ve $x - b$ ikisi de çarpandır. Çarpımları da bir çarpan mıdır? Evet. $p(x) = (x - a)\,q(x)$ yazın. $b$'de $0 = p(b) = (b - a)\,q(b)$ buluruz ve $b - a \ne 0$ olduğundan $q(b) = 0$ olur. Demek ki $b$, $q$'nun bir köküdür ve $q(x) = (x - b)\,s(x)$ olur. O zaman $p(x) = (x - a)(x - b)\,s(x)$ elde ederiz. Aynı adım istediğimiz sayıda kök için işler.

::: corollary cor:rft-distinct-roots (Farklı kökler çarpanların çarpımını verir)
$a_1, a_2, \ldots, a_k$ bir $p$ polinomunun farklı kökleri olsun. O zaman şu eşitliği sağlayan bir $s$ polinomu vardır:
$$ p(x) = (x - a_1)(x - a_2) \cdots (x - a_k)\,s(x). $$
:::

::: proof
$k$ üzerinden tümevarım kullanırız. $k = 1$ için bu, çarpan teoremidir (@thm:rft-factor).

İfadenin $k - 1$ farklı kök için doğru olduğunu varsayalım. O zaman bir $t$ polinomu için $p(x) = (x - a_1) \cdots (x - a_{k-1})\,t(x)$ olur. $x = a_k$ yazın. $p(a_k) = 0$ olduğundan şunu buluruz:
$$ (a_k - a_1)(a_k - a_2) \cdots (a_k - a_{k-1})\,t(a_k) = 0. $$
Kökler farklıdır, bu yüzden $i < k$ için her $a_k - a_i$ sayısı 0'dan farklıdır. Sıfır çarpım özelliğini (@thm:zp-zero-product) tekrar tekrar uygularsak $t(a_k) = 0$ buluruz. Çarpan teoremine göre bir $s$ polinomu için $t(x) = (x - a_k)\,s(x)$ olur. Demek ki $p(x) = (x - a_1) \cdots (x - a_k)\,s(x)$.
:::

Sonuç 8.11 içindeki kökler birbirinden farklı olmalıdır. $x^2 - 1$ polinomunun bir kökü 1'dir ama $(x - 1)(x - 1)$ onun bir çarpanı değildir: $x^2 - 1 = (x - 1)(x + 1)$. Bölüm 10, $(x - 1)^2(x + 1)$ polinomunun 1 kökü gibi, $(x - a)^2$ çarpanından gelen $a$ köklerini inceler.

::: example ex:rft-build
Kökleri 1, 2 ve $-3$ olan ve 0'daki değeri 12 olan üçüncü dereceden bir polinom bulun. Sonuca göre böyle bir polinom $(x - 1)(x - 2)(x + 3)\,s(x)$ biçimindedir ve derecenin 3 olması $s$'nin bir $c$ sayısı olmasını gerektirir. 0'daki değer $(-1)(-2)(3)\,c = 6c$ olur, dolayısıyla $c = 2$. Polinom $2(x - 1)(x - 2)(x + 3)$'tür.
:::

## Birinci dereceden çarpanı olmayan polinomlar

Çarpan teoremi yalnızca birinci dereceden çarpanları bulur. Gerçek kökü olmayan bir polinomun $x - a$ çarpanı yoktur ama yine de daha yüksek dereceden çarpanları olabilir.

::: example ex:rft-no-linear
Yöntem burada işe yaramaz. $x^2 + 1$ polinomu her $x$ sayısı için pozitiftir, dolayısıyla kökü yoktur. Çarpan teoremine göre $x - a$ çarpanı da yoktur ve yöntem hiçbir şey bulamaz.

$x^4 + 4$ polinomunun da kökü yoktur, çünkü $x^4 + 4 \ge 4$. Ama o, iki ikinci dereceden polinomun çarpımıdır:
$$ x^4 + 4 = \left(x^4 + 4x^2 + 4\right) - 4x^2 = \left(x^2 + 2\right)^2 - (2x)^2 = \left(x^2 + 2x + 2\right)\left(x^2 - 2x + 2\right). $$
Demek ki “kök yok”, “birinci dereceden çarpan yok” demektir. “Hiç çarpan yok” demek değildir.
:::

::: pitfall pit:rft-root-sign
$-3$ kökü $x + 3$ çarpanını verir, $x - 3$'ü değil: çarpan, $a = -3$ için $x - a$'dır ve $x - (-3) = x + 3$. Bir kontrol işe yarar: kökü çarpanınızda yerine koyun, 0 bulmalısınız. Burada $-3 + 3 = 0$ ama $-3 - 3 \ne 0$.
:::

::: check chk:rft-factor
1. $x - 2$, $x^3 - 3x^2 + 4$'ün bir çarpanı mıdır? $x + 1$ bir çarpan mıdır?
2. $x^3 - 7x + 6$ polinomunu çarpanlarına ayırın. İpucu: $x = 1$ deneyin.
3. Hangi $k$ sayıları için $x - 1$, $x^3 + kx^2 + kx - 6$ polinomunun bir çarpanıdır?
4. Bir $p$ polinomu için $p(3) = 0$ ve $p(-1) = 0$ olsun. İkinci dereceden hangi polinom $p$'nin bir çarpanıdır?
:::
