---
title: En yakın nokta çifti
source: content/D12-algorithms/03-divide-conquer/02-dac-closest-pair.md
source_hash: "159c9c6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hava trafik kontrolörü haritada $n$ uçağı izliyor ve birbirine en yakın iki uçağı bulmak istiyor. Bütün $\binom{n}{2}$ çifti denemek $\Theta(n^2)$ adım sürer. Böl ve yönet yöntemi çifti $O(n \log n)$ adımda bulur. Yöntemin ilginç kısmı birleştirme adımıdır ve küçük bir geometrik argüman onu sınırlar.

## Problem

::: definition def:dac-closest-pair (En yakın nokta çifti problemi)
Düzlemde $n \ge 2$ tane $p_1, \dots, p_n$ noktası verildiğinde en küçük $\delta = \min_{i < j} |p_i - p_j|$ uzaklığını ve bu uzaklığa ulaşan bir çifti bulma problemine **en yakın nokta çifti problemi** (closest pair problem) denir.
:::

::: lean def:dac-closest-pair
:::

Noktalar tekrar edebilir, o zaman $\delta = 0$ olur. Buradaki kelime RAM'de her adım bir gerçek koordinatı işler. Algoritma noktaları ilk çağrıdan önce bir kez $x$'e göre sıralar. Sonra her çağrı noktalarını $x$'e göre sıralı alır ve birleştirmeli sıralamada olduğu gibi $y$'ye göre sıralı döndürür.

Bir çağrının $n$ noktası $x$'e göre sıralı olsun. İlk $m = \lfloor n/2 \rfloor$ noktayı sol yarı $P_L$'ye, diğerlerini sağ yarı $P_R$'ye koyun ve $x_m$, $P_R$'nin ilk noktasının $x$ değeri olsun. $P_L$'nin her noktasında $x \le x_m$, $P_R$'nin her noktasında $x \ge x_m$ olur. İki çağrı, $P_L$ içindeki en küçük uzaklık $\delta_L$'yi ve $P_R$ içindeki en küçük uzaklık $\delta_R$'yi verir. $\delta = \min(\delta_L, \delta_R)$ olsun. $\delta$'dan küçük uzaklıktaki bir çiftin her yarıda birer noktası olmalıdır. O zaman iki noktası da $|x - x_m| < \delta$ şeridinde yer alır, çünkü $x$ değerleri $\delta$'dan az farklıdır ve $x_m$'nin iki yanındadır. @fig:dac-closest-pair şeridi gösteriyor.

::: figure fig:dac-closest-pair {fig=d12-dac-closest-pair width=0.85}
24 noktanın kesikli $x = x_m$ doğrusunda bölünmesi. Yarıların içindeki en küçük uzaklıklar $\delta_L$ ve $\delta_R$'dir. Genişliği $2\delta$ olan gölgeli şerit, daha yakın olabilecek bütün çiftleri içerir. Şeritteki bir $p$ noktasının üstünde, yüksekliği $\delta$ olan dikdörtgen, kenarı $\delta/2$ olan sekiz kareye bölünür ve her kare en çok bir nokta içerir.
:::

En kötü durumda şerit bütün $n$ noktayı içerir, bu yüzden şeritteki bütün çiftleri denemek yine $\Theta(n^2)$ adım sürer. Sonraki önerme bu denemelerin çoğunu ortadan kaldırır.

::: proposition prop:dac-strip (Şeritte yedi nokta) {lean="none: the proof packs points into squares of the strip, and it is long"}
Şeritteki noktalar $y$'ye göre sıralı olsun ve $p$ bunlardan biri olsun. Bu sırada $p$'den sonra gelen ve $y$ değeri $y_p + \delta$'dan küçük olan en çok yedi nokta vardır.
:::

::: proof
Böyle bir $q$ noktası $[x_m - \delta, x_m + \delta] \times [y_p, y_p + \delta]$ dikdörtgenindedir. Sol parçayı, $[x_m - \delta, x_m] \times [y_p, y_p + \delta]$, kenarı $\delta/2$ olan dört kapalı kareye bölün. Bir karedeki iki nokta en çok $\delta/\sqrt2 < \delta$ uzaklıktadır ve $P_L$'nin iki noktası en az $\delta_L \ge \delta$ uzaklıktadır. Bu yüzden her kare $P_L$'den en çok bir nokta içerir ve sol parça $P_L$'den en çok dört nokta içerir. Aynı biçimde sağ parça $P_R$'den en çok dört nokta içerir. Dikdörtgendeki bir $P_L$ noktasında $x \le x_m$ olduğundan sol parçadadır, bir $P_R$ noktası da sağ parçadadır. Böylece dikdörtgen şeritten en çok sekiz nokta içerir ve $p$ bunlardan biridir.
:::

::: algorithm alg:dac-closest-pair (En yakın nokta çifti)
1. $x$'e göre sıralı $n \ge 2$ nokta verilsin; algoritma $\delta$'yı döndürür ve noktaları $y$'ye göre sıralı bırakır
2. $n \le 3$ ise bütün çiftleri deneyin, noktaları $y$'ye göre sıralayın ve en küçük uzaklığı döndürün
3. $m = \lfloor n/2 \rfloor$ olsun ve $x_m$, $m + 1$ numaralı noktanın $x$ değeri olsun
4. $\delta = \min(\delta_L, \delta_R)$ olsun; çağrılar $1, \dots, m$ ve $m + 1, \dots, n$ noktaları üzerinde yapılır
5. iki yarıyı, birleştirmeli sıralamadaki gibi, $y$'ye göre birleştirin
6. $s_1, \dots, s_t$, $|x - x_m| < \delta$ olan noktalar olsun, $y$'ye göre sıralı
7. $i = 1$ değerinden $t$ değerine kadar her $i$ için
8. | $j \le t$ ve $y(s_j) - y(s_i) < \delta$ iken $j = i + 1, i + 2, \dots$ için
9. | | $\delta = \min(\delta, |s_i - s_j|)$ olsun
10. $\delta$'yı döndürün
:::

`examples/D12/divide` içindeki Go fonksiyonu `ClosestPair`, noktaları $x$'e göre sıralar ve algoritmayı izleyen `closest` fonksiyonunu çağırır:

```go file=examples/D12/divide/closest.go region=closest-pair
func closest(p []Point) float64 {
    n := len(p)
    if n <= 3 {
        d := BruteClosest(p)
        slices.SortFunc(p, byY)
        return d
    }
    m := n / 2
    xm := p[m].X
    d := min(closest(p[:m]), closest(p[m:]))
    merged := make([]Point, 0, n)
    i, j := 0, m
    for i < m || j < n {
        if j == n || (i < m && p[i].Y <= p[j].Y) {
            merged = append(merged, p[i])
            i++
        } else {
            merged = append(merged, p[j])
            j++
        }
    }
    copy(p, merged)
    strip := merged[:0]
    for _, q := range p {
        if math.Abs(q.X-xm) < d {
            strip = append(strip, q)
        }
    }
    for i := range strip {
        // at most seven later points of the strip are closer than d in y
        for j := i + 1; j < len(strip) && strip[j].Y-strip[i].Y < d; j++ {
            d = min(d, Dist(strip[i], strip[j]))
        }
    }
    return d
}
```

::: theorem thm:dac-closest-pair ($O(n \log n)$ adımda en yakın nokta çifti) {lean="none: the proof needs the bound on the points in the strip, which this library has not stated yet"}
@alg:dac-closest-pair, $x$'e göre sıralamadan sonra, $n \ge 2$ noktanın en küçük uzaklığını $O(n \log n)$ adımda döndürür.
:::

::: proof
Doğruluk, $n$ üzerinden güçlü tümevarımla gösterilir. $n \le 3$ için 2. satır bütün çiftleri dener. Aksi durumda $p$ ve $q$ en yakın bir çift olsun ve $y$ sırasında $q$, $p$'den sonra gelsin. İkisi de aynı yarıdaysa, o yarı üzerindeki çağrı uzaklıklarını bulur. Değilse ya $|p - q| \ge \delta$'dır ve $\delta$ zaten doğrudur, ya da $|p - q| < \delta$'dır ve iki nokta da şeritte yer alır. O zaman $y(q) - y(p) \le |p - q|$ olur. Bu fark, 9. satır çifte ulaşana kadar geçerli $\delta$'dan küçük kalır, çünkü $\delta$ yalnızca $|p - q|$'dan büyük ya da ona eşit değerlere düşer. Bu yüzden 8. satırın döngüsü $q$'ya ulaşır ve 9. satır $|p - q|$'yu bulur.

Maliyet için, @prop:dac-strip gereğince 8. satır her $s_i$ için en çok yedi $s_j$ noktasını dener. Böylece 5. satırdan 9. satıra kadar olan kısım $O(n)$ adım sürer ve $T(n) = T(\lfloor n/2 \rfloor) + T(\lceil n/2 \rceil) + O(n)$ olur. Bu, birleştirmeli sıralamanın indirgeme bağıntısıdır, yani $T(n) = O(n \log n)$ olur ve $x$'e göre ilk sıralama da $O(n \log n)$ adım sürer.
:::

Yedi sınırı gevşektir. Dikdörtgenin daha ince bir sayımı, daha az noktanın denenmesi gerektiğini gösterir, ama her sabit şerit için $O(n)$ adım verir. Go paketindeki test, `ClosestPair` fonksiyonunu 20 denemenin her birinde 2000 rastgele nokta üzerinde bütün çiftlerin denenmesiyle karşılaştırır ve denemelerin yarısında birçok nokta aynı $x$ değerini paylaşır.

::: check chk:dac-closest-pair
1. Algoritma neden her çağrıda şeridi sıralamak yerine noktaları $y$'ye göre sıralı döndürür?
2. Noktalar $(0, 0)$, $(1, 0)$, $(3, 0)$, $(3, 1)$. $x_m$, $\delta_L$, $\delta_R$ ve şerit nedir?
3. Şeritte $x_m$'nin aynı yanında bulunan iki nokta $\delta$'dan daha yakın olabilir mi?
:::
