---
title: "Öngörü"
source: content/P2-statistics/07-bayesian-inference/06-conj-predictive.md
source_hash: "9f1e732f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu zaman $\theta$'dan çok bir sonraki gözlemleri merak ederiz. Minh, sonraki 10 tohumundan kaçının çimleneceğini bilmek istiyor. $\theta$ verildiğinde model bunu yanıtlar. $\theta$ belirsiz olduğu için modelin ortalamasını sonsal dağılım üzerinden alın.

::: definition def:conj-predictive (Sonsal öngörü dağılımı)
$Y$, $\theta$ verildiğinde $X$'ten bağımsız, kütle ya da yoğunluk fonksiyonu $g(y \mid \theta)$ olan yeni bir gözlem olsun. $Y$'nin **sonsal öngörü dağılımı** (posterior predictive distribution), şu kütle ya da yoğunluk fonksiyonuna sahiptir:
$$ p(y \mid x) = \int_\Theta g(y \mid \theta) \, \pi(\theta \mid x) \, d\theta . $$
:::

::: lean def:conj-predictive
:::

Bu, $(\theta, X, Y)$ ortak dağılımı altında $X = x$ verildiğinde $Y$'nin dağılımıdır. Ardışıklık kuralı (@prop:conj-rule-of-succession), tek bir Bernoulli denemesi durumudur.

::: proposition prop:conj-beta-binomial-predictive (Beta-binom dağılımı)
Sonsal dağılım $\operatorname{Beta}(a, b)$ olsun ve $p$ verildiğinde $Y$'nin dağılımı $\operatorname{Bin}(m, p)$ olsun. O zaman $j = 0, \dots, m$ için
$$ P(Y = j \mid x) = \binom{m}{j} \frac{\mathrm{B}(a + j, b + m - j)}{\mathrm{B}(a, b)} . $$
Bu, **beta-binom dağılımı** (beta-binomial distribution) $\operatorname{BetaBin}(m, a, b)$'dir. Beklenen değeri $\frac{ma}{a+b}$, varyansı $m \frac{ab}{(a+b)^2} \frac{a + b + m}{a + b + 1}$'dir.
:::

::: proof
Tanımdan
$$ P(Y = j \mid x) = \int_0^1 \binom mj p^j (1-p)^{m-j} \frac{p^{a-1}(1-p)^{b-1}}{\mathrm{B}(a, b)} \, dp = \binom mj \frac{\mathrm{B}(a + j, b + m - j)}{\mathrm{B}(a, b)} , $$
çünkü $p^{a+j-1}(1-p)^{b+m-j-1}$ fonksiyonunun integrali $\mathrm{B}(a + j, b + m - j)$'dir. $p$ verildiğinde $Y$'nin beklenen değeri $mp$, varyansı $mp(1-p)$'dir. Kule kuralından $E(Y \mid x) = m E(p \mid x) = \frac{ma}{a+b}$. Toplam varyans kuralından $\operatorname{Var}(Y \mid x) = m E(p(1-p) \mid x) + m^2 \operatorname{Var}(p \mid x)$. $E(p(1-p)) = \frac{ab}{(a+b)(a+b+1)}$ ve $\operatorname{Var} p = \frac{ab}{(a+b)^2(a+b+1)}$ ile bu, belirtilen varyanstır.
:::

::: lean prop:conj-beta-binomial-predictive
:::

Varyans, $p = \frac{a}{a+b}$ olan bir binom dağılımına kıyasla $\frac{a+b+m}{a+b+1} > 1$ çarpanını taşır. Fazladan yayılım, $p$ hakkındaki belirsizlikten gelir. Ortalama sabit tutulup $a + b \to \infty$ olduğunda çarpan 1'e, öngörü dağılımı da binom dağılımına yakınsar.

::: example ex:conj-next-seeds (Sonraki on tohum)
Sonsal dağılım $\operatorname{Beta}(16, 8)$ iken, 10 yeni tohumdaki çimlenme sayısı $Y$'nin dağılımı $\operatorname{BetaBin}(10, 16, 8)$'dir. Beklenen değeri $6.67$, varyansı $3.02$'dir. En çok olabilirlik kestiriminde alınan $\operatorname{Bin}(10, 0.7)$ binom dağılımının varyansı $2.10$'dur. En az 8 çimlenme olasılığı öngörü dağılımında $0.339$, binom dağılımında $0.383$'tür. Öngörü dağılımı iki kuyruğa da daha fazla kütle koyar (@fig:conj-predictive).
:::

::: figure fig:conj-predictive {fig=p2-conj-predictive width=0.8}
10 yeni tohumdaki çimlenme sayısı. Koyu çubuklar: öngörü dağılımı $\operatorname{BetaBin}(10, 16, 8)$. Açık çubuklar: kestirimi yerine koyan $\operatorname{Bin}(10, 0.7)$ binom dağılımı. Öngörü dağılımı daha geniştir; 0 ile 4 arasında daha fazla, 7 ve 8'de daha az kütlesi vardır.
:::

## Normal öngörü

@thm:conj-normal-normal teoreminde yeni değer $Y = \mu + \varepsilon$ olsun; burada $\varepsilon \sim \operatorname{N}(0, \sigma^2)$, $\mu$'den ve verilerden bağımsızdır. Veriler verildiğinde $\mu \sim \operatorname{N}(\mu_n, \tau_n^2)$ olur ve iki bağımsız normal değişkenin toplamı normaldir. Böylece
$$ Y \mid x \sim \operatorname{N}(\mu_n, \, \sigma^2 + \tau_n^2) . $$
İki varyans toplanır: $\sigma^2$ yeni değerin gürültüsü için, $\tau_n^2$ ise $\mu$ hakkındaki belirsizlik için. Ayşe'nin bir sonraki pirinç torbası için (@ex:conj-rice) öngörü standart sapması $\sqrt{16 + 1.485} = 4.18$ g'dır ve $1003.51 \pm 8.20$ g aralığı, bir sonraki torbayı 0.95 olasılıkla içerir. Bu, Bayesçi bir [[prediction-interval|öngörü aralığı]]dır. $n \to \infty$ olduğunda $\tau_n^2 \to 0$ olur ve aralık $\mu \pm 1.96\sigma$'ya yakınsar.

## Üstel öngörü

Canan'ın otobüsleri için (@ex:conj-bus) $Y$ bir sonraki bekleme süresi olsun. $\lambda$ verildiğinde $P(Y > t \mid \lambda) = e^{-\lambda t}$'dir. Bunun ortalamasını $\operatorname{Gamma}(a, b)$ sonsal dağılımı üzerinden alın:
$$ P(Y > t \mid x) = \int_0^\infty e^{-\lambda t} \frac{b^a}{\Gamma(a)} \lambda^{a-1} e^{-b\lambda} \, d\lambda = \Big(\frac{b}{b + t}\Big)^a . $$
$a = 12$ ve $b = 105$ ile 15 dakikadan uzun bir beklemenin olasılığı $\big(\frac{105}{120}\big)^{12} = 0.201$'dir. Kestirimi yerine koyan $\operatorname{Exp}(0.118)$ dağılımı $e^{-15 \cdot 10/85} = 0.171$ verir. Tohumlarda olduğu gibi öngörü kuyruğu daha ağırdır: $\lambda$ hakkındaki belirsizlik uzun beklemeleri daha olası kılar (@fig:conj-bus). Kuyruk üstel biçimde değil, $t$'nin bir kuvveti gibi azalır; bu yüzden kestirimi yerine koyan dağılım, olasılığı en çok uzun beklemelerde olduğundan küçük gösterir.

::: figure fig:conj-bus {fig=p2-conj-bus width=0.8}
Canan'ın bir sonraki otobüsü için $t$ dakikadan uzun bir beklemenin olasılığı $P(Y > t)$, logaritmik ölçekte. Öngörü dağılımı $\big(\frac{105}{105 + t}\big)^{12}$ (düz çizgi), düz bir doğru olan $e^{-10t/85}$ yerine koyma dağılımından (kesikli çizgi) uzaklaşır. $t = 15$ için iki olasılık $0.201$ ve $0.171$; $t = 60$ için $0.0044$ ve $0.0009$'dur.
:::

## Bir modeli öngörüleriyle kontrol etmek

Öngörü dağılımı modeli sınamak için de kullanılır. Veriler öngörü dağılımından gelen tipik verilere benzemiyorsa model ya da önsel kuşkuludur. At tekmesi verilerinde, @prop:conj-beta-binomial-predictive önermesindeki hesabın gama integraliyle yapılan aynısı, bir kolordu-yıldaki ölümlerin öngörü dağılımını verir: $a = 124$ ve $b = 202$ ile $P(Y = j \mid x) = \frac{\Gamma(a + j)}{\Gamma(a) \, j!} \big(\frac{b}{b+1}\big)^a \big(\frac{1}{b+1}\big)^j$; bu bir negatif binom dağılımıdır. $\operatorname{Gamma}(124, 202)$ sonsal dağılımı altında, 200 kolordu-yıl içinde $j$ ölümlü kolordu-yılların ortalama sayıları şunlardır:

| $j$ | 0 | 1 | 2 | 3 | 4 | 5 ya da daha çok |
| --- | --- | --- | --- | --- | --- | --- |
| gözlenen | 109 | 65 | 22 | 3 | 1 | 0 |
| öngörülen | 108.4 | 66.2 | 20.4 | 4.2 | 0.7 | 0.1 |

Uyum yakındır ve Poisson modeli bu kontrolü geçer. Aradaki farkın bir [[goodness-of-fit-test|uyum iyiliği testi]] ile sınanması @sec:hyt-chi-squared kısmının konusudur. Aynı verilerin hem uydurmada hem kontrolde kullanıldığına dikkat edin; bu yüzden kontrol hafiftir: büyük uyumsuzlukları bulur, küçük sapmaları bulamaz.

::: check chk:conj-predictive
1. Minh'in sonraki 10 tohumunun hepsinin çimlenmesinin öngörü olasılığı nedir? Bunu $0.7^{10}$ ile karşılaştırın.
2. Normal modelde öngörü varyansı neden $\sigma^2$'den büyüktür?
:::
