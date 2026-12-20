---
title: Açgözlü seçimler
source: content/D11-olympiad-combinatorics/11-construction-proofs/03-cons-greedy.md
source_hash: "3eca1b39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açgözlü bir yapı her adımda en iyi seçimi yapar ve asla geri dönmez. Hızlıdır ve anlatması kolaydır. Asıl iş ispattadır. Açgözlü kuralın hiçbir zaman tıkanmadığını ve sonucunun yeterince iyi olduğunu göstermeliyiz. Bazen kural başarısız olur ve küçük bir örnek bunun nerede olduğunu gösterir.

## Mısır kesirleri

Eski Mısır'ın yazıcıları kesirleri, paydaları birbirinden farklı $1/n$ birim kesirlerinin toplamı olarak yazardı. Örneğin $3/4 = 1/2 + 1/4$. 0 ile 1 arasındaki her kesir bu biçimde yazılabilir mi? Pisalı Leonardo, 1202 tarihli Liber Abaci kitabındaki kurallar arasında açgözlü bir kural verdi [@sigler2002]: kalandan büyük olmayan en büyük birim kesri alın ve bunu yineleyin.

::: proposition prop:cons-egyptian (Mısır kesirleri için açgözlü yöntem)
$p$ ve $q$, $p < q$ olan pozitif tam sayılar olsun. Açgözlü yöntem $p/q$ kesrini paydaları birbirinden farklı birim kesirlerin toplamı olarak yazar ve bunlardan en çok $p$ tanesini kullanır.
:::

::: proof
$r = p/q$ en sade biçimde yazılmış kalan olsun ve $0 < r < 1$ olsun. $1/n \le r$ koşulunu sağlayan en büyük $1/n$ birim kesrinde $n = \lceil q/p \rceil$ olur. Yani $n - 1 < q/p \le n$ ve buradan şu elde edilir:

$$
(n - 1) p < q \le np \qquad \text{ve} \qquad \frac{1}{n} \le \frac{p}{q} < \frac{1}{n - 1}.
$$ {#eq:cons-ceiling}

$p < q$ olduğu için $n \ge 2$ olur. Adımdan sonra kalan şudur:

$$
\frac{p}{q} - \frac{1}{n} = \frac{np - q}{qn}.
$$

Bu kesrin payı, @eq:cons-ceiling gereğince $0 \le np - q < p$ koşulunu sağlar ve kesri sadeleştirmek payı yalnızca azaltabilir. Yani kalanın payı her adımda küçülür. Sonsuza kadar küçülemez, bu yüzden en çok $p$ adım sonra kalan 0 olur ve yöntem durur.

Paydalar birbirinden farklıdır. @eq:cons-ceiling gereğince kalan şundan küçüktür:

$$
\frac{1}{n - 1} - \frac{1}{n} = \frac{1}{n(n - 1)} \le \frac{1}{n}.
$$

Dolayısıyla bir sonraki birim kesir $1/n$'den küçüktür ve paydası $n$'den büyüktür. Paydalar her adımda büyür.
:::

Pay, Bölüm 3'teki gibi bir monovaryanttır: her adımda küçülen bir doğal sayıdır. J. J. Sylvester bu ispatı 1880'de verdi [@sylvester1880]. @fig:cons-greedy içindeki sol taraf yöntemi $7/15$ üzerinde gösteriyor. İlk adım $1/3$'ü alır ve $2/15$ bırakır. İkinci adım $\lceil 15/2 \rceil = 8$ olduğu için $1/8$'i alır ve $1/120$ bırakır. Yani $7/15 = 1/3 + 1/8 + 1/120$.

::: figure fig:cons-greedy {fig=d11-cons-greedy}
Sol: açgözlü yöntem $7/15$ kesrini $1/3 + 1/8 + 1/120$ olarak yazar. Üstteki şeridin uzunluğu 1'dir ve $7/15$'i boyalıdır. Altında üç birim kesir aynı uzunluğu doldurur. Sonuncusu çok ince bir parçadır. Sağ: değerleri 1, 3 ve 4 olan madenî paralar ve 6 tutarı. Açgözlü yöntem sığan en büyük parayı alır ve üç para kullanır, $4 + 1 + 1$. Oysa iki para, $3 + 3$, yeterlidir.
:::

İspat $p$ terimlik bir sınır verir. Yöntem her zaman az terim ya da küçük payda kullanmaz. $5/121$ için açgözlü yöntem şunu verir:

$$
\frac{5}{121} = \frac{1}{25} + \frac{1}{757} + \frac{1}{763309} + \frac{1}{873960180913} + \frac{1}{1527612795642093418846225},
$$

oysa $5/121 = 1/33 + 1/121 + 1/363$ üç terim ve küçük paydalar kullanır. Açgözlü yöntem bir açılımın var olduğunu ispatlar. En iyisini bulmaz.

examples/D11/debruijn içindeki program yöntemi her büyüklükteki kesin kesirlerle çalıştırır. Kalan r, en sade biçimde bir a/b kesridir ve $\lceil b/a \rceil$, $\lfloor (b + a - 1)/a \rfloor$ olarak hesaplanır.

```go file=examples/D11/debruijn/debruijn.go region=greedy
for r.Sign() > 0 {
    a, b := r.Num(), r.Denom()
    n := new(big.Int).Add(b, new(big.Int).Sub(a, big.NewInt(1)))
    n.Quo(n, a) // n = ceil(b/a)
    dens = append(dens, n)
    r.Sub(r, new(big.Rat).SetFrac(big.NewInt(1), n))
}
```

Testler programı paydası 60'a kadar olan her kesirde çalıştırır. Her seferinde paydalar artar, toplam doğrudur ve en çok $p$ terim vardır.

## Açgözlü yöntem başarısız olduğunda

Bir tutarı madenî paralarla, mümkün olan en az para kullanarak ödeyin. Açgözlü kural, sığan en büyük parayı tekrar tekrar alır. Değerleri 1, 3 ve 4 olan paralarla 6 tutarı başarısızlığı gösterir: açgözlü yöntem $4 + 1 + 1$ ile üç parayla öder, oysa $3 + 3$ iki para kullanır. @fig:cons-greedy içindeki sağ taraf ikisini de gösteriyor. 1, 2, 5 ve 10 paralarıyla açgözlü yöntem her zaman en iyisidir ve @exr:cons-coins-best bunu bir değiştirme argümanıyla ispatlar.

Açgözlü bir kural en iyi sonucu vermeyebilir ve yine de yeterince iyi olabilir. D1'deki [[greedy-coloring|açgözlü boyama]] (@alg:greedy-coloring) köşeleri tek tek boyar ve her birini hiçbir komşusunda henüz bulunmayan en küçük renkle boyar. Gerekenden çok renk kullanabilir ama $\Delta + 1$'den çok kullanmaz. Burada $\Delta$ en büyük derecedir. Bu türden ikinci bir örnek şudur.

::: example ex:cons-independent (Hiç ayrıtı olmayan büyük bir küme)
Bir çizgenin köşelerinden oluşan bir küme, köşelerinden hiçbir ikisini bir ayrıt birleştirmiyorsa bağımsızdır. Bir çizgenin $n$ köşesi olsun ve her köşenin derecesi en çok $\Delta$ olsun. O zaman çizgenin en az $n/(\Delta + 1)$ köşeli bir bağımsız kümesi vardır.

Açgözlü kural şudur: herhangi bir köşe seçin, kümeye koyun ve komşularıyla birlikte silin. Köşe kaldıkça bunu yineleyin. Seçilen köşeler bağımsızdır, çünkü seçilen her köşenin komşuları bir sonraki seçimden önce silinmiştir. Her adım en çok $\Delta + 1$ köşe siler, bu yüzden en az $n/(\Delta + 1)$ adım vardır ve kümenin en az $n/(\Delta + 1)$ köşesi olur.
:::

Sınır keskindir: $K_{\Delta + 1}$ tam çizgesinin $n/(\Delta + 1)$ kopyasından oluşan bir çizgenin daha büyük bir bağımsız kümesi yoktur, çünkü her kopya köşelerinden en çok birini içerir. @exr:cons-caro-wei açgözlü kuralın daha dikkatli seçim yapmasını sağlar ve dereceler farklı olduğunda daha iyi bir sınır elde eder.

::: check chk:cons-greedy
1. Açgözlü yöntemi $3/7$ üzerinde çalıştırın.
2. @eq:cons-ceiling neden $n \ge 2$ verir?
3. 1, 3 ve 4 paralarıyla açgözlü yöntemin başarısız olduğu en küçük tutarı bulun.
4. @ex:cons-independent içindeki kuralı $C_6$ döngü çizgesine uygulayın. Seçimlere bağlı olarak kümenin büyüklüğü ne olabilir ve sınır ne vaat eder?
:::
