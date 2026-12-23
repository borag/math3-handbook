---
title: "Bir önsel seçmek"
source: content/P2-statistics/07-bayesian-inference/07-conj-priors.md
source_hash: "367ca968"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsal dağılım önsele bağlıdır ve farklı önsellere sahip iki analizci aynı veriden farklı sonuçlara ulaşır. Bu kısımda önsellerin nereden geldiği, hiç dağılım olmayan önseller ve parametreyi nasıl yazdığımıza bağlı olmayan bir kural ele alınır.

## Bilgi veren ve düz önseller

Bilgi veren bir önsel, önceki bilgiyi özetler: aynı tohum çeşidiyle yapılan önceki denemeleri, bir dolum makinesinin teknik şartnamesini ya da bir uzmanın görüşünü. Eşlenik bir önsel bunu kolaylaştırır, çünkü parametreleri önceki veri gibi davranır. Minh'in $\operatorname{Beta}(2, 2)$ önseli 4 tohum değerindedir. Benzer bir çeşidin önceki 200 tohumunun oranı 0.6 civarında olsaydı, $\operatorname{Beta}(60, 40)$ önseli bunları 100 tohumluk ağırlıkla ifade ederdi. Bu ağırlık, çeşitler arasındaki farkın hesaba katıldığı bir indirimden sonra alınmıştır.

Çok az şey bilindiğinde düz bir önsel doğal görünür. $p \in [0, 1]$ için bu $\operatorname{Beta}(1, 1)$ önselidir. Normal ortalama gibi aralığı sınırsız bir parametre için düz bir önsel bir dağılım değildir.

::: definition def:conj-improper (Uygun olmayan önsel)
$\int_\Theta \pi(\theta) \, d\theta = \infty$ olan bir $\pi(\theta) \ge 0$ fonksiyonuna **uygun olmayan önsel** (improper prior) denir. $\int_\Theta \pi(\theta) f(x \mid \theta) \, d\theta < \infty$ ise $\pi(\theta \mid x) \propto \pi(\theta) f(x \mid \theta)$ sonsal dağılımı uygun bir dağılımdır ve onu @def:conj-posterior tanımındaki gibi kullanırız.
:::

::: lean def:conj-improper
:::

::: example ex:conj-flat-normal (Normal ortalama üzerinde düz bir önsel)
@thm:conj-normal-normal teoreminde $\mathbb{R}$ üzerinde $\pi(\mu) = 1$ alın. Sonsal dağılım $\exp\big(-\frac{n(\mu - \bar x)^2}{2\sigma^2}\big)$ ile orantılıdır, bu yüzden $\mu \mid x \sim \operatorname{N}(\bar x, \frac{\sigma^2}{n})$ olur. Bu, teoremin $\tau_0 \to \infty$ için limitidir. $\%95$'lik inanılır aralık $\bar x \pm 1.96 \frac{\sigma}{\sqrt n}$, $\sigma$ bilindiğinde normal ortalama için güven aralığıdır.
:::

Uygun olmayan bir önsel yalnızca sonsal dağılım uygun olduğunda güvenlidir ve bu her model ve her veri kümesi için kontrol edilmelidir.

::: pitfall pit:conj-improper-posterior (Uygun olmayan bir sonsal dağılım)
$(0, \infty)$ üzerinde $\pi(\lambda) = \frac1\lambda$ önseliyle Poisson sayımlarında sonsal dağılım $\lambda^{s-1}e^{-n\lambda}$ ile orantılıdır. $s \ge 1$ için bu $\operatorname{Gamma}(s, n)$ dağılımıdır. Hiç olay görülmediğinde $s = 0$ olur ve $\lambda^{-1}e^{-n\lambda}$ integrali 0'da ıraksar, yani sonsal dağılım yoktur. Böyle bir “sonsaldan” örnekleme yapan bir program yine de sayı yazdırır ve bu sayıların hiçbir anlamı yoktur.
:::

## Hangi parametrede düz?

$p$ üzerinde düz olan bir önsel, $\eta = \ln\frac{p}{1-p}$ log bahis oranı üzerinde düz değildir. $p \sim \operatorname{Unif}(0, 1)$ ise $\eta$, 0'da tepe yapan $\frac{e^\eta}{(1 + e^\eta)^2}$ lojistik yoğunluğuna sahip olur (@exr:conj-flat-logit). Yani “düz olmak” bilgimizin bir özelliği değildir. Yazmayı seçtiğimiz parametreye bağlıdır. Jeffreys, her parametrede aynı cevabı veren bir kural önerdi [@jeffreys1946].

::: definition def:conj-jeffreys (Jeffreys önseli)
Tek bir gerçek değerli parametresi olan bir model ve @def:mle-fisher-information içindeki Fisher bilgisi $I(\theta)$ için **Jeffreys önseli** (Jeffreys prior) $\pi_J(\theta) \propto \sqrt{I(\theta)}$ olarak tanımlanır.
:::

::: lean def:conj-jeffreys
:::

::: proposition prop:conj-jeffreys-invariant (Jeffreys önselinin değişmezliği)
$g$ pürüzsüz, kesin monoton ve $g' \ne 0$ olmak üzere $\phi = g(\theta)$ olsun. $\phi$ parametresinde hesaplanan Jeffreys önseli, $\theta$ parametresinde hesaplanan Jeffreys önseli $\theta$'nın dağılımı olduğunda $g(\theta)$'nın dağılımıdır.
:::

::: proof
$h = g^{-1}$ olmak üzere $\theta = h(\phi)$ yazın. $\phi$ cinsinden log-olabilirlik $\ell(h(\phi))$ olur, dolayısıyla skoru $\ell'(h(\phi)) h'(\phi)$ olur. Bilgi, skorun varyansıdır, bu yüzden $I_\phi(\phi) = I_\theta(h(\phi)) h'(\phi)^2$ ve
$$ \sqrt{I_\phi(\phi)} = \sqrt{I_\theta(h(\phi))} \, |h'(\phi)| . $$
Sağ taraf, yoğunluklar için değişken değiştirme formülünden, $\theta$'nın yoğunluğu $\sqrt{I_\theta}$ olduğunda $\phi = g(\theta)$'nın yoğunluğudur. İki taraf da uygun olmayabilir; eşitlik, fonksiyonlar arasındaki bir eşitlik olarak geçerlidir.
:::

::: lean prop:conj-jeffreys-invariant
:::

::: example ex:conj-jeffreys-cases (Üç Jeffreys önseli)
1. Bernoulli. $I(p) = \frac{1}{p(1-p)}$ olduğundan $\pi_J(p) \propto p^{-1/2}(1-p)^{-1/2}$ olur. Bu, uygun bir dağılım olan $\operatorname{Beta}(\frac12, \frac12)$ dağılımıdır ve $n$ denemede $k$ başarıdan sonra sonsal dağılım $\operatorname{Beta}(k + \frac12, n - k + \frac12)$ olur (@fig:conj-jeffreys).
2. $\sigma$ bilindiğinde normal ortalama. $I(\mu) = \frac{1}{\sigma^2}$ sabittir, bu yüzden $\pi_J$, @ex:conj-flat-normal örneğindeki düz önseldir.
3. Ortalama bilindiğinde normal standart sapma. $I(\sigma) = \frac{2}{\sigma^2}$ olduğundan $\pi_J(\sigma) \propto \frac{1}{\sigma}$ olur. Bu, $\ln \sigma$ üzerinde düz olan uygun olmayan bir önseldir.
:::

::: figure fig:conj-jeffreys {fig=p2-conj-jeffreys width=0.8}
$\operatorname{Beta}(\frac12, \frac12)$ Jeffreys önseli (sürekli çizgi) ve düzgün önsel (kesikli çizgi). Jeffreys önseli 0 ve 1 yakınına daha fazla ağırlık verir. Fisher bilgisi $\frac{1}{p(1-p)}$ orada en büyük olduğundan, orada birkaç deneme $p$ hakkında en çok şeyi söyler.
:::

Jeffreys sonsalından elde edilen eşit kuyruklu aralık, bir binom oranı için iyi bir sıklıkçı aralıktır. 20 denemede 14 için bu aralık $[0.483, 0.864]$ olur. Bu, düzgün önsel aralığı $[0.478, 0.854]$'e yakındır ve @sec:conj-summaries kısmındaki Clopper-Pearson aralığı $[0.457, 0.881]$'den daha kısadır. Birden çok parametre için Jeffreys $\sqrt{\det I(\theta)}$ kullandı. Bu kuralın kendi sorunları vardır ve sonraki ciltler referans önselleri ele alır.

## Önsele duyarlılık

Dikkatli bir analiz hesabı birkaç makul önselle yineler. Sonuçlar uyuşuyorsa önsel önemli değildir. Uyuşmuyorsa veri soruyu çözmeye yetmez ve rapor bunu söylemelidir.

::: example ex:conj-sensitivity (Üç önsel, iki örneklem büyüklüğü)
$\operatorname{Beta}(1, 1)$, $\operatorname{Beta}(\frac12, \frac12)$ ve $\operatorname{Beta}(10, 10)$ önsellerini alın. 5 denemede 4 başarıyla sonsal ortalamalar $0.714$, $0.750$ ve $0.560$, $\%95$'lik aralıklar $[0.36, 0.96]$, $[0.37, 0.98]$ ve $[0.37, 0.74]$ olur. 100 denemede 70 başarıyla ortalamalar $0.696$, $0.698$ ve $0.667$, aralıklar $[0.60, 0.78]$, $[0.61, 0.78]$ ve $[0.58, 0.75]$ olur (@fig:conj-priors). 100 denemelik veri önseli bastırır, 5 denemelik veri bastırmaz.
:::

::: figure fig:conj-priors {fig=p2-conj-priors width=0.8}
Üç önselden elde edilen sonsal dağılımlar: düzgün (sürekli çizgi), Jeffreys (kesikli çizgi) ve $\operatorname{Beta}(10, 10)$ (noktalı çizgi). (a) 5 denemede 4 başarıdan sonra üç eğri birbirinden farklıdır. (b) 100 denemede 70 başarıdan sonra neredeyse çakışırlar.
:::

::: check chk:conj-priors
1. Normal ortalama için $\pi(\mu) = 1$ önseli uygun mudur? Sonsal dağılımı uygun mudur?
2. Üstel bir modelin $\lambda$ hızı için Jeffreys önselini bulun. Burada $I(\lambda) = \frac{1}{\lambda^2}$'dir.
:::
