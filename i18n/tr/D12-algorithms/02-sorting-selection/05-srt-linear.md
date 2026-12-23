---
title: Doğrusal zamanda sıralama
source: content/D12-algorithms/02-sorting-selection/05-srt-linear.md
source_hash: "be488d2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:srt-lower-bound içindeki alt sınırlar, anahtarlar hakkında yalnızca karşılaştırmalarla bilgi edinen yöntemler için geçerlidir. Birçok anahtar küçük tam sayıdır: yaşlar, notlar ya da daha uzun bir anahtarın basamakları gibi. O zaman bir algoritma bir anahtarı bir dizide indis olarak kullanabilir ve böyle bir adımın iki değil $k$ sonucu olabilir. Bu kısım tam sayıları bu yolla doğrusal zamanda sıralar ve rastgele gerçek sayıları doğrusal beklenen zamanda sıralar.

## Sayarak sıralama

Anahtarların $\{0, 1, \dots, k - 1\}$ kümesinden tam sayılar olduğunu varsayın. Her anahtara sahip kaç kayıt olduğunu sayın. Sonra $v$ anahtarlı kayıtlar, daha küçük anahtarlı bütün kayıtlardan sonraki konumlara gider.

::: algorithm alg:srt-counting-sort (Sayarak sıralama)
1. anahtarları $\{0, \dots, k - 1\}$ kümesinde olan $a_0, \dots, a_{n-1}$ kayıtları verilsin, $c_0 = c_1 = \dots = c_k = 0$ olsun
2. $i = 0$ değerinden $n - 1$ değerine kadar her $i$ için $c_{v+1}$'e 1 ekleyin; burada $v$, $a_i$ kaydının anahtarıdır
3. $v = 1$ değerinden $k$ değerine kadar her $v$ için $c_v$'ye $c_{v-1}$ ekleyin
4. $i = 0$ değerinden $n - 1$ değerine kadar, bu sırayla her $i$ için
5. | $v$, $a_i$ kaydının anahtarı olsun; $a_i$ kaydını $b_{c_v}$ içine koyun ve $c_v$'ye 1 ekleyin
6. $b_0, \dots, b_{n-1}$ kayıtlarını döndürün
:::

3\. satırdan sonra $c_v$, anahtarı $v$'den küçük olan kayıtların sayısıdır. Bu da çıktıda $v$ anahtarı için ilk konumdur. 5. satır her anahtarın konumlarını soldan, girdideki sırayla doldurur. Böylece **sayarak sıralama** (counting sort) kayıtları anahtara göre sıralı döndürür ve kararlıdır. Anahtarları hiç karşılaştırmaz. 1 ve 3. satırlar $O(k)$ adım, 2, 4 ve 5. satırlar $O(n)$ adım sürer. Yöntem bu yüzden $O(n + k)$ adımda çalışır. İkinci $b$ dizisine ve $k + 1$ sayaca ihtiyaç duyar, dolayısıyla yerinde değildir. $k = O(n)$ olduğunda hızlıdır.

```go file=examples/D12/sorting/sorting.go region=counting-sort
func CountingSort(a []Item, k int) []Item {
    count := make([]int, k+1)
    for _, x := range a {
        count[x.Key+1]++
    }
    for v := 1; v <= k; v++ {
        count[v] += count[v-1] // count[v] = number of keys < v
    }
    out := make([]Item, len(a))
    for _, x := range a {
        out[count[x.Key]] = x
        count[x.Key]++
    }
    return out
}
```

Kararlılık yöntemin yan etkisi değil, asıl amacıdır. 4. satır $i = n - 1$ değerinden 0'a doğru çalışsa ve 5. satır konumları sağdan doldursa, yöntem yine kararlı olurdu. 4. satır aşağı doğru çalışırken 5. satır soldan doldursa, eşit anahtarlı kayıtların sırasını tersine çevirirdi. Aşağıdaki taban sıralaması, kararlı bir sıralama olmadan doğru çalışmaz.

## Taban sıralaması

$b$ tabanında $d$ basamaklı bir anahtar, $0 \le x_t < b$ basamaklarıyla $x = x_{d-1} b^{d-1} + \dots + x_1 b + x_0$ biçimindedir. Anahtar $\{0, \dots, b^d - 1\}$ kümesindedir. $d$ büyük olduğunda bu aralık, sayarak sıralama için fazla büyüktür. Bunun yerine **taban sıralaması** (radix sort) her seferinde tek bir basamağa göre sıralar ve en önemsiz basamak olan son basamakla başlar. Bu sıra ters görünür ama her geçiş kararlı olduğu için önceki geçişlerin işini korur.

::: algorithm alg:srt-radix-sort (Taban sıralaması)
1. $b$ tabanında $d$ basamaklı anahtarları olan kayıtlar verilsin
2. $t = 0$ değerinden $d - 1$ değerine kadar her $t$ için
3. | kayıtları $k = b$ ile sayarak sıralamayla (@alg:srt-counting-sort) $x_t$ basamağına göre sıralayın
:::

::: proposition prop:srt-radix-correct (Taban sıralaması doğrudur) {lean="none: the proof needs radix sort as a sequence of stable sorts on the digits, which this library has not stated yet"}
@alg:srt-radix-sort algoritmasının $t$. geçişinden sonra kayıtlar son $t + 1$ basamaklarına, yani $x \bmod b^{t+1}$ değerine göre sıralıdır. Böylece $d$ geçişten sonra sıralıdırlar. Yöntem $O(d(n + b))$ adımda çalışır.
:::

::: proof
$t$ üzerinde tümevarım kullanırız. $t = 0$ geçişinden sonra kayıtlar $x_0 = x \bmod b$ değerine göre sıralıdır. $t \ge 1$ olsun ve $x$ ile $y$, $x \bmod b^{t+1} < y \bmod b^{t+1}$ olan iki anahtar olsun. $x_t < y_t$ ise $t$ geçişi $x$'i $y$'den önce koyar. $x_t = y_t$ ise $x \bmod b^t < y \bmod b^t$ olur, dolayısıyla tümevarım varsayımı gereğince $t - 1$ geçişinden sonra $x$, $y$'den öncedir. $t$ geçişi kararlıdır ve $x_t$ ile $y_t$ basamakları eşittir, bu yüzden $x$, $y$'den önce kalır. Her iki durumda da $x$, $y$'den önce gelir. Her geçiş, sayarak sıralamanın analizine göre $O(n + b)$ adım sürer ve $d$ geçiş vardır.
:::

@fig:srt-radix, üç basamaklı on sayı üzerinde üç geçişi gösteriyor. İlk geçişten sonra 1 ile biten üç sayı girdideki sırasındadır. İkinci geçiş orta basamağa göre sıralar ve orta basamakları eşit olan sayılar arasında bu sırayı korur.

::: figure fig:srt-radix {fig=d12-srt-radix width=0.75}
Üç basamaklı on sayı üzerinde 10 tabanında taban sıralaması. Her sütun, kalın yazılı basamak üzerinde yapılan bir kararlı geçişten sonraki listedir: önce son basamak, sonra orta basamak, sonra ilk basamak. Orta basamak geçişinden sonra liste son iki basamağa göre sıralıdır ve üçüncü geçişten sonra sıralıdır.
:::

```go file=examples/D12/sorting/sorting.go region=radix-sort
func RadixSort(a []int, base, d int) []int {
    out, p := append([]int(nil), a...), 1
    for pass := 0; pass < d; pass++ {
        count := make([]int, base+1)
        for _, x := range out {
            count[x/p%base+1]++
        }
        for v := 1; v <= base; v++ {
            count[v] += count[v-1]
        }
        next := make([]int, len(out))
        for _, x := range out {
            g := x / p % base
            next[count[g]] = x
            count[g]++
        }
        out, p = next, p*base
    }
    return out
}
```

Taban serbestçe seçilir. $b = n$ ile $\{0, \dots, n^c - 1\}$ kümesindeki anahtarlar $c$ basamaklıdır ve taban sıralaması $O(cn)$ adımda çalışır. Yani $n$'nin sabit bir kuvvetiyle sınırlı $n$ tam sayı, doğrusal zamanda sıralanabilir. Böyle bir tam sayı $c \log_2 n$ bittir ve RAM'in bir kelimesi en az $\log_2 n$ bittir (@def:amz-word-ram), dolayısıyla tam sayı en çok $c$ kelimeyi doldurur. Bölüm 10, bir dizginin soneklerini sıralayan bir algoritmanın her geçişinde bunu kullanır.

## Kova sıralaması

Şimdi anahtarların $[0, 1)$ aralığında, bağımsız ve düzgün çekilmiş gerçek sayılar olduğunu varsayın. $n$ kova oluşturun; $i$ kovası $[i/n, (i + 1)/n)$ aralığındaki anahtarları tutsun. Her $x$ anahtarını $\lfloor nx \rfloor$ kovasına koyun, her kovayı eklemeli sıralamayla sıralayın ve kovaları sırayla birleştirin. Bu yönteme **kova sıralaması** (bucket sort) denir. Yöntem her girdi için doğrudur, çünkü bir kovanın her anahtarı sonraki bir kovanın her anahtarından küçüktür. Maliyeti kovaların büyüklüklerine bağlıdır.

```go file=examples/D12/sorting/sorting.go region=bucket-sort
func BucketSort(a []float64) ([]float64, []int) {
    n := len(a)
    b := make([][]float64, n)
    for _, x := range a {
        i := int(x * float64(n))
        b[i] = append(b[i], x)
    }
    out := make([]float64, 0, n)
    sizes := make([]int, n)
    for i, bucket := range b {
        for j := 1; j < len(bucket); j++ {
            for k := j; k > 0 && bucket[k-1] > bucket[k]; k-- {
                bucket[k-1], bucket[k] = bucket[k], bucket[k-1]
            }
        }
        sizes[i] = len(bucket)
        out = append(out, bucket...)
    }
    return out, sizes
}
```

::: proposition prop:srt-bucket-expected (Kova sıralamasının beklenen maliyeti) {lean="none: this library has no bucket sort yet, and the proof needs the mean of the square of a binomial count"}
$n$ anahtar $[0, 1)$ üzerinde bağımsız ve düzgün olsun ve $n_i$, $i$ kovasındaki anahtarların sayısı olsun. O zaman her $i$ için $\mathbb{E}[n_i^2] = 2 - 1/n$ olur. Böylece kova sıralaması ortalama olarak en çok $(n - 1)/2$ karşılaştırma yapar ve $O(n)$ beklenen adımda çalışır.
:::

::: proof
$X_j$, $j$ anahtarının $i$ kovasına düşmesi olayının gösterge değişkeni olsun. Olasılığı, kovanın aralığının uzunluğu olan $1/n$'dir. O zaman $n_i = \sum_j X_j$ olur ve
$$
n_i^2 = \sum_{j} X_j^2 + \sum_{j \ne l} X_j X_l = \sum_j X_j + \sum_{j \ne l} X_j X_l ,
$$
çünkü $X_j^2 = X_j$'dir. $j \ne l$ için anahtarlar bağımsızdır, dolayısıyla $\mathbb{E}[X_j X_l] = \mathbb{P}(X_j = 1)\,\mathbb{P}(X_l = 1) = 1/n^2$ olur. Beklenen değerin doğrusallığıyla,
$$
\mathbb{E}[n_i^2] = n \cdot \frac1n + n(n - 1) \cdot \frac{1}{n^2} = 2 - \frac1n .
$$
Eklemeli sıralama $m$ anahtar üzerinde en çok $m(m - 1)/2$ karşılaştırma yapar, dolayısıyla beklenen karşılaştırma sayısı en çok şudur:
$$
\sum_{i=0}^{n-1} \frac{\mathbb{E}[n_i^2] - \mathbb{E}[n_i]}{2} = n \cdot \frac{(2 - 1/n) - 1}{2} = \frac{n - 1}{2} .
$$
Anahtarları kovalara koymak ve kovaları birleştirmek gibi diğer adımlar $O(n)$ adım sürer.
:::

$n_i$'nin ortalaması 1'dir ve $n_i^2$'nin ortalaması 2'den küçüktür. Yani birkaç kova birkaç anahtar tutsa da kovalar ortalama olarak küçüktür. Go testleri, $n = 100$ için $\mathbb{E}[n_0^2]$ değerini 2000 çalıştırma üzerinden kontrol eder.

::: pitfall pit:srt-bucket-uniform (Kova sıralaması dağılmış anahtarlar ister)
@prop:srt-bucket-expected rastgele girdiler üzerinden bir ortalamadır ve onların düzgün dağılımını kullanır. $n$ anahtarın hepsi $[0, 1/n)$ içine düşerse hepsi 0 kovasına girer ve eklemeli sıralama $n(n-1)/2$'ye varan sayıda karşılaştırma yapar. Kova sıralaması, kovaların izleyebileceği, dağılımı bilinen anahtarlar için iyi çalışır. Bir rakibin seçtiği anahtarlar için çalışmaz.
:::

::: check chk:srt-linear
1. $k = 4$ ile sayarak sıralamayı $2, 0, 3, 2, 0, 1, 2$ anahtarları üzerinde çalıştırın. 3. satırdan sonraki sayaçları yazın.
2. $47, 12, 40, 17, 42$ sayılarını 10 tabanında taban sıralamasıyla sıralayın ve her geçişten sonraki listeyi yazın.
3. Her geçiş kararlı olmayan bir sıralama kullanırsa taban sıralaması neden başarısız olur? İki anahtarlı bir örnek verin.
:::
