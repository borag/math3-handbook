---
title: Alıştırmalar
source: content/P1-probability/09-generating-functions-and-transforms/exercises.md
source_hash: "43ac7472"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gf-classic-pgfs {level=1}
Her sayımın olasılık üreten fonksiyonunu bulun, sonra $G'(1)$ ile beklenen değerini bulun. Burada $0 < p < 1$, $q = 1 - p$ ve $\lambda > 0$.

1. $X + 1$, burada $X \sim \operatorname{Bin}(n, p)$.
2. $2Y$, burada $Y \sim \operatorname{Poisson}(\lambda)$.
3. Başarı olasılığı $p$ olan bağımsız denemelerde ilk başarıdan önceki başarısızlık sayısı.
:::

::: exercise exr:gf-read-pmf {level=1}
$X$'in dağılımını ve beklenen değerini olasılık üreten fonksiyonundan bulun.

1. $G_X(s) = \frac14 (s + s^2)^2$.
2. $|s| < 2$ için $G_X(s) = \dfrac{1}{2 - s}$.
:::

::: exercise exr:gf-classic-mgfs {level=1}
Moment üreten fonksiyonu ve sonlu olduğu aralığı bulun.

1. $X \sim \operatorname{Bin}(n, p)$.
2. $X \sim \operatorname{Geom}(p)$.
3. $\mathbb{R}$ üzerinde yoğunluğu $\frac12 e^{-|x|}$ olan $X$. Sonra $\operatorname{Var}(X)$ değerini moment üreten fonksiyondan bulun.
:::

::: exercise exr:gf-dice-three {level=1}
Üç hilesiz zar atın. 9 toplamının olasılığını bulmak için $\big( \frac16 (s + s^2 + \cdots + s^6) \big)^3$ olasılık üreten fonksiyonunu kullanın ve sonucu @ex:gf-three-dice içindeki 10 toplamıyla karşılaştırın. 17. yüzyılda kumarbazlar, iki toplamın da üç yüze altı bölüntüsü olduğu hâlde neden 10'un 9'dan daha sık geldiğini sordu. Cevabı açıklayın.
:::

::: exercise exr:gf-normal-sum {level=2}
$X \sim \mathcal{N}(\mu_1, \sigma_1^2)$ ve $Y \sim \mathcal{N}(\mu_2, \sigma_2^2)$ bağımsız olsun.

1. Moment üreten fonksiyonları kullanarak $X + Y \sim \mathcal{N}(\mu_1 + \mu_2, \sigma_1^2 + \sigma_2^2)$ olduğunu gösterin.
2. $X - Y$'nin dağılımını bulun.
3. Bir nüfusta kadınların ve erkeklerin boyları santimetre cinsinden $\mathcal{N}(165, 7^2)$ ve $\mathcal{N}(178, 8^2)$ dağılımına sahiptir. Bir kadın ve bir erkek bağımsız olarak seçilsin. Kadının daha uzun olma olasılığını standart normal dağılım fonksiyonu $\Phi$ ile ifade edin (@def:standard-normal-cdf).
:::

::: exercise exr:gf-exponential-moments {level=2}
$X \sim \operatorname{Exp}(\lambda)$ olsun.

1. $\mathbb{E}[X^n]$ değerini moment üreten fonksiyondan bulun.
2. $\mathbb{E}[X^n]$ değerini bir de kısmi integrasyonla ve $n$ üzerinde tümevarımla bulun.
3. Üçüncü merkezî momenti $\mathbb{E}[(X - 1/\lambda)^3]$ bulun.
:::

::: exercise exr:gf-pgf-variance {level=2}
1. $\operatorname{Geom}(p)$ dağılımının varyansını bulmak için @prop:gf-pgf-moments sonucunu kullanın.
2. $\operatorname{NegBin}(r, p)$ dağılımının beklenen değerini ve varyansını bulmak için @sec:gf-sums kısmındaki tabloda verilen olasılık üreten fonksiyonu kullanın.
:::

::: exercise exr:gf-branching-compute {level=2 compute=true}
Bu alıştırma, @alg:branching algoritmasının `examples/P1/branching` paketini kullanır.

1. $(\frac14, \frac14, \frac12)$ dağılımı için `Extinction` ve `Frequency` komutlarını çalıştırın ve @sec:gf-branching kısmındaki sayıları kontrol edin.
2. Yavru dağılımı, 20 çocukta kesilmiş $\operatorname{Poisson}(1.5)$ olsun: $\{20, 21, \ldots\}$ kümesinin kütlesini 20'ye koyun. $q$ değerini hesaplayın ve 10 000 çalıştırmadaki tükenen çalıştırmaların oranıyla karşılaştırın.
3. Yavru dağılımı $\operatorname{Poisson}(1)$ olsun. $n = 10$, 100 ve 1000 için $1 - q_n$ değerini hesaplayın ve $2/n$ ile karşılaştırın. 100 kuşak sonra yaşayan çalıştırmaların oranını tahmin edin.
:::

::: exercise exr:gf-lean-mgf-normal {level=2 lean=true}
Mathlib'de `ProbabilityTheory.mgf X P t`, `P` ölçüsü altında moment üreten fonksiyon $\mathbb{E}[e^{tX}]$ değeridir. `HasLaw X (gaussianReal μ v) P` ise $X$'in $\mathcal{N}(\mu, v)$ dağılımına sahip olduğunu söyler. @prop:mgf-normal önermesini Lean'de yazın ve `ProbabilityTheory.mgf_gaussianReal` teoremiyle ispatlayın. Varyans $v$ hangi tiptedir?
:::

::: lean exr:gf-lean-mgf-normal
:::

::: exercise exr:gf-binary-branching {level=2}
Bir dallanma sürecinde her üyenin $p$ olasılıkla iki çocuğu, $q = 1 - p$ olasılıkla hiç çocuğu yoktur.

1. $G$, $\mu$ ve $G$'nin sabit noktalarını bulun.
2. Tükenme olasılığının $\min(1, q/p)$ olduğunu gösterin.
3. $p = 0.6$ için sürecin tükenme olasılığını ve ikinci kuşağa kadar tükenme olasılığını bulun.
:::

::: exercise exr:gf-random-sum-mean {level=2}
$S = X_1 + \cdots + X_N$ olsun. Burada $N, X_1, X_2, \ldots$ bağımsız sayımlardır, $X_i$ değişkenleri aynı dağılıma sahiptir ve $N$ ile $X_1$'in varyansları sonludur.

1. @prop:gf-random-sum sonucunu kullanarak $\mathbb{E}[S] = \mathbb{E}[N] \, \mathbb{E}[X_1]$ olduğunu gösterin.
2. $\operatorname{Var}(S) = \mathbb{E}[N] \operatorname{Var}(X_1) + \operatorname{Var}(N) \, \mathbb{E}[X_1]^2$ olduğunu gösterin.
3. Madde 2'yi @ex:gf-eggs üzerinde kontrol edin.
:::

::: exercise exr:gf-extinction-markov {level=3}
$(Z_n)$, ortalaması $\mu$ olan bir dallanma süreci olsun ve $p_1 < 1$ olsun.

1. $\mu < 1$ olsun. $\mathbb{E}[Z_n] = \mu^n$ eşitliğini ve @thm:markov-inequality teoremini kullanarak $\mathbb{P}(Z_n \ge 1) \le \mu^n$ olduğunu gösterin. Buradan $q = 1$ olduğunu ve tükenmeye kadar geçen ortalama sürenin sonlu olduğunu çıkarın.
2. $\mu = 1$ olsun. $0 \le s < 1$ için $G(s) > s$ olduğunu gösterin ve @thm:extinction-probability teoremini kullanmadan $q = 1$ olduğunu çıkarın.
3. $\mu > 1$ olsun. 1'e yakın ve $s < 1$ olan $s$ için $G(s) < s$ olduğunu gösterin ve $q < 1$ olduğunu çıkarın.
:::

::: exercise exr:gf-mgf-sum {level=3}
$X_1, \ldots, X_n$ aynı dağılıma sahip bağımsız değişkenler olsun, moment üreten fonksiyon $M$ 0'ın yakınında sonlu olsun ve $\bar X = (X_1 + \cdots + X_n)/n$ olsun.

1. $M_{\bar X}(t) = M(t/n)^n$ olduğunu gösterin.
2. $X_i \sim \mathcal{N}(\mu, \sigma^2)$ için ve $X_i \sim \operatorname{Exp}(\lambda)$ için $\bar X$'in dağılımını bulun.
3. $X_i$ değişkenlerinin ortalaması $m$ olsun. 0'a yakın her sabit $t$ için $n \to \infty$ iken $M(t/n)^n \to e^{mt}$ olduğunu gösterin. Bu, $\bar X$ hakkında ne düşündürür?
:::

::: exercise exr:gf-generation-variance {level=3}
Yavru dağılımının ortalaması $\mu$, varyansı $\sigma^2$ olsun ve $v_n = \operatorname{Var}(Z_n)$ olsun.

1. $G_{n+1} = G_n \circ G$ eşitliğinin iki kez türevini alın ve $v_{n+1} = \mu^2 v_n + \mu^n \sigma^2$ olduğunu gösterin.
2. Buradan $\mu \ne 1$ için $v_n = \sigma^2 \mu^{n-1} (\mu^n - 1)/(\mu - 1)$ ve $\mu = 1$ için $v_n = n \sigma^2$ olduğunu çıkarın.
3. $p_1 < 1$ olsun. $\mu = 1$ için ortalama 1 kalır ve varyans büyür. Bunun $q = 1$ ile nasıl bağdaştığını açıklayın.
:::

::: exercise exr:gf-loaded-dice-impossible {level=3}
İki zarın, yüzlerinin toplamı $\{2, 3, \ldots, 12\}$ üzerinde düzgün olacak biçimde ağırlıklandırılamayacağını gösterin. İpucu: olasılık üreten fonksiyonları, derecesi en çok 5 olan $a$ ve $b$ polinomlarıyla $s \, a(s)$ ve $s \, b(s)$ olarak yazın ve $a$, $b$ ile $1 + s + \cdots + s^{10}$ polinomlarının gerçek köklerine bakın.
:::

::: exercise exr:gf-sicherman-dice {level=3}
Bir zarın yüzleri 1, 2, 2, 3, 3, 4, bir başka zarın yüzleri 1, 3, 4, 5, 6, 8 olsun.

1. Bu iki zarın toplamının, iki sıradan zarın toplamıyla aynı dağılıma sahip olduğunu gösterin. İpucu: $s + s^2 + \cdots + s^6 = s (1 + s)(1 + s + s^2)(1 - s + s^2)$.
2. Yüzleri pozitif tam sayı olan ve bu toplam dağılımını veren tek diğer zar çiftinin bu olduğunu gösterin.
:::

::: exercise exr:gf-family-names {level=4 source=watson1875}
1873'te Francis Galton, bir soyadının tükenme olasılığını sordu [@watson1875]. Her erkek soyadını oğullarına aktarır. Oğul sayısının dağılımı $p_0 = \frac12$ ve $k \ge 1$ için $p_k = \frac15 (\frac35)^{k-1}$ olsun.

1. Bunun bir dağılım olduğunu kontrol edin, olasılık üreten fonksiyonunu ve beklenen değerini bulun.
2. Tek bir erkeğin soyadının tükenme olasılığı $q$ değerini bulun.
3. Bugün $m$ erkeğin taşıdığı bir soyadının, aileleri bağımsızsa, tükenme olasılığını bulun.
4. Henry William Watson $G_n$ değerlerini hesapladı ve her soyadının sonunda tükendiği sonucuna vardı. Bu sonuçtaki hatayı @thm:extinction-probability teoremiyle bulun. David Kendall (1966) hikâyeyi anlatır [@kendall1966].
:::

## Konuşalım

- Bir polinomun bir olasılık dağılımını nasıl taşıyabildiğini ve iki polinomu çarpmanın neden iki bağımsız sayımı topladığını bir arkadaşınıza açıklayın.
- Bir arkadaşınızla tartışın: üye başına ortalama tam olarak 1 çocuğu olan bir nüfus, her kuşakta ortalama büyüklüğünü 1 olarak korur ama $p_1 < 1$ ise 1 olasılıkla tükenir. İkisi birden nasıl doğru olabilir?
- Bir grupta, ülkenizde hangi soyadlarının yaygın, hangilerinin nadir olduğunu tartışın. @thm:extinction-probability, birkaç soyadının neden yaygın hâle geldiğini açıklıyor mu?
- Küçük proje: seçtiğiniz bir yavru dağılımı için dallanma simülasyonunu çalıştırın, $G$ eğrisini ve @fig:gf-extinction-fixed-point içindeki örümcek ağını elle çizin ve ikisini de başkalarına gösterin.
