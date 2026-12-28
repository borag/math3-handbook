---
title: Bertrand postulatı
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/05-cheb-bertrand.md
source_hash: "040188f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1845'te Joseph Bertrand, permütasyonlarla ilgili bir soru için, her $m > 3$ için $m < p < 2m - 2$ koşulunu sağlayan bir $p$ asalına ihtiyaç duydu. Bunu üç milyona kadar her $m$ için kontrol etti ve bir postulat olarak kullandı [@bertrand1845]. Chebyshev bunu 1852'de ispatladı [@chebyshev1852]. Ramanujan 1919'da daha kısa bir ispat verdi [@ramanujan1919]. Aşağıdaki ispat Erdős'e aittir; Erdős onu 1932'de, henüz öğrenciyken yayımladı [@erdos1932].

::: theorem thm:cheb-bertrand (Bertrand postulatı)
Her $n \geq 1$ tam sayısı için $n < p \leq 2n$ koşulunu sağlayan bir $p$ asalı vardır.
:::

::: lean thm:cheb-bertrand
:::

Bu önerme bir teorem olduğu hâlde hâlâ **Bertrand postulatı** (Bertrand's postulate) diye anılır. İspat iki parçadan oluşur. Küçük $n$ değerleri bir asal zinciriyle, büyük $n$ değerleri ise merkezî binom katsayısıyla kontrol edilir.

::: proof
Küçük $n$. Aşağıdaki asal zincirinde her terim kendinden öncekinin iki katından küçüktür:
$$
2, \ 3, \ 5, \ 7, \ 13, \ 23, \ 43, \ 83, \ 163, \ 317, \ 631
$$
$1 \leq n < 631$ olsun ve $q$, zincirin $q > n$ koşulunu sağlayan ilk terimi olsun. $q = 2$ ise $n = 1$ olur ve $p = 2$ işe yarar. Değilse $q$'dan önceki $q'$ terimi en çok $n$'dir ve $q < 2q' \leq 2n$ olur. Böylece $p = q$ işe yarar.

Büyük $n$. $n \geq 512$ olsun ve $(n, 2n]$ aralığında hiç asal olmadığını varsayalım. $N = \binom{2n}{n}$ olsun. @prop:cheb-central-primes gereğince $N$'nin her $p$ asal çarpanı için $p \leq 2n/3$ olur. Bunları iki türe ayıralım.

- $p \leq \sqrt{2n}$ olan asallar. Bunlardan $\sqrt{2n}$'den az vardır ve her biri $p^{v_p(N)} \leq 2n$ katkısı yapar.
- $\sqrt{2n} < p \leq 2n/3$ olan asallar. Her biri $p^{v_p(N)} \leq p$ katkısı yapar ve @prop:cheb-primorial gereğince çarpımları $4^{2n/3}$'ten küçüktür.

@prop:cheb-central-bounds ile birlikte bu şunu verir:
$$
\frac{4^n}{2n} \leq N < (2n)^{\sqrt{2n}} \cdot 4^{2n/3}, \qquad \text{yani} \qquad 4^{n/3} < (2n)^{1 + \sqrt{2n}} .
$$
$y = \sqrt{2n}$ alalım, yani $y \geq 32$ olur. Logaritma alıp $y$'ye bölünce son eşitsizlik $h(y) < 0$ biçimine gelir; burada $h$ şudur:
$$
h(y) = \frac{\log 2}{3}\, y - 2 \Big( 1 + \frac{1}{y} \Big) \log y .
$$
Ama $h(32) = 7.39\ldots - 7.14\ldots > 0$ olur ve $y \geq 32$ için şu eşitsizlik geçerlidir:
$$
h'(y) = \frac{\log 2}{3} - \frac{2}{y} - \frac{2}{y^2} + \frac{2 \log y}{y^2} > 0.231 - 0.063 - 0.002 > 0 .
$$
Böylece her $y \geq 32$ için $h(y) > 0$ olur. Bu bir çelişkidir.
:::

İki parça birbiriyle örtüşür, çünkü zincir $n < 631$ olan her değeri, eşitsizlik ise $n \geq 512$ olan her değeri kapsar. Daha yakından bir hesap, $4^{n/3} < (2n)^{1 + \sqrt{2n}}$ eşitsizliğinin her $n \geq 468$ için sağlanmadığını gösterir. @fig:cheb-bertrand-chain içindeki resim zinciri gösteriyor.

::: figure fig:cheb-bertrand-chain {fig=t1-cheb-bertrand-chain width=0.95}
2'den 631'e kadar asal zinciri, logaritmik ölçekte ve altında 2'nin kuvvetleriyle. Her asal, kendinden öncekinin iki katından küçüktür, bu yüzden $n < 631$ olan her $(n, 2n]$ aralığı zincirin bir terimini içerir.
:::

## Sonuçlar

Bertrand postulatı, ardışık asallar arasındaki boşlukları sınırlar. $p_k$, $k$. asal olsun; yani $p_1 = 2$, $p_2 = 3$ ve $p_3 = 5$.

::: proposition prop:cheb-gaps (Bir asaldan sonraki boşluklar)
Her $k \geq 1$ için $p_{k + 1} < 2 p_k$ olur. Dolayısıyla $p_k \leq 2^k$ ve $\pi(2^k) \geq k$ olur.
:::

::: proof
$n = p_k$ için @thm:cheb-bertrand gereğince $(p_k, 2p_k]$ aralığında bir asal vardır. Bu asal $2p_k$ değildir, bu yüzden $p_{k + 1} < 2p_k$ olur. $p_1 = 2$'den başlayan tümevarım $p_k \leq 2^k$ sonucunu verir. Böylece $p_1, \dots, p_k$ olmak üzere $k$ asalın hepsi en çok $2^k$'dir ve $\pi(2^k) \geq k$ olur.
:::

Aynı yöntem daha fazlasını verir. Ramanujan, $(n, 2n]$ aralığının $n \geq 6$, $9$, $15$ ve $21$ için sırasıyla en az 2, 3, 4 ve 5 asal içerdiğini ispatladı [@ramanujan1919]. $(n, 2n]$ aralığında tek bir asal bulunan $n$ değerleri yalnızca $n = 1, 2, 3, 5$'tir. Aşağıdaki soruların her biri hâlâ açıktır.

- Legendre, $m^2$ ile $(m + 1)^2$ arasında her zaman bir asal olup olmadığını sordu.
- Sonsuz sayıda ikiz asal, yani ikisi de asal olan $p$, $p + 2$ ikilisi var mıdır?
- Goldbach, $n \geq 4$ olan her çift sayının iki asalın toplamı olup olmadığını sordu.

::: check chk:cheb-bertrand
1. $n = 10$, $100$ ve $1000$ için $(n, 2n]$ içindeki en küçük asalı bulun.
2. Zinciri 631'in ötesine, her biri kendinden öncekinin iki katından küçük olan üç asalla daha uzatın.
3. @thm:cheb-bertrand teoremi neden her $d \geq 1$ için tam olarak $d$ ondalık basamaklı bir asal verir?
:::
