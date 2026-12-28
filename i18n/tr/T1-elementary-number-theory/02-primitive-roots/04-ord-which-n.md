---
title: Hangi modüllerin ilkel kökü vardır
source: content/T1-elementary-number-theory/02-primitive-roots/04-ord-which-n.md
source_hash: "e46d27e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:ord-orders-table içindeki resim, 9, 18 ve 2, 4 modüllerinde ilkel kökler olduğunu, 8, 12, 15, 16 ve 20 modüllerinde ise hiç olmadığını gösterir. Bu kısım örüntüyü açıklar. Bir $p$ asalından $p^k$ kuvvetlerine, oradan $2p^k$ sayılarına gideriz. Sonra başka hiçbir modülün ilkel kökü olmadığını gösteririz.

## p'den kuvvetlerine

$p$'den $p^k$'ye geçiş, binom teoremiyle yapılan tek bir hesaba dayanır.

::: proposition prop:ord-lift-step (Bir asal kuvvetinin katının 1 ile toplamını p. kuvvete yükseltmek)
$p$ bir asal, $m \geq 1$ ve $p \nmid u$ olmak üzere $x = 1 + p^m u$ olsun. $p$ tek sayı ise ya da $p = 2$ ve $m \geq 2$ ise $x^p = 1 + p^{m+1} u'$ olur ve $p \nmid u'$ sağlanır.
:::

::: proof
Binom teoremine göre
$$
x^p = 1 + p \cdot p^m u + \binom{p}{2} p^{2m} u^2 + \sum_{i=3}^{p} \binom{p}{i} p^{im} u^i.
$$
İkinci terim $p^{m+1} u$'dur. $p$ tek sayı ise $p$, $\binom{p}{2}$'yi böler. Bu yüzden üçüncü terim $p^{2m+1}$'e bölünür ve $2m + 1 \geq m + 2$'dir. $i \geq 3$ olan terimler $p^{3m}$'e bölünür ve $3m \geq m + 2$'dir. Böylece bir $t$ tam sayısı için $x^p = 1 + p^{m+1}(u + pt)$ olur ve $p \nmid u + pt$'dir. $p = 2$ için toplam $x^2 = 1 + 2^{m+1} u + 2^{2m} u^2 = 1 + 2^{m+1}(u + 2^{m-1} u^2)$ olur. $u$ tek sayı ve $m \geq 2$ ise $u + 2^{m-1} u^2$ tek sayıdır.
:::

::: proposition prop:ord-lift-prime-power (Tek sayı olan asalların kuvvetleri modülünde ilkel kökler)
$p$ tek sayı olan bir asal, $g$ de $p$ modülünde bir ilkel kök olsun.

1. $g^{p-1} \not\equiv 1 \pmod{p^2}$ ise $g$, her $k \geq 1$ için $p^k$ modülünde bir ilkel köktür.
2. $g^{p-1} \equiv 1 \pmod{p^2}$ ise $g + p$, $p$ modülünde bir ilkel köktür ve $(g + p)^{p-1} \not\equiv 1 \pmod{p^2}$ olur.

Yani her $k \geq 1$ için $p^k$'nin bir ilkel kökü vardır.
:::

::: proof
1. $g^{p-1} = 1 + pu$ yazalım. $g^{p-1} \not\equiv 1 \pmod{p^2}$ olduğundan $p \nmid u$'dur. @prop:ord-lift-step sonucunu $j$ kez uygularsak $g^{(p-1)p^j} = 1 + p^{j+1} u_j$ olur ve $p \nmid u_j$'dir. Şimdi $d$, $g$'nin $p^k$ modülündeki mertebesi olsun. $g^d \equiv 1 \pmod{p^k}$ olduğundan $g^d \equiv 1 \pmod p$ olur, yani $p - 1$, $d$'yi böler. Ayrıca $d$, $\varphi(p^k) = p^{k-1}(p - 1)$'i böler. Böylece $d = (p - 1)p^j$ ve $j \leq k - 1$'dir. Ama $g^{(p-1)p^j} \equiv 1 \pmod{p^k}$ olması için $j + 1 \geq k$ gerekir. Yani $j = k - 1$ ve $d = \varphi(p^k)$'dir.
2. Binom teoremine göre $(g + p)^{p-1} \equiv g^{p-1} + (p - 1) g^{p-2} p \equiv 1 - p g^{p-2} \pmod{p^2}$ olur. $p \nmid g$ olduğundan $p g^{p-2} \not\equiv 0 \pmod{p^2}$'dir. $g + p$ sayısının $p$ modülündeki sınıfı $g$'nin sınıfıdır, bu yüzden $p$ modülünde bir ilkel köktür.
:::

::: pitfall pit:ord-lift-fails (p modülünde bir ilkel kök, p'nin karesi modülünde ilkel kök olmayabilir)
Madde 2'deki durum ortaya çıkar ama nadirdir. 10 sayısı 487 modülünde bir ilkel köktür ve ayrıca $10^{486} \equiv 1 \pmod{487^2}$ olur. Yani 10'un $487^2$ modülündeki mertebesi $\varphi(487^2) = 486 \cdot 487$ değil, 486'dır. $10 + 487 = 497$ ise 487'nin her kuvveti modülünde bir ilkel köktür. 2 tabanı için, $10^{15}$'in altındaki asallardan yalnızca 1093 ve 3511 için $2^{p-1} \equiv 1 \pmod{p^2}$ olur.
:::

$2p^k$ için $\varphi(2p^k) = \varphi(p^k)$ olduğuna dikkat edin. $g$, $p^k$ modülünde bir ilkel kök olsun ve $h$, $g$ ile $g + p^k$ sayılarından tek sayı olanı olsun. O zaman $h$, $2p^k$ modülünde bir tersinir elemandır ve $\operatorname{ord}_{2p^k}(h) = \operatorname{lcm}(\operatorname{ord}_2(h), \operatorname{ord}_{p^k}(h)) = \operatorname{lcm}(1, \varphi(p^k)) = \varphi(2p^k)$ olur. Yani $h$, $2p^k$ modülünde bir ilkel köktür. Örneğin 2, 9 modülünde bir ilkel köktür, bu yüzden $2 + 9 = 11$, 18 modülünde bir ilkel köktür.

## 2'nin kuvvetleri

2 modülünde 1 tersinir elemanı, 4 modülünde ise 3 tersinir elemanı bir ilkel köktür. 8'den itibaren hiçbir tersinir eleman ilkel kök değildir.

::: proposition prop:ord-two-power (2'nin bir kuvveti modülünde tersinir elemanlar)
$k \geq 3$ olsun. Tek sayı olan her $a$ için $a^{2^{k-2}} \equiv 1 \pmod{2^k}$ olur ve 5'in $2^k$ modülündeki mertebesi $2^{k-2}$'dir. $2^k$ modülündeki her tersinir eleman, $0 \leq j < 2^{k-2}$ olmak üzere $\pm 5^j$ sayılarından tek bir tanesine denktir. Özel olarak $2^k$'nin ilkel kökü yoktur.
:::

::: proof
Tek sayı olan $a$ için $a^2 - 1 = (a - 1)(a + 1)$ ardışık iki çift sayının çarpımıdır, bu yüzden $8 \mid a^2 - 1$ olur. $m \geq 1$ için $x \equiv 1 \pmod{2^m}$ ise $x^2 - 1 = (x - 1)(x + 1)$ olur ve $x + 1$ çifttir, bu yüzden $x^2 \equiv 1 \pmod{2^{m+1}}$ elde ederiz. $a^2 \equiv 1 \pmod 8$ ile başlayıp $k - 3$ kez kare alırsak $a^{2^{k-2}} \equiv 1 \pmod{2^k}$ bulunur.

Şimdi $5 = 1 + 2^2 \cdot 1$ ve @prop:ord-lift-step ($p = 2$ için) bize $u_j$ tek sayı olmak üzere $5^{2^j} = 1 + 2^{j+2} u_j$ verir. Yani $5^{2^{k-3}} \not\equiv 1 \pmod{2^k}$. 5'in mertebesi $2^{k-2}$'yi böler, $2^{k-3}$'ü bölmez, yani $2^{k-2}$'dir.

$0 \leq j < 2^{k-2}$ olan $2^{k-2}$ tane $5^j$ kuvveti @prop:ord-divides gereğince birbirinden farklıdır ve hepsi $\equiv 1 \pmod 4$'tür. Bunların negatifleri de birbirinden farklıdır ve hepsi $\equiv 3 \pmod 4$'tür. Bunlar $2^{k-1} = \varphi(2^k)$ farklı tersinir elemandır, yani bütün tersinir elemanlar bunlardır. En büyük mertebe $2^{k-2} < \varphi(2^k)$'dir.
:::

@fig:ord-power-cycles içindeki resim $k = 4$ durumunu gösterir. 16 modülünde 5'in kuvvetleri 1, 5, 9, 13'tür ve negatifleri 15, 11, 7, 3 diğer tersinir elemanları verir.

::: figure fig:ord-power-cycles {fig=t1-ord-power-cycles width=0.45}
16 modülündeki sekiz tersinir eleman. 3'ün kuvvetleri (mavi) 1, 3, 9, 11'dir. 5'in kuvvetleri (turuncu) 1, 5, 9, 13'tür. İki devir de 4 uzunluğundadır, yani $\varphi(16) = 8$'in yarısıdır ve hiçbir tersinir elemanın mertebesi 8 değildir.
:::

## Ana teorem

::: theorem thm:ord-which-n (Hangi modüllerin ilkel kökü vardır)
$n \geq 2$ olsun. Ancak ve ancak tek sayı olan bir $p$ asalı ve bir $k \geq 1$ için $n$; 2, 4, $p^k$ ya da $2p^k$ ise $n$ modülünde bir ilkel kök vardır.
:::

::: proof
2 ve 4 için ilkel kökler 1 ve 3'tür. $p^k$ ve $2p^k$ için bir ilkel kökün var olduğunu gösterdik. Geri kalan her $n \geq 2$ ya $k \geq 3$ için $2^k$'dir ve bunun @prop:ord-two-power gereğince ilkel kökü yoktur, ya da $\gcd(m_1, m_2) = 1$, $m_1 > 2$ ve $m_2 > 2$ olmak üzere $n = m_1 m_2$ çarpımıdır. Gerçekten de $n$, tek sayı olan iki farklı asala bölünüyorsa ya da $4 \mid n$ ise ve $n$ tek sayı olan bir asala bölünüyorsa böyle bir ayrışma vardır.

İkinci durumda $\varphi(m_1)$ ve $\varphi(m_2)$ ikisi de çifttir, çünkü $m > 2$ olan her $m$ için $\varphi(m)$ çifttir. $L = \operatorname{lcm}(\varphi(m_1), \varphi(m_2))$ olsun. Her iki $\varphi(m_i)$ çift olduğundan $L \leq \varphi(m_1)\varphi(m_2)/2 < \varphi(n)$ olur. $n$ modülündeki her $a$ tersinir elemanı için Euler teoremi $a^L \equiv 1$ sonucunu $m_1$ modülünde ve $m_2$ modülünde, dolayısıyla $n$ modülünde verir. Yani her mertebe en çok $L < \varphi(n)$'dir.
:::

::: lean thm:ord-which-n
:::

@fig:ord-orders-table içindeki resimde görüldüğü gibi, 20'ye kadar ilkel kökü olmayan modüller 8, 12, 15, 16 ve 20'dir. Örneğin 15 modülünde $L = \operatorname{lcm}(2, 4) = 4$ olur ve her tersinir eleman için $a^4 \equiv 1$'dir.

::: check chk:ord-which-n
1. 18, 25, 28, 50, 54 ve 100 sayılarından hangilerinin ilkel kökü vardır?
2. 2, 3 modülünde bir ilkel köktür. 2, 9 modülünde ve 27 modülünde de ilkel kök müdür?
3. 16 modülünde 7'yi $\pm 5^j$ biçiminde yazın.
:::
