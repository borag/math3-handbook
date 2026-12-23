---
title: Rao-Blackwell ve Lehmann-Scheffé
source: content/P2-statistics/03-point-estimation/07-pest-rao-blackwell.md
source_hash: "facbcd51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yardım hattına çağrılar rastgele gelir. Farklı dakikalardaki çağrı sayıları bağımsızdır ve dağılımları $\operatorname{Poisson}(\lambda)$'dır. Tom, bir dakikanın hiç çağrı almadan geçme olasılığını, yani $g(\lambda) = P_\lambda(X = 0) = e^{-\lambda}$ değerini bilmek istiyor. Elinde $n$ dakikanın sayıları $X_1, \dots, X_n$ var. Kaba bir yansız kestirici yalnızca ilk dakikaya bakar:
$$ \delta = 1\{X_1 = 0\} , \qquad E_\lambda \delta = P_\lambda(X_1 = 0) = e^{-\lambda} . $$
Bu kestirici yansızdır ama yalnızca 0 ve 1 değerlerini alır ve verinin $n - 1$ dakikasını yok sayar. Varyansı $e^{-\lambda}(1 - e^{-\lambda})$'dır ve $n$ büyüdükçe azalmaz.

## Yeterli bir istatistiğe koşullama

$T$, $\theta$ için yeterli olsun ve $\delta$, $E_\theta \delta^2 < \infty$ koşulunu sağlayan, $g(\theta)$ için herhangi bir kestirici olsun. Şunu yazın:
$$ \delta^*(T) = E_\theta(\delta \mid T) . $$
Genel olarak $P_\theta$ altındaki bir [[conditional-expectation|koşullu beklenen değer]] $\theta$'ya bağlıdır. Burada bağlı değildir, çünkü verinin $T$ verilmişken koşullu dağılımı bütün $\theta$ için aynıdır (@def:pest-sufficient). Böylece $\delta^*$ yalnızca verinin bir fonksiyonudur: bir kestiricidir.

::: theorem thm:pest-rao-blackwell (Rao-Blackwell teoremi)
$T$ yeterli bir istatistik olsun, $\delta$ bütün $\theta$ için $E_\theta \delta^2 < \infty$ koşulunu sağlayan, $g(\theta)$ için bir kestirici olsun ve $\delta^* = E(\delta \mid T)$ olsun. O zaman her $\theta$ için:

1. $E_\theta \delta^* = E_\theta \delta$, yani $\delta^*$'nın yanlılığı $\delta$'nınkiyle aynıdır;
2. $\operatorname{MSE}_{\delta^*}(\theta) = \operatorname{MSE}_\delta(\theta) - E_\theta \operatorname{Var}_\theta(\delta \mid T) \le \operatorname{MSE}_\delta(\theta)$;
3. madde 2'deki eşitlik yalnızca $P_\theta$ altında 1 olasılıkla $\delta = \delta^*$ ise sağlanır.
:::

::: proof
$\theta$'yı sabitleyin. Kule kuralı (@thm:tower-rule) $E_\theta \delta^* = E_\theta E_\theta(\delta \mid T) = E_\theta \delta$ verir; bu, madde 1'dir. Koşullu varyans formülü (@thm:total-variance) şunu verir:
$$ \operatorname{Var}_\theta \delta = E_\theta \operatorname{Var}_\theta(\delta \mid T) + \operatorname{Var}_\theta E_\theta(\delta \mid T) = E_\theta \operatorname{Var}_\theta(\delta \mid T) + \operatorname{Var}_\theta \delta^* . $$
$\delta$ ve $\delta^*$'nın yanlılığı aynı olduğundan @thm:pest-bias-variance bu varyans özdeşliğini madde 2'deki hata kareler ortalaması özdeşliğine çevirir. $\operatorname{Var}_\theta(\delta \mid T) = E_\theta\big( (\delta - \delta^*)^2 \mid T \big)$ terimi negatif değildir (@def:conditional-variance), bu yüzden eşitsizlik doğrudur. Eşitlik $E_\theta(\delta - \delta^*)^2 = 0$ demektir, yani 1 olasılıkla $\delta = \delta^*$ olur.
:::

::: lean thm:pest-rao-blackwell
:::

Bu, C. R. Rao (1945) ve David Blackwell (1947) adına **Rao-Blackwell teoremi** (Rao-Blackwell theorem) olarak anılır.

::: example ex:pest-poisson-rao-blackwell
Poisson modelinde $T = X_1 + \dots + X_n$ yeterlidir (@ex:pest-poisson-sufficient). $T = t$ verilmişken sayılar, $n$ kutuya rastgele bırakılan $t$ top gibi $n$ dakikaya dağılır. Dolayısıyla $T = t$ verilmişken $X_1$'in dağılımı $\operatorname{Bin}(t, \frac1n)$'dir (@def:binomial) ve
$$ \delta^*(t) = P(X_1 = 0 \mid T = t) = \Big( 1 - \frac1n \Big)^t . $$
İyileştirilmiş kestirici $(1 - \frac1n)^T$'dir. $s = 1 - \frac1n$ ve $T \sim \operatorname{Poisson}(n\lambda)$ için $E s^T = e^{n\lambda(s - 1)}$ formülü, teoremin vaat ettiği gibi $E_\lambda \delta^* = e^{-\lambda}$ verir ve
$$ E_\lambda (\delta^*)^2 = E_\lambda \big( s^2 \big)^T = e^{n\lambda(s^2 - 1)} = e^{-2\lambda + \lambda/n} , \qquad \operatorname{Var}_\lambda \delta^* = e^{-2\lambda} \big( e^{\lambda/n} - 1 \big) . $$
$n = 10$ ve $\lambda = 1$ için kaba kestiricinin varyansı $e^{-1}(1 - e^{-1}) \approx 0.2325$, iyileştirilmişin varyansı $e^{-2}(e^{0.1} - 1) \approx 0.01423$'tür. Bu, öncekinin yaklaşık 16'da biridir. @fig:pest-rao-blackwell içindeki resim iki örnekleme dağılımını gösterir. $n \to \infty$ iken $n \operatorname{Var}_\lambda \delta^* \to \lambda e^{-2\lambda}$ olur, yani hata $\frac{1}{\sqrt n}$ gibi azalır.
:::

::: figure fig:pest-rao-blackwell {fig=p2-pest-rao-blackwell width=1}
$n = 10$ ve $\lambda = 1$ olan Poisson sayıları için $e^{-\lambda}$'nın iki yansız kestiricisinin örnekleme dağılımları. Kaba kestirici $1\{X_1 = 0\}$ (gri) yalnızca 0 ve 1 değerlerini alır. Onun Rao-Blackwell biçimi $(1 - \frac{1}{10})^T$ (renkli), hedef $e^{-1} \approx 0.37$'ye (kesikli çizgi) yakın $0.9^t$ değerlerini alır.
:::

## Tam istatistikler ve en iyi yansız kestirici

Rao-Blackwell teoremi bir kestiriciyi iyileştirir, ama farklı başlangıç noktaları $T$'nin farklı fonksiyonlarına götürebilir. Sonucun en iyisi olduğunu göstermek için $T$'nin, kendisinin yalnızca bir yansız fonksiyonuna izin veren bir özelliğine ihtiyacımız var.

::: definition def:pest-complete (Tam istatistik)
Her $\theta$ için $E_\theta |\phi(T)| < \infty$ koşulunu sağlayan her $\phi$ fonksiyonu için şu gerektirme doğruysa, $T$ istatistiğine model için tam ya da bir **tam istatistik** (complete statistic) denir:
$$ E_\theta \phi(T) = 0 \ \text{ şu değerlerin her biri için: } \theta \in \Theta \quad \text{ise} \quad P_\theta\big( \phi(T) = 0 \big) = 1 \ \text{ şu değerlerin her biri için: } \theta \in \Theta . $$
:::

::: lean def:pest-complete
:::

Yani $T$'nin 0'dan başka hiçbir fonksiyonu 0 için yansız bir kestirici değildir. Buna denk olarak, aynı $g(\theta)$ için yansız olan $T$'nin iki fonksiyonu 1 olasılıkla eşittir, çünkü farkları 0 için yansızdır.

::: example ex:pest-complete-cases
1. Poisson. $T = \sum_i X_i$'nin dağılımı $\operatorname{Poisson}(n\lambda)$'dır. Her $\lambda > 0$ için $E_\lambda \phi(T) = e^{-n\lambda} \sum_t \phi(t) \frac{(n\lambda)^t}{t!} = 0$ ise $\sum_t \phi(t) \frac{n^t}{t!} \lambda^t$ kuvvet serisi $(0, \infty)$ üzerinde 0'dır. Böylece bütün katsayıları 0'dır ve her $t$ için $\phi(t) = 0$ olur. $T$ istatistiği tamdır.
2. $(0, \theta)$ üzerinde düzgün. $M_n$'nin yoğunluğu $n m^{n-1} \theta^{-n}$'dir. Her $\theta > 0$ için $\int_0^\theta \phi(m) m^{n-1} \, dm = 0$ ve $\phi$ sürekli ise $\theta$'ya göre türev $\phi(\theta) \theta^{n-1} = 0$ verir, yani $\phi = 0$. Süreklilik olmadan da aynısı hemen her $\theta$ için doğrudur ve $M_n$ tamdır.
3. Tam olmayan bir istatistik. $n = 2$ olan bir Bernoulli örneklemi için verinin tamamı, yani $(X_1, X_2)$ yeterlidir, ama $\phi(X_1, X_2) = X_1 - X_2$'nin ortalaması her $p$ için 0'dır ve kendisi 0 değildir.
:::

Üstel aileler için genel bir sonuç vardır. $k$ parametreli bir ailenin doğal parametre uzayı $\mathbb{R}^k$'nın açık bir kümesini içeriyorsa @prop:pest-expfam-sufficient içindeki toplamlar vektörü tamdır [@lehmann1998, Kısım 1.6]. Bu, @ex:pest-expfam-cases içindeki Bernoulli, Poisson, üstel, normal ve gama modellerini kapsar.

$g(\theta)$ için yansız bir $\delta^*$ kestiricisi, $g(\theta)$ için her yansız $\delta$ kestiricisi ve her $\theta \in \Theta$ için $\operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$ ise bu kestiriciye **en küçük varyanslı yansız kestirici** (minimum variance unbiased estimator) denir. Eşitsizlik her $\theta$'da geçerli olduğu için birçok kitap düzgün en küçük varyanslı yansız, yani UMVU der.

::: theorem thm:pest-lehmann-scheffe (Lehmann-Scheffé teoremi)
$T$ tam ve yeterli bir istatistik olsun ve $\psi(T)$, bütün $\theta$ için $E_\theta \psi(T)^2 < \infty$ koşulunu sağlayan, $g(\theta)$ için yansız bir kestirici olsun. O zaman $\psi(T)$, $g(\theta)$ için en küçük varyanslı yansız kestiricidir. Üstelik böyle tek kestirici odur: her $\theta$'da aynı varyansa sahip olan her yansız kestirici 1 olasılıkla $\psi(T)$'ye eşittir.
:::

::: proof
$\delta$, $g(\theta)$ için sonlu varyanslı herhangi bir yansız kestirici olsun ve $\delta^* = E(\delta \mid T)$, yani $T$'nin bir fonksiyonu olsun. @thm:pest-rao-blackwell gereğince $\delta^*$ yansızdır ve $\operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$. $\delta^*$ ve $\psi(T)$ ikisi de $T$'nin yansız fonksiyonlarıdır, bu yüzden her $\theta$ için $E_\theta\big( \delta^* - \psi(T) \big) = 0$. Tamlık, 1 olasılıkla $\delta^* = \psi(T)$ verir. Dolayısıyla her $\theta$ için $\operatorname{Var}_\theta \psi(T) = \operatorname{Var}_\theta \delta^* \le \operatorname{Var}_\theta \delta$ olur. Eşitlik her $\theta$ için sağlanıyorsa @thm:pest-rao-blackwell içindeki madde 3, 1 olasılıkla $\delta = \delta^* = \psi(T)$ verir.
:::

::: lean thm:pest-lehmann-scheffe
:::

Teorem [@lehmann1950] bir tarif verir: tam ve yeterli bir $T$ istatistiği bulun, sonra $E_\theta \psi(T) = g(\theta)$ denklemini çözün ya da herhangi bir yansız kestiriciyi $T$'ye koşullayın.

::: example ex:pest-umvu-cases
1. Poisson. $(1 - \frac1n)^T$, $e^{-\lambda}$ için en küçük varyanslı yansız kestiricidir ve $\bar X_n = \frac Tn$, $\lambda$ için olandır.
2. Düzgün. $\frac{n+1}{n} M_n$, tam ve yeterli $M_n$ istatistiğinin yansız bir fonksiyonudur, bu yüzden $\theta$ için en küçük varyanslı yansız kestiricidir. Özellikle, @prop:pest-uniform-max içinde doğrudan hesapla bulunduğu gibi, $2\bar X_n$'den daha iyidir.
3. Normal. $(\sum_i X_i, \sum_i X_i^2)$ tam ve yeterlidir; $\bar X_n$ ve $S_n^2$ onun yansız fonksiyonlarıdır. Böylece $\bar X_n$, $\mu$ için ve $S_n^2$, $\sigma^2$ için en küçük varyanslı yansız kestiricidir.
:::

::: check chk:pest-rao-blackwell
1. Bir Bernoulli örneklemi için $\delta = X_1$'den başlayın ve $T = \sum_i X_i$'ye koşullayın. $E(X_1 \mid T)$ nedir?
2. $n \ge 2$ olan bir Bernoulli örneklemi için $\frac{T(T - 1)}{n(n - 1)}$'nin $p^2$ için yansız olduğunu gösterin. Neden en küçük varyanslı yansız kestiricidir?
3. $n = 10$ Poisson dakikası ve $T = 4$ çağrı için $(1 - \frac1n)^T$ ve $e^{-\bar X_n}$ değerlerini hesaplayın.
:::
