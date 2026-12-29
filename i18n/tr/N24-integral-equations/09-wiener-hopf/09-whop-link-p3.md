---
title: "Bağlantı: rastgele yürüyüşler"
source: content/N24-integral-equations/09-wiener-hopf/09-whop-link-p3.md
source_hash: "9b489084"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bu bölümün çarpanlarını P3'teki rastgele yürüyüşlere bağlar. Sonraki hiçbir şey ona dayanmaz.

## Başlangıcın üstüne ilk çıkış anı {#sec:whop-link-walk link=P3}

$X_1, X_2, \dots$, yoğunlukları aynı $f$ olan bağımsız gerçek rastgele değişkenler olsun. $S_n = X_1 + \cdots + X_n$ rastgele yürüyüşü $S_0 = 0$'dan başlar. [[characteristic-function|Karakteristik fonksiyonu]] $\varphi = \hat f$ ile $\mathbb{E}[e^{i\omega S_n}] = \varphi(\omega)^n$'dir. Bizim gösterimimizde $\varphi$, yoğunluğun @eq:whop-transform dönüşümüdür ve üsteki işaret P3'teki ile aynıdır (@def:chf-characteristic).

$N$, $S_n > 0$ olan ilk $n \ge 1$ olsun, böyle bir $n$ yoksa $N = \infty$ olsun. Yürüyüş başlangıcının üstüne ilk kez hangi anda çıkar ve o zaman ne kadar yüksektedir? Şu fonksiyon
$$ \alpha(\omega) = \mathbb{E} \big[ \zeta^N e^{i\omega S_N} ; \, N < \infty \big] , \qquad 0 < \zeta < 1 , $$ {#eq:whop-walk}
iki sorunun da cevabını içerir. Burada $\mathbb{E}[Y; A]$, $Y$'nin $A$ olayı üzerindeki, dışarıda 0 alınarak hesaplanan ortalamasıdır. Yürüyüşün, @sec:whop-opening kısmındaki gibi, her adımda $1 - \zeta$ olasılıkla durduğunu düşünebiliriz.

::: proposition prop:whop-walk (Bir rastgele yürüyüşün çarpanları) {lean="none: rests on thm:whop-factorization"}
$0 < \zeta < 1$ için $\sigma = 1 - \zeta\varphi$ sembolünün dolanım sayısı 0'dır ve çarpanları şunlardır:
$$ \sigma_+(\omega) = 1 - \alpha(\omega) , \qquad \frac{1}{\sigma_-(\omega)} = \sum_{n=0}^\infty \zeta^n \, \mathbb{E} \big[ e^{i\omega S_n} ; \, N > n \big] . $$ {#eq:whop-walk-factors}
Ayrıca
$$ 1 - \mathbb{E} \big[ \zeta^N e^{i\omega S_N} ; \, N < \infty \big] = \exp \Big( {-\sum_{n=1}^\infty \frac{\zeta^n}{n} \, \mathbb{E} \big[ e^{i\omega S_n} ; \, S_n > 0 \big]} \Big) . $$ {#eq:whop-spitzer}
:::

::: proof
$|\zeta\varphi| \le \zeta < 1$ olduğundan $\sigma$'nın değerleri, merkezi 1 olan ve 0'ı içermeyen bir disktedir. Demek ki $\kappa = 0$'dır ve $\sigma = \sigma_- \sigma_+$ çarpanlara ayırması vardır. $Q(\omega)$, @eq:whop-walk-factors içindeki toplam olsun. $X_{n+1}$ adımı $S_1, \dots, S_n$'den bağımsızdır ve $N > n$ olayı yalnızca bunlara bağlıdır. Demek ki
$$ \zeta\varphi(\omega) \, \zeta^n \, \mathbb{E} \big[ e^{i\omega S_n} ; N > n \big] = \zeta^{n+1} \, \mathbb{E} \big[ e^{i\omega S_{n+1}} ; N > n \big] , $$
ve bu, $N = n + 1$ olan parça ile $N > n + 1$ olan parçanın toplamıdır:
$$ \zeta^{n+1} \, \mathbb{E} \big[ e^{i\omega S_{n+1}} ; N = n + 1 \big] + \zeta^{n+1} \, \mathbb{E} \big[ e^{i\omega S_{n+1}} ; N > n + 1 \big] . $$
$n \ge 0$ üzerinden toplam $\zeta\varphi Q = \alpha + Q - 1$, yani $\sigma Q = 1 - \alpha$'dır.

$N = n$ için $S_n$ değeri pozitiftir ve bu olay üzerindeki dağılımının bir yoğunluğu vardır. Demek ki $\alpha$, $(0, \infty)$ üzerinde integrallenebilir ve integrali en çok $\zeta$ olan bir fonksiyonun dönüşümüdür. Buradan $1 - \alpha \in \mathcal{W}_+$'dır. $N > n$ için $S_n \le 0$'dır, dolayısıyla $Q \in \mathcal{W}_-$'dir ve limiti 1'dir. $\sigma Q = 1 - \alpha$'dan $\sigma_- Q = \frac{1 - \alpha}{\sigma_+}$ elde ederiz. Sol taraf $\mathcal{W}_-$'dedir, sağ taraf $\mathcal{W}_+$'dadır, dolayısıyla ikisi de sabittir ve sabit 1'dir. Bu, @eq:whop-walk-factors eşitliğidir.

Son formül için logaritmayı kullanırız. $\ell = -\sum_{n \ge 1} \frac1n (\zeta\varphi)^n$ serisi $\mathcal{W}$'de yakınsar ve $e^\ell = \sigma$'dır. @thm:whop-factorization teoreminin ispatındaki gibi $\sigma_+$, $\ell$'nin $(0, \infty)$ üzerindeki parçasının üstelidir. $\varphi^n$ fonksiyonu $S_n$'nin yoğunluğunun dönüşümüdür. Demek ki onun $(0, \infty)$ üzerindeki parçasının dönüşümü $\mathbb{E}[e^{i\omega S_n}; S_n > 0]$'dır.
:::

@eq:whop-spitzer formülü Spitzer'in bir özdeşliğidir [@spitzer1956; @feller1971]. Sol taraf 0'ın üstüne *ilk* çıkış anını sorar ve bu, bütün yol hakkında bir sorudur. Sağ taraf ise her bir $n$ için yalnızca $S_n$'nin dağılımını gerektirir.

## Yoğunluğa bağlı olmayan bir dağılım {#sec:whop-link-symmetric}

$f$ yoğunluğu çift olsun. O zaman her $n$ için $\mathbb{P}(S_n > 0) = \frac12$'dir. @eq:whop-spitzer içinde $\omega = 0$ koyarız. Üs $-\frac12 \sum \frac{\zeta^n}{n} = \frac12 \log(1 - \zeta)$'dır, dolayısıyla
$$ \mathbb{E}[\zeta^N; \, N < \infty] = 1 - \sqrt{1 - \zeta} = \frac\zeta2 + \frac{\zeta^2}{8} + \frac{\zeta^3}{16} + \frac{5\zeta^4}{128} + \cdots $$
Demek ki *her* çift yoğunluk için $\mathbb{P}(N = 1) = \frac12$, $\mathbb{P}(N = 2) = \frac18$ ve $\mathbb{P}(N = 3) = \frac1{16}$'dır. $\zeta \to 1$ için $\mathbb{P}(N < \infty) = 1$ elde ederiz. $1 - \sqrt{1 - \zeta}$'nın türevi sınırlı değildir, dolayısıyla $N$'nin ortalaması sonsuzdur.

Bu, @sec:whop-opening kısmındaki kenar değerini bir kez daha açıklar. Oradaki parçacık $x = 0$'da başlar ve $\zeta = \frac34$ olasılıkla devam eder. Ziyaretlerinin ortalama sayısı $\sum_n \zeta^n \, \mathbb{P}(S_1, \dots, S_n > 0)$'dır. Simetri gereğince bu $\sum_n \zeta^n \, \mathbb{P}(N > n) = \frac{1}{\sigma_-(0)}$'dır ve
$$ \frac{1}{\sigma_-(0)} = \frac{1 - \mathbb{E}[\zeta^N; \, N < \infty]}{1 - \zeta} = \frac{1}{\sqrt{1 - \zeta}} = 2 . $$
Sıçramaların yoğunluğu herhangi bir çift yoğunluk olabilir. İki dağılımın her biri için 300 000 parçacıkla yapılan bir denemede ziyaretlerin ortalama sayısı $\frac12 e^{-|t|}$ yoğunluğu için 1.9951, normal sıçramalar için 1.9965 oldu. Bu ortalamaların standart hatası yaklaşık 0.004'tür.

Milne denklemi bu resmin $\zeta = 1$ durumudur. $x$ derinliğinde başlayan ve bir soğurulmadan ötekine giden bir ışık parçacığı, yoğunluğu $\frac12 E_1(|x|)$ olan bir rastgele yürüyüş yapar. Yıldızdan 1 olasılıkla ayrılır, ama adımlarının ortalama sayısı sonsuzdur. Yarı doğrunun denklemi ile rastgele yürüyüşler arasındaki bağıntı, Spitzer'in bir makalesinin konusudur [@spitzer1957].
