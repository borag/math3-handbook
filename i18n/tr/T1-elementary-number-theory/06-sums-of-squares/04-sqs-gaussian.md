---
title: Gauss tam sayıları
source: content/T1-elementary-number-theory/06-sums-of-squares/04-sqs-gaussian.md
source_hash: "6fcf6144"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + y^2 = (x + yi)(x - yi)$ özdeşliği iki kare toplamını bir çarpıma çevirir. Gauss bu halkayı 1832'de dördüncü kuvvetlerin kalanlarını incelemek için kullandı [@irelandrosen1990]. $x + yi$ biçimindeki sayıların halkasında çalışırız.

::: definition def:sqs-gaussian-integer (Gauss tam sayıları)
$a, b \in \mathbb{Z}$ olmak üzere $\alpha = a + bi$ karmaşık sayısına Gauss tam sayısı denir. Bunların kümesi $\mathbb{Z}[i]$'dir.
:::

::: lean def:sqs-gaussian-integer
:::

Her $\alpha \in \mathbb{Z}[i]$ elemanına bir **Gauss tam sayısı** (Gaussian integer) denir. Gauss tam sayılarının toplamı, farkı ve çarpımı yine Gauss tam sayısıdır. Bölünebilirlik $\mathbb{Z}$'deki gibi tanımlanır: bir $\kappa \in \mathbb{Z}[i]$ için $\alpha = \kappa \beta$ ise $\beta \mid \alpha$ olur.

::: definition def:sqs-norm (Norm)
$\alpha = a + bi$ sayısının normu $N(\alpha) = \alpha \bar\alpha = a^2 + b^2$'dir. Burada $\bar\alpha = a - bi$'dir.
:::

::: lean def:sqs-norm
:::

Yani $N(\alpha) = |\alpha|^2$ sayısı, $\alpha$ **Gauss tam sayısının normu**dur (norm of a Gaussian integer). Bu sayı negatif olmayan bir tam sayıdır, yalnızca $\alpha = 0$ için sıfırdır ve $N(\alpha \beta) = N(\alpha) N(\beta)$ olur; bu da yine @prop:sqs-brahmagupta özdeşliğidir. $\beta \mid \alpha$ ise $\mathbb{Z}$'de $N(\beta) \mid N(\alpha)$ olur. 1'in bölenlerine tersinir eleman denir. Bir tersinir elemanın normu 1'i böler, bu yüzden tersinir elemanlar $\pm 1$ ve $\pm i$'dir. İki Gauss tam sayısından biri diğerinin tersinir bir elemanla çarpımıysa bunlar ilişkili elemanlardır.

::: definition def:sqs-gaussian-prime (Gauss asalı)
Bir $\pi$ Gauss tam sayısı 0 değilse, tersinir değilse ve her böleni ya tersinir bir eleman ya da $\pi$'nin bir ilişkili elemanı ise $\pi$'ye asal denir.
:::

::: lean def:sqs-gaussian-prime
:::

Böyle bir $\pi$ sayısına **Gauss asalı** (Gaussian prime) denir. $N(\pi)$, $\mathbb{Z}$'nin bir asalıysa $\pi$ bir Gauss asalıdır. Çünkü bir bölenin normu 1 ya da $N(\pi)$'dir ve normu $N(\pi)$ olan bir $\beta$ böleni, $N(\kappa) = 1$ olacak biçimde $\pi = \kappa \beta$ verir. Böylece $1 + i$, $2 + i$ ve $3 + 2i$ Gauss asalıdır, $5 = (2 + i)(2 - i)$ ise değildir.

## Kalanlı bölme

::: proposition prop:sqs-gaussian-division (Kalanlı bölme)
$\alpha, \beta \in \mathbb{Z}[i]$ ve $\beta \neq 0$ olsun. O zaman $\alpha = \kappa \beta + \rho$ ve $N(\rho) \leq N(\beta)/2$ olacak biçimde $\kappa, \rho \in \mathbb{Z}[i]$ vardır.
:::

::: proof
$\alpha / \beta$ karmaşık sayısını $s, t$ rasyonel olmak üzere $s + ti$ diye yazın. $m$ ve $n$ sırasıyla $s$ ve $t$'ye en yakın tam sayılar olsun. Yani $|s - m| \leq \frac12$ ve $|t - n| \leq \frac12$ olur. $\kappa = m + ni$ alın. O zaman $\rho = \alpha - \kappa \beta$ bir Gauss tam sayısıdır ve şu eşitsizlik geçerlidir:
$$
N(\rho) = |\alpha / \beta - \kappa|^2 \, N(\beta) = \bigl( (s - m)^2 + (t - n)^2 \bigr) N(\beta) \leq \tfrac12 N(\beta) .
$$
:::

::: lean prop:sqs-gaussian-division
:::

Bölmedeki $\kappa$ sayısı, @fig:sqs-gaussian-division içindeki resimde görüldüğü gibi $\alpha / \beta$'ya en yakın kafes noktasıdır.

::: figure fig:sqs-gaussian-division {fig=t1-sqs-gaussian-division width=0.6}
$\alpha = 27 + 23i$ sayısının $\beta = 8 + i$ sayısına bölünmesi. $\alpha / \beta = (239 + 157i)/65 \approx 3.68 + 2.42i$ oranı, $\kappa = 4 + 2i$ etrafındaki birim karenin içindedir. $\rho = \alpha - \kappa \beta = -3 + 3i$ kalanının normu $18 \leq 65/2$'dir.
:::

$\mathbb{Z}$'de olduğu gibi, tekrarlanan bölme Öklid algoritmasını verir. Kalanların normları azalır, bu yüzden algoritma durur.

::: algorithm alg:sqs-gaussian-gcd (Gauss tam sayılarında Öklid algoritması)
1. girdi: $\alpha, \beta \in \mathbb{Z}[i]$
2. $\beta \neq 0$ olduğu sürece
3. | $\kappa$, $\alpha / \beta$'ya en yakın Gauss tam sayısı olsun
4. | $(\alpha, \beta)$ ikilisini $(\beta, \alpha - \kappa \beta)$ ile değiştirin
5. $\alpha$'yı döndürün
:::

Sonuç $\gamma$, $\alpha$ ile $\beta$'nın bir en büyük ortak böleniydir: ikisini de böler ve her ortak bölen onu böler. Tersinir bir çarpan farkıyla tektir. Adımları geriye doğru izlemek, F1'deki Bézout özdeşliğinde olduğu gibi, $\mu, \nu \in \mathbb{Z}[i]$ olmak üzere $\gamma = \mu \alpha + \nu \beta$ yazmayı sağlar. Bundan sonra F1'deki ispatlar kelimesi kelimesine buraya taşınır. Bir $\pi$ Gauss asalı $\alpha \beta$'yı bölüyor ve $\alpha$'yı bölmüyorsa $\gcd(\pi, \alpha) = 1$ olur, yani $1 = \mu \pi + \nu \alpha$ olur ve $\pi$, $\beta = \mu \pi \beta + \nu \alpha \beta$ sayısını böler. Bu, $\mathbb{Z}[i]$'de Öklid lemmasıdır. Sıfırdan farklı ve tersinir olmayan her eleman, norm üzerinde tümevarımla, Gauss asallarının bir çarpımıdır. Öklid lemması gereğince bu çarpım, sıra ve tersinir elemanlar farkıyla tektir. Yani $\mathbb{Z}[i]$'de tek türlü çarpanlara ayırma vardır.

## Gauss asalları

::: theorem thm:sqs-gaussian-primes (Gauss asalları)
Tersinir çarpanlar farkıyla Gauss asalları şunlardır:

- normu 2 olan $1 + i$;
- $\mathbb{Z}$'nin $q \equiv 3 \pmod 4$ olan $q$ asalları, normu $q^2$;
- $p = a^2 + b^2 \equiv 1 \pmod 4$ olan her $p$ asalı için $a + bi$ ve $a - bi$, normu $p$; bu ikisi ilişkili elemanlar değildir.
:::

::: proof
$\pi$ bir Gauss asalı olsun. $\pi$, $\pi \bar\pi = N(\pi)$ sayısını böler. Bu sayı $\mathbb{Z}$'nin asallarının çarpımıdır, bu yüzden Öklid lemması gereğince $\pi$ bunlardan birini böler; bu asal $p$ olsun. O zaman $N(\pi) \mid N(p) = p^2$ olur, yani $N(\pi)$, $p$ ya da $p^2$'dir.

$N(\pi) = p$ ise $\pi = a + bi$ ve $a^2 + b^2 = p$ olur. Bu durumda ya $p = 2$ olur ve $\pi$, $1 + i$'nin ilişkili elemanıdır ya da $p \equiv 1 \pmod 4$ olur. $N(\pi) = p^2$ ise $N(\kappa) = 1$ olacak biçimde $p = \kappa \pi$ olur, yani $p$'nin kendisi bir Gauss asalıdır. Bu, $p = 2$ ve $p \equiv 1 \pmod 4$ için geçersizdir, çünkü $p = (a + bi)(a - bi)$ ve çarpanların normu $p$'dir. Dolayısıyla $p \equiv 3 \pmod 4$ olur.

Tersine, listedeki asal normlu her sayı bir Gauss asalıdır. $q \equiv 3 \pmod 4$ olan bir $q$ asalı da öyledir: tersinir olmayan ve ilişkili eleman da olmayan bir $\beta$ çarpanının normu $q$ olurdu, ama $q$ iki karenin toplamı değildir. Son olarak, bir $\varepsilon$ tersinir elemanı için $a - bi = \varepsilon (a + bi)$ ise dört tersinir elemanı denemek $a = 0$, $b = 0$ ya da $a = \pm b$ verir; $a^2 + b^2$ tek sayı olan bir asal olduğundan bu imkânsızdır.
:::

::: lean thm:sqs-gaussian-primes
:::

@fig:sqs-gaussian-plane içindeki resim, normu 400'ün altında olan Gauss asallarını gösterir. Tersinir elemanlarla çarpma ve eşlenik alma asalları asallara götürdüğü için resim, karenin simetrileri altında değişmez.

::: figure fig:sqs-gaussian-plane {fig=t1-sqs-gaussian-plane width=0.7}
$a^2 + b^2 < 400$ olan 316 Gauss asalı $a + bi$. Eksenler üzerinde (turuncu) 19'a kadar $q \equiv 3 \pmod 4$ asalları ve onların ilişkili elemanları durur. Diğerlerinin normu asaldır: 2 ya da $p \equiv 1 \pmod 4$ olan bir $p$.
:::

Şimdi @prop:sqs-r2 önermesini ispatlayabiliriz. $n = 2^c \prod p_j^{e_j} \prod q_k^{f_k}$ yazın ve $p_j = \pi_j \bar\pi_j$ olsun. $x + yi$ sayısının normu $n$ ise asal çarpanlarına ayrılışı şu biçimdedir:
$$
x + yi = \varepsilon \, (1 + i)^c \prod_j \pi_j^{u_j} \bar\pi_j^{\,e_j - u_j} \prod_k q_k^{f_k / 2} ,
$$
çünkü normların çarpımı $n$ olmalıdır. Her $q_k$ normu $q_k^2$ olan bir Gauss asalıdır, bu yüzden bütün $f_k$'ler çift olmalıdır. Tersine, $\varepsilon$ tersinir elemanının ve $0 \leq u_j \leq e_j$ değerlerinin her seçimi bir nokta verir ve tek türlü çarpanlara ayırma sayesinde farklı seçimler farklı noktalar verir. Böylece bütün $f_k$ çiftse $r_2(n) = 4 \prod (e_j + 1)$, değilse 0 olur.

## x ve y'yi hızlı bulmak

Gauss tam sayılarında en büyük ortak bölen, $p = x^2 + y^2$ yazılışını yaklaşık $\log p$ adımda bulur.

::: algorithm alg:sqs-two-squares (Bir asal, iki karenin toplamı olarak)
1. girdi: $p \equiv 1 \pmod 4$ olan bir $p$ asalı
2. $c = 2, 3, 4, \dots$ değerlerini deneyerek $\left(\frac{c}{p}\right) = -1$ olan bir $c$ bulun
3. $a = c^{(p-1)/4} \bmod p$ olsun
4. $x + yi$, @alg:sqs-gaussian-gcd algoritmasıyla bulunan, $p$ ile $a + i$'nin bir en büyük ortak böleni olsun
5. $(|x|, |y|)$ ikilisini döndürün
:::

Euler ölçütüne göre $a^2 = c^{(p-1)/2} \equiv -1 \pmod p$ olur. Yani $p \mid a^2 + 1 = (a + i)(a - i)$ olur. @thm:sqs-gaussian-primes gereğince $p = \pi \bar\pi$ ve $N(\pi) = p$ olur, ayrıca $\pi$, $a + i$ ya da $a - i$ sayısını böler. İkinci durumda $\bar\pi$, $a + i$ sayısını böler. Hangisi olursa olsun, $\gamma$ en büyük ortak böleninin normu $p$ olan bir çarpanı vardır. Ama $p \nmid a + i$ olur, çünkü $(a + i)/p$ sayısının sanal kısmı $1/p$'dir. Yani $\gamma$, $p$'nin ilişkili elemanı değildir ve $N(\gamma) = p$ olur. $p = 13$ ve $a = 5$ için bir bölme $13 = 3 (5 + i) + (-2 - 3i)$ verir ve sonraki bölmenin kalanı 0'dır. Yani $13 = 2^2 + 3^2$ olur. `squares` Go paketi bu algoritmayı izler.

```go file=examples/T1/squares/squares.go region=gcd
    for w != (Gauss{}) {
        k := Quo(z, w)            // the lattice point nearest to z/w
        z, w = w, z.Sub(k.Mul(w)) // the remainder has norm at most N(w)/2
    }
    return z
```

::: check chk:sqs-gaussian
1. $N(3 + 4i)$ değerini hesaplayın ve $3 + 4i$ sayısını Gauss asallarının çarpımı olarak yazın.
2. 2, 3, 7 ve 13 sayılarından hangileri Gauss asalıdır?
3. $7 + 5i$ sayısını $2 + i$ sayısına, @prop:sqs-gaussian-division önermesindeki gibi kalanlı bölün.
:::
