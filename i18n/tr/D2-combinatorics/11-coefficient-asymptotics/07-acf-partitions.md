---
title: Bölüntü sayılarının büyümesi
source: content/D2-combinatorics/11-coefficient-asymptotics/07-acf-partitions.md
source_hash: "7b5868e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'teki $p(n)$ bölüntü sayıları, $n$'nin her kuvvetinden daha hızlı, $K > 1$ olan her $K^n$ değerinden daha yavaş büyür. Üreteç fonksiyonları olan $P(z) = \prod_m 1/(1 - z^m)$ çarpımının yakınsaklık yarıçapı 1'dir, bu yüzden büyüme hızı 1'dir ve birim çemberin, bir $m$ için $z^m = 1$ olan her noktası bir tekilliktir. @sec:acf-poles ve @sec:acf-singularity kısımlarındaki yöntemler burada uygulanamaz. @sec:acf-saddle-bound kısmındaki eyer noktası sınırı $\log p(n) \le \pi\sqrt{2n/3}$ üst sınırını vermişti. Bu kısım, sınırın hem mertebesinin hem de sabitinin doğru olduğunu gösterir.

## Bir alt sınır

::: proposition prop:acf-partition-lower (Bölüntüler için bir alt sınır) {lean="none: an explicit lower bound for `p(n)`, long"}
Her $n \ge 1$ için $\log p(n) \ge 2\sqrt n - 2 \log n - 6$.
:::

::: proof
$n < 4$ için sağ taraf negatiftir ve $p(n) \ge 1$ olur. $n \ge 4$ olsun ve $k = \lfloor \sqrt n \rfloor \ge 2$ alalım. $n$'nin $k$ parçalı bir [[composition-of-integer|bileşimi]], parçaları sıralandığında $k$ parçalı bir bölüntü verir ve en çok $k!$ bileşim aynı bölüntüyü verir. Böyle $\binom{n-1}{k-1}$ bileşim vardır, bu yüzden şu eşitsizlik geçerlidir:
$$ p(n) \ge \frac{1}{k!} \binom{n-1}{k-1} \ge \frac{(n - k)^{k-1}}{k! \, (k - 1)!} \ge \frac{(n - k)^{k-1}}{(k!)^2} . $$
$\log 2 + \dots + \log(k - 1)$ toplamını $\log x$ fonksiyonunun 1'den $k$'ye integraliyle karşılaştırın: bu, $\log k! \le \log k + k \log k - k + 1$ verir. $n \ge k^2$ olduğundan $n - k \ge k^2 (1 - 1/k)$ olur ve $0 \le u \le \tfrac12$ için $\log(1 - u) \ge -2u$ eşitsizliği $\log(n - k) \ge 2 \log k - 2/k$ verir. Böylece şu eşitsizlik çıkar:
$$ \log p(n) \ge (k - 1)(2\log k - 2/k) - 2 \bigl( (k + 1) \log k - k + 1 \bigr) \ge 2k - 4 \log k - 4 . $$
$k > \sqrt n - 1$ ve $\log k \le \tfrac12 \log n$ olduğundan bu değer en az $2\sqrt n - 2\log n - 6$ olur.
:::

Demek ki $\log p(n)$, $2\sqrt n - O(\log n)$ ile $2.565\sqrt n$ arasındadır. Alt sınır yalnızca yaklaşık $\sqrt n$ parçalı bölüntüleri sayar. Oysa $n$'nin bir bölüntüsü tipik olarak yaklaşık $\frac{\sqrt{6n}}{2\pi} \log n$ parçalıdır ve sabit bu yüzden kaybolur. Daha ince bir sayım tam sonucu verir.

::: theorem thm:acf-partition-log (p(n) sayısının logaritması) {lean="none: rests on the two bounds"}
$\log p(n) \sim \pi \sqrt{2n/3}$.
:::

Üst yarı @prop:acf-partition-bound ile verilmiştir. P. Erdős, alt yarının temel bir ispatını 1942'de verdi [@erdos1942]. İspata, $\sigma(k)$ sayısı $k$'nin bölenleri toplamı olmak üzere $n \, p(n) = \sum_{k=1}^{n} \sigma(k) \, p(n - k)$ özdeşliğiyle başladı ve $n$ üzerinden tümevarımla $c = \pi\sqrt{2/3}$ için $p(n) \ge e^{(c - \varepsilon)\sqrt n}$ olduğunu gösterdi. İspatı burada yinelemiyoruz. @thm:acf-partition-log içindeki yakınsama yavaştır: $\log p(n) / \bigl(\pi\sqrt{2n/3}\bigr)$ oranı $n = 100$ için $0.74$, $n = 1000$ için $0.89$'dur. Nedeni sonraki teoremdeki $1/n$ çarpanıdır; bu $n$ değerleri için çarpanın logaritması $\sqrt n$ yanında küçük değildir.

## Hardy ve Ramanujan formülü

::: theorem thm:acf-hardy-ramanujan (Hardy ve Ramanujan) {lean="none: the circle method, long"}
$$ p(n) \sim \frac{1}{4\sqrt3 \, n} \, e^{\pi \sqrt{2n/3}} . $$ {#eq:acf-hardy-ramanujan}
:::

G. H. Hardy ve S. Ramanujan bunu 1918'de ispatladı [@hardyramanujan1918]; biz teoremi ispatsız veriyoruz. Yöntemleri çember üzerinde bir eyer noktası yöntemidir ve yeni bir özelliği vardır. $P(r e^{i\theta})$ fonksiyonu yalnızca $\theta = 0$ yakınında değil, $2\pi h/k$ açılarının her birinin yakınında da büyüktür, çünkü $P$'nin birimin bütün köklerinde tekillikleri vardır. En büyük katkı $\theta = 0$ noktasından gelir ve @eq:acf-hardy-ramanujan formülünü verir. Birimin öbür köklerinin katkıları üstel olarak daha küçüktür ve Hardy ile Ramanujan bunları bir seri olarak ekledi. Her terim, $P$'nin $z \mapsto e^{2\pi i h/k} z$ dönüşümleri altındaki bir fonksiyonel denkleminden gelir ve bu, modüler formlar teorisine aittir. Tablo, formülü @thm:ptid-euler-recurrence içindeki indirgeme bağıntısının hesapladığı kesin değerlerle karşılaştırır.

| $n$ | $p(n)$ | @eq:acf-hardy-ramanujan | oran |
| --- | --- | --- | --- |
| 10 | 42 | 48.10 | 1.145 |
| 50 | 204226 | $2.176 \cdot 10^{5}$ | 1.065 |
| 100 | 190569292 | $1.993 \cdot 10^{8}$ | 1.046 |
| 200 | 3972999029388 | $4.100 \cdot 10^{12}$ | 1.032 |
| 1000 | $2.406 \cdot 10^{31}$ | $2.440 \cdot 10^{31}$ | 1.014 |

Oran, $c \approx 0.44$ olmak üzere $1 + c/\sqrt n$ gibi 1'e yakınsar. @fig:acf-partitions içindeki resim logaritmaları gösterir. @prop:acf-partition-bound içindeki $\pi\sqrt{2n/3}$ sınırı, $\log p(n)$ değerinin yaklaşık $\log(4\sqrt3 \, n)$ kadar üstünde kalır. @eq:acf-hardy-ramanujan formülünün logaritması ise $\log p(n)$ değerinden ayırt edilemeyecek kadar yakındır.

::: figure fig:acf-partitions {fig=d2-acf-partitions width=0.9}
$n \le 1000$ için $p(n)$ sayısının logaritması noktalarla, üç eğriye karşı gösteriliyor: üst sınır $\pi\sqrt{2n/3}$, Hardy ve Ramanujan formülünün logaritması (renkli) ve kesikli çizilen alt sınır $2\sqrt n - 2\log n - 6$. Hardy ve Ramanujan formülü noktaların üzerindedir.
:::

Aynı adımlar birçok çarpım için işe yarar. Farklı parçalı bölüntülerin üreteç fonksiyonu $\prod_m (1 + z^m)$ çarpımıdır ve $\sum_m \log(1 + e^{-mt})$ toplamını bir integralle karşılaştırmak, sayıları $q(n)$ için $\log q(n) \le \pi\sqrt{n/3}$ sonucunu verir (@exr:acf-distinct-parts alıştırmasında).

`examples/D2/asymptotics` içindeki `Compare` fonksiyonu, bu bölümün kesin sayımlarını asimptotik biçimlerinin yanında yazdırır. Kesin değerleri `examples/D2/series` içindeki serilerle ve `examples/D2/partitions` içindeki bölüntülerle hesaplar, biçimleri ise `float64` ile logaritmalar üzerinden hesaplar:

::: algorithm alg:acf-compare (Kesin değerlere karşı asimptotik biçimler)
1. girdi: kesin tam sayılardan oluşan bir $a_n$ dizisi ve asimptotik biçiminin logaritması olan bir $\ell(n)$ fonksiyonu
2. bir büyüklük listesindeki her $n$ için:
3. | $\lambda \gets \log a_n$, $a_n$ tam sayısının bitlerinden
4. | $n$ değerini ve $\exp\bigl(\ell(n) - \lambda\bigr)$ değerini, yani biçimin $a_n$'ye oranını yazdırın
:::

```go file=examples/D2/asymptotics/compare.go region=compare
for _, n := range ns {
    lambda := LogBig(a[n])
    ratio := Ratio(a[n], logForm(n))
    fmt.Fprintf(w, "%5d  log a_n = %10.4f  form/a_n = %.6f\n", n, lambda, ratio)
}
```

::: check chk:acf-partitions
1. $p(10) = 42$ olmak üzere @prop:acf-partition-bound ve @prop:acf-partition-lower sonuçlarını $n = 10$ için kontrol edin.
2. $p(5) = 7$ olmak üzere @eq:acf-hardy-ramanujan formülünün $p(n)$'ye oranını $n = 5$ için hesaplayın.
3. @eq:acf-hardy-ramanujan formülüne göre $p(1000)$ kaç ondalık basamaklıdır?
:::
