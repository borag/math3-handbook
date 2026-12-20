---
title: Çözümler
source: content/P2-statistics/09-bootstrap/solutions.md
source_hash: "6f4d3220"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:boot-plug-in
1. On değerden üçü, yani 2.4, 1.8 ve 4.6, 1.5'i aşıyor. Bu yüzden yerine koyma kestirimi $0.3$'tür.
2. $\bar x = 3$ olduğundan $\hat\sigma^2 = \frac{4 + 1 + 9}{3} = \frac{14}{3}$ ve $s^2 = \frac{14}{2} = 7$.
3. $E X^2$ için yerine koyma kestirimi $\frac1n \sum_i x_i^2$'dir. Bunun ortalaması $E X^2$'dir, yani yansızdır. $(E X)^2$ için yerine koyma kestirimi $\bar x^2$'dir ve $E \bar X_n^2 = \mu^2 + \frac{\sigma^2}{n}$ olduğundan yukarı doğru yanlıdır.
:::

::: answer chk:boot-idea
1. $\binom{7}{4} = 35$ ayrı yeniden örneklem vardır. Veriye eşit olan yeniden örneklemin olasılığı $\frac{4!}{4^4} = 0.09375$'tir.
2. @eq:boot-multinomial gereğince $\frac{10!}{2!\,2!} \cdot 10^{-10} = 907\,200 \cdot 10^{-10} \approx 9.07 \cdot 10^{-5}$.
3. Standart sapma en çok $\frac{1}{2\sqrt B}$'dir, dolayısıyla $B \ge 10\,000$.
:::

::: answer chk:boot-standard-error
1. Kopyaların ortalaması 4'tür ve sapmaların kareleri toplamı 10'dur, yani $\widehat{\operatorname{se}}_{\mathrm{boot}} = \sqrt{10/4} = 1.581$. Yanlılık kestirimi $4 - 3.5 = 0.5$'tir.
2. Korelasyon, iki koordinatın birlikte nasıl değiştiğine bağlıdır. Sütunları ayrı ayrı yeniden örneklemek 0 civarında kopyalar verir.
3. @eq:boot-se-mc gereğince $\frac{0.2}{\sqrt{2B}} \le 0.005$ eşitsizliği $\sqrt{2B} \ge 40$ verir, yani $B \ge 800$.
:::

::: answer chk:boot-intervals
1. Kopya numaraları $\lceil 0.05 \cdot 1000 \rceil = 50$ ve $\lceil 0.95 \cdot 1000 \rceil = 950$'dir.
2. Kare alma $[0, \infty)$ üzerinde artandır. Bu yüzden @prop:boot-percentile-invariance gereğince aralık $[4, 25]$'tir.
3. $[2 \cdot 10 - 15, \; 2 \cdot 10 - 8] = [5, 12]$.
:::

::: answer chk:boot-consistency
1. $1 - 0.95^{20} = 0.6415$.
2. Veri verildiğinde yeniden örneklem, ortalaması $\mu$ değil $\bar X_n$ olan $F_n$'den çekilir.
3. Hayır. Birinci madde için verinin farklı değerlerden oluşması yeter. Düzgün dağılım yalnızca $n(\theta - X_{(n)})$'nin gerçek dağılımında devreye girer.
:::

::: answer chk:boot-parametric
1. $\bar x$'i hesaplayın, ortalaması $\bar x$ olan Poisson dağılımından $n$ büyüklüğünde $B$ örneklem çekin ve her biri için $(\bar x^*)^2$'yi hesaplayın.
2. Yeniden örneklem b.a.d. $\mathcal{N}(\bar x, \hat\sigma^2)$'dir, bu yüzden $\bar X^* \sim \mathcal{N}(\bar x, \frac{\hat\sigma^2}{n})$.
3. Ortalaması $\mu$ olan üstel bir değişken, ortalaması 1 olan üstel bir değişkenin $\mu$ katıdır. $S$ ve $\bar X$ ikisi de $\mu$ ile çarpılır, bu yüzden oran $\mu$'ye bağlı değildir.
:::

::: answer chk:boot-jackknife
1. Birini dışarıda bırakan ortalamalar 4, 3.5 ve 1.5'tir ve bunların ortalaması 3'tür. O zaman $v_J = \frac23 (1 + 0.25 + 2.25) = \frac73$ olur. Bu, @prop:boot-jackknife-mean önermesinin söylediği gibi $\frac{s^2}{3} = \frac73$'e eşittir.
2. Birini dışarıda bırakan yerine koyma varyansları 4, 6.25 ve 0.25'tir ve ortalamaları 3.5'tir. Böylece $\hat b_J = 2\big(3.5 - \frac{14}{3}\big) = -\frac73$ ve $\hat\theta_J = \frac{14}{3} + \frac73 = 7 = s^2$.
3. İki: $X_{(m)}$'e eşit ya da ondan küçük bir değeri çıkarmak $X_{(m+1)}$'i, daha büyük bir değeri çıkarmak $X_{(m)}$'i verir.
:::

::: answer chk:boot-tests
1. $\hat p$, $k = 1, \dots, 100$ için $\frac{k}{100}$ değerlerini alır. @prop:boot-test-level gereğince düzey $\frac{\lfloor 0.05 \cdot 100 \rfloor}{100} = 0.05$'tir.
2. Yeniden örnekleme dağılımının ortalaması 2 olsun diye her $x_i$'yi $x_i - \bar x + 2$ ile değiştirin ve kaydırılmış değerleri yeniden örnekleyin.
3. Kaydırma yapılmazsa $T^*$ kopyaları gözlenen $t$ civarında toplanır, bu yüzden yaklaşık yarısı onu aşar.
:::

## Alıştırmalar

::: solution exr:boot-small-laws
1. Üç çekiliş de 1 ya da 2 ise $X_{(3)}^* \le 2$ olur ve olasılığı $\frac{8}{27}$'dir. Böylece en büyük değer 1, 2 ve 6 olur ve olasılıkları sırasıyla $\frac{1}{27}$, $\frac{7}{27}$ ve $\frac{19}{27}$'dir. Simetri gereğince en küçük değer 6, 2 ve 1 olur ve olasılıkları sırasıyla $\frac{1}{27}$, $\frac{7}{27}$ ve $\frac{19}{27}$'dir.
2. $(3, 3)$, $(3, 7)$, $(7, 3)$ ve $(7, 7)$ yeniden örneklemlerinin yerine koyma varyansları 0, 4, 4 ve 0'dır. Bu yüzden $\hat\sigma^{2*}$, her biri $\frac12$ olasılıkla 0 ya da 4 olur. O zaman $E^* \hat\sigma^{2*} = 2$ ve $\hat\sigma^2 = 4$'tür. Böylece bootstrap yanlılık kestirimi $-2 = -\frac{\hat\sigma^2}{n}$ olur. @exr:boot-bias-correction bunu genel olarak gösterir.
:::

::: solution exr:boot-plug-in-data
1. Ortalama 8'dir. Sapmalar $-5, -3, -3, -2, 0, 1, 4, 8$'dir ve kareleri toplamı 128'dir. Böylece $\hat\sigma^2 = 16$ ve $s^2 = \frac{128}{7} \approx 18.29$. Yerine koyma ortancası $x_{(4)} = 6$'dır, olağan ortanca ise 7'dir.
2. Sekiz değerden ikisi 10'u aşıyor, bu yüzden kestirim $0.25$'tir.
3. Sapmaların küpleri toplamı 390'dır, dolayısıyla üçüncü merkezî moment $\frac{390}{8} = 48.75$ ve çarpıklık $\frac{48.75}{4^3} \approx 0.76$'dır.
:::

::: solution exr:boot-percentile-given
1. $B = 20$ ile $0.05$ mertebesindeki kantil $\lceil 1 \rceil = 1$ numaralı kopya, $0.95$ mertebesindeki kantil 19 numaralı kopyadır. Yüzdelik aralık $[0.97, 2.22]$'dir ve temel aralık $[3.16 - 2.22, \; 3.16 - 0.97] = [0.94, 2.19]$'dur.
2. $1.58 \pm 1.645 \cdot 0.455 = [0.83, 2.33]$.
3. 2 ve 18 numaralı kopyalar $[0.98, 2.05]$ verir. $\%95$'lik bir aralık için uçlar 1 ve 20 numaralı kopyalar, yani en küçük ve en büyük değerler olurdu. Her biri tek bir çekilişle belirlendiği için Monte Carlo hatası büyüktür.
:::

::: solution exr:boot-count-resamples
1. $n$ çekilişin her birinin $n$ seçeneği vardır, dolayısıyla $n^n$ sıralı yeniden örneklem vardır. $n = 5$ için bu 3125'tir. Ayrı yeniden örneklemlerin sayısı ise $\binom{9}{5} = 126$'dır.
2. Sayımları $m_i$ olan bir yeniden örneklemin olasılığı $\frac{n!}{m_1! \cdots m_n!} \, n^{-n}$'dir. $m_1! \cdots m_n!$ çarpımı en az 1'dir ve eşitlik yalnızca her $m_i$ 0 ya da 1 olduğunda sağlanır. Sayımların toplamı $n$ olduğundan bu, bütün $m_i = 1$ demektir.
:::

::: solution exr:boot-median-three
1. Üç çekilişin ortancası, en az iki çekiliş 1 olduğunda 1'dir. Bunun olasılığı $3 \cdot \frac19 \cdot \frac23 + \frac{1}{27} = \frac{7}{27}$'dir. Simetri gereğince ortanca $\frac{7}{27}$ olasılıkla 6'dır, aksi hâlde 2'dir.
2. $E^* \hat\theta^* = \frac{7 + 26 + 42}{27} = \frac{25}{9}$ ve $E^* \hat\theta^{*2} = \frac{7 + 52 + 252}{27} = \frac{311}{27}$. Böylece $\operatorname{Var}^* \hat\theta^* = \frac{311}{27} - \frac{625}{81} = \frac{308}{81}$, $\operatorname{se}_{\mathrm{boot}} = \frac{\sqrt{308}}{9} \approx 1.95$ ve yanlılık kestirimi $\frac{25}{9} - 2 = \frac79$'dur.
:::

::: solution exr:boot-jackknife-linear
1. $g_i = g(x_i)$ ve $\bar g = \hat\theta$ yazın. O zaman $\hat\theta_{(i)} = \frac{n\bar g - g_i}{n - 1}$ olur. @prop:boot-jackknife-mean ispatı $x_i$ yerine $g_i$ ile uygulanınca $\hat\theta_{(\cdot)} = \bar g$ verir, yani $\hat b_J = 0$.
2. Aynı ispat $v_J = \frac1n \cdot \frac{1}{n-1}\sum_i (g_i - \bar g)^2 = \frac{S_g^2}{n}$ verir.
3. $g(x) = \mathbf{1}\{x > 10\}$ için $\bar g = 0.25$ ve $S_g^2 = \frac{2 \cdot 0.75^2 + 6 \cdot 0.25^2}{7} = \frac{1.5}{7}$'dir. Böylece $v_J = \frac{1.5}{56}$ ve jackknife standart hatası $0.164$'tür.
:::

::: solution exr:boot-jackknife-variance
1. $x_i$ olmadan ortalama $\bar x_{(i)} - \bar x = \frac{\bar x - x_i}{n - 1}$ kadar kayar. Diğer değerlerin $\bar x$ etrafındaki kareler toplamı $n\hat\sigma_n^2 - (x_i - \bar x)^2$'dir. Kendi ortalamalarına geçmek $(n - 1)(\bar x_{(i)} - \bar x)^2 = \frac{(x_i - \bar x)^2}{n - 1}$ kadar azaltır ve formül çıkar. $\hat\theta_{(i)}$ için $n - 1$'e bölün.
2. $(x_i - \bar x)^2$'nin ortalaması $\hat\sigma_n^2$'dir, dolayısıyla $\hat\theta_{(\cdot)} = \hat\sigma_n^2 \big( \frac{n}{n-1} - \frac{n}{(n-1)^2} \big) = \frac{n(n-2)}{(n-1)^2}\hat\sigma_n^2$. O zaman $\hat\theta_J = n\hat\sigma_n^2 - \frac{n(n-2)}{n-1}\hat\sigma_n^2 = \frac{n}{n-1}\hat\sigma_n^2 = S_n^2$.
3. 1, 2, 6 için $\hat\theta_{(\cdot)} = \frac{3}{4} \cdot \frac{14}{3} = 3.5$ ve $\hat\theta_J = 7$'dir. Bu, @chk:boot-jackknife içindeki sonuçtur.
:::

::: solution exr:boot-percentile-monotone
1. $u \mapsto e^u$ artandır, dolayısıyla aralık $[e^{0.96}, e^{2.42}] = [2.61, 11.25]$'tir.
2. $\theta$ için temel aralık $[0 - 3, \; 0 + 1] = [-3, 1]$'dir. $e^\theta$ için kestirim 1'dir ve kantiller $e^{-1} = 0.37$ ve $e^3 = 20.09$'dur, dolayısıyla temel aralık $[2 - 20.09, \; 2 - 0.37] = [-18.09, 1.63]$'tür. $[-3, 1]$'in görüntüsü $[0.05, 2.72]$'dir. İkinci aralık, $e^\theta$'nın alamayacağı negatif değerleri bile içerir.
:::

::: solution exr:boot-bias-correction
1. $P^*$ altında yeniden örneklem, varyansı $\hat\sigma_n^2$ olan b.a.d. bir örneklemdir. @prop:boot-plug-in-variance önermesi $F_n$'ye uygulanınca $E^* \hat\sigma^{2*} = \frac{n-1}{n}\hat\sigma_n^2$ bulunur, dolayısıyla yanlılık kestirimi $-\frac{\hat\sigma_n^2}{n}$'dir.
2. $2\hat\sigma_n^2 - \frac{n-1}{n}\hat\sigma_n^2 = \big(1 + \frac1n\big)\hat\sigma_n^2$. $S_n^2 = \frac{n}{n-1}\hat\sigma_n^2$ ve $\frac{n+1}{n} < \frac{n}{n-1}$ olduğundan ikisi farklıdır.
3. $E\big(1 + \frac1n\big)\hat\sigma_n^2 = \frac{n+1}{n} \cdot \frac{n-1}{n}\sigma^2 = \big(1 - \frac{1}{n^2}\big)\sigma^2$, dolayısıyla yanlılık $-\frac{\sigma^2}{n^2}$'dir. Bootstrap düzeltmesi yanlılığı $\frac1n$ mertebesinden $\frac{1}{n^2}$ mertebesine indirir. Jackknife ise onu tamamen giderir.
:::

::: solution exr:boot-compute
Her örneklem için `Percentile(rng, x, bootstrap.Mean, 999, 0.05)` ve `BootstrapT(rng, x, bootstrap.Mean, bootstrap.MeanSE, 999, 0.05)` çağrılarını yapın. Temel aralık $[2\hat\theta - \mathrm{hi}, \; 2\hat\theta - \mathrm{lo}]$'dur. Gerçek değeri içeren aralıkları sayın. 0.9 civarındaki bir kapsamanın Monte Carlo standart sapması $\sqrt{0.9 \cdot 0.1 / 1000} \approx 0.01$'dir. Aynı simülasyonun başka bir üreteçle yapılan bir koşusu aşağıdaki değerleri verdi. Sizinkiler yaklaşık 0.03 içinde uyuşmalıdır.

1. Yüzdelik 0.86, temel 0.83 ve bootstrap-t 0.95. Bunlar @fig:boot-coverage içinde $n = 10$ için gösterilen noktalara yakındır.
2. Yüzdelik 0.94 ve temel 0.76. Ortancanın bootstrap dağılımı kesikli ve çarpıktır. Onu $\hat\theta$ etrafında yansıtmak temel aralığı yanlış tarafa yerleştirir.
:::

::: hint exr:boot-max-general
1 için @thm:boot-max-fails ispatı yalnızca en büyük değerin veride bir kez geçtiğini kullanır. 2 için, $X_{(n)}$ en az iki kez çekilirse yeniden örneklemin ikinci en büyük değeri $X_{(n)}$'dir. Tümleyeni “hiç” ya da “yalnızca bir kez” olayıdır ve olasılıkları $(1 - \frac1n)^n$ ve $(1 - \frac1n)^{n-1}$'dir. Limit $1 - 2e^{-1} \approx 0.264$'tür.
:::

::: hint exr:boot-jackknife-square
1 için $E \bar X_n^2 = \operatorname{Var} \bar X_n + \mu^2$, dolayısıyla $a = \sigma^2$ ve $b = 0$. 2 için $d_i = \bar x - x_i$ koyun, kareyi açın ve $\sum_i d_i = 0$ ile $\sum_i d_i^2 = (n - 1)S_n^2$ eşitliklerini kullanın. 3 için $\hat b_J = (n - 1) \cdot \frac{S_n^2}{n(n-1)}$ ve $E S_n^2 = \sigma^2$.
:::

::: hint exr:boot-basic-coverage
1 için eşitsizlikleri $\mu$ cinsinden çözün. 2 için merkezî limit teoremi gereğince $H_n(x) \to \Phi(\frac x\sigma)$ düzgün biçimde yakınsar. Bu yüzden $\hat H_n(x) \to \Phi(\frac x\sigma)$ hemen hemen kesin olarak düzgün biçimde yakınsar. Sürekli ve kesin artan bir limit kantillerin yakınsamasını sağlar ve $\Phi^{-1}(p) = z_{1-p}$'dir. 3 için $\sqrt n (\bar X_n - \mu)$, $\mathcal{N}(0, \sigma^2)$'ye yakınsar ve iki ucun limitleri sabittir. Normal limit simetrik olduğundan yüzdelik aralık da işler.
:::

::: hint exr:boot-mc-se
1 için dağılımın ortalamasına $m$ deyin ve $V_B = \frac{1}{B-1}\sum_b (\hat\theta_b^* - m)^2 - \frac{B}{B-1}(\bar\theta^* - m)^2$ yazın. Birinci terim, varyans $\operatorname{Var}(\hat\theta^* - m)^2 = \mu_4 - \sigma^4$ olmak üzere merkezî limit teoremine uyar. İkinci terim $\frac1B$ mertebesindedir. 2 için $h'(\sigma^2) = \frac{1}{2\sigma}$ ve normal bir dağılım için $\mu_4 = 3\sigma^4$'tür. 3 için $\frac{0.229\sqrt{19.9}}{2\sqrt{200}} \approx 0.036$, dolayısıyla iki standart sapma @fig:boot-b içindeki bandın yarı genişliği olan 0.072'yi verir. Normal bir dağılım için $\frac{0.229}{\sqrt{400}} \approx 0.011$ ile karşılaştırın.
:::

::: hint exr:boot-efron-median
1 için $X_{(m)}^* > x_{(l)}$ eşitsizliği ancak ve ancak $x_{(l)}$'yi aşmayan çekilişlerin sayısı en çok $m - 1$ ise sağlanır ve her çekiliş $\frac ln$ olasılıkla en çok $x_{(l)}$'dir. 2 için $l - 1$ ve $l$ değerlerini birbirinden çıkarın. 3 için $P(\operatorname{Bin}(13, \frac{6}{13}) \le 6) - P(\operatorname{Bin}(13, \frac{7}{13}) \le 6) \approx 0.611 - 0.389 = 0.223$.
:::

::: hint exr:boot-bickel-freedman
1 için veri verildiğinde $E^* S_n^{*2} = \hat\sigma_n^2$'dir ve $\operatorname{Var}^* S_n^{*2}$ en çok $\frac{\hat\mu_{4,n}}{n}$'in bir sabit katıdır. Burada $\hat\mu_{4,n} = \frac1n\sum_i (X_i - \bar X_n)^4 \to \mu_4$ güçlü büyük sayılar yasası gereğince hemen hemen kesin olarak yakınsar. 2 için $\hat\sigma_n \to \sigma > 0$ hemen hemen kesin olarak yakınsar, dolayısıyla $\frac{S_n^*}{\sigma} \to 1$ olur ($P^*$-olasılıkta). $\Phi$ limiti sürekli olduğundan yakınsama düzgündür. 3 için @exr:boot-basic-coverage alıştırmasını studentlaştırılmış kopyaların kantilleriyle izleyin.
:::

::: hint exr:boot-quenouille
1 için $E\, \hat\theta_{(\cdot\cdot)} = \theta + \frac{a}{n-2} + \frac{b}{(n-2)^2} + \frac{c}{(n-2)^3}$. Ağırlıklar $\sum w_j = 1$, $\sum \frac{w_j}{n-j} = 0$ ve $\sum \frac{w_j}{(n-j)^2} = 0$ eşitliklerini sağlamalıdır. 2 için üç denklemi kontrol edin ve kalan yanlılığın $\frac{c}{n(n-1)(n-2)}$ olduğunu bulun. Ağırlıklar $n^2$ gibi büyür ve bu, varyansı büyük bir çarpanla artırabilir.
:::
