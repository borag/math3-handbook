---
title: Neyman-Pearson lemması
source: content/P2-statistics/06-hypothesis-tests/03-hyt-neyman-pearson.md
source_hash: "fafef49d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\alpha$ düzeyindeki bütün testler arasında hangisinin gücü en büyüktür? Bu kısım soruyu iki hipotez de basit olduğunda yanıtlar: $H_1 : \theta = \theta_1$ karşısında $H_0 : \theta = \theta_0$ hipotezi. $X$ verisinin iki dağılım altındaki yoğunluğunu ya da kütle fonksiyonunu $f_0$ ve $f_1$ ile, beklenen değerleri de $E_0$ ve $E_1$ ile gösterin.

Kesikli veriler için @def:hyt-test tanımındaki testler her büyüklüğe ulaşamaz; @sec:hyt-p-values kısmındaki binom örneği bunu göstermişti. Bir yazı tura atışı bu boşluğu doldurur.

::: definition def:hyt-randomized (Rastgeleleştirilmiş test)
Örnek uzaydan $[0, 1]$ aralığına giden bir $\phi$ fonksiyonuna **rastgeleleştirilmiş test** (randomized test) denir. Bu test, $x$ verisinde, bağımsız bir çekilişle, $H_0$'ı $\phi(x)$ olasılığıyla reddeder. Güç fonksiyonu $\beta(\theta) = E_\theta \phi(X)$'tir ve büyüklüğü, $\beta$'nın $\Theta_0$ üzerindeki supremumudur.
:::

::: lean def:hyt-randomized
:::

@def:hyt-test tanımındaki bir test, $\phi = \mathbf 1_R$ olan durumdur.

## Lemma

Fikir bir bütçedir. Bir test $\alpha$ büyüklüğünü örnek uzayın noktalarına harcar. Her $x$ noktası $f_0(x)$ kadar maliyetlidir ve $f_1(x)$ kadar kazandırır. En iyi alışveriş, bütçe bitene kadar önce $\frac{f_1(x)}{f_0(x)}$ oranı en yüksek olan noktaları alır.

::: theorem thm:hyt-neyman-pearson (Neyman-Pearson)
$0 < \alpha < 1$ olsun ve $L(x) = \frac{f_1(x)}{f_0(x)}$ olsun. $f_0(x) = 0 < f_1(x)$ olan yerlerde $L(x) = \infty$ alınır.

1. Öyle $k \ge 0$ ve $\gamma \in [0, 1]$ vardır ki
$$ \phi^*(x) = \begin{cases} 1 & \text{eğer } L(x) > k , \\ \gamma & \text{eğer } L(x) = k , \\ 0 & \text{eğer } L(x) < k \end{cases} $$
testinin büyüklüğü $E_0 \phi^*(X) = \alpha$ olur.
2. $\phi^*$, büyüklüğü $\alpha$ olan ve bir $k \ge 0$ için $f_1 > k f_0$ olan yerlerde $\phi^* = 1$, $f_1 < k f_0$ olan yerlerde $\phi^* = 0$ olan herhangi bir test olsun. O zaman $E_0 \phi(X) \le \alpha$ olan her $\phi$ testi için $E_1 \phi^*(X) \ge E_1 \phi(X)$ olur.
:::

::: proof
Önce 2. madde. Her $x$ için $(\phi^*(x) - \phi(x))(f_1(x) - k f_0(x))$ çarpımı en az 0'dır. $f_1 > k f_0$ olan yerde $\phi^* = 1 \ge \phi$ olur ve iki çarpan da en az 0'dır. $f_1 < k f_0$ olan yerde $\phi^* = 0 \le \phi$ olur ve iki çarpan da en çok 0'dır. $f_1 = k f_0$ olan yerde çarpım 0'dır. $x$ üzerinden integral alın (ya da toplayın):
$$ E_1 \phi^* - E_1 \phi \ge k\,(E_0 \phi^* - E_0 \phi) = k\,(\alpha - E_0 \phi) \ge 0 . $$

Madde 1. $f_0$ altında $\{L = \infty\}$ olayının olasılığı 0'dır, bu yüzden $L(X)$ hemen hemen kesin olarak değerleri $[0, \infty)$ içinde olan bir rastgele değişkendir. $G(c) = P_0(L(X) > c)$ olsun. Bu fonksiyon artmayandır ve sağdan süreklidir, ayrıca $c \to \infty$ iken $G(c) \to 0$ olur. $k = \inf\{c \ge 0 : G(c) \le \alpha\}$ olsun. Sağdan süreklilikten $G(k) \le \alpha$ çıkar. $k > 0$ ise $c < k$ için $G(c) > \alpha$ olur, dolayısıyla $P_0(L(X) \ge k) = \lim_{c \uparrow k} G(c) \ge \alpha$ olur. $k = 0$ ise $P_0(L(X) \ge 0) = 1 \ge \alpha$ olur. İki durumda da $G(k) \le \alpha \le G(k) + P_0(L(X) = k)$ olur. Payda pozitifse $\gamma = \frac{\alpha - G(k)}{P_0(L(X) = k)}$, değilse $\gamma = 0$ alın. O zaman $E_0 \phi^* = G(k) + \gamma P_0(L(X) = k) = \alpha$ olur.
:::

::: lean thm:hyt-neyman-pearson
:::

Neyman ve Pearson sonucu 1933 tarihli makalelerinde, basit bir hipotezin testi için en iyi bölgeyi bulma yolu olarak ispatladı [@neyman1933]. Makale ona bir ad vermedi. Neyman ona 1938'de lemma demeye başladı ve **Neyman-Pearson lemması** (Neyman-Pearson lemma) adı 1945'e gelindiğinde basılı yayınlarda yer alıyordu [@miller2026n].

$\phi^*$ testi bir olabilirlik oranı testidir: alternatifin veriyi sıfır hipotezinden $k$'den büyük bir çarpanla daha iyi açıkladığı yerde reddeder. $\alpha$ büyüklüğünde olan ve $\alpha$ düzeyindeki testler arasında gücü en büyük olan teste, $\alpha$ düzeyinde en iyi test denir. Lemma, olabilirlik oranı testinin böyle bir test olduğunu söyler. @prop:hyt-no-two-sided-ump önermesinin ispatı daha fazlasını gösterir: her en iyi test, $\{L = k\}$ kümesinin dışında, olasılığı 0 olan bir küme farkıyla, $\phi^*$ ile aynıdır.

## Üç örnek

::: example ex:hyt-np-normal (Normal bir ortalama)
$X_1, \ldots, X_n$, $\mathcal N(\mu, 1)$ dağılımlı bağımsız değişkenler olsun; $\mu_1 > 0$ olmak üzere $\mu = 0$ hipotezini $\mu = \mu_1$ karşısında test edin. Oran şudur:
$$ L(x) = \prod_{i=1}^n \frac{e^{-(x_i - \mu_1)^2/2}}{e^{-x_i^2/2}} = \exp\Bigl(n \mu_1 \bar x - \frac{n \mu_1^2}{2}\Bigr) , $$
Bu, $\bar x$'in artan bir fonksiyonudur. Böylece bir $c$ için, ancak ve ancak $\bar x > c$ ise $L(x) > k$ olur ve $\alpha$ büyüklüğü $c = \frac{z_\alpha}{\sqrt n}$ değerini belirler. En iyi test, @prop:hyt-power-normal önermesindeki z testidir. $\mu_1$ değeri denklemden düşmüştür: aynı test her $\mu_1 > 0$ karşısında en iyidir.
:::

::: example ex:hyt-np-scale (Düzlemde iki normal dağılım)
$X = (X_1, X_2)$'nin koordinatları bağımsız ve $\mathcal N(0, \sigma^2)$ dağılımlı olsun; $\sigma = 1$ hipotezini $\sigma = 2$ karşısında test edin. $r^2 = x_1^2 + x_2^2$ ile şu bulunur:
$$ L(x) = \frac{\frac{1}{8\pi} e^{-r^2/8}}{\frac{1}{2\pi} e^{-r^2/2}} = \frac14 e^{3 r^2 / 8} , $$
Bu oran $r^2$ ile artar. $L$'nin düzey kümeleri orijin merkezli çemberlerdir ve en iyi test bir diskin dışında reddeder. $H_0$ altında $r^2$'nin dağılımı $\chi^2(2)$'dir ve $P(r^2 > c) = e^{-c/2}$ olur. 0.05 büyüklüğü $c = \chi^2_{2, 0.05} = 5.991$ verir, bu da yarıçapı 2.448 olan bir disktir. $H_1$ altında $\frac{r^2}{4}$'ün dağılımı $\chi^2(2)$'dir, bu yüzden güç $e^{-5.991/8} = 0.473$ olur. @fig:hyt-np-region bölgeyi çiziyor.
:::

::: figure fig:hyt-np-region {fig=p2-hyt-np-region width=0.6}
$(x_1, x_2)$ düzleminde @ex:hyt-np-scale. Kesikli çizgili çemberler $L$ olabilirlik oranının düzey kümeleridir. 0.05 büyüklüğündeki en iyi test, yarıçapı 2.45 olan gölgeli diskin içinde $\sigma = 1$'i kabul eder, dışında reddeder.
:::

::: example ex:hyt-np-binomial (Binom bir oran)
$X$, parametreleri 10 ve $p$ olan binom dağılımlı olsun; $p = \frac12$ hipotezini $p = 0.8$ karşısında test edin. $L(x) = \frac{0.8^x \, 0.2^{10-x}}{0.5^{10}}$ oranı $x$ ile artar, bu yüzden en iyi test büyük $x$ için reddeder. $P(X \ge c)$ büyüklükleri $c = 8$ için 0.0547, $c = 9$ için 0.0107'dir ve hiçbir $c$ değeri 0.05 vermez (@fig:hyt-randomized). Lemmanın 1. maddesi $k = L(8)$ alır, $X \ge 9$ için reddeder ve $X = 8$ olduğunda şu olasılıkla reddeder:
$$ \gamma = \frac{0.05 - 0.0107}{P(X = 8)} = \frac{0.0393}{0.04395} = 0.893 $$
Güç $P_{0.8}(X \ge 9) + \gamma P_{0.8}(X = 8) = 0.3758 + 0.893 \cdot 0.3020 = 0.646$ olur.
:::

::: figure fig:hyt-randomized {fig=p2-hyt-randomized width=1}
$n = 10$ ve $p = \frac12$ olan bir binom sayısı için, $c = 6, \ldots, 10$ değerlerinde testlerin $P(X \ge c)$ büyüklükleri. Noktalar arasındaki doğru parçaları, $X > c$ için reddeden ve $X = c$ için $\gamma$ olasılığıyla reddeden rastgeleleştirilmiş testlerin büyüklükleridir. 0.05 yüksekliğindeki kesikli çizgili doğru, $c = 9$ ile $c = 8$ arasındaki parçayla $\gamma = 0.893$ noktasında kesişir.
:::

::: pitfall pit:hyt-randomization (Uygulamada rastgeleleştirilmiş testler)
Az kişi, bir zar iyi geldi diye bir sıfır hipotezini reddeder ve aynı veriye sahip iki analizci ters kararlara varabilir. Uygulamada p-değerini bildirin ya da 0.0107 büyüklüğündeki rastgeleleştirilmemiş testi kullanın ve bunu belirtin. Rastgeleleştirilmiş test teorinin bir aracıdır: her $\alpha$ için en iyi testin var olmasını sağlar ve gücü, rastgeleleştirilmemiş testlerin gücü için bir üst sınırdır.
:::

::: check chk:hyt-neyman-pearson
1. $X$, $(0, 1)$ üzerinde $f_\theta(x) = \theta x^{\theta - 1}$ yoğunluğuna sahip olsun. Tek bir gözlemden, $\theta = 1$ hipotezinin $\theta = 2$ karşısında 0.05 büyüklüğündeki en iyi testini ve bu testin gücünü bulun.
2. @ex:hyt-np-binomial örneğinde, $X \ge 9$ olduğunda reddeden rastgeleleştirilmemiş testin büyüklüğü ve gücü nedir?
3. Lemmanın 2. maddesinin ispatı neden $k \ge 0$ olmasını gerektirir?
:::
