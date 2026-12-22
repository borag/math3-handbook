---
title: "En uzun artan alt diziler"
source: content/D4-probabilistic-method/07-exposure-martingales/06-expo-lis.md
source_hash: "84a878c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sigma$, $[n]$'nin düzgün dağılımlı rastgele bir permütasyonu ve $L_n$, $\sigma(1), \dots, \sigma(n)$'nin bir [[longest-increasing-subsequence|en uzun artan alt dizisinin]] uzunluğu olsun. Bu kısım, $L_n$'nin $\sqrt{n}$ büyüklüğünde olduğunu ve yüksek olasılıkla, ortancası etrafında $n^{1/4}$ büyüklüğünde bir pencerede bulunduğunu gösterir. @fig:expo-lis bir örnek gösteriyor.

::: figure fig:expo-lis {fig=d4-expo-lis width=1}
$[50]$'nin rastgele bir $\sigma$ permütasyonunun 50 tane $(i, \sigma(i))$ noktası (tohum 13). Yükselen bir yol bunların 12'sini, bir en uzun artan alt diziyi, birleştiriyor. Karşılaştırma için: $2\sqrt{50} \approx 14.14$.
:::

## Sabır sıralaması

D1, $L_n$'yi sabır sıralamasıyla hesaplar (@alg:patience-sorting, @prop:patience-sorting): sondaki deste sayısı, bir en uzun artan alt dizinin uzunluğudur. İkili arama her değerin destesini bulur, dolayısıyla çalışma süresi $O(n \log n)$'dir.

::: algorithm alg:expo-patience (İkili aramayla sabır sıralaması)
**Girdi:** gerçek sayılardan oluşan bir $a_1, \dots, a_n$ listesi. **Çıktı:** bir en uzun kesin artan alt dizinin uzunluğu.

1. Destelerin en üstteki değerlerinden oluşan boş bir $T$ listesiyle başlayın.
2. $i = 1, \dots, n$ için, $T_j \ge a_i$ olan ilk $j$ konumunu ikili aramayla bulun.
3. Böyle bir $j$ yoksa $a_i$'yi $T$'nin sonuna ekleyin. Varsa $T_j = a_i$ yapın.
4. $T$'nin uzunluğunu döndürün.
:::

```go file=examples/D4/lis/lis.go region=patience
// Length gives the length of a longest strictly increasing subsequence of a. It deals the values onto piles from
// left to right: a value goes onto the leftmost pile whose top is at least the value, or starts a new pile on the
// right. The tops increase from left to right, and the number of piles is the answer.
func Length(a []float64) int {
    var tops []float64
    for _, x := range a {
        i := sort.SearchFloat64s(tops, x) // the first pile whose top is >= x
        if i == len(tops) {
            tops = append(tops, x)
        } else {
            tops[i] = x
        }
    }
    return len(tops)
}
```

`TestKnown` birim permütasyonun sırasını, ters sırayı, boş listeyi ve eşit değerleri olan bir listeyi kontrol eder; `TestAgainstQuadratic` ise `Length` fonksiyonunu 200 rastgele listede (tohum 1) karesel zamanlı dinamik programla karşılaştırır. `TestOneValue`, 100 rastgele durumda (tohum 2), 500 değerden birinin değişmesinin uzunluğu en çok 1 değiştirdiğini kontrol eder.

## Beklenen değerin büyüklüğü

$D_n$, $\sigma$'nın bir en uzun azalan alt dizisinin uzunluğu olsun. Erdős-Szekeres teoremi (D1, @thm:erdos-szekeres) gereğince, $L_n \le r$ ve $D_n \le s$ olan $n$ farklı gerçek sayılık bir dizi için $n \le rs$'dir. $r = L_n$ ve $s = D_n$ ile bu, her permütasyon için $L_n D_n \ge n$ verir.

::: proposition prop:expo-lis-size ($L_n$'nin büyüklüğü) {lean="none: random permutations and increasing subsequences; the proof is long"}
$n \ge 1$ olsun.

1. $\mathbb{E} L_n \ge \sqrt{n}$.
2. Her $k \ge 1$ tam sayısı için $\mathbb{P}(L_n \ge k) \le n^k/(k!)^2 \le (e^2 n/k^2)^k$.
3. $m_n$, $\mathbb{P}(L_n \le m_n) \ge 1/2$ olan en küçük tam sayı ise $m_n$, $L_n$'nin bir ortancasıdır ve $m_n \le 3\sqrt{n}$'dir.
:::

::: proof
1. Ters çevrilmiş $\sigma(n), \dots, \sigma(1)$ listesi de düzgün dağılımlı rastgele bir permütasyondur ve onun en uzun artan alt dizileri, $\sigma$'nın en uzun azalan alt dizileridir. Demek ki $D_n$'nin dağılımı $L_n$'ninkiyle aynıdır. Aritmetik ve geometrik ortalamalar eşitsizliği gereğince $\mathbb{E} L_n = \mathbb{E}[(L_n + D_n)/2] \ge \mathbb{E} \sqrt{L_n D_n} \ge \sqrt{n}$.
2. $k$ konumdan oluşan bir $S \subseteq [n]$ kümesi için $\sigma$'nın $S$ üzerindeki değerleri düzgün dağılımlı rastgele bir sıradadır, dolayısıyla $1/k!$ olasılıkla artar. Böyle $\binom{n}{k} \le n^k/k!$ küme vardır ve birleşim sınırı (P1, @thm:union-bound) birinci eşitsizliği verir. İkincisi $k! \ge (k/e)^k$ eşitsizliğinden çıkar; bu da geçerlidir, çünkü $k^k/k!$, $e^k$ serisinin bir terimidir ve $e^k \ge k^k/k!$'dir.
3. @sec:expo-talagrand kısmındaki gibi, tam sayı değerli bir değişkenin tam sayı olan $m_n$ ortancası vardır. $k = \lfloor 3\sqrt{n} \rfloor + 1$ olsun; o zaman $k > 3\sqrt{n}$ ve $k \ge 4$'tür. 2\. madde gereğince $\mathbb{P}(L_n \ge k) \le (e^2/9)^k \le (e^2/9)^4 \approx 0.4545 < 1/2$. Demek ki $\mathbb{P}(L_n \le k - 1) > 1/2$ ve $m_n \le k - 1 \le 3\sqrt{n}$.
:::

Vershik ve Kerov [@vershik1977] ile Logan ve Shepp [@logan1977], $\mathbb{E} L_n/\sqrt{n} \to 2$ olduğunu ispatladı. Bunu ispatlamıyoruz ve aşağıdaki sonuçlar yalnızca @prop:expo-lis-size önermesini kullanır.

## Büyüklüğü $n^{1/4}$ olan bir pencere

Sınırlı farklar eşitsizliği $L_n$'ye uygulanır. $U_1, \dots, U_n$ bağımsız ve $[0, 1]$ üzerinde düzgün dağılımlı olsun. Değerleri 1 olasılıkla birbirinden farklıdır ve sıra numaraları düzgün dağılımlı rastgele bir permütasyon oluşturur, dolayısıyla $U_1, \dots, U_n$'nin bir en uzun artan alt dizisinin uzunluğunun dağılımı $L_n$'nin dağılımıdır. Bir $U_i$'nin değişmesi bu uzunluğu en çok 1 değiştirir. $U_i$'lerin uzayı sonlu değildir, ama genel biçim [@mcdiarmid1989] ya da @thm:expo-lis teoreminin ispatındaki ayrıklaştırma $\mathbb{P}(|L_n - \mathbb{E} L_n| \ge u) \le 2 e^{-2u^2/n}$ verir. Bu, yalnızca $u$'nun büyüklüğü $\sqrt{n}$, yani $L_n$'nin kendi büyüklüğü kadar olduğunda küçüktür. Talagrand eşitsizliği daha iyisini yapar, çünkü $L_n$ sertifikalanabilirdir.

::: theorem thm:expo-lis (En uzun artan alt dizinin yoğunlaşması) {lean="none: rests on thm:expo-certifiable"}
$n \ge 1$, $m_n$, @prop:expo-lis-size önermesindeki ortanca ve $0 < s \le n^{1/4}$ olsun. O zaman
$$ \mathbb{P}\big( |L_n - m_n| \ge s n^{1/4} \big) \le 4 e^{-s^2/16} . $$ {#eq:expo-lis}
:::

::: proof
Önce her $b \ge 1$ tam sayısı ve her $t > 0$ için şunu ispatlarız:
$$ \mathbb{P}\big( L_n \le b - t\sqrt{b} \big) \, \mathbb{P}(L_n \ge b) \le e^{-t^2/4} . $$ {#eq:expo-lis-product}
$U_i$'lerin uzayı sonlu değildir, bu yüzden sonlu bir uzay kullanırız. $K \ge 2$ ve $\xi_i = \lceil K U_i \rceil$ olsun ve $f_K(\xi)$, $\xi_1, \dots, \xi_n$'nin bir en uzun kesin artan alt dizisinin uzunluğu olsun. $\xi_i$'ler bağımsız ve $[K]$ üzerinde düzgün dağılımlıdır. $f_K$ fonksiyonu sertifikalanabilirdir: $f_K(y) \ge s$ ise uzunluğu $s$ olan kesin artan bir alt dizinin $s$ konumu buna sertifika olur. Bir koordinatın değişmesi $f_K$'yi en çok 1 değiştirir. Demek ki @thm:expo-certifiable, $L_n$ yerine $f_K(\xi)$ için @eq:expo-lis-product eşitsizliğini verir. $\xi_i$'ler birbirinden farklıysa $U_i$'lerle aynı sıradadırlar ve $f_K(\xi)$, $U_i$'ler için olan uzunluğa eşittir. Verilen iki $\xi_i$ $1/K$ olasılıkla eşittir, dolayısıyla birleşim sınırı, iki uzunluğun en çok $\binom{n}{2}/K$ olasılıkla farklı olduğunu gösterir. Böylece @eq:expo-lis-product eşitsizliğindeki her olasılığın $f_K(\xi)$ için olanı, $L_n$ için olanından en çok $\binom{n}{2}/K$ kadar farklıdır. $K \to \infty$ alın.

$u = s n^{1/4}$ ve $m = m_n$ olsun; $L_n \ge 1$ olduğundan $m \ge 1$ olduğuna dikkat edin. Alt kuyruk için @eq:expo-lis-product eşitsizliğinde $b = m$ ve $t = u/\sqrt{m}$ alın ve $\mathbb{P}(L_n \ge m) \ge 1/2$'ye bölün. $m \le 3\sqrt{n}$ olduğundan
$$ \mathbb{P}(L_n \le m - u) \le 2 e^{-u^2/(4m)} \le 2 e^{-u^2/(12\sqrt{n})} = 2 e^{-s^2/12} . $$
Üst kuyruk için $b - t\sqrt{b} = m$ olacak biçimde $b = \lceil m + u \rceil$ ve $t = (b - m)/\sqrt{b}$ olsun. O zaman $\mathbb{P}(L_n \le b - t\sqrt{b}) = \mathbb{P}(L_n \le m) \ge 1/2$'dir ve @eq:expo-lis-product $\mathbb{P}(L_n \ge b) \le 2 e^{-(b - m)^2/(4b)}$ verir. $y \mapsto (y - m)^2/y$ dönüşümü $y \ge m$ için artar ve $b \ge m + u$'dur, dolayısıyla $(b - m)^2/b \ge u^2/(m + u)$. $s \le n^{1/4}$ olduğundan $u \le \sqrt{n}$ ve $m + u \le 4\sqrt{n}$ olur. $L_n$ bir tam sayı olduğundan $\mathbb{P}(L_n \ge m + u) = \mathbb{P}(L_n \ge b)$'dir, dolayısıyla
$$ \mathbb{P}(L_n \ge m + u) \le 2 e^{-u^2/(16\sqrt{n})} = 2 e^{-s^2/16} . $$
İki kuyruğun toplamı en çok $4 e^{-s^2/16}$'dır.
:::

$n = 10^4$ için $n^{1/4} = 10$'dur. $s = 4\sqrt{\ln 40} \approx 7.683$ seçimi @eq:expo-lis eşitsizliğinin sınırını $4/40 = 0.1$'e eşit yapar, dolayısıyla $L_n$'nin ortancasına uzaklığı en az $0.9$ olasılıkla $76.83$'ten küçüktür. @fig:expo-lis-law bu pencereyi 500 örneğin örneklem ortancası etrafında gösteriyor, @fig:expo-tails ise iki kuyruk sınırını örneklerle karşılaştırıyor.

::: figure fig:expo-lis-law {fig=d4-expo-lis-law width=1}
$10^4$ değerli 500 rastgele listenin bir en uzun artan alt dizisinin uzunluğu (tohum 12). Uzunluklar 181'den 205'e kadardır; örneklem ortancası 192, örneklem ortalaması 192.316 ve örneklem standart sapması 4.37'dir. Kesikli bir çizgi $2\sqrt{n} = 200$'ü işaretler. Ayraç, örneklem ortancası etrafında 115.17'den 268.83'e kadar olan penceredir; bunun dışı için @thm:expo-lis en çok 0.1 olasılığa izin verir.
:::

::: figure fig:expo-tails {fig=d4-expo-tails width=1}
$n = 10^4$ ile $L_n$ için kuyruk sınırları. Sınırlı farkların $2\exp(-2u^2/10^4)$ sınırı $u = 100$'de $0.2707$'dir ve ancak $u = 58.9$'dan itibaren 1'in altındadır. @thm:expo-lis teoreminin $4\exp(-u^2/1600)$ sınırı $u = 47.1$'den itibaren 1'in altındadır ve $u = 100$'de $0.0077$'dir. @fig:expo-lis-law içindeki 500 örnek arasında $|L_n - 192| \ge u$ olanların gözlenen oranı $u = 5$'te $0.31$, $u = 10$'da $0.03$ ve $u = 14$'ten itibaren 0'dır (tohum 12).
:::

İki sınırın merkezleri farklıdır, biri beklenen değer, öteki ortancadır; ama burada ikisi de 192'ye birkaç birim uzaklıktadır. Örnekler, $n^{1/4}$ penceresinin hâlâ çok büyük olduğunu gösteriyor: örneklem standart sapması $4.37$'dir ve $n^{1/6} \approx 4.64$'e yakındır. Baik, Deift ve Johansson [@baikdeiftjohansson1999], $(L_n - 2\sqrt{n})/n^{1/6}$'nın rastgele matris teorisinin Tracy-Widom dağılımına dağılımda yakınsadığını ispatladı. Talagrand eşitsizliği $1/6$ üssüne ulaşmaz.

::: check chk:expo-lis
1. @prop:expo-lis-size önermesinin 2. maddesini kullanarak $\mathbb{P}(L_{100} \ge 40)$'ı sınırlayın.
2. @thm:expo-lis teoreminin ispatı neden $m_n \le 3\sqrt{n}$ sınırını gerektirir?
3. $n = 10^4$ için hangi $s$, @eq:expo-lis eşitsizliğinin sınırını $0.01$'e eşit yapar ve pencerenin yarı genişliği nedir?
:::
