---
title: Alıştırmalar
source: content/T1-elementary-number-theory/12-olympiad-methods/exercises.md
source_hash: "5e689a7c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:oly-valuations {level=1}
@thm:oly-lte ve @thm:oly-lte-two teoremlerini kullanarak $v_3(10^{27} - 1)$, $v_7(2^{42} - 1)$ ve $v_2(5^{1024} - 1)$ değerlerini bulun.
:::

::: exercise exr:oly-power-residues {level=1}
13 modülünde küpleri ve 5 modülünde dördüncü kuvvetleri listeleyin. Bu listedeki hangi modül, $x^4 + y^4 = 5z + 3$ denkleminin tam sayı çözümü olmadığını gösterir?
:::

::: exercise exr:oly-order-13 {level=1}
Her $n \geq 1$ için $13 \nmid 3^n + 1$ olduğunu gösterin. $13 \mid 2^n + 1$ olan bütün $n$ değerlerini bulun.
:::

::: exercise exr:oly-markov-descend {level=1}
$(13, 34, 1325)$ Markov üçlüsünden başlayın ve $(1, 1, 1)$ üçlüsüne ulaşana kadar en büyük bileşeni Vieta adımıyla değiştirin. Yoldaki üçlüleri listeleyin.
:::

::: exercise exr:oly-2n-3n {level=2}
$2^n \mid 3^n - 1$ olan bütün $n \geq 1$ değerlerini bulun.
:::

::: exercise exr:oly-n2n1 {level=2}
$n^2 + n + 1$ sayısının her asal çarpanının 3 olduğunu ya da $\equiv 1 \pmod 3$ olduğunu gösterin. Buradan $\equiv 1 \pmod 3$ olan sonsuz sayıda asal olduğunu çıkarın.
:::

::: exercise exr:oly-n-divides-2n-plus-2 {level=2}
$n = 6$ ve $n = 66$ sayılarının $n \mid 2^n + 2$ koşulunu sağladığını kontrol edin. Sonra 1'den büyük hiçbir $n$ tek sayısının bunu sağlamadığını gösterin. İkinci kısım için $s = v_2(n - 1)$ olsun. $n$'nin her asal çarpanı modülünde 2'nin mertebesinin $v_2$ değerini $s$ ile karşılaştırın.
:::

::: exercise exr:oly-2n-plus-1 {level=2}
@thm:oly-zsigmondy teoremini kullanarak $2^n + 1 = 3^k$ olan bütün $n, k \geq 1$ değerlerini bulun.
:::

::: exercise exr:oly-fifth-powers {level=2}
$y^2 = x^5 - 4$ denkleminin tam sayı çözümü olmadığını gösterin. Modülü @sec:oly-moduli kısmındaki kurala göre seçin.
:::

::: exercise exr:oly-vieta-fib {level=2}
$x^2 + y^2 + 1 = 3xy$ olan bütün pozitif $x, y$ tam sayılarını bulun. Bunların $F_1, F_3, F_5, \dots$ dizisinin ardışık terimleri olduğunu ve bu durumda $5y^2 - 4$ sayısının bir kare olduğunu gösterin.
:::

::: exercise exr:oly-vieta-k4 {level=2}
$x^2 + y^2 = 4(xy + 1)$ ve $x \leq 2000$ koşullarını sağlayan $x \geq y \geq 0$ ikililerini listeleyin. Bunların bir tek zincir oluşturduğunu gösterin ve $(x, y)$ ikilisinden sonra gelen ikiliyi yazın.
:::

::: exercise exr:oly-markov-primes {level=2}
$(x, y, z)$ bir Markov üçlüsü olsun. Bileşenlerin ikişer ikişer aralarında asal olduğunu ve $z$'nin tek sayı olan her asal çarpanının $\equiv 1 \pmod 4$ olduğunu gösterin.
:::

::: exercise exr:oly-lte-two {level=3}
@thm:oly-lte-two teoreminin çift durumunu ispatlayın. $n = 2^s m$ yazın, burada $m$ tek sayıdır. $a^n - b^n$ ifadesini, $a^m - b^m$ ile $s$ tane $a^{2^j m} + b^{2^j m}$ çarpanının çarpımı olarak ayırın.
:::

::: exercise exr:oly-imo1990 {level=3}
IMO 1990 Problem 3'ü [@imo1990] bitirin: $n^2 \mid 2^n + 1$ olan bütün $n > 1$ değerlerini bulun. $p = 3$ için @sec:oly-orders kısmını, sonra $v_3(n)$ için @thm:oly-lte teoremini kullanın, sonra $n/3^k$ sayısının en küçük asal çarpanı için mertebe argümanını yeniden uygulayın.
:::

::: exercise exr:oly-imo2007 {level=3}
$a$ ve $b$ pozitif tam sayılar olsun ve $4ab - 1 \mid (4a^2 - 1)^2$ olsun. $a = b$ olduğunu gösterin [@imo2007]. Önce $4ab - 1 \mid (a - b)^2$ olduğunu gösterin, sonra Vieta atlamasını uygulayın.
:::

::: exercise exr:oly-pq {level=3}
$pq \mid 2^p + 2^q$ olan bütün $p, q$ asallarını bulun.
:::

::: exercise exr:oly-zsigmondy-source {level=4 source=zsigmondy1892}
@thm:oly-zsigmondy teoremini $b = 1$ ve $a = 2$ için ispatlayın. @prop:oly-zsigmondy-weak gereğince, $n \geq 7$ için $\Phi_n(2) > P$ olduğunu göstermek yeter. Burada $P$, $n$'nin en büyük asal çarpanıdır. $\Phi_n(2) = \prod_{d \mid n} (2^d - 1)^{\mu(n/d)}$ eşitliğini kullanın.
:::

::: exercise exr:oly-markov-source {level=4 source=markov1880}
Markov, Hurwitz teoremindeki (@prop:cfr-hurwitz) $\sqrt 5$'ten sonra gelen sabitlerin, Markov sayıları $m$ için $\sqrt{9m^2 - 4}/m$ olduğunu ispatladı [@aigner2013]. $m = 2$ için, her $\epsilon > 0$ için $q$ yeterince büyükken her $p/q$ kesrinin $|\sqrt 2 - p/q| > 1/((\sqrt 8 + \epsilon) q^2)$ koşulunu sağladığını gösterin. Bu sabitlerin artarak 3'e yaklaştığını gösterin.
:::

::: exercise exr:oly-booker-source {level=4 source=booker2019}
Booker, $33$ sayısını üç küpün toplamı $x^3 + y^3 + z^3$ olarak, $z$ üzerinde ve $33 - z^3$ sayısının bölenleri $d$ üzerinde bir arama ile buldu. $d = x + y$ sayısının neden $33 - z^3$ sayısını böldüğünü ve $x$ ile $y$'nin $d$ ve $z$'den ikinci dereceden bir denklemle nasıl bulunduğunu açıklayın.
:::

::: exercise exr:oly-compute-primitive {level=2 compute=true}
@alg:oly-zsigmondy algoritmasının Go fonksiyonunu kullanarak $n \leq 60$ için $2^n - 1$ sayısının ilkel asal bölenlerini listeleyin. Hangi $n$ değerleri için yalnızca bir tane vardır? Her birinin $\equiv 1 \pmod n$ olduğunu ve $n$ tek sayı olduğunda $\equiv 1 \pmod{2n}$ olduğunu kontrol edin.
:::
