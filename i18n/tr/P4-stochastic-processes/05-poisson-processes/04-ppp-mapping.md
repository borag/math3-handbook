---
title: "Kısıtlama, süperpozisyon, dönüşüm ve seyreltme"
source: content/P4-stochastic-processes/05-poisson-processes/04-ppp-mapping.md
source_hash: "130c0cf8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P3, doğru üzerinde iki Poisson sürecini birleştirdi ve bir süreci sabit yanlılıkta madenî paralarla ikiye ayırdı. İki işlem de her Polonya uzayı üzerinde çalışır; bir üçüncüsü ise noktaları bir dönüşümle taşır.

::: proposition prop:ppp-restriction (Kısıtlama ve süperpozisyon) {lean="none: this library has not stated the independence of the restrictions yet"}
1. $N$, yoğunluğu $\Lambda$ olan bir Poisson nokta süreci ve $B_1, B_2, \ldots$ ayrık Borel kümeleri olsun. $N(\cdot \cap B_1), N(\cdot \cap B_2), \ldots$ kısıtlamaları, yoğunlukları $\Lambda(\cdot \cap B_j)$ olan bağımsız Poisson nokta süreçleridir.
2. $N_1, N_2, \ldots$, $S$ üzerinde, yoğunlukları $\Lambda_1, \Lambda_2, \ldots$ olan bağımsız Poisson nokta süreçleri ve $\Lambda = \sum_j \Lambda_j$ σ-sonlu olsun. O zaman $\sum_j N_j$, yoğunluğu $\Lambda$ olan bir Poisson nokta sürecidir.
:::

::: proof
1. Her kısıtlama @def:ppp-poisson tanımını sağlar. Bağımsızlık için sonlu sayıda kısıtlama ve her birinin sonlu sayıda sayısını almak yeter, çünkü bu sayılar σ-cebirlerini üreten π-sistemleri verir (@thm:indep-pi-system). $B_j$'nin içinde kullanılan kümeler $B_j$'yi sonlu sayıda ayrık parçaya böler. Parçaların sayıları, bütün $j$'ler için birlikte, bağımsızdır. Demek ki farklı $j$'ler için sayı grupları @thm:indep-grouping gereğince bağımsızdır.

2. $N = \sum_j N_j$ olsun. @lem:ppp-poisson-sum gereğince $N(A) \sim \operatorname{Poisson}(\Lambda(A))$'dır. Ayrık $A_1, \ldots, A_k$ için bütün $N_j(A_i)$ değişkenleri bağımsızdır, dolayısıyla $j$ üzerinden toplamlar bağımsızdır. $S_n$, $\Lambda(S_n) < \infty$ ile $S$'ye artıyorsa, hemen hemen kesin olarak $N(S_n) < \infty$'dur ve @thm:ppp-existence ispatının Adım 2'sindeki gibi, bütün $N_j$'lerin noktaları tek bir liste oluşturur. Demek ki $N$ bir nokta sürecidir.
:::

2\. madde, @prop:mkv-superposition önermesini herhangi bir Polonya uzayı üzerinde sayılabilir çoklukta sürece genişletir.

## Dönüşüm

$f \colon S \to S'$ başka bir Polonya uzayına ölçülebilir bir dönüşüm olsun. Her $X_i$ noktasını $f(X_i)$'ye taşıyın. Yeni noktaların $A$'daki sayısı, eski noktaların $f^{-1}(A)$'daki sayısıdır.

::: theorem thm:ppp-mapping (Dönüşüm teoremi)
$N$, $S$ üzerinde, noktaları $X_i$ ve yoğunluğu $\Lambda$ olan bir Poisson nokta süreci ve $f \colon S \to S'$ Borel ölçülebilir olsun. $\Lambda' = \Lambda \circ f^{-1}$ görüntü ölçüsünün σ-sonlu olduğunu varsayın. O zaman $f(X_i)$ noktaları $S'$ üzerinde, yoğunluğu $\Lambda'$ olan bir Poisson nokta süreci oluşturur. Her $y \in S'$ için $\Lambda'(\{y\}) = 0$ ise, hemen hemen kesin olarak, $f(X_i)$ noktaları birbirinden farklıdır.
:::

::: proof
Sayı $N'(A) = \sum_{i \le \kappa} \mathbf{1}_A(f(X_i)) = N(f^{-1}(A))$'dır ve dağılımı $\operatorname{Poisson}(\Lambda(f^{-1}(A))) = \operatorname{Poisson}(\Lambda'(A))$'dır. $A_1, \ldots, A_k$ ayrık ise $f^{-1}(A_1), \ldots, f^{-1}(A_k)$ da ayrıktır ve sayılar bağımsızdır. $\Lambda'$ σ-sonlu olduğundan $\Lambda'(S_n') < \infty$ olan $S_n' \uparrow S'$ kümeleri vardır, dolayısıyla hemen hemen kesin olarak $N'(S_n') < \infty$'dur. Bu, birinci iddiayı ispatlar; ikincisi @thm:ppp-existence teoreminin 3. maddesidir.
:::

::: lean thm:ppp-mapping
:::

Bu sonuca **Poisson süreçleri için dönüşüm teoremi** (mapping theorem for Poisson processes) denir. İki koşul da önemlidir. $(x, y) \mapsto x$ izdüşümü, düzlem üzerindeki homojen süreci her aralıkta sonsuz çok noktası olan bir kümeye gönderir ve $\Lambda'$ her aralıkta sonsuzdur. $f$, kütlesi pozitif olan bir küme üzerinde sabitse $\Lambda'$'nin bir atomu vardır ve birkaç nokta aynı yere düşebilir. Katlılıkla sayılan sayılar yine de Poisson dağılımlıdır.

::: example ex:ppp-distances (Başlangıç noktasına uzaklıklar)
$N$, $\mathbb{R}^2$ üzerinde hızı $\lambda$ olan homojen bir süreç ve $f(x) = \lvert x \rvert$ olsun. O zaman $\Lambda'([0, r])$, bir dairenin alanının $\lambda$ katıdır, dolayısıyla $\Lambda'([0, r]) = \lambda \pi r^2 = \int_0^r 2 \pi \lambda s \, ds$'dir. Uzaklıklar $[0, \infty)$ üzerinde, $2 \pi \lambda r$ yoğunluk fonksiyonu $r$ ile büyüyen bir Poisson süreci oluşturur (@fig:ppp-mapping). $r \mapsto \lambda \pi r^2$ ile bir kez daha dönüştürün. Yeni yoğunluk $[0, t]$'ye $t$ kütlesini verir, dolayısıyla Lebesgue ölçüsüdür. Demek ki sıralı $R_k$ uzaklıkları için $\lambda \pi R_1^2 < \lambda \pi R_2^2 < \cdots$ alanları, hızı $1$ olan bir Poisson sürecinin varış zamanlarıdır. Özel olarak @ex:ppp-nearest örneğindeki gibi $\lambda \pi R_1^2 \sim \operatorname{Exp}(1)$'dir ve $\lambda \pi R_k^2$'nin dağılımı $\operatorname{Gamma}(k, 1)$'dir.
:::

::: figure fig:ppp-mapping {fig=p4-ppp-mapping width=1.0 panels=2}
Birim dairede hızı $40$ olan bir sürecin, numpy tohumu $2$ ile bir simülasyonu üzerinde $x \mapsto \lvert x \rvert$ dönüşümü. (a) Noktalar ve yarıçapları $0.25$, $0.5$, $0.75$ ve $1$ olan çemberler. (b) Çentikler olarak uzaklıklar; dört halkadaki sayılar çubuklar, $40 \pi (r_2^2 - r_1^2)$ ortalamaları noktalar olarak.
:::

## Seyreltme

Her noktayı, yerine bağlı bir olasılıkla tutun.

::: proposition prop:ppp-thinning (Yere göre seyreltme) {lean="none: the proof rests on the marking theorem, which is not in Lean yet"}
$N$, noktaları $X_i$ ve yoğunluğu $\Lambda$ olan bir Poisson nokta süreci ve $p \colon S \to [0, 1]$ ölçülebilir olsun. Noktalar verildiğinde bağımsız madenî paralar atın ve $X_i$'yi $p(X_i)$ olasılıkla tutun. Tutulan noktalar ve öteki noktalar, yoğunlukları $\Lambda_1(A) = \int_A p \, d\Lambda$ ve $\Lambda_0(A) = \int_A (1 - p) \, d\Lambda$ olan iki bağımsız Poisson nokta süreci oluşturur.
:::

::: proof
$\varepsilon_i \in \{0, 1\}$, $X_i$'nin madenî parası olsun. Bu, sonraki kısımdaki @thm:ppp-marking teoreminin, ispatı bu önermeyi kullanmayan, $\varepsilon_i$ işaretli durumudur. O teorem gereğince $(X_i, \varepsilon_i)$ ikilileri $S \times \{0, 1\}$ üzerinde bir Poisson nokta süreci oluşturur. Yoğunluğu $S \times \{1\}$ üzerinde $\Lambda_1$, $S \times \{0\}$ üzerinde $\Lambda_0$'dır. Bu iki parça ayrıktır ve @prop:ppp-restriction önermesinin 1. maddesi iddiayı verir.
:::

Doğru üzerinde sabit bir $p$ için bu, @thm:mkv-thinning teoremidir. @exr:ppp-thinning önermeyi sayılardan ispatlar.

Seyreltme, sabit olmayan bir hız için bir örnekleyici de verir. $[a, b]$ üzerinde $\lambda(x) \le c$ ise, `SampleRate` fonksiyonunun yaptığı gibi, hızı $c$ olan bir süreçten örnek alın ve $x$'i $\lambda(x)/c$ olasılıkla tutun.

::: algorithm alg:ppp-thin (Seyreltme)
```go file=examples/P4/pointproc/pointproc.go region=thin
// Thin splits a list of points by independent coins: the point x goes to
// kept with the probability p(x), and to rest otherwise.
func Thin[P any](rng *rand.Rand, pts []P, p func(P) float64) (kept, rest []P) {
    for _, x := range pts {
        if rng.Float64() < p(x) {
            kept = append(kept, x)
        } else {
            rest = append(rest, x)
        }
    }
    return kept, rest
}
```
:::

::: lean alg:ppp-thin
:::

Go testi, birim kare üzerinde hızı $50$ olan süreci, $2$ tohumuyla $10^5$ çalıştırmada, $p(x, y) = x$ ile seyreltir. İki yoğunluğun da toplam kütlesi $50 \int_0^1 x \, dx = 25$'tir. Tutulan noktaların ortalama sayısı $25.004$ ve varyansı $24.93$, ötekilerin $25.011$ ve $24.85$'tir. İki sayının kovaryansı $-0.110$'dur ve standart hatası yaklaşık $25 / \sqrt{10^5} \approx 0.08$'dir. @fig:ppp-thinning tek bir çalıştırmayı gösterir.

::: figure fig:ppp-thinning {fig=p4-ppp-thinning width=1.0 panels=2}
Birim kare üzerinde hızı $200$ olan simüle bir Poisson sürecinin, numpy tohumu $3$ ile, $p(x, y) = x$ ile seyreltilmesi. (a) Tutulan noktalar dolu noktalar, ötekiler içi boş çemberler olarak. (b) On düşey şeritteki tutulan noktaların sayısı; $20x$ ortalamaları her şeridin ortasındaki $x$'te.
:::

::: check chk:ppp-mapping
1. Yıldızlar $\mathbb{R}^3$'te hızı $\lambda$ olan homojen bir Poisson süreci oluşturur. Başlangıç noktasına uzaklıklarının yoğunluğunun yoğunluk fonksiyonunu bulun.
2. $N$, $[0, \infty)$ üzerinde hızı $1$ olan homojen bir süreç olsun ve $x$ noktasını $e^{-x}$ olasılıkla tutun. Tutulan noktaların toplam sayısının dağılımı nedir?
3. $\mathbb{R}$ üzerindeki homojen bir sürecin noktaları tam sayılara aşağı yuvarlanıyor. Sonuç $\mathbb{R}$ üzerinde bir Poisson nokta süreci midir? Noktaları birbirinden farklı mıdır?
:::
