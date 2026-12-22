---
title: Alıştırmalar
source: content/T1-elementary-number-theory/02-primitive-roots/exercises.md
source_hash: "47ccd296"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ord-by-hand {level=1}
17 modülünde 2, 3 ve 5'in mertebelerini, 20 modülünde de 3 ve 7'nin mertebelerini bulun. @prop:ord-divides önermesini kullanarak yalnızca üsleri $\varphi(n)$'yi bölen kuvvetleri hesaplayın.
:::

::: exercise exr:ord-find-roots {level=1}
13, 17 ve 25 modüllerinin her birinde bütün ilkel kökleri bulun. Her modül için, sayılarının $\varphi(\varphi(n))$ olduğunu kontrol edin.
:::

::: exercise exr:ord-small-periods {level=1}
$1/7$, $1/13$ ve $1/17$ için ondalık periyotları bulun. $2/7, 3/7, \dots, 6/7$ kesirlerinin ondalık açılımlarını yazın ve bunların neden aynı altı rakamı aynı döngüsel sırayla kullandığını açıklayın.
:::

::: exercise exr:ord-index-solve {level=1}
@fig:ord-index-table içindeki, 13 modülünde 2 tabanına göre indeksleri kullanarak $x^2 \equiv 10 \pmod{13}$ ve $5^x \equiv 8 \pmod{13}$ denkliklerini çözün.
:::

::: exercise exr:ord-product-roots {level=2}
$p > 3$ bir asal olsun. $p$ modülündeki ilkel köklerden $1, \dots, p - 1$ arasında olanların hepsinin çarpımının $\equiv 1 \pmod p$ olduğunu gösterin. $p = 3$ için ne olur?
:::

::: exercise exr:ord-inverse-order {level=2}
$n \geq 3$ ve $\gcd(a, n) = 1$ olsun. $\operatorname{ord}_n(n - 1) = 2$ ve $\operatorname{ord}_n(a^{-1}) = \operatorname{ord}_n(a)$ olduğunu gösterin. $\operatorname{ord}_n(a)$ tek sayı ise $\operatorname{ord}_n(-a)$ kaçtır?
:::

::: exercise exr:ord-fifth-powers {level=2}
@thm:ord-power-residue teoremini kullanarak $x^5 \equiv 3 \pmod{11}$ denkliğinin çözümü olmadığını ve $x^3 \equiv 3 \pmod{11}$ denkliğinin tek bir çözümü olduğunu gösterin. Bu çözümü bulun. 11 modülündeki sınıflardan kaçı bir tersinir elemanın beşinci kuvvetidir?
:::

::: exercise exr:ord-fermat-primes {level=2}
$m \geq 1$ olmak üzere $p = 2^{2^m} + 1$ bir asal olsun. $p$ modülünde bir tersinir elemanın ancak ve ancak $p$ modülünde bir kare değilse ilkel kök olduğunu gösterin ve ilkel köklerin sayısını bulun. 3'ün 17 modülünde bir ilkel kök olduğunu kontrol edin. (Bölüm 4, 3'ün böyle her asal modülünde bir ilkel kök olduğunu gösterir.)
:::

::: exercise exr:ord-order-crt {level=2}
$\gcd(m, n) = 1$ ve $\gcd(a, mn) = 1$ olsun. $\operatorname{ord}_{mn}(a) = \operatorname{lcm}(\operatorname{ord}_m(a), \operatorname{ord}_n(a))$ olduğunu gösterin. $\operatorname{ord}_{91}(2)$ ve $\operatorname{ord}_{143}(3)$ değerlerini bulun.
:::

::: exercise exr:ord-safe-prime {level=3}
$p$ ve $q = 2p + 1$ tek sayı olan asallar olsun. $1 < a < q - 1$ koşulunu sağlayan her $a$'nın $q$ modülündeki mertebesinin $p$ ya da $2p$ olduğunu ve $a$ ile $-a$'dan tek birinin $q$ modülünde ilkel kök olduğunu gösterin. Bunu $q = 23$ ve $a = 5$ için kontrol edin.
:::

::: exercise exr:ord-power-sums {level=3}
$p$ bir asal ve $k \geq 1$ olsun. Şunu gösterin:
$$
1^k + 2^k + \dots + (p - 1)^k \equiv \begin{cases} -1 \pmod p & \text{eğer } (p - 1) \mid k, \\ 0 \pmod p & \text{diğer durumlarda.} \end{cases}
$$
:::

::: exercise exr:ord-universal-exponent {level=3}
1. Her $n \geq 2$ için $\lambda_C(n) \mid \varphi(n)$ olduğunu ve $n \geq 3$ için $\lambda_C(n)$'nin çift olduğunu gösterin.
2. Ancak ve ancak $n$; 3, 4, 6, 8, 12 ya da 24 ise $\lambda_C(n) = 2$ olduğunu gösterin. Buna göre $n \geq 2$ için, ancak ve ancak $n \mid 24$ ise her $a$ tersinir elemanı için $a^2 \equiv 1 \pmod n$ olur.
:::

::: exercise exr:ord-midy {level=3}
1. $\gcd(n, 10) = 1$ ve $\gcd(a, n) = 1$ olsun. $a/n$ kesrinin ondalık periyodunun $\operatorname{ord}_n(10)$ olduğunu gösterin. $1/49$ ve $1/77$ kesirlerinin periyotlarını bulun.
2. $p$, ondalık periyodu $2k$ çift olan bir asal olsun. $10^k \equiv -1 \pmod p$ olduğunu gösterin. Buradan, $1/p$ kesrinin bloğunun iki yarısının toplamının $10^k - 1$ olduğunu çıkarın; nitekim $p = 7$ için $142 + 857 = 999$ olur.
:::

::: exercise exr:ord-hooley {level=4 source=hooley1967}
Hooley, genelleştirilmiş Riemann hipotezi altında, 2'nin ilkel kök olduğu $p \leq x$ asallarının sayısının yaklaşık $A \cdot x/\log x$ olduğunu ispatladı. Burada $A = \prod_q \bigl(1 - \frac{1}{q(q - 1)}\bigr)$ çarpımı bütün $q$ asalları üzerindendir. $A$'yı 1000'in altındaki asallardan hesaplayın ve $10^5$'in altındaki asallar içinde 2'nin ilkel kök olduğu asalların payı olan $\%37.6$ ile karşılaştırın. $q$'ya ait çarpanı açıklayın: $q \mid p - 1$ ise ve 2 bir $q$. kuvvet kalanıysa, 2, $q$ yüzünden $p$ modülünde ilkel kök olamaz.
:::

::: exercise exr:ord-heath-brown {level=4 source=heathbrown1986}
Heath-Brown, Artin sanısının en çok iki asal için geçersiz olabileceğini ispatladı.

1. Buradan 2, 3 ve 5'ten en az birinin sonsuz sayıda asal modülünde ilkel kök olduğunu çıkarın.
2. $p$ tek sayı olan bir asal, $a$ ve $b$ de $p$ modülünde kare olmayan tersinir elemanlar olsun. İndeksleri kullanarak $ab$'nin bir kare olduğunu gösterin. Yani $a$, $b$ ve $ab$'den en çok ikisi $p$ modülünde ilkel köktür.
:::

::: exercise exr:ord-diffie-hellman-paper {level=4 source=diffie1976}
Diffie ve Hellman değişimlerini 1976'da önerdi. $p$ modülünde indeksleri hesaplayabilen bir dinleyicinin anahtarı neden bulabileceğini açıklayın. $p$, $g$, $g^a$ ve $g^b$ değerlerinden $g^{ab}$'yi bulabilen bir dinleyicinin indeksleri de hesaplayıp hesaplayamayacağını kimse bilmiyor. Sonra $p = 101$ ve $g = 2$ ile, $a = 37$ ve $b = 58$ gizli sayılarıyla değişimi yapın.
:::

::: exercise exr:ord-least-roots-compute {level=2 compute=true}
`modarith` paketindeki `PrimitiveRoot` fonksiyonuyla $10^5$'in altındaki her asalın en küçük ilkel kökünü hesaplayın. Bu en küçük ilkel kök hangi asalda en büyüktür? Asalların hangi oranında bu kök 2'dir ve bu oran @sec:ord-decimals kısmındaki $0.3739558$ sabitiyle nasıl karşılaştırılır? Sonra $10^5$'in altındaki asallardan 10'un ilkel kök olduğu asalların oranını hesaplayın.
:::
