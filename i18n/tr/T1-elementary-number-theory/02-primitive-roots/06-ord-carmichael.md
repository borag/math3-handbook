---
title: Carmichael fonksiyonu
source: content/T1-elementary-number-theory/02-primitive-roots/06-ord-carmichael.md
source_hash: "489e0102"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

15 modülünde ilkel kök yoktur ve $\varphi(15) = 8$ olduğu hâlde her tersinir eleman için $a^4 \equiv 1$ olur. İlkel kökü olmayan modüller için Euler'in üssü fazla büyüktür. En iyi üssün bir adı vardır.

::: definition def:ord-carmichael (Carmichael fonksiyonu)
$n \geq 2$ olsun. $n$ modülündeki her $a$ tersinir elemanı için $a^e \equiv 1 \pmod n$ olacak biçimdeki en küçük $e \geq 1$ sayısı $\lambda_C(n)$ ile gösterilir; $\lambda_C$'ye **Carmichael fonksiyonu** (Carmichael function) denir.
:::

::: lean def:ord-carmichael
:::

Çoğu kitap $\lambda(n)$ yazar. Bu cilt $\lambda_C(n)$ yazar, çünkü Bölüm 5, $\lambda(n)$'yi Liouville fonksiyonu için kullanır. @prop:ord-divides gereğince, ancak ve ancak her mertebe $e$'yi bölüyorsa her tersinir eleman için $a^e \equiv 1$ olur. Böylece $\lambda_C(n)$, tersinir elemanların mertebelerinin en küçük ortak katıdır ve $\varphi(n)$'yi böler.

::: proposition prop:ord-carmichael-formula (Carmichael fonksiyonunun hesaplanması)
1. Tek sayı olan bir $p$ asalı ve $k \geq 1$ için $\lambda_C(p^k) = \varphi(p^k) = p^{k-1}(p - 1)$ olur. Ayrıca $\lambda_C(2) = 1$, $\lambda_C(4) = 2$ ve $k \geq 3$ için $\lambda_C(2^k) = 2^{k-2}$ olur.
2. $\gcd(m, n) = 1$ ise $\lambda_C(mn) = \operatorname{lcm}(\lambda_C(m), \lambda_C(n))$ olur.
3. $n$ modülünde mertebesi $\lambda_C(n)$ olan bir tersinir eleman vardır.

Demek ki ancak ve ancak $n$'nin bir ilkel kökü varsa $\lambda_C(n) = \varphi(n)$ olur.
:::

::: proof
1. $n$'nin bir ilkel kökü varsa, onun mertebesi olan $\varphi(n)$ mertebelerden biridir, dolayısıyla $\lambda_C(n) = \varphi(n)$ olur. $k \geq 3$ için $2^k$ modülünde her tersinir eleman için $a^{2^{k-2}} \equiv 1$ olur ve @prop:ord-two-power gereğince 5'in mertebesi $2^{k-2}$'dir.
2. @thm:zn-crt-map gereğince, $mn$ modülündeki tersinir elemanlar, $m$ modülünde bir tersinir eleman ile $n$ modülünde bir tersinir elemandan oluşan ikililere karşılık gelir. Bir $a$ tersinir elemanı için ancak ve ancak $a^e \equiv 1$ denkliği hem $m$ hem $n$ modülünde sağlanıyorsa $a^e \equiv 1 \pmod{mn}$ olur. Böylece ancak ve ancak $\lambda_C(m) \mid e$ ve $\lambda_C(n) \mid e$ ise $mn$ modülündeki bütün tersinir elemanlar için $a^e \equiv 1$ olur.
3. $q_i$ sayıları ikişer ikişer aralarında asal olan asal kuvvetleri olmak üzere $n = q_1 \cdots q_r$ yazın. Madde 1 gereğince her $q_i$ için mertebesi $\lambda_C(q_i)$ olan bir $g_i$ tersinir elemanı vardır. Çin kalan teoremi gereğince öyle bir $a$ vardır ki her $i$ için $a \equiv g_i \pmod{q_i}$ olur. $a$'nın $n$ modülündeki mertebesi, $q_i$ modüllerindeki mertebelerinin en küçük ortak katıdır. Madde 2 gereğince bu, $\lambda_C(n)$'dir.

Son iddia madde 3'ten çıkar: $\lambda_C(n) = \varphi(n)$ olması, mertebesi $\varphi(n)$ olan bir tersinir elemanın var olduğunu söyler.
:::

Bazı değerler:

$$
\begin{array}{c|ccccccccc} n & 8 & 12 & 15 & 16 & 20 & 24 & 65 & 105 & 561 \\ \hline \varphi(n) & 4 & 4 & 8 & 8 & 8 & 8 & 48 & 48 & 320 \\ \lambda_C(n) & 2 & 2 & 4 & 4 & 4 & 2 & 12 & 12 & 80 \end{array}
$$

$561 = 3 \cdot 11 \cdot 17$ için $\lambda_C(561) = \operatorname{lcm}(2, 10, 16) = 80$ olur. 80, $560$'ı böldüğü için her tersinir eleman için $a^{560} \equiv 1 \pmod{561}$ olur; sanki 561 bir asalmış gibi. Carmichael bu sayıyı 1910'da buldu; Bölüm 11, Fermat testini yanıltan bu tür sayıları inceler. 24 modülünde $\lambda_C(24) = 2$ olduğu için her tersinir eleman kendi tersidir.

Carmichael fonksiyonu RSA için de en iyi üssü verir. $n = pq$ ve $ed \equiv 1 \pmod{\lambda_C(n)}$ ise her $m$ tersinir elemanı için $(m^e)^d \equiv m$ olur, çünkü $m^{ed} = m \cdot (m^{\lambda_C(n)})^t \equiv m$. Burada $\lambda_C(pq) = \operatorname{lcm}(p - 1, q - 1)$ olur ve bu, $\varphi(pq) = (p - 1)(q - 1)$'den küçüktür, çünkü iki çarpan da çifttir.

::: check chk:ord-carmichael
1. $\lambda_C(100)$ ve $\lambda_C(1001)$ değerlerini hesaplayın; burada $1001 = 7 \cdot 11 \cdot 13$.
2. 15 modülünde mertebesi 4 olan bir tersinir eleman bulun.
3. 65 ile aralarında asal her $a$ için $a^{12} \equiv 1 \pmod{65}$ olduğunu gösterin.
:::
