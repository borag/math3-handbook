---
title: Öngörü ve örneklem büyüklüğü
source: content/P2-statistics/05-interval-estimation/07-cint-prediction.md
source_hash: "7f98d533"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir güven aralığı bir parametreyle ilgilidir. İkinci ilacı düşünen bir hasta için önemli olan, tek bir kişinin kazancıdır; bu, yeni bir rastgele değişkendir. Bu kısım yeni bir gözlem için aralıklar verir, sonra bir aralığın genişliğini bir çalışmanın büyüklüğü için bir kurala dönüştürür.

::: definition def:cint-prediction-interval (Öngörü aralığı)
$X_1, \ldots, X_n, X_{n+1}$, $P_\theta$ dağılımlı ve b.a.d. olsun; burada $X_{n+1}$, görmediğimiz gelecekteki bir değerdir. $1 - \alpha$ düzeyinde bir **öngörü aralığı** (prediction interval), $X_1, \ldots, X_n$ değerlerinden hesaplanan ve şu koşulu sağlayan rastgele bir $[L, U]$ aralığıdır:
$$ P_\theta(L \le X_{n+1} \le U) \ge 1 - \alpha \quad \text{şu değerlerin her biri için: } \theta . $$
:::

::: lean def:cint-prediction-interval
:::

$[L, U]$ de $X_{n+1}$ de rastgeledir. Olasılık iki hata kaynağını hesaba katar: dağılımın kestirimlerindeki hata ve yeni değerin ortalaması etrafındaki saçılma.

::: proposition prop:cint-prediction (Normal öngörü aralığı)
$\mathcal N(\mu, \sigma^2)$ dağılımından alınmış, $n \ge 2$ büyüklüğünde b.a.d. bir örneklem için şu aralık, $X_{n+1}$ için kesin düzeyi $1 - \alpha$ olan bir öngörü aralığıdır:
$$ \bar X_n \pm t_{n-1, \alpha/2} \, S_n \sqrt{1 + \frac1n} $$
:::

::: proof
Yeni değer $X_{n+1}$, $(\bar X_n, S_n^2)$ ikilisinden bağımsızdır ve $\bar X_n$, $S_n^2$'den bağımsızdır (@thm:sdist-normal-sample). Böylece $X_{n+1} - \bar X_n$, ortalaması 0 ve varyansı $\sigma^2 (1 + \frac1n)$ olan normal bir değişkendir ve $\frac{(n-1)S_n^2}{\sigma^2} \sim \chi^2(n - 1)$ değişkeninden bağımsızdır. @def:sdist-t gereğince, her $\mu$ ve $\sigma$ için şu geçerlidir:
$$ \frac{X_{n+1} - \bar X_n}{S_n \sqrt{1 + 1/n}} \sim t(n - 1) , $$
$|\,\cdot\,| \le t_{n-1,\alpha/2}$ olayı önermedeki olaydır ve olasılığı $1 - \alpha$'dır.
:::

::: lean prop:cint-prediction
:::

::: example ex:cint-sleep-prediction (Yeni bir hasta)
Uyku farkları için $\bar x = 1.58$, $s = 1.230$ ve $t_{9,0.025} = 2.262$'dir. Yeni bir hastanın kazancı için $\%95$'lik öngörü aralığı şudur:
$$ 1.58 \pm 2.262 \cdot 1.230 \cdot \sqrt{1.1} = 1.58 \pm 2.918 = [-1.34, 4.50] \text{ saat} . $$
Ortalama kazanç için güven aralığı $[0.70, 2.46]$'dır. Ortalama kazanç kesinlikle pozitiftir ama tek bir hasta ikinci ilaçla daha az uyuyabilir.
:::

$n$ büyüdükçe $\mu$ için güven aralığı $\mu$ noktasına daralır; öngörü aralığı ise tek bir gözlemin dağılımının orta bölümü olan $\mu \pm z_{\alpha/2} \sigma$ aralığına yaklaşır (@fig:cint-prediction). Daha çok veri bize dağılım hakkında daha çok şey söyler ama tek bir yeni değeri daha az rastgele yapamaz.

::: figure fig:cint-prediction {fig=p2-cint-prediction width=1}
$n$'ye karşı, $\sigma$ biriminde ve $S_n$ yerine $\sigma$ konarak, $\%95$'lik güven aralığının yarı genişliği $t_{n-1,0.025} \frac{\sigma}{\sqrt n}$ (vurgu rengi) ve öngörü aralığının yarı genişliği $t_{n-1,0.025} \, \sigma \sqrt{1 + \frac1n}$ (koyu). Birincisi 0'a, ikincisi $z_{0.025} = 1.96$ değerine (kesikli) yakınsar.
:::

::: pitfall pit:cint-prediction-normality (Öngörü aralığı dağılımın biçimine dayanır)
Merkezî limit teoremi, normal olmayan bir dağılımdan alınmış büyük örneklemler için $t$ aralığını kurtarır ama öngörü aralığını kurtarmaz. Aralık, tek bir $X_{n+1}$ değeriyle ilgilidir ve bu değerin dağılımı $n$ büyüdükçe normalleşmez. Bekleme süreleri gibi çarpık bir dağılımda normal aralık iki yana eşit hata koyar, oysa gerçek ıskalamaların neredeyse hepsi tek yandadır. $\pm t S$ yerine uydurulmuş bir modelin kantillerini ya da örneklemin sıra istatistiklerini kullanın.
:::

## Örneklem büyüklüğü

Bir çalışmadan önce $n$'yi, aralığın yarı genişliği seçilen bir $E$ olacak biçimde seçebiliriz. S22 bu yarı genişliğe hata payı demişti.

::: proposition prop:cint-sample-size (Seçilen bir genişlik için örneklem büyüklüğü)
1. $\sigma$ bilinen normal bir ortalama için $\bar X_n \pm z_{\alpha/2} \frac{\sigma}{\sqrt n}$ aralığının yarı genişliği ancak ve ancak $n \ge \bigl( \frac{z_{\alpha/2} \sigma}{E} \bigr)^2$ ise en çok $E$'dir.
2. Bir oran için, $n \ge \bigl( \frac{z_{\alpha/2}}{2E} \bigr)^2$ ise Wald aralığının yarı genişliği $\hat p$'nin her değeri için en çok $E$'dir.
:::

::: proof
1\. madde, $z_{\alpha/2} \frac{\sigma}{\sqrt n} \le E$ eşitsizliğinin $n$ için çözülmesidir. 2. madde için: her $\hat p \in [0, 1]$ için $\hat p(1 - \hat p) \le \frac14$'tür ve eşitlik $\frac12$'de sağlanır; böylece yarı genişlik en çok $\frac{z_{\alpha/2}}{2\sqrt n}$'dir ve 1. madde $\sigma = \frac12$ ile uygulanır.
:::

::: lean prop:cint-sample-size
:::

::: example ex:cint-poll (Bir anket ve bir pil testi)
Bir anket, $\%95$ düzeyinde 3 yüzde puanlık bir hata payı istiyor. 2. madde $n \ge \bigl(\frac{1.96}{0.06}\bigr)^2 = 1067.1$ verir, yani 1068 kişi. Pek çok anketin yaklaşık bin kişiye sormasının nedeni budur. Hata payını yarıya, 1.5 puana indirmek dört katı kadar kişi, yani 4269 kişi gerektirir.

Ayşe, B markasının ortalama ömrünü yarım saatlik bir hata payıyla bilmek istiyor. İlk örneklemi $\sigma \approx 1.3$ saat olduğunu düşündürüyor, ama küçük bir örneklemden yapılan bir tahmin düşük kalabilir; bu yüzden $\sigma = 2$ ile plan yapıyor. 1. madde $n \ge \bigl(\frac{1.96 \cdot 2}{0.5}\bigr)^2 = 61.5$ verir, yani 62 pil. $\sigma$ bilinmediği için $t$ aralığını kullanacak. $n$ 64'e yakınken $t_{n-1, 0.025}$ noktası yaklaşık 2.00'dır ve $\bigl(\frac{2.00 \cdot 2}{0.5}\bigr)^2 = 64$ olduğundan 64 pil alır.
:::

$n \propto \frac{1}{E^2}$ kuralı, örneklem büyüklükleriyle ilgili temel olgudur: duyarlıkta her ek basamak, verinin yüz katına çıkmasını gerektirir. Bir anketin hata payı yalnızca örneklemenin rastgele hatasını kapsar. Yanıt vermeyi reddeden kişiler ya da evrenin bir bölümünü kaçıran bir ad listesi, hiçbir örneklem büyüklüğünün gideremeyeceği hatalara yol açar.

::: check chk:cint-prediction
1. Büyüklüğü 25 olan normal bir örneklemde $\bar x = 50$ ve $s = 4$'tür. $t_{24, 0.025} = 2.064$ ile $\mu$ için $\%95$'lik güven aralığını ve yeni bir değer için $\%95$'lik öngörü aralığını verin.
2. Bir madenî paranın kaç kez atılması, $p$ için yarı genişliği en çok 0.01 olan $\%95$'lik bir aralık verir?
3. @prop:cint-sample-size içindeki 1. maddede $\sigma$ iki katına ve $E$ iki katına çıkarsa $n$ nasıl değişir?
:::
