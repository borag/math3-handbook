---
title: "Çözümler"
source: content/C5-data-analysis/08-mixture-models/solutions.md
source_hash: "88a668e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gmm-opening
1. Uzun çeşidin ağırlığı 0.6924'tür, yani püskürmelerin yaklaşık $\%69$'u.
2. Normal bir yoğunluğun tek bir tümseği vardır ve o da beklenen değerindedir. 72.31 olan ortalama, bekleme sürelerinin iki tümseği arasındaki çukurdadır; oraya az sayıda bekleme süresi düşer ve eğri iki tümsekte de fazla alçaktır.
3. Hayır. Uzun çeşidin yoğunluğu da 54'te pozitiftir. Sorumluluk $0.3076 f(54; 54.20, 4.95^2) / f(54) = 0.997$'dir; 1'e yakındır ama 1'den küçüktür.
:::

::: answer chk:gmm-mixtures
1. $d = 2 + 3 \cdot 2 + 3 \cdot 3 = 17$.
2. İç toplamın bütün terimleri en az 0'dır, dolayısıyla toplam, bunların herhangi biri kadar ya da ondan büyüktür ve logaritma artandır.
3. Yoğunluk $x = \mu_j$'de en büyüktür; orada $(2\pi)^{-1} \det(\varepsilon I)^{-1/2} = (2\pi\varepsilon)^{-1}$'e eşittir. Demek ki parça en çok $1 / (4\pi\varepsilon)$'dur.
:::

::: answer chk:gmm-em
1. $\mathcal{Z}$'nin $2^{299}$ elemanı vardır ve E adımı $299 \cdot 2 = 598$ sorumluluk hesaplar.
2. Gibbs eşitsizliği (@thm:mle-gibbs): Kullback-Leibler ıraksaması en az 0'dır.
3. @prop:gmm-elbo önermesindeki eşitlik durumu gereğince $F(q, \theta_t) = \ell(\theta_t)$'dir.
:::

::: answer chk:gmm-gaussian
1. $N_1 = 1 + 0.5 + 0 = 1.5$ ve $\hat\mu_1 = (1 \cdot 0 + 0.5 \cdot 2 + 0 \cdot 4) / 1.5 = \frac23$.
2. Bütün bileşenlerden uzak bir nokta için her $a_{ij}$ mutlak değeri büyük bir negatif sayıdır ve $e^{a_{ij}}$ 0'a yuvarlanır; dolayısıyla toplamın logaritması $-\infty$ olurdu. En büyük $a_{ij}$ dışarı alındığında en büyük terim $e^0 = 1$'dir ve toplam 1 ile $k$ arasındadır.
3. $B = S^{1/2} \Sigma^{-1} S^{1/2}$; bu, $\Sigma = S$ olduğunda $I$'dır.
:::

::: answer chk:gmm-hard
1. $\gamma_{i1} = e^{-1/2} / (e^{-1/2} + e^{-3/2}) = 1 / (1 + e^{-1}) = 0.731$.
2. Noktanın tek bir en yakın merkezi olmalıdır. Eşitlik varsa iki sorumluluğun her biri $\frac12$'ye yakınsar.
3. k-ortalamalar her kuşa tek bir etiket verir ve bir olasılık modeli yoktur. Merkezlere olan uzaklıklar, her kümenin ne kadar olası olduğunu söylemez.
:::

::: answer chk:gmm-convergence
1. $k$ bileşenli bir uyum, ağırlığı 0 olan bir bileşen eklenerek, $k + 1$ bileşenli bir uyumdur da. Demek ki daha büyük aile üzerindeki en büyük olabilirlik en az o kadar büyüktür.
2. $\frac12 \log 221 = 2.70$'ten fazla.
3. Bileşenlerin örtüştüğünü ve olabilirliğin bir yönde düz olduğunu, dolayısıyla parametrelerin kötü belirlendiğini düşündürür.
:::

::: answer chk:gmm-missing
1. $x_i$'lerin hepsi gözlenmiştir, dolayısıyla her M adımı aynı sayıların ortalamasını ve varyansını hesaplar.
2. EM, limitte $m \tau^2 = 6 \cdot 373.25 = 2239.5$ ekler, çünkü $E(y_i^2 \mid x_i) = \hat y_i^2 + \tau^2$'dir: bir doldurma, yayılımı $\tau^2$ olan bir tahmindir.
3. Doğru yakınsadıktan sonra $m / n = 0.4$ katına.
:::

## Alıştırmalar

::: solution exr:gmm-resp-hand
İki normal yoğunluğun sabiti ortaktır, dolayısıyla
$$ \gamma_1(x) = \frac{e^{-x^2/2}}{e^{-x^2/2} + e^{-(x - 2)^2/2}} = \frac{1}{1 + e^{(x^2 - (x - 2)^2)/2}} = \frac{1}{1 + e^{2x - 2}} . $$
$x = 1.5$'te bu $1 / (1 + e) = 0.269$'dur ve $\gamma_2 = 0.731$'dir.
:::

::: solution exr:gmm-density-hand
Standart normal yoğunluk için $\varphi(1) = 0.24197$ ile, ikinci bileşenin 1'deki yoğunluğu $\frac12 \varphi\big(\frac{1 - 3}{2}\big) = 0.12099$'dur. Demek ki $f(1) = 0.3 \cdot 0.24197 + 0.7 \cdot 0.12099 = 0.07259 + 0.08469 = 0.1573$'tür. Beklenen değeri daha uzak olduğu hâlde, sorumluluğu daha büyük olan ikinci bileşendir, $0.08469 / 0.1573 = 0.538$, çünkü ağırlığı ve yayılımı daha büyüktür.
:::

::: solution exr:gmm-params-hand
Dördünde de $k - 1$ ağırlık ve $kp$ ortalama parametresi vardır. Kovaryanslar (a) $kp(p+1)/2$, (b) $kp$, (c) $k$ ve (d) $p(p+1)/2$ ekler. $k = 3$ ve $p = 4$ için toplamlar 44, 26, 17 ve 24'tür.
:::

::: solution exr:gmm-one-normal-bounded
1. $k = 1$ iken her sorumluluk 1'dir, dolayısıyla $Q(\theta \mid \theta') = \ell(\theta)$'dır ve @thm:gmm-m-step, $\ell$'nin $\mu = \bar x$ ve $\Sigma = S$'de en büyük olduğunu söyler. Orada kuadratik formların toplamı $\sum_i (x_i - \bar x)^{\mathsf T} S^{-1} (x_i - \bar x) = n \operatorname{tr}(S^{-1} S) = np$'dir, dolayısıyla $\ell = -\frac n2 \log\det(2\pi S) - \frac{np}{2}$ olur.
2. $\lVert v \rVert = 1$ olmak üzere bütün noktalar $v^{\mathsf T} x_i = c$'yi sağlasın. $\mu = \bar x$ ve $\Sigma_s = (I - v v^{\mathsf T}) + s^2 v v^{\mathsf T}$ alın. O zaman $\det\Sigma_s = s^2$ ve $\Sigma_s^{-1} = (I - v v^{\mathsf T}) + s^{-2} v v^{\mathsf T}$ olur. $v^{\mathsf T}(x_i - \bar x) = 0$ olduğundan kuadratik formlar $s$'ye bağlı değildir ve $s \to 0$ iken $\ell = c' - n \log s \to \infty$ olur.
:::

::: solution exr:gmm-elbo-kl
Burada $F(q, \theta) = E \log Y$'dir ve
$$ E \, Y = \sum_{z} q(z) \frac{f(x, z; \theta)}{q(z)} = f(x; \theta) . $$
Logaritma içbükeydir, dolayısıyla Jensen eşitsizliği $E \log Y \le \log E \, Y = \ell(\theta)$ verir. Eşitlik durumu için bu yol, Jensen eşitsizliğinin @exr:exp-jensen-cases alıştırmasının 3. maddesindeki kesin biçimini gerektirir: kesin içbükey bir fonksiyon için eşitlik yalnızca $Y$ sabit olduğunda sağlanır. O zaman bütün $z$'ler için $f(x, z; \theta) = c \, q(z)$ olur, $z$ üzerinden toplamak $c = f(x; \theta)$ verir ve $q = f(\cdot \mid x; \theta)$ elde edilir.
:::

::: solution exr:gmm-label-switching
1. Her $\pi$ için $\pi f(x; \mu, \sigma^2) + (1 - \pi) f(x; \mu, \sigma^2) = f(x; \mu, \sigma^2)$'dir. Demek ki parametrelerin bütün bir doğru parçası aynı yoğunluğu verir ve model orada, bileşenlerin sırası farkıyla bile, tanımlanabilir değildir. Veri böyle bir noktada $\pi$'yi kestiremez.
2. Ortalamanın ağırlıkları $\frac12, \frac12$, iki beklenen değeri de $\frac12(\mu_1 + \mu_2)$ ve iki varyansı da $\frac12(\sigma_1^2 + \sigma_2^2)$'dir. İki bileşeni eşittir, dolayısıyla tek bir normal dağılımdır. Bekleme süreleri için bu $\mathcal{N}(67.28, 40.44)$'tür ve tek tümseği verinin çukurundadır. $\theta$ ve $\theta^\sigma$'yı döndüren çalıştırmalar aynı uyumu betimler; dolayısıyla herhangi bir ortalamadan önce bileşenler, örneğin beklenen değerler sıralanarak, eşleştirilmelidir.
:::

::: solution exr:gmm-weights-lagrange
$L = \sum_j N_j \log \pi_j - \lambda (\sum_j \pi_j - 1)$ koyun. O zaman $\partial L / \partial \pi_j = N_j / \pi_j - \lambda = 0$, $\pi_j = N_j / \lambda$ verir ve kısıt $\lambda = \sum_j N_j = n$ verir. Demek ki $\pi_j = N_j / n > 0$'dır ve $\pi_j \ge 0$ kısıtları sağlanır. Lagrange koşulu yalnızca bir kritik nokta verir. Burada bu nokta bir maksimumdur, çünkü $\sum_j N_j \log \pi_j$, ağırlıkların dışbükey kümesi üzerinde [[concave-function|içbükey bir fonksiyon]]dur. $\log u \le u - 1$ ile yapılan ispat $\hat\pi$'yi öteki her noktayla doğrudan karşılaştırır, dolayısıyla ne türev ne de ikinci mertebeden bir kontrol gerektirir.
:::

::: solution exr:gmm-fisher
1. $\nabla \ell(\theta') = \sum_z \nabla_\theta f(x, z; \theta') / f(x; \theta')$; bu, türevlerin sonlu bir toplamıdır. $Q(\cdot \mid \theta')$'nün $\theta'$'deki gradyanı
$$ \sum_z f(z \mid x; \theta') \frac{\nabla_\theta f(x, z; \theta')}{f(x, z; \theta')} = \sum_z \frac{\nabla_\theta f(x, z; \theta')}{f(x; \theta')} , $$
yani aynı toplamdır.
2. İçteki bir maksimum noktasında $Q(\cdot \mid \theta')$'nün gradyanı 0'dır, dolayısıyla madde 1 gereğince $\nabla \ell(\theta') = 0$ olur.
3. Madde 1 gereğince adım $\theta_{t+1} = \theta_t + s \nabla \ell(\theta_t)$'dir, yani $\ell$ üzerinde gradyan çıkışıdır.
:::

::: solution exr:gmm-m-step-calculus
1. $P = \Sigma^{-1}$ ile $Q_j$'nin $\mu$ ve $P$'ye bağlı parçası $\frac12 \sum_i \gamma_{ij} \big( \log\det P - (x_i - \mu)^{\mathsf T} P (x_i - \mu) \big)$'dir. $\mu$'ye göre gradyan $\sum_i \gamma_{ij} P (x_i - \mu)$'dür; bu, $\mu = \hat\mu_j$'de 0'dır. $\partial \log\det P / \partial P = P^{-1}$ ve $\partial \operatorname{tr}(P A) / \partial P = A$ ile, $P$'ye göre gradyan $\frac12 \big( N_j P^{-1} - \sum_i \gamma_{ij} (x_i - \mu)(x_i - \mu)^{\mathsf T} \big)$'dir; bu, $P^{-1} = \hat\Sigma_j$'de 0'dır. Ağırlıklar @exr:gmm-weights-lagrange alıştırmasından çıkar.
2. $\phi(P) = -\log\det P + \operatorname{tr}(P S)$ yazın. Bir $P + tA$ doğrusu boyunca $-\log\det(P + tA) = -\log\det P - \sum_l \log(1 + t \nu_l)$'dir; burada $\nu_l$'ler $P^{-1/2} A P^{-1/2}$'nin özdeğerleridir ve bu, $t$'ye göre dışbükeydir. Demek ki $\phi$ dışbükeydir ve kümedeki herhangi $P^*$ ve $P$ için $\phi(P) \ge \phi(P^*) + \operatorname{tr}\big( \nabla\phi(P^*) (P - P^*) \big)$ olur. $P^* = \Sigma_\varepsilon^{-1}$ alın. O zaman $K = U \operatorname{diag}(\max(\lambda_l, \varepsilon) - \lambda_l) U^{\mathsf T}$ ile $\nabla\phi(P^*) = S - \Sigma_\varepsilon = -K$'dir ve $K$ pozitif yarı tanımlıdır. $K$'nin her köşegen elemanı, $\max(\lambda_l, \varepsilon) = \varepsilon$ olmadıkça 0'dır, dolayısıyla $K (P^* - \varepsilon^{-1} I) = 0$ olur. Buradan
$$ \phi(P) - \phi(P^*) \ge \operatorname{tr}\big( K (P^* - P) \big) = \operatorname{tr}\big( K (\varepsilon^{-1} I - P) \big) \ge 0 , $$
çıkar, çünkü iki pozitif yarı tanımlı matrisin çarpımının izi en az 0'dır ve kümedeki her $P$ için $\varepsilon^{-1} I - P$ pozitif yarı tanımlıdır. $g(\Sigma) = \phi(\Sigma^{-1})$ olduğundan $\Sigma_\varepsilon$ matrisi küme üzerinde $g$'yi minimize eder.
:::

::: solution exr:gmm-hard-unequal
1. $\gamma_{ij}$'nin payını ve paydasını $\pi_c \exp(-d_{ic} / (2\sigma^2))$'ye bölün. $l \ne c$ olan her terim $(\pi_l / \pi_c) \exp(-(d_{il} - d_{ic}) / (2\sigma^2))$ olur; sabit bir çarpan limiti değiştirmediğinden bu yine 0'a yakınsar.
2. $\pi_1 e^{-\lVert x - \mu_1 \rVert^2 / (2\sigma^2)} = \pi_2 e^{-\lVert x - \mu_2 \rVert^2 / (2\sigma^2)}$, yani $\lVert x - \mu_1 \rVert^2 - \lVert x - \mu_2 \rVert^2 = 2\sigma^2 \log(\pi_1 / \pi_2)$ olduğunda $\gamma_1(x) = \frac12$'dir. $c = \frac12(\mu_1 + \mu_2)$ orta noktasıyla sol taraf $2 (x - c)^{\mathsf T} (\mu_2 - \mu_1)$'dir. Demek ki küme, $u$ $\mu_1$'den $\mu_2$'ye doğru birim vektör olmak üzere, $(x - c)^{\mathsf T} u = \sigma^2 \log(\pi_1 / \pi_2) / \lVert \mu_2 - \mu_1 \rVert$ hiperdüzlemidir. $\pi_1 > \pi_2$ olduğunda $\mu_2$'ye doğru kayar, yani daha ağır bileşen daha çok yer alır. Kayma $\sigma$ ile birlikte 0'a yakınsar.
:::

::: solution exr:gmm-missing-factor
1. $i \in \mathcal{M}$ için gözlenen yoğunluk $\int f(x_i) f(y \mid x_i) \, dy = f(x_i)$'dir. Demek ki olabilirlik $\prod_i f(x_i; \mu_x, \sigma_{xx}) \prod_{i \in O} f(y_i \mid x_i; \alpha, \beta, \tau^2)$'dir. $(\mu_x, \sigma_{xx}, \alpha, \beta, \tau^2)$'den beş momente, $\mu_y = \alpha + \beta \mu_x$, $\sigma_{xy} = \beta \sigma_{xx}$ ve $\sigma_{yy} = \tau^2 + \beta^2 \sigma_{xx}$ ile giden dönüşüm birebirdir ve iki çarpanın ortak parametresi yoktur. Birinci çarpan normal bir örneklemdir ve $\bar x$ ile $\frac1n \sum_i d_i^2$ onu maksimize eder. İkincisi $O$'nun $n - m$ indisi üzerinde normal bir doğrusal modeldir ve onu en küçük kareler doğrusu ile $\tau^2 = \mathrm{RSS}_O / (n - m)$ maksimize eder.
2. Bunlar @thm:gmm-missing-normal teoremindeki limitin değerleridir, dolayısıyla EM en çok olabilirlik kestirimine yakınsar.
3. $\hat\mu_y = 104.19$ ve korelasyon $\hat\sigma_{xy} / (\hat\sigma_{xx} \hat\sigma_{yy})^{1/2} = 0.8639$'dur.
:::

::: solution exr:gmm-dlr-rate
$M(\theta')$, $Q(\cdot \mid \theta')$'yü maksimize ettiğinden, $\theta^*$'a yakın $\theta'$ için $\nabla_1 Q(M(\theta'), \theta') = 0$'dır; burada $\nabla_1$ birinci değişkene göre gradyandır. $M(\theta^*) = \theta^*$ ile $\theta^*$'da türev alın: $\nabla_{11} Q \, J + \nabla_{12} Q = 0$, dolayısıyla $J = I_c^{-1} \nabla_{12} Q(\theta^* \mid \theta^*)$ olur. @thm:gmm-em-ascent ispatındaki gibi $Q(\theta \mid \theta') = \ell(\theta) + H(\theta \mid \theta')$ yazın. O zaman $\nabla_{12} Q = \nabla_{12} H$'dir. $Q$ yerine $H$ konan @exr:gmm-fisher gereğince bütün $\theta'$'ler için $\nabla_1 H(\theta' \mid \theta') = \sum_z \nabla_\theta f(z \mid x; \theta') = 0$'dır ve bu özdeşliğin türevi $(\theta^*, \theta^*)$'da $\nabla_{11} H + \nabla_{12} H = 0$ verir. Demek ki $I_m = -\nabla_{11} H(\theta^* \mid \theta^*)$ ile $\nabla_{12} Q = I_m$'dir; Gibbs eşitsizliği gereğince $H(\cdot \mid \theta^*)$ $\theta^*$'da en büyük olduğundan $I_m$ pozitif yarı tanımlıdır. Ayrıca $I_c = I_o + I_m$'dir. Dolayısıyla $J = I_c^{-1} I_m = I - I_c^{-1} I_o$ olur. $J$ matrisinin özdeğerleri, simetrik $I_c^{-1/2} I_m I_c^{-1/2} = I - I_c^{-1/2} I_o I_c^{-1/2}$ matrisininkilerle aynıdır. Birinci biçim pozitif yarı tanımlıdır, dolayısıyla özdeğerler en az 0'dır. İkinci biçim $I$ eksi pozitif tanımlı bir matristir, dolayısıyla özdeğerler 1'den küçüktür. $I_m$ matrisi, veri verildiğinde örtük değişkenlerin Fisher bilgisidir: tam bir örneklemin ekleyeceği bilgi.
:::

::: solution exr:gmm-wu
M adımının her $\theta_t$'de bir maksimum noktası vardır, dolayısıyla dizi vardır. @thm:gmm-em-ascent gereğince bütün $\theta_t$'ler kompakt $K = \{\ell \ge \ell(\theta_0)\}$ kümesindedir ve $\ell(\theta_t)$ artarak bir $\ell^*$ limitine yakınsar; $\ell$, $K$ üzerinde sürekli olduğundan bu limit sonludur. $\theta_{t_s} \to \bar\theta$ olsun. Bir alt diziye daha geçerek $K$ içinde $\theta_{t_s + 1} \to \tilde\theta$ olur. Her $\theta$ için $Q(\theta_{t_s + 1} \mid \theta_{t_s}) \ge Q(\theta \mid \theta_{t_s})$'dir ve süreklilik $Q(\tilde\theta \mid \bar\theta) \ge Q(\theta \mid \bar\theta)$ verir: M adımı dönüşümü kapalıdır. Süreklilik gereğince $\ell(\tilde\theta) = \ell(\bar\theta) = \ell^*$'dır. @thm:gmm-em-ascent teoremini $\bar\theta$'dan $\tilde\theta$'ya giden adıma uygulayın: $0 = \ell(\tilde\theta) - \ell(\bar\theta) \ge Q(\tilde\theta \mid \bar\theta) - Q(\bar\theta \mid \bar\theta) \ge 0$. Demek ki $\bar\theta$ da $Q(\cdot \mid \bar\theta)$'yı maksimize eder. $\Theta$ açık ve $f(x, z; \theta)$, $\theta$'ya göre türevlenebilir olduğundan @exr:gmm-fisher alıştırmasının 2. maddesi, $\bar\theta$'nın $\ell$'nin $\ell(\bar\theta) = \ell^*$ olan bir kritik noktası olduğunu gösterir.
:::

::: solution exr:gmm-bic-faithful
Program, @sec:gmm-convergence kısmındaki tablonun değerlerini yazdırır. $k = 3$ için ağırlıklar ve ortalamalar, ortalama bekleme süresine göre sıralı olarak, $(55.18, 4.56)$'da 0.362, $(79.19, 3.84)$'te 0.324 ve $(84.49, 1.89)$'da 0.314'tür. $k = 4$ için $(52.10, 4.52)$'de 0.240, $(72.48, 4.40)$'ta 0.327, $(79.50, 2.98)$'de 0.133 ve $(84.63, 1.89)$'da 0.300'dür. $k = 2$'de bekleme süresi yönünde geniş olan uzun püskürmeler bileşeni, kısa bekleme sürelerinden sonraki ve uzun bekleme sürelerinden sonraki püskürmelere bölünür. Kısa püskürmeler bir arada kalır.
:::

::: solution exr:gmm-waits-bic
Log-olabilirlikler $-1210.49$, $-1157.54$, $-1156.28$ ve $-1150.34$, BIC değerleri 2432.38, 2343.59, 2358.17 ve 2363.39'dur; dolayısıyla BIC'i en küçük olan $k = 2$'dir. $k = 4$'te kural 20 çalıştırmanın 3'ünü atar. Her biri $\ell = -1141.51$'de biter; ağırlıkları 0.0636, 0.2594, 0.6736 ve 0.0033, ortalamaları 49.52, 55.96, 80.59 ve 108.00'dir. Varyanslar 1.04, 27.27, 48.06 ve $10^{-6}$'dır. Son bileşen, bir kez görülen en uzun bekleme süresinin, 108 dakikanın, üzerinde durur. Ağırlığı $1/299 < 2/299$'dur ve varyansı alt eşiktedir: bu, @thm:gmm-unbounded teoreminin 1. maddesindeki sivri tepedir. BIC'i 2345.72'dir. $10^{-7}$ alt eşiğiyle varyans $10^{-7}$'ye düşer. Sivri tepe tek bir nokta tutar ve bir özdeğeri vardır, dolayısıyla $\ell$ $\frac12 \log 10 = 1.15$ yükselir ve BIC $\log 10 = 2.30$ düşerek 2343.41'e iner; bu, $k = 2$'nin değerinin altındadır. Kural olmasaydı $k$'nin seçimi alt eşiğe bağlı olurdu.
:::

::: solution exr:gmm-penguins-doubt
Ölçümleri tam olan 342 kuşu, veri dosyasındaki sırayla, 0'dan başlayarak numaralandırın. 72 ve 130 numaralı kuşlar Adelie'dir; en büyük sorumlulukları 0.711 ve 0.797'dir. 277, 282, 304, 306, 328 ve 338 numaralı kuşlar Chinstrap'tır; en büyük sorumlulukları 0.881, 0.662, 0.832, 0.553, 0.621 ve 0.898'dir. Gentoo kümesinin bu kuşlar için sorumluluğu üç basamağa kadar 0'dır, dolayısıyla kuşku Adelie ile Chinstrap arasındadır. Karışımın ve k-ortalamaların düzeltilmiş Rand indeksi 0.8242'dir.
:::

::: solution exr:gmm-auto-rate
Program
$$ J = \begin{pmatrix} 0.015075 & -7.0516 \\ -9.858 \cdot 10^{-6} & 0.009077 \end{pmatrix} , $$
matrisini bulur; özdeğerleri 0.020937 ve 0.003216'dır, $m / n$ ise $0.015075$'tir. $\beta$'nın hataları başlangıçta $-3.58 \cdot 10^{-4}$, beş adımdan sonra sırasıyla $-6.02 \cdot 10^{-6}$, $-1.21 \cdot 10^{-7}$, $-2.52 \cdot 10^{-9}$, $-5.28 \cdot 10^{-11}$ ve $-1.11 \cdot 10^{-12}$'dir. Oranlar 0.0168, 0.0201, 0.0208, 0.0209 ve 0.0209'dur ve en büyük özdeğere yakınsar. Bu özdeğer $m / n$'den büyüktür, çünkü boşluğu olan otomobiller hafiftir: onların $d_i$'lerinin toplamı $-2807$'dir, dolayısıyla $C$ sabit terim ile eğimi birbirine bağlar.
:::

::: solution exr:gmm-lean-log
```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic.Linarith

theorem gmm_log_le_sub_one (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 :=
  Real.log_le_sub_one_of_pos hx

theorem gmm_log_le_sub_one' (x : ℝ) (hx : 0 < x) : Real.log x ≤ x - 1 := by
  have h := Real.add_one_le_exp (Real.log x)
  rw [Real.exp_log hx] at h
  linarith
```
İkinci ispat $y + 1 \le e^y$'yi $y = \log x$'te uygular; bu $\log x + 1 \le e^{\log x} = x$ verir ve `linarith` 1'i karşı tarafa geçirir. $x = \pi_j / \hat\pi_j$ ile bu eşitsizlik @thm:gmm-m-step teoreminin ağırlıklarını, $x = Y$ ile de Jensen'den Gibbs'e geçiş adımını verir.
:::
