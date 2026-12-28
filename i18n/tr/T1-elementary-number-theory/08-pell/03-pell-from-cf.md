---
title: Sürekli kesirlerden çözümler
source: content/T1-elementary-number-theory/08-pell/03-pell-from-cf.md
source_hash: "04dab620"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her pozitif çözümde $x/y$ kesri $\sqrt d$ sayısına yakın bir yaklaşımdır. Bu kısım, çözümlerin $\sqrt d$ sayısının belirli yakınsayanlarından ibaret olduğunu ve dolayısıyla bir çözümün her zaman var olduğunu gösterir.

## Her çözüm bir yakınsayandır

::: lemma lem:pell-convergent (Çözümler yakınsayanlardır)
$x, y \geq 1$ ve $x^2 - d y^2 = \pm 1$ ise $x/y$, $\sqrt d$ sayısının bir $p_n/q_n$ yakınsayanıdır ve $x = p_n$, $y = q_n$ olur.
:::

::: proof
$d \geq 2$ ve $y \geq 1$ olduğundan $x^2 \geq d y^2 - 1 \geq y^2$ olur, yani $x \geq y$. O zaman $x + y\sqrt d \geq y(1 + \sqrt 2) > 2y$ ve
$$
\left| \frac{x}{y} - \sqrt d \right| = \frac{1}{y(x + y\sqrt d)} < \frac{1}{2y^2} .
$$
Legendre ölçütüne (@thm:cfr-legendre-criterion) göre $x/y$ bir yakınsayandır. $x$ ve $y$ sayılarının her ortak böleni $x^2 - d y^2 = \pm 1$ sayısını böler, bu yüzden $x/y$ kesri $p_n/q_n$ gibi en sade biçimdedir. İki payda da pozitif olduğundan $x = p_n$ ve $y = q_n$ olur.
:::

## Hangi yakınsayanlar çözümdür

$\sqrt d$ sayısını @prop:cfr-sqrt-algorithm önermesindeki tam sayı indirgeme bağıntısıyla, $P_0 = 0$ ve $Q_0 = 1$ değerlerinden başlayarak açın. Tam bölümler $x_n = (P_n + \sqrt d)/Q_n$ olur ve periyodun uzunluğu $k$'dir. $p_n^2 - d q_n^2$ değeri tablodan okunur.

::: lemma lem:pell-norm-q (Yakınsayanların normları)
Her $n \geq 0$ için $p_n^2 - d q_n^2 = (-1)^{n+1} Q_{n+1}$ olur.
:::

::: proof
@thm:cfr-recurrence gereğince $\sqrt d = (x_{n+1} p_n + p_{n-1})/(x_{n+1} q_n + q_{n-1})$ olur. $P = P_{n+1}$ ve $Q = Q_{n+1}$ yazın, $x_{n+1} = (P + \sqrt d)/Q$ koyun ve paydalardan kurtulun:
$$
d q_n + (P q_n + Q q_{n-1}) \sqrt d = (P p_n + Q p_{n-1}) + p_n \sqrt d .
$$
$\sqrt d$ irrasyonel olduğundan $d q_n = P p_n + Q p_{n-1}$ ve $p_n = P q_n + Q q_{n-1}$ olur. Buradan
$$
p_n^2 - d q_n^2 = p_n (P q_n + Q q_{n-1}) - q_n (P p_n + Q p_{n-1}) = Q (p_n q_{n-1} - p_{n-1} q_n) ,
$$
ayrıca @prop:cfr-determinant gereğince $p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$ olur.
:::

::: lemma lem:pell-q-one ($Q_j = 1$ olduğunda)
$j \geq 1$ için $Q_j > 0$ olur ve ancak ve ancak $k$, $j$'yi bölerse $Q_j = 1$ olur.
:::

::: proof
@sec:cfr-periodic kısmına göre $x_1 = 1/(\sqrt d - a_0)$ sayısının açılımı saf periyodiktir. Sonraki her $x_j$ de böyledir ve @prop:cfr-galois gereğince $j \geq 1$ olan her $x_j$ indirgenmiştir. İndirgenmiş bir $x_j$ için $x_j - x_j' = 2\sqrt d/Q_j > 0$ olur, yani $Q_j > 0$. $Q_j = 1$ ise $-1 < x_j' = P_j - \sqrt d < 0$ koşulu $P_j = a_0$ olmasını gerektirir, dolayısıyla $x_j = a_0 + \sqrt d = 2a_0 + (x_0 - a_0)$ olur. O zaman $x_j$ ile $x_0$'ın ilkinden sonraki kısmi bölümleri aynıdır, yani her $i \geq 1$ için $a_{j+i} = a_i$ olur ve $k$ sayısı $j$ sayısını böler. Tersine, @sec:cfr-periodic kısmına göre $x_k = a_0 + \sqrt d$, yani $Q_k = 1$ olur ve periyot bunu $k$'nin her katında yineler.
:::

$d = 61$ için @prop:cfr-sqrt-algorithm önermesinin tablosundaki paydalar şunlardır:
$$
Q_0, Q_1, \dots, Q_{11} = 1, 12, 3, 4, 9, 5, 5, 9, 4, 3, 12, 1 ,
$$
yakınsayanlar ise $n = 0, \dots, 10$ için $p_n^2 - 61 q_n^2 = -12, 3, -4, 9, -5, 5, -9, 4, -3, 12, -1$ değerlerini verir. $(p_{10}, q_{10}) = (29\,718, 3805)$ ikilisi $x^2 - 61 y^2 = -1$ denklemini sağlar.

::: theorem thm:pell-from-cf (Periyottan çözümler)
$\sqrt d$ sayısının periyodunun uzunluğu $k$ olsun. $x^2 - d y^2 = \pm 1$ denkleminin pozitif çözümleri, $j = 1, 2, 3, \dots$ için $(p_{jk-1}, q_{jk-1})$ ikilileri ve yalnızca bunlardır; ayrıca şu eşitlik geçerlidir:
$$
p_{jk-1}^2 - d q_{jk-1}^2 = (-1)^{jk} .
$$
:::

::: proof
@lem:pell-convergent gereğince her pozitif çözüm bir $(p_n, q_n)$ ikilisidir. @lem:pell-norm-q gereğince $p_n^2 - d q_n^2 = \pm 1$ olması, $Q_{n+1} > 0$ olduğundan $Q_{n+1} = 1$ demektir. @lem:pell-q-one gereğince bu, ancak ve ancak $n + 1 = jk$ ise gerçekleşir ve o zaman işaret $(-1)^{n+1} = (-1)^{jk}$ olur.
:::

::: theorem thm:pell-existence (Lagrange)
Tam kare olmayan her pozitif $d$ için $x^2 - d y^2 = 1$ Pell denkleminin bir pozitif çözümü vardır.
:::

::: proof
@thm:pell-from-cf teoreminde $j = 2$ alın: $(-1)^{2k} = 1$ olduğundan $(p_{2k-1}, q_{2k-1})$ denklemi sağlar.
:::

::: lean thm:pell-existence
:::

$k$ çiftse ilk periyot zaten $p_{k-1}^2 - d q_{k-1}^2 = 1$ verir. $k$ tek sayıysa ilk periyodun sonu $-1$, ikinci periyodun sonu $+1$ verir. $d = 61$ ve $k = 11$ için $p_{21}/q_{21}$ yakınsayanı $1\,766\,319\,049/226\,153\,980$ olur. @fig:pell-sizes içindeki resim, $d \leq 200$ için en küçük çözümün basamak sayısını gösterir.

::: figure fig:pell-sizes {fig=t1-pell-sizes width=0.95}
Tam kare olmayan $d \leq 200$ için $x^2 - d y^2 = 1$ denkleminin en küçük pozitif çözümü olan $x_1$ sayısının basamak sayısı. Rekorlar: 10 basamakla $d = 61$, 15 basamakla $d = 109$ ve 19 basamakla $d = 181$.
:::

::: algorithm alg:pell-fundamental (Sürekli kesirden en küçük çözüm)
1. girdi: tam kare olmayan bir $d > 0$
2. @prop:cfr-sqrt-algorithm ile $a_0$ ve $\sqrt d$ sayısının $a_1, \dots, a_k$ periyodunu hesaplayın
3. $k$ tek sayıysa periyodu bir kez daha yineleyin, böylece $2k$ terim olsun
4. @thm:cfr-recurrence teoremindeki indirgeme bağıntısını sondan bir önceki terime kadar uygulayın
5. son $(p, q)$ yakınsayanını döndürün
:::

Go fonksiyonu `Fundamental`, Bölüm 7'deki `contfrac` paketini ve büyük tam sayıları kullanır:

```go file=examples/T1/pell/pell.go region=fundamental
// Fundamental returns the fundamental solution (x, y) of x^2 - d y^2 = 1 for
// d > 0 not a square. With k the length of the period of the square root of
// d, it is the convergent p_{k-1}/q_{k-1} if k is even and p_{2k-1}/q_{2k-1}
// if k is odd.
func Fundamental(d int64) (x, y *big.Int) {
    a0, period := contfrac.Sqrt(d)
    k := len(period)
    a := []int64{a0}
    a = append(a, period...)
    if k%2 == 1 {
        a = append(a, period...)
    }
    p, q := contfrac.Convergents(contfrac.Ints(a[:len(a)-1]))
    return p[len(p)-1], q[len(q)-1]
}
```

Testler, her $d \leq 2000$ için sonucun denklemi sağladığını, ayrıca $d = 61$ ve $d = 109$ için değerleri kontrol eder.

::: check chk:pell-from-cf
1. $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$ açılımını kullanarak $x^2 - 7y^2 = 1$ denkleminin en küçük pozitif çözümünü bulun.
2. $d = 13$ için periyodun uzunluğu 5'tir. Hangi yakınsayanlar $x^2 - 13y^2 = -1$ denklemini, hangileri $x^2 - 13 y^2 = 1$ denklemini sağlar?
3. $x^2 - d y^2 = 2$ denklemi neden @lem:pell-convergent ile olduğu hâliyle ele alınamaz?
:::
