---
title: Hangi asallar iki karenin toplamıdır
source: content/T1-elementary-number-theory/06-sums-of-squares/01-sqs-two-primes.md
source_hash: "a18e1fe9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı $x$ ve $y$ tam sayıları için $n = x^2 + y^2$ ise $n$ sayısına **iki kare toplamı** (sum of two squares) denir. Sıfıra izin verilir, bu yüzden her kare böyle bir toplamdır. $(-x)^2 = x^2$ olduğundan, yalnızca $n$'nin böyle bir toplam olup olmadığını sorarken $x, y \geq 0$ alabiliriz.

## Fermat'nın iddiası

Fermat, Mersenne'e yazdığı 25 Aralık 1640 tarihli bir mektupta, $p \equiv 1 \pmod 4$ olan her asalın iki karenin toplamı olarak tek bir biçimde yazıldığını söyledi [@weil1984]. Hiçbir ispat vermedi. İlk ispatı, yıllarca süren bir çalışmanın ardından 1749 dolaylarında Euler buldu. $p \equiv 3 \pmod 4$ olan asallar ise 4 modülünde kısa bir akıl yürütmeyle hiçbir zaman böyle bir toplam olamaz. Bir kare, 4 modülünde $0$ ya da $1$'dir, bu yüzden $x^2 + y^2$, 4 modülünde $0$, $1$ ya da $2$'dir ve hiçbir zaman $3$ olmaz. @fig:sqs-two-squares-primes içindeki resim, $p < 200$ için bu ayrımı gösterir.

::: figure fig:sqs-two-squares-primes {fig=t1-sqs-two-squares-primes width=0.85}
$p = x^2 + y^2 < 200$ olan asallar, $x \geq y \geq 1$ olmak üzere $(x, y)$ noktaları olarak; noktalar $y = x$ doğrusunun üzerinde ya da altında ve yarıçapı $\sqrt{200}$ olan çemberin içindedir. Bunlar 2 (turuncu) ve $p \equiv 1 \pmod 4$ olan 21 asaldır. 200'ün altındaki $p \equiv 3 \pmod 4$ olan 24 asalın noktası yoktur.
:::

## Thue lemması

Aşağıdaki ispat $x$ ve $y$'yi güvercin yuvası ilkesiyle bulur. Ana adımı her asal ve her $a$ çarpanı için geçerlidir.

::: theorem thm:sqs-thue (Thue lemması)
$p$ bir asal ve $a$, $p \nmid a$ olan bir tam sayı olsun. O zaman şu koşulları sağlayan $x$ ve $y$ tam sayıları vardır:
$$
a x \equiv y \pmod p, \qquad 0 < |x| < \sqrt p, \qquad 0 < |y| < \sqrt p .
$$
:::

::: proof
$m = \lfloor \sqrt p \rfloor$ olsun. Bir asal kare olmadığı için $m < \sqrt p < m + 1$ olur. $0 \leq u, v \leq m$ olan $(m + 1)^2$ tane $(u, v)$ ikilisini ve her ikili için $a u - v$ sayısının $p$ modülündeki kalanını ele alalım. $(m + 1)^2 > p$ ikili vardır ve yalnızca $p$ kalan vardır. Güvercin yuvası ilkesine (@cor:card-pigeonhole) göre, birbirinden farklı iki $(u_1, v_1)$ ve $(u_2, v_2)$ ikilisi aynı kalanı verir. $x = u_1 - u_2$ ve $y = v_1 - v_2$ olsun. O zaman $a x \equiv y \pmod p$ ve $|x|, |y| \leq m < \sqrt p$ olur. $x = 0$ ise $p \mid y$ ve $|y| < p$ olduğundan $y = 0$ olur ve iki ikili eşit çıkar. $y = 0$ ise $p \mid a x$ olur, Öklid lemması gereğince $p \mid x$ olur ve yine $x = 0$ ve $y = 0$ bulunur. Demek ki $x \neq 0$ ve $y \neq 0$ olur.
:::

Norveçli matematikçi Axel Thue'nin adını taşıyan bu sonuca **Thue lemması** (Thue's lemma) denir. @fig:sqs-thue-box içindeki resim, $p = 13$ ve $a = 5$ için ikililerin kutusunu gösterir.

::: figure fig:sqs-thue-box {fig=t1-sqs-thue-box width=0.6}
$p = 13$ ve $a = 5$ için $0 \leq u, v \leq 3$ olan 16 tane $(u, v)$ ikilisi; her biri $5u - v \bmod 13$ ile etiketlenmiştir. Yalnızca 13 kalan vardır, bu yüzden iki ikili çakışır. $(0, 0)$ ve $(3, 2)$ ikilileri ikisi de 0 verir, dolayısıyla $x = 3$, $y = 2$ ve $5 \cdot 3 \equiv 2 \pmod{13}$ olur.
:::

## Teorem

::: theorem thm:sqs-two-squares-prime (İki kare toplamı olan asallar)
Tek sayı olan bir $p$ asalı, ancak ve ancak $p \equiv 1 \pmod 4$ ise iki karenin toplamıdır. $2 = 1^2 + 1^2$ asalı da öyledir.
:::

::: proof
$p \equiv 3 \pmod 4$ ise, 4 modülündeki akıl yürütmeye göre iki karenin toplamı değildir. $p \equiv 1 \pmod 4$ olsun. O zaman $-1$, $p$ modülünde bir karedir (@sec:qres-minus-one-two), yani $a^2 \equiv -1 \pmod p$ olan bir $a$ vardır ve $p \nmid a$ olur. Thue lemması, $a x \equiv y \pmod p$ ve $0 < |x|, |y| < \sqrt p$ olan $x$ ve $y$ değerlerini verir. O zaman şu bağıntı geçerlidir:
$$
x^2 + y^2 \equiv x^2 + a^2 x^2 = (1 + a^2) x^2 \equiv 0 \pmod p ,
$$
Öte yandan $0 < x^2 + y^2 < 2p$ olur. Bu aralıktaki $p$ katı yalnızca $p$'nin kendisidir, dolayısıyla $p = x^2 + y^2$ olur.
:::

::: lean thm:sqs-two-squares-prime
:::

Bu sonuca **iki kare teoremi** (two-square theorem) ya da Fermat'nın iki kare teoremi denir. $p = 13$ için $5^2 = 25 \equiv -1$ olduğundan $a = 5$ alırız. @fig:sqs-thue-box içindeki kutu $x = 3$, $y = 2$ verir ve gerçekten $13 = 3^2 + 2^2$ olur.

İspat, $x$ ve $y$'yi yaklaşık $p$ ikili üzerinde bir aramayla bulur; bu, büyük $p$ için yavaştır. @sec:sqs-gaussian hızlı bir yöntem verir. Fermat'nın teklik iddiası da doğrudur: sıra ve işaretler dışında $p = x^2 + y^2$ tek bir biçimde yazılır (@exr:sqs-uniqueness).

::: check chk:sqs-two-primes
1. 29, 37 ve 41'i iki karenin toplamı olarak yazın.
2. İspatı $p = 17$ ve $a = 4$ için uygulayın: $4x \equiv y \pmod{17}$ ve $0 < |x|, |y| < \sqrt{17}$ olan $x, y$ değerlerini bulun.
3. $p \equiv 3 \pmod 4$ için ispat nerede bozulur?
:::
