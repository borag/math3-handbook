---
title: UMP testleri
source: content/P2-statistics/06-hypothesis-tests/04-hyt-ump.md
source_hash: "1b99d774"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Neyman-Pearson lemması yalnızca iki dağılımı karşılaştırır. Gerçek alternatifler ise bileşiktir: ikinci ilaç uykuya bir şey ekler ama ne kadar eklediği bilinmez. @ex:hyt-np-normal örneğinde $\mu = \mu_1$ karşısındaki en iyi test $\mu_1$'e bağlı değildi, bu yüzden tek bir test bütün $\mu_1 > 0$ değerlerine karşı aynı anda en iyi testti. Bu kısım bu özelliği adlandırır ve ne zaman geçerli olduğunu bulur.

::: definition def:hyt-ump (UMP test)
$\phi$, $H_0 : \theta \in \Theta_0$ için $\alpha$ düzeyinde bir test olsun. $\Theta_1$ içindeki her $\theta$ ve $\alpha$ düzeyindeki her $\psi$ testi için $E_\theta \phi(X) \ge E_\theta \psi(X)$ ise $\phi$ testine $\alpha$ düzeyinde bir **düzgün en güçlü test** (uniformly most powerful test) denir.
:::

::: lean def:hyt-ump
:::

Kısaca UMP test deriz. Bir UMP test, alternatifin her noktasında $\alpha$ düzeyindeki testler arasında en büyük güce sahiptir. Böyle bir test var olmayabilir. Var olduğunda test seçimi sonuçlanmış olur.

## Monoton olabilirlik oranı

::: definition def:hyt-mlr (Monoton olabilirlik oranı)
$\Theta \subseteq \mathbb R$ olsun. Her $\theta < \theta'$ için, değerleri $[0, \infty]$ içinde olan ve $f_\theta(x)$ ile $f_{\theta'}(x)$'in ikisinin birden 0 olmadığı her $x$ için
$$ \frac{f_{\theta'}(x)}{f_\theta(x)} = g\bigl(T(x)\bigr) $$
eşitliğini sağlayan azalmayan bir $g$ fonksiyonu varsa, $\{f_\theta : \theta \in \Theta\}$ ailesinin $T$ istatistiğine göre bir **monoton olabilirlik oranı** (monotone likelihood ratio) vardır denir.
:::

::: lean def:hyt-mlr
:::

Oran, $\theta'$ değerinin veriyi $\theta$ değerinden ne kadar daha iyi açıkladığını söyler. Monoton olabilirlik oranlı bir ailede, daha büyük bir $T$ her zaman daha büyük parametreyi destekler.

Bölüm 3'teki her tek parametreli üstel aile bu özelliğe sahiptir. $\eta$ artan olmak üzere $f_\theta(x) = h(x) \exp\bigl(\eta(\theta) T(x) - A(\theta)\bigr)$ olsun (@def:pest-exponential-family). O zaman şu bulunur:
$$ \frac{f_{\theta'}(x)}{f_\theta(x)} = \exp\Bigl(\bigl(\eta(\theta') - \eta(\theta)\bigr) T(x) - A(\theta') + A(\theta)\Bigr) , $$
$\eta(\theta') > \eta(\theta)$ olduğu için bu oran $T(x)$ ile artar. $n$ bağımsız çekiliş için istatistik, ailenin yeterli istatistiği olan $\sum_i T(x_i)$'dir. Böylece binom $p$, Poisson $\lambda$ ve normal ortalama, verinin toplamına göre monoton olabilirlik oranına sahiptir (@fig:hyt-mlr). Üstel dağılımın hızı için $\eta(\lambda) = -\lambda$ azalandır ve istatistik $-\sum_i x_i$'dir.

::: figure fig:hyt-mlr {fig=p2-hyt-mlr width=1}
$n = 10$ için binom dağılımının $\frac{f_\theta(x)}{f_{1/2}(x)}$ olabilirlik oranları, logaritmik ölçekte, $\theta = 0.6$, 0.7 ve 0.8 için. Her oran $x$ ile artar. Daha büyük bir $\theta$ daha dik bir doğru verir ve $\theta = 0.8$ için $x = 10$'da 110'a ulaşır.
:::

Bir ailenin üstel olması gerekmez. $(0, \theta)$ üzerindeki düzgün dağılımdan alınan bir örneklem için, pozitif $x_i$ değerlerinde $f_\theta(x) = \theta^{-n} \mathbf 1\{\max_i x_i \le \theta\}$ olur. $\theta < \theta'$ için oran, $\max_i x_i \le \theta$ olduğunda $(\frac{\theta}{\theta'})^n$, $\theta < \max_i x_i \le \theta'$ olduğunda $\infty$ olur. Oran, $T = \max_i x_i$ istatistiğine göre azalmayandır.

::: theorem thm:hyt-karlin-rubin (Karlin-Rubin)
Aile $T$'ye göre monoton olabilirlik oranına sahip olsun ve $H_0 : \theta \le \theta_0$ sıfır hipotezini $H_1 : \theta > \theta_0$ karşısında $\alpha \in (0, 1)$ düzeyinde test edelim.
$$ \phi^*(x) = \begin{cases} 1 & \text{eğer } T(x) > c , \\ \gamma & \text{eğer } T(x) = c , \\ 0 & \text{eğer } T(x) < c , \end{cases} $$
olsun. Burada $c$ ve $\gamma$, $E_{\theta_0} \phi^*(X) = \alpha$ olacak biçimde seçilmiştir. @def:hyt-mlr tanımındaki $g$ fonksiyonlarının $c$ noktasında sonlu olduğunu varsayalım. O zaman $\phi^*$ testinin güç fonksiyonu azalmayandır ve $\phi^*$, $\alpha$ düzeyinde bir UMP testtir.
:::

::: proof
$c$ ve $\gamma$ değerleri, $\theta_0$ altında $T$'nin dağılımına uygulanan @thm:hyt-neyman-pearson teoreminin 1. maddesindeki akıl yürütmeyle vardır.

$\theta' < \theta''$ değerlerini sabitleyelim ve $\frac{f_{\theta''}}{f_{\theta'}} = g(T)$ olacak biçimde azalmayan $g$ fonksiyonunu alalım. $g$'yi bütün $\mathbb R$ üzerinde azalmayan bir fonksiyona genişletelim ve $k = g(c)$ diyelim. $g(T(x)) > k$ ise $T(x) > c$ olur, çünkü $T(x) \le c$ olsaydı $g(T(x)) \le g(c)$ olurdu. Bu yüzden $\phi^*(x) = 1$ olur. Aynı biçimde $g(T(x)) < k$ ise $T(x) < c$ ve $\phi^*(x) = 0$ olur. Böylece $\phi^*$, $\theta'$, $\theta''$ çifti için, $\alpha' = E_{\theta'} \phi^*$ büyüklüğüyle, @thm:hyt-neyman-pearson teoreminin 2. maddesindeki biçime sahiptir.

Önce güç fonksiyonu. $\phi \equiv \alpha'$ sabit testinin $\theta'$ altındaki büyüklüğü $\alpha'$, $\theta''$ altındaki gücü $\alpha'$'dür. Lemmanın 2. maddesi $E_{\theta''} \phi^* \ge \alpha' = E_{\theta'} \phi^*$ verir. Demek ki $\beta$ güç fonksiyonu azalmayandır ve $\phi^*$ testinin $H_0$ için büyüklüğü $\sup_{\theta \le \theta_0} \beta(\theta) = \beta(\theta_0) = \alpha$ olur.

Sonra UMP özelliği. $\psi$, $H_0$ için $\alpha$ düzeyinde bir test olsun ve $\theta_1 > \theta_0$ alalım. O zaman $E_{\theta_0} \psi \le \alpha$ olur ve lemmanın $\theta_0$, $\theta_1$ çifti için 2. maddesi $E_{\theta_1} \phi^* \ge E_{\theta_1} \psi$ verir.
:::

::: lean thm:hyt-karlin-rubin
:::

Samuel Karlin ve Herman Rubin monoton olabilirlik oranlı aileleri 1956'da inceledi ve teorem onların adını taşır [@karlin1956]. $g$'nin $c$ noktasında sonlu olduğu varsayımı yalnızca düzgün aile gibi uç durumları dışarıda bırakır. @exr:hyt-uniform-ump bu durumu doğrudan ele alır.

Üstel bir ailede teorem, tek yönlü bir hipotezin UMP testini verir: yeterli istatistik büyük olduğunda reddedin. $\sigma$ bilindiğinde normal ortalama için bu, @prop:hyt-power-normal önermesindeki z testidir ve artık onun en iyi test olduğunu biliyoruz.

::: example ex:hyt-kenji-ump (Kenji'nin arabaları)
Kenji on tane birer dakikalık sürede 12 araba saydı (@ex:cint-poisson-likelihood). Belediye, hızın dakikada en çok 0.8 araba olduğunu söylüyor. Kenji daha yüksek olduğunu düşünüyor. Poisson modelinde $T$ toplamı $\text{Poisson}(10\lambda)$ dağılımına sahiptir ve aile $T$'ye göre monoton olabilirlik oranına sahiptir. Bu yüzden $H_0 : \lambda \le 0.8$ hipotezinin UMP testi büyük $T$ değerlerinde reddeder ve p-değeri şudur:
$$ P_{0.8}(T \ge 12) = \sum_{t \ge 12} e^{-8} \frac{8^t}{t!} = 0.112 . $$
Veri, belediyenin iddiasını $\%5$ düzeyinde reddetmez. 0.05 düzeyindeki rastgeleleştirilmemiş test $T \ge 14$ olduğunda reddeder. Büyüklüğü $P_{0.8}(T \ge 14) = 0.034$'tür, çünkü $P_{0.8}(T \ge 13) = 0.064$ çok büyüktür. Bu testin $\lambda = 1.2$ noktasındaki gücü yalnızca $P_{1.2}(T \ge 14) = 0.318$'dir: on dakikalık sayım soruyu çözemez.
:::

## İki yönlü alternatifler

$H_0 : \mu = 0$ hipotezini $H_1 : \mu \ne 0$ karşısında test ederken tek bir en iyi test yoktur.

::: proposition prop:hyt-no-two-sided-ump (İki yönlü alternatifte UMP test yoktur)
$X_1, \ldots, X_n$, $\mathcal N(\mu, 1)$ dağılımlı bağımsız değişkenler olsun ve $0 < \alpha < 1$ olsun. $H_0 : \mu = 0$ hipotezinin $H_1 : \mu \ne 0$ karşısında $\alpha$ düzeyinde bir UMP testi yoktur.
:::

::: proof
$\phi^+$, $\sqrt n \bar X_n > z_\alpha$ olduğunda reddetsin. @ex:hyt-np-normal örneğinden, bu test $\mu = 0$ hipotezinin $\mu = 1$ karşısında büyüklüğü $\alpha$ olan bir en iyi testidir. $\phi$'nin bir UMP test olduğunu varsayalım. O zaman $E_1 \phi \ge E_1 \phi^+$ olur ve $\phi$ da bir en iyi testtir.

Hemen her yerde $\phi = \phi^+$ olduğunu gösterelim. $f_0$, $f_1$ sırasıyla $\mu = 0$ ve $\mu = 1$ için yoğunluklar, $k$ ise lemmadaki gibi olsun. $D = (\phi^+ - \phi)(f_1 - k f_0)$ fonksiyonu en az 0'dır. $E_1 \phi \ge E_1 \phi^+$ ve $E_0 \phi \le \alpha$ olduğundan integrali için şu geçerlidir:
$$ E_1 \phi^+ - E_1 \phi - k\,(\alpha - E_0 \phi) \le 0 , $$
Bu yüzden hemen her yerde $D = 0$'dır. $\{f_1 = k f_0\}$ kümesi, ölçüsü 0 olan $\{\bar x = c\}$ hiperdüzlemidir; böylece hemen her yerde $\phi = \phi^+$ olur.

Şimdi $\mu = -1$ noktasında karşılaştıralım. $\phi^+$ testinin orada gücü $\Phi(-\sqrt n - z_\alpha) < \alpha$'dır. $\sqrt n \bar X_n < -z_\alpha$ olduğunda reddeden $\phi^-$ testinin büyüklüğü $\alpha$'dır ve $\mu = -1$ noktasındaki gücü $\Phi(\sqrt n - z_\alpha) > \alpha$'dır. Demek ki $\phi = \phi^+$, $\mu = -1$ noktasında en iyi değildir ve $\phi$ bir UMP test değildir.
:::

::: lean prop:hyt-no-two-sided-ump
:::

Olağan iki yönlü z testi $\sqrt n |\bar X_n| > z_{\alpha/2}$ olduğunda reddeder. @fig:hyt-two-sided onu iki tek yönlü testle karşılaştırır. $\delta = \sqrt n \mu = 2.5$ noktasında üst testin gücü $\Phi(2.5 - 1.645) = 0.804$, iki yönlü testin gücü $\Phi(2.5 - 1.960) + \Phi(-2.5 - 1.960) = 0.705$'tir. İki yönlü test, öbür taraftaki korumanın bedelini her alternatifte öder.

::: figure fig:hyt-two-sided {fig=p2-hyt-two-sided width=1}
$\mu = 0$ hipotezinin büyüklüğü 0.05 olan üç z testinin gücü, $\delta = \sqrt n \mu$ değerine karşı: üst test, alt test ve iki yönlü test. Her tarafta tek yönlü testlerden biri iki yönlü testi geçer, öbürünün gücü ise 0.05'in altındadır. İki yönlü test hiçbir zaman en iyi değildir, hiçbir zaman da kötü değildir.
:::

İki yönlü test yansızdır: gücü her alternatifte en az $\alpha$'dır. P7, onun yansız testler arasında en iyi olduğunu ispatlar.

::: check chk:hyt-ump
1. $\lambda$ hızlı üstel dağılımlar ailesinin $T = -\sum_i x_i$ istatistiğine göre monoton olabilirlik oranına sahip olduğunu gösterin. $H_0 : \lambda \le 1$ hipotezinin $H_1 : \lambda > 1$ karşısındaki UMP testi nedir?
2. $\theta$ konumlu Cauchy dağılımları ailesi, $f_\theta(x) = \frac{1}{\pi(1 + (x - \theta)^2)}$, $x$'e göre monoton olabilirlik oranına sahip midir? $\theta = 0$ ve $\theta' = 1$ için oranı $x = 1$'de ve $x \to \infty$ iken hesaplayın.
3. @ex:hyt-kenji-ump örneğinde Kenji 15 araba saymış olsaydı p-değeri ne olurdu?
:::
