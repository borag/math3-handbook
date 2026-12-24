---
title: Olabilirlik
source: content/P2-statistics/04-maximum-likelihood/01-mle-likelihood.md
source_hash: "e2718afa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir [[statistical-model|istatistiksel model]], veri için parametrenin her $\theta \in \Theta$ değerine karşılık bir $P_\theta$ dağılımı verir (@def:pest-model). Veriyi görmeden önce $\theta$'yı sabitleriz ve her sonucun ne kadar olası olduğunu sorarız. Veriyi gördükten sonra roller değişir: $x$ sonucu sabittir ve bilinmeyen $\theta$'dır. Olabilirlik, aynı formülün öbür yönden okunmasıdır.

## Tanım

::: definition def:mle-likelihood (Olabilirlik)
$\{f(\cdot\,; \theta) : \theta \in \Theta\}$, kütle fonksiyonlarıyla ya da yoğunluklarla verilen bir model olsun ve $x$ gözlenen veri olsun. $\theta$'nın şu fonksiyonuna **olabilirlik fonksiyonu** (likelihood) denir:
$$ L(\theta) = L(\theta; x) = f(x; \theta) , \qquad \theta \in \Theta . $$
Her birinin kütle ya da yoğunluk fonksiyonu aynı $f(\cdot\,; \theta)$ olan [[iid-sample|bağımsız gözlemlerden]] oluşan bir $x = (x_1, \dots, x_n)$ örneklemi için olabilirlik şu çarpımdır:
$$ L_n(\theta) = \prod_{i=1}^n f(x_i; \theta) . $$
$L_n(\theta) > 0$ olduğu yerlerde **log-olabilirlik** (log-likelihood) $\ell_n(\theta) = \ln L_n(\theta) = \sum_{i=1}^n \ln f(x_i; \theta)$ olarak tanımlanır ve $L_n(\theta) = 0$ olan yerlerde $\ell_n(\theta) = -\infty$ alırız.
:::

::: lean def:mle-likelihood
:::

Çarpım bağımsızlıktan gelir: b.a.d. bir örneklemin ortak kütle ya da yoğunluk fonksiyonu, marjinal olanların çarpımıdır (@def:desc-iid-sample). Logaritma çarpımı toplama çevirir. Toplamın türevini almak daha kolaydır ve toplamı büyük sayılar yasalarıyla incelemek de daha kolaydır. Logaritma artan bir fonksiyondur, bu yüzden $L_n$ ve $\ell_n$ maksimumlarını aynı noktalarda alır.

::: example ex:mle-seeds
Başlangıçtaki problemde $X$ dağılımı $\operatorname{Bin}(20, p)$'dir ve $x = 7$'dir. Olabilirlik $[0, 1]$ üzerinde $L(p) = \binom{20}{7} p^7 (1-p)^{13}$ olur. $(0, 1)$ üzerinde log-olabilirlik şudur:
$$ \ell(p) = \ln \binom{20}{7} + 7 \ln p + 13 \ln(1 - p) . $$
Minh sayıyı değil her tohumu kaydetmiş olsun: $\sum x_i = 7$ olan, 20 Bernoulli gözlemi $x_i \in \{0, 1\}$. O zaman $L_{20}(p) = \prod_i p^{x_i} (1-p)^{1-x_i} = p^7 (1-p)^{13}$ olur. İki olabilirlik, $p$'ye bağlı olmayan $\binom{20}{7}$ çarpanı kadar farklıdır.
:::

Son örnek genel bir kuralı gösterir. $\theta$'ya bağlı olmayan bir çarpan, $\theta$ hakkında bilgi taşımaz. Yalnızca böyle bir çarpanla ayrılan iki olabilirlik aynı sonuçlara götürür. Bu yüzden sabiti çoğu zaman atar ve $L(p) \propto p^7 (1-p)^{13}$ yazarız. Anlamı olan şey $\frac{L(\theta_1)}{L(\theta_2)}$ oranıdır. Bu oran, gözlenen verinin $\theta_1$ altındaki olasılığının $\theta_2$ altındaki olasılığının kaç katı olduğunu söyler. Tohum örneğinde $\frac{L(0.35)}{L(0.5)} = 0.7^7 \cdot 1.3^{13} \approx 2.5$'tir.

## Sürekli veri

Bir yoğunluk için $f(x; \theta)$ bir olasılık değildir. Bir ölçüm aygıtı bir değeri ancak belli bir $\delta$ duyarlığıyla kaydeder. Bu yüzden gözlenen olay, $X$'in $x$ çevresindeki küçük bir aralıkta olmasıdır. $f$, $x$'te sürekliyse bu olayın olasılığı yaklaşık $f(x; \theta) \, \delta$'dır. $\delta$ çarpanı $\theta$'ya bağlı değildir, bu yüzden bu olasılıkların oranları yoğunlukların oranlarıdır. Tanımda yoğunluğun kütle fonksiyonunun yerini almasının nedeni budur.

::: example ex:mle-exponential-likelihood
Canan, bir yardım masasına gelen beş çağrı arasındaki süreleri dakika olarak ölçer: 1.2, 0.4, 2.3, 0.9 ve 1.7. $\lambda > 0$ hızlı üstel modelde (@def:exponential-law) yoğunluk, $t \ge 0$ için $\lambda e^{-\lambda t}$'dir. Sürelerin toplamı $6.5$'tir, bu yüzden
$$ L_5(\lambda) = \prod_{i=1}^5 \lambda e^{-\lambda t_i} = \lambda^5 e^{-6.5 \lambda} , \qquad \ell_5(\lambda) = 5 \ln \lambda - 6.5 \lambda . $$
Olabilirlik veriye yalnızca 5 sayısı ve 6.5 toplamı üzerinden bağlıdır.
:::

Olabilirliğin veriye yalnızca birkaç sayı üzerinden bağlı olması bir rastlantı değildir. Çarpanlara ayırma teoremine (@thm:pest-factorization) göre bir $T$ istatistiği ancak ve ancak $f(x; \theta) = g(T(x); \theta) \, h(x)$ ise [[sufficient-statistic|yeterli]] olur. Yani olabilirlik, $h(x)$ sabit çarpanı farkıyla, yeterli istatistiğin bir fonksiyonudur. Yalnızca olabilirliği kullanan her yöntem, yalnızca yeterli istatistiği kullanmış olur.

## Daha çok veri, daha keskin olabilirlik

@fig:mle-likelihood-n içindeki resim, başarı oranı hep $0.3$ olan üç örneklem büyüklüğü için binom olabilirliklerini gösterir. Her eğri kendi maksimumuna bölünmüştür, bu yüzden her eğrinin tepesi $p = 0.3$'te 1'dir. 10 denemede 3 başarıyla $p = 0.5$ değerinin göreli olabilirliği $\big(\frac{0.5}{0.3}\big)^3 \big(\frac{0.5}{0.7}\big)^7 \approx 0.44$'tür ve bu makul bir değerdir. 40 denemede 12 başarıyla oran dördüncü kuvvete çıkar: $0.44^4 \approx 0.037$. 160 denemede 48 başarıyla oran yaklaşık $2 \cdot 10^{-6}$ olur. Log-olabilirlik $n$ terimin toplamıdır, bu yüzden maksimumdaki eğriliği $n$ gibi büyür ve eğrinin genişliği $\frac{1}{\sqrt n}$ gibi küçülür. Bu eğriliği @sec:mle-information kısmında ölçeceğiz, @sec:mle-asymptotic kısmında da onu bir standart hataya çevireceğiz.

::: figure fig:mle-likelihood-n {fig=p2-mle-likelihood-n width=1}
$n = 10$, 40 ve 160 denemede $\%30$ başarı için binom olabilirlikleri. Her biri kendi maksimumuna bölünmüştür. $n$ dört katına çıktıkça eğri yaklaşık yarıya daralır.
:::

::: pitfall pit:mle-not-probability (Olabilirlik, $\theta$'nın yoğunluğu değildir)
Olabilirlik $\theta$'nın bir fonksiyonudur ama $\Theta$ üzerinde bir olasılık dağılımı değildir. İntegralinin 1 olması gerekmez. 20 denemede 7 başarı için beta integraline göre $\int_0^1 \binom{20}{7} p^7 (1-p)^{13} \, dp = \frac{1}{21}$'dir. Parametre değiştirildiğinde fark açıkça görülür. Modeli $q = p^2$ cinsinden yazarsak her $q$ noktasındaki olabilirlik, $p = \sqrt q$ noktasındaki olabilirlik olur. $p$'nin bir yoğunluğu $\frac{dp}{dq} = \frac{1}{2\sqrt q}$ çarpanını kazanırdı, olabilirlik ise kazanmaz. “$\theta$, 0.95 olasılıkla bu aralıktadır” gibi ifadeler için ya Bölüm 5'teki tekrarlı örnekleme ya da Bölüm 7'deki gibi bir önsel dağılım gerekir.
:::

::: check chk:mle-likelihood
1. Kenji dört dakikada 2, 0, 3 ve 1 araba sayar ve ortalaması $\lambda$ olan bir Poisson modeli kullanır. $L_4(\lambda)$'yı yazın ve $\lambda$'ya bağlı olmayan çarpanları atın.
2. $(0, \theta)$ üzerinde düzgün dağılım ve 2 ile 5 verileri için $L_2(3)$ ve $L_2(6)$ değerlerini bulun.
3. Tohum örneğinde hangisinin olabilirliği daha büyüktür: $p = 0.2$ mi yoksa $p = 0.5$ mi? Olabilirliklerin oranını hesaplayın.
:::
