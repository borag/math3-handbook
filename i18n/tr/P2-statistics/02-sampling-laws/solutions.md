---
title: Çözümler
source: content/P2-statistics/02-sampling-laws/solutions.md
source_hash: "c21f60f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdist-statistics
1. $\overline{X}$, $\max_i X_i - \min_i X_i$ ve $\frac{\overline{X}}{S}$ birer istatistiktir. $\mu$ bilinmediği için $\overline{X} - \mu$ bir istatistik değildir.
2. $\frac{12}{\sqrt n} \le 1.5$ için $\sqrt n \ge 8$ gerekir, yani $n \ge 64$.
3. Onun istatistiği $\frac{n-1}{n}S^2$'dir ve ortalaması $\frac45 \cdot 10 = 8$'dir.
:::

::: answer chk:sdist-mvn
1. $X_1 + X_2 + X_3 \sim \mathcal{N}(0, 3)$. İkili, $B$ matrisinin $(1, 1, 0)$ ve $(1, -1, 0)$ satırlarıyla $B\mathbf{X}$'tir ve $BB^{\mathsf T} = 2I_2$ olduğundan ikili $\mathcal{N}_2(\mathbf{0}, 2I_2)$ dağılımına sahiptir. Bileşenleri, bir normal vektörün korelasyonsuz parçalarıdır, bu yüzden bağımsızdır (@thm:sdist-mvn-independence).
2. Hayır. $\mathbf{a} = (1, -1)^{\mathsf T}$ için $\mathbf{a}^{\mathsf T}\Sigma\mathbf{a} = 1 - 4 + 1 = -2 < 0$ olur ve bir varyans negatif olamaz.
3. $b = \frac34$ için $\operatorname{Cov}(X_2 - bX_1, X_1) = 3 - 4b = 0$ olur. $(X_1, X_2 - \frac34 X_1)$ ikilisi $\mathbf{X}$'in afin bir görüntüsüdür, bu yüzden normaldir ve korelasyonsuz olması bağımsız olması demektir.
:::

::: answer chk:sdist-orthogonal
1. Satırları $(0.6, 0.8)$ ve $(0.8, -0.6)$ olan matris ortogonaldir, bu yüzden ikili yine bir standart normal vektördür: iki bağımsız $\mathcal{N}(0, 1)$ değişkeni.
2. $H\mathbf{x} = (8, -\sqrt2, -\frac{2}{\sqrt6}, -\frac{8}{\sqrt{12}})^{\mathsf T}$. Son üçünün kareleri toplamı $2 + \frac23 + \frac{16}{3} = 8$'dir ve $\sum_i (x_i - 4)^2 = 4 + 0 + 0 + 4 = 8$'dir.
3. Hayır. $Q\mathbf{X} = (-X_2, X_1)^{\mathsf T}$ vektörünün kovaryans matrisinin köşegeni $(1, 4)$ değil, $(4, 1)$'dir.
:::

::: answer chk:sdist-chi-squared
1. $\chi^2(3)$; ortalaması 3, varyansı 6.
2. Düzlem 3 boyutlu bir alt uzaydır, bu yüzden $\mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(3)$ ve $\operatorname{tr} P = 3$.
3. $\chi^2_{2,0.01} = -2\ln 0.01 = 9.210$. $1.96^2 = 3.8416$ olur ve $z_{0.025} = 1.95996$ ile $3.841$'e yuvarlanır.
:::

::: answer chk:sdist-normal-sample
1. $\overline{X} \sim \mathcal{N}(50, 4)$ ve $\frac{15S^2}{64} \sim \chi^2(15)$. $\mathbb{E}[S^2] = 64$ ve $\operatorname{Var}(S^2) = \frac{2 \cdot 64^2}{15} \approx 546$.
2. $I - P = I - \frac1n\mathbf{1}\mathbf{1}^{\mathsf T}$, izi $n - 1$'dir.
3. Üstel dağılım: ortalaması 1 için $\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n} = \frac2n > 0$.
:::

::: answer chk:sdist-t
1. Simetriden $\mathbb{P}(-2.228 \le T \le 2.228) = 0.95$ ve $\mathbb{P}(T < -2.228) = 0.025$.
2. $t = \frac{3 \cdot 2.1}{2.4} = 2.625$. Bu, $2.306$'dan büyüktür. $\mu = 500$ iken $|T|$'nin bu kadar büyük bir değer alma olasılığı 0.05'in altındadır.
3. $\mathbb{E}[|T|^r]$ yalnızca $r < k = 2$ için sonludur. Bu yüzden ortalama $r = 1$ ile vardır ve $\mathbb{E}[T^2] = \infty$.
:::

::: answer chk:sdist-f
1. $F_{1,20,0.05} = 2.086^2 = 4.351$.
2. $c = \frac{1}{F_{10,5,0.05}} = \frac{1}{4.735} = 0.211$.
3. $\frac m2 = 2$ ve $\frac n2 = 3$ ile $Y = \frac{U}{U + V}$ olur, yani $m = 4$, $n = 6$ ve $\frac{3Y}{2(1 - Y)} = \frac{U/4}{V/6} \sim F(4, 6)$.
:::

::: answer chk:sdist-large-samples
1. $X_n + Y_n \xrightarrow{d} \mathcal{N}(3, 1)$ ve $Y_nX_n \xrightarrow{d} \mathcal{N}(0, 9)$.
2. $g(y) = \sqrt y$ ile $g'(\mu) = \frac{1}{2\sqrt\mu}$ ve $\sigma^2 = \mu$ olur, limit $\mathcal{N}(0, \frac14)$'tür. Varyans $\mu$'ye bağlı değildir: karekök varyansı dengeler.
3. Ortanca $\frac12$'de $f = 1$ olduğundan asimptotik varyans $\frac14$'tür; bu, ortalamanın $\frac{1}{12}$ değerinin üç katıdır.
:::

## Alıştırmalar

::: solution exr:sdist-die-sample
1. Tek bir zar için $\mu = 3.5$ ve $\sigma^2 = \frac{35}{12}$'dir. Böylece $\mathbb{E}[\overline{X}] = 3.5$, $\operatorname{Var}(\overline{X}) = \frac{35}{48} \approx 0.729$ ve $\mathbb{E}[S^2] = \frac{35}{12} \approx 2.917$.
2. $[1, 6]$ aralığındaki dört sayının sapma kareleri toplamı, uçların her birinde iki sayı olduğunda en büyüktür: herhangi bir sırayla $(1, 1, 6, 6)$, $\overline{x} = 3.5$ ve $S^2 = \frac{4 \cdot 2.5^2}{3} = \frac{25}{3}$.
3. İkisi için de hayır. $\overline{X}$ sonlu sayıda değer aldığı için yoğunluğu yoktur. $\frac{3S^2}{\sigma^2}$ de sonlu sayıda değer alır. @thm:sdist-normal-sample normal bir örneklem ister.
:::

::: solution exr:sdist-t-table
1. $\mathbb{P}(T > 2.228) = 0.025$ ve $\mathbb{P}(|T| \le 1.812) = 1 - 2 \cdot 0.05 = 0.90$.
2. $\mathbb{P}(T < -2.764) = 0.01$ ve $\mathbb{P}(-1.812 < T < 2.764) = 1 - 0.05 - 0.01 = 0.94$.
3. $c = t_{10,0.025} = 2.228$.
:::

::: solution exr:sdist-chi-squared-mgf
1. $u = \sqrt{1 - 2t}\,z$ değişken değiştirmesiyle $\mathbb{E}[e^{tZ^2}] = \int \frac{1}{\sqrt{2\pi}} e^{-(1 - 2t)z^2/2} \, dz = (1 - 2t)^{-1/2}$.
2. Kareler bağımsızdır, bu yüzden toplamın moment üreten fonksiyonu @prop:sdist-chi-squared-mgf içindeki gibi $(1 - 2t)^{-k/2}$'dir.
3. $M'''(t) = k(k + 2)(k + 4)(1 - 2t)^{-k/2 - 3}$, dolayısıyla $\mathbb{E}[V^3] = k(k + 2)(k + 4)$.
:::

::: solution exr:sdist-pairs-variance
1. $\sum_{i<j} (X_i - X_j)^2 = \frac12 \sum_{i,j} (X_i - X_j)^2 = n\sum_i X_i^2 - (\sum_i X_i)^2 = n\big(\sum_i X_i^2 - n\overline{X}^2\big) = n\sum_i (X_i - \overline{X})^2$.
2. $i \ne j$ için $X_i - X_j$'nin ortalaması 0, varyansı $2\sigma^2$'dir, bu yüzden $\mathbb{E}[(X_i - X_j)^2] = 2\sigma^2$. $\frac{n(n - 1)}{2}$ ikili vardır, dolayısıyla $\mathbb{E}[S^2] = \frac{1}{n(n - 1)} \cdot \frac{n(n - 1)}{2} \cdot 2\sigma^2 = \sigma^2$.
:::

::: solution exr:sdist-t1-cauchy
1. $V = Z'^2 \sim \chi^2(1)$, $Z$'den bağımsızdır ve $\sqrt{V/1} = |Z'|$. Böylece @def:sdist-t gereğince $T$, $t(1)$ dağılımına sahiptir.
2. $(Z', Z)$ noktasının $\Theta$ açısı $(-\pi, \pi]$ üzerinde düzgündür. $\tan$ fonksiyonunun periyodu $\pi$ olduğundan $\tan\Theta$, $(-\frac\pi2, \frac\pi2)$ üzerinde düzgün olan $\Theta'$ için $\tan\Theta'$ ile aynı dağılıma sahiptir; bu da Cauchy dağılımıdır.
3. $\varepsilon$, $Z'$'nin işareti olmak üzere $\frac{Z}{Z'} = \frac{\varepsilon Z}{|Z'|}$. $\varepsilon$ işareti hem $|Z'|$'den hem de $Z$'den bağımsızdır, bu yüzden $\varepsilon Z$ standart normaldir ve $|Z'|$'den bağımsızdır. Böylece $\frac{Z}{Z'}$, $\frac{Z}{|Z'|}$ ile aynı dağılıma sahiptir.
:::

::: solution exr:sdist-helmert-three
1. Satırlar $\frac{1}{\sqrt3}(1, 1, 1)$, $\frac{1}{\sqrt2}(1, -1, 0)$ ve $\frac{1}{\sqrt6}(1, 1, -2)$'dir. Her birinin uzunluğu 1'dir ve farklı satırların çarpımları $0$'dır.
2. $\mathbf{y} = (7\sqrt3, -\frac{3}{\sqrt2}, -\frac{9}{\sqrt6})^{\mathsf T}$. O zaman $y_2^2 + y_3^2 = 4.5 + 13.5 = 18$ ve $\sum_i (x_i - 7)^2 = 9 + 0 + 9 = 18$.
3. $Y_1, Y_2, Y_3$ bağımsızdır, $Y_1 \sim \mathcal{N}(\sqrt3\,\mu, \sigma^2)$ ve $Y_2, Y_3 \sim \mathcal{N}(0, \sigma^2)$.
:::

::: solution exr:sdist-delta-log
1. Burada $\sigma = \mu$, $g = \ln$ ve $g'(\mu) = \frac1\mu$ olduğundan limit varyansı $\frac{\mu^2}{\mu^2} = 1$'dir.
2. Poisson dağılımı için $\sigma^2 = \mu$ olur ve $\ln$, $\frac{\mu}{\mu^2} = \frac1\mu$ varyansını verir. $g(y) = \sqrt y$ karekökü $\frac{\mu}{4\mu} = \frac14$ verir ve bu $\mu$'ye bağlı değildir.
:::

::: hint exr:sdist-normal-sample-helmert
@prop:sdist-orthogonal-invariance gereğince $Y_1, \ldots, Y_n$ varyansı $\sigma^2$ olan bağımsız değişkenlerdir ve $Y_2, \ldots, Y_n$'nin ortalaması 0'dır. O zaman $\overline{X} = \frac{Y_1}{\sqrt n}$ ve @eq:sdist-helmert-split gereğince $(n - 1)S^2 = Y_2^2 + \cdots + Y_n^2$.
:::

::: hint exr:sdist-slutsky-quotient
1. $\varepsilon > 0$ için, $|y - c| < \delta$ olduğunda $|h(y) - h(c)| < \varepsilon$ olacak biçimde bir $\delta$ seçin.
2. $c \ne 0$ noktasında sürekli olan $h(y) = \frac1y$ fonksiyonunu kullanın.
3. $\mathbb{P}(|Y_n - c| > \varepsilon) \le \mathbb{P}(Y_n \le c - \varepsilon) + 1 - \mathbb{P}(Y_n \le c + \frac\varepsilon2)$ ve $c \pm \varepsilon$, $c + \frac\varepsilon2$ noktaları, $c$ sabitinin dağılım fonksiyonunun süreklilik noktalarıdır.
:::

::: hint exr:sdist-t-density-conditional
İntegralin içindeki fonksiyon $\frac{1}{\sqrt{2\pi k}} \frac{1}{2^{k/2}\Gamma(k/2)} v^{(k+1)/2 - 1} e^{-v(1 + t^2/k)/2}$ ifadesidir. Bu, @prop:sdist-t-density ispatındaki $(T, W)$ ikilisinin ortak yoğunluğudur; $T$'nin koşullu yoğunluğu ile $V$'nin yoğunluğunun çarpımı olarak yazılmıştır.
:::

::: hint exr:sdist-var-s2
1. $\operatorname{Var}(\chi^2(n - 1)) = 2(n - 1)$.
2. $\mu = 0$ alın ve $(n - 1)S^2 = \sum_j X_j^2 - n\overline{X}^2$ eşitliğini kullanın. O zaman $\mathbb{E}[\overline{X}\sum_j X_j^2] = \mu_3$ ve $\mathbb{E}[\overline{X}^3] = \frac{\mu_3}{n^2}$.
3. $\mu = 0$ iken $\mathbb{E}[(\sum_j X_j^2 - n\overline{X}^2)^2]$ ifadesini açın; yalnızca her indisin en az iki kez göründüğü çarpımların ortalaması sıfırdan farklıdır.
:::

::: hint exr:sdist-median
Simetrik bir dağılımın ortancası $m$'dir ve limitin varyansı $\frac{1}{4f(m)^2}$'dir.

1. Ortalama $\sigma^2$, ortanca $\frac\pi2\sigma^2$.
2. Ortalama 2, ortanca 1: ortanca daha iyidir.
3. $\overline{X}$ yine Cauchy olduğundan ortalamanın bu biçimde bir limit dağılımı yoktur. Ortancanın değeri $\frac{\pi^2}{4} \approx 2.47$'dir.
4. Ortalama $3$, ortanca $\frac{3\pi^2}{16} \approx 1.85$; bu, $f_3(0) = \frac{2}{\pi\sqrt3}$ değerinden gelir.
:::

::: hint exr:sdist-student-z
1. $s^2 = \frac{n-1}{n}S^2$. @eq:sdist-t-density içinde $k = n - 1$ ve $t = \sqrt{n - 1}\,z$ ile değişken değiştirin.
2. $V = \frac{ns^2}{\sigma^2} \sim \chi^2(n - 1)$ ile $\mathbb{E}[V^j] = k(k + 2)\cdots(k + 2j - 2)$ ve $k = n - 1$; bunlar $\operatorname{Gamma}(\frac k2, \frac12)$ dağılımının momentleridir.
3. $n = 4$ için $|z| > 1$, $t(3)$ dağılımında $|t| > \sqrt3$ demektir ve olasılığı $2\,\mathrm{TSF}(\sqrt3, 3) \approx 0.182$'dir. 750 örneklem arasında yaklaşık 136 bekleyin, standart sapma 11 civarındadır.
:::

::: hint exr:sdist-fisher-geometry
1. $\overline{X} - \mu = \frac{\lVert \mathbf{D} \rVert\cos\theta}{\sqrt n}$ ve sapmalar vektörünün uzunluğu $\lVert \mathbf{D} \rVert\sin\theta = \sqrt{n - 1}\,S$'dir.
2. $\theta$'nın yoğunluğu $(0, \pi)$ üzerinde $c_n\sin^{n-2}\theta$'dır.
3. $\frac{dt}{d\theta} = -\frac{\sqrt{n - 1}}{\sin^2\theta}$ ve $\sin^2\theta = \frac{1}{1 + t^2/(n - 1)}$ olduğundan $t$'nin yoğunluğu $\sin^n\theta = (1 + \frac{t^2}{n - 1})^{-n/2}$ ile orantılıdır.
:::

::: solution exr:sdist-tables-compute
Paket, diğerlerinin yanı sıra şu değerleri verir: $t_{10,0.025} = 2.228$, $t_{60,0.025} = 2.000$, $t_{120,0.025} = 1.980$; $\chi^2_{1,0.05} = 3.841$, $\chi^2_{2,0.05} = 5.991 = -2\ln 0.05$, $\chi^2_{4,0.95} = 0.711$; $F_{3,20,0.05} = 3.098$, $m = 1, 2, 3, 5, 10$ için $F_{m,10,0.05} = 4.965, 4.103, 3.708, 3.326, 2.978$ ve $F_{1,10,0.05} = 4.965 = 2.2281^2$. Madde 4 için: $t_{k,0.025} < 1.965$ ilk kez $k = 473$ için olur ve değeri $1.96499$'tur. $t_{k,0.025} - z_{0.025}$ farkı $\frac{2.37}{k}$'ya yakındır, bu yüzden tabloyu 30'da durduran bir kural orada yaklaşık $0.08$ doğrulukla çalışır.
:::
