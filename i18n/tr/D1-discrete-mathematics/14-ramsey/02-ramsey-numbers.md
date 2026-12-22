---
title: Ramsey sayıları
source: content/D1-discrete-mathematics/14-ramsey/02-ramsey-numbers.md
source_hash: "d9a8d66b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parti problemi üç arkadaşı ya da üç yabancıyı arar. Şimdi $s$ karşılıklı arkadaşı ya da $t$ karşılıklı yabancıyı arayın. İkisinden birini zorunlu kılan bir parti büyüklüğü her zaman var mıdır? @thm:r33 ispatı bir köşenin komşularına baktı. Aynı fikir tümevarımla birlikte kullanılınca soruyu yanıtlar.

## Varlık

$K_n$'nin ayrıtlarının kırmızı ve mavi her boyamasında kırmızı bir $K_s$ ya da mavi bir $K_t$ varsa, $K_n$'nin $(s, t)$ özelliğine sahip olduğunu söyleriz. $K_n$ $(s, t)$ özelliğine sahipse ve $m \ge n$ ise $K_m$ de bu özelliğe sahiptir. $K_m$'nin bir boyaması, köşelerinden herhangi $n$ tanesi arasındaki ayrıtları da boyar ve bu $n$ köşe kırmızı $K_s$'yi ya da mavi $K_t$'yi içerir.

::: lemma lem:ram-split (Bir köşede ayırma)
$s, t \ge 2$ olsun. $K_a$ $(s - 1, t)$ özelliğine ve $K_b$ $(s, t - 1)$ özelliğine sahip olsun. O zaman $K_{a + b}$ $(s, t)$ özelliğine sahiptir.
:::

::: proof
$K_{a + b}$'nin ayrıtlarının bir boyamasını ve bir $v$ köşesini alın. $A$, $v$'ye kırmızı bir ayrıtla bağlı köşelerin kümesi, $B$ ise $v$'ye mavi bir ayrıtla bağlı köşelerin kümesi olsun. Diğer $a + b - 1$ köşenin her biri $A$ ile $B$'den tam birinde bulunur, bu yüzden $|A| + |B| = a + b - 1$. O zaman $|A| \ge a$ ya da $|B| \ge b$ olur, çünkü aksi hâlde $|A| + |B| \le a + b - 2$ olurdu.

$|A| \ge a$ olsun. $A$'nın içindeki ayrıtlar kırmızı bir $K_{s-1}$ ya da mavi bir $K_t$ içerir. Mavi bir $K_t$ istediğimiz şeydir. $A$ içindeki kırmızı bir $K_{s-1}$, $v$ ile birlikte kırmızı bir $K_s$ olur, çünkü $v$'den $A$'ya giden her ayrıt kırmızıdır. $|B| \ge b$ durumu, renkler yer değiştirerek aynıdır: $B$ içindeki mavi bir $K_{t-1}$ ve $v$, mavi bir $K_t$ oluşturur.
:::

::: lean lem:ram-split
:::

@fig:ramsey-recursion bu ayırmayı gösteriyor. @thm:r33 ispatı, bu lemmanın $s = t = 3$ ve $a = b = 3$ için hâlidir: $K_3$ $(2, 3)$ özelliğine sahiptir, çünkü bir üçgenin boyamasında kırmızı bir ayrıt vardır ya da üçgen mavidir.

::: figure fig:ramsey-recursion {fig=d1-ramsey-recursion width=0.85}
@lem:ram-split ispatındaki ayırma. $v$'den çıkan kırmızı ayrıtlar $A$ kümesine, mavi ayrıtlar $B$ kümesine gider. $A$ kırmızı bir $K_{s-1}$ içeriyorsa $v$ onu kırmızı bir $K_s$'ye tamamlar. $B$ mavi bir $K_{t-1}$ içeriyorsa $v$ onu mavi bir $K_t$'ye tamamlar.
:::

::: theorem thm:ramsey-finite (İki renk için Ramsey teoremi)
Her $s, t \ge 1$ tam sayısı için $K_n$'nin $(s, t)$ özelliğine sahip olduğu bir $n$ vardır.
:::

::: proof
$s + t$ üzerinden tümevarım kullanırız. $s = 1$ ise $n = 1$ işe yarar: tek bir köşe kırmızı bir $K_1$'dir. $t = 1$ ise $n = 1$ aynı biçimde işe yarar. Şimdi $s, t \ge 2$ olsun ve iddianın toplamı daha küçük olan bütün ikililer için geçerli olduğunu varsayalım. O zaman bir $K_a$ $(s - 1, t)$ özelliğine ve bir $K_b$ $(s, t - 1)$ özelliğine sahiptir. @lem:ram-split gereğince $K_{a + b}$ $(s, t)$ özelliğine sahiptir.
:::

::: lean thm:ramsey-finite
:::

## Ramsey sayısı

::: definition def:ramsey-number (Ramsey sayısı)
$s, t \ge 1$ olsun. $K_n$'nin ayrıtlarının kırmızı ve mavi her boyamasında kırmızı bir $K_s$ ya da mavi bir $K_t$ bulunmasını sağlayan en küçük $n$ sayısına **Ramsey sayısı** (Ramsey number) denir ve $R(s, t)$ ile gösterilir.
:::

::: lean def:ramsey-number
:::

@thm:ramsey-finite gereğince böyle bir $n$ vardır, dolayısıyla en küçüğü de vardır. $R(s, t) \le n$ olduğunu ispatlamak için $K_n$'nin her boyamasında kırmızı bir $K_s$ ya da mavi bir $K_t$ olduğunu gösterirsiniz. $R(s, t) > n$ olduğunu ispatlamak için ikisini de içermeyen bir $K_n$ boyaması verirsiniz. @thm:r33 ve @ex:ram-k5 gereğince $R(3, 3) = 6$.

Çizge diliyle $R(s, t)$, $n$ köşeli her çizgenin büyüklüğü $s$ olan bir klik ya da büyüklüğü $t$ olan bir bağımsız küme içerdiği en küçük $n$'dir.

::: proposition prop:ram-small (İlk değerler)
$s, t \ge 1$ olsun.

1. $R(s, t) = R(t, s)$.
2. $R(1, t) = 1$ ve $R(2, t) = t$.
:::

::: proof
1. Her boyamada iki rengi değiştirin. Kırmızı bir $K_s$ ya da mavi bir $K_t$, mavi bir $K_s$ ya da kırmızı bir $K_t$ olur.
2. Tek bir köşe kırmızı bir $K_1$'dir, bu yüzden $R(1, t) = 1$. $R(2, t)$ için $K_t$'nin ayrıtlarını boyayın. Bir ayrıt kırmızıysa kırmızı bir $K_2$'dir. Hiçbir ayrıt kırmızı değilse $K_t$'nin tamamı mavi bir $K_t$'dir. Yani $R(2, t) \le t$. $t \ge 2$ için, bütün ayrıtları mavi olan $K_{t-1}$ boyamasında kırmızı $K_2$ de mavi $K_t$ de yoktur, bu yüzden $R(2, t) > t - 1$. $t = 1$ için madde 1 gereğince $R(2, 1) = 1$.
:::

::: lean prop:ram-small
:::

## Bir üst sınır

::: theorem thm:ramsey-upper-bound (Ramsey sayıları için üst sınırlar)
$s, t \ge 2$ olsun. O zaman
$$ R(s, t) \le R(s - 1, t) + R(s, t - 1) , $$ {#eq:ram-recursion}
ve her $s, t \ge 1$ için
$$ R(s, t) \le \binom{s + t - 2}{s - 1} . $$ {#eq:ram-binomial}
:::

::: proof
@eq:ram-recursion için $a = R(s - 1, t)$ ve $b = R(s, t - 1)$ olsun. O zaman $K_a$ $(s - 1, t)$ özelliğine ve $K_b$ $(s, t - 1)$ özelliğine sahiptir. @lem:ram-split gereğince $K_{a + b}$ $(s, t)$ özelliğine sahiptir, dolayısıyla $R(s, t) \le a + b$.

@eq:ram-binomial için $s + t$ üzerinden tümevarım kullanırız. $s = 1$ ise sağ taraf $\binom{t - 1}{0} = 1 = R(1, t)$'dir. $t = 1$ ise $\binom{s - 1}{s - 1} = 1 = R(s, 1)$'dir. $s, t \ge 2$ için @eq:ram-recursion, tümevarım hipotezi ve Pascal kuralı şunu verir:
$$ R(s, t) \le \binom{s + t - 3}{s - 2} + \binom{s + t - 3}{s - 1} = \binom{s + t - 2}{s - 1} . $$
:::

::: lean thm:ramsey-upper-bound
:::

İndirgeme bağıntısı $R(3, 4) \le R(2, 4) + R(3, 3) = 4 + 6 = 10$ ve $R(4, 4) \le 10 + 10 = 20$ verir. Gerçek değerler $R(3, 4) = 9$ ve $R(4, 4) = 18$'dir. Bir parite argümanı, sağ taraftaki iki terim de çiftse bağıntıyı bir birim iyileştirir (@exr:ram-r34).

$s = t = k$ için @eq:ram-binomial sınırı, merkezî binom katsayısı $\binom{2k - 2}{k - 1}$'dir. Bu sayı $4^{k-1}$'den küçüktür, çünkü Pascal üçgeninin $2k - 2$. satırının tamamının toplamı $2^{2k-2}$'dir (@cor:bin-row-sum). Yani
$$ R(k, k) < 4^{k - 1} . $$ {#eq:ram-four-k}

## Bilinen değerler

@fig:ramsey-table, küçük $s$ ve $t$ için bilinenleri toplar. Her kesin değer iki ispat ister: alt sınır için bir boyama ve daha büyük her boyamanın başarısız olduğunu gösteren bir argüman. $R(4, 5) = 25$ için ikinci ispat büyük bir bilgisayar aramasıydı [@radziszowski2026].

::: figure fig:ramsey-table {fig=d1-ramsey-table width=0.9}
$3 \le s \le t$ için bilinen Ramsey sayıları $R(s, t)$. Tek bir sayı kesin değerdir, bir aralık bilinen en iyi sınırları verir, soru işareti ise bilinmeyen bir değeri gösterir. Gri sayılar @eq:ram-binomial binom sınırlarıdır ve gerçek değerlerden çok daha hızlı büyür.
:::

Bir bilgisayar, geri izleme ile iyi boyamalar bulabilir. Ayrıtları sabit bir sırayla tek tek boyar. Her adımdan sonra yeni ayrıtın kırmızı bir $K_s$ ya da mavi bir $K_t$ tamamlayıp tamamlamadığını kontrol eder. Tamamlıyorsa öbür rengi dener ya da geri döner.

::: algorithm alg:ramsey-search (Boyama için geri izlemeli arama)
Girdi: $n$, $s$ ve $t$ tam sayıları. Çıktı: $K_n$'nin kırmızı $K_s$ ve mavi $K_t$ içermeyen bir boyaması ya da böyle bir boyamanın olmadığı yanıtı.

1. $i < j$ olan $\{i, j\}$ ayrıtlarını $j$ sırasına, $j$ eşitse $i$ sırasına göre listeleyin.
2. Listede ilerleyin. Sıradaki ayrıta kırmızı rengi verin ve bu ayrıtı içeren, yalnızca boyanmış ayrıtları olan köşe kümelerini kontrol edin. Bunlardan biri kırmızı bir $K_s$ ise rengi maviye çevirin ve mavi bir $K_t$ için kontrol edin.
3. İki renk de başarısız olursa önceki ayrıta geri dönün. O kırmızıysa maviye çevirin ve yeniden kontrol edin. Maviyse bir ayrıt daha geri gidin. İlk ayrıtın da gerisine geçerseniz boyamanın olmadığını bildirin.
4. Bütün ayrıtlar boyanmışsa boyamayı bildirin.
:::

::: lean alg:ramsey-search
:::

`examples/D1/ramsey` içindeki Go fonksiyonu `Search`, @alg:ramsey-search algoritmasını uygular. $\{i, j\}$ ayrıtı boyanırken $j$ köşesindeki boyalı ayrıtlar, $0, \dots, i - 1$ köşelerinden gelenlerdir. Bu yüzden $\{i, j\}$ üzerinden geçen $c$ renginde yeni bir klik, $i$, $j$ ve $i$ ile $j$'nin o renkteki $w < i$ ortak komşuları arasındaki $c$ renginde bir klikten oluşur:

```go file=examples/D1/ramsey/ramsey.go region=search
size := [2]int{s, t} // the forbidden clique size of each color
var place func(e int) bool
place = func(e int) bool {
    if e == len(edges) {
        return true // all edges are colored
    }
    i, j := edges[e][0], edges[e][1]
    for _, c := range []int{Red, Blue} {
        col[i][j], col[j][i] = c, c
        if !closes(col, i, j, c, size[c]) && place(e+1) {
            return true
        }
    }
    return false // both colors fail: go back
}
```

$s = t = 3$ ile $K_5$ üzerinde arama, @ex:ram-k5 boyamasına benzer bir boyama bulur ve $K_6$ üzerinde böyle bir boyamanın olmadığını ispatlar. $s = 3$ ve $t = 4$ ile $K_8$ üzerinde bir saniyenin küçük bir bölümünde bir boyama bulur ve bu, $R(3, 4) > 8$ olduğunu gösterir. $K_{17}$ üzerinde $R(4, 4)$ için aynı arama sunucumuzda beş dakika içinde bitmedi ve @exr:ram-search bunun yerine bir inşa kullanır.

::: check chk:ram-numbers
1. $R(3, 5)$ ve $R(4, 5)$ için sınır bulmak üzere @eq:ram-recursion ve @prop:ram-small kullanın.
2. $R(5, 5)$ için @eq:ram-binomial sınırını hesaplayın ve @fig:ramsey-table ile karşılaştırın.
3. $R(s, t) = R(t, s)$ olduğunu çizge diliyle açıklayın.
:::
