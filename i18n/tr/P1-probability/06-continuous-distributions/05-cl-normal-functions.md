---
title: Normal dağılımdan türeyen dağılımlar
source: content/P1-probability/06-continuous-distributions/05-cl-normal-functions.md
source_hash: "a56b9c88"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir oyuncu, bir tahtanın merkezine ok atıyor. Yatay ve dikey hatalar bağımsızdır ve belli bir birimde standart normal dağılıma sahiptir. Merkeze olan uzaklık $R = \sqrt{X^2 + Y^2}$ olsun. Bunun dağılımı nedir? Bu kısımda ki-kare, Cauchy ve log-normal dağılımları incelenir.

## Ki-kare dağılımı

$Z \sim \mathcal{N}(0, 1)$ olsun. Karesi $Z^2$ negatif değildir ve yoğunluğu şudur:
$$ f_{Z^2}(y) = \frac{1}{\sqrt{2\pi y}} \, e^{-y/2} , \qquad y > 0 , $$
Bu yoğunluk @ex:rv-square örneğindeki yöntemle bulunur (ispatı @exr:cl-normal-square alıştırması ister). Bir sabit çarpan farkıyla bu, $y^{1/2 - 1} e^{-y/2}$ ifadesidir. Yani şekil parametresi $\frac12$ ve hız parametresi $\frac12$ olan bir gama yoğunluğudur. $\Gamma(\frac12) = \sqrt\pi$ olduğundan (@ex:tech-gamma-half) sabitler de uyuşur. Bu tür karelerin toplamları bir sonraki aileyi verir.

::: definition def:cl-chi-squared (Ki-kare dağılımı)
$k \ge 1$ bir tam sayı olsun. $k$ serbestlik dereceli **ki-kare dağılımı** (chi-squared distribution), $\operatorname{Gamma}(\frac{k}{2}, \frac12)$ dağılımıdır. Yoğunluğu şudur:
$$ f(x) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \, x^{k/2 - 1} e^{-x/2} , \qquad x > 0 , $$
$x \le 0$ için de $f(x) = 0$'dır. Bunu $\chi^2(k)$ ile gösteririz.
:::

::: lean def:cl-chi-squared
:::

@thm:gamma-mean-variance gereğince $\chi^2(k)$ dağılımının beklenen değeri $\frac{k/2}{1/2} = k$, varyansı $\frac{k/2}{1/4} = 2k$'dır. $\chi^2(2)$ dağılımı $\operatorname{Gamma}(1, \frac12) = \operatorname{Exp}(\frac12)$ dağılımıdır. @fig:cl-chi-squared içindeki resim bazı $k$ değerleri için yoğunlukları gösterir. Bölüm 7, aynı hıza sahip bağımsız gama değişkenlerinin toplamının, şekil parametreleri toplanmış bir gama değişkeni olduğunu ispatlar. @exr:cl-normal-square alıştırmasıyla birlikte bu, aşağıdaki olguyu verir. Bu olguyu burada yalnızca örneklerde kullanırız.

$Z_1, \ldots, Z_k$ bağımsız ve standart normal ise $Z_1^2 + \cdots + Z_k^2 \sim \chi^2(k)$ olur.

@fig:cl-chi-squared içindeki (b) paneli, bu olguyu $k = 3$ için simülasyonla kontrol eder. Karl Pearson ki-kare dağılımını 1900'de, gözlenen ve öngörülen sayılar arasındaki uyumu ölçen niceliğin dağılımı olarak buldu [@pearson1900]. Bu nicelik, @sec:dl-rare-events kısmındaki $\sum (\text{gözlenen} - \text{öngörülen})^2 / \text{öngörülen}$ toplamıdır.

::: figure fig:cl-chi-squared {fig=p1-chi-squared width=1}
(a) $k = 1$, 2, 3 ve 6 serbestlik dereceleri için ki-kare yoğunlukları. $\chi^2(1)$ yoğunluğu 0'da sınırsızdır, $\chi^2(2)$ üstel dağılımdır ve $k \ge 3$ için tepe noktası $k - 2$'dedir. (b) Bağımsız standart normal $Z_i$ ile $Z_1^2 + Z_2^2 + Z_3^2$ için simüle edilmiş 20 000 değerin, alanı 1 olacak biçimde ölçeklenmiş histogramı. $\chi^2(3)$ yoğunluğu onun üzerinde durur.
:::

::: example ex:cl-dart (Çözümlü bir örnek: ok)
Bir okun $X$ ve $Y$ hataları bağımsızdır ve santimetre cinsinden $\mathcal{N}(0, 1)$ dağılımına sahiptir. Okun merkezden 2 cm'den uzağa düşme olasılığını ve ortanca uzaklığı bulun.

Uzaklığın karesi $R^2 = X^2 + Y^2 \sim \chi^2(2) = \operatorname{Exp}(\frac12)$ olur. Böylece $\mathbb{P}(R > 2) = \mathbb{P}(R^2 > 4) = e^{-4/2} = e^{-2} \approx 0.135$ bulunur. $R$'nin $m$ ortancası $\mathbb{P}(R^2 > m^2) = e^{-m^2/2} = \frac12$ eşitliğini sağlar, dolayısıyla $m = \sqrt{2 \ln 2} \approx 1.18$ cm olur.
:::

Örnek olmayan bir durum: $X \sim \mathcal{N}(1, 1)$ ise $X^2$ ki-kare dağılımına sahip değildir. Beklenen değeri $\mathbb{E}[X^2] = 1 + 1 = 2$'dir, oysa $\chi^2(1)$ dağılımının beklenen değeri 1'dir. Ki-kare dağılımı, ortalaması 0 ve varyansı 1 olan standart normal değişkenler ister.

## Cauchy dağılımı

Bir deniz feneri, düz bir kıyıdan $\gamma$ uzaklıkta, kıyının $x_0$ noktasının karşısında durur. Fenerin lambası döner ve rastgele bir anda, dikmeyle $\Theta$ açısı yapan bir yönde tek bir ışık gönderir. $\Theta$, $(-\frac\pi2, \frac\pi2)$ aralığında düzgün dağılmıştır. Işık kıyıya $x_0 + \gamma \tan \Theta$ noktasında çarpar. Bölüm 4, $\tan\Theta$ değişkeninin dağılımını standart Cauchy dağılımı olarak tanıtmıştı (@ex:exp-cauchy).

::: definition def:cauchy-law (Cauchy dağılımı)
$x_0 \in \mathbb{R}$ ve $\gamma > 0$ olsun. Bir $X$ rastgele değişkeninin yoğunluğu aşağıdaki fonksiyonsa $X$'in merkezi $x_0$ ve ölçeği $\gamma$ olan **Cauchy dağılımı** (Cauchy distribution) vardır denir:
$$ f(x) = \frac{\gamma}{\pi \big( \gamma^2 + (x - x_0)^2 \big)} , \qquad x \in \mathbb{R} . $$
Bunu $X \sim \operatorname{Cauchy}(x_0, \gamma)$ ile yazarız. $\operatorname{Cauchy}(0, 1)$ dağılımına standart Cauchy dağılımı denir.
:::

::: lean def:cauchy-law
:::

::: proposition prop:cl-cauchy-tangent (Deniz feneri)
$\Theta \sim \operatorname{Unif}(-\frac\pi2, \frac\pi2)$, $x_0 \in \mathbb{R}$ ve $\gamma > 0$ olsun. O zaman $x_0 + \gamma \tan\Theta \sim \operatorname{Cauchy}(x_0, \gamma)$ olur. $\operatorname{Cauchy}(x_0, \gamma)$ dağılımının dağılım fonksiyonu şudur:
$$ F(x) = \frac12 + \frac1\pi \arctan\Big( \frac{x - x_0}{\gamma} \Big) . $$
:::

::: proof
@thm:density-transform teoremini $I = (-\frac\pi2, \frac\pi2)$, $\Theta$'nın $I$ üzerindeki $\frac1\pi$ yoğunluğu ve $g(\theta) = x_0 + \gamma \tan\theta$ ile uygulayın. O zaman $g'(\theta) = \gamma / \cos^2\theta > 0$, $J = \mathbb{R}$ ve ters fonksiyon $h(x) = \arctan\big( (x - x_0)/\gamma \big)$ olur ve türevi şudur:
$$ h'(x) = \frac{1}{\gamma} \cdot \frac{1}{1 + (x - x_0)^2 / \gamma^2} = \frac{\gamma}{\gamma^2 + (x - x_0)^2} . $$
Böylece $g(\Theta)$'nın yoğunluğu $\frac1\pi h'(x)$ olur ve bu Cauchy yoğunluğudur. $h$ artan olduğundan $\mathbb{P}(g(\Theta) \le x) = \mathbb{P}(\Theta \le h(x)) = \big( h(x) + \frac\pi2 \big) / \pi$ olur ve bu, $F$ formülüdür.
:::

::: lean prop:cl-cauchy-tangent
:::

Cauchy yoğunluğu bir normal yoğunluğa benzer: simetriktir ve tek bir tepesi vardır (@fig:cl-cauchy-normal). Kuyrukları çok daha ağırdır. Standart Cauchy dağılımı için $\mathbb{P}(\lvert X \rvert > x) = 1 - \frac2\pi \arctan x$ olur ve bu, büyük $x$ için $\frac{2}{\pi x}$ gibi davranır. $x = 3$ noktasında bu değer 0.205'tir, standart normal dağılımda ise 0.0027'dir. Cauchy dağılımının beklenen değerinin olmamasının nedeni bu kuyruklardır (@ex:exp-cauchy). $x_0$ ortancası ve $x_0 \pm \gamma$ çeyrekleri vardır ve dağılımı, beklenen değer ile standart sapma yerine bunlar anlatır.

::: figure fig:cl-cauchy-normal {fig=p1-cauchy-normal width=1}
Standart Cauchy dağılımı ve standart normal dağılım. (a) Yoğunluklar: Cauchy tepesi daha alçaktır, $0.40$ yerine $\frac1\pi \approx 0.32$, ve kuyrukları daha yüksektir. (b) $\mathbb{P}(\lvert X \rvert > x)$ kuyrukları, logaritmik ölçekte. Normal kuyruk $x$'in her kuvvetinden hızlı düşer, Cauchy kuyruğu ise yalnızca $\frac{2}{\pi x}$ gibi düşer.
:::

Cauchy dağılımı normal değişkenlerden de doğar. $Z_1$ ve $Z_2$ bağımsız ve standart normal ise $Z_1 / Z_2$ standart Cauchy dağılımına sahiptir ve bunu Bölüm 7 ispatlar. Bölüm 7 ayrıca, $n$ bağımsız standart Cauchy değişkeninin ortalamasının yine standart Cauchy olduğunu gösterir.

## Log-normal dağılım, t ve F dağılımları

Pek çok pozitif nicelik, birçok çarpanın çarpımıdır: gelirler, birçok kırılmadan sonra parçacıkların boyutları, birçok gün sonra hisse senetlerinin fiyatları. Bunların logaritmaları toplamdır, bu yüzden çoğu zaman normal dağılıma yakındır. $X \sim \mathcal{N}(\mu, \sigma^2)$ ise $Y = e^X$ log-normal dağılıma sahiptir. @thm:density-transform teoremini $g = \exp$ ve $h = \ln$ ile uygularsak yoğunluğunu şöyle buluruz:
$$ f_Y(y) = \frac{1}{y \sigma \sqrt{2\pi}} \exp\Big( -\frac{(\ln y - \mu)^2}{2\sigma^2} \Big) , \qquad y > 0 . $$
Ortancası $e^\mu$, beklenen değeri ise daha büyük olan $e^{\mu + \sigma^2/2}$'dir (@exr:cl-lognormal). Sağdaki uzun kuyruk, gelirlerde olduğu gibi, beklenen değeri ortancanın üstüne çeker.

Student'ın t dağılımı ve F dağılımı da normal ve ki-kare değişkenlerden kurulur ve bir istatistik dersi bunları testlerde kullanır. William Gosset t dağılımını 1908'de buldu ve Student adıyla yayımladı [@student1908].

::: pitfall pit:cl-chi-squared-conditions (Kareler toplamı ne zaman ki-kare değildir)
$\chi^2(k)$ dağılımı, $k$ bağımsız standart normal değişkenin kareler toplamının dağılımıdır. Değişkenlerin ortalamaları ya da varyansları başkaysa ya da birbirine bağlıysa, kareler toplamı başka bir dağılıma sahiptir. Örneğin $(2Z)^2 = 4Z^2$ ifadesinin beklenen değeri 1 değil, 4'tür. Bağımlılık da önemlidir: $Z^2 + Z^2 = 2Z^2$ ifadesinin varyansı 8'dir, oysa $\chi^2(2)$ dağılımının varyansı 4'tür.
:::

::: check chk:cl-normal-functions
1. $V \sim \chi^2(4)$ olsun. $\mathbb{E}[V]$, $\operatorname{Var}(V)$ ve $\mathbb{P}(V > 4)$ değerlerini bulun. $\Gamma(2) = 1$ olduğunu kullanın.
2. $\operatorname{Cauchy}(1, 2)$ dağılımının çeyreklerini ve bu dağılım için $\mathbb{P}(X > 3)$ olasılığını bulun.
3. $Y$, $\mu = 0$ ve $\sigma = 1$ olan log-normal bir değişken olsun. $\mathbb{P}(Y \le 1)$ ve $\mathbb{P}(Y > e^2)$ değerlerini bulun.
:::
