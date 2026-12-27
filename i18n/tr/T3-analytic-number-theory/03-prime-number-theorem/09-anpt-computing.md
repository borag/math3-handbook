---
title: "π(x)'i hesaplamak"
source: content/T3-analytic-number-theory/03-prime-number-theorem/09-anpt-computing.md
source_hash: "e6f5a2de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi(10^{10})$'u bulmak için $10^{10}$'a kadar bütün sayıları elekten geçirebilirdiniz. Ama biz asalların listesini değil, yalnızca sayısını istiyoruz. Legendre, liste olmadan sayan bir formül buldu.

## Legendre'ın formülü

$p_1 = 2$, $p_2 = 3$ ve böyle devam etsin. $\phi(v, a)$, 1'den $v$'ye kadar olan ve $p_1, \dots, p_a$ asallarından hiçbirinin bölmediği tam sayıların sayısı olsun. İlk $a - 1$ asalın bıraktığı sayılarla başlayın. Bunların arasından $p_a$'nın katlarını çıkarın. Bunlar $p_a m$'lerdir; burada $m \le \frac{v}{p_a}$, yine ilk $a - 1$ asalın bölmediği bir sayıdır. Demek ki
$$ \phi(v, a) = \phi(v, a - 1) - \phi\Big( \Big\lfloor \frac{v}{p_a} \Big\rfloor, a - 1 \Big) , \qquad \phi(v, 0) = v . $$ {#eq:anpt-legendre}
$a = \pi(\sqrt x)$ ise $x$'e kadar geriye kalan sayılar 1 ve $\sqrt x$'in üzerindeki asallardır. Demek ki $\pi(x) = \phi(x, a) + a - 1$'dir. @fig:anpt-legendre hesabı $x = 100$ için gösteriyor: işaretli toplam $\phi(100, 4) = 22$ ve $\pi(100) = 22 + 4 - 1 = 25$'tir.

::: figure fig:anpt-legendre {fig=t3-anpt-legendre width=1}
$\phi(100, 4)$ için Legendre'ın indirgeme bağıntısı. Düz bir dal sayıyı olduğu gibi bırakır. Kesikli bir dal onu, kalanı atarak, o düzeyin asalına böler ve işareti değiştirir. En alttaki sayıların, işaretleriyle, toplamı 22'dir.
:::

Ağacın $2^a$'ya kadar yaprağı vardır ve $x = 10^6$ için $a = 168$'dir. Ama içindeki sayılara bakın. $\big\lfloor \frac{\lfloor x/k \rfloor}{p} \big\rfloor = \big\lfloor \frac{x}{kp} \big\rfloor$ olduğundan, her biri bir $k$ için $\big\lfloor \frac xk \big\rfloor$'dır. Bu biçimde en çok $2 \sqrt x$ farklı sayı vardır: en çok $\sqrt x$ tanesinde $k \le \sqrt x$'tir ve ötekiler $\sqrt x$'ten küçüktür. Bu yüzden ağacı düzey düzey gezer ve bu sayıların her biri için bir tablo elemanı tutarız.

$S(v)$, $2 \le n \le v$ aralığındaki, ya asal olan ya da o ana kadar kullanılan asalların bölmediği $n$'lerin sayısı olsun. Başlangıçta $S(v) = v - 1$'dir. Bir $p$ asalı, $m \ge p$'nin daha küçük bir asal çarpanı olmadığı $pm$ sayılarını çıkarır. Bunlardan $S(\lfloor \frac vp \rfloor) - S(p - 1)$ tane, $v < p^2$ ise hiç yoktur.

::: algorithm alg:anpt-prime-count (x'e kadar olan asalların sayısı)
**Girdi:** bir $x \ge 1$ tam sayısı.

1. $V$, $1 \le k \le x$ için bütün $\lfloor \frac xk \rfloor$'ların kümesi olsun ve $v \in V$ için $S(v) = v - 1$ alın
2. $p^2 \le x$ olduğu sürece $p = 2, 3, \dots$ için
   | $S(p) = S(p - 1)$ ise $p$ asal değildir, bir sonraki $p$'ye geçin
   | $v \ge p^2$ olan bütün $v \in V$ için, en büyükten en küçüğe doğru,
   | $S(v) = S(v) - \big( S(\lfloor \frac vp \rfloor) - S(p - 1) \big)$ alın

**Çıktı:** $S(x) = \pi(x)$.
:::

Büyükten küçüğe olan sıra önemlidir: sağdaki $S(\lfloor \frac vp \rfloor)$ elemanı eski olanı olmalıdır.

```go file=examples/T3/pnt/count.go region=count
// PrimeCount returns the number of primes up to x >= 1, and the number of
// subtractions that it needed. It uses about 2 sqrt(x) numbers of memory.
func PrimeCount(x int) (count, steps int) {
    r := isqrt(x)
    small := make([]int, r+1) // small[v] is the count for v
    large := make([]int, r+1) // large[k] is the count for x/k
    for i := 1; i <= r; i++ {
        small[i], large[i] = i-1, x/i-1
    }
    for p := 2; p <= r; p++ {
        if small[p] == small[p-1] {
            continue // p is not a prime
        }
        before := small[p-1] // the number of primes below p
        for k := 1; k <= r && x/k >= p*p; k++ {
            if k*p <= r {
                large[k] -= large[k*p] - before
            } else {
                large[k] -= small[x/(k*p)] - before
            }
            steps++
        }
        for v := r; v >= p*p; v-- {
            small[v] -= small[v/p] - before
            steps++
        }
    }
    return large[1], steps
}
```

Kaç çıkarma vardır? $V$ kümesinin en çok $2 \sqrt x$ elemanı vardır, dolayısıyla $p \le x^{1/4}$ asalları birlikte en çok $2 x^{3/4}$ adım verir. $p > x^{1/4}$ için bir $\lfloor \frac xk \rfloor \ge p^2$ değerinde $k \le \frac{x}{p^2}$'dir, dolayısıyla en çok $\frac{x}{p^2}$ adım vardır. $\frac{1}{n^2}$'nin $n > y$ üzerinden toplamı en çok $\frac{1}{\lfloor y \rfloor} \le \frac2y$'dir, dolayısıyla bu asallar da en çok $2x^{3/4}$ adım verir. Toplam $O(x^{3/4})$'tür.

## Bir seriyle logaritmik integral

$t = e^v$ ile $\operatorname{li}(x)$ integrali $\int_{\log 2}^{\log x} \frac{e^v}{v}\, dv$ olur. $e^v$'nin serisi sınırlı aralıklarda düzgün yakınsar, dolayısıyla terim terim integral alabiliriz:
$$ \operatorname{li}(x) = \log \log x - \log \log 2 + \sum_{k = 1}^\infty \frac{\log^k x - \log^k 2}{k \cdot k!} . $$ {#eq:anpt-li-series}
@eq:anpt-li-expansion açılımının aksine bu seri her $x \ge 2$ için yakınsar ve bütün terimleri $\ge 0$'dır, dolayısıyla birbirini götüren basamak yoktur.

::: algorithm alg:anpt-li (Logaritmik integral)
**Girdi:** bir $x \ge 2$ gerçek sayısı ve bir $K$ terim sayısı, örneğin $K = \lceil 3 \log x \rceil + 50$.

1. $u = \log x$, $a = \log 2$, $r = 1$, $q = 1$ ve $s = \log \frac ua$ alın
2. $k = 1, \dots, K$ için
   | $r$'yi $\frac uk$ ile, $q$'yu $\frac ak$ ile çarpın; böylece $r = \frac{u^k}{k!}$ ve $q = \frac{a^k}{k!}$ olur
   | $s$'ye $\frac{r - q}{k}$ ekleyin

**Çıktı:** $\operatorname{li}(x)$ için bir değer olan $s$.
:::

$k = K$'den sonraki terimler küçüktür, çünkü orada $\frac uk \le \frac13$'tür. $x = 10^6$ için program $78\,626.504$ verir.

## Yarış

| $x$ | $\pi(x)$ | $\operatorname{li}(x) - \pi(x)$ | adım | $x^{3/4}$ |
| --- | --- | --- | --- | --- |
| $10^6$ | 78 498 | 128.5 | 24 652 | 31 623 |
| $10^8$ | 5 761 455 | 753.3 | 614 552 | 1 000 000 |
| $10^9$ | 50 847 534 | 1 699.9 | 3 092 168 | 5 623 413 |
| $10^{10}$ | 455 052 511 | 3 102.5 | 15 697 618 | 31 622 777 |
| $10^{12}$ | 37 607 912 018 | 38 261.8 | 413 540 485 | 1 000 000 000 |

$x = 10^{12}$ için $\operatorname{li}(x)$ sayısı $\pi(x)$'in ilk altı basamağını doğru verir. Tabloda fark her zaman pozitiftir. Bizim $\operatorname{li}$'mizle program, $8 \le x \le 10^6$ olan bütün $x$'ler için $\pi(x) < \operatorname{li}(x)$ bulur.

Bütün $x \ge 8$ için $\pi(x) < \operatorname{li}(x)$ midir? 1914'te Littlewood, $\pi(x) - \operatorname{li}(x)$ farkının sonsuz kez işaret değiştirdiğini ispatladı [@littlewood1914]. Demek ki $10^{12}$'ye kadar net görünen bir tablo yanlış resmi verir. Bölüm 7, hatayı $\zeta(s)$'nin sıfırlarıyla ilişkilendirir ve Littlewood'un teoremine geri döner.

::: check chk:anpt-computing
1. $\pi(30)$'u @eq:anpt-legendre ile hesaplayın.
2. $x = 100$ için algoritmada $V$'de hangi sayılar vardır? $p = 7$ için hangi elemanlar değişir?
3. $S(p) = S(p - 1)$ testi $p$'nin asal olup olmadığını neden ortaya çıkarır?
:::
