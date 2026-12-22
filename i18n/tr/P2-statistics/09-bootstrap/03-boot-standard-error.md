---
title: Standart hatalar ve yanlılık
source: content/P2-statistics/09-bootstrap/03-boot-standard-error.md
source_hash: "980731d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kestirimin [[standard-error|standart hatası]], onun örnekleme dağılımının standart sapmasıdır. Okuyucunun bir kestirimin yanında görmek istediği ilk sayıdır. Bu kısım standart hatayı, Bölüm 2'nin formüllerinin varsayım ya da bilinmeyen nicelik gerektirdiği ortanca ve korelasyon için bootstrap ile hesaplar. Yanlılığı da kestirir ve kaç yeniden örneklem çekileceği pratik sorusunu yanıtlar.

## Bootstrap standart hatası

::: definition def:boot-standard-error (Bootstrap standart hatası ve yanlılık)
$\hat\theta$'nın ideal **bootstrap standart hatası** (bootstrap standard error) $\operatorname{se}_{\mathrm{boot}} = \big(\operatorname{Var}^* \hat\theta^*\big)^{1/2}$ ifadesidir, yani bootstrap dağılımının standart sapmasıdır. $B$ kopyadan elde edilen Monte Carlo kestirimi şudur:
$$ \widehat{\operatorname{se}}_{\mathrm{boot}} = \Big( \frac{1}{B - 1} \sum_{b=1}^B \big(\hat\theta_b^* - \bar\theta^*\big)^2 \Big)^{1/2} , \qquad \bar\theta^* = \frac1B \sum_{b=1}^B \hat\theta_b^* . $$
$\hat\theta$'nın yanlılığının bootstrap kestirimi $E^* \hat\theta^* - \hat\theta$ ifadesidir ve $\bar\theta^* - \hat\theta$ ile kestirilir.
:::

::: lean def:boot-standard-error
:::

Yanlılık kestirimi, yerine koyma ilkesinin bir kez daha uygulanmasıdır. $E_F\, s(X) - T(F)$ yanlılığı $F$'nin bir fonksiyonelidir ve onun yerine koyma değeri $E^* s(X^*) - T(F_n)$ olur. $\hat\theta$ yerine koyma kestirimi olduğunda $T(F_n) = \hat\theta$ olur. Ortalama için @ex:boot-three-points, $\operatorname{se}_{\mathrm{boot}} = \frac{\hat\sigma}{\sqrt n}$ ve yanlılık kestirimi olarak 0 verir. Uyku verisi için bu değer $\frac{1.167}{\sqrt{10}} = 0.369$'dur. Olağan $\frac{s}{\sqrt n} = 0.389$ değerinin biraz altındadır, çünkü $\hat\sigma^2 = \frac{n-1}{n} s^2$ olur.

## Uyku verisinin ortancası

On değer için 92 378 ayrı yeniden örneklemin hepsi, @eq:boot-multinomial ile bulunan olasılıklarıyla birlikte listelenebilir. Ortancaları eşit olan yeniden örneklemlerin olasılıklarını toplamak, ortancanın tam bootstrap dağılımını verir. Bu dağılım @fig:boot-median içinde gösterilmiştir. Yalnızca 35 değer üzerinde durur, çünkü bir yeniden örneklemin ortancası ya bir veri değeridir ya da iki veri değerinin ortalamasıdır.

::: figure fig:boot-median {fig=p2-boot-median width=0.68}
Uyku verisinin ortancasının, 92 378 ayrı yeniden örneklemin hepsinden elde edilen tam bootstrap dağılımı. 1.3'teki atomun kütlesi 0.308'dir. 1.25 ve 1.35'teki atomların kütlesi ise 0.133'er olur.
:::

::: example ex:boot-sleep-median (Bir ortancanın standart hatası)
@fig:boot-median ile gösterilen bootstrap dağılımının ortalaması 1.3288, standart sapması 0.2286'dır. Yani ortancanın ideal bootstrap standart hatası $\operatorname{se}_{\mathrm{boot}} = 0.229$ ve yanlılık kestirimi $1.329 - 1.3 = 0.029$'dur. $B = 200$ yeniden örneklemle, sabit bir tohumla yapılan bir çalıştırma $\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.220$ verir. $B = 2000$ ile 0.239 verir. İkisi de tam değere yakındır ve aralarındaki fark Monte Carlo hatasıdır.
:::

0.229'luk bir standart hatanın yanında 0.029'luk bir yanlılık kestirimi, yanlılığın burada önemli olmadığını söyler. Yanlılığı düzeltilmiş kestirim $\hat\theta - (\bar\theta^* - \hat\theta) = 2\hat\theta - \bar\theta^*$, burada $1.271$ olurdu. Bunun kendi kestirimi olan $\bar\theta^*$ Monte Carlo hatası taşır ve düzeltme varyansı artırır. @thm:pest-bias-variance gereğince bir düzeltme, hata kareler ortalamasını yalnızca yanlılık standart hataya göre büyükse düşürür.

## 15 çiftin korelasyonu

Çiftlerden hesaplanan bir istatistiğin bootstrap'i çiftleri yeniden örnekler, böylece her $x_i$ kendi $y_i$'si ile kalır. $x$ ve $y$ değerlerini ayrı ayrı yeniden örneklemek, korelasyonun ölçtüğü bağımlılığı yok eder.

::: example ex:boot-correlation (Bir korelasyonun standart hatası)
Korelasyonu 0.6 olan, $\mathbb{R}^2$ üzerinde bir normal dağılımdan on beş çift simüle edilir (tohum 15). Örneklem korelasyonu $r = 0.569$'dur. Çiftlerden çekilen $B = 2000$ yeniden örneklemle $\widehat{\operatorname{se}}_{\mathrm{boot}} = 0.202$ bulunur. Normal çiftler için Bölüm 2'nin delta yöntemi (@prop:sdist-delta-method) $\frac{1 - \rho^2}{\sqrt n}$ yaklaşımını verir ve onun yerine koyma değeri $\frac{1 - 0.569^2}{\sqrt{15}} = 0.175$'tir. Bootstrap, çiftlerin normal olduğunu varsaymaz. @fig:boot-correlation çiftleri ve kopyaları gösterir.
:::

::: figure fig:boot-correlation {fig=p2-boot-correlation width=0.82}
(a) Örneklem korelasyonu $r = 0.569$ olan on beş simüle çift. (b) Çiftlerden çekilen 2000 bootstrap örneklemi için $r^*$ histogramı. Dağılım sola çarpıktır: $r^*$ 1'i geçemez ve birkaç yeniden örneklem 0'ın altında değerler verir.
:::

@fig:boot-correlation içindeki histogram normalden çok uzaktır. Tek bir standart sapma bu şekli anlatmaz. Kısım 4, aralıkları oluşturmak için bootstrap dağılımının tamamını kullanır.

## Kaç yeniden örneklem

@prop:boot-mc-error gereğince Monte Carlo hatası $\frac{1}{\sqrt B}$ gibi azalır. Standart hata için basit bir yaklaşım vardır. Bootstrap dağılımının standart sapması $\sigma$ ve dördüncü merkezî momenti $\mu_4$ ise, büyük $B$ için delta yöntemi şunu verir:
$$ \operatorname{sd}\big(\widehat{\operatorname{se}}_{\mathrm{boot}} \mid \text{veri}\big) \approx \frac{\sqrt{\mu_4 - \sigma^4}}{2\sigma\sqrt B} , $$ {#eq:boot-se-mc}
Bu değer normal bir dağılım için $\frac{\sigma}{\sqrt{2B}}$ olur (@exr:boot-mc-se). @fig:boot-b, uyku ortancası için üç çalıştırmayı gösterir.

::: figure fig:boot-b {fig=p2-boot-b width=0.68}
Uyku verisinin ortancasının bootstrap standart hatası, yeniden örneklem sayısı $B$'ye karşı, üç çalıştırma için, logaritmik ölçekte. Kesikli çizgi 0.229 olan tam değerdir. Gri eğriler, @eq:boot-se-mc ile bulunan iki Monte Carlo standart sapmasını 0.229'a ekleyip çıkararak elde edilir.
:::

@fig:boot-b içindeki bandın yarı genişliği $B = 200$ için 0.072, $B = 2000$ için 0.023'tür. İstatistiksel hata çok daha büyüktür: on gözlemden bulunan bir standart hata, kendisi de büyük bir oranda belirsizdir. Efron ve Hastie, standart hata için genellikle $B = 200$'ün yeterli olduğunu, dağılımın kuyruklarını kullanan sonraki kısmın aralıkları için ise 1000 ya da 2000 gerektiğini öğütler [@efron2016, Kısım 10.2].

::: check chk:boot-standard-error
1. 2, 4, 3, 5, 6 kopyaları $B = 5$ yeniden örneklemden gelen $\hat\theta^*$ değerleridir ve $\hat\theta = 3.5$'tir. $\widehat{\operatorname{se}}_{\mathrm{boot}}$ ve yanlılık kestirimini hesaplayın.
2. Bir korelasyonun bootstrap'i neden tek tek değerleri değil de çiftleri yeniden örneklemelidir?
3. $\sigma = 0.2$ olan normal bir bootstrap dağılımı için $\widehat{\operatorname{se}}_{\mathrm{boot}}$'nin Monte Carlo standart sapmasının en çok 0.005 olması için $B$ ne kadar büyük olmalıdır?
:::
