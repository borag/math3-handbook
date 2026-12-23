---
title: Seçme
source: content/D12-algorithms/02-sorting-selection/06-srt-selection.md
source_hash: "dec5b06c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ anahtarın ortancasını bulmak için anahtarları sıralayıp ortadakini alabiliriz. Bu $O(n \log n)$ adım sürer. Seçme, sıralı bir listeden daha azını ister ve daha ucuza mal olur. Rastgele bir pivotla ortalama $O(n)$ adım sürer. Özenle seçilmiş bir pivotla en kötü durumda da $O(n)$ adım sürer.

::: definition def:srt-order-statistic (Sıra istatistiği)
$a_1, \dots, a_n$ anahtarlar olsun ve $b_1 \le b_2 \le \dots \le b_n$ aynı anahtarların sıralı hâli olsun. $1 \le k \le n$ için $b_k$ anahtarı, $k$ rankındaki **sıra istatistiği** (order statistic) ya da $k$. en küçük anahtardır. Minimumun rankı 1, maksimumun rankı $n$, alt ortancanın rankı $\lceil n/2 \rceil$'dir. Seçme problemi, anahtarlar ve $k$ verilince $b_k$'yı ister.
:::

::: lean def:srt-order-statistic
:::

## Minimum ve maksimum

Şimdiye kadarki en küçük anahtarı tutan bir tarama, minimumu $n - 1$ karşılaştırmayla bulur. Hiçbir karşılaştırma yöntemi bundan iyisini yapamaz. Minimum dışındaki her anahtar bir karşılaştırma kaybetmelidir, yoksa yöntem onu minimumdan ayıramaz ve her karşılaştırmanın yalnızca bir kaybedeni vardır. Hem minimumu hem maksimumu bulmak için iki tarama $2n - 3$ karşılaştırma yapar. Anahtarları çiftler hâlinde almak daha iyi sonuç verir: bir çiftin iki anahtarını karşılaştırın, sonra küçüğü o ana kadarki minimumla, büyüğü o ana kadarki maksimumla karşılaştırın.

```go file=examples/D12/sorting/sorting.go region=min-max
func MinMax(a []int) (lo, hi, c int) {
    n, i := len(a), 0
    if n%2 == 1 {
        lo, hi, i = a[0], a[0], 1
    } else {
        c++
        lo, hi, i = min(a[0], a[1]), max(a[0], a[1]), 2
    }
    for ; i+1 < n; i += 2 {
        x, y := a[i], a[i+1]
        c += 3
        if x > y {
            x, y = y, x
        }
        lo, hi = min(lo, x), max(hi, y)
    }
    return lo, hi, c
}
```

::: proposition prop:srt-min-max (Minimum ve maksimum) {lean="none: the lower bound is an adversary argument on the comparisons of an algorithm, and this library has no model of such algorithms yet"}
$n \ge 2$ anahtarın minimumu ve maksimumu birlikte $\lceil 3n/2 \rceil - 2$ karşılaştırmayla bulunabilir ve hiçbir karşılaştırma yöntemi en kötü durumda bundan azıyla bulamaz.
:::

::: proof
Yukarıdaki çift yöntemi bu sayıda karşılaştırma yapar. Bu, @exr:srt-min-max alıştırmasıdır. Alt sınır için her anahtara bir durum verin. Anahtar henüz karşılaştırılmadıysa durum N'dir. Bütün karşılaştırmalarını kazandıysa W, hepsini kaybettiyse L, hem kazanıp hem kaybettiyse WL'dir. Sonunda maksimum dışındaki her anahtar kaybetmiştir ve minimum dışındaki her anahtar kazanmıştır. Yani iki anahtar dışında hepsi WL durumundadır.

N durumundaki bir anahtara 2 birim, W ya da L durumundakine 1 birim, WL durumundakine 0 birim sayın. Sayı $2n$ ile başlar ve en çok 2 ile biter. Bu yüzden karşılaştırmalar en az $2n - 2$ birim ortadan kaldırmalıdır. Bir rakip, iki anahtar da N durumunda olmadıkça her karşılaştırmanın en çok bir birim ortadan kaldıracağı biçimde yanıt verir. Hiç kaybetmemiş bir anahtara diğer bütün anahtarlardan büyük bir değer verilebilir ve önceki yanıtlar doğru kalır. Aynı biçimde hiç kazanmamış bir anahtara daha küçük bir değer verilebilir. Bu yüzden bir anahtar hiç kaybetmemişse ve öbürü hiç kazanmamışsa rakip birincinin kazandığını söyler. Böylece N durumundaki anahtar W ya da L'ye geçer, W'deki W'de, L'deki L'de kalır. Diğer durumlarda iki anahtar da W'dedir, ya da ikisi de L'dedir, ya da biri WL'dedir. O zaman rakip, varsa N, W ya da L durumundaki bir anahtarın değerini önce izin verildiği gibi diğer bütün değerlerin üstüne ya da altına taşır ve değerlere göre yanıt verir. Böyle bir karşılaştırma en çok bir birim ortadan kaldırır. N durumundaki iki anahtarın her karşılaştırması 2 birim ortadan kaldırır ve bunlardan en çok $\lfloor n/2 \rfloor$ tane vardır, çünkü her biri N durumundaki iki anahtarı tüketir. Bu yüzden karşılaştırma sayısı en az
$$
\lfloor n/2 \rfloor + (2n - 2 - 2 \lfloor n/2 \rfloor) = 2n - 2 - \lfloor n/2 \rfloor = \lceil 3n/2 \rceil - 2 .
$$
:::

İspat Pohl'e aittir [@pohl1972]. @prop:srt-merge-lower-bound gibi bir rakip argümanıdır ve her yanıtın verebileceği bilgi birimlerini sayar.

## Rastgele seçme

Hızlı sıralama bir pivot etrafında bölüntüler ve iki parçayı da sıralar. Seçmek için, $k$ rankını içeren parçaya girmek yeterlidir. Bu yöntem Hoare'ın Find algoritmasıdır [@hoare1961] ve buna hızlı seçme (quickselect) de denir.

::: algorithm alg:srt-randomized-select (Rastgele seçme)
1. $a_{lo}, \dots, a_{hi}$ ve $1 \le k \le hi - lo + 1$ olan bir $k$ rankı verilsin
2. $lo < hi$ iken
3. | $r$'yi $\{lo, \dots, hi\}$ içinden düzgün rastgele seçin; $a_r$ ile $a_{hi}$ anahtarlarının yerini değiştirin
4. | @alg:srt-partition ile bölüntüleyin; $q$ pivotun konumu ve $m = q - lo + 1$ olsun
5. | $k = m$ ise $a_q$'yu döndürün
6. | $k < m$ ise $hi = q - 1$ yapın; değilse $lo = q + 1$ ve $k = k - m$ yapın
7. $a_{lo}$'yu döndürün
:::

Döngü şu değişmezi korur: aranan anahtar, $a_{lo}, \dots, a_{hi}$ içinde $k$ rankındaki anahtardır. @lem:srt-partition gereğince pivotun solundaki $m - 1$ anahtar pivottan büyük değildir ve sağındaki anahtarlar pivottan büyüktür. Bu yüzden 5. ya da 6. satır değişmezi korur ve $hi - lo$ azalır; bu bir varyanttır (@def:amz-variant).

```go file=examples/D12/sorting/sorting.go region=randomized-select
func RandomizedSelect(a []int, k int, rnd *rand.Rand) (int, int) {
    lo, hi, c := 0, len(a)-1, 0
    for {
        if lo == hi {
            return a[lo], c
        }
        r := lo + rnd.Intn(hi-lo+1)
        a[r], a[hi] = a[hi], a[r]
        q, d := Partition(a, lo, hi)
        c += d
        switch rank := q - lo + 1; {
        case k == rank:
            return a[q], c
        case k < rank:
            hi = q - 1
        default:
            lo, k = q+1, k-rank
        }
    }
}
```

::: theorem thm:srt-randomized-select (Rastgele seçme ortalamada doğrusaldır) {lean="none: the proof needs a bound on the expected cost of a recursion with a random pivot, and it is long"}
$n$ anahtarlı her girdi ve her $k$ rankı için @alg:srt-randomized-select, beklenen değerde $8n$'den az karşılaştırma yapar.
:::

::: proof
Geçerli parçanın $m$ anahtarı olsun. $n (3/4)^{j+1} < m \le n (3/4)^j$ ise algoritmanın $j$ evresinde olduğunu söyleyin. $m$ anahtarlı bir bölüntüleme $j$ evresinde $m - 1 < n (3/4)^j$ karşılaştırma yapar. İki parçanın da en çok $3m/4$ anahtarı varsa pivota iyi deyin. $r$ rankındaki bir pivot, $m/4 \le r \le 3m/4 + 1$ ise iyidir ve bu aralıkta en az $m/2$ rank vardır. Yani her pivot, daha önce ne olduysa olsun, en az $1/2$ olasılıkla iyidir. İyi bir pivottan sonra parçanın en çok $3m/4$ anahtarı kalır ve evre biter. Bu yüzden $j$ evresindeki bölüntüleme sayısı, başarı olasılığı $1/2$ olan geometrik bir deneme sayısından fazla olamaz ve beklenen değeri en çok 2'dir. Beklenen değerin doğrusallığı gereğince beklenen karşılaştırma sayısı şundan azdır:
$$
\sum_{j \ge 0} 2 \cdot n \left(\tfrac34\right)^j = 8n .
$$
:::

@exr:srt-quickselect-4n alıştırmasındaki daha dikkatli bir sayım, beklenen değerde en çok $4n$ verir. En kötü durum, hızlı sıralamada olduğu gibi, her pivot kendi parçasının en büyük anahtarıysa yine $n(n-1)/2$'dir.

## Doğrusal en kötü durum zamanında seçme

Blum, Floyd, Pratt, Rivest ve Tarjan her zaman yeterince iyi olan bir pivot buldu [@blum1973]. Yöntemleri, beşerli grupların ortancalarından oluşan **ortancaların ortancası** (median of medians) değerini alır.

::: algorithm alg:srt-select (Ortancaların ortancasıyla seçme)
1. $n$ anahtar ve bir $k$ rankı verilsin; $n \le 5$ ise onları eklemeli sıralamayla sıralayın ve $k$ rankındaki anahtarı döndürün
2. anahtarları $\lceil n/5 \rceil$ tane beşli gruba ayırın; 5, $n$'yi bölmüyorsa son grupta daha az anahtar olur
3. her grubu eklemeli sıralamayla sıralayın ve ortancasını alın
4. bu $\lceil n/5 \rceil$ ortancanın ortancası $x$'i, bu algoritmayı ortancalar üzerinde çağırarak bulun
5. anahtarları $x$'ten küçükler, $x$'e eşitler ve $x$'ten büyükler olarak ayırın; bunların sayıları $\ell$, $e$ ve $g$ olsun
6. $k \le \ell$ ise küçük anahtarlar arasında $k$ rankındaki anahtarı bu algoritmayla seçin
7. değilse, $k \le \ell + e$ ise $x$'i döndürün
8. değilse büyük anahtarlar arasında $k - \ell - e$ rankındaki anahtarı bu algoritmayla seçin
:::

5\. satır her anahtarı $x$ ile karşılaştırır ve üç parçaya ayırma, anahtarlar tekrarlandığında yöntemi doğru tutar. Go kodu böyle üç yönlü bir testi tek karşılaştırma sayar.

```go file=examples/D12/sorting/sorting.go region=select
func Select(a []int, k int) (int, int) {
    n := len(a)
    if n <= 5 {
        b := append([]int(nil), a...)
        c := insertion(b)
        return b[k-1], c
    }
    var meds []int
    c := 0
    for i := 0; i < n; i += 5 {
        g := append([]int(nil), a[i:min(i+5, n)]...)
        c += insertion(g)
        meds = append(meds, g[(len(g)-1)/2])
    }
    x, d := Select(meds, (len(meds)+1)/2)
    c += d
    var less, more []int
    eq := 0
    for _, y := range a {
        c++
        switch {
        case y < x:
            less = append(less, y)
        case y > x:
            more = append(more, y)
        default:
            eq++
        }
    }
    switch {
    case k <= len(less):
        v, d := Select(less, k)
        return v, c + d
    case k <= len(less)+eq:
        return x, c
    default:
        v, d := Select(more, k-len(less)-eq)
        return v, c + d
    }
}
```

@fig:srt-median-of-medians içinde gruplar sütun olarak durur ve her sütun, en küçük anahtarı altta olacak biçimde sıralıdır. Sütunlar ortancalarının sırasına dizilmiştir. $x$'in altındaki ve solundaki her anahtar en çok $x$'tir, üstündeki ve sağındaki her anahtar en az $x$'tir. Pivotu iyi yapan bu iki bloktur.

::: figure fig:srt-median-of-medians {fig=d12-srt-median-of-medians width=0.8}
Dokuz beşli grupta kırk beş anahtar. Her sütun sıralı bir gruptur ve sütunlar, orta satırı oluşturan ortancalarının sırasına dizilmiştir. Ortancaların ortancası $x$ ortadadır. Sol alt bloktaki anahtarlar en çok $x$'tir, sağ üst bloktaki anahtarlar en az $x$'tir.
:::

::: theorem thm:srt-linear-select (Doğrusal zamanda seçme) {lean="none: this library has not stated the median of medians algorithm as a program with a count of its comparisons"}
@alg:srt-select, $k$ rankındaki anahtarı döndürür ve en kötü durumda $O(n)$ karşılaştırma yapar.
:::

::: proof
Yöntem doğrudur, çünkü rankı en çok $\ell$ olan anahtarlar $x$'ten küçüktür, rankı $\ell + 1$'den $\ell + e$'ye kadar olanlar $x$'e eşittir, diğerleri $x$'ten büyüktür.

$m = \lceil n/5 \rceil$ olsun. Ortancalardan en az $\lceil m/2 \rceil$ tanesi en çok $x$'tir. $x$'in grubunu ve kısa ise son grubu dışarıda bırakın. Ortancası en çok $x$ olan her diğer grubun, en çok $x$ olan üç anahtarı vardır: ortanca ve altındaki iki anahtar. Yani en az $3(\lceil m/2 \rceil - 2) \ge 3n/10 - 6$ anahtar en çok $x$'tir ve $g \le 7n/10 + 6$. Aynı biçimde $\ell \le 7n/10 + 6$.

$T(n)$, en çok $n$ anahtarlı bütün girdiler üzerinde en büyük karşılaştırma sayısı olsun. Beşli bir grup en çok 10 karşılaştırma istediği için 3. ve 5. satırlar bir $a$ sabiti için en çok $an$ karşılaştırma yapar. Böylece
$$
T(n) \le T(\lceil n/5 \rceil) + T(\lfloor 7n/10 \rfloor + 6) + an .
$$
$n$ üzerinden tümevarımla $c = \max(20a, \max_{n < 140} T(n)/n)$ için $T(n) \le cn$ olduğunu gösteririz. $n < 140$ için bu, $c$'nin seçiminden gelir. $n \ge 140$ için $\lceil n/5 \rceil$ ve $\lfloor 7n/10 \rfloor + 6$ ikisi de $n$'den küçüktür, bu yüzden tümevarımla
$$
T(n) \le c\left(\frac n5 + 1\right) + c\left(\frac{7n}{10} + 6\right) + an = cn - \left(c\left(\frac{n}{10} - 7\right) - an\right).
$$
$n \ge 140$ için $n/10 - 7 \ge n/20$ olur, bu yüzden son parantez en az $(c/20 - a)n \ge 0$'dır. Yani $T(n) \le cn$.
:::

İndirgeme bağıntısının iki parçasının büyüklükleri $n/5$ ve $7n/10$'dur ve $1/5 + 7/10 < 1$. Toplamın doğrusal olmasının nedeni budur. Bölüm 3, bu tür indirgeme bağıntılarını Akra ve Bazzi yöntemiyle genel olarak çözer. Üçlü gruplar bu testten geçemez, yedili gruplar geçer. Bu, @exr:srt-groups alıştırmasıdır. İspattaki sabit büyüktür. Blum ve ortak yazarları daha dikkatli davranarak en çok $5.4305n$ karşılaştırmanın yettiğini gösterir [@blum1973]. Uygulamada rastgele seçme genellikle daha hızlıdır.

::: check chk:srt-selection
1. $3, 8, 1, 9, 4, 7$ anahtarlarının minimumunu ve maksimumunu çift yöntemiyle bulun. Kaç karşılaştırma yapıyor?
2. @alg:srt-randomized-select algoritmasını $5, 1, 4, 2, 3$ üzerinde $k = 2$ için, sırasıyla 3 ve 2 pivotlarıyla çalıştırın.
3. Beşli gruplarla ve $n = 25$ için, kaç anahtarın ortancaların ortancasına eşit ya da ondan küçük olduğu kesindir?
:::
