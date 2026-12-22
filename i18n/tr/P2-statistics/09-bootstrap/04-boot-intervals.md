---
title: Bootstrap aralıkları
source: content/P2-statistics/09-bootstrap/04-boot-intervals.md
source_hash: "e321bc11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, merkezî limit teoreminden bir ortalama için bir [[confidence-interval|güven aralığı]] kurdu (@def:confidence-interval). Bölüm 5 ise normal örneklemler için, [[t-interval|t aralığı]] gibi (@thm:cint-t-interval), bir [[statistical-pivot|pivot]] kullanarak kesin aralıklar kurar. Bootstrap, herhangi bir istatistik için aralıkları, onun kopyalarının kantillerinden verir. Birkaç tarif vardır ve bootstrap dağılımı çarpık olduğunda birbirinden ayrılırlar. Bu kısım bunlardan dördünü verir ve kapsamalarını karşılaştırır.

Bu kısım boyunca $\hat\theta_1^*, \dots, \hat\theta_B^*$ kopyalardır, $1 - \alpha$ düzeydir ve $q_p^*$, kopyaların $p$ mertebeli [[sample-quantile|örneklem kantilidir]] (@def:desc-sample-quantile): artan sırada $\lceil pB \rceil$ numaralı kopya.

## Dört aralık

Normal aralık yalnızca standart hatayı kullanır: $\hat\theta \pm z_{\alpha/2} \, \widehat{\operatorname{se}}_{\mathrm{boot}}$, burada $z_{0.025} = 1.96$. $\hat\theta$'nın normale yakın olduğunu varsayar ve bootstrap dağılımının biçimini göz ardı eder.

::: definition def:boot-percentile (Yüzdelik aralığı)
$1 - \alpha$ düzeyinde **bootstrap yüzdelik aralığı** (bootstrap percentile interval) $\big[ q_{\alpha/2}^*, \; q_{1 - \alpha/2}^* \big]$ aralığıdır.
:::

::: lean def:boot-percentile
:::

Yüzdelik aralığı cevabı histogramdan okur. Temel aralık ise hatadan yola çıkar. Bootstrap, $\hat\theta - \theta$ farkının dağılımına $\hat\theta^* - \hat\theta$ farkının dağılımıyla yaklaşır; bu dağılımın kantilleri $q_p^* - \hat\theta$'dır. O zaman şu geçerlidir:
$$ P\big( q_{\alpha/2}^* - \hat\theta \le \hat\theta - \theta \le q_{1-\alpha/2}^* - \hat\theta \big) \approx 1 - \alpha , $$
Bunu $\theta$ için çözmek temel aralığı verir: $\big[ 2\hat\theta - q_{1-\alpha/2}^*, \; 2\hat\theta - q_{\alpha/2}^* \big]$. Bu, yüzdelik aralığının $\hat\theta$ etrafında yansıtılmış hâlidir. Bootstrap dağılımının sağ kuyruğu uzunsa temel aralığın sol kolu uzun olur.

Dördüncü tarif, Student'in normal ortalama için yaptığı gibi, studentlaştırılmış bir hatayı bootstrap ile inceler. Her örneklemden hesaplanabilen bir $\widehat{\operatorname{se}}$ standart hatası gerekir; ortalama için $\frac{s}{\sqrt n}$ gibi.

::: definition def:boot-bootstrap-t (Bootstrap-t aralığı)
$\widehat{\operatorname{se}}$ veriden hesaplanan bir standart hata olsun, $\widehat{\operatorname{se}}_b^*$ da aynı formülün $b$ numaralı yeniden örneklemde aldığı değer olsun. $t_p^*$ şu değerlerin $p$ mertebeli örneklem kantili olsun:
$$ Z_b^* = \frac{\hat\theta_b^* - \hat\theta}{\widehat{\operatorname{se}}_b^*} , \qquad b = 1, \dots, B . $$
$1 - \alpha$ düzeyinde **bootstrap-t aralığı** (bootstrap-t interval) $\big[ \hat\theta - t_{1-\alpha/2}^* \, \widehat{\operatorname{se}}, \; \hat\theta - t_{\alpha/2}^* \, \widehat{\operatorname{se}} \big]$ aralığıdır.
:::

::: lean def:boot-bootstrap-t
:::

Ortalama için $Z^*$, [[studentized-mean|studentlaştırılmış ortalamanın]] bootstrap kopyasıdır (@cor:sdist-studentized-mean). Bootstrap-t aralığı, Student t dağılımının kantillerinin yerine veriden hesaplanan kantilleri koyar.

::: algorithm alg:boot-percentile (Yüzdelik aralığı)
Girdi: $x$ verisi, bir $s$ istatistiği, yeniden örneklem sayısı $B$, $1 - \alpha$ düzeyi ve tohumlu bir üreteç. Çıktı: yüzdelik aralığı.

1. $b = 1, \dots, B$ için $x$'ten bir $x^{*b}$ yeniden örneklemi çekin ve $\hat\theta_b^* = s(x^{*b})$ alın.
2. Artan sırada $\lceil \frac{\alpha}{2} B \rceil$ ve $\lceil (1 - \frac\alpha2) B \rceil$ numaralı kopyaları döndürün.
:::

```go file=examples/P2/bootstrap/bootstrap.go region=percentile
t := Replicates(rng, x, stat, B)
return Quantile(t, alpha/2), Quantile(t, 1-alpha/2)
```

::: algorithm alg:boot-t (Bootstrap-t aralığı)
Girdi: $x$ verisi, bir $s$ istatistiği, bir $\widehat{\operatorname{se}}$ standart hata formülü, $B$ sayısı, $1 - \alpha$ düzeyi ve tohumlu bir üreteç. Çıktı: bootstrap-t aralığı.

1. $\hat\theta = s(x)$ ve $\widehat{\operatorname{se}}(x)$ değerlerini hesaplayın.
2. $b = 1, \dots, B$ için bir $x^{*b}$ yeniden örneklemi çekin. $\widehat{\operatorname{se}}(x^{*b}) > 0$ ise $Z_b^* = \frac{s(x^{*b}) - \hat\theta}{\widehat{\operatorname{se}}(x^{*b})}$ değerini kaydedin.
3. Kaydedilen $Z_b^*$ değerlerinin kantilleriyle $\hat\theta - t_{1-\alpha/2}^* \widehat{\operatorname{se}}(x)$ ve $\hat\theta - t_{\alpha/2}^* \widehat{\operatorname{se}}(x)$ değerlerini döndürün.
:::

```go file=examples/P2/bootstrap/bootstrap.go region=bootstrap-t
theta, s := stat(x), se(x)
z := make([]float64, 0, B)
for range B {
    xs := Resample(rng, x)
    if sb := se(xs); sb > 0 {
        z = append(z, (stat(xs)-theta)/sb)
    }
}
return theta - Quantile(z, 1-alpha/2)*s, theta - Quantile(z, alpha/2)*s
```

Bütün değerleri eşit olan bir yeniden örneklemin $\widehat{\operatorname{se}}^* = 0$ olur. On ayrı değer için bunun olasılığı $10 \cdot 10^{-10}$'dur ve kod onu atlar.

::: example ex:boot-sleep-intervals (Uyku verisi için beş aralık)
Uyku verisinin ortalaması için $B = 2000$ yeniden örneklem (tohum 2026) $\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.371$, $q_{0.025}^* = 0.96$ ve $q_{0.975}^* = 2.42$ verir. $\%95$ aralıkları şunlardır:

| aralık | alt | üst |
| --- | --- | --- |
| normal, $1.58 \pm 1.96 \cdot 0.371$ | 0.85 | 2.31 |
| yüzdelik | 0.96 | 2.42 |
| temel, $3.16 - 2.42$ ve $3.16 - 0.96$ | 0.74 | 2.20 |
| bootstrap-t | 0.93 | 3.05 |
| Student, $1.58 \pm 2.262 \cdot 0.389$ | 0.70 | 2.46 |

Bootstrap-t kantilleri $t_{0.025}^* = -3.78$ ve $t_{0.975}^* = 1.67$'dir ve Student'in $\pm 2.262$ değerinden uzaktır. 4.6 değerini kaçıran yeniden örneklemlerin ortalaması küçük ve $s^*$ değeri küçüktür, bu yüzden $Z^*$ değerleri büyük ve negatiftir. Bu da aralığı sağa doğru uzatır. @fig:boot-intervals beş aralığı kopyaların histogramı üzerinde gösteriyor.
:::

::: figure fig:boot-intervals {fig=p2-boot-intervals width=0.68}
Uyku verisinin 2000 bootstrap ortalamasının histogramı ve ortalama için beş $\%95$ aralığı: normal, yüzdelik, temel ve bootstrap-t aralıkları ile gri renkte Student t aralığı. Kesikli çizgi $\bar x = 1.58$ değeridir.
:::

## Parametre değişimi

Bir ölçek parametresini ya da logaritmasını, bir korelasyonu ya da onun Fisher dönüşümünü bildirebiliriz. Bir aralık yöntemi bu seçime bağlı olmamalıdır. Yüzdelik aralığı bu özelliğe sahiptir.

::: proposition prop:boot-percentile-invariance (Yüzdelik aralıkları monoton dönüşümlere uyar)
$m$ kesin artan bir fonksiyon olsun ve $\varphi = m(\theta)$ değeri $m(\hat\theta)$ ile kestirilsin. $\varphi$ için yüzdelik aralığı aynı yeniden örneklemlerin $m(\hat\theta_1^*), \dots, m(\hat\theta_B^*)$ kopyalarını kullanıyorsa, aralık $\big[ m(q_{\alpha/2}^*), \; m(q_{1-\alpha/2}^*) \big]$ olur.
:::

::: proof
$m$ kesin artan olduğundan $\hat\theta_a^* < \hat\theta_b^*$ eşitsizliği ancak ve ancak $m(\hat\theta_a^*) < m(\hat\theta_b^*)$ ise sağlanır. Bu yüzden $m(\hat\theta_b^*)$ değerlerini sıralamak onları $\hat\theta_b^*$ sırasına koyar ve yeni sıradaki $k$ numaralı değer, eski sıradaki $k$ numaralı değerin $m$ altındaki görüntüsüdür. $k = \lceil \frac\alpha2 B \rceil$ ve $k = \lceil (1 - \frac\alpha2) B \rceil$ alın.
:::

::: lean prop:boot-percentile-invariance
:::

Normal ve temel aralıklar bu özelliğe sahip değildir, çünkü $m$ afin değilse $m(2\hat\theta - q) \ne 2m(\hat\theta) - m(q)$ olur. Bootstrap-t aralığında da bu özellik yoktur [@efron2016, Kısım 11.2]. Bu özellik, yüzdelik aralığının ne zaman işlediğini açıklar. Artan bir $m$ fonksiyonunun hem $m(\hat\theta) - m(\theta)$ farkını hem de onun bootstrap kopyası $m(\hat\theta^*) - m(\hat\theta)$ farkını ortalaması 0 olan, aynı varyanslı normal değişkenler yaptığını varsayın. O zaman $m(\theta)$ için yüzdelik aralığı doğrudur ve onun $\theta$ üzerindeki görüntüsü de doğrudur. $m$'yi bilmemiz gerekmez.

## Kapsama

Bir bootstrap aralığının [[coverage-probability|kapsama olasılığı]] (@def:cint-coverage) düzeyine yalnızca yaklaşık olarak eşittir. Bir simülasyon yaklaşımın ne kadar iyi olduğunu gösterir. @fig:boot-coverage, ortalaması 1 olan üstel dağılımdan, yani çarpık bir dağılımdan örneklemler çeker ve her $\%95$ aralığının 1'i kaç kez içerdiğini sayar.

::: figure fig:boot-coverage {fig=p2-boot-coverage width=0.68}
Üstel dağılımın ortalaması için üç $\%95$ bootstrap aralığının kapsaması, örneklem büyüklüğü $n$'ye göre; her $n$ için 1000 örneklem ve her örneklem için $B = 1000$ yeniden örneklem kullanılmıştır. Her noktanın Monte Carlo standart hatası yaklaşık 0.007'dir.
:::

$n = 5$ için yüzdelik aralığı örneklemlerin $\%78$'inde, temel aralık $\%76$'sında kapsar. Bootstrap-t aralığı $\%93$'ünde kapsar ve her $n$ için $\%95$'e yakın kalır. Üçü de $n$ büyüdükçe iyileşir. Efron ve Hastie, yüzdelik aralığının “yanlılığı düzeltilmiş ve hızlandırılmış” bir iyileştirmesini, BCa aralığını anlatır. Bu aralık, yüzdelik düzeylerini veriden kestirilen iki sabitle kaydırır ve genişletir. Kapsama hatası $\frac{1}{\sqrt n}$ yerine $\frac1n$ mertebesindedir [@efron2016, Kısım 11.4].

::: pitfall pit:boot-small-n (Küçük örneklemler için bootstrap aralıkları)
Beş ya da on gözlemden elde edilen bir bootstrap aralığı, nominal düzeyinden çok daha seyrek kapsayabilir. Bootstrap dağılımı veriyi tarif eder ve çarpık bir dağılımın küçük bir örneklemi uzun kuyruğunu nadiren içerir. Yöntemi, $B$ değerini ve örneklem büyüklüğünü bildirin ve on noktadan elde edilen bir yüzdelik aralığını $\%95$'lik bir ifade olarak okumayın.
:::

::: check chk:boot-intervals
1. $B = 1000$ ve $\alpha = 0.1$ için artan sırada hangi kopyalar yüzdelik aralığını verir?
2. Bir standart sapmanın yüzdelik aralığı $[2, 5]$'tir. Aynı yeniden örneklemlerden varyansın yüzdelik aralığı nedir?
3. $\hat\theta = 10$, $q_{0.025}^* = 8$ ve $q_{0.975}^* = 15$ için temel aralığı bulun.
:::
