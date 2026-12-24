---
title: Normal örneklem
source: content/P2-statistics/02-sampling-laws/05-sdist-normal-sample.md
source_hash: "ab290fa3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık @fig:sdist-opening içindeki sol panelin ardındaki olguyu ispatlayabiliriz. $X_1, \ldots, X_n$ b.a.d. $\mathcal{N}(\mu, \sigma^2)$ olsun. $\mathbf{X} = (X_1, \ldots, X_n)^{\mathsf T}$ veri vektörü $\mathcal{N}_n(\mu\mathbf{1}, \sigma^2 I)$ dağılımına sahiptir: $\mathbf{X}$, $\mu\mathbf{1} + \sigma\mathbf{Z}$ biçimindedir ve $\mathbf{Z}$ bir standart normal vektördür. Örneklem ortalaması ile örneklem varyansı, $\mathbf{X}$'in $\mathbf{1}$ doğrusu ve onun ortogonal tümleyeni boyunca ayrılmasının iki parçasıdır. @fig:sdist-helmert bu ayrılmayı $n = 3$ için çizmişti.

## Teorem

::: theorem thm:sdist-normal-sample (Normal bir örneklemin ortalaması ve varyansı)
$n \ge 2$ ve $X_1, \ldots, X_n$ b.a.d. $\mathcal{N}(\mu, \sigma^2)$ olsun; $\overline{X}$ ile $S^2$ de örneklem ortalaması ve örneklem varyansı olsun. O zaman

1. $\overline{X} \sim \mathcal{N}(\mu, \frac{\sigma^2}{n})$;
2. $\frac{(n - 1)S^2}{\sigma^2} \sim \chi^2(n - 1)$;
3. $\overline{X}$ ve $S^2$ bağımsızdır.
:::

::: proof
$\mathbf{X} = \mu\mathbf{1} + \sigma\mathbf{Z}$ yazın. Burada $\mathbf{Z} = \frac{\mathbf{X} - \mu\mathbf{1}}{\sigma}$, $\mathbb{R}^n$ içinde bir standart normal vektördür. $P = \frac1n \mathbf{1}\mathbf{1}^{\mathsf T}$ olsun; bu, bütün elemanları $\frac1n$ olan $n \times n$ matristir. $P$, $\mathbf{1}$ ile gerilen doğru üzerine izdüşüm matrisidir (@prop:orth-projection-formula) ve rankı 1'dir. Her $\mathbf{z}$ vektörü için $P\mathbf{z} = \overline{z}\mathbf{1}$ olur; burada $\overline{z}$ bileşenlerin ortalamasıdır. $(I - P)\mathbf{z} = \mathbf{z} - \overline{z}\mathbf{1}$ ise sapmaların vektörüdür.

Bunu $\mathbf{Z}$'ye uygulayın. $\overline{X} = \mu + \sigma\overline{Z}$ ve $X_i - \overline{X} = \sigma(Z_i - \overline{Z})$ olduğundan
$$ \overline{X} = \mu + \frac{\sigma}{n} \mathbf{1}^{\mathsf T}P\mathbf{Z} , \qquad \frac{(n - 1)S^2}{\sigma^2} = \sum_{i=1}^n (Z_i - \overline{Z})^2 = \lVert (I - P)\mathbf{Z} \rVert^2 . $$
$r = 1$ ile @thm:sdist-projection-chi-squared gereğince $\lVert (I - P)\mathbf{Z} \rVert^2 \sim \chi^2(n - 1)$ olur; bu, madde 2'dir. Aynı teoreme göre $P\mathbf{Z}$ ve $(I - P)\mathbf{Z}$ bağımsızdır. $\overline{X}$ ortalaması $P\mathbf{Z}$'nin, $S^2$ ise $(I - P)\mathbf{Z}$'nin bir fonksiyonudur, bu yüzden bağımsızdırlar (@prop:jd-functions-independent). Bu, madde 3'tür. Madde 1, @thm:sdist-mvn-affine teoreminden çıkar, çünkü $\overline{X} = \frac1n \mathbf{1}^{\mathsf T}\mathbf{X}$ bir normal vektörün doğrusal fonksiyonudur ve ortalama ile varyans @prop:sdist-mean-of-mean önermesindeki gibidir.
:::

::: lean thm:sdist-normal-sample
:::

$n$ tane $X_i - \overline{X}$ sapması toplamda 0 verir, bu yüzden $n - 1$ boyutlu bir alt uzayda yer alırlar: $n - 1$ buradan gelir. @sec:sdist-orthogonal kısmındaki Helmert matrisi böyle bir taban verir ve @exr:sdist-normal-sample-helmert alıştırmasında ispat bu matrisle yeniden yapılır.

@prop:sdist-chi-squared-mgf gereğince $\frac{(n - 1)S^2}{\sigma^2}$ değişkeninin ortalaması $n - 1$'dir, bu da yine $\mathbb{E}[S^2] = \sigma^2$ verir. Varyansı $2(n - 1)$'dir ve buradan şu çıkar:
$$ \operatorname{Var}(S^2) = \frac{\sigma^4}{(n - 1)^2} \cdot 2(n - 1) = \frac{2\sigma^4}{n - 1} . $$ {#eq:sdist-var-s2}
$n = 10$ için $S^2$'nin standart sapması $\sigma^2\sqrt{2/9} \approx 0.47\sigma^2$'dir.

::: example ex:sdist-bottles (Şişe dolduran bir makine)
Kenji'nin makinesinin doldurduğu şişelerdeki hacimler, $\sigma = 2$ ml olmak üzere $\mathcal{N}(\mu, \sigma^2)$ dağılımlıdır. Kenji her saat $n = 10$ şişeyi ölçüyor.

1. $\overline{X}$'in $\mu$'den en çok 1 ml uzakta olma olasılığı $\mathbb{P}(|Z| \le \frac{1}{2/\sqrt{10}}) = 2\Phi(1.581) - 1 \approx 0.886$'dır.
2. Kenji, makine iyi çalışırken $\mathbb{P}(S > c) = 0.025$ olacak biçimde örneklem standart sapması $S$ için bir uyarı sınırı $c$ istiyor. Teoremdeki madde 2 gereğince $\frac{9S^2}{4} \sim \chi^2(9)$ ve $\chi^2_{9,0.025} = 19.023$'tür. Böylece $c^2 = \frac{4 \cdot 19.023}{9} = 8.455$ ve $c \approx 2.91$ ml olur.
3. Aynı saatte hem ortalamanın $\mu$'den en çok 1 ml uzakta olması hem de $S \le 2.91$ olması olasılığı, madde 3 gereğince $0.886 \cdot 0.975 \approx 0.864$ çarpımıdır.
:::

## Bu özellik yalnızca normal dağılımda vardır

@fig:sdist-opening içindeki sağ panel, madde 3'ün üstel dağılım için geçersiz olduğunu gösterir: orada $\operatorname{Cov}(\overline{X}, S^2) = \frac{\mu_3}{n}$ olur; $\mu_3$ üçüncü merkezî momenttir (@exr:sdist-var-s2). Bağımsızlık normal dağılımı karakterize eder. Eugene Lukacs 1942'de şunu ispatladı: $X_1, \ldots, X_n$ sonlu varyanslı b.a.d. ise, $n \ge 2$ ise ve $\overline{X}$ ile $S^2$ bağımsız ise $X_1$'in dağılımı normaldir [@lukacs1942]. Sonucu ispatsız veriyoruz.

::: pitfall pit:sdist-variance-not-robust ($S^2$'nin ki-kare dağılımı normal veri ister)
Dördüncü momenti sonlu olan ve fazla basıklığı $\kappa = \frac{\mathbb{E}[(X - \mu)^4]}{\sigma^4} - 3$ olan bir dağılım için, @prop:sdist-unbiased-s2 içindekine benzer daha uzun bir hesap şunu verir:
$$ \operatorname{Var}(S^2) = \sigma^4 \Big(\frac{2}{n - 1} + \frac{\kappa}{n}\Big) . $$
Normal veri için $\kappa = 0$'dır ve bu, @eq:sdist-var-s2 eşitliğidir. Üstel veri için $\kappa = 6$'dır ve $n = 10$ iken varyans $0.22\sigma^4$ yerine $0.82\sigma^4$ olur, yani neredeyse dört katıdır. İki terimin oranı $n$ büyürken 0'a yakınsamaz. Bu yüzden madde 2'yi kullanan $\sigma^2$ aralıkları ve testleri, kuyruğu ağır dağılımlar için büyük örneklemlerde bile yanlıştır. $\mu$ için $t$ yöntemleri çok daha iyi davranır (@sec:sdist-large-samples).
:::

::: check chk:sdist-normal-sample
1. $X_1, \ldots, X_{16}$ b.a.d. $\mathcal{N}(50, 64)$ olsun. $\overline{X}$ ve $\frac{15S^2}{64}$ değişkenlerinin dağılımlarını yazın. $\mathbb{E}[S^2]$ ve $\operatorname{Var}(S^2)$ nedir?
2. İspatta sapmaları veren izdüşüm matrisi hangisidir ve izi nedir?
3. Ayşe şöyle diyor: “Her örneklemde ortalama ile varyans, farklı şeyleri ölçtükleri için korelasyonsuzdur.” Onun yanıldığı bir dağılım verin.
:::
