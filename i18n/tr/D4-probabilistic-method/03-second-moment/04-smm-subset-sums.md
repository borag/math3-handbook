---
title: "Farklı alt küme toplamları"
source: content/D4-probabilistic-method/03-second-moment/04-smm-subset-sums.md
source_hash: "ead1ff2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{1, 2, 4, \dots, 2^{k - 1}\}$ kümesinin hiçbir iki alt kümesinin toplamı aynı değildir, çünkü her tam sayının tek bir ikili açılımı vardır. Böyle bir kümenin en büyük elemanı ne kadar küçük olabilir? İkinci moment bir alt sınır verir.

::: definition def:smm-distinct-sums (Farklı alt küme toplamları)
$k$ pozitif tam sayıdan oluşan bir $\{x_1, \dots, x_k\}$ kümesinin $2^k$ alt kümesinin $2^k$ farklı toplamı varsa bu kümeye **alt küme toplamları farklı küme** (set with distinct subset sums) denir. Burada boş alt kümenin toplamı 0'dır.
:::

::: lean def:smm-distinct-sums
:::

Örneğin $\{3, 5, 6, 7\}$'nin alt küme toplamları farklıdır, $\{1, 2, 3\}$'ünkiler ise farklı değildir, çünkü $1 + 2 = 3$'tür. $[n]$'nin, alt küme toplamları farklı olan $k$ tam sayılı bir küme içermesini sağlayan en küçük $n$ kaçtır? Buna $k$ için en büyük elemanın en küçük değeri deriz. 2'nin kuvvetleri, bunun en çok $2^{k - 1}$ olduğunu gösterir. @fig:smm-subset-sums, en büyük elemanları daha küçük olan kümeler gösteriyor.

::: figure fig:smm-subset-sums {fig=d4-smm-subset-sums width=1}
(a) Conway ve Guy'ın $k = 1, \dots, 6$ elemanlı, alt küme toplamları farklı kümeleri. En büyük elemanları olan 1, 2, 4, 7, 13 ve 24, olabilecek en küçük değerlerdir. (b) $\{3, 5, 6, 7\}$'nin 16 alt küme toplamı, 0'dan 21'e giden doğru üzerinde. Hepsi farklıdır ve 0'dan 21'e kadar olan 22 sayıdan 6'sı toplam olarak çıkmaz.
:::

## Sayma ve ikinci moment

İlk sınır saymadan gelir. $[n]$ içindeki bir kümenin $2^k$ toplamının hepsi $\{0, 1, \dots, kn\}$ içindedir ve bunlar farklıdır, dolayısıyla $2^k \le kn + 1$. Böylece $n \ge (2^k - 1)/k$ olur ve logaritma almak $k \le \log_2 n + \log_2 \log_2 n + O(1)$ verir. Ama toplamların çoğu ortaya yakındır. Rastgele bir alt kümenin toplamının beklenen değeri $\frac12 \sum x_i$'dir, standart sapması ise $nk$ değil, $n \sqrt{k}$ mertebesindedir. Chebyshev eşitsizliği bunu kesinleştirir.

::: theorem thm:smm-subset-sums (Erdős ve Moser) {lean="none: a second moment bound with real estimates; the proof is long"}
$\{x_1, \dots, x_k\} \subseteq [n]$ kümesinin alt küme toplamları farklıysa
$$ n \ge \frac{2^{k + 1} - 3}{3 \sqrt{3k}} . $$ {#eq:smm-subset-bound}
Dolayısıyla $k \le \log_2 n + \frac12 \log_2 \log_2 n + O(1)$ olur.
:::

::: proof
$\varepsilon_1, \dots, \varepsilon_k$ bağımsız olsun ve her biri $1/2$ olasılıkla 0'a, $1/2$ olasılıkla 1'e eşit olsun. $X = \sum_i \varepsilon_i x_i$, düzgün dağılımla seçilen rastgele bir alt kümenin toplamı olsun. Beklenen değeri $m = \frac12 \sum_i x_i$'dir. Terimler bağımsızdır ve $\operatorname{Var}(\varepsilon_i x_i) = x_i^2/4$'tür, dolayısıyla $\sigma^2 = \operatorname{Var} X = \frac14 \sum_{i = 1}^{k} x_i^2 \le k n^2 / 4$. $\lambda > 1$ olsun. Chebyshev eşitsizliği gereğince $\mathbb{P}(\lvert X - m \rvert < \lambda \sigma) \ge 1 - 1/\lambda^2$ olur. Şimdi sayarız. Toplamlar farklıdır, bu yüzden $X$ her tam sayı değerini $2^{-k}$ ya da 0 olasılıkla alır. $m$ etrafındaki $2 \lambda \sigma$ uzunluğundaki açık aralık en çok $2 \lambda \sigma + 1$ tam sayı içerir. Dolayısıyla
$$ 1 - \frac{1}{\lambda^2} \le \mathbb{P}(\lvert X - m \rvert < \lambda \sigma) \le \frac{2 \lambda \sigma + 1}{2^k} \le \frac{\lambda n \sqrt{k} + 1}{2^k} . $$
$1 - 1/\lambda^2 = 2/3$ olsun diye $\lambda = \sqrt{3}$ alın. O zaman $2^{k + 1}/3 \le \sqrt{3k} \, n + 1$ olur; bu, @eq:smm-subset-bound eşitsizliğidir.

İkinci iddia için $2^{k + 1} \le 3 \sqrt{3k} \, n + 3 \le 6 \sqrt{3k} \, n$ eşitsizliğinde logaritma alın. Bu, $k \le \log_2 n + \frac12 \log_2 k + O(1)$ verir. Sayma sınırı, yeterince büyük her $n$ için $k \le 2 \log_2 n$ verir, dolayısıyla $\frac12 \log_2 k \le \frac12 \log_2 \log_2 n + \frac12$ olur.
:::

$k = 1, \dots, 7$ için, en büyük elemanın en küçük değeri üzerindeki @eq:smm-subset-bound sınırı sırasıyla $0.19$, $0.68$, $1.44$, $2.79$, $5.25$, $9.82$ ve $18.40$'tır. Gerçek değerler 1, 2, 4, 7, 13, 24 ve 44'tür. Sınır $2^k / \sqrt{k}$ gibi büyür, gerçek değerin $2^k$'ye oranı ise $1/2$'den $0.34$'e yavaşça iner.

Erdős, en büyük elemanın en küçük değerinin bir $c > 0$ sabiti için en az $c \, 2^k$ olduğu sanısını ortaya attı; bu sanı hâlâ çözülmemiştir. Conway ve Guy'ın kümelerinin en büyük elemanları 1, 2, 4, 7, 13, 24, 44, 84, 161, 309 diye gider ve $8 \le k \le 14$ için $2^k/3$'ten küçüktür.

## En büyük elemanın en küçük değerini arama

Bir arama, küçük $k$ için en büyük elemanın en küçük değerini bulur.

::: algorithm alg:smm-subset-sums (En büyük elemanın en küçük değeri)
1. $n = k, k + 1, \dots$ için: $n$'yi $S$ kümesine koyun ve $S$'nin alt küme toplamlarının $\Sigma$ kümesini tutun
2. son elemandan küçük $x$ elemanlarını azalan sırada ekleyin; $x + \Sigma$, $\Sigma$ ile kesişiyorsa $x$'i atlayın, çünkü o zaman iki alt kümenin toplamı aynıdır
3. her biri en çok $x$ olan, henüz eklenecek $r$ eleman $S$'nin toplamını $2^k - 1$'e çıkaramıyorsa o dalı bırakın
4. ilk $n$'yi ve $k$ elemanlı ilk $S$ kümesini döndürün
:::

Adım 3 geçerlidir, çünkü $2^k$ farklı toplam 0 ile kümenin toplamı arasındadır. `MinLargest` programı $\Sigma$'yı bir bit kümesi olarak tutar ve $x$'i eklemek onu $x$ kadar kaydırır.

```go file=examples/D4/secondmoment/secondmoment.go region=subset-sums
if total+r*x-r*(r-1)/2 < 1<<k-1 {
    return nil
}
moved := shift(sums, x)
if count(and(moved, sums)) > 0 {
    continue
}
```

Test, $k \le 7$ için `MinLargest` programını kontrol eder; ayrıca `DistinctSums`'ın $\{3, 5, 6, 7\}$'yi kabul ettiğini ve $\{1, 2, 3\}$'ü reddettiğini kontrol eder.

::: check chk:smm-subset-sums
1. $\{2, 3, 4\}$'ün alt küme toplamları farklı mıdır? $\{2, 3, 5\}$'inkiler farklı mıdır?
2. @thm:smm-subset-sums teoreminin ispatında $X$ neden her değeri $2^{-k}$ ya da 0 olasılıkla alır?
3. @eq:smm-subset-bound sınırını $k = 10$ için hesaplayın ve $(2^{10} - 1)/10$ ile karşılaştırın.
:::
