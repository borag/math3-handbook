---
title: "Artış noktaları"
source: content/P4-stochastic-processes/11-brownian-paths/06-bpth-increase.md
source_hash: "c5d1adf6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yol hiçbir aralıkta yükselmez. Daha küçük değerlerden daha büyük değerlere geçtiği tek bir anı olabilir mi?

::: definition def:bpth-point-of-increase (Artış noktası)
$f \colon [0, \infty) \to \mathbb{R}$ bir fonksiyon ve $t > 0$ bir an olsun. Şunu sağlayan bir $\varepsilon \in (0, t]$ varsa $t$'ye $f$'nin bir **artış noktası** (point of increase) denir:
$$ f(u) \le f(t) \text{ şunlar için: } u \in [t - \varepsilon, t] \qquad \text{ve} \qquad f(t) \le f(v) \text{ şunlar için: } v \in [t, t + \varepsilon] . $$
:::

::: lean def:bpth-point-of-increase
:::

Sabit tutulan bir $t > 0$ anı hemen hemen kesin olarak $B$'nin bir artış noktası değildir, çünkü $t$'den hemen sonra $B_t$'nin altında değerler bulunur. @ex:bpth-exceptional örneğindeki gibi bu, rastgele artış noktalarını dışlamaz. Son kısım da onları dışlamaz.

::: example ex:bpth-one-point (Hiçbir yerde monoton olmayan, artış noktası olan bir fonksiyon)
$B$'nin @prop:bpth-nowhere-monotone önermesindeki gibi bir yolunu alın ve $t \ge 0$ için $f(1 + t) = \lvert B_t \rvert$, $0 \le t \le 1$ için $f(1 - t) = - \lvert B_t \rvert$ olsun. $f$ fonksiyonu süreklidir ve $1$ bir artış noktasıdır. Ama $f$ hiçbir aralık üzerinde monoton değildir: her aralık, $B$'nin üzerinde sıfırı olmadığı daha küçük bir aralık içerir ve orada $\lvert B \rvert$, $B$ ya da $-B$'dir. Dolayısıyla bir ispat, monoton aralıkların yokluğundan fazlasını kullanmak zorundadır.
:::

::: proposition prop:bpth-no-increase (Hiçbir artış noktası yoktur) {lean="none: the proof by Dvoretzky, Erdős and Kakutani is long and is not in Lean yet"}
Hemen hemen kesin olarak bir Brown hareketinin yolunun hiçbir artış noktası yoktur.
:::

Bu, Dvoretzky, Erdős ve Kakutani'nin bir teoremidir [@dvoretzky1961]. Bu kısmın geri kalanı, rastgele yürüyüşlerle bir ispatın ana hatlarını verir [@morters2010, Kısım 5.2]. Bu tam bir ispat değildir. @exr:bpth-dvoretzky1961 yürüyüş için adımları doldurur ve Brown hareketi üzerine bir olguyu ispatsız kabul eder.

$n$ adımlı bir ızgarada $S_k = B_{k/n}$ değerlerine bakın. Bütün $i \le k$ için $S_i \le S_k$ ve bütün $j \ge k$ için $S_k \le S_j$ ise $k$'ye $S_0, \ldots, S_n$'nin bir artış noktası deyin. Birinci fikir bu noktaları ortalamada saymaktır. Ortalama $0$'a yakınsamaz.

::: lemma lem:bpth-one-on-average (Ortalamada tek bir artış noktası) {lean="none: the proof needs a combinatorial lemma for exchangeable walks, which is not in Lean yet"}
$S_0 = 0$ olsun ve $S_k$, $\sigma > 0$ ile, $k$ bağımsız $N(0, \sigma^2)$ adımının toplamı olsun. Her $n$ için $S_0, \ldots, S_n$'nin artış noktalarının beklenen sayısı $1$'dir.
:::

::: proof
$A_k = \{S_i \le S_k \text{, } i \le k \text{ için}\}$ ve $C_k = \{S_j \ge S_k \text{, } j \ge k \text{ için}\}$ olsun. Bunlar ayrık adım kümelerine bağlıdır, dolayısıyla $k$, $\mathbb{P}(A_k) \, \mathbb{P}(C_k)$ olasılıkla bir artış noktasıdır. Adımlar simetriktir, dolayısıyla $\mathbb{P}(C_k) = \mathbb{P}(S_j \le S_k \text{, } j \ge k \text{ için})$'dir. Demek ki çarpım, $S_0, \ldots, S_n$'nin maksimumuna $k$'de ulaşılması olasılığıdır. Hemen hemen kesin olarak maksimuma yalnız bir $k$'de ulaşılır, çünkü birbirine eşit iki değer yoktur. Dolayısıyla olasılıkların toplamı $1$'dir.
:::

Dolayısıyla ortalama sayı hiçbir şey ispatlamaz. İkinci fikir, artış noktalarının gruplar hâlinde gelmesidir. Yürüyüşün bir artış noktası bulunduğunu varsayın ve $k$ bunların ilki olsun. $k$'den sonra yürüyüş, $S_k$'nin üstünde kalan bir yürüyüştür. Daha sonraki bir $l$ anı da, yürüyüş $k$'den $l$'ye kadar $S_l$'nin altında, $l$'den sonra $S_l$'nin üstünde kalırsa, bir artış noktasıdır. Bunun koşullu olasılığı en az bir sabit kere $1/(l - k)$'dir. Dolayısıyla ilk yarıda bir artış noktası varsa bunlardan ortalamada en az $c \log n$ tane vardır. Bütün yürüyüşler üzerinden ortalama $1$ olduğundan, ilk yarıda bir artış noktası bulunması olasılığı en çok $1/(c \log n)$'dir. Zaman ters çevrildiğinde ikinci yarı da benzerdir. Dolayısıyla $n$ adımlı bir yürüyüşün en çok $C / \log n$ olasılıkla bir artış noktası vardır.

Üçüncü fikir bunu $B$'ye taşır. İki ızgara anı arasında yolun bir artış noktası, ızgara değerlerinden birini vermek zorunda değildir. Bu nedenle ispat $B$'ye, küçük bir $r > 0$ kadar hareket ettiği ardışık anlarda bakar. Bu değerler basit bir rastgele yürüyüş oluşturur ve $B$'nin bir artış noktası yürüyüşün bir artış noktasını verir. $r \downarrow 0$ iken adım sayısı sonsuza, $C / \log n$ sınırı $0$'a gider.

@alg:bpth-increase bir yürüyüşün artış noktalarını tek bir geçişte bulur. Hiçbir önceki değerin yasaklamadığı anları tutar ve ardından daha küçük bir değer geldiğinde böyle bir anı siler. Tutulan anlardaki değerler hiçbir zaman azalmaz, dolayısıyla daha küçük değer yalnızca listenin sonundan anlar siler.

::: algorithm alg:bpth-increase (Bir yürüyüşün artış noktaları) {lean="none: this library has only a part of the correctness of the algorithm"}
```go file=examples/P4/bmpaths/bmpaths.go region=increase
// PointsOfIncrease returns the times k with b[i] <= b[k] for i <= k and
// b[k] <= b[j] for j >= k.
func PointsOfIncrease(b []float64) []int {
    var keep []int
    top := math.Inf(-1)
    for k, x := range b {
        for len(keep) > 0 && b[keep[len(keep)-1]] > x {
            keep = keep[:len(keep)-1]
        }
        if x >= top {
            keep, top = append(keep, k), x
        }
    }
    return keep
}
```
:::

::: example ex:bpth-increase-count (Artış noktası olan yürüyüşler ne kadar seyrektir?)
Go testi, üç $n$ uzunluğunun her biri için, normal adımlı $10\,000$ yürüyüş simüle eder. Tablo, en az bir artış noktası olan yürüyüşlerin payını, bütün yürüyüşler üzerinden ortalama nokta sayısını ve bir artış noktası olan yürüyüşler üzerinden ortalamayı gösterir.

| $n$ | noktası olanların payı | ortalama, bütün yürüyüşler | ortalama, noktası olan yürüyüşler |
| --- | --- | --- | --- |
| $2^4$ | $0.339$ | $0.989$ | $2.91$ |
| $2^8$ | $0.239$ | $0.988$ | $4.13$ |
| $2^{12}$ | $0.179$ | $0.995$ | $5.56$ |

Üçüncü sütun @lem:bpth-one-on-average ile uyuşur. Son sütun, ikinci fikrin söylediği gibi, $\log n$ ile büyür ve pay düşer. Düşüş yavaştır: ilk satırdan sonuncuya $\log n$ üç katına çıkar, pay ise yaklaşık yarıya düşer. Dolayısıyla tek bir ızgara üzerindeki bir simülasyon $B$'nin hiçbir artış noktası olmadığını gösteremez.
:::

@fig:bpth-increase içindeki resim, kaba bir ızgarada bulunan ve daha ince bir ızgarada kaybolan bir artış noktası gösterir.

::: figure fig:bpth-increase {fig=p4-bpth-increase width=1.0 panels=2}
$[0, 1]$ üzerinde, numpy tohumu $1617$ ile simüle edilmiş bir yol. (a) İnceliği $2^{-5}$ olan ızgarada işaretli $0.5625$ anı, $33$ değerin bir artış noktasıdır: daha öncekilerin hiçbiri daha yüksek, daha sonrakilerin hiçbiri daha alçak değildir. (b) İnceliği $2^{-12}$ olan ızgarada artış noktası değildir. Yol, kalın parçalarda, işaretli andan önce kesikli düzeyin üstünde, sonra onun altındadır. Bu daha ince ızgaranın hiçbir artış noktası yoktur.
:::

::: check chk:bpth-increase
1. $f$'nin kesin bir yerel minimumu bir artış noktası mıdır? $f(t) = (t - 1)^3$ için $t = 1$ bir artış noktası mıdır?
2. $S_0, \ldots, S_n$ yürüyüşünün azalış noktalarının beklenen sayısı nedir?
3. $n = 1$ olan yürüyüşü verin ve @lem:bpth-one-on-average lemmasını onun için kontrol edin.
:::
