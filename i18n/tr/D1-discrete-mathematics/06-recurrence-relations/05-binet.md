---
title: Binet formülü ve altın oran
source: content/D1-discrete-mathematics/06-recurrence-relations/05-binet.md
source_hash: "1213a52d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F_n = F_{n-1} + F_{n-2}$ Fibonacci kuralının karakteristik polinomu $x^2 - x - 1$ olur. İkinci dereceden denklemin kök formülüne göre bu polinomun kökleri $(1 \pm \sqrt{5})/2$ olur. Büyük olanın kendine ait bir adı vardır.

## Altın oran

::: definition def:golden-ratio (Altın oran)
$\phi = \frac{1 + \sqrt{5}}{2} \approx 1.618$ sayısına **altın oran** (golden ratio) denir. $x^2 - x - 1$ polinomunun öbür kökünü $\psi = \frac{1 - \sqrt{5}}{2} \approx -0.618$ ile gösteririz.
:::

::: lean def:golden-ratio
:::

$x^2 - x - 1$ polinomunun iki kökünün toplamı 1, çarpımı $-1$'dir, bu yüzden şunlar olur:
$$ \phi^2 = \phi + 1 , \qquad \psi^2 = \psi + 1 , \qquad \phi + \psi = 1 , \qquad \phi \psi = -1 , \qquad \phi - \psi = \sqrt{5} . $$ {#eq:rec-phi-facts}
Özel olarak $\psi = -1/\phi$, dolayısıyla $\lvert \psi \rvert < 1$ olur. Ad geometriden gelir. Kenarları $\phi$ ve 1 olan bir dikdörtgenin özel bir biçimi vardır. Ondan kenarı 1 olan bir kareyi kesip çıkarın. Geriye kalan, kenarları 1 ve $\phi - 1 = 1/\phi$ olan ve ilk dikdörtgenle aynı biçimde olan bir dikdörtgendir. @fig:rec-spiral içindeki resim, kenarları Fibonacci sayıları olan karelerden yapılmış ve biçimleri bu biçime yaklaşan dikdörtgenler gösterir.

::: figure fig:rec-spiral {fig=d1-golden-spiral width=0.7}
Kenarları 1, 1, 2, 3, 5, 8 ve 13 olan kareler 21'e 13'lük bir dikdörtgeni doldurur. Her kare, kendinden önceki karelerin oluşturduğu dikdörtgenin bir uzun kenarına oturur ve her karedeki çeyrek çember bir sarmal oluşturur. $k$ kareden sonra dikdörtgenin kenarları $F_k$ ve $F_{k+1}$ olur.
:::

## Binet formülü

::: theorem thm:binet (Binet formülü)
Her $n \ge 0$ için
$$ F_n = \frac{\phi^n - \psi^n}{\sqrt{5}} . $$ {#eq:rec-binet}
:::

::: proof
$x^2 - x - 1$ polinomunun $\phi$ ve $\psi$ kökleri farklıdır. @thm:distinct-roots-solution gereğince bazı $b_1$ ve $b_2$ sayıları için $F_n = b_1 \phi^n + b_2 \psi^n$ olur. Başlangıç değerleri $b_1 + b_2 = F_0 = 0$ ve $b_1 \phi + b_2 \psi = F_1 = 1$ denklemlerini verir. Buradan $b_2 = -b_1$ ve $b_1 (\phi - \psi) = 1$ bulunur, yani $b_1 = 1/\sqrt{5}$.
:::

::: lean thm:binet
:::

F1 Bölüm 7 aynı formülü güçlü tümevarımla ispatlar (@exr:ind-binet), ama oradaki ispat için formülün önceden bilinmesi gerekir. Burada formül yöntemin kendisinden çıkar. Garip bir formüldür: sağ tarafta 5'in karekökleri vardır, ama değeri her $n$ için bir tam sayıdır. İkinci terim küçüktür ve bu, daha basit bir formül verir.

::: proposition prop:rec-fib-nearest (En yakın tam sayı)
Her $n \ge 0$ için $F_n$, $\phi^n / \sqrt{5}$ sayısına en yakın tam sayıdır.
:::

::: proof
@eq:rec-binet gereğince $F_n - \phi^n/\sqrt{5} = -\psi^n/\sqrt{5}$ olur. $\lvert \psi \rvert < 1$ ve $\sqrt{5} > 2$ olduğundan bu farkın mutlak değeri $\frac12$'den küçüktür.
:::

::: lean prop:rec-fib-nearest
:::

Dolayısıyla $F_n$, @fig:rec-growth içindeki resmin gösterdiği gibi, $\phi$'nin bir kuvveti gibi büyür: her adımda yaklaşık 1.618 katına çıkar. Ondalık yazımda $F_n$ yaklaşık $n \log_{10} \phi \approx 0.209 n$ basamaklıdır: $F_{100} = 354\,224\,848\,179\,261\,915\,075$ sayısının 21 basamağı vardır. İki komşunun oranı, @fig:rec-ratio içindeki resimdeki gibi, $\phi$'ye yaklaşır.

::: proposition prop:rec-fib-ratio (Komşuların oranları)
Her $n \ge 0$ için $F_{n+1} - \phi F_n = \psi^n$ olur. Dolayısıyla $n \ge 1$ için şu olur:
$$ \frac{F_{n+1}}{F_n} - \phi = \frac{\psi^n}{F_n} , $$
bu fark tek $n$ için negatif, çift $n$ için pozitiftir ve mutlak değeri $0.62^n$'den küçüktür.
:::

::: proof
@eq:rec-binet gereğince $\sqrt{5} (F_{n+1} - \phi F_n) = \phi^{n+1} - \psi^{n+1} - \phi^{n+1} + \phi \psi^n = \psi^n (\phi - \psi) = \sqrt{5} \, \psi^n$ olur. $F_n \ge 1$ sayısına bölün. İşaret, $\psi^n$'nin işaretidir ve $\lvert \psi \rvert < 0.62$ olur.
:::

::: lean prop:rec-fib-ratio
:::

::: figure fig:rec-ratio {fig=d1-fibonacci-ratio width=0.85}
$n = 1$'den 12'ye kadar $F_{n+1}/F_n$ oranları. Oranlar tek $n$ için $\phi$ değerindeki kesikli çizginin altında, çift $n$ için üstündedir. $n = 9$'dan itibaren $\phi$'den farkları 0.001'den küçüktür.
:::

$\psi^n / F_n$ farkı her adımda yaklaşık $\phi^2 \approx 2.6$ kat küçülür. Böylece $F_{n+1}/F_n$ oranları $\phi$'ye istediğimiz kadar yaklaşır; N1 bunların $\phi$'ye yakınsadığını söylerdi.

## Hızlı ikiye katlama

Büyük bir $n$ için, diyelim $n = 10^6$ için, $F_n$'yi nasıl hesaplarız? F1'deki döngü (@alg:fib-iter) $n$ toplama yapar. @prop:rec-fib-nearest daha hızlı görünür, ama $\phi$'nin yaklaşık $0.209n$ basamağını gerektirir, kayan noktalı sayıların ise yaklaşık 16 basamağı vardır. Üçüncü bir yol $F_k$'den $F_{2k}$'ye sıçrar.

::: proposition prop:rec-doubling (İkiye katlama formülleri)
Her $m \ge 1$ ve $n \ge 0$ için $F_{m+n} = F_m F_{n+1} + F_{m-1} F_n$ olur. Özel olarak her $k \ge 0$ için şu olur:
$$ F_{2k} = F_k (2F_{k+1} - F_k) , \qquad F_{2k+1} = F_k^2 + F_{k+1}^2 . $$
:::

::: proof
$m \ge 1$'i sabitleyin ve $n$ üzerinden güçlü tümevarım kullanın. $n = 0$ için sağ taraf $F_m \cdot 1 + F_{m-1} \cdot 0 = F_m$, $n = 1$ için $F_m + F_{m-1} = F_{m+1}$ olur. Formül $n$ ve $n + 1$ için geçerliyse iki denklemi toplayın: sol taraflar $F_{m+n} + F_{m+n+1} = F_{m+n+2}$, sağ taraflar $F_m F_{n+3} + F_{m-1} F_{n+2}$ verir. Bu, $n + 2$ için formüldür.

$m = n = k \ge 1$ için formül $F_{2k} = F_k F_{k+1} + F_{k-1} F_k = F_k (F_{k+1} + F_{k-1})$ verir ve $F_{k-1} = F_{k+1} - F_k$ olur. $m = k + 1$ ve $n = k$ için formül $F_{2k+1} = F_{k+1}^2 + F_k^2$ verir. $F_0 = 0$ ve $F_1 = 1$ olduğundan iki eşitlik $k = 0$ için de geçerlidir.
:::

::: lean prop:rec-doubling
:::

İkiye katlama formülleri $(F_k, F_{k+1})$ ikilisini $(F_{2k}, F_{2k+1})$ ikilisine götürür, sonra tek bir toplama $(F_{2k+1}, F_{2k+2})$ ikilisini verir. $n$'yi 2 tabanında yazın ve bitlerini soldan okuyun. Şimdiye kadar okunan bitlerin oluşturduğu sayı $k$ ise, sonraki $\beta$ biti $k$'yi $2k + \beta$ yapar.

::: algorithm alg:fast-doubling (Hızlı ikiye katlama)
1. 2 tabanında $\beta_{\ell-1} \dots \beta_1 \beta_0$ bitlerine sahip bir $n \in \mathbb{N}$ verilsin
2. $(a, b) = (0, 1)$ olsun
3. $i = \ell - 1$'den 0'a kadar inerek her $i$ için
4. | $(c, d) = \bigl( a(2b - a), \; a^2 + b^2 \bigr)$ olsun
5. | $\beta_i = 1$ ise $(a, b) = (d, c + d)$ olsun, değilse $(a, b) = (c, d)$ olsun
6. $a$'yı döndürün
:::

::: lean alg:fast-doubling
:::

Her turdan önce, $k$ şimdiye kadar okunan bitlerin oluşturduğu sayı olmak üzere $(a, b) = (F_k, F_{k+1})$ olur; başlangıçta $k = 0$'dır. @prop:rec-doubling gereğince tur $(a, b) = (F_{2k+\beta_i}, F_{2k+\beta_i+1})$ yapar; bu da sonraki $k$ için aynı değişmezdir. Son turdan sonra $k = n$ olur. Döngü $\ell \approx \log_2 n$ kez çalışır ve her turda birkaç çarpma yapılır. Go dilinde, `math/big` paketinin büyük tam sayılarıyla:

```go file=examples/D1/fibonacci/fibonacci.go region=doubling
a, b := big.NewInt(0), big.NewInt(1) // a = F_k and b = F_{k+1}, for k = 0
for i := bits.Len(uint(n)) - 1; i >= 0; i-- {
    t := new(big.Int).Lsh(b, 1)
    t.Sub(t, a)
    c := new(big.Int).Mul(a, t) // F_{2k} = F_k (2 F_{k+1} - F_k)
    d := new(big.Int).Mul(a, a)
    d.Add(d, new(big.Int).Mul(b, b)) // F_{2k+1} = F_k^2 + F_{k+1}^2
    if n>>i&1 == 1 {
        c.Add(c, d) // F_{2k+2} = F_{2k} + F_{2k+1}
        c, d = d, c // now k becomes 2k + 1
    }
    a, b = c, d // k is now 2k or 2k + 1: the bits of n read so far
}
return a
```

`examples/D1/fibonacci` paketinin testleri, hızlı ikiye katlamayı $n \le 2000$ için döngüyle karşılaştırır ve $n \le 300$ için Cassini özdeşliğini kontrol eder. Testler ayrıca $\phi^n/\sqrt{5}$ değerini `float64` ile hesaplar ve @prop:rec-fib-nearest önermesindeki gibi yuvarlar, sonra sonucun yanlış çıktığı ilk $n$'yi bulur. Paketteki örnek $F_{100}$'ü ve $F_{300}$'ün bit sayısını, sonra bu $n$'yi gerçek $F_n$ ve yuvarlanmış değerle birlikte, sonra da @exr:rec-pisano alıştırmasının açıkladığı bir periyodu yazdırır:

```text
354224848179261915075 208
76 3416454622906707 3416454622906706
60
```

Demek ki kayan noktalı formül ilk kez, $F_{76}$'nın 16 basamaklı olduğu $n = 76$'da bozulur. Bir `float64` 53 bit, yani yaklaşık 16 ondalık basamak tutar ve $\phi$'nin saklanan değerindeki küçük hata kuvvetle birlikte büyür. Formül kesindir, ama bilgisayar onu kesin olarak hesaplamaz.

::: check chk:rec-binet
1. @eq:rec-phi-facts ile $\phi^3$ ve $\phi^4$ sayılarını, $a$ ve $b$ tam sayı olmak üzere $a + b\phi$ biçiminde hesaplayın.
2. @prop:rec-fib-nearest ve $\phi^{10} \approx 122.99$ ile $F_{10}$'u bulun.
3. $F_5 = 5$ ve $F_6 = 8$ değerlerinden ikiye katlama formülleriyle $F_{10}$, $F_{11}$, $F_{20}$ ve $F_{21}$'i hesaplayın.
:::
