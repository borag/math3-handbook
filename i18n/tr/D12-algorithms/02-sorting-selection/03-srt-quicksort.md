---
title: Hızlı sıralama
source: content/D12-algorithms/02-sorting-selection/03-srt-quicksort.md
source_hash: "d24860a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birleştirmeli sıralama diziyi anahtarlara bakmadan ortadan böler, yarıları sıralar ve işini birleştirmede yapar. Hızlı sıralama ise işi önce yapar. Bir $x$ anahtarı seçer, buna [pivot]{.idx} denir. $x$'ten büyük olmayan anahtarları dizinin sol parçasına, daha büyük anahtarları sağ parçasına taşır. Sonra iki parçayı sıralar ve birleştirmeye gerek kalmaz. Hoare yöntemi 1961'de yayımladı ve 1962'de daha uzun bir makalede çözümledi [@hoare1962].

## Bölüntüleme

::: algorithm alg:srt-partition (Son anahtar etrafında bölüntüleme)
1. $lo \le hi$ verilsin, $x = a_{hi}$ ve $i = lo - 1$ olsun
2. $j = lo$ değerinden $hi - 1$ değerine kadar her $j$ için
3. | eğer $a_j \le x$ ise
4. | | $i = i + 1$ olsun ve $a_i$ ile $a_j$ anahtarlarının yerini değiştirin
5. $a_{i+1}$ ile $a_{hi}$ anahtarlarının yerini değiştirin ve $q = i + 1$ değerini döndürün
:::

::: lemma lem:srt-partition (Bölüntüleme) {lean="none: this library has not stated the partition step as a program on an array with a count of its comparisons"}
@alg:srt-partition, $a_{lo}, \dots, a_{hi}$ dizisini tam $hi - lo$ karşılaştırmayla permüte eder ve şu koşulları sağlayan bir $q$ konumu döndürür:
$$
a_k \le a_q \text{ şu değerler için: } lo \le k < q, \qquad a_q = x, \qquad a_k > a_q \text{ şu değerler için: } q < k \le hi .
$$
:::

::: proof
Algoritma diziyi yalnızca yer değiştirmelerle değiştirir, bu yüzden diziyi permüte eder. 3. satır her $j$ için bir kez çalışır, yani $hi - lo$ karşılaştırma vardır. $j$ ile yapılan geçişin başındaki değişmez şudur: $a_{lo}, \dots, a_i$ anahtarları $x$'ten büyük değildir, $a_{i+1}, \dots, a_{j-1}$ anahtarları $x$'ten büyüktür ve $a_{hi} = x$'tir. Bu, iki aralığın da boş olduğu başlangıçta geçerlidir. $a_j > x$ ise ikinci aralık $a_j$ eklenerek büyür. $a_j \le x$ ise 4. satır $a_j$'nin yerini, ikinci aralığın ilk anahtarı olan $a_{i+1}$ ile değiştirir; bu aralık boşsa $a_j$ kendisiyle yer değiştirir. Böylece birinci aralık, $x$'ten büyük olmayan bir anahtar eklenerek büyür ve ikinci aralık bir yer sağa kayar. Sonunda $j = hi$ olur ve 5. satır $x$'i iki aralığın arasına koyar. $i + 1$ konumundaki büyük anahtar, varsa, sona taşınır.
:::

@fig:srt-partition bir çalışma sırasındaki dört bölgeyi gösteriyor. $a_j, \dots, a_{hi-1}$ anahtarlarına henüz bakılmamıştır.

::: figure fig:srt-partition {fig=d12-srt-partition width=0.75}
$3, 9, 6, 1, 8, 2, 7, 5$ dizisinin $x = 5$ etrafında bölüntülenmesi. Üstte, $j = 5$ geçişinden önceki dizi: $i$'ye kadar olan anahtarlar $x$'ten büyük değildir, $i + 1$'den $j - 1$'e kadar olan anahtarlar daha büyüktür, geri kalanı bilinmiyor. Altta sonuç: pivot kendi son yeri olan $q = 3$ konumundadır.
:::

```go file=examples/D12/sorting/sorting.go region=partition
func Partition(a []int, lo, hi int) (int, int) {
    x, i := a[hi], lo-1
    for j := lo; j < hi; j++ {
        // a[lo..i] <= x < a[i+1..j-1]
        if a[j] <= x {
            i++
            a[i], a[j] = a[j], a[i]
        }
    }
    a[i+1], a[hi] = a[hi], a[i+1]
    return i + 1, hi - lo
}
```

## Hızlı sıralama ve en kötü durumu

::: algorithm alg:srt-quicksort (Rastgele hızlı sıralama)
1. $a_{lo}, \dots, a_{hi}$ dizisini sıralamak için: $lo \ge hi$ ise durun
2. $k$'yi $lo, \dots, hi$ arasından düzgün rastgele seçin ve $a_k$ ile $a_{hi}$ anahtarlarının yerini değiştirin
3. $q$, @alg:srt-partition algoritmasının $a_{lo}, \dots, a_{hi}$ üzerindeki sonucu olsun
4. $a_{lo}, \dots, a_{q-1}$ ve $a_{q+1}, \dots, a_{hi}$ parçalarını aynı yöntemle sıralayın
:::

```go file=examples/D12/sorting/sorting.go region=quicksort
func Quicksort(a []int, rnd *rand.Rand) int {
    return quicksort(a, 0, len(a)-1, rnd)
}

func quicksort(a []int, lo, hi int, rnd *rand.Rand) int {
    if lo >= hi {
        return 0
    }
    k := lo + rnd.Intn(hi-lo+1)
    a[k], a[hi] = a[hi], a[k]
    q, c := Partition(a, lo, hi)
    return c + quicksort(a, lo, q-1, rnd) + quicksort(a, q+1, hi, rnd)
}
```

Yöntem, uzunluk üzerinden güçlü tümevarımla doğrudur. Uzunluğu 0 ya da 1 olan bir parça sıralıdır. Aksi durumda @lem:srt-partition gereğince $q$'nun solundaki her anahtar $a_q$'dan büyük değildir ve sağındaki her anahtar daha büyüktür. İki parça daha kısadır, bu yüzden tümevarımla 4. satır onları sıralar ve bütün aralık sıralı olur. Algoritma ikinci bir dizi kullanmaz, yalnızca özyinelemeli çağrılar için bir yığıt kullanır. Daha kısa parçayı özyinelemeyle, daha uzun parçayı bir döngüyle sıralarsa yığıtta en çok $\log_2 n$ çağrı bulunur. Böylece **hızlı sıralama** (quicksort) yerindedir.

Her karşılaştırma pivot ile aynı çağrıdaki başka bir anahtar arasındadır ve çağrıdan sonra pivot hiçbir sonraki çağrıda yer almaz. Bu yüzden her anahtar çifti en çok bir kez karşılaştırılır ve hızlı sıralama en çok $\binom{n}{2} = n(n-1)/2$ karşılaştırma yapar. Bu sınıra, her pivot kendi çağrısının en büyük ya da en küçük anahtarı olduğunda ulaşılır: o zaman bir parça boştur ve öbüründe diğer bütün anahtarlar vardır. 2. satır olmazsa pivot son anahtardır. O zaman sıralı bir girdi en kötü duruma ulaşır, ters sıralı bir girdi de öyle.

## Rastgele hızlı sıralama

2\. satır pivotu rastgele seçer. Bu, maliyet hakkında sorduğumuz soruyu değiştirir. Sabit bir girdi için karşılaştırma sayısı artık bir rastgele değişkendir ve en kötü girdi için onun beklenen değerini sınırlarız. Yazı tura atar gibi rastgele seçimler yapan bir algoritmaya **rastgele algoritma** (randomized algorithm) denir; böyle bir algoritmanın bir girdi üzerindeki beklenen maliyeti bu seçimler üzerindeki ortalamadır (@sec:amz-expected). Rastgele hızlı sıralama için kötü bir girdi yoktur ama her girdide kötü bir çalışmanın küçük bir olasılığı vardır.

::: theorem thm:srt-quicksort-expected (Hızlı sıralamanın beklenen maliyeti)
$n$ farklı anahtardan oluşan her girdide rastgele hızlı sıralama ortalama olarak
$$
2(n + 1) H_n - 4n \le 2 n \ln n
$$
karşılaştırma yapar. Burada $H_n = 1 + \frac12 + \cdots + \frac1n$'dir.
:::

::: proof
$z_1 < z_2 < \dots < z_n$, sıralı düzende anahtarlar olsun. $i < j$ için $X_{ij}$, $z_i$ ile $z_j$'nin karşılaştırılması olayının gösterge değişkeni olsun. Her çift en çok bir kez karşılaştırılır, bu yüzden karşılaştırma sayısı $X = \sum_{i < j} X_{ij}$'dir.

$i < j$ sabit olsun ve $Z_{ij} = \{z_i, z_{i+1}, \dots, z_j\}$ olsun. $Z_{ij}$'den bir anahtar pivot olana kadar $Z_{ij}$'nin anahtarları aynı çağrıda kalır. $Z_{ij}$ dışındaki her pivot, $Z_{ij}$'nin hepsinden büyüktür ya da hepsinden küçüktür. Pivotu $Z_{ij}$ içinde olan ilk çağrıyı ele alın. Bu çağrı $Z_{ij}$'nin bütün $j - i + 1$ anahtarını içerir ve anahtarlarının her birini aynı olasılıkla seçer. Yani pivotun $Z_{ij}$ içinde olduğu bilindiğinde, $Z_{ij}$'nin her anahtarı $1/(j - i + 1)$ olasılıkla o pivottur. Pivot $z_i$ ya da $z_j$ ise iki anahtar bu çağrıda karşılaştırılır. Aralarındaki bir anahtarsa farklı parçalara giderler ve hiç karşılaştırılmazlar. Böylece
$$
\mathbb{P}(X_{ij} = 1) = \frac{2}{j - i + 1} .
$$
Beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) gereğince ve $k = j - i + 1$ alınarak,
$$
\mathbb{E}[X] = \sum_{i < j} \frac{2}{j - i + 1} = \sum_{k=2}^{n} (n - k + 1) \frac{2}{k} = 2(n + 1) \sum_{k=2}^{n} \frac1k - 2(n - 1) = 2(n + 1) H_n - 4n ,
$$
çünkü her $k$ için $j - i + 1 = k$ olan $n - k + 1$ çift vardır. @prop:harmonic-log gereğince $H_n \le 1 + \ln n$ olur, bu yüzden $n \ge 1$ için $\mathbb{E}[X] \le 2n \ln n + 2 \ln n + 2 - 2n \le 2n \ln n$ bulunur.
:::

::: lean thm:srt-quicksort-expected
:::

İspat girdinin sırasını hiç kullanmadı, yalnızca rastgele pivotları kullandı, bu yüzden sınır her girdi için geçerlidir. @fig:srt-quicksort-pairs, $n = 10$ için olasılıkları gösteriyor. Sıralı düzende komşu olanlar her zaman karşılaştırılır. $z_1$ ile $z_{10}$ ise ancak ikisinden biri on anahtar arasında ilk pivot olursa karşılaştırılır.

::: figure fig:srt-quicksort-pairs {fig=d12-srt-quicksort-pairs width=0.6}
Rastgele hızlı sıralamanın on anahtarın $i$-inci ve $j$-inci en küçüğünü karşılaştırma olasılığı $2/(j - i + 1)$, $i$ satırı ve $j$ sütunundaki hücrenin tonu olarak gösterilmiştir. Köşegenin yanındaki hücreler 1 değerini taşır ve olasılık her köşegen boyunca sabittir. 45 olasılığın toplamı $2 \cdot 11 \cdot H_{10} - 40 \approx 24.44$ eder.
:::

$\ln n = \ln 2 \cdot \log_2 n$ olduğundan ortalama yaklaşık $2 \ln 2 \cdot n \log_2 n \approx 1.39 \, n \log_2 n$ olur. Bu, büyük $n$ için sonraki kısımdaki alt sınırın $\%39$ üstündedir. $-4n$ terimi, @fig:srt-opening içindeki büyüklükler için farkı küçültür. Hızlı sıralamanın çeşitleri bugün de uygulamada kullanılır, örneğin Go kütüphanesinin sıralamasında. Bölüntülemenin iç döngüsü kısadır ve diziyi sırayla okur, bu da makinenin önbelleğine uyar.

Aynı sayı, son anahtarın pivot olduğu hızlı sıralamanın, girdinin düzgün rastgele bir permütasyonu üzerindeki ortalama durum maliyetidir (@def:amz-average-case). Bu durumda pivot düzgün rastgele bir anahtardır. İki parça yine düzgün rastgele sıradadır, çünkü bölüntüleme anahtarlara yalnızca $x$'e göre sıralarıyla davranır. Rastgele bir girdi ile rastgele bir pivot aynı ortalamayı verir. Ama @pit:srt-random-input içindeki uyarıda olduğu gibi, her girdi için sınırı yalnızca rastgele pivot verir.

::: pitfall pit:srt-equal-keys (Çok sayıda eşit anahtar)
@thm:srt-quicksort-expected farklı anahtarları varsayar. $n$ anahtarın hepsi eşitse @alg:srt-partition her pivotta bütün anahtarları sol parçaya koyar ve hızlı sıralama hangi pivotları seçerse seçsin $n(n-1)/2$ karşılaştırma yapar. Çare, @alg:amz-dutch-flag içindeki Hollanda bayrağında olduğu gibi üç parçalı bir bölüntüdür: $x$'ten küçük anahtarlar, $x$'e eşit anahtarlar ve $x$'ten büyük anahtarlar. O zaman eşit anahtarlar tek bir bölüntüden sonra tamamlanmış olur.
:::

::: check chk:srt-quicksort
1. $4, 8, 1, 6, 3, 7, 2, 5$ dizisini son anahtarı etrafında bölüntüleyin. $q$ kaçtır?
2. $n = 2$ ve $n = 3$ için $2(n + 1) H_n - 4n$ değerini hesaplayın ve bu değerleri pivotların bütün sıralarıyla kontrol edin.
3. Rastgele hızlı sıralamanın $n$ anahtarın en küçüğü ile en büyüğünü karşılaştırma olasılığı kaçtır?
:::
