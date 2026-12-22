---
title: Bir aralık ne söyler
source: content/P2-statistics/05-interval-estimation/01-cint-meaning.md
source_hash: "acb0c4aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S22, güven aralığıyla “kestirim artı eksi bir hata payı” olarak tanışmıştı ve P1 ona olasılıkla bir tanım vermişti (@def:confidence-interval). Bu kısım tanımı parametreli bir model için yeniden ifade ediyor ve düzeyin ne anlama geldiğini belirliyor.

$X = (X_1, \ldots, X_n)$ veri olsun ve dağılımı, $\{P_\theta : \theta \in \Theta\}$ modelinden bir $P_\theta$ olsun. $\theta$ için bir aralığın, veriden hesaplanan rastgele $L(X)$ ve $U(X)$ uç noktaları vardır. Veri geldikten sonra $L(x)$ ve $U(x)$ sayılarını hesaplarız.

::: definition def:cint-confidence-set (Güven kümesi)
$0 < \alpha < 1$ olsun. $\theta$ için $1 - \alpha$ düzeyinde bir güven kümesi, veriden hesaplanan ve şu koşulu sağlayan bir $C(X) \subseteq \Theta$ kümesidir:
$$ P_\theta\bigl(\theta \in C(X)\bigr) \ge 1 - \alpha \quad \text{şu değerlerin her biri için: } \theta \in \Theta . $$
$C(X) = [L(X), U(X)]$ ise bu bir [[confidence-interval|güven aralığı]] olur. Eşitlik her $\theta$ için sağlanıyorsa düzey kesindir.
:::

::: lean def:cint-confidence-set
:::

Koşul her $\theta$ için sağlanmalıdır, çünkü veriyi hangi $\theta$'nın ürettiğini bilmeyiz. Gerçek değeri bazı $\theta$ değerleri için sık, başkaları için nadiren kapsayan bir kümenin düzeyi, en kötü durumunun düzeyidir.

::: definition def:cint-coverage (Kapsama olasılığı)
Bir $C$ güven kümesinin **kapsama olasılığı** (coverage probability) şu fonksiyondur:
$$ \gamma(\theta) = P_\theta\bigl(\theta \in C(X)\bigr), \quad \theta \in \Theta . $$
Bu fonksiyonun $\Theta$ üzerindeki infimumu $C$'nin güven katsayısıdır. Bir küme ancak ve ancak güven katsayısı en az $1 - \alpha$ ise $1 - \alpha$ düzeyindedir.
:::

::: lean def:cint-coverage
:::

$\gamma(\theta)$ ifadesinde aynı $\theta$ iki kez görünür: biri verinin dağılımını verir, öbürü kümenin kapsaması gereken noktadır. Sürekli veride $\gamma$'yı çoğu zaman her $\theta$ için $1 - \alpha$'ya eşit yapabiliriz. Kesikli veride $\theta$ değiştikçe $\gamma$ sıçrar; @sec:cint-proportion onun ne kadar düşebileceğini gösterir.

::: example ex:cint-uniform-max (Maksimumdan kesin bir aralık)
Tom'un 2.1, 4.7, 0.8, 3.9, 3.2 sayıları $(0, \theta)$ üzerinde düzgün dağılımlıdır (@ex:mle-uniform). $M = \max_i X_i$ olsun. $0 < t < 1$ için $P_\theta(M \le t\theta) = t^5$ olur ve bu $\theta$'ya bağlı değildir. $t = \alpha^{1/5}$ alın. O zaman her $\theta$ için şu eşitlik geçerlidir:
$$ P_\theta\Bigl(M \le \theta \le \frac{M}{\alpha^{1/5}}\Bigr) = P_\theta(M \ge \alpha^{1/5} \theta) = 1 - \alpha $$
çünkü her zaman $M \le \theta$'dır. Demek ki $[M, M \alpha^{-1/5}]$, kesin düzeyi $1 - \alpha$ olan bir aralıktır. $\alpha = 0.05$ için $\alpha^{1/5} = 0.5493$ olur ve Tom'un verisi $[4.7, 8.56]$ aralığını verir. Aralık hiçbir kestirime göre simetrik değildir. Verinin izin verdiği en küçük $\theta$ değerinden başlar.
:::

## Düzey yönteme aittir

Uyku verisinin $[0.70, 2.46]$ aralığı iki sabit sayıdır. Gerçek ortalama $\mu$ da sabit bir sayıdır. Bu yüzden “$\mu$, $[0.70, 2.46]$ içindedir” önermesi ya doğrudur ya yanlıştır ve bu bölümün modelinde bir olasılığı yoktur. 0.95 olasılığı, veri gelmeden önceki rastgele $[L(X), U(X)]$ aralığıyla ilgilidir. Birçok çalışmanın her biri yöntemi kullanırsa, uzun vadede aralıklarının yaklaşık $\%95$'i kendi gerçek değerini içerir.

::: example ex:cint-hundred (Yüz çalışma)
@fig:cint-hundred-intervals içinde, simülasyonla üretilmiş 100 çalışmanın her biri $\%95$'lik bir aralık verir. Aralıklar gerçek ortalamayı birbirinden bağımsız olarak, her biri 0.95 olasılıkla kapsar. Bu yüzden ıskalama sayısı $n = 100$ ve $p = 0.05$ parametreli binom dağılımlıdır; ortalaması 5, standart sapması $\sqrt{100 \cdot 0.05 \cdot 0.95} = 2.18$'dir. Resim altı ıskalama gösteriyor; bu olağan bir sayıdır. 100 aralığın hepsinin kapsama olasılığı $0.95^{100} = 0.006$'dır. Çok aralık içeren uzun bir raporda bazı aralıklar ıskalar ve hangilerinin ıskaladığını bilmeyiz. @sec:cint-simultaneous kısmında bu soruna geri döneceğiz.
:::

::: pitfall pit:cint-probability-of-mu (Düzey, $\mu$ için bir olasılık değildir)
Veri geldikten sonra “$\mu$'nün $[0.70, 2.46]$ içinde olma olasılığı $\%95$'tir” demek yanlıştır. “Hastaların $\%95$'i 0.70 ile 2.46 saat arasında kazanç sağlar” ya da “tekrarlanan çalışmaların $\%95$'i $[0.70, 2.46]$ içinde bir ortalama verir” demek de yanlıştır. Aralık tek tek hastalarla değil, $\mu$ ortalamasıyla ilgilidir ve başka çalışmalar başka aralıklar verir. Veri verildiğinde $\mu$ için bir olasılık önermesi bir önsel dağılım ister; bu, Bölüm 7'nin konusudur.
:::

## Genişlik ve düzey

Daha büyük bir düzey daha geniş bir aralık verir: $\Theta$ uzayının tamamı 1 düzeyinde bir güven kümesidir ve hiçbir işe yaramaz. Sabit bir düzey için kısa bir aralık ya da $\theta$'nın yanlış değerlerini nadiren kapsayan bir aralık isteriz. Bu iki amaç çoğu zaman örtüşür. Genişlik örneklem büyüklüğüyle, çoğunlukla $\frac{1}{\sqrt n}$ gibi küçülür; bu yüzden dört kat veri onu yarıya indirir.

Bir aralığı okumanın başka yolları da vardır. Fisher 1930'da fidüsyal aralıkları önerdi; Neyman'ın 1934 ve 1937 tarihli teorisi ise bu bölümün kullandığı, tekrarlanan örneklemeye dayanan okumayı verdi (notlar). Bölüm 7'deki Bayes aralıkları $\theta$ için bir olasılık taşır ama bir önsel dağılım ister.

::: check chk:cint-meaning
1. Bir yöntem $\%90$'lık aralıklar veriyor. Bağımsız on çalışma onu kullanıyor. On aralığın hepsinin kendi gerçek değerini kapsama olasılığı nedir?
2. @ex:cint-uniform-max içindeki aralığı 0.99 düzeyi için bulun.
3. Bir aralığın kapsaması $\theta < 1$ için $\gamma(\theta) = 0.96$, $\theta \ge 1$ için $\gamma(\theta) = 0.93$'tür. Güven katsayısı nedir? Bu, $\%95$'lik bir aralık mıdır?
:::
