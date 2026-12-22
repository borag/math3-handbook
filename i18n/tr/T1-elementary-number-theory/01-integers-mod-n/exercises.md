---
title: Alıştırmalar
source: content/T1-elementary-number-theory/01-integers-mod-n/exercises.md
source_hash: "5727dbd2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:zn-inverses {level=1}
Şu sınıfların tersini bulun ya da tersi olmadığını gösterin: 31 modülünde $7$, 26 modülünde $11$, 40 modülünde $9$ ve 30 modülünde $12$.
:::

::: exercise exr:zn-solve-linear {level=1}
1. $5x \equiv 3 \pmod{17}$, $12x \equiv 18 \pmod{30}$ ve $14x \equiv 9 \pmod{21}$ denkliklerini çözün.
2. $ab \equiv ac \pmod n$ denkliğinin ancak ve ancak $b \equiv c \pmod{n/\gcd(a, n)}$ ise sağlandığını gösterin.
:::

::: exercise exr:zn-small-tables {level=1}
$\mathbb{Z}/5\mathbb{Z}$ ve $\mathbb{Z}/6\mathbb{Z}$'nin çarpım tablolarını yazın. Tersinir elemanları ve sıfır bölenleri işaretleyin ve her tersinir elemanın tersini verin.
:::

::: exercise exr:zn-residue-systems {level=1}
Aşağıdaki kümelerden hangileri 7 modülünde bir tam kalan sistemidir? Her biri için bir gerekçe verin.

1. $\{0, 8, 16, 24, 32, 40, 48\}$.
2. $\{1^2, 2^2, 3^2, 4^2, 5^2, 6^2, 7^2\}$.
3. $\{-3, -2, -1, 0, 1, 2, 3\}$.
:::

::: exercise exr:zn-crt-noncoprime {level=2}
Her sistemi çözün ya da çözümünün olmadığını gösterin.

1. $x \equiv 5 \pmod{12}$, $x \equiv 11 \pmod{18}$.
2. $x \equiv 3 \pmod{10}$, $x \equiv 8 \pmod{15}$.
3. $x \equiv 1 \pmod 6$, $x \equiv 2 \pmod 4$.
:::

::: exercise exr:zn-square-roots-of-one {level=2}
$N(n)$, $x^2 \equiv 1 \pmod n$ denkliğinin köklerinin sayısı olsun.

1. Tek sayı olan bir $p$ asalı ve $k \geq 1$ için $N(p^k) = 2$ olduğunu gösterin.
2. $N(2) = 1$, $N(4) = 2$ ve $k \geq 3$ için $N(2^k) = 4$ olduğunu gösterin.
3. $N(n)$ için bir formül verin ve onu @fig:zn-root-counts içindeki resimle karşılaştırın.
:::

::: exercise exr:zn-wilson-13 {level=2}
Bilgisayar kullanmadan $10! \bmod 11$, $12! \bmod 13$ ve $11! \bmod 13$ değerlerini bulun. Son ikisi için @fig:zn-wilson-pairs içindeki resimdeki ikilileri kullanın.
:::

::: exercise exr:zn-half-factorial {level=2}
$p$ tek sayı olan bir asal ve $h = (p - 1)/2$ olsun. $(p - 1)!$ içinde $k$ ile $p - k$'yi eşleştirerek $(h!)^2 \equiv (-1)^{(p+1)/2} \pmod p$ olduğunu gösterin. Buradan $p \equiv 1 \pmod 4$ ise $x^2 \equiv -1 \pmod p$ denkliğinin bir kökü olduğu sonucunu çıkarın ve $p = 13$ için bir kök bulun.
:::

::: exercise exr:zn-many-roots {level=2}
1. Derecesi 2 olduğu hâlde $x^2 \equiv x \pmod 6$ denkliğinin dört kökü olduğunu gösterin.
2. 4 modülünde her sınıfı kök olan, 2. dereceden bir polinom bulun. Bu neden @thm:zn-lagrange ile çelişmez?
:::

::: exercise exr:zn-idempotents {level=2}
$e^2 = e$ ise bir $e$ sınıfına idempotent denir. 10, 12 ve 30 modülündeki bütün idempotentleri bulun. @prop:zn-root-count yardımıyla, $n$'nin $r$ farklı asal çarpanı varsa idempotentlerin sayısının $2^r$ olduğunu gösterin.
:::

::: exercise exr:zn-power-chain {level=2}
1. @alg:zn-power-mod algoritmasının $e = 23$ ve $e = 1000$ için yaptığı kare almaları ve çarpmaları sayın.
2. Bir üs zinciriyle $x^{23}$'ü altı çarpımla hesaplayın.
3. $3^{2002} \bmod 100$ değerini elle hesaplayın: önce Euler teoremiyle, sonra ardışık kare almayla.
:::

::: exercise exr:zn-hensel-singular {level=3}
$x^3 \equiv 1$ denkliğinin 3, 9 ve 27 modülündeki bütün köklerini bulun. 3 modülündeki kökün neden, @thm:zn-hensel teoreminin basit bir kök için vereceği gibi 9 modülünde tek bir köke yükselmediğini türev yardımıyla açıklayın.
:::

::: exercise exr:zn-wolstenholme {level=3}
$p \geq 5$ bir asal olsun. Şu toplamın payının $p^2$ ile bölünebildiğini gösterin:
$$ 1 + \frac{1}{2} + \frac{1}{3} + \dots + \frac{1}{p - 1} $$
Bu sonuç Wolstenholme teoremidir.
:::

::: exercise exr:zn-product-of-units {level=3}
$n \geq 3$ olsun. $n$ modülündeki bütün tersinir elemanların çarpımının, $x^2 \equiv 1 \pmod n$ denkliğinin köklerinin çarpımına denk olduğunu gösterin. İkisini de $n = 15$ ve $n = 18$ için hesaplayın.
:::

::: exercise exr:zn-gauss-product {level=4 source=gauss1801}
Gauss, *Disquisitiones* kitabında bir $n \geq 3$ modülündeki bütün tersinir elemanların çarpımının, tek sayı olan bir $p$ asalı için $n$ sayısı 4, $p^k$ ya da $2p^k$ ise $-1$, aksi hâlde $+1$ olduğunu ispatladı. Bunu @exr:zn-product-of-units ve @exr:zn-square-roots-of-one alıştırmaları yardımıyla ispatlayın.
:::

::: exercise exr:zn-wilson-history {level=4 source=weil1984}
Edward Waring, Wilson teoremini 1770'te ispatsız yayımladı, Lagrange ise 1771'de ispatladı. Lagrange'ın ispatı $(x + 1)(x + 2) \cdots (x + p - 1)$ polinomunun katsayılarını $x^{p-1} - 1$ polinomunun katsayılarıyla karşılaştırıyordu. $1, 2, \dots, p - 1$ sayılarının elemanter simetrik toplamları $e_j$ için $1 \leq j \leq p - 2$ olduğunda $e_j \equiv 0 \pmod p$ olduğunu gösterin ve $e_{p-1} = (p - 1)!$ eşitliğinden Wilson teoremini çıkarın.
:::

::: exercise exr:zn-roots-compute {level=2 compute=true}
Bütün $n \leq 200$ ve bütün $a$ için $x^2 \equiv a \pmod n$ denkliğinin köklerini sayan bir program yazın. @prop:zn-root-count yardımıyla her sayıyı asal kuvvetleri modülündeki sayılardan hesaplayın ve doğrudan bir sayımla karşılaştırın. Hangi $n$ için $x^2 \equiv 1$ denkliğinin en çok kökü vardır? Hangi $(n, a)$ ikilisi en çok kök verir?
:::
