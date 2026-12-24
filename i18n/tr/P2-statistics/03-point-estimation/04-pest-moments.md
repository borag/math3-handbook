---
title: Momentler yöntemi
source: content/P2-statistics/03-point-estimation/04-pest-moments.md
source_hash: "6a0646da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki kestiriciler iyi tahminlerden doğdu. Şimdi, parametre sayısı az olan her modelde işe yarayan bir tarif istiyoruz. En eski genel tarif, momentleri eşleştirmektir. $k$ parametreli bir model, verinin ilk $k$ momentini parametrelerin fonksiyonları olarak öngörür. Örneklem ise ilk $k$ örneklem momentini verir. İki listeyi eşitleyin ve parametreler için çözün.

Karl Pearson bu yöntemi 1894'te ortaya koydu [@pearson1894]. @ex:pest-mixture-labels örneğindekine benzeyen ama iki varyansı da bilinmeyen iki normal dağılımın bir karışımını, beş momenti eşleştirerek yengeç ölçümlerine uydurdu [@amendola2016]. Bugün aynı fikir birçok modelde hızlı kestirimler ve daha iyi yöntemler için başlangıç değerleri verir.

## Yöntem

$X_1, \dots, X_n$, $\theta \in \Theta \subseteq \mathbb{R}^k$ olan bir modelden alınmış bir örneklem olsun ve $E_\theta |X_1|^k < \infty$ olsun. Modelin momentleri ve örneklem momentleri için şunu yazın:
$$ \mu_j(\theta) = E_\theta X_1^j \quad \text{ve} \quad \hat m_j = \frac1n \sum_{i=1}^n X_i^j , \qquad j = 1, \dots, k , $$
$\mu(\theta) = (\mu_1(\theta), \dots, \mu_k(\theta))$ dönüşümü modelin moment dönüşümüdür.

::: definition def:pest-method-of-moments (Momentler yöntemi)
$\mu$ moment dönüşümünün $\Theta$ üzerinde birebir olduğunu ve görüntüsünün $U \subseteq \mathbb{R}^k$ olduğunu varsayın. $\hat m = (\hat m_1, \dots, \hat m_k)$ vektörü $U$ içinde olduğunda, **momentler yöntemi** (method of moments) kestiricisi, $\mu(\hat\theta) = \hat m$ koşulunu sağlayan tek $\hat\theta \in \Theta$ değeridir, yani $\hat\theta = \mu^{-1}(\hat m)$. $\hat m$, $U$ dışında kaldığında kestirici $\Theta$ içinde önceden belirlenmiş bir değer alır.
:::

::: lean def:pest-method-of-moments
:::

$\mu_2, \dots, \mu_k$ yerine ortalamayı ve varyans gibi merkezî momentleri de eşleştirebiliriz. Bunlar aynı bilgiyi taşır, çünkü $E X^2 = \operatorname{Var} X + (E X)^2$ ve benzeri eşitlikler vardır; cevaplar da aynı çıkar. $\operatorname{Var}_\theta X$ ile eşleşen örneklem varyansı o zaman, $n$ böleniyle, $\hat\sigma_n^2 = \hat m_2 - \hat m_1^2$ olur.

::: example ex:pest-moments-simple
1. Üstel model. $E_\lambda X = \frac1\lambda$ (@prop:cl-exponential-moments), bu yüzden $\frac{1}{\hat\lambda} = \bar X_n$ ve $\hat\lambda = \frac{1}{\bar X_n}$.
2. Normal model. Ortalamayı ve varyansı eşleştirmek $\hat\mu = \bar X_n$ ve $\hat\sigma^2 = \hat\sigma_n^2$ verir. Yöntem yanlı $n$ bölenini verir. @prop:pest-s2-mse zaten bunu tercih eder.
3. $(0, \theta)$ üzerinde düzgün model. $E_\theta X = \frac\theta2$, bu yüzden $\hat\theta = 2\bar X_n$. Hata kareler ortalaması $\frac{\theta^2}{3n}$'dir (@prop:pest-uniform-max). Bu, $\frac{n+1}{n} M_n$ kestiricisinin $\frac{\theta^2}{n(n+2)}$ hatasından çok daha büyüktür.
4. Seri numarası modeli. Bir numaranın ortalaması $\frac{N+1}{2}$'dir, bu yüzden $\hat N = 2\bar X - 1$ olur. Bu, @sec:pest-estimators kısmındaki ikinci kestiricidir.
:::

::: example ex:pest-gamma-moments
Kenji, kasabasında yağışlı günlerdeki günlük yağmuru milimetre cinsinden, $\alpha$ şekil ve $\beta$ hız parametreli gama dağılımıyla modelliyor (@def:gamma-law). @thm:gamma-mean-variance gereğince şunlar geçerlidir:
$$ E X = \frac{\alpha}{\beta} , \qquad \operatorname{Var} X = \frac{\alpha}{\beta^2} . $$
Birinci denklemi ikinciye bölün: $\beta = \frac{E X}{\operatorname{Var} X}$ bulunur, sonra $\alpha = \beta \, E X = \frac{(E X)^2}{\operatorname{Var} X}$ olur. Böylece momentler yöntemi şunu verir:
$$ \hat\alpha = \frac{\bar X_n^2}{\hat\sigma_n^2} , \qquad \hat\beta = \frac{\bar X_n}{\hat\sigma_n^2} . $$
60 yağışlı günün ortalaması 2.4 mm ve $\hat\sigma_n^2 = 1.8$ ise $\hat\alpha = \frac{5.76}{1.8} = 3.2$ ve $\hat\beta = \frac{2.4}{1.8} \approx 1.33$ bulunur (milimetre başına). @fig:pest-moments içindeki resim, $(\alpha, \beta)$ çiftinden ortalamaya ve varyansa giden dönüşümü ve yöntemin kullandığı tersini gösterir.
:::

::: figure fig:pest-moments {fig=p2-pest-moments width=1}
Gama modelinin moment dönüşümü. (a) Parametre düzleminde sabit $\alpha$ şekline ve sabit $\beta$ hızına ait doğrulardan oluşan bir ızgara. (b) Bunun $m = \alpha/\beta$ ortalaması ve $v = \alpha/\beta^2$ varyansı düzlemindeki görüntüsü: sabit $\alpha$ doğrusu $v = m^2/\alpha$ parabolüne, sabit $\beta$ doğrusu $v = m/\beta$ doğrusuna gider. İşaretli $(2, 1)$ noktası $(2, 2)$ noktasına gider. Momentler yöntemi ızgarayı tersten okur: $(m, v)$ noktasından $(\alpha, \beta) = (m^2/v, m/v)$ noktasına.
:::

## Yöntemin tutarlılığı

Momentler yöntemi hafif koşullar altında tutarlıdır. Örneklem momentleri büyük sayılar yasasıyla yakınsar ve moment dönüşümünün tersi bu yakınsamayı aktarır.

::: theorem thm:pest-moments-consistent (Momentler yöntemi tutarlıdır)
Her $\theta$ için $E_\theta |X_1|^k < \infty$ olsun, $\mu$ moment dönüşümü $\Theta$'dan $\mathbb{R}^k$ içindeki bir $U$ açık kümesi üzerine birebir olsun ve tersi $\mu^{-1} : U \to \Theta$ sürekli olsun. O zaman momentler yöntemi kestiricisi $\hat\theta_n$, $\theta$ için güçlü tutarlıdır.
:::

::: proof
$\theta \in \Theta$ seçin ve $\hat m^{(n)}$, $X_1, \dots, X_n$ örnekleminin ilk $k$ örneklem momentinden oluşan vektör olsun. $j \le k$ için $E_\theta |X_1|^j < \infty$ olduğundan, güçlü yasa (@thm:strong-law) her $j$ için hemen hemen kesin $\hat m_j^{(n)} \to \mu_j(\theta)$ verir. Yani $P_\theta(A) = 1$ olan ve üzerinde $\hat m^{(n)} \to \mu(\theta)$ olan bir $A$ olayı vardır.

$A$ içinde bir sonuç seçin. $\mu(\theta)$ noktası açık $U$ kümesindedir, bu yüzden onun çevresindeki bir yuvar $U$ içinde kalır ve yeterince büyük her $n$ için $\hat m^{(n)}$ bu yuvarın içindedir. Bu $n$ değerleri için kestirici, @def:pest-method-of-moments gereğince $\hat\theta_n = \mu^{-1}(\hat m^{(n)})$ olur. $\mu^{-1}$, $\mu(\theta)$ noktasında sürekli olduğundan, @lem:pest-continuous-map ispatındaki gibi $\hat\theta_n \to \mu^{-1}(\mu(\theta)) = \theta$ elde ederiz. Bu, $A$ üzerinde geçerlidir; dolayısıyla hemen hemen kesin olarak $\hat\theta_n \to \theta$ olur.
:::

::: lean thm:pest-moments-consistent
:::

Gama modelinde, ortalama ve varyans cinsinden moment dönüşümü $(0, \infty)^2$'den $(0, \infty)^2$ üzerine giden $(\alpha, \beta) \mapsto (\frac\alpha\beta, \frac{\alpha}{\beta^2})$ dönüşümüdür ve tersi olan $(m, v) \mapsto (\frac{m^2}{v}, \frac mv)$ süreklidir. Ham momentler cinsinden görüntü $U = \{(m_1, m_2) : m_1 > 0, \ m_2 > m_1^2\}$ açık kümesidir. Yani $\hat\alpha$ ve $\hat\beta$ güçlü tutarlıdır. Sürekli bir dağılımdan alınan örneklem $U$ dışına yalnızca bütün $X_i$ eşit olduğunda düşer ve bunun olasılığı 0'dır.

Teorem hatanın büyüklüğü hakkında bir şey söylemez. Düzgün modelde hem $2\bar X_n$ hem $\frac{n+1}{n} M_n$ tutarlıdır, ama ilkinin hatası $\frac{1}{\sqrt n}$, ikincinin hatası $\frac1n$ mertebesindedir.

::: pitfall pit:pest-moments-outside (Bir moment kestirimi veriyle çelişebilir)
$(0, \theta)$ üzerinde düzgün modelde Ayşe 0.2, 0.3 ve 2.0 değerlerini gözlüyor. Momentler yöntemi $\hat\theta = 2\bar X_3 = 2 \cdot \frac{2.5}{3} \approx 1.67$ verir. Ama gözlemlerden biri 2.0'dır, bu yüzden kesinlikle $\theta \ge 2$'dir. Bu kestirim, model altında olanaksızdır. Yöntem ortalamaları eşleştirir ve dağılımın desteğini yok sayar. Bir kestirimin parametrenin olası bir değeri olduğunu ve veriyle tutarlı olduğunu her zaman kontrol edin.
:::

Yöntem ayrıca moment dönüşümünün birebir olmasını ister. $\Theta = (0, 1) \times \mathbb{R}^2$ olan Tom'un karışımı için dönüşüm birebir değildir, çünkü etiketler yer değiştirebilir.

::: check chk:pest-moments
1. $E_p X = \frac1p$ olan geometrik modelde, $P_p(X = k) = (1 - p)^{k-1} p$, $k = 1, 2, \dots$, $p$ için momentler yöntemi kestiricisini bulun.
2. $\beta = 1$ olan beta modelinde yoğunluk $(0, 1)$ üzerinde $\alpha x^{\alpha - 1}$'dir ve $E X = \frac{\alpha}{\alpha + 1}$'dir. $\hat\alpha$ değerini bulun.
3. Yağmur verisinin ortalaması 3 mm ve $\hat\sigma_n^2 = 4.5$'tir. $\hat\alpha$ ve $\hat\beta$ gama kestirimlerini bulun.
:::
