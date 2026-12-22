---
title: Alıştırmalar
source: content/P2-statistics/09-bootstrap/exercises.md
source_hash: "395b4654"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:boot-small-laws {level=1}
1. @ex:boot-three-points içindeki 1, 2, 6 verisi için, bir yeniden örneklemin en büyük değeri $X_{(3)}^*$ ile en küçük değeri $X_{(1)}^*$ için bootstrap dağılımını bulun.
2. 3, 7 verisi için, bir yeniden örneklemin yerine koyma varyansı $\hat\sigma^{2*}$ için bootstrap dağılımını ve $\hat\sigma^2$'nin yanlılığının bootstrap kestirimini bulun.
:::

::: exercise exr:boot-plug-in-data {level=1}
Mai, sekiz sabah otobüs için beklediği dakikaları kaydediyor: 3, 5, 5, 6, 8, 9, 12, 16.

1. Ortalamanın, varyansın ve ortancanın yerine koyma kestirimlerini ve $s^2$ örneklem varyansını bulun.
2. $P(X > 10)$ için yerine koyma kestirimini bulun.
3. Üçüncü merkezî moment $E(X - \mu)^3$ için ve çarpıklık için, yani üçüncü merkezî momentin $\sigma^3$'e bölümü için, yerine koyma kestirimini bulun.
:::

::: exercise exr:boot-percentile-given {level=1}
Uyku verisinin yirmi bootstrap ortalaması çekildi ve sıralandı. İlk on değer 0.97, 0.98, 1.09, 1.17, 1.20, 1.34, 1.37, 1.44, 1.50 ve 1.73'tür. Son on değer 1.75, 1.77, 1.89, 1.90, 1.90, 1.98, 2.03, 2.05, 2.22, 2.69'dur. Veri ortalaması 1.58'dir.

1. @alg:boot-percentile içindeki kantil kuralını kullanarak $\%90$ yüzdelik aralığını ve $\%90$ temel aralığı bulun.
2. Yirmi değerin standart sapması 0.455'tir. $z_{0.05} = 1.645$ ile $\%90$ normal aralığı bulun.
3. $\%80$ yüzdelik aralığını bulun. $\%95$ aralık için $B = 20$ neden çok küçüktür?
:::

::: exercise exr:boot-count-resamples {level=2}
1. $n$ noktanın sıralı yeniden örneklemi kaç tanedir? $n = 5$ için bunu, @thm:boot-distinct-resamples içindeki ayrı yeniden örneklemlerin $\binom{2n-1}{n}$ sayısıyla karşılaştırın.
2. @eq:boot-multinomial ifadesini kullanarak, $n$ farklı değerin ayrı yeniden örneklemleri arasında, bütün sayımları 1 olan verinin kendisinin en büyük olasılığa sahip olduğunu gösterin.
:::

::: exercise exr:boot-median-three {level=2}
1, 2, 6 verisini ve $\hat\theta = x_{(2)} = 2$ ortancasını yeniden alın.

1. Bir yeniden örneklemin ortancasının $\frac{7}{27}$ olasılıkla 1, $\frac{7}{27}$ olasılıkla 6 ve $\frac{13}{27}$ olasılıkla 2 olduğunu gösterin.
2. İdeal bootstrap standart hatasını ve ortancanın yanlılığının bootstrap kestirimini bulun.
:::

::: exercise exr:boot-jackknife-linear {level=2}
$g$ bir fonksiyon ve $\hat\theta = \frac1n \sum_{i=1}^n g(x_i)$ olsun.

1. $\hat\theta$ için jackknife yanlılık kestiriminin 0 olduğunu gösterin.
2. $v_J = \frac{S_g^2}{n}$ olduğunu gösterin. Burada $S_g^2$, $g(x_1), \dots, g(x_n)$ değerlerinin örneklem varyansıdır.
3. Madde 2'yi kullanarak, @exr:boot-plug-in-data verisi için $P(X > 10)$'un yerine koyma kestiriminin jackknife standart hatasını bulun.
:::

::: exercise exr:boot-jackknife-variance {level=2}
$\hat\theta = \hat\sigma_n^2$ olsun; bu, @prop:boot-plug-in-variance içindeki yerine koyma varyansıdır.

1. $\sum_{j \ne i} (x_j - \bar x_{(i)})^2 = n\hat\sigma_n^2 - \frac{n}{n-1}(x_i - \bar x)^2$ olduğunu gösterin. Burada $\bar x_{(i)}$, $x_i$ olmadan alınan ortalamadır. Buradan $\hat\theta_{(i)} = \frac{n}{n-1}\hat\sigma_n^2 - \frac{n}{(n-1)^2}(x_i - \bar x)^2$ sonucunu çıkarın.
2. $\hat\theta_{(\cdot)} = \frac{n(n-2)}{(n-1)^2} \hat\sigma_n^2$ olduğunu ve yanlılığı düzeltilmiş $\hat\theta_J$ kestiriminin tam olarak $S_n^2$ olduğunu çıkarın.
3. Sonucu @chk:boot-jackknife içindeki 1, 2, 6 verisinde kontrol edin.
:::

::: exercise exr:boot-percentile-monotone {level=2}
1. Uyku verisinin ortalaması için $\%95$ yüzdelik aralığı, @ex:boot-sleep-intervals içindeki gibi $[0.96, 2.42]$'dir. @prop:boot-percentile-invariance sonucunu kullanarak aynı yeniden örneklemlerden $e^{\mu}$ için yüzdelik aralığı yazın.
2. $\hat\theta = 0$, $q_{0.025}^* = -1$ ve $q_{0.975}^* = 3$ olsun. $\theta$ için temel aralığı ve $e^{\hat\theta_b^*}$ kopyalarından $e^\theta$ için temel aralığı bulun. İkincisi, birincinin $u \mapsto e^u$ altındaki görüntüsü müdür?
:::

::: exercise exr:boot-bias-correction {level=2}
1. $\hat\sigma_n^2$'nin yanlılığının ideal bootstrap kestiriminin $-\frac{\hat\sigma_n^2}{n}$ olduğunu gösterin. $P^*$ altında yeniden örneklemin varyansı $\hat\sigma_n^2$ olan b.a.d. bir örneklem olduğu bilgisini kullanın.
2. Yanlılığı düzeltilmiş $2\hat\theta - E^*\hat\theta^*$ kestiriminin $\hat\sigma_n^2 \big(1 + \frac1n\big)$ olduğunu ve $S_n^2$ olmadığını gösterin.
3. Düzeltilmiş kestirimin $\sigma^2$ için bir kestirici olarak yanlılığını bulun ve @exr:boot-jackknife-variance ile karşılaştırın.
:::

::: exercise exr:boot-compute {level=2 compute=true}
$\%95$ aralıklarının kapsamasını simülasyonla kestirmek için `examples/P2/bootstrap` paketini kullanın. $R = 1000$ örneklemin her biri için $B = 999$ ile `Percentile` ve `BootstrapT` fonksiyonlarını çağırın ve temel aralığı yüzdelik aralıktan ve kestirimden oluşturun. Örneklemleri `math/rand/v2` içindeki `rng.ExpFloat64` ya da `rng.Float64` ile çekin.

1. Ortalaması 1 olan üstel örneklemlerin ortalaması için ve $n = 10$ iken yüzdelik, temel ve bootstrap-t aralıklarının kapsamasını kestirin. Sonuçları @fig:boot-coverage ile karşılaştırın.
2. $n = 11$ olan üstel örneklemlerin ortancası için gerçek ortanca $\ln 2$'dir. `Median` istatistiğini kullanarak yüzdelik ve temel aralıkların kapsamasını kestirin.
:::

::: exercise exr:boot-max-general {level=3}
$X_1, \dots, X_n$, dağılım fonksiyonu sürekli olan bir dağılımdan b.a.d. olsun; böylece veri 1 olasılıkla farklı değerlerden oluşur.

1. Böyle her dağılım için, @thm:boot-max-fails içindeki gibi $P^*(X_{(n)}^* = X_{(n)}) \to 1 - e^{-1}$ olduğunu gösterin.
2. Bir yeniden örneklemin ikinci en büyük değerinin $1 - (1 - \frac1n)^n - (1 - \frac1n)^{n-1}$ olasılıkla $X_{(n)}$'ye eşit olduğunu gösterin ve limitini bulun.
:::

::: exercise exr:boot-jackknife-square {level=3}
$\hat\theta = \bar x^2$ olsun; bu, $\mu^2$ için bir kestirimdir.

1. $E\, \bar X_n^2 = \mu^2 + \frac{\sigma^2}{n}$ olduğunu gösterin ve @thm:boot-jackknife-bias sonucundan $\hat\theta_J$'nin yansız olduğunu çıkarın.
2. $\hat\theta_{(i)} = \big(\bar x + \frac{\bar x - x_i}{n-1}\big)^2$ yazın ve $\hat\theta_{(\cdot)} = \bar x^2 + \frac{S_n^2}{n(n-1)}$ olduğunu gösterin.
3. $\hat\theta_J = \bar x^2 - \frac{S_n^2}{n}$ olduğunu çıkarın ve beklenen değerini doğrudan kontrol edin.
:::

::: exercise exr:boot-basic-coverage {level=3}
@thm:boot-mean-consistent koşullarını varsayın ve $q_p^*$, $B = \infty$ iken $\bar X_n^*$'nin bootstrap dağılımının tam kantilleri olsun.

1. Temel aralığın ancak ve ancak $q_{\alpha/2}^* - \bar X_n \le \bar X_n - \mu \le q_{1-\alpha/2}^* - \bar X_n$ ise $\mu$'yü içerdiğini gösterin.
2. Teoremi ve merkezî limit teoremini kullanarak, $0 < p < 1$ için hemen hemen kesin olarak $\sqrt n (q_p^* - \bar X_n) \to \sigma z_{1-p}$ olduğunu gösterin.
3. Temel aralığın kapsamasının $1 - \alpha$'ya yakınsadığını çıkarın. Aynı ispat yüzdelik aralık için de işler mi?
:::

::: exercise exr:boot-mc-se {level=3}
Veri verildiğinde, $\hat\theta_1^*, \dots, \hat\theta_B^*$ kopyaları varyansı $\sigma^2$ ve dördüncü merkezî momenti $\mu_4$ olan b.a.d. değişkenlerdir.

1. Kopyaların $V_B$ örneklem varyansının, $B \to \infty$ iken dağılımda $\sqrt B (V_B - \sigma^2) \to \mathcal{N}(0, \mu_4 - \sigma^4)$ sağladığını gösterin. Örneklem varyansının dağılımın ortalaması etrafındaki açılımını kullanın.
2. @eq:boot-se-mc ifadesini türetmek için $h(v) = \sqrt v$ ile [[delta-method|delta yöntemini]] uygulayın ve normal bir dağılım için $\frac{\sigma}{\sqrt{2B}}$ verdiğini gösterin.
3. Uyku ortancasının bootstrap dağılımında $\sigma = 0.229$ ve basıklık $\frac{\mu_4}{\sigma^4} = 20.9$'dur. $B = 200$ için Monte Carlo standart sapmasını hesaplayın ve normal değerle karşılaştırın.
:::

::: exercise exr:boot-efron-median {level=4 source=efron1979}
Efron'un bootstrap için ilk örneği ortancaydı [@efron1979, Kısım 3]. $n = 2m - 1$ tek sayı olsun, $x_{(1)} < \dots < x_{(n)}$ verisi farklı değerlerden oluşsun ve $X_{(m)}^*$ bir yeniden örneklemin ortancası olsun.

1. $l = 1, \dots, n$ için $P^*(X_{(m)}^* > x_{(l)}) = P\big( \operatorname{Bin}(n, \frac ln) \le m - 1 \big)$ olduğunu gösterin.
2. Yeniden örnekleme yapmadan, $P^*(X_{(m)}^* = x_{(l)})$ için ve ortancanın ideal bootstrap standart hatası için bir formül çıkarın.
3. Efron'un $n = 13$ durumu için $P^*(X_{(7)}^* = x_{(7)})$ değerini hesaplayın.
:::

::: exercise exr:boot-bickel-freedman {level=4 source=bickel1981}
Bickel ve Freedman, bootstrap'in studentlaştırılmış ortalama dahil birçok istatistik için asimptotik olarak geçerli olduğunu ispatladılar ve karşı örnekler verdiler [@bickel1981]. İspatı kısa tutmak için $E X_1^4 < \infty$ ve $\sigma^2 > 0$ varsayın.

1. $S_n^{*2}$, bir yeniden örneklemin örneklem varyansı olsun. Hemen hemen her veri dizisi için $P^*$-olasılıkta $S_n^{*2} - \hat\sigma_n^2 \to 0$ olduğunu gösterin. Veri verildiğinde Chebyshev eşitsizliğini kullanın.
2. Madde 1'i @thm:boot-mean-consistent ile ve $P^*$ altında uygulanan Slutsky lemması ile birleştirerek, $\frac{\sqrt n (\bar X_n^* - \bar X_n)}{S_n^*}$ değişkeninin bootstrap dağılımının $x$'e göre düzgün olarak $\mathcal{N}(0, 1)$'e yakınsadığını gösterin.
3. Ortalama için bootstrap-t aralığının asimptotik kapsamasının $1 - \alpha$ olduğunu çıkarın.
:::

::: exercise exr:boot-quenouille {level=4 source=quenouille1956}
Quenouille'in yanlılık düzeltmesi, örneklemden ve daha küçük örneklemlerden gelen kestirimleri birleştirir [@quenouille1956]. @thm:boot-jackknife-bias, $\frac ak$ terimini ortadan kaldırır. Şimdi her $k$ örneklem büyüklüğü için $E\, \hat\theta = \theta + \frac ak + \frac{b}{k^2} + \frac{c}{k^3}$ olduğunu varsayın.

1. $\hat\theta_{(\cdot\cdot)}$, istatistiğin değerlerden ikisi çıkarılmış $\binom n2$ örneklem üzerindeki ortalaması olsun. $w_0 \hat\theta + w_1 \hat\theta_{(\cdot)} + w_2 \hat\theta_{(\cdot\cdot)}$ ifadesinde $a$ ve $b$ içeren terimler kalmayacak şekilde $w_0, w_1, w_2$ ağırlıklarını bulun.
2. Ağırlıkların $\frac{n^2}{2}$, $-(n-1)^2$ ve $\frac{(n-2)^2}{2}$ olduğunu gösterin ve geriye kalan yanlılığı bulun.
:::

## Konuşalım

- Bir bootstrap cevabı rastgele bir tohuma bağlıdır. Bir okurun bootstrap standart hatasına güvenebilmesi için bir raporda neler belirtilmesi gerektiğini tartışın.
- Veriyi yeniden örneklemek, örneklemi evrenmiş gibi ele alır. 1000 kişilik bir örneklemin evreninin kötü bir resmi olduğu bir durumu ve bootstrap'in o zaman bize ne söylediğini tartışın.
- Jackknife ve bootstrap pürüzsüz istatistiklerde uyuşur, ortancada uyuşmaz. Farklı cevaplar veren iki yöntem arasında, cevapları görmeden önce nasıl seçim yapacağınızı bir grupta tartışın.
