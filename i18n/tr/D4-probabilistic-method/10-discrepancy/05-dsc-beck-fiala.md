---
title: "Beck ve Fiala teoremi"
source: content/D4-probabilistic-method/10-discrepancy/05-dsc-beck-fiala.md
source_hash: "c2ef6aa6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadarki sınırlar nokta sayısına bağlıdır. Bazı sistemler seyrektir: kümeler büyük olabilse de her nokta yalnızca birkaç kümededir. Bir noktanın derecesi, onu içeren kümelerin sayısıdır. Beck ve Fiala, yalnızca en büyük derece $t$'ye bağlı bir sınır buldu. İspat, $[-1, 1]^n$ içindeki, bileşenleri gerçek sayı olan bir vektörü küpün bir köşesine taşır ve olasılık yerine doğrusal cebir kullanır.

::: theorem thm:dsc-beck-fiala (Beck ve Fiala) {lean="none: iterative rounding with linear algebra; the proof is long"}
$t \ge 1$ ve $\mathcal{S} = (S_1, \dots, S_m)$, $[n]$ üzerinde, her noktanın en çok $t$ kümede bulunduğu bir küme sistemi olsun. O zaman $\operatorname{disc}(\mathcal{S}) \le 2t - 1$'dir.
:::

::: proof
Yüzen bir boyama, $x(S) = \sum_{j \in S} x_j$ ile bir $x \in [-1, 1]^n$ vektörüdür. Bir $j$ noktası $\lvert x_j \rvert < 1$ ise yüzer, $x_j = \pm 1$ ise sabittir. Bir küme, $t$'den çok yüzen noktası varsa aktiftir. $x = 0$'dan başlarız ve şu kuralı koruruz: her aktif küme için $x(S) = 0$'dır. Başlangıçta kural geçerlidir, çünkü $x = 0$'dır.

En az bir noktanın yüzdüğünü varsayın. $F$ yüzen noktaların kümesi, $p = \lvert F \rvert \ge 1$ ve $a$ aktif kümelerin sayısı olsun. Yüzen bir nokta ile onu içeren aktif bir kümeden oluşan ikilileri sayın. Her aktif küme $t$'den çok ikili, her yüzen nokta en çok $t$ ikili verir. Dolayısıyla $a (t + 1) \le t p$ ve $a < p$'dir. Bilinmeyenleri $z_j$, $j \in F$, olan ve her aktif $S$ kümesi için bir $\sum_{j \in S \cap F} z_j = 0$ denklemi bulunan homojen sistemi ele alın. $a$ denklemi ve $p > a$ bilinmeyeni vardır, dolayısıyla bir $z \ne 0$ çözümü vardır (@cor:more-unknowns). $j \notin F$ için $z_j = 0$ olsun.

$x$'i, bütün bileşenleri $[-1, 1]$'de tutan en büyük $\tau > 0$ ile $x + \tau z$'ye taşıyın. Sabit noktalar hareket etmez ve en az bir yüzen nokta sabitlenir. Hareketten önce aktif olan her küme toplamını korur, çünkü $z(S) = 0$'dır; dolayısıyla kural hareketten sonra da geçerlidir. Bir küme aktif olmaktan çıkabilir, ama bir daha hiç aktif olmaz, çünkü sabitlenen noktalar bir daha yüzmez. Her hareket en az bir noktayı sabitler, dolayısıyla en çok $n$ hareketten sonra bütün noktalar sabittir ve $x$ bir $\chi$ boyamasıdır.

Bir $S$ kümesi alın ve $S$'nin aktif olmadığı ilk ana bakın. Bu, ya başlangıçtır ya da $S$'nin en çok $t$ yüzen noktası kalmasına yol açan hareketin sonudur. O anda $x(S) = 0$'dır: başlangıçta $x = 0$ olduğu için, öteki durumda $S$ hareket sırasında aktif olduğu için. O andan sonra yalnızca $S$'nin yüzen, en çok $t$ noktası değişir. Her biri $(-1, 1)$'deki bir değerden $\pm 1$'e gider, dolayısıyla 2'den az değişir. Böylece $\lvert \chi(S) \rvert < 2t$'dir. $\chi(S)$ bir tam sayı olduğundan $\lvert \chi(S) \rvert \le 2t - 1$'dir.
:::

@fig:dsc-beck-fiala, 12 noktalı bir sistem üzerindeki hareketleri gösteriyor. İlk hareketlerde birçok küme aktiftir ve eğriler birlikte hareket eder, çünkü $z$ çözümü birçok toplamı dengelemek zorundadır.

::: figure fig:dsc-beck-fiala {fig=d4-dsc-beck-fiala width=1}
12 nokta ve 8 küme üzerinde @thm:dsc-beck-fiala teoreminin yüzen boyaması; her nokta tam olarak $t = 5$ kümededir (tohum 1). Her eğri, hareket numarası $k$'ye göre bir $x_j$ koordinatıdır. Her hareket koordinatları, bir nokta daha $+1$'e ya da $-1$'e ulaşana kadar doğrusal olarak değiştirir. 11 hareketten sonra her nokta sabittir ve diskrepans 6'dır; bu, $2t - 1 = 9$'un altındadır.
:::

## Program olarak yüzen boyama

::: algorithm alg:dsc-beck-fiala (Yüzen boyama)
1. $\mathbb{R}^n$'de $x = 0$ ve $t$ en büyük derece olsun
2. yüzen bir nokta olduğu sürece: $F$ yüzen noktalar olsun ve $F$ üzerinde, $t$'den çok yüzen noktası olan her $S$ kümesi için $\sum_{j \in S \cap F} z_j = 0$ olan bir $z \ne 0$ bulun
3. $x$'i $[-1, 1]^n$'de tutan en büyük $\tau > 0$ ile $x \leftarrow x + \tau z$ yapın ve $x_j = \pm 1$ olan noktaları sabit olarak işaretleyin
4. $x$'i döndürün
:::

`examples/D4/discrepancy` içindeki `BeckFiala` fonksiyonu $z$'yi kısmi pivotlamalı Gauss yok etmesiyle bulur. $\lvert x_j \rvert$'nin 1'e uzaklığı en çok $10^{-9}$ olduğunda nokta sabit sayılır ve değeri kesin olarak $\pm 1$ yapılır.

```go file=examples/D4/discrepancy/discrepancy.go region=beckfiala
var rows [][]float64
for _, set := range s.Sets {
    row := make([]float64, len(fl))
    k := 0
    for _, j := range set {
        if !fixed[j] {
            row[pos[j]] = 1
            k++
        }
    }
    if k > t {
        rows = append(rows, row)
    }
}
y := kernel(rows, len(fl))
step, hit := math.Inf(1), -1
for k, j := range fl {
    if y[k] > 1e-12 && (1-x[j])/y[k] < step {
        step, hit = (1-x[j])/y[k], j
    } else if y[k] < -1e-12 && (-1-x[j])/y[k] < step {
        step, hit = (-1-x[j])/y[k], j
    }
}
for k, j := range fl {
    x[j] += step * y[k]
}
```

Test, 30 nokta üzerinde 30 kümeden oluşan, her ikilinin $0.1$ olasılıkla bir geliş olduğu 100 rastgele sistem çeker. Her sistem için sonucun, diskrepansı en çok $2t - 1$ olan bir boyama olduğunu kontrol eder.

## Seyrek ve yoğun sistemler

Teorem en çok seyrek sistemlerde işe yarar: $t = 3$ için sınır her $n$ için 5'tir. Yoğun bir sistem için zayıftır. $p = 1/2$ ile, $n$ nokta üzerinde $n$ kümeden oluşan rastgele bir sistemde $t$ derecesi yaklaşık $n/2$'dir ve $2t - 1$ sınırı yaklaşık $n$'dir; bu, rastgele bir boyamadan kötüdür.

::: remark rem:dsc-beck-fiala-conjecture (Beck ve Fiala sanısı)
Beck ve Fiala, en büyük derecesi $t$ olan her sistem için, mutlak bir $C$ sabitiyle $\operatorname{disc}(\mathcal{S}) \le C \sqrt{t}$ olduğu sanısını ortaya koydu. Bu henüz çözülmemiştir. Banaszczyk, $n$ nokta üzerindeki sistemler için $\sqrt{t \log n}$ mertebesinde bir sınır ispatladı [@banaszczyk1998]. Yalnızca $t$ cinsinden bilinen en iyi sınır hâlâ $t$ mertebesindedir.
:::

::: check chk:dsc-beck-fiala
1. İspatta $t = 1$ olduğunda neden $a < p$'dir? Teorem $t = 1$ için ne söyler ve bu neden ispat olmadan da açıktır?
2. En çok $t$ noktası olan bir küme hiçbir zaman aktif değildir. İspat onun toplamı için hangi sınırı verir ve büyüklüğünden hangi daha iyi sınır çıkar?
3. $t = 4$ olan bir sistemde, tam olarak 3 noktalı bir $S$ kümesi için ispat $\lvert \chi(S) \rvert$'nin hangi değerlerini verebilir?
:::
