---
title: Tutarlılık
source: content/P2-statistics/04-maximum-likelihood/05-mle-consistency.md
source_hash: "d0bd552b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Olabilirlik fonksiyonunun maksimumu neden gerçek parametreye yakın olmalıdır? Log-olabilirlik, $n$ bağımsız terimin toplamıdır. $n$'ye bölündüğünde büyük sayılar yasasına göre, $\theta$'ya bağlı bir ortalamaya yakınsar. Bu kısım, limitin en büyük değerini gerçek değer $\theta_0$'da aldığını ve $\ell_n$'nin maksimumunun limitin maksimumunu izlediğini gösterir. Kullanacağımız araç, iki dağılım arasındaki uzaklığın bir ölçüsüdür.

## Kullback-Leibler ıraksaması

::: definition def:mle-kl (Kullback-Leibler ıraksaması)
$f$ ve $g$, aynı uzayda iki yoğunluk ya da iki kütle fonksiyonu olsun. $g$'nin $f$'den **Kullback-Leibler ıraksaması** (Kullback-Leibler divergence) şudur:
$$ D(f \,\|\, g) = E_f \Big[ \ln \frac{f(X)}{g(X)} \Big] = \int f(x) \ln \frac{f(x)}{g(x)} \, dx , $$
burada $X$'in dağılımı $f$'dir, integral $f > 0$ olan küme üzerinden alınır ve $g$, $f$-olasılığı pozitif olan bir kümede $0$ ise $D(f \,\|\, g) = \infty$ olur.
:::

::: lean def:mle-kl
:::

Iraksama, geometrideki anlamıyla bir uzaklık değildir. Genel olarak $D(f \,\|\, g) \neq D(g \,\|\, f)$ olur ve üçgen eşitsizliği sağlanmaz. Solomon Kullback ve Richard Leibler bunu 1951'de “On information and sufficiency” başlıklı bir makalede incelediler [@kullback1951]. İlk özelliği, ihtiyacımız olan özelliktir.

::: theorem thm:mle-gibbs (Gibbs eşitsizliği)
$f$ ve $g$ herhangi iki yoğunluk ya da kütle fonksiyonu olsun. O zaman $D(f \,\|\, g) \ge 0$ olur. Eşitlik ancak ve ancak $f > 0$ olan kümede hemen her yerde $g = f$ ise geçerlidir.
:::

::: proof
$D(f \,\|\, g) = \infty$ ise ispatlanacak bir şey yoktur. Değilse $f$-olasılığı 1 ile $g > 0$ olur ve $Y = \frac{g(X)}{f(X)}$, şu eşitsizliği sağlayan pozitif bir rastgele değişkendir:
$$ E_f Y = \int_{\{f > 0\}} f(x) \frac{g(x)}{f(x)} \, dx = \int_{\{f > 0\}} g(x) \, dx \le 1 . $$
Logaritma içbükey olduğundan Jensen eşitsizliği (@thm:jensen) şunu verir:
$$ -D(f \,\|\, g) = E_f \ln Y \le \ln E_f Y \le \ln 1 = 0 . $$
Logaritma kesin içbükey olduğundan birinci eşitsizlik yalnızca $Y$ sabitse, yani olasılık 1 ile $Y = c$ ise eşitliğe dönüşür. İkincisi yalnızca $E_f Y = 1$ ise eşitliğe dönüşür ve bu $c = 1$ olmasını zorlar. Böylece $D = 0$ ise, $f$-olasılığı 0 olan bir küme dışında, $f > 0$ olan yerlerde $g = f$ olur. Karşıtı açıktır.
:::

::: lean thm:mle-gibbs
:::

::: example ex:mle-kl-exponential
$f$, hızı 1 olan üstel yoğunluk, $g$ ise hızı $\lambda$ olan üstel yoğunluk olsun. O zaman $\ln \frac{f(x)}{g(x)} = -x - \ln\lambda + \lambda x$ olur ve $E_f X = 1$ olduğundan şu bulunur:
$$ D(f \,\|\, g) = \lambda - 1 - \ln\lambda . $$
Bu değer $\lambda = 1$ için 0'dır, başka yerlerde pozitiftir, çünkü $\lambda \neq 1$ için $\ln \lambda < \lambda - 1$ olur. Ters sırada $D(g \,\|\, f) = \frac1\lambda - 1 + \ln\lambda$ bulunur ve bu farklıdır: $\lambda = 2$ için iki değer $0.31$ ve $0.19$'dur.
:::

## Olabilirlik neden gerçeği gösterir

$X_1, X_2, \dots$, $f(\cdot\,; \theta_0)$ yoğunluklu b.a.d. değişkenler olsun ve şu tanımı yapalım:
$$ M(\theta) = E_{\theta_0} \ln f(X; \theta) . $$
$E_{\theta_0} |\ln f(X; \theta)| < \infty$ ise güçlü yasa (@thm:strong-law), her sabit $\theta$ için olasılık 1 ile $\frac1n \ell_n(\theta) \to M(\theta)$ olduğunu verir. $M(\theta_0) - M(\theta)$ farkı tam olarak $D(f_{\theta_0} \,\|\, f_\theta)$'dır; burada $f_\theta = f(\cdot\,; \theta)$. @thm:mle-gibbs gereğince bu fark, $f_\theta \neq f_{\theta_0}$ olduğunda pozitiftir. Model [[identifiable-model|tanımlanabilir]] (@def:pest-identifiable) olduğunda bu, her $\theta \neq \theta_0$ için geçerlidir. Böylece $M$ limiti, tek maksimumunu gerçek değerde alır.

@fig:mle-kl içindeki resim bunu üstel model için gösterir. Tek bir örneklem için $\frac1n \ell_n(\lambda) = \ln\lambda - \lambda \bar x$ olur ve tepe noktası $\frac{1}{\bar x}$'dedir. Simülasyonla üretilen iki örneklemin $\bar x$ değerleri $0.8355$ ve $1.0377$'dir, bu yüzden tepeler $1.197$ ve $0.964$'tedir. $n$ büyüdükçe rastgele eğri $M$'ye, tepesi de $M$'nin tepesine yaklaşır. Olabilirliği maksimize etmek, limitte, gerçek dağılımdan ıraksamayı minimize etmektir.

::: figure fig:mle-kl {fig=p2-mle-kl width=1}
Gerçek hızı 1 olan üstel örneklemler. Kesiksiz eğri $M(\lambda) = \ln\lambda - \lambda$ limitidir ve en büyük değerini 1'de alır. Tepeden düşüşü, $\lambda - 1 - \ln\lambda$ ıraksamasıdır. Diğer eğriler, büyüklüğü 10 ve 100 olan simülasyonla üretilmiş örneklemler için $\frac1n \ell_n(\lambda)$ eğrileridir ve tepeleri $1.20$ ve $0.96$'dadır.
:::

## İki tutarlılık teoremi

Sonlu bir parametre uzayı için argüman kısadır.

::: proposition prop:mle-consistency-finite (Sonlu parametre uzayı için tutarlılık)
$\Theta = \{\theta_0, \theta_1, \dots, \theta_k\}$ sonlu olsun, model tanımlanabilir olsun ve her $j$ için $E_{\theta_0} |\ln f(X; \theta_j)| < \infty$ olsun. O zaman $P_{\theta_0}$ altında olasılık 1 ile, yeterince büyük bütün $n$ için en çok olabilirlik kestiricisi tektir ve $\theta_0$'a eşittir.
:::

::: proof
Her $j \ge 1$ için güçlü yasa, olasılık 1 ile $\frac1n \big(\ell_n(\theta_j) - \ell_n(\theta_0)\big) \to M(\theta_j) - M(\theta_0) = -D(f_{\theta_0} \,\|\, f_{\theta_j})$ olduğunu verir. Limit, @thm:mle-gibbs ve tanımlanabilirlik nedeniyle negatiftir. Böylece her $j$ için, olasılık 1 ile sonlu olan rastgele bir $N_j$ vardır ve $n \ge N_j$ olan bütün $n$ için $\ell_n(\theta_j) < \ell_n(\theta_0)$ olur. $n \ge \max_j N_j$ için $\theta_0$ tek maksimumdur.
:::

::: lean prop:mle-consistency-finite
:::

Bir parametre aralığında, her sabit $\theta$ için yakınsama tek başına yetmez: rastgele eğrilerin $\theta_0$'dan uzakta yüksek bir sivri tepesi olabilir. İçbükeylik bunu dışlar ve birçok modelde geçerlidir: Bernoulli, Poisson ve üstel modeller ile doğal parametresinde her üstel aile (@prop:mle-expfam) bunlara örnektir.

::: theorem thm:mle-consistency (En çok olabilirlik kestiricisinin tutarlılığı)
$\Theta$ açık bir aralık olsun, model tanımlanabilir olsun ve tüm $x$ ile $\theta$ için $f(x; \theta) > 0$ olsun. Her $\theta \in \Theta$ için $E_{\theta_0} |\ln f(X; \theta)| < \infty$ olsun. Her örneklem için $\theta \mapsto \ell_n(\theta)$ içbükey olsun. $\hat\theta_n$, varsa bir en çok olabilirlik kestiricisi, yoksa $\Theta$'nın herhangi bir noktası olsun. O zaman $P_{\theta_0}$ altında olasılıkta $\hat\theta_n \to \theta_0$ olur, yani en çok olabilirlik kestiricisi [[consistent-estimator|tutarlı bir kestiricidir]].
:::

::: proof
$\theta_0 \pm \varepsilon \in \Theta$ olacak şekilde $\varepsilon > 0$ seçin. Zayıf yasa (@thm:weak-law) gereğince $\theta_0 - \varepsilon$, $\theta_0$ ve $\theta_0 + \varepsilon$ noktalarında olasılıkta $\frac1n \ell_n(\theta) \to M(\theta)$ olur. $M(\theta_0) > M(\theta_0 \pm \varepsilon)$ olduğundan
$$ A_n = \{ \ell_n(\theta_0) > \ell_n(\theta_0 - \varepsilon) \text{ ve } \ell_n(\theta_0) > \ell_n(\theta_0 + \varepsilon) \} $$
olayı için $P_{\theta_0}(A_n) \to 1$ olur. $A_n$ üzerinde $\theta > \theta_0 + \varepsilon$ olan herhangi bir $\theta$ alın. $\theta_0 + \varepsilon = t\theta_0 + (1 - t)\theta$ yazın; burada $0 < t < 1$. İçbükeylik $\ell_n(\theta_0 + \varepsilon) \ge t\,\ell_n(\theta_0) + (1-t)\,\ell_n(\theta)$ verir. $\ell_n(\theta) \ge \ell_n(\theta_0 + \varepsilon)$ olsaydı bu, $\ell_n(\theta_0 + \varepsilon) \ge \ell_n(\theta_0)$ sonucunu verirdi ve bu $A_n$ üzerinde yanlıştır. Demek ki $\ell_n(\theta) < \ell_n(\theta_0 + \varepsilon) < \ell_n(\theta_0)$. Aynısı $\theta < \theta_0 - \varepsilon$ için de geçerlidir. Açık bir aralıkta içbükey bir fonksiyon süreklidir, bu yüzden $\ell_n$ fonksiyonunun $[\theta_0 - \varepsilon, \theta_0 + \varepsilon]$ üzerinde bir maksimumu vardır. Bu maksimum aralığın içinde kalır, dolayısıyla yerel bir maksimumdur ve içbükey bir fonksiyon için global maksimumdur. Böylece $A_n$ üzerinde bir en çok olabilirlik kestiricisi vardır ve her en çok olabilirlik kestiricisi $(\theta_0 - \varepsilon, \theta_0 + \varepsilon)$ içindedir. Sonuç olarak $P_{\theta_0}(|\hat\theta_n - \theta_0| < \varepsilon) \ge P_{\theta_0}(A_n) \to 1$ olur.
:::

::: lean thm:mle-consistency
:::

İçbükeylik olmadığında, tutarlılık için $\ell_n$'nin bütün parametre uzayı üzerinde aynı anda denetlenmesi gerekir. Abraham Wald, 1949'da en çok olabilirlik kestiricisinin tutarlılığını bu türden genel koşullar altında ispatladı [@wald1949]. Van der Vaart'ın kitabı genel sürümleri tam ispatlarıyla verir [@vandervaart1998].

::: pitfall pit:mle-consistency-model (Neye tutarlı?)
Bütün bu sonuçlar, verinin modelden geldiğini varsayar. Gelmiyorsa en çok olabilirlik kestiricisi birçok durumda yine yakınsar, ama $D(f_{\text{gerçek}} \,\|\, f_\theta)$'yı minimize eden $\theta^*$ parametresine yakınsar. Bu, ıraksama anlamında modelin gerçeğe en yakın üyesidir. Ortalaması 2 olan bir gama dağılımından gelen veriye üstel bir dağılım uydurursanız $\hat\lambda = \frac1{\bar X}$ değeri $\frac12$'ye yakınsar. Uydurulan dağılımın ortalaması doğru, biçimi yanlıştır ve ondan hesaplanan olasılıklar kuyruklarda gerçek değerlerden çok uzak olabilir.
:::

::: check chk:mle-consistency
1. $f = \operatorname{Bernoulli}(\frac12)$ ve $g = \operatorname{Bernoulli}(\frac14)$ için $D(f \,\|\, g)$ değerini ve ters sıradaki değeri hesaplayın.
2. @prop:mle-consistency-finite içinde tanımlanabilirlik koşulu neden gereklidir?
3. $\mathcal N(\mu, 1)$ dağılımlı bir örneklemin log-olabilirliği $\mu$'ye göre içbükey midir?
:::
